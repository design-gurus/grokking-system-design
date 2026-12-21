# Design a notification system

> A service that sends notifications to users across multiple channels (push, email, SMS, in-app) reliably and at scale.

This question grades how you handle other people's failures. Generating a message is easy; sending millions through providers that rate limit you, time out, and go down is the work. The interviewer wants queues that isolate channels, retries that do not double send, and a plan for an hour-long provider outage.

## 1. Requirements

**Functional**
- Send notifications over several channels: push, email, SMS, in-app.
- Support templates and personalization per channel and locale.
- Respect user preferences, opt-outs, and quiet hours.
- Track whether each notification was sent, delivered, or failed.

**Non-functional**
- High throughput (large fan-out events).
- Reliable delivery with retries: at-least-once, with duplicates suppressed.
- Asynchronous; sending must not block the caller.
- A one-time passcode (OTP) must arrive within seconds even under heavy marketing traffic.

Worth agreeing out loud: the service does not own the last step. Apple and Google deliver push, carriers deliver SMS, mail servers deliver email. You can guarantee only that a provider accepted the message.

## 2. Estimation

Assume 100 million daily active users and 5 notifications per user per day.
- Volume: 500 million per day, roughly 5,800 per second on average.
- Peak: a 5x burst around a popular event gives about 30,000 per second.
- Channel mix: push 60 percent, email 30 percent, SMS 10 percent.
- Outage backlog: a push provider down for 30 minutes at peak leaves 18,000 messages per second (60 percent of 30,000) waiting. Over 1,800 seconds that is 32 million messages, 32 GB at 1 KB each.

The numbers force two things. A 30,000 per second peak against slow external calls rules out a synchronous service; the design must be queue-driven. And a 32 GB backlog from one outage must not sit in a shared queue, or one dead provider stalls every channel.

## 3. API

- `POST /notifications` with `{ idempotencyKey, userId, type, payload, channels? }` returns `{ notificationId, status: "accepted" }`.
- `GET /notifications/{id}` returns the per-channel status: queued, sent, delivered, or failed.
- `PUT /users/{id}/preferences` sets allowed channels, quiet hours, and opt-outs per notification type.

The caller supplies the idempotency key, because only the producer knows two requests describe the same event. See [idempotency](../patterns/idempotency.md).

## 4. Data model

```
notifications: id (PK) | idempotency_key (unique) | user_id | type | priority | payload | created_at
deliveries:    notification_id | channel | provider_msg_id | status | attempts | updated_at
devices:       token (PK) | user_id (indexed) | platform | last_seen | valid
preferences:   user_id (PK) | channel_opt_in | type_opt_in | quiet_hours | locale
```

The hot path is all point lookups: preferences by user, devices by user, one delivery insert per channel. No joins, no range scans, so a key-value or wide-column store fits `deliveries`, the largest table. Analytics runs on a warehouse copy of delivery events, not the hot store.

## 5. One queue per channel, with a priority lane

| Approach | How | Trade-off |
|----------|-----|-----------|
| One shared queue | All channels in one topic | Simple, but a slow SMS provider holds up push and email behind it |
| One queue per channel | A topic and worker pool per channel | An outage fills only its own queue; other channels continue |
| Per channel and per priority | Each channel split into a transactional lane and a bulk lane | An OTP never waits behind a campaign; more topics to run |

The default is the third option. A queue is a buffer between two speeds, and each provider has its own speed. Sharing a buffer couples their failures; splitting by channel decouples them. Splitting again by priority protects the messages whose lateness costs the most: a passcode that arrives after the login form timed out is useless.

Each worker pool is sized to the provider's rate limit, not to the backlog. Workers retry with exponential backoff and a cap of a few attempts; a message that still fails goes to a dead-letter queue (a holding topic for inspection or replay). A [circuit breaker](../patterns/circuit-breaker.md) stops workers from calling a provider that is already down.

## 6. High-level design

```mermaid
flowchart TB
    P[Producer services] --> API[Notification API]
    API --> CK["Checks: dedup, preferences,<br/>rate limit, template"]
    CK --> R[Channel router]
    R --> QP[("Push queue<br/>priority and bulk")]
    R --> QS[("SMS queue<br/>priority and bulk")]
    R --> QE[("Email queue<br/>priority and bulk")]
    QP --> WP["Push workers<br/>retry, then dead-letter"] --> APNS[APNs or FCM]
    QS --> WS["SMS workers<br/>retry, then dead-letter"] --> SMSP[SMS provider]
    QE --> WE["Email workers<br/>retry, then dead-letter"] --> MAIL[Email provider]
    WP --> T[(Delivery tracking)]
    WS --> T
    WE --> T
```

