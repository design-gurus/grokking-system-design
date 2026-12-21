# Design a rate limiter

> A service that limits how many requests a client can make in a time window, shared across a fleet of servers.

This question is small enough to draw in five minutes. The grade comes from what follows: which counting algorithm you pick and why, how servers share one counter without a race, and what happens when the store is gone.

## 1. Requirements

**Functional**
- Allow or reject a request based on a client's recent request count.
- Configurable rules (per user, per API key, per endpoint).
- Return a clear response when limited (HTTP 429).

**Non-functional**
- Low latency (it sits on every request).
- Accurate enough, without being a bottleneck.
- Works across many servers (distributed).

Worth agreeing out loud before you design: who the client is (user, API key, or IP address), and how exact the limit must be. Most products accept a few percent of overshoot in exchange for speed.

## 2. Estimation

Assume 10,000 requests per second at peak and 10 million active clients per day.
- Checks: 10,000 decisions per second, each a read and a write of one counter.
- Memory, token bucket: two numbers per client, about 100 bytes with key overhead. 10 million clients is about 1 GB.
- Memory, sliding window log: one 8 byte timestamp per request, before store overhead. A client allowed 1,000 per minute holds up to 8 KB, so 10 million clients could need 80 GB or more.
- Latency: a Redis call inside one data center takes well under a millisecond.

A full timestamp log does not fit at this client count, so the exact algorithm is reserved for a few high-value keys. And 10,000 operations per second is well inside one Redis node, so the store is not the bottleneck. The extra hop on every request is.

## 3. API

- `POST /limits/check` with `{ clientId, ruleId, cost? }` returns `{ allowed, remaining, resetAt, retryAfter? }`.
- `PUT /rules/{ruleId}` with `{ scope, limit, windowSeconds, algorithm, action }`.

What the caller sees when rejected:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 12
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1718900000
```

`Retry-After` tells a well-behaved client when to try again, which prevents a retry storm. The `X-RateLimit` headers also go on allowed responses, so clients can slow down early.

## 4. Data model

**Counters** live in Redis, keyed by rule and client:

```
rl:{ruleId}:{clientId}               -> hash { tokens, lastRefillMs }    (token bucket)
rl:{ruleId}:{clientId}:{windowStart} -> integer count, TTL = 2 windows   (sliding window counter)
```

Every key carries a TTL (time to live) so an idle client costs nothing once its window passes. The access pattern is one key per decision, no scans, no joins, which is the whole argument for an in-memory key-value store. See [Redis internals](../deep-dives/redis-internals.md).

**Rules** change rarely, and every limiter node holds the full set in memory:

```
rule_id | scope (user, api_key, ip, endpoint) | limit | window_s | algorithm | action
```

## 5. Choosing the counting algorithm

This builds on the [rate limiting pattern](../patterns/rate-limiting.md). See [rate limiting algorithms](../cheat-sheets/rate-limiting-algorithms.md) for the variants not compared here.

| Algorithm | How | Memory per client | Burst behavior |
|-----------|-----|-------------------|----------------|
| Token bucket | Refill at a fixed rate up to a capacity; each request takes one token | Two numbers, about 16 bytes plus the key | Burst up to the bucket size, then the sustained rate |
| Sliding window log | Store every timestamp, count those inside the window | One timestamp per request, up to the limit times 8 bytes | Exact, no overshoot in any window |
| Sliding window counter | Count the current and previous windows, weight the previous by overlap | Two integers, about 16 bytes plus the key | Smooth, a few percent error on uneven traffic |

Token bucket is the common default because it allows short bursts while capping the sustained rate: a page load fires ten calls at once, then nothing for a minute. Sliding window counter is the choice when you need smoother accuracy for the same memory, and the log suits only a few keys such as login.

**Making the counter atomic across a fleet.** A single server's in-memory counter sees only its own traffic. The obvious Redis version is `INCR` on the window key, then `EXPIRE`. If the process dies between those two commands, the key never expires. And a token bucket needs a read, a refill computation, and a write, which two servers can interleave so both admit the last token.

A Lua script removes the race. Redis runs a script as one atomic unit, so the read, the refill math, the decrement, and the TTL happen in one round trip. `MULTI` and `EXEC` cannot branch on what they read, so the script is the standard answer.

**Local with periodic sync.** Each gateway node keeps its own bucket and reports counts to the shared store every second or so. Between syncs, every node can admit the full rate before it learns that the others did too. At 20 nodes, a one second sync, and a limit of 100 per second, about 2,000 requests can pass in that second. Acceptable for a quota, wrong for a brute-force defense.

## 6. High-level design

```mermaid
flowchart TB
    C[Client] --> GW[API Gateway]
    GW --> RL{Limiter}
    RL --> R[("Redis counters<br/>sharded by client")]
    RL -->|allow| S[Backend Service]
    RL -->|deny| D["429 + Retry-After"]
    CFG[Rule Store] -.->|push on change| RL
