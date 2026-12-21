# Design Reddit

> A community platform with subreddits, posts, nested comments, voting, and ranked feeds.

The drawing is small, and the grade comes from three mechanisms it hides: how a vote becomes a rank, how a nested thread is stored, and how a ranked listing is served without being recomputed per request. The interviewer wants you to separate the write path (votes) from the read path (listings) and defend the lag between them.

## 1. Requirements

**Functional**
- Create posts in communities (subreddits).
- Nested comments (threads), sorted by best, top, or new.
- Upvote and downvote posts and comments, one vote per user per item.
- Ranked feeds (hot, top, new) per subreddit, plus a home feed built from subscriptions.
- Moderators remove posts and comments.

**Non-functional**
- Read-heavy: listing reads outnumber votes by roughly 10 to 1.
- Low-latency feeds, tens of milliseconds from cache.
- Eventual consistency on vote counts is fine; a lag of a few seconds is expected.

Worth agreeing out loud: the displayed vote total is an approximation by design, and a removed comment keeps its place in the thread.

## 2. Estimation

Assume 50 million daily active users, each viewing 20 listing pages and casting 2 votes per day.
- Listing reads: 50 million times 20 is 1 billion per day, about 11,600 per second, and about 35,000 at a 3x peak.
- Votes: 100 million per day, about 1,160 per second, about 3,500 at peak.
- Storage: 500,000 posts at 2 KB is 1 GB per day, 10 million comments at 1 KB is 10 GB, and 100 million vote rows at 50 bytes is 5 GB. About 16 GB per day, close to 6 TB per year.

Thirty-five thousand listing reads per second cannot each sort a subreddit, so rankings are precomputed and a read is a cache lookup. Votes are modest in total, but a popular post can receive hundreds in one second, so scores are recomputed in batches.

## 3. API

- `GET /r/{subreddit}/hot?cursor=...&limit=25` returns ranked posts and a next cursor.
- `POST /posts` with `{ subreddit, title, body }` returns `{ postId }`.
- `POST /votes` with `{ targetId, direction }` where direction is 1, -1, or 0 to remove the vote.
- `GET /posts/{id}/comments?sort=best&cursor=...` returns a page of the thread tree.

## 4. Data model

```
posts     id (PK) | subreddit_id | author_id | title | body | created_at | ups | downs | hot_score | deleted
comments  id (PK) | post_id | parent_id | path | author_id | body | created_at | ups | downs | deleted
votes     user_id, target_id (PK) | direction | created_at
```

Three access patterns carry traffic: ranked post ids by subreddit, the comment tree by post id, and one user's votes on the 25 items on screen. The composite primary key on votes enforces one vote per user per item, and changing a vote updates that row.

Posts and comments partition by post id so one thread lives on one shard, with a secondary index on subreddit and hot score for cache rebuilds. Votes partition by user id so a user's votes for a page are one shard read. See [sharding](../patterns/sharding-partitioning.md).

## 5. Ranking, voting and the thread tree

**The hot score.** Hot ranking is a function of votes and age, computed per post when its votes change:

```
score = ups - downs
hot   = sign(score) * log10(max(|score|, 1)) + created_seconds / 45000
```

The logarithm means the first 10 votes matter as much as the next 90, and 45,000 seconds (12.5 hours) of age is worth one factor of 10 in votes.

**The listing cache.** Each subreddit has a sorted set of post ids keyed by hot score. A listing read fetches 25 ids and hydrates them from the post cache. The home feed merges the top entries from each subscribed subreddit's set. See [push vs pull feeds](../cheat-sheets/push-vs-pull-feeds.md).

**Pagination by cursor.** Rankings move between pages, so an offset of 25 would skip or repeat posts. The cursor is the hot score and id of the last item shown.

**Votes.** A vote is an upsert of the vote row, then an event carrying the old and new direction on a [message queue](../patterns/message-queues.md). A score worker consumes events in batches, sums the deltas per post, applies them to `ups` and `downs` in one update, recomputes `hot`, and updates the sorted set. A recount from the vote store would scatter across every user shard, so the counts are a running aggregate. The displayed total is fuzzed: a small random offset hides whether a given vote was counted or silently dropped.