- The API writes the `notifications` row with the idempotency key and returns. A duplicate key returns the existing id and enqueues nothing.
- The checks stage drops opted-out channels, applies quiet hours, and enforces a per-user cap on marketing pushes per day. See [rate limiting](../patterns/rate-limiting.md).
- Templates are rendered in the user's locale before enqueue, so a retry never touches the template store.
- The router writes one message per channel to the right lane. The in-app lane has no provider; its worker writes an inbox row instead.
- Provider callbacks (receipts, bounces, invalid tokens) arrive on a webhook and update `deliveries` and `devices`.

Walk the push path:

```mermaid
sequenceDiagram
    participant S as Producer
    participant A as API
    participant W as Push worker
    participant F as APNs or FCM
    S->>A: POST with idempotency key
    A->>A: dedup, preferences, render
    A->>W: enqueue to a push lane
    A-->>S: 202 accepted, id
    W->>W: pull a batch
    W->>F: send to device tokens
    alt accepted
        F-->>W: message id
        Note over F: delivers when the<br/>device comes online
    else error or timeout
        F-->>W: 5xx or no reply
        W->>W: re-enqueue with backoff
    end
    W->>W: record delivery status
```

The producer waits for a few lookups, one database write and one queue publish, tens of milliseconds, because no provider is called first. And acceptance is not delivery: the device may be offline for hours, so tracking must distinguish "handed to provider" from "delivered."

## 7. Bottlenecks and trade-offs

- Provider rate limits and latency: isolate per channel, size workers to the limit, and let the queue grow as [backpressure](../patterns/backpressure.md) rather than dropping work.
- Fan-out spikes: one event to 10 million followers expands in a worker, never in the API handler.
- Exactly-once is not achievable across a third party. At-least-once plus an idempotency key is the practical answer.

The most common follow-up is a provider down for an hour. The circuit breaker opens, workers stop calling it, and that channel's queue grows to tens of millions while the other channels run unaffected. When it returns, workers drain at its rate limit, and only the capacity above live traffic clears the backlog. With a 20,000 per second limit and average push traffic of about 3,500 per second, the spare 16,500 clears 32 million messages in about 32 minutes. At peak traffic the same backlog would take hours. An OTP carries a time to live and is dropped rather than delivered late.

## The deep dives to expect

**How do you stop a retried producer from double sending?** The idempotency key collides with a unique index when the `notifications` row is written, so a repeat is caught before anything is enqueued. Inside the worker, the provider message id is stored on first success. A crash between the send and that write may still duplicate; that window is what at-least-once means.

**How do you handle invalid device tokens?** A user who uninstalls the app leaves a dead token behind. APNs and FCM answer the send with an unregistered-token error (HTTP 410 from APNs), and the worker marks the device row invalid so it is skipped next time.

**How does an OTP get ahead of a marketing message?** The priority lane has its own worker pool, never shared with bulk traffic. A campaign can fill the bulk lane and the OTP still waits only behind other OTPs. Policy on the notification type, not the caller, assigns priority.

**Where do preferences get checked?** Before enqueue, so opt-outs cost nothing downstream. During a long backlog a worker re-checks a cached preference, because a user who opted out during the outage should not get the message.

## Related pages

- The pattern that carries this design: [message queues](../patterns/message-queues.md).
- The same shape, triggered by time instead of an event: [design a reminder and alert system](design-reminder-alert-system.md).
- The per-user cap in depth: [design a rate limiter](design-rate-limiter.md).

## Go deeper

- Full worked solution: the chapter [Designing Notification Service](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/designing-a-notification-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system), a 9-step walkthrough you can start reading free.
- The same system as microservices: the lesson [Case Study: A Notification System](https://www.designgurus.io/course-play/grokking-microservices-for-system-design-interviews/doc/scenario-a-notification-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system) in [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system).
- The Kafka design: the lesson [Notification System: Requirements and Load](https://www.designgurus.io/course-play/grokking-kafka-and-event-driven-architecture/doc/notification-system-requirements-and-load?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system) in [Grokking Kafka and Event-Driven Architecture](https://www.designgurus.io/course/grokking-kafka-and-event-driven-architecture?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system).
- The API contract: the lesson [Capstone: Design a Live Notification API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-live-notification-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system).
- Practice live: [Mock interviews](https://www.designgurus.io/mock-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system)
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-notification-system)
