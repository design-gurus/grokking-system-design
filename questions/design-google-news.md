# Design Google News

> Aggregate articles from many sources, group them by story, rank them, and personalize a news feed.

The feed is the easy part of this question. The interviewer grades the pipeline that turns a flood of articles into a small set of stories within minutes. Expect most of the round on clustering, freshness, and bad sources.

## 1. Requirements

**Functional**
- Ingest articles from many publishers, by crawl or feed poll, and extract a clean record: title, body, publish time, source.
- Group articles that cover the same event into one story.
- Rank stories, personalize the order per user, and serve a regional default to anonymous users.

**Non-functional**
- Freshness: a breaking story must be visible within minutes.
- Scale to tens of thousands of sources and hundreds of millions of readers, with reads far outnumbering new articles.

Worth agreeing out loud before you design: a "story" is not a thing publishers give you. It is a cluster your system invents and keeps revising as articles arrive, so processing is a stream, not a nightly job.

## 2. Estimation

Assume 50,000 sources averaging 20 articles a day each.
- Articles: 1 million a day, about 12 a second, and a news peak is roughly five times average, so size for 60 a second.
- Live clusters: a story stays live about three days. At five articles per story, that is 200,000 new stories a day and about 600,000 live clusters.
- Feed reads: 100 million daily users opening the app five times is 500 million reads a day, about 6,000 a second and 20,000 at peak.

Say what these numbers force (see the [estimation cheat sheet](../cheat-sheets/estimation.md)). Sixty articles a second is small, so ingestion is easy. Six hundred thousand live clusters is the figure that matters: every new article must be compared against them, and a linear scan sixty times a second is too slow without an index. At 20,000 reads a second, ranking on request for anonymous users is waste; their feed is prerendered.

## 3. API

- `GET /feed?region=us&lang=en&cursor=...` returns `{ stories: [{ storyId, headline, leadArticle, sourceCount, updatedAt }], nextCursor }`. Personalized when a user token is present.
- `GET /stories/{storyId}` returns the full cluster grouped by source.
- `POST /users/{userId}/interests` with `{ topics, sources }` updates the signals the personal ranker reads.

## 4. Data model

```
articles:   article_id (PK) | source_id | url | title | body_text | published_at | fingerprint | cluster_id
clusters:   cluster_id (PK) | headline | centroid | article_ids | source_count | last_updated | region
sources:    source_id (PK) | name | feed_urls | crawl_interval | authority_score | quality_flags
```

Access patterns are narrow: articles are written once and read by ID, and clusters are read by ID and updated often while live, then frozen. The only non-key query is "which live cluster is most similar to this article," and a similarity index answers that, not the database. A key-value or wide-column store holds both tables.

## 5. Clustering articles into stories

Clustering runs incrementally. Each arriving article is compared against live clusters; it joins the best match if the similarity clears a threshold, otherwise it starts a new cluster.

Three ways to compute similarity:

| Method | How it works | Cost | Quality |
|--------|--------------|------|---------|
| Shingling with MinHash | Hash word n-grams into a small signature | Very cheap | Catches near-copies such as wire stories, misses rewrites |
| SimHash | One 64-bit fingerprint, compared by Hamming distance | Cheapest to store and compare | Same limits, weaker on short text |
| Embedding plus approximate nearest neighbor search | Encode the article as a vector, query an index for the closest centroids | Model inference per article plus an index in memory | Groups different wordings of one event |

The default is two stages. SimHash runs first and collapses near-exact copies, common because thousands of sites republish the same wire text. Embeddings with an approximate nearest neighbor index (see [HNSW vector search](../deep-dives/hnsw-vector-search.md)) then decide story membership, because two outlets describing one event rarely share sentences. Six hundred thousand 768-float centroids take under 2 GB, so the index fits in memory on one machine and a query takes milliseconds.

```mermaid
flowchart TB
    Crawl["Crawl or poll feed"] --> Extract["Extract title, body, time, source"]
    Extract --> Fp["Fingerprint with SimHash"]
    Fp --> Dup{"Near-duplicate of a<br/>known article?"}
    Dup -->|yes| Attach["Attach to that cluster"]
    Dup -->|no| Embed["Embed article text"]
    Embed --> ANN["Query centroid index"]
    ANN --> Match{"Similarity above<br/>threshold?"}
    Match -->|yes| Join["Join cluster, update centroid"]
    Match -->|no| New["Create new cluster"]
    Join --> Rank["Re-score the cluster"]
    New --> Rank
    Attach --> Rank
```

