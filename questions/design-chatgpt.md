# Design ChatGPT (LLM serving)

> A service that serves a large language model to many users, streaming responses with low latency.

This sounds like a machine learning question, and in a general round it is not graded as one. The interviewer grades whether you can treat a GPU as a scarce, expensive resource and build a request path around it: streaming, batching, memory limits, and cost.

## 1. Requirements

**Functional**
- Accept a prompt and stream back a response, token by token.
- Keep conversation context across turns and store it.
- Filter unsafe input before generation and unsafe output after it.

**Non-functional**
- Serve one large model to many concurrent users.
- Low time to first token, then a steady stream.
- Cost under control: GPU hours dominate the bill.
- A failed server must not lose a conversation.

Worth agreeing out loud: you serve the model, you do not train it. Fix the model size and the context window (the maximum number of tokens the model can read at once), because both set the GPU math.

## 2. Estimation

Assume 10 million daily users sending 10 turns each per day.
- Turns: 100 million per day, about 1,200 per second on average, about 3,600 at peak.
- Tokens per turn: 2,000 input (the new message plus history) and 500 output.
- Output tokens at peak: 3,600 times 500 is 1.8 million per second.
- GPU count: assume a batched eight-GPU server running a large model produces 2,000 output tokens per second. Then 1.8 million divided by 2,000 is 900 servers for generation alone, before prefill and headroom.
- Storage: message plus response is about 1,000 tokens, roughly 4 KB, so 400 GB per day.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

Say what the numbers force. The web tier is not the problem: 3,600 requests per second is ordinary. A thousand eight-GPU servers is a capital cost in the hundreds of millions of dollars, so every point of utilization is worth millions. Batching is therefore what makes the service affordable, not an optimization.

## 3. API

```
POST /conversations/{id}/messages
  body: { content, model?, client_request_id }
  returns: text/event-stream of { token } events, then { done, usage }

GET /conversations/{id}        returns the ordered messages
DELETE /conversations/{id}     deletes the history
```

The response is a stream of server-sent events (a one-way HTTP stream the browser keeps open). The `client_request_id` makes a retry safe. See [WebSockets vs SSE vs long polling](../cheat-sheets/websockets-vs-sse-vs-long-polling.md).

## 4. Data model

```
conversations: id (PK) | user_id | title | created_at | retention_until
messages:      conversation_id (PK) | seq (sort key) | role | content | token_count
requests:      client_request_id (PK) | conversation_id | status | response_seq
```

Three access patterns: read one conversation in order, append one message, list a user's conversations. The first two touch one partition keyed by `conversation_id`, with no joins, so a document store partitioned that way works. See [SQL vs NoSQL](../cheat-sheets/sql-vs-nosql.md) and [sharding](../patterns/sharding-partitioning.md).

Storing history is the privacy question. It needs encryption, deletion on request, and a flag that excludes a conversation from training use. The `retention_until` column turns a retention policy into a background delete job.

## 5. Serving tokens from a GPU

Generation has two phases. Prefill reads the whole prompt in one pass and is compute heavy. Decode then produces one token per step, and each step must read every model weight from GPU memory. One request cannot keep the hardware busy during decode, so the fix is to run many requests in the same step and read the weights once for all of them.

The cost is memory. Each request keeps a cache of attention state for every token it has seen (the KV cache), hundreds of kilobytes per token for a large model. A 4,000-token conversation then holds over a gigabyte on the GPU, so memory, not compute, caps the requests one server can hold.

| Approach | How | Trade-off |
|----------|-----|-----------|
| One request per GPU | Serve each request alone | Utilization of a few percent |
| Static batching | Wait for N requests, run until all finish | Short responses wait for the longest |
| Continuous batching | Admit and retire requests at every step | Highest utilization; needs a scheduler that tracks free cache memory |

Continuous batching is the default answer. A scheduler tracks the free KV cache memory on every replica and sends a new request to one with room, or holds it in a short queue. Once started, a request's tokens must come from the same replica, because the cache lives there.

## 6. High-level design

```mermaid
flowchart TD
    C[Client] --> GW["API Gateway<br/>auth, token rate limit"]
    GW --> CS["Conversation Service<br/>assembles the prompt"]
    CS --> H[(Conversation Store)]
    CS --> SF[Safety Filter]
    CS --> PC[(Prompt Cache)]
    CS --> SCH[Scheduler]
    SCH --> R1[GPU Replica]
    SCH --> R2[GPU Replica]
    SCH --> R3[GPU Replica]
```

