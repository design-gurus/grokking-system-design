# Design Amazon Lambda (serverless functions)

> A platform that runs user functions on demand, scaling automatically, without users managing servers.

This question grades how you run untrusted code from thousands of customers on shared machines without letting one customer see or slow another. The round will center on the invocation path, the cost of a cold start and how you hide it, and concurrency limits. Isolation is the core challenge, as in a [code judging system](design-code-judging-system.md), but as a general-purpose platform.

## 1. Requirements

**Functional**
- Run a user's function in response to an event or request.
- Scale from zero to many instances automatically.
- Store versioned code packages.
- Invoke synchronously (the caller waits) or asynchronously (the platform queues the event and retries).

**Non-functional**
- Isolate untrusted code safely. One tenant must never read another tenant's memory.
- Start fast and bill per use, by the millisecond.
- Enforce memory, a maximum execution time, and a per-account concurrency cap.

Worth agreeing out loud: a sandbox handles one request at a time, so scaling means more sandboxes, not more threads. And no safety property can rely on the code inside.

## 2. Estimation

Assume 1 billion invocations per day across 1 million functions.
- Invocations: about 11,600 per second on average, around 35,000 at a 3x peak.
- Busy sandboxes: at an average duration of 200 ms, 11,600 times 0.2 is about 2,300, roughly 7,000 at peak.
- Warm pool: if 100,000 functions are active in any ten-minute window, each holding one warm sandbox at 512 MB, idle sandboxes hold 50 TB, about 200 hosts at 256 GB each.

The busy count is small. The warm pool is the real cost: idle sandboxes outnumber busy ones about forty to one. So memory density per host, not CPU, decides the economics.

## 3. API

- `POST /functions` with `{ name, runtime, handler, memoryMb, timeoutSec, codePackageUrl }` returns `{ functionArn, version }`.
- `POST /functions/{name}/invoke?type=sync|async` with the event body returns the handler's result, or an acceptance id on the asynchronous path.
- `PUT /functions/{name}/code` uploads a new package and returns a new immutable version.

The asynchronous invoke accepts a client request id so a retry does not run twice.

## 4. Data model

```
functions:   (account_id, name) (PK)  |  runtime  |  handler  |  memory_mb  |  timeout_sec
versions:    (name, version) (PK)  |  package_url  |  package_sha  |  created_at
sandboxes:   sandbox_id (PK)  |  worker_host  |  function_version  |  state  |  last_used_at
```

Function metadata is read on every invocation and rarely written, so it sits in a replicated key-value store behind a cache. Code packages are large immutable blobs, so they belong in object storage like [Amazon S3](design-amazon-s3.md). The sandbox table changes thousands of times per second and is only useful while fresh, so it lives in memory on the placement service, rebuilt from worker heartbeats.

## 5. The isolation unit and the cold start

Three ways to build the sandbox a request runs in:

| Option | Startup | Isolation | Density |
|--------|---------|-----------|---------|
| Process sandbox (seccomp, namespaces) | Milliseconds | Weak: shared host kernel | Very high |
| Container | Tens to hundreds of ms | Medium: shared kernel, own filesystem | High |
| MicroVM (for example Firecracker) | Around 100 ms | Strong: own guest kernel | High, a few MB overhead |

The default is the microVM. A shared kernel is the attack surface in the first two: one kernel bug becomes a cross-tenant exposure. A microVM gives each sandbox its own kernel at a boot cost near 100 milliseconds: hard isolation at container-like density.

**What a cold start costs.** When no sandbox for the function is free, the invocation pays four steps in order:

| Step | Cost |
|------|------|
| Provision the sandbox (boot the microVM, attach network) | Around 100 ms |
| Download the code package from object storage | Tens of ms, hundreds for a large package |
| Start the language runtime | Tens of ms for a scripting runtime, seconds for a heavy one |
| Run the function's initialization code | Set by the customer's code |

A warm start skips all four and costs only the handler's own time. So the platform keeps a finished sandbox and reuses it for the same function version. It caches packages on each worker host, and it can snapshot a sandbox after initialization and restore from it, which turns the last two steps into a memory copy.

**The idle timeout.** A sandbox held idle costs memory for nothing, and one released too early forces a cold start. The usual answer is several minutes, tuned per function from its recent invocation gaps.

## 6. High-level design

