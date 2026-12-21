# Design Twitter

> A microblogging service where users post short messages (tweets) and see a timeline of tweets from accounts they follow.

Nobody fails this question on tweet storage. The interviewer grades how you build the home timeline: push each tweet into follower timelines at write time, assemble it at read time, or mix the two. The arithmetic matters too: one account can turn a single write into fifty million.

## 1. Requirements

**Functional**
- Post a tweet, optionally with media.
- Follow and unfollow users.
- View a home timeline of recent tweets from followed accounts, newest first, paged.
- Delete a tweet.

**Non-functional**
- Very read-heavy: timeline loads far outnumber tweets.
- Low-latency timeline: the first page returns in tens of milliseconds.
- Eventual consistency is fine. A tweet may appear a few seconds late.

Worth agreeing out loud: the timeline is a chronological list of tweet ids, with ranking as a later stage on top. A post from an account with fifty million followers is a normal event, not an edge case.

## 2. Estimation

Assume 200 million daily active users, 100 million tweets per day, and an average of 200 followers per account.
- Tweet writes: 100 million per day is about 1,200 per second on average.
- Fan-out writes: 100 million tweets times 200 followers is 20 billion timeline inserts per day, about 230,000 per second, roughly 700,000 at a three times peak.
- Timeline reads: 200 million users loading the timeline 10 times a day is 2 billion reads, about 23,000 per second.
- Timeline cache: 200 million users holding up to 800 tweet ids at 8 bytes is about 1.3 TB of ids.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

Say what the numbers force. Tweet writes are easy. Fan-out writes at hundreds of thousands per second are the real write load, two orders of magnitude above the tweet rate, affordable only because each insert is a small id appended to an in-memory list. The cache size forces sharding and a per-user cap.

## 3. API

- `POST /tweets` with `{ text, mediaIds? }` returns `{ tweetId, createdAt }`.
- `GET /timeline?cursor=&limit=20` returns a page of hydrated tweets and the next cursor.
- `POST /follow/{userId}` and `DELETE /follow/{userId}`.
- `DELETE /tweets/{tweetId}`.

The cursor is a tweet id. Ids are time ordered, so paging stays stable while new tweets arrive.

## 4. Data model

Three stores, three access patterns:

```
tweets      tweet_id (PK, time ordered) | user_id | text | media_ids | created_at | deleted
follows     follower_id | followee_id   (indexed both ways)
timelines   user_id -> [tweet_id, ...]   capped list, newest first
```

- The tweet store is written once and read by id, 20 to 50 ids per page. Partition by tweet id. See [sharding](../patterns/sharding-partitioning.md).
- The user graph store answers two questions: who does this user follow (for pulling), and who follows this user (for pushing). Keep two adjacency lists.
- The home timeline cache is a list of tweet ids per user, in memory, capped near 800 entries. Hydrating ids into tweets at read time keeps lists small and makes deletes a tweet-store concern.

Nothing joins across stores on the hot path, so each is a sharded NoSQL store scaled on its own.

## 5. Building the home timeline

| Approach | Write amplification | Read latency | Best for |
|----------|---------------------|--------------|----------|
| Fan-out on write (push) | One insert per follower: 200 on average, 50 million at worst | One cache read, single-digit milliseconds | Normal accounts |
| Fan-out on read (pull) | One insert into the tweet store | Merge 200 followee reads, tens to hundreds of milliseconds | Huge followings |
| Hybrid | Push below a follower threshold, pull above it | One cache read plus a few celebrity lookups | The realistic answer |

The default is the hybrid. Push is affordable at 200 inserts per tweet. It fails at the tail: when an account with 50 million followers posts, 50 million inserts have to be written. If the workers manage one million inserts per second, that takes 50 seconds, and every ordinary tweet queued behind it waits.

So the service marks accounts above a threshold (hundreds of thousands or a million followers) as not fanned out. Their tweets go only to the tweet store. At read time, the timeline service reads the pushed list, fetches the latest tweets from the marked accounts the user follows, and merges by tweet id. The pull cost is bounded because almost nobody follows more than a few dozen such accounts.

Ranking is a separate stage: the stored list stays chronological, and a ranking service re-orders the merged candidates per request, so a model change never rewrites 200 million lists.

## 6. High-level design