- API gateway: authenticates, and rate limits by tokens rather than requests, since one request can cost a thousand times another. See [rate limiting](../patterns/rate-limiting.md).
- Conversation service: fetches and trims the history, builds the prompt, and owns the open stream to the client.
- Safety filter: a small, fast classifier run on the input before generation and on the output as it streams.
- Prompt cache: stored answers for repeated prompts, checked before any GPU work.
- Scheduler and replicas: each replica runs continuous batching and streams tokens back.

The path that matters is the time to first token. Users forgive a slow stream, not a blank screen. Prefill of 2,000 tokens takes a few hundred milliseconds, plus queue wait, so the budget is under a second. After that, 20 to 50 tokens per second is faster than most people read.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Conversation Svc
    participant F as Safety Filter
    participant R as GPU Replica
    C->>S: POST message, via gateway
    Note over S: fetch history from store
    S->>F: check input
    S->>R: prompt via scheduler
    loop each token
        R-->>S: token
        S->>F: check chunk
        S-->>C: SSE event
    end
    Note over S: append turn to store
    S-->>C: done, usage
```

## 7. Bottlenecks and trade-offs

- Batch size against latency: a bigger batch raises throughput and slows every stream in it. Set a per-step budget and let the scheduler fill to it.
- Queue depth: when every replica is full, queue with a visible wait or reject, and never let the queue grow without bound. See [backpressure](../patterns/backpressure.md).

The most common follow-up is cost per response. An eight-GPU server rents for tens of dollars per hour and produces about 2,000 output tokens per second when full, so a 500-token response costs a fraction of a cent. That fraction grows fast when utilization drops, because the server costs the same whether full or idle. The interviewer wants to hear batching, caching, and routing cheap requests to a smaller model before buying more GPUs.

## The deep dives to expect

**A GPU server dies in the middle of a stream. What does the user see?** The stream closes early, and the conversation service retries the whole turn on another replica with the same `client_request_id`. The partial output is discarded, because the KV cache died with the server, and the client replaces the partial text rather than appending. The request record makes the retry [idempotent](../patterns/idempotency.md).

**The conversation is longer than the context window.** Drop the oldest turns, keeping the system prompt and recent messages. Or summarize the older turns into one short message, store it as a message of its own, and send it in place of the originals. Summarizing costs a model call, so do it once per threshold, not every turn.

**Where does the safety check sit?** Run the input check in parallel with the history fetch, so it adds no latency. Check output in chunks of a few tokens behind a short buffer, and stop the stream if a chunk fails. Text that ends early is better than text that is shown and then removed.

**How do you cache answers?** An exact-match cache on the hash of the full prompt returns the stored answer for repeated questions. A prefix cache keeps the KV state for the shared system prompt on the replica, so prefill skips the part every request shares. See [caching](../patterns/caching.md).

## Related pages

- The GPU side in more depth: [design an LLM inference platform](design-llm-inference-platform.md).
- The gateway that meters model traffic: [design an LLM gateway](design-llm-gateway.md).
- The token budget mechanism: [design a rate limiter](design-rate-limiter.md).

## Go deeper

This walkthrough is written for a general system design round. For the AI-round version, which leads with data, evaluation, and cost, see [Grokking AI System Design](https://github.com/design-gurus/grokking-ai-system-design).

- Full worked solution for the AI round: the lesson [Design a ChatGPT-Style Assistant](https://www.designgurus.io/course-play/grokking-the-ai-system-design-interview/doc/design-a-chatgptstyle-assistant?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt) in [Grokking the AI System Design Interview](https://www.designgurus.io/course/grokking-the-ai-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt).
- A second, condensed walkthrough: the lesson [Design ChatGPT](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-chatgpt?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt).
- The frontend design: the lesson [Design an AI Chat Interface](https://www.designgurus.io/course-play/grokking-the-modern-frontend-system-design-interview/doc/design-an-ai-chat-interface?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt) in [Grokking the Modern Frontend System Design Interview](https://www.designgurus.io/course/grokking-the-modern-frontend-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt).
- The API contract: the lesson [Streaming LLM APIs](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/streaming-llm-apis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-chatgpt)