```mermaid
flowchart TB
    Src["Event sources: HTTP,<br/>queue, storage, schedule"] --> FE[Frontend]
    FE -->|sync| PS[Placement Service]
    FE -->|async| Q[(Invocation Queue)]
    Q --> Poller[Queue Pollers] --> PS
    PS --> W1[Worker Host A]
    PS --> W2[Worker Host B]
    Pkg[(Object Storage:<br/>code packages)] -.-> W1 & W2
    W1 --> S1["Sandboxes: fn v3"]
    W2 --> S3["Sandbox: other tenant"]
    W2 -.->|logs, metrics| Obs[Logging and Metrics]
```

- Frontend: authenticates, loads function metadata from cache, checks the account's concurrency counter, and picks the path.
- Placement service: the control plane. It tracks every sandbox and finds a warm one, or tells a worker host with free memory to create one.
- Worker hosts: run sandboxes, cache packages, report capacity by heartbeat, and enforce memory and the maximum execution time.
- Invocation queue and pollers: the asynchronous path. Events wait in a [message queue](../patterns/message-queues.md), and pollers invoke them with retries and a dead-letter destination.
- Logging and metrics: duration, memory and status per invocation, plus the handler's log output.

The synchronous invoke is the path that matters:

```mermaid
sequenceDiagram
    participant C as Caller
    participant F as Frontend
    participant P as Placement Service
    participant S as Sandbox on a worker host
    C->>F: POST /invoke
    F->>P: sandbox for fn v3?
    alt warm sandbox free
        P-->>F: sandbox S
        F->>S: event
    else cold start
        P->>S: create: boot VM,<br/>fetch code
        S->>S: init runtime
        P-->>F: sandbox S
        F->>S: event
    end
    S->>S: run handler
    S-->>F: result, duration
    F-->>C: 200 result
    Note over S: warm until<br/>idle timeout
```

Placement is off the data path once it answers, and a busy sandbox never takes a second request, so concurrency means more sandboxes.

## 7. Bottlenecks and trade-offs

- Placement service state: it must know every sandbox, so partition it by function and rebuild it from heartbeats after a restart, as [Borg and Kubernetes](../deep-dives/borg-kubernetes.md) rebuild scheduler state.
- Density against isolation: packing one tenant's sandboxes together shares package caches, while spreading tenants across hosts limits the damage one tenant can do. Pack within a tenant, spread across tenants.
- Concurrency limits: a per-account cap protects the fleet from one customer's spike. Above it, synchronous calls get a 429 throttle error and asynchronous events wait in the queue. See [rate limiting](../patterns/rate-limiting.md).
- Maximum execution time: a hard cap of minutes keeps a runaway function from holding a sandbox forever. Long jobs belong in a [job scheduler](design-distributed-job-scheduler.md).

The most common follow-up is a sudden burst: an idle function receives 10,000 requests in one second. The account cap bounds the burst to a size the fleet planned for. A pool of pre-booted sandboxes with no code loaded removes the first cold-start step. The queue absorbs the rest on the asynchronous path, which suits events but not a waiting user.

## The deep dives to expect

**How do you bill per use accurately?** The worker records wall-clock time from the moment the event enters the sandbox until the result leaves, and multiplies by the memory allocated. Initialization time is reported separately so customers see their setup cost.

**What stops one function from reading another's data?** The microVM boundary. Each sandbox has its own kernel, a filesystem built from its package, and a network path that reaches only the frontend and allowed destinations. Sandboxes are never shared across accounts.

**How does the queue path guarantee delivery?** The frontend acknowledges once the event is in the queue. A poller deletes it only after success, so a failure leads to a retry with backoff and then a dead-letter destination. Retries can run a handler twice, so handlers must be idempotent.

**What happens when a worker host dies?** Heartbeats stop, the placement service drops its sandboxes, and in-flight synchronous calls fail. Asynchronous events are still in the queue, so pollers retry them elsewhere. See [heartbeats](../patterns/heartbeats.md).

## Related pages

- The same isolation problem, narrower scope: [design a code judging system](design-code-judging-system.md).
- The component that fronts invocations: [design an API gateway](design-api-gateway.md).
- Work too long for a function: [design a distributed job scheduler](design-distributed-job-scheduler.md).

## Go deeper

- Full worked solution: the lesson [Design Amazon Lambda](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-amazon-lambda?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-amazon-lambda) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-amazon-lambda).
- The concept behind it: the lesson [What are Cold Starts and Warm Starts, and Why Do They Matter for Performance?](https://www.designgurus.io/course-play/grokking-scalable-systems-for-interviews/doc/what-are-cold-starts-and-warm-starts-and-why-do-they-matter-for-performance?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-amazon-lambda) in [Grokking Scalable Systems for Interviews](https://www.designgurus.io/course/grokking-scalable-systems-for-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-amazon-lambda).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-amazon-lambda)
