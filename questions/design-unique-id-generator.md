# Design a unique ID generator

> Generate globally unique IDs at high throughput, ideally roughly sortable by time, with no collisions.

This question is short on components and long on reasoning. The interviewer grades whether you can explain why the obvious answer (a database counter) stops working, and whether you can lay out 64 bits and defend every field. The clock is the hard part.

## 1. Requirements

**Functional**
- Return a new id on every call, from any node.
- Ids are unique across all nodes, with no coordination on the hot path.
- Ids are roughly ordered by creation time.
- Ids fit in 64 bits, so they store as a native integer.

**Non-functional**
- Latency well under a millisecond, since every write waits on this.
- High throughput: tens of thousands of ids per second, with headroom.
- No single point of failure: losing one generator node must not stop writes.

Worth agreeing out loud: "unique" means unique forever, because ids end up in URLs, logs and foreign keys, and "roughly ordered" means two ids from the same millisecond need no agreed order.

## 2. Estimation

Assume 10,000 posts, likes and comments per second at peak.
- Throughput: 10,000 ids per second at peak. Plan for 10x, so 100,000 per second, or 5,000 per second on each of 20 nodes.
- Latency: a round trip inside a data center costs about half a millisecond. Generating locally costs microseconds.
- Storage: a 64-bit id is 8 bytes; a 128-bit UUID is 16, repeated in every index that points at the row.

These numbers lead to one conclusion. 100,000 ids per second is too many to ask one database for, and a round trip per id would add half a millisecond to every write. So generation must happen on the node that needs the id. The storage line matters at billions of rows.

## 3. API

- `nextId()` as a library call inside the application process, the usual choice because it removes the network hop.
- `GET /ids` returns `{ id }`, a 64-bit integer, if the generator runs as a separate service.

## 4. Data model

The generator stores almost nothing. Its state is three integers in memory per node; one small table needs durability:

```
generator state:  machine_id  |  last_timestamp_ms  |  sequence
machine table:    machine_id (PK)  |  node_name  |  lease_expires_at
```

The access pattern is one lookup at startup and a periodic lease renewal. A coordination service such as [ZooKeeper](../deep-dives/zookeeper-coordination.md) is the common choice because it offers leases and ephemeral nodes.

## 5. Choosing the id scheme

A database auto-increment column gives unique, ordered ids, and one writer: every insert waits on one counter. Shard that database and each shard starts its own counter at 1, so two shards produce the same id for different rows. Offsets fix the collision (shard one issues odd ids, shard two even) but freeze the shard count. See [sharding](../patterns/sharding-partitioning.md).

| Approach | How it works | Trade-off |
|----------|--------------|-----------|
| UUID v4 | 122 random bits per id, generated locally | No coordination, but 128 bits and no time order |
| Ticket server | One database row incremented per id or per batch | Ordered and simple, but a central dependency |
| Multi-master with offsets | Each database increments by N from a different start | No central server, but the master count is frozen |
| Pre-allocated ranges | A central service hands each node a block of ids | Few central calls, but no time order across nodes |
| Snowflake style | 64 bits of timestamp, machine id and sequence | Local, ordered, compact, but needs machine ids and clock care |

The default is the Snowflake layout, because it meets all four functional requirements locally. The bits:

- 1 sign bit, left at zero so the id stays positive.
- 41 bits of milliseconds since a custom epoch. 2^41 is about 2.2 trillion milliseconds, about 69 years.
- 10 bits of machine id, so 2^10 = 1,024 generators.
- 12 bits of sequence, so 2^12 = 4,096 ids per machine per millisecond.

One machine can issue 4,096 ids per millisecond, about 4 million per second, and the fleet of 1,024 machines about 4 billion per second. The requirement was 100,000 per second, so the layout has headroom of several orders of magnitude.

**Why time order matters.** A B-tree index stores keys sorted on pages. When new keys always land at the right edge, each insert touches the same few pages, which stay in memory. Random keys land anywhere, so inserts pull cold pages from disk and split them. See [database indexing](../patterns/database-indexing.md) and [B-tree vs LSM tree](../cheat-sheets/b-tree-vs-lsm-tree.md).

**The clock problem.** If the time daemon steps the clock backward by 50 milliseconds, the generator sees a timestamp it has already used, and the sequence may repeat. So it remembers the last timestamp it issued:

```mermaid
flowchart TD
    A["nextId() called"] --> B{"now earlier than last_ts?"}
    B -->|yes, small gap| C["Wait until now reaches last_ts"]
    B -->|yes, large gap| D["Refuse: raise an error"]
    B -->|no| E{"now equal to last_ts?"}
    C --> E
    E -->|yes| F{"sequence at 4,095?"}
    F -->|yes| G["Spin until the next millisecond"]
    F -->|no| H["sequence plus 1"]
    E -->|no| I["sequence = 0, last_ts = now"]
    G --> I
    H --> J["Pack 41 + 10 + 12 bits"]
    I --> J
```

## 6. High-level design

```mermaid
flowchart TB
    Client[Client] --> LB{{Load Balancer}}
    LB --> App["App Servers<br/>each with an embedded generator"]
    App -->|insert row with id| DB[(Sharded Database)]
    App -.->|lease machine id at startup| Coord["Coordination Service"]
    Coord -.->|renew lease| App
    NTP["Time Source"] -.->|sync clock| App
```

- The generator is a library inside each application server.
- The coordination service leases machine ids. A node leases a free id at startup, renews it on a timer, stops issuing ids if a renewal fails, and does not start if none is free.
- The time source keeps clocks within a few milliseconds; they need only move forward.

The path that matters has no arrows. A call to `nextId()` reads the clock, compares it with the last timestamp, increments a counter and packs 64 bits. The only network calls are the lease and its renewal.

## 7. Bottlenecks and trade-offs

- Machine id exhaustion: 10 bits is 1,024 generators. Containers that restart often consume ids unless leases expire fast. See [heartbeats](../patterns/heartbeats.md).
- Clock dependence: a virtual machine migration or a bad time step moves the clock backward. [Logical clocks](../patterns/logical-clocks.md) avoid wall time, at the cost of time order.
- Information leakage: a Snowflake id reveals creation time, and an auto-increment id reveals the total count, so a competitor can read order volume from two order numbers a day apart. If that matters, show users a random token instead.

The ticket server deserves the expanded answer, because interviewers raise it as the simpler option. It is one database row, incremented in a transaction, and it gives strictly increasing ids. It is also a single point of failure: when it is down, no write anywhere proceeds. The common fix runs two ticket servers, one issuing odd numbers and one even, with clients failing over. Losing one server then halves capacity instead of stopping writes. Propose it for a few hundred writes per second in one data center.

## The deep dives to expect

**Why not just use UUIDs?** UUID v4 is random, so every insert lands on a random B-tree page, and at scale that means a disk read per write. It is also twice the size of a 64-bit id. UUID v7 puts a millisecond timestamp first, which restores the order, but still costs 128 bits.

**What happens when the clock moves backward?** The generator compares the current time with the last timestamp it used. For a small gap it sleeps until the clock catches up; for a large gap it raises an error and the caller retries on another node.

**How does a new node get a machine id?** It leases an unused id from the coordination service and refuses to start if none is free. Static configuration works for a small, fixed fleet, and fails when someone copies a config file to a new machine.

**What if one machine needs more than 4,096 ids in a millisecond?** It waits for the next millisecond, which caps one machine near 4 million ids per second. If that is a real limit, move bits from the machine field to the sequence.

## Related pages

- The index behavior that makes time order worth having: [database indexing](../patterns/database-indexing.md).
- Where the ids go, and why shards need them: [sharding and partitioning](../patterns/sharding-partitioning.md).
- A system that needs exactly this generator for its short codes: [design TinyURL](design-tinyurl.md).

## Go deeper

- Full worked solution: the chapter [Designing Unique ID Generator](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-unique-id-generator?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-unique-id-generator) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-unique-id-generator), an 8-step walkthrough you can start reading free.
- The concept behind it: the lesson [How Do Snowflake‑Style IDs Work (Timestamp, Worker, Sequence), and What Problems Do They Solve?](https://www.designgurus.io/course-play/grokking-scalable-systems-for-interviews/doc/how-do-snowflakestyle-ids-work-timestamp-worker-sequence-and-what-problems-do-they-solve?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-unique-id-generator) in [Grokking Scalable Systems for Interviews](https://www.designgurus.io/course/grokking-scalable-systems-for-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-unique-id-generator).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-unique-id-generator)
