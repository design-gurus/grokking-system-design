# Design a recommendation system

> Suggest relevant items (videos, products, posts) to each user, personalized and at scale.

The interviewer is not grading your choice of model. They are grading whether you can pick a personalized list for one user out of millions of items inside a few hundred milliseconds, and whether you know how the system learns from its own output.

## 1. Requirements

**Functional**
- Recommend items a user is likely to engage with.
- Personalize per user.
- Refresh as behavior changes.
- Exclude items the user has already seen or blocked.

**Non-functional**
- Serve recommendations with low latency (low hundreds of milliseconds end to end).
- Scale to many users and items.
- Tolerate slightly stale recommendations.

Worth agreeing out loud: what "engage" means. Clicks, watch time, and purchases are different targets, and a model that wins on clicks can lose on retention. Pick one primary metric and name its guardrails.

## 2. Estimation

Assume 100 million daily active users, 10 million items, and 20 requests per user per day.
- Requests: 2 billion per day, roughly 23,000 per second on average and about 70,000 at peak.
- Item embeddings: 10 million items times 128 dimensions times 4 bytes is about 5 GB, which fits in one machine's memory.
- User embeddings: 500 million registered users times 128 dimensions times 4 bytes is about 256 GB, too big to pin beside the item index.
- Interaction log: 40 billion impressions per day at 100 bytes each is about 4 TB per day.

These numbers force the architecture. Scoring the full catalog would be 10 million model calls per request; 500 candidates at 70,000 requests per second is already 35 million scores per second. The item index fits in memory, the user table lives in a key-value store, and 4 TB of logs per day is why training runs offline. See the [estimation cheat sheet](../cheat-sheets/estimation.md).

## 3. API

- `GET /recommendations?userId=...&surface=home&limit=20` returns `{ items: [{ itemId, score }], requestId }`.
- `POST /events` with `{ userId, itemId, requestId, type: impression | click | purchase }` records what the user did with the list.

The `requestId` joins a click back to the list and the model version that produced it.

## 4. Data model

```
user_embedding:   user_id (PK) | vector[128] | updated_at
item_embedding:   item_id (PK) | vector[128] | category | published_at
user_features:    user_id (PK) | country | device | recent_item_ids
item_features:    item_id (PK) | ctr_7d | clicks_1h | creator_id
interaction_log:  request_id | user_id | item_id | position | event_type | ts
precomputed_recs: user_id (PK) | item_ids[200] | computed_at
```

Every hot-path read is by key: one user row, one batch of item rows, one index query. Nothing joins, so serving data lives in a key-value store, embeddings in a vector index, and the log in an append-only stream. The feature store computes each feature once for both the training tables and the online store. See [SQL vs NoSQL](../cheat-sheets/sql-vs-nosql.md).

## 5. Two stages: narrow, then order

One model cannot both search the catalog and score it well. An accurate ranker reads dozens of features per candidate, so it can never see 10 million items inside the budget. A model fast enough to see them all is a dot product of two vectors, which cannot see context such as time of day.

| Stage | Input | Output |
|-------|-------|--------|
| Candidate generation | the full catalog | a few hundred items |
| Ranking | the candidates | a scored list |
| Filtering | the scored list | the final 20 |

**Candidate sources.** Draw from several and merge them:
- Collaborative filtering (CF). A two-tower model learns user and item vectors whose dot product is high when the user engaged with the item. Look up the user vector and ask the index for its nearest item vectors. The search is approximate (ANN), trading a little recall for single-digit milliseconds. See [HNSW vector search](../deep-dives/hnsw-vector-search.md).
- Content based. Items similar to the last few the user touched, by a vector built from text or metadata, so it works for items nobody has clicked.
- Trending. The items gaining the most engagement in the last hour, by region: the only source that works for a brand new user.

**Ranking.** The ranker fetches features for each candidate from the feature store: user (country, recent history), item (recent click rate, age), and context (time, surface). It predicts the probability of the chosen outcome and sorts by it. Training runs offline on logged impressions and outcomes. Serving runs online under a budget of about 10 ms for candidates, 20 ms for one batched feature read, and 50 ms to score.

**Filtering after ranking.** Remove items already seen (a [Bloom filter](../patterns/bloom-filters.md) per user is enough), blocked items, and policy failures. Cap how many results share a creator. Then reserve one slot in twenty for exploration: an item the model is unsure about, or a random one. Without it the system only learns about items it already recommends.

