# Design a code judging system

> Accept code submissions, run them against test cases in a sandbox, and return a verdict, safely and at scale.

This question grades two things: whether you can run hostile code without it harming you, and whether verdicts stay fair and fast when thousands of people submit in the same minute. The pipeline is short, so the interviewer will spend the round on the sandbox, the limits, the queue, and the attacks a contestant will try.

## 1. Requirements

**Functional**
- Accept a submission (code plus language plus problem id).
- Compile it and run it against hidden test cases.
- Return a verdict, usually within seconds: accepted, wrong answer, time or memory limit exceeded, runtime error, or compile error.

**Non-functional**
- Run untrusted code safely: no host access, no network, strict CPU, memory, and time limits.
- Scale to bursts: a contest start brings many times the baseline load.
- Fair and reproducible: the same program gets the same verdict on any worker, with pinned compiler versions.

Worth agreeing out loud before you design: a verdict judges resource use as much as output, so timing must be measured the same way everywhere. And the contestant is an adversary whose code may try to escape, stall, or read test data.

## 2. Estimation

Assume a contest with 50,000 participants and 3 submissions each over 2 hours.
- Volume: 150,000 submissions in 7,200 seconds, about 21 per second on average.
- Peak: the first and last minutes carry a large share, so plan for 10x the average, about 200 per second.
- Cost per submission: about 1 second to compile plus 20 cases at up to 1 second each. Worst case is near 20 CPU seconds, typical 3 to 5.
- Workers: 200 per second times 4 seconds is 800 concurrent runs, or 200 machines at 4 runs each.
- Storage: 150,000 submissions at about 5 KB of source is under 1 GB per contest.

The hard part is not storage or request volume, both small. It is CPU seconds arriving in a spike. That rules out running code inside the API process and forces a queue in front of a worker pool that scales up before a contest.

## 3. API

- `POST /submissions` with `{ problemId, language, sourceCode, contestId? }` returns `{ submissionId, status: "queued" }` immediately.
- `GET /submissions/{id}` returns `{ status, verdict?, casesPassed, totalCases, cpuTimeMs, memoryKb }`.

The submit call never blocks on judging. The client polls the status endpoint every second or two, or the server pushes the verdict over a WebSocket (see [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md)). Polling is simpler here.

## 4. Data model

```
submissions:  id (PK) | user_id | problem_id | contest_id | language | source_ref | status | verdict | cpu_ms | memory_kb
test_cases:   problem_id, case_no (PK) | input_ref | expected_ref | time_limit_ms | checker_type
case_results: submission_id, case_no (PK) | verdict | cpu_ms
```

Access patterns: one submission by id, submissions by user or by contest problem, all cases for one problem. These are key and range lookups with no joins, so a relational table with indexes on `user_id` and `(contest_id, problem_id)` is enough. Source and test files live in object storage, referenced by the rows. See [SQL vs NoSQL](../cheat-sheets/sql-vs-nosql.md).

## 5. The sandbox and the resource limits

The core mechanism is running a stranger's program so that it can only read input and write output. Three isolation options come up:

| Option | Startup | Isolation | Notes |
|--------|---------|-----------|-------|
| Process with seccomp and cgroups | Milliseconds | Medium: shares the host kernel | Classic judge sandboxes |
| Container per run | Tens to hundreds of milliseconds | Medium: shares the kernel | Easy toolchain packaging |
| MicroVM such as Firecracker | About 100 to 200 milliseconds | Strong: own guest kernel | Pre-booted pools hide the cost |

The default to propose: a container image per language for packaging, each submission judged inside its own microVM. A shared kernel is a single point of failure for isolation, and a judge is the one workload where someone is actively searching for that failure.

Whichever boundary you pick, the limits inside it are the same:
- CPU time, measured by the kernel for the process group, as the primary clock.
- Wall time at about twice the CPU limit, to catch programs that sleep.
- Memory through a cgroup limit, reported as memory limit exceeded.
- Process count capped at a small number, which defeats fork bombs.
- No network, a read-only filesystem except a quota-limited temporary directory, and no path to the test files.

