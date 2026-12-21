# Design Netflix

> A video streaming service that ingests, encodes, and streams video to a global audience, with browse and recommendations.

This question is graded on whether you separate the two workloads inside it. Browsing and login are an ordinary web application. Delivering video bytes to tens of millions of concurrent players is a bandwidth problem no application server can solve. Interviewers want the offline encoding pipeline, client-driven quality switching, and a clear line between what the CDN and the origin each carry.

## 1. Requirements

**Functional**
- Upload and ingest video (content side).
- Transcode video into multiple resolutions and bitrates.
- Stream video smoothly with adaptive quality.
- Browse, search, and get recommendations.
- Resume a title on any device.

**Non-functional**
- Massive read and bandwidth scale.
- Minimal buffering and startup delay.
- Global reach.

Worth agreeing out loud before you design: this is not YouTube. The catalog is small and every title is known days before release. So encoding may take hours, and a title can sit at the edge before anyone asks for it.

## 2. Estimation

Assume 200 million subscribers, a catalog of 10,000 titles, and an average title length of 90 minutes.

- Bitrate ladder: six renditions at roughly 0.5, 1, 2.5, 5, 8, and 16 Mbps, about 33 Mbps combined.
- Storage per title: 33 Mbps times 5,400 seconds is about 178,000 megabits, roughly 22 GB. Two codecs make it about 45 GB.
- Catalog storage: 10,000 titles times 45 GB is about 450 TB.
- Peak concurrency: 10 percent of subscribers watching at once is 20 million streams.
- Peak egress: 20 million streams at an average 5 Mbps is 100 Tbps.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

The numbers force the design. Storage is not the problem: 450 TB fits in object storage. Egress is. No origin cluster serves 100 Tbps, so almost every byte must come from thousands of edge locations, each serving tens of Gbps to nearby viewers.

## 3. API

- `POST /playback/sessions` with `{ titleId, deviceProfile }` returns `{ manifestUrl, licenseToken, resumePositionSec }`.
- `GET /manifest/{titleId}.m3u8` (from the CDN) lists the renditions, each with its own list of segment URLs.
- `GET /segments/{titleId}/{rendition}/{n}.m4s` (from the CDN) returns a few seconds of video.
- `PUT /users/{userId}/positions/{titleId}` with `{ positionSec }` records progress every 10 to 30 seconds and on pause or exit.

Only the first and last calls reach your application servers; the rest are static files.

## 4. Data model

```
Title      | title_id (PK) | name | genres | release_date | runtime_sec
Rendition  | title_id (PK) | rendition_id (SK) | codec | bitrate_kbps | resolution
Position   | user_id (PK)  | title_id (SK) | position_sec | updated_at
```

Title metadata is read by id and changes rarely, so it belongs in a document store behind a [cache](../patterns/caching.md). The position row is written periodically by every player and read once at playback start, a single-key workload for a key-value store partitioned by `user_id`. Video bytes never enter a database. They are files in object storage, see [object vs block vs file storage](../cheat-sheets/object-vs-block-vs-file-storage.md).

## 5. Encoding once, adapting on every play

**The transcoding pipeline.** The master arrives as one large file. Splitting it into chunks of a few minutes lets a fleet of workers transcode in parallel, so a two-hour film finishes in tens of minutes. Each chunk is encoded into every rung of the bitrate ladder. A packager then cuts each rendition into segments of two to six seconds, aligned so a player can switch at any boundary, and writes a manifest listing every segment URL. Jobs flow through a [message queue](../patterns/message-queues.md) so a failed job is retried.

**Adaptive bitrate streaming.** The player downloads the manifest, measures how fast each segment arrives, and picks the next segment's rendition from that measurement and its buffer depth. A congested network drops to 2.5 Mbps and keeps playing.

| Approach | How | Trade-off |
|----------|-----|-----------|
| Progressive download | One encoding, player buffers ahead | Simple, but a slow network stalls and a fast one is wasted |
| Server-side switching | A stateful server picks quality per viewer | Adapts, but every stream holds server state and cannot be cached |
| Client-driven segments (HLS or DASH) | Static segments over HTTP, client picks each | Cacheable anywhere, client knows its own bandwidth |

Client-driven segments are the default: plain files cache on any CDN node, and only the client knows its own throughput.

## 6. High-level design

