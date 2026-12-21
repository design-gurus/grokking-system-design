# Design a reminder and alert system

> Fire reminders at their scheduled time, at scale, reliably, even for millions of pending reminders.

The grading is about the scheduler underneath, which must find the few reminders due right now among hundreds of millions that are not, and fire each once. Expect the round to go to the race between two workers, the race between a fire and a cancel, and the top of the hour.

## 1. Requirements

**Functional**
- Schedule a reminder to fire at a future time, once or on a recurring rule.
- Deliver it through one or more channels (push, email, SMS, in-app).
- Support cancel and update of a pending reminder.

**Non-functional**
- Fire close to the scheduled time. A few seconds late is acceptable, a minute is not.
- Reliable (do not drop reminders). A fire may be retried but never lost.
- No duplicate fires that the user can notice.
- Scale to millions of pending reminders.

Worth agreeing out loud before you design: the precision target, because it sets the polling interval. The store and the queue only promise at-least-once, so "exactly once" has to come from an idempotent send. Delivery itself belongs to the [notification system](design-notification-system.md); this question ends where the message leaves the scheduler.

## 2. Estimation

Assume 50 million users with an average of 10 pending reminders each.
- Stored reminders: 500 million. At about 300 bytes each, roughly 150 GB, which a sharded database holds.
- Fires: assume 100 million per day, so about 4.2 million per hour and roughly 1,200 per second on average.
- Hot minute: reminders cluster on round times. If a third of an hour's fires land in its first minute, that is 1.4 million in 60 seconds, about 23,000 per second, nearly 20 times the average.
See the [estimation cheat sheet](../cheat-sheets/estimation.md) for the reference numbers.

The numbers rule out a single scheduler process and any design in which the scheduler reads the whole table. The pressure is the hot minute, not the average: 9:00 AM arrives once per time zone, every hour.

## 3. API

- `POST /reminders` with `{ userId, message, fireAt, timeZone, recurrence?, channels[] }` returns `{ reminderId, nextFireAt }`.
- `PATCH /reminders/{id}` with any of `{ message, fireAt, recurrence, channels }` returns the reminder with a new version number.
- `DELETE /reminders/{id}` cancels a pending reminder.

## 4. Data model

```
reminders: reminder_id (PK) | user_id | message | local_time | time_zone | recurrence | channels | version | status
schedule:  shard | due_at | reminder_id | occurrence_no | version | claimed_by | claimed_until | status   (indexed on shard, due_at)
```

The `reminders` table is the authoritative record. The `schedule` table holds one row per upcoming occurrence, in UTC. The scheduler scans a narrow range of `due_at` within its own shards and nothing else, so that index is the entire hot path. See [database indexing](../patterns/database-indexing.md). Time is stored as local wall-clock plus zone, and the UTC `due_at` is derived from it, for the reason given in section 7.

## 5. The scheduler: finding what is due

| Approach | How it finds due items | Cost and risk |
|----------|------------------------|---------------|
| Poll a `due_at` index every second | `SELECT ... WHERE due_at <= now AND claimed_by IS NULL` | Simple and durable. Workers contend on one hot index range |
| Time-bucketed partitions (one per minute) | Each worker owns some buckets and loads the current one | Spreads load. Edits that move a reminder between buckets need care |
| Delayed message queue | Publish with a delay and let the broker hold it | Least code. Delay is capped, cancels are hard, the broker becomes the store of record |
| Hierarchical timing wheel | In-memory slots advanced by a tick | Constant-time insert and fire. Memory only, so it needs the database for recovery |

The default to argue for is the bucketed table with a short-range poll. Once a second, a worker reads the rows in its shards with `due_at` up to now, which is a short index range because the table is partitioned by minute. A poll every second also picks up a reminder edited into the current minute.

**Partitioning the scan.** Split each minute bucket into N shards by hash of the reminder id, and lease shards to workers through a coordinator. Each worker scans only its own shards, so adding workers divides the hot minute. A worker that misses its heartbeat loses its shards.

**Claiming a due row.** Two workers may see the same row during a handover. The fix is a conditional update:

```sql
UPDATE schedule SET claimed_by = :worker, claimed_until = now + 30s
WHERE reminder_id = :id AND occurrence_no = :n
  AND (claimed_by IS NULL OR claimed_until < now);
```