## 6. High-level design

```mermaid
flowchart TB
    subgraph Offline
        Log[(Interaction Log)] --> Train[Training Pipeline]
        Train --> Emb[(Vector Index)]
        Train --> Model[(Ranking Model)]
        Log --> FS[(Feature Store)]
        Train --> Pre[(Precomputed Lists)]
    end
    subgraph Online
        Client --> Rec[Recommendation Service]
        Rec --> Emb
        Rec --> FS
        Rec --> Rank[Ranking Service]
        Rank --> Model
        Rec --> Pre
        Client -->|events| Log
    end
```

- Recommendation service: fans out to candidate sources, merges, calls the ranker, filters, returns the list.
- Training pipeline: batch jobs retrain daily; a stream job updates fast features such as last-hour clicks. See [batch vs stream processing](../patterns/batch-vs-stream-processing.md).

The path that matters is one active user opening the home page:

```mermaid
sequenceDiagram
    participant R as Rec Service
    participant V as Vector Index
    participant F as Feature Store
    participant K as Ranker
    R->>F: user vector, features
    R->>V: nearest 300 items
    R->>F: trending list for region
    R->>F: features for 500 items
    R->>K: score 500 with context
    K-->>R: scores
    R->>R: filter, diversify, explore
    R->>R: return top 20, requestId
```

Every call is a batch: one feature read for 500 items, not 500 reads. Each step has a fallback: if the index times out, trending still produces a list; if the ranker times out, candidates return in source order behind a [circuit breaker](../patterns/circuit-breaker.md). A degraded list in 200 ms beats a perfect list in two seconds.

## 7. Bottlenecks and trade-offs

- Training and serving skew: a feature computed one way offline and another way online silently ruins the model, which is why the feature store exists.
- Precompute vs compute on request: precomputed lists are cheap and stale, live lists are fresh and cost the full pipeline. Serve inactive users from precomputed lists and active users live.
- Popularity feedback: shown items get clicks and clicks earn more showing; exploration slots, and labels that discount clicks on the top positions, keep the loop from feeding itself.

The most common follow-up is how you know a new model is better. The answer is an A/B test on the metric agreed in section 1, not an offline score. Offline accuracy only measures how well the model predicts clicks on lists the old model chose. Split users by a hash of user id, serve the new model to a few percent, and compare over a full week.

## The deep dives to expect

**How do you handle a brand new user?** There is no vector, so CF returns nothing useful. Serve trending items for the region and device, ask for a few interests at signup, and build a provisional user vector online by averaging the vectors of the first items clicked.

**How do you handle a brand new item?** Nobody has clicked it, so it has no CF signal. Give it a content embedding so it appears in content-based candidates, and a small exploration boost for its first few thousand impressions.

**Why not rank with the model that generated candidates?** The two-tower score is a dot product with no cross features, so it cannot know that this user watches cooking videos only in the evening. The ranker sees user, item, and context together, which is what the accuracy comes from.

**How fresh is the system?** Three clocks run at once: fast features within seconds through the stream job, user vectors within minutes from recent clicks, models and the full index daily.

## Related pages

- The index behind candidate generation: [HNSW vector search](../deep-dives/hnsw-vector-search.md).
- The same two-stage shape on a social graph: [design People You May Know](design-people-you-may-know.md).
- The same vector machinery driven by a typed query: [design semantic search](design-semantic-search.md).

## Go deeper

- Full worked solution: the chapter [Design a Recommendation System](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-a-recommendation-system-for-netflix?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system), a 7-step walkthrough.
- For the ML round: the lesson [Design a Recommendation System](https://www.designgurus.io/course-play/grokking-the-ai-system-design-interview/doc/design-a-recommendation-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system) in [Grokking the AI System Design Interview](https://www.designgurus.io/course/grokking-the-ai-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system), free to read as a preview.
- A second ML case study: the lesson [System Design of Spotify-Style Music Discovery](https://www.designgurus.io/course-play/grokking-the-ai-system-design-interview/doc/scenario-spotifystyle-music-discovery?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system) in [Grokking the AI System Design Interview](https://www.designgurus.io/course/grokking-the-ai-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system)
- Read more (free): [How to Design a Recommendation System](https://www.designgurus.io/blog/design-recommendation-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-recommendation-system)
