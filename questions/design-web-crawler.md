# Design a web crawler

> A system that systematically browses the web, fetching pages and following links, for example to build a search index.

This question grades two things: whether you can run a pipeline at very high throughput, and whether you can do it without harming the sites you visit. The round is spent on the URL frontier, on avoiding repeat fetches, and on traps and duplicates.

## 1. Requirements

**Functional**
- Start from a set of seed URLs.
- Fetch pages, extract links, and queue new URLs to crawl.
- Store the fetched content for downstream processing.
- Recrawl pages so the stored copy stays reasonably fresh.

**Non-functional**
- Scale to billions of pages.
- Be polite (do not overload any single site, and obey robots.txt).
- Avoid crawling the same URL repeatedly.
- Be fault tolerant and resumable.

Worth agreeing out loud before you design: what the crawl is for (a search index wants HTML only, an archive wants everything), and how fresh the copy must be. Politeness is a hard constraint, not a setting to tune later.

## 2. Estimation

Assume 1 billion pages per month, with an average HTML document of 100 KB (HTML only).
- Fetch rate: 1 billion over 2.6 million seconds is about 400 pages per second, so plan for 800 at peak.
- Bandwidth: 400 times 100 KB is 40 MB per second, about 320 Mbps.
- Storage: 1 billion times 100 KB is 100 TB per crawl. HTML compresses about 5 to 1, so around 20 TB on disk.
- Seen-URL set: 1 billion URLs at 100 bytes each is 100 GB as text, 8 GB as 64-bit hashes, and about 1.2 GB as a Bloom filter with a 1 percent false positive rate (about 10 bits per URL).
- Concurrency: at about one second per fetch, 400 pages per second needs 400 open connections, and slow hosts push that to thousands.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

Say what these numbers force. The fetch rate alone fits a few machines; the frontier and the seen set spread the crawl across a cluster. The seen-URL set fits in memory only as hashes. And tens of terabytes per crawl rules out a database for page bodies: bodies go to object storage, metadata to a database.

## 3. API

- `POST /crawl-jobs` with `{ seedUrls[], maxDepth, maxPagesPerHost }` returns `{ jobId }`.
- `GET /crawl-jobs/{jobId}` returns pages fetched, frontier size, and error counts.

## 4. Data model

```
url_metadata:  url_hash (PK) | url | host | last_fetched_at | content_hash | depth | next_due_at
page_content:  object key = url_hash/fetch_time -> compressed raw HTML in object storage
host_state:    host (PK) | robots_rules | robots_fetched_at | crawl_delay | pages_seen | ip_address
```

Access patterns: a point lookup by `url_hash` for every discovered link, a point lookup by `host` before every fetch, and a range scan on `next_due_at` for recrawl. Point lookups at billions of rows fit a key-value store partitioned by hash ([sharding](../patterns/sharding-partitioning.md)).

Page bodies are large, written once, and read sequentially by indexers, so they belong in [object storage](../cheat-sheets/object-vs-block-vs-file-storage.md) keyed by URL hash. Keep `content_hash` in metadata so duplicate detection never reads a body.

## 5. The URL frontier: priority and politeness

The frontier is the set of URLs not yet fetched. It must answer two questions: which URL deserves to be fetched next, and which URL is safe to fetch right now. Those conflict, because the most important pages cluster on a few large hosts.

```mermaid
flowchart TD
    In[New and recrawl URLs] --> Pri[Prioritizer]
    Pri --> F1[Priority queue<br/>high]
    Pri --> F2[Priority queue<br/>medium]
    Pri --> F3[Priority queue<br/>low]
    F1 --> Sel[Selector<br/>biased toward high]
    F2 --> Sel
    F3 --> Sel
    Sel --> Map[Host to queue map]
    Map --> B1[Host queue A]
    Map --> B2[Host queue B]
    Map --> B3[Host queue N]
    B1 --> Heap[Heap keyed by<br/>next allowed time]
    B2 --> Heap
    B3 --> Heap
    Heap --> Fetch[Fetcher threads]
```

Front queues hold URLs by priority, scored by page importance, change rate, and depth. A selector draws from them with a bias toward high priority but never starves the low ones. Each drawn URL is routed by host to one back queue, and every back queue holds exactly one host. A heap orders the back queues by the earliest time each host may be contacted again. A fetcher pops the heap, fetches one URL, and pushes the host back with a new allowed time (a multiple of the last response time, or the robots.txt crawl delay).