Only the worker whose update changed one row may fire, and the lease expiry lets a crashed worker's claim be retaken. See [distributed locking](../patterns/distributed-locking.md).

**Exactly once.** A worker may send and then crash before marking the row done. So the send carries an idempotency key of `reminder_id:occurrence_no:version`, and the notification system drops a repeat. The version is in the key so that a reminder moved after a racing fire still fires at its new time. See [idempotency](../patterns/idempotency.md).

**Recurring reminders.** Store the rule, not the future rows. After each fire, compute the next occurrence from the rule and the local time, and in one transaction mark the row done and insert the next one with `occurrence_no + 1`. A crash before that transaction is repaired by the lease retake and the idempotency key.

## 6. High-level design

```mermaid
flowchart TB
    C[Client] --> API[Reminder API]
    API --> R[(Reminders)]
    API --> S[("Schedule, by minute")]
    Coord[Shard coordinator] --> W1[Worker 1]
    Coord --> W2[Worker 2]
    W1 -->|poll own shards| S
    W2 -->|poll own shards| S
    W1 -->|idempotency key| Q[Delivery queue]
    W2 -->|idempotency key| Q
    Q --> N[Notification system]
    W1 -->|next occurrence| S
```

- Reminder API: converts local time plus zone into the first UTC `due_at`, writes both tables in one transaction.
- Shard coordinator and workers: shards are leased to workers, which poll their shards each second, claim each due row, publish, and write the next occurrence.
- Delivery queue and notification system: fan out to channels, retry per channel, drop repeats by key. See [message queues](../patterns/message-queues.md).

One reminder from creation to handoff, after the user has posted it as 9:00 local:

```mermaid
sequenceDiagram
    participant A as API
    participant DB as Schedule
    participant W as Worker
    participant N as Notifier
    A->>DB: insert both rows
    Note over W: poll shards each second
    W->>DB: claim, 30 s lease
    DB-->>W: 1 row updated
    W->>N: send, idempotency key
    N-->>W: accepted
    W->>DB: done, insert next
    N->>N: push at 9:00
```

## 7. Bottlenecks and trade-offs

- Precision vs cost: a one-second poll over a minute-wide bucket gives second-level timing at a small read cost.
- Backlog after an outage: decide per reminder type. A medication alert fires late with a "this was due at" note; a meeting reminder older than the meeting is skipped.
- Cancel or edit racing a fire: the edit increments `version` and rewrites the schedule row. The worker re-reads the reminder after claiming and skips if the version is stale or the status is canceled.

The most common follow-up is daylight saving time. Store the user's wall-clock time and zone, and compute each UTC `due_at` from them at scheduling time. A 9:00 AM reminder then stays at 9:00 AM when clocks change, because the next occurrence is derived fresh after each fire. Storing a UTC instant and adding 24 hours would drift by one hour twice a year. A wall-clock time skipped on the spring change day fires at the next valid instant; one repeated in the fall fires once, on the first.

## The deep dives to expect

**Why not a priority queue in memory?** It is the right structure for the next minute and the wrong store of record. Memory is lost on restart.

**How do you handle an edit into the current minute?** The API writes a new schedule row and tombstones the old one. A worker finds the old row stale on claim.

**What if the notification system is slow?** The claim lease expires, another worker retries, and the idempotency key absorbs the repeat. Apply [backpressure](../patterns/backpressure.md) through a bounded queue so one slow channel does not stall the rest.

**How does a calendar product differ?** A calendar owns events with attendees and recurrence exceptions. This system is the alarm underneath it.

## Related pages

- The general form of this problem, with dependencies and retries: [design a distributed job scheduler](design-distributed-job-scheduler.md).
- Where the fired reminder goes next: [design a notification system](design-notification-system.md).
- The guarantee the whole design rests on: [idempotency](../patterns/idempotency.md).

## Go deeper

- Full worked solution: the chapter [Designing Reminder Alert System](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-a-reminder-alert-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reminder-alert-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reminder-alert-system), a 7-step walkthrough.
- The Redis design: the lesson [Delayed Jobs and Scheduling](https://www.designgurus.io/course-play/grokking-redis/doc/45-delayed-jobs-and-scheduling?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reminder-alert-system) in [Grokking Redis](https://www.designgurus.io/course/grokking-redis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reminder-alert-system).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reminder-alert-system)
