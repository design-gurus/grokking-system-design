# Design Instagram

> A photo-sharing service where users post images, follow others, and see a feed of posts from people they follow.

This question grades two things: whether you keep image bytes out of the database, and whether you can explain how a feed is assembled without rebuilding it on every request. The upload path is settled quickly, so most of the round goes to the feed and the counters.

## 1. Requirements

**Functional**
- Upload and view photos.
- Follow and unfollow users.
- See a feed of recent posts from followed users.
- Optional: likes, comments, expiring stories, hashtag search.

**Non-functional**
- Read-heavy (viewing vastly outnumbers posting).
- Low-latency feed.
- High availability; eventual consistency is acceptable for the feed.
- A photo, once the upload is acknowledged, is never lost.

Worth agreeing out loud: the feed is in reverse time order, not ranked. A post that reaches a follower a few seconds late is fine. A lost photo is not.

## 2. Estimation

Assume 500 million users, 2 million new photos per day. Reads dominate at perhaps 100 to 1.

- Uploads: 2 million per day is about 23 per second on average.
- Photo storage: at about 2 MB per original, that is 4 TB per day. The resized copies add about 1 MB per photo in total, so 6 TB per day and about 11 PB over five years.
- Metadata: a post row of about 300 bytes is 600 MB per day, or about 1.1 TB over five years.
- Feed reads: at 100 to 1, about 200 million per day, roughly 2,300 per second and perhaps 7,000 at peak.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

Petabytes of photos next to one terabyte of metadata is the whole storage argument: store blobs in object storage, not the database, and keep metadata in a sharded store. Feed reads are the only rate that stresses a database. A feed built from scratch touches hundreds of accounts per read, which forces a precomputed cache.

## 3. API

- `POST /uploads` returns a pre-signed object storage URL and a `mediaId`. The client puts the bytes there directly.
- `POST /photos` with `{ mediaId, caption }` creates the post.
- `GET /feed?cursor=...` returns a page of posts for the current user. The cursor is the last post id seen, since offsets shift as posts arrive.
- `POST /follow` and `DELETE /follow` for the social graph.

## 4. Data model

```
users     user_id (PK) | handle | follower_count | created_at
posts     post_id (PK) | user_id | media_key (unique) | caption | created_at | like_count
follows   follower_id | followee_id          (stored in both directions)
feeds     user_id -> capped list of post_ids  (cache)
```

The media key points at the bytes in object storage fronted by a [CDN](../patterns/cdn.md). The follows graph answers two opposite questions, who a user follows (for pulling) and who follows a user (for fan-out), so store the edge twice.

Photo metadata fits a partitioned store keyed by photo id or user id. Keyed by user id, a profile page is one shard read, but a celebrity's traffic lands on one shard (the hot-user problem). Keyed by post id, load spreads evenly and a profile read fans out across shards. The default is post id, with ids that embed the creation time, because feed hydration is a batched point lookup by post id, and that batch runs behind every one of the 7,000 feed reads per second. See [sharding](../patterns/sharding-partitioning.md) and [design a unique ID generator](design-unique-id-generator.md).

## 5. Feed generation: the key decision

| Approach | How | Best for |
|----------|-----|----------|
| Fan-out on write (push) | When you post, write the post id into each follower's feed | Most users; fast reads |
| Fan-out on read (pull) | Build the feed at read time from who you follow | Celebrities with millions of followers |
| Hybrid | Push for normal users, pull for celebrities | Real systems; avoids the celebrity write storm |

The hybrid approach is the strong answer: pushing to a celebrity's tens of millions of followers on every post is too expensive, so pull their posts at read time and merge. The `follower_count` column decides which path a post takes. The threshold arithmetic is in [design Twitter](design-twitter.md).

**The feed cache holds ids, not posts.** Each user's feed is a capped list of the most recent post ids, say 800. An id is 8 bytes, so that is about 6.4 KB per user and 3.2 TB for 500 million users. Evicted users are rebuilt from the pull path on their next visit, so eviction costs latency, never correctness. See [caching](../patterns/caching.md).

**Read path hydration.** `GET /feed` reads one page of ids from the cache, fetches those post rows in one batched lookup, merges in recent posts from any huge accounts the user follows, and builds CDN URLs. Ids whose posts no longer exist are dropped, which handles deletions cheaply.

## 6. High-level design