**Comment sorting.** "Top" sorts by raw score and "new" by time. "Best" sorts by the lower bound of a confidence interval on the fraction of upvotes (the Wilson score), because a raw ratio ranks one upvote and zero downvotes above a hundred upvotes and one downvote.

**The thread tree.** The options for nested comments differ in where the cost lands:

| Option | Read a thread | Write a comment |
|--------|---------------|-----------------|
| Adjacency list (parent_id only) | Recursive query, one round per depth | One insert |
| Materialized path (`path` such as `a.f.q`) | One range query by prefix | One insert, path copied from parent |
| Closure table (all ancestor pairs) | One join | One row per ancestor |
| Precomputed tree per post | One key read | Rebuild the blob on every comment |

Materialized path is the usual default: one query returns the subtree, and the parent's path is known at insert time. Very large threads return the top levels with a "load more" marker per collapsed branch.

## 6. High-level design

```mermaid
flowchart TB
    C[Client] --> LB{{Load Balancer}}
    LB --> API[API Servers]
    API -->|read ranked ids| LC[("Listing Cache<br/>sorted set per subreddit")]
    API -->|hydrate posts| PC[(Post Cache)]
    API -->|upsert vote| VS[(Vote Store)]
    API -->|threads| CS[("Posts and Comments<br/>sharded by post id")]
    API -->|vote event| Q[[Vote Queue]]
    Q --> W[Score Worker]
    W -->|recompute hot| CS
    W -->|update ranks| LC
```

- API servers are stateless and serve listings from the two caches. See [caching](../patterns/caching.md).
- The vote store holds one row per user and item, the truth that post counts are rebuilt from.
- The queue absorbs bursts, and the score worker owns every write to post scores and the listing cache.

The upvote is the path to trace, because it crosses every component:

```mermaid
sequenceDiagram
    participant U as Client
    participant A as API Server
    participant W as Score Worker
    participant L as Listing Cache
    U->>A: POST /votes (up)
    Note over A: upsert vote row<br/>previous: none
    A-)W: event via queue<br/>(post, none to up)
    A-->>U: 200 OK
    Note over W: every few seconds<br/>sum deltas per post<br/>recompute hot
    W->>L: update rank
```

## 7. Bottlenecks and trade-offs

- Cache expiry: if a listing key expires, thousands of readers miss at once and all recompute the ranking.
- Hot posts: hundreds of votes per second on one post is a hot row, and the batch recompute turns them into one update.
- Deletion: a removed comment becomes a tombstone that keeps its id and position but loses body and author. Deleting the row would orphan its children.

The thundering herd on cache expiry is the most common follow-up. The fix is to never let a hot listing expire: the score worker rewrites the sorted set in place after each batch. If a key is lost anyway, one request takes a short lock and rebuilds from the posts index while the others serve the previous copy (stale-while-revalidate with single flight).

## The deep dives to expect

**Why not increment the post row on every vote?** Hundreds of updates per second to one row serialize on its lock. A vote row is an upsert that no other user touches, and the post row takes one combined update per batch.

**Why fuzz the totals?** If a bot's 50 votes move the number by exactly 50, it learns that its accounts are trusted. The offset removes that signal; the ranking still uses the true score.

**How does the home feed scale for a user with 200 subscriptions?** Read the top 10 from each sorted set and merge: 200 parallel cache reads in a few milliseconds. This is the pull side of [design Twitter](design-twitter.md), with no fan-out on write because subreddit lists are shared.

**What happens if the score worker falls behind?** Votes still land in the store and rankings go stale, which users tolerate. Partition the queue by post id so one post's deltas land on one consumer, then add consumers.

## Related pages

- The counter problem underneath voting: [design a YouTube likes counter](design-youtube-likes-counter.md).
- The feed trade-off in its purest form: [design Twitter](design-twitter.md).
- The pattern that carries the read path: [caching](../patterns/caching.md).

## Go deeper

- Full worked solution: the chapter [Designing Reddit](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-reddit-new?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reddit) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reddit), a 7-step walkthrough.
- The frontend design: the lesson [Design a News Feed](https://www.designgurus.io/course-play/grokking-the-modern-frontend-system-design-interview/doc/design-a-news-feed?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reddit) in [Grokking the Modern Frontend System Design Interview](https://www.designgurus.io/course/grokking-the-modern-frontend-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reddit).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-reddit)