```mermaid
flowchart TB
    Client[Client] --> LB{{Load Balancer}}
    LB --> API[API Servers]
    API -->|write| TS[(Tweet Store<br/>sharded by tweet id)]
    API -->|publish tweet event| MQ[[Fan-out Queue]]
    MQ --> FO[Fan-out Workers]
    FO --> G[(User Graph Store)]
    FO -->|append ids| TLC[("Timeline Cache<br/>ids per user, capped")]
    API -->|read| TLS[Timeline Service]
    TLS --> TLC
    TLS -->|pull celebrity tweets,<br/>hydrate ids| TS
    TLS --> RK[Ranking Service]
    API -->|upload| OBJ[(Object Storage)]
    OBJ --> CDN[CDN]
```

- API servers assign a time-ordered id, write the tweet, and publish an event to the [fan-out queue](../patterns/message-queues.md).
- Fan-out workers read the follower list and append the tweet id to each follower's list, trimming to the cap.
- The timeline cache is a sharded in-memory store of id lists, partitioned by user id. See [caching](../patterns/caching.md).
- The timeline service reads the list, pulls from non-fanned-out accounts, merges, ranks, and hydrates ids through a cache in front of the tweet store.
- Media bypasses these stores: clients upload to object storage, and a [CDN](../patterns/cdn.md) serves the bytes.

The path that matters most is a tweet traveling into follower timelines:

```mermaid
sequenceDiagram
    participant U as Author
    participant A as API Server
    participant W as Fan-out Worker
    participant C as Timeline Cache
    U->>A: POST /tweets
    Note over A: mint id, write tweet
    A->>W: tweet event, via the queue
    A-->>U: 201 Created
    Note over W: read follower ids<br/>from the graph store
    loop each follower batch
        W->>C: append id, trim to cap
    end
    Note over W,C: Skipped when the author<br/>is marked as a celebrity
```

Posting returns as soon as the tweet is stored and queued, so a fan-out backlog means late tweets, never failed posts.

## 7. Bottlenecks and trade-offs

- The high-follower fan-out problem, solved by the hybrid model and the threshold.
- Push write cost against pull read cost; the follower threshold sets the balance.
- Hot shards in the timeline cache. Partition by user id with [consistent hashing](../patterns/consistent-hashing.md).

The most common follow-up is timeline consistency: a tweet shows up late, out of order, or on one refresh and not the next. Late is the normal case. Out of order happens when two workers append to one list in the wrong order; sort the page by tweet id at read time. Appearing and disappearing comes from reading two different cache replicas; pin each user's reads to one replica.

## The deep dives to expect

**What exactly happens when a user with 50 million followers posts?** The tweet is stored and the event is queued. The fan-out worker sees the celebrity flag and does nothing. Every follower's next timeline read pulls that account's recent tweets and merges them in. Fifty million writes became one extra lookup per read, served from a hot cache.

**How do you delete a tweet that is already in millions of timelines?** Mark the tweet deleted in the tweet store, and have hydration drop any id whose tweet is missing or deleted. Lists shrink on their own as new tweets push old ids past the cap.

**What if the timeline cache loses a shard?** Timelines are derived data. Rebuild a user's list on demand by pull: read their followees, fetch recent tweets, and write the merged list back.

**Where does ranking sit?** After the merge and before the page is hydrated for the client. The ranking service scores a few hundred chronological candidates per request and returns the top 20.

## Related pages

- The decision that carries this design: [push vs pull feeds](../cheat-sheets/push-vs-pull-feeds.md).
- Time-ordered ids for cursors and merging: [design a unique ID generator](design-unique-id-generator.md).
- The same feed with heavier media: [design Instagram](design-instagram.md).

## Go deeper

- Full worked solution: the lesson [Designing Twitter](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-twitter?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter).
- The timeline on its own: the lesson [Design Twitter Timeline](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-twitter-timeline?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter).
- The API contract: the lesson [Capstone: Design the Twitter API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-the-twitter-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter).
- The Kafka design: the lesson [Activity Feed: Requirements and Load](https://www.designgurus.io/course-play/grokking-kafka-and-event-driven-architecture/doc/activity-feed-requirements-and-load?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter) in [Grokking Kafka and Event-Driven Architecture](https://www.designgurus.io/course/grokking-kafka-and-event-driven-architecture?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter).
- Practice live: [Mock interviews](https://www.designgurus.io/mock-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-twitter)
- The client side of this design: [Design a news feed](https://github.com/design-gurus/frontend-system-design-interview/blob/main/questions/design-a-news-feed.md), in the free Frontend System Design Interview guide
- The mobile client for this design: [Design a news feed app](https://github.com/design-gurus/mobile-system-design-interview/blob/main/questions/design-a-news-feed-app.md), in the free Mobile System Design Interview guide