| Option | How | Trade-off |
|--------|-----|-----------|
| Single FIFO queue | One queue, fetchers take the head | Simple, but overloads popular hosts |
| Per-host queues only | One queue per host, round robin | Polite, but important pages wait behind low-value ones |
| Priority front plus per-host back | Two stages joined by a host map and a timing heap | Polite and prioritized, more state |

The two-stage design is the default because it makes politeness structural: a host is not in the heap until its time arrives.

## 6. High-level design

```mermaid
flowchart TB
    Seed[Seed URLs] --> Frontier[URL Frontier]
    Frontier --> DNS[DNS resolver<br/>with cache]
    DNS --> Fetch[Fetcher pool]
    Fetch --> Robots[robots.txt cache<br/>per host]
    Fetch --> Store[(Object storage<br/>raw pages)]
    Fetch --> Parse[Parser and<br/>link extractor]
    Parse --> Dedup[Content dedup<br/>simhash]
    Parse --> Seen[Seen-URL filter<br/>Bloom plus store]
    Seen -->|new URLs| Frontier
    Parse --> Meta[(URL metadata store)]
```

- URL frontier: the structure from section 5, partitioned by host across machines.
- DNS resolver: lookups take tens of milliseconds, so run a local caching resolver.
- Fetcher pool: hundreds of connections per machine, with strict timeouts and a size cap per response. Each fetch first checks the host's cached robots.txt rules.
- Parser: extracts links and normalizes each URL (lowercase host, drop fragments, sort query parameters).
- Seen-URL filter: a [Bloom filter](../patterns/bloom-filters.md) in memory answers "definitely new" cheaply. Only possible repeats go to the metadata store for a confirming lookup.
- Content dedup: a simhash of the page text catches near duplicates that a plain hash misses.
- Storage: compressed page to object storage, metadata row to the URL store, and a message on a [queue](../patterns/message-queues.md) for indexers.

The path that matters is the fetch loop. Pop a host from the heap, resolve its name and robots.txt rules from cache, and fetch with a timeout. Then write the body, parse, filter the links, and push the host back with its next allowed time.

## 7. Bottlenecks and trade-offs

- Frontier memory: billions of URLs do not fit in RAM, so each partition keeps queue heads in memory and tails on disk.
- Politeness caps per-host speed by design. A host with 1 million pages at one request per second takes 12 days.
- Crawl traps: calendars that link forward forever, session identifiers in URLs, and faceted search pages create infinite URL spaces. Cap depth and page count per host, and flag hosts whose URL count grows without new content.
- Backpressure: if parsers fall behind fetchers, the frontier grows without bound. Bound the queues and slow the fetchers ([backpressure](../patterns/backpressure.md)).

The most common follow-up is the Bloom filter against an exact seen set. An exact set of 1 billion 64-bit hashes is 8 GB, which fits on one large machine. The Bloom filter is about six times smaller and never gives a false negative. Its false positives skip about one new URL in a hundred, and that page may still be reached through another link. Use the filter alone for a broad crawl, and in front of an exact store when coverage matters.

## The deep dives to expect

**How do you handle robots.txt?** Fetch it once per host, cache the parsed rules for about a day, and check every URL against them before fetching. Honor `Crawl-delay` as the host's politeness interval. Any 4xx answer, 401 and 403 included, means no rules, so allow. A 5xx answer means the rules are unknown, so wait and retry later.

**How do you detect duplicate content?** An exact content hash catches identical bytes. A simhash (a fingerprint where similar documents differ in few bits) catches near duplicates. Compare fingerprints by Hamming distance through a few permuted index tables, not a scan.

**How do you decide what to recrawl?** Store each page's observed change rate and schedule the next fetch sooner for pages that change often. News home pages come back within hours, archived articles within months. A range scan on `next_due_at` feeds due URLs back into the frontier.

**What happens when a fetcher machine dies?** Its frontier partition is reassigned with [consistent hashing](../patterns/consistent-hashing.md), and its unacknowledged URLs are retried. The worst outcome is one duplicate fetch, so at-least-once delivery is enough.

## Related pages

- The structure that makes seen-URL checks cheap: [Bloom filters](../patterns/bloom-filters.md).
- The algorithms behind per-host politeness: [rate limiting](../patterns/rate-limiting.md).
- Where the crawled pages go next: [design Google Search](design-google-search.md).

## Go deeper

- Full worked solution: the lesson [Designing a Web Crawler](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-a-web-crawler?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-web-crawler) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-web-crawler).
- Read more (free): [How to Design a Web Crawler](https://www.designgurus.io/blog/design-web-crawler?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-web-crawler)