```mermaid
flowchart TB
    Client[Client] --> CDN[CDN]
    Client --> App[App Servers]
    App --> Upload[Upload Service]
    Upload --> OS[(Object Storage)]
    OS --> CDN
    App --> Post[Post Service]
    Post --> PS[("Post Store, sharded")]
    Post --> Q[Queue]
    Q --> Resize[Resize Workers]
    Resize --> OS
    Q --> Fan[Fan-out Workers]
    Fan --> Graph[(Follows Graph)]
    Fan --> FC[(Feed Cache)]
    App --> Feed[Feed Service]
    Feed --> FC
    Feed --> PS
```

- Upload service hands out pre-signed URLs; post service writes the post row and publishes an event.
- Resize workers write the sizes back and mark the post ready.
- Fan-out workers read the follows graph and push the post id into each follower's feed cache.
- Feed service reads cached ids, pulls from huge accounts via the graph, and hydrates from the post store.

The upload path has the most steps, so walk it:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App Server
    participant S as Object Storage
    participant W as Workers
    C->>A: POST /uploads
    A-->>C: signed URL, media id
    C->>S: PUT original
    C->>A: POST /photos
    A->>A: insert post row, processing
    A-)W: resize job
    A-->>C: 201 Created
    W->>S: write sizes
    W->>A: mark post ready
    W-)W: fan-out job
    W->>W: push id to follower feeds
```

The dashed arrows are queue hops, and the post store sits behind the app server. Resizing is asynchronous so the client never waits on image processing, and fan-out runs only after the sizes exist, so no follower opens a post with a missing image.

## 7. Bottlenecks and trade-offs

- The celebrity fan-out problem, solved by the hybrid model.
- Feed freshness vs cost: eventual consistency keeps it cheap.
- Read scaling via caching and [replication](../patterns/replication.md).
- Like and comment counts: exact counts need a serialized write per post, which a viral post cannot afford.

The counters are the most common follow-up. Store each like as a row keyed by post id and user id, so a repeated tap is a no-op and the exact count is always recoverable. Keep the displayed count in a cache counter and flush it to the post row every few seconds. The displayed number can lag and be off by a few, and large counts are rounded anyway. See [design a YouTube likes counter](design-youtube-likes-counter.md).

## The deep dives to expect

**Why not store images in the database?** Rows of megabytes slow backups, replication, and caching, and the database adds nothing to a blob lookup. Object storage is durable and a CDN delivers from the edge.

**How do stories work?** The same upload path with an expiry. Story rows carry an expiry, readers treat an expired row as missing, and a lifecycle rule on the bucket removes the bytes the next day. The story tray is built at read time from the user's followees, since few of them have an active story at once.

**How does hashtag search work?** Extract the tags on post creation and write a row per tag into an index sharded by tag. A hashtag page is a range read on one tag in time order. A trending tag is a hot partition, so cache its first pages.

**How do you make large uploads reliable?** Pre-signed multipart uploads let the client retry only the part that failed. The unique media key makes `POST /photos` safe to retry: a repeat call returns the existing post.

## Related pages

- The fan-out trade-off in full, including thresholds: [design Twitter](design-twitter.md).
- The same pipeline with transcoding instead of resizing: [design YouTube](design-youtube.md).
- The pattern that carries image delivery: [CDN](../patterns/cdn.md).

## Go deeper

- Full worked solution: the lesson [Designing Instagram](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-instagram?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram), free to read as a preview.
- The mobile client design: the lesson [Stories and Short Video](https://www.designgurus.io/course-play/grokking-modern-mobile-system-design-interview/doc/stories-and-short-video?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram) in [Grokking Modern Mobile System Design Interview](https://www.designgurus.io/course/grokking-modern-mobile-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram).
- The frontend design: the lesson [Design a Masonry Photo Grid](https://www.designgurus.io/course-play/grokking-the-modern-frontend-system-design-interview/doc/design-a-masonry-photo-grid?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram) in [Grokking the Modern Frontend System Design Interview](https://www.designgurus.io/course/grokking-the-modern-frontend-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram).
- Read more (free): [How to Design Instagram](https://www.designgurus.io/blog/how-to-design-instagram-in-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-instagram)
- The client side of this design: [Design an image gallery](https://github.com/design-gurus/frontend-system-design-interview/blob/main/questions/design-an-image-gallery.md), in the free Frontend System Design Interview guide
- The mobile client for this design: [Design a photo sharing app](https://github.com/design-gurus/mobile-system-design-interview/blob/main/questions/design-a-photo-sharing-app.md), in the free Mobile System Design Interview guide