```mermaid
flowchart TB
    subgraph Pipeline["Ingest, once per title"]
        Up[Studio upload] --> Ch[Chunker]
        Ch --> Q[[Job queue]]
        Q --> TW["Transcode workers<br/>one chunk and rung per job"]
        TW --> Pk["Packager<br/>segments and manifest"]
        Pk --> OS[(Origin object storage)]
    end
    subgraph Control["Control plane, small JSON"]
        GW{{API gateway}} --> PB[Playback service]
        GW --> Meta[Metadata and search]
        PB --> Pos[(Position store)]
    end
    subgraph Data["Data plane, almost all bytes"]
        Edge[CDN edge nodes]
    end
    Player[Player] --> GW
    Player -->|segments| Edge
    Edge -->|cache miss| OS
    OS -.->|pre-position| Edge
```

- CDN edge nodes: serve manifests and segments from local disk; the origin only answers cache misses. See [CDN](../patterns/cdn.md).
- Pre-positioning: a nightly job pushes each region's expected popular titles to its edges before evening traffic.
- Playback service: checks the subscription, issues a DRM license token, returns the manifest URL and resume position.
- Metadata and search: browse rows and precomputed recommendations.
- Position store: absorbs progress writes from every player.

The path that matters is the first seconds after a viewer presses play.

```mermaid
sequenceDiagram
    participant P as Player
    participant PB as Playback service
    participant E as CDN edge
    P->>PB: POST /playback/sessions
    PB-->>P: manifest URL and license
    P->>E: GET manifest
    E-->>P: renditions and segment URLs
    P->>E: GET segment 1 at 1 Mbps
    E-->>P: arrives quickly
    Note over P: Buffer healthy, step up one rung
    P->>E: GET segment 2 at 2.5 Mbps
    E-->>P: arrives quickly
    P->>E: GET segment 3 at 8 Mbps
    E-->>P: arrives slowly
    Note over P: Buffer draining, step down
    P->>E: GET segment 4 at 5 Mbps
```

The first segment is requested at a low rung on purpose, so a small file arrives fast and playback starts within a second or two. The player then climbs one rung at a time, because one fast segment does not prove the top rung is safe. And from the manifest onward the application servers are not involved.

## 7. Bottlenecks and trade-offs

- Egress is the main cost. Deeper edge caches and a better encoder (fewer bits per quality level) are the two controls.
- Cache misses: a title the edge lacks costs an origin round trip of tens of milliseconds plus the transfer.
- Position writes: 20 million players reporting every 10 seconds is 2 million writes per second; a crash loses at most one interval.

The most common follow-up is a CDN edge node failing. The player sees a failed or slow segment and retries against another node, since the manifest can list several hosts or DNS can rotate. Nearby edges absorb the viewers, and the origin sees a burst of misses for titles only the dead node held. The buffer holds several seconds of video, so playback continues. Failure handling lives in the client, not in server-side failover.

## The deep dives to expect

**How do you choose the bitrate ladder?** An animated film compresses far better than a sports broadcast, so encoding each title at the lowest bitrate that meets a quality target saves a large share of egress. Encode a few trial points per title, measure the quality, and pick the rungs from the result (per-title encoding).

**What does pre-positioning actually move?** A regional popularity forecast ranks titles, and the top of the list is pushed to each edge during off-peak hours. The long tail stays at the origin and is pulled on first request.

**How does continue watching stay consistent across devices?** Each player writes its position with a timestamp and the store keeps the latest. A viewer who switches from phone to television may land a few seconds behind, which is acceptable eventual consistency.

**What about piracy?** Digital rights management encrypts the segments, and the player receives the key only after the playback service confirms the subscription, so the CDN caches encrypted bytes without knowing the viewer.

## Related pages

- The pattern that carries this design: [CDN](../patterns/cdn.md).
- The same pipeline with unpredictable uploads and a long tail: [design YouTube](design-youtube.md).
- The offline ranking behind the browse page: [design a recommendation system](design-recommendation-system.md).

## Go deeper

- Full worked solution: the lesson [Designing Youtube or Netflix](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-youtube-or-netflix?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix), free to read as a preview.
- A second, condensed walkthrough: the lesson [Design Netflix](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-netflix?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix).
- The frontend design: the lesson [Design a Video Streaming Site](https://www.designgurus.io/course-play/grokking-the-modern-frontend-system-design-interview/doc/design-a-video-streaming-site?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix) in [Grokking the Modern Frontend System Design Interview](https://www.designgurus.io/course/grokking-the-modern-frontend-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix).
- The same system as microservices: the lesson [Case Study: A Video Upload and Streaming Pipeline](https://www.designgurus.io/course-play/grokking-microservices-for-system-design-interviews/doc/case-study-a-video-upload-and-streaming-pipeline?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix) in [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix).
- For harder problems like this: [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix)
- Read more (free): [Designing a Scalable Video Streaming Platform (Netflix/YouTube)](https://www.designgurus.io/blog/design-video-streaming-platform?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-netflix)