```

- The gateway identifies the client and calls the limiter. See [API gateway](../patterns/api-gateway.md).
- The limiter is a library inside the gateway process, so the only network hop is to Redis. A sidecar beside each service gives per-service rules at the cost of one local hop, and unlike an in-process library it needs no rewrite per language.
- Redis holds counters sharded by client key. See [sharding](../patterns/sharding-partitioning.md).
- The rule store pushes changes to every limiter node, so a rule edit takes effect in seconds.

One request through the decision path:

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant L as Limiter
    participant R as Redis
    C->>G: GET /api/orders
    G->>L: check(client, rule)
    L->>R: EVALSHA bucket script
    Note over R: refill, decrement,<br/>set TTL in one step
    R-->>L: allowed, remaining
    alt allowed
        L-->>G: allow, remaining
        G->>G: forward to backend
        G-->>C: 200 + limit headers
    else denied
        L-->>G: deny, retryAfter
        G-->>C: 429 + Retry-After
    end
```

The whole decision is one round trip to Redis, so that call is the latency budget.

## 7. Bottlenecks and trade-offs

- Accuracy vs latency: a shared store is accurate but slower; local counters are fast but approximate.
- Hot keys: one abusive client sends every request to one Redis key. Once Redis has denied it, cache the denial on the node until the window resets, so its traffic never reaches Redis.
- Rule propagation: nodes subscribe to a change channel (Redis pub/sub or a config service), with a periodic full refresh to catch a missed update.
- Redis as a dependency: replicate it with automatic failover. See [replication](../patterns/replication.md).

The most common follow-up is what happens when Redis is unreachable. Fail-open allows everything, so the API stays up unprotected. Fail-closed rejects everything, so one cache outage becomes a full outage. The usual answer is fail-open with a local fallback: each node switches to an in-memory bucket sized at the global limit divided by the node count, and alerts. A brute-force defense is the place to argue for fail-closed.

## The deep dives to expect

**Why not fixed windows?** A one minute fixed window lets a client send its full limit at 0:59 and again at 1:00. Two full limits pass in two seconds. The sliding window counter removes most of that.

**How does the sliding window counter approximate?** With 80 requests in the previous minute, 20 in the current one, and 15 seconds elapsed, the estimate is 80 times 0.75 plus 20, or 80. It assumes the previous minute was evenly spread, so bunched traffic raises the error.

**What if many users share one IP?** A university or a mobile carrier puts thousands of users behind one address. Prefer an authenticated key, and set the IP limit far higher as abuse protection only.

**Can the limiter itself be attacked?** Through key explosion: a client that varies a header you key on creates millions of counters. Key only on values you authenticate or normalize.

## Related pages

- The pattern this design applies: [rate limiting](../patterns/rate-limiting.md).
- Where the limiter usually lives: [design an API gateway](design-api-gateway.md).
- What a flood of retries does to a backend: [backpressure](../patterns/backpressure.md).

## Go deeper

- Full worked solution: the lesson [Designing an API Rate Limiter](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-an-api-rate-limiter?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter).
- A second, condensed walkthrough: the lesson [Design a Distributed Rate Limiter](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-a-distributed-rate-limiter?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter), free to read as a preview.
- The Redis design: the lesson [Design a Rate Limiter](https://www.designgurus.io/course-play/grokking-redis/doc/81-design-a-rate-limiter?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter) in [Grokking Redis](https://www.designgurus.io/course/grokking-redis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter).
- The API contract: the lesson [Rate Limiting in the Contract](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rate-limiting-in-the-contract?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter).
- Read more (free): [How to Design a Rate Limiter](https://www.designgurus.io/blog/grokking-rate-limiters?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-rate-limiter)