Compile and run are separate steps with separate limits. Compilation runs once. Each test case then runs the binary as a fresh process group in the same microVM, temporary directory wiped between cases, input on standard input, output captured to a size-capped file. A new microVM per case would add seconds to every submission.

Output comparison has three shapes. Exact comparison after trimming whitespace is the default. Tolerant comparison allows a small floating point error or any line order. A special judge is a checker program shipped with the problem that reads the input and both outputs, for problems with many valid answers.

## 6. High-level design

```mermaid
flowchart TB
    C[Client] --> API[Submission API]
    API --> DB[(Submissions DB)]
    API --> OS[(Object Storage<br/>source and tests)]
    API --> Q[Priority Queue]
    Q --> W[Judge Workers]
    W --> SB["Sandbox pool<br/>compile, then run"]
    OS -.->|test cache| W
    W -->|verdict and case results| DB
    API -->|poll or push| C
```

- Submission API: validates size and language, stores the source, publishes a job. See [message queues](../patterns/message-queues.md).
- Priority queue: contest jobs rank above practice jobs, and rapid resubmissions by one user are capped. See [rate limiting](../patterns/rate-limiting.md).
- Judge workers: pull one job at a time, acknowledge it after the verdict is stored, and cache test data by problem version.
- Sandbox pool: a few pre-booted microVMs per worker, each destroyed after one submission and replaced in the background.
- Submissions DB: holds the per-case results and the final verdict, read by the status endpoint.

The path that matters most is one submission moving to a verdict:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Queue
    participant W as Worker
    C->>A: POST /submissions
    A->>Q: enqueue
    A-->>C: submissionId
    Q->>W: deliver
    Note over W: compile in sandbox
    loop each case
        Note over W: run with limits
    end
    Note over W: write verdict to DB
    W->>Q: ack
    C->>A: GET /submissions/id
    A-->>C: verdict from DB
```

Name two things as you draw it: the job is acknowledged only after the result is written, and the loop stops at the first failing case, which saves most of the CPU budget on wrong answers.

## 7. Bottlenecks and trade-offs

- Isolation strength vs startup cost: a microVM is safer and slower to start. Pre-warmed pools recover most of the latency.
- Throughput vs fairness: a strict global first-in queue is fair and is itself a bottleneck. Partition the queue by contest and keep priority within each partition.
- Backlog at contest start: show queue position and apply [backpressure](../patterns/backpressure.md) rather than dropping jobs.

The most common follow-up is how to keep timing fair across machines. One instance type for all judging removes most variance. Pin each run to a core and measure CPU time rather than wall time, which removes noise from neighbors and I/O. Grant slower languages a multiplier on the limit, and rerun a result that lands within a few percent of the limit before finalizing it.

## The deep dives to expect

**How do you protect against a fork bomb or a disk fill?** The process cap stops a fork bomb at a few processes. The temporary directory has a size quota, standard output is truncated, and the rest of the filesystem is read-only. The kernel enforces every limit.

**Could a contestant read the test data?** The sandbox sees one input on standard input and nothing else. A program can still leak what it read through its verdict, for example by looping forever when the first byte is a 1. Showing only the overall verdict and capping resubmissions keeps that channel to a few bits per submission.

**What happens when a worker crashes?** The job was not acknowledged, so the queue redelivers it after a visibility timeout. Workers send [heartbeats](../patterns/heartbeats.md), so a stalled machine is replaced. Results are keyed by submission id, so a rerun is safe.

**How do you change test data after a contest?** Version the test set. A rejudge enqueues every affected submission at low priority with the new version, and the leaderboard updates from the new results.

## Related pages

- The queue that absorbs the spike: [message queues](../patterns/message-queues.md).
- The same worker and sandbox shape for deployments: [design a code deployment system](design-code-deployment-system.md).
- Arbitrary code as a managed service: [design Amazon Lambda](design-amazon-lambda.md).

## Go deeper

- Full worked solution: the chapter [Designing Code Judging System](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-code-judging-system-like-leetcode?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-code-judging-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-code-judging-system), a 6-step walkthrough.
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-code-judging-system)
