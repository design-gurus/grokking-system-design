# Design a likes counter (YouTube)

> Count likes for billions of items at very high write rates, with near real-time, approximately accurate reads.

This question looks like a single integer, and that is the trap. The interviewer grades how you handle one video receiving thousands of likes per second, how you make each user count once, and how honest you are about a slightly stale total.

## 1. Requirements

**Functional**
- A signed-in user can like a video and remove the like (unlike).
- Show the like count next to every video.
- Show the viewer their own like state immediately after they tap.

**Non-functional**
- Very high write throughput, with extreme skew toward a few hot videos.
- Reads outnumber writes and must return in tens of milliseconds.
- The displayed total may lag by a few seconds. See [strong vs eventual consistency](../cheat-sheets/strong-vs-eventual-consistency.md).
- No accepted like may be lost or counted twice.

Worth agreeing out loud: the viewer's own like state must be exact and instant, but the public total need not be. Separating those two paths is most of the design.

## 2. Estimation

Assume 5 billion video views per day and that 3 percent of views produce a like.
- Likes: 150 million per day, about 1,700 per second on average. A peak of 5 times that is roughly 9,000 per second.
- Hot video: a premiere can collect 1 million likes in 10 minutes, about 1,700 per second on one key.
- Per-user like records: 150 million per day at about 32 bytes each is about 4.8 GB per day, or 1.75 TB per year.
- Counters: 1 billion videos at 16 bytes each is about 16 GB, which fits in memory.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

The platform-wide rate is modest; one database cluster can take 9,000 writes per second. The per-key rate is the problem. One row taking 1,700 updates per second is near the ceiling of a row lock, a larger premiere passes it, and the one shard owning that row takes every write while the others sit idle. The numbers force a design that spreads a single video's writes.

## 3. API

- `PUT /videos/{videoId}/like` creates the like for the calling user. A repeat does not count twice.
- `DELETE /videos/{videoId}/like` removes the like, also idempotent.
- `GET /videos/{videoId}/likes` returns `{ count, likedByMe }`; `count` may be a few seconds old, `likedByMe` is exact.

## 4. Data model

```
user_video_like:  (user_id, video_id) PK  |  liked_at
video_like_count: video_id PK             |  count  |  updated_through_window
```

The first table answers "has this user liked this video" and enforces one like per user with its unique key. The second answers "how many likes". Both are primary key lookups with no join or range scan.

Partition `user_video_like` by `user_id`, so a hot video's likes spread across all partitions. The count table is tiny; keep it in a cache (Redis) with a durable copy in a key-value store. See [sharding and partitioning](../patterns/sharding-partitioning.md).

## 5. Counting without a hot row

| Option | How it works | Trade-off |
|--------|--------------|-----------|
| Database row increment | `UPDATE ... SET count = count + 1` per like | Exact and simple, serializes on one row lock for a hot video |
| Sharded counters | N sub-counters per video, pick one at random on write, sum on read | Spreads writes N ways, reads cost N lookups |
| Stream aggregation | Append events to a log, sum per video per window, flush the total | Absorbs any burst, total lags by one window |
| Probabilistic counting | HyperLogLog style sketches | Tiny memory, about 1 percent error on a number users expect to be exact |

The default is stream aggregation, with sharded counters as the fallback for the hottest keys. Each like becomes an event `{ userId, videoId, delta, eventId }` appended to a log (Kafka) partitioned by `videoId`. See [Kafka](../deep-dives/kafka-distributed-messaging.md). An aggregator (Flink or similar) consumes a partition, keeps a running sum per video for a window of about one second, and flushes one delta per video per window to the counter store. A hot video producing 1,700 events per second becomes one write per second. See [Flink](../deep-dives/flink-stream-processing.md).

**Unlike** is the same event with `delta = -1`. The API deletes the per-user row only if it exists, so the event is emitted once, and a sum does not care in which order a like and an unlike arrive.

**Deduplication** happens before the event is produced. The API does a conditional insert into `user_video_like`; if the row exists, the like is a repeat and no event is written. The unique key is the deduplication mechanism. See [idempotency](../patterns/idempotency.md).