The centroid is the mean of the member vectors, and it moves as articles arrive, which lets a story absorb follow-up coverage. Make the threshold time-aware: a cluster quiet for two days needs a higher similarity, since new events often resemble old ones.

**Ranking a cluster.** A story scores on freshness (decaying since the last new article), source count (independent outlets, not copies), source authority (an editorial score per source), and user interest. The first three form a global score computed once per cluster update. User interest is applied at read time, for signed-in users only, by reordering the top few hundred stories.

## 6. High-level design

```mermaid
flowchart TB
    Pub["Publishers"] --> Crawler["Crawler and feed poller"]
    Crawler --> Q["Article stream"]
    Q --> Extract["Extraction workers"]
    Extract --> AS[("Article store")]
    Extract --> Cluster["Clustering service"]
    Cluster --> Idx[("Centroid index")]
    Cluster --> CS[("Cluster store")]
    Cluster --> Ranker["Global ranker"]
    Ranker --> FC[("Feed cache per region")]
    FC --> Pre["Prerender anonymous feed"]
    Pre --> CDN["CDN"]
    FC --> Personal["Personal ranker"]
    Personal --> API["Feed API"]
```

- Crawler and feed poller: one-minute polls for major outlets, hourly for small ones; crawling covers sources without feeds (see [design a web crawler](design-web-crawler.md)).
- Article stream: a durable log that decouples fetching from processing and absorbs peaks.
- Clustering service: the pipeline from section 5, stateful through the centroid index and cluster store.
- Global ranker: re-scores a cluster on every update and rewrites the per-region lists.
- Prerender: static pages for anonymous users, pushed to a [CDN](../patterns/cdn.md) with a one-minute TTL.
- Personal ranker: reorders the cached list per signed-in user; a new user gets the regional list (cold start).

The path that matters is publish to visible, so budget it out loud. Feed polling waits up to one minute, fetch and extraction a few seconds, fingerprint plus embedding plus index query under one second, ranking and cache rewrite a few seconds, and CDN expiry up to one minute. That is under three minutes at worst for a major outlet, and it shows where to spend if that is too slow: polling interval, cache TTL, or publisher pings.

## 7. Bottlenecks and trade-offs

- The centroid index is hot state. Shard it by language, since a story rarely crosses languages, and keep a replica per shard.
- Clustering quality against latency: a larger embedding model groups better and costs more per article, and sixty a second leaves room for a mid-sized one.
- Personalization against the cache: a fully personal ranking cannot be cached, so rerank a cached global list instead. See [caching](../patterns/caching.md).
- Batch versus stream: a nightly batch gives cleaner clusters and misses every breaking story, so the stream is mandatory. See [batch vs stream processing](../patterns/batch-vs-stream-processing.md).

The most common follow-up is a source that publishes wrong or poor content. Treat source quality as data on the `sources` table, not as a filter at the edge: each source carries an authority score, updated from editorial review, corrections and reader reports. The ranker weights source count by authority, so ten weak copies count less than one trusted report. A flagged source is still ingested, so its articles stay in the right cluster, but it cannot lead a story.

## The deep dives to expect

**Why not recluster everything every hour?** Because a story is useful during the hour it breaks, and incremental assignment puts a new article inside its story within seconds. A background merge job joins clusters that the incremental path split.

**How do you match two articles that share no sentences?** Fingerprints fail here, which is why embeddings decide membership. The vector captures the entities and events, not the wording.

**What breaks at a news spike?** The stream absorbs the burst, so fetching is safe, and clustering is the bottleneck because every article needs an embedding and an index query. Scale the workers out; a short delay is acceptable, dropped articles are not.

**How does a new user get a feed?** The regional top stories, already cached. Each tap or dismissal updates the interest profile, and reranking takes over after a few dozen signals. See [push vs pull feeds](../cheat-sheets/push-vs-pull-feeds.md).

## Related pages

- The ingestion side, in full: [design a web crawler](design-web-crawler.md).
- The index that makes incremental clustering fast: [HNSW vector search](../deep-dives/hnsw-vector-search.md).
- The personalization layer on its own: [design a recommendation system](design-recommendation-system.md).

## Go deeper

- Full worked solution: the chapter [Designing Google News](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-global-news-aggregator-system-like-google-news?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-news) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-news), an 8-step walkthrough.
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-news)