**Exactly-once** on the counter comes from an idempotent flush. Windows are cut by event timestamp, so a replay from the last committed log offset rebuilds the same windows. Each flush carries the window id, and the store applies it only if `updated_through_window` is older than that id, so a replayed window is ignored.

## 6. High-level design

```mermaid
flowchart TB
    Client[Client] --> API[Like API]
    API -->|conditional insert| Likes[(user_video_like)]
    API -->|like event| Log["Event log, by video"]
    Log --> Agg[Aggregator<br/>sum per video per window]
    Agg -->|idempotent flush| Store[(Counter store)]
    Store --> Cache[(Count cache)]
    Client -->|read count| Read[Read API]
    Read --> Cache
    Read -->|likedByMe| Likes
```

- Event log: partitioned by video, so one video's events reach one aggregator instance.
- Aggregator: holds in-memory sums for the current window and flushes one delta per video. A key is handled by one task, so a sum needs no lock.
- Counter store and cache: the durable total and the copy the read path serves. See [caching](../patterns/caching.md).
The like path:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant G as Log, aggregator
    participant S as Store, cache
    C->>A: PUT like v1
    A->>A: insert like row if absent
    A->>G: event, delta +1
    A-->>C: 200, likedByMe true
    G->>G: sum window, +1,650
    G->>S: flush, window w
    C->>A: GET likes v1
    A->>S: read count
    S-->>A: 1,201,650
    A-->>C: 1.2M, likedByMe true
```

The client sees its own like the instant the insert returns, because the button state comes from the per-user record, not the total. The total it reads a moment later may not include that like yet, which the rounded display hides.

## 7. Bottlenecks and trade-offs

- Hot video: one log partition absorbs tens of thousands of events per second, so a single video fits.
- Lag: a one-second window means the total is at least one second old; shorter windows cost more flushes.
- Lost events: if the API writes the per-user row but the event append fails, the count never moves. Writing the event first fails the other way when the insert is then rejected as a repeat. Use an outbox row in the same transaction as the like, relayed to the log.
- Display: above 1,000 likes, round the number (1.2K, 1.2M).

The most common follow-up is whether the log is necessary at all, since sharded counters in Redis are simpler. The log earns its place for three reasons. It gives a replayable record, so a wrong counter can be rebuilt by summing events. It decouples the API from the store, so a store outage queues events instead of failing likes. And the same stream feeds trending and recommendation systems.

## The deep dives to expect

**How do you stop a user from liking twice?** The conditional insert on `(user_id, video_id)` is the answer, and it is exact. A retry after a timeout hits the existing row and produces no second event. Deduplicating in the aggregator instead would need every user id for every video in memory.

**What if the aggregator crashes mid-window?** It restarts from the last committed log offset and recomputes the window, and the store ignores the window id it already applied.

**How do sharded counters absorb a hot video?** Keep N counters per video and pick one at random on write. Writes spread N ways and the read sums N values. In the log design the same idea is a random suffix on the partition key, so one video's events spread over several aggregator tasks. Apply it only to hot keys, detected by a rate threshold.

**Why does the viewer see their like instantly while the total lags?** The button reads the per-user row written synchronously; the number reads the aggregated total that lags by a window. One screen mixes two consistency levels, and saying so is the point.

## Related pages

- The same shape, counting a different event: [design an ad click aggregator](design-ad-click-aggregator.md).
- The mechanism that spreads a hot key: [sharding and partitioning](../patterns/sharding-partitioning.md).
- The rule that makes retries safe: [idempotency](../patterns/idempotency.md).

## Go deeper

- Full worked solution: the chapter [Designing YouTube Likes Counter](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/youtube-counter?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-youtube-likes-counter) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-youtube-likes-counter), a 10-step walkthrough you can start reading free.
- The concept behind it: the lesson [String Counters, Objects, and Locks](https://www.designgurus.io/course-play/grokking-redis/doc/22-string-counters-objects-and-locks?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-youtube-likes-counter) in [Grokking Redis](https://www.designgurus.io/course/grokking-redis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-youtube-likes-counter), free to read as a preview.
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-youtube-likes-counter)
