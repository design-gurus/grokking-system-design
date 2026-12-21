# Design Dropbox

> A cloud storage service that stores files and syncs them across a user's devices, with sharing.

This question grades how you move bytes, not how you draw boxes. The interviewer wants to see that you split files into pieces, upload only the pieces that changed, and keep the record of a file separate from its bytes. The second half of the round goes to sync and to two devices editing the same file offline.

## 1. Requirements

**Functional**
- Upload and download files.
- Sync changes across all of a user's devices.
- Share files and folders.
- Keep past versions and restore one.

**Non-functional**
- Durability (never lose a file).
- Efficient sync (do not re-upload unchanged data).
- Support large files and uploads that survive a dropped connection.
- Sync latency of a few seconds is fine; silent data loss is not.

Worth agreeing out loud before you design: the client is part of the system and works before any byte leaves the device, and a file is the ordered list of its chunks.

## 2. Estimation

Assume 500 million registered users, 100 million active daily, 200 files per user, average file size 100 KB.
- Files: 500 million times 200 is 100 billion files.
- Raw storage: 100 billion times 100 KB is 10 PB.
- Deduplication: assume one third of files repeat across users, leaving about 7 PB unique, and about 20 PB after three-way replication.
- Metadata: one row per file at about 500 bytes is 50 TB, plus a chunk list per version.
- Writes: 100 million active users making 2 changes a day is about 2,300 commits per second on average.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

The numbers force two decisions. Petabytes of bytes must live in an object store, not a database. Tens of terabytes of metadata does not fit on one machine either, so the metadata store is sharded. The request rate is modest, so the hard problems are bandwidth and correctness.

## 3. API

- `POST /chunks/check` with `{ hashes: [...] }` returns the subset the server does not already have.
- `PUT /chunks/{hash}` uploads one chunk's bytes, and `GET /chunks/{hash}` downloads them. The server verifies the hash on upload.
- `POST /files/{fileId}/commit` with `{ requestId, parentVersion, chunkHashes: [...], size, mtime }` returns the new version, or 409 if `parentVersion` is no longer current.
- `GET /changes?cursor=...` returns metadata changes after the cursor, holding the request open until there is something to return.

The server remembers each `requestId`, so a client that times out resends the commit and gets the same version back, not a 409. See [idempotency](../patterns/idempotency.md).

## 4. Data model

```
files      | file_id (PK) | namespace_id | path | current_version | deleted
versions   | file_id, version (PK) | chunk_hashes[] | size | mtime | device_id
chunks     | hash (PK) | size | ref_count | storage_key
journal    | namespace_id, seq (PK) | file_id | version | op
members    | namespace_id, user_id (PK) | role
```

A namespace is a user's root folder or one shared folder. Every change appends a journal row with an increasing `seq`. A device's sync cursor is the last `seq` it has seen, so catching up is one range read.

A commit writes a version row, updates the file row, and appends a journal row together, so the metadata store needs transactions. A relational database sharded by `namespace_id` fits. See [sharding and partitioning](../patterns/sharding-partitioning.md). Chunk bytes are immutable blobs keyed by hash, which is what an [object store](../cheat-sheets/object-vs-block-vs-file-storage.md) is for.

## 5. Chunking and content-addressed storage

The client watches file system events, splits a changed file into chunks, and names each by the hash of its bytes (content addressing). A file is then an ordered list of hashes. Editing a 1 GB file changes a few chunks, so the client uploads megabytes rather than a gigabyte. Two users with the same installer produce the same hashes, so the second upload stores nothing.

| Approach | How | Trade-off |
|----------|-----|-----------|
| Whole-file upload | Send the complete file on every change | Simple, but a one-byte edit costs the full file |
| Fixed-size chunks | Cut every 4 MB | Simple, parallel, resumable; an insertion shifts later boundaries |
| Content-defined chunks | A rolling hash picks boundaries from the bytes | Boundaries survive insertions; costs client CPU |

The default to state is fixed 4 MB chunks, which is the block size Dropbox has described publicly. Most files are under 4 MB, so they are one chunk. Content-defined chunking matters only for large files edited in place.

**Why the hash is the id.** A hash such as SHA-256 identifies a chunk by its content, so equality of bytes becomes equality of keys. It lets the server verify every upload: if the bytes do not hash to the name, reject them. See [checksums](../patterns/checksums.md).

## 6. High-level design

```mermaid
flowchart TB
    Client["Desktop client<br/>watcher, chunker, uploader"] --> LB{{Load balancer}}
    LB --> Meta["Metadata service"]
    LB --> Block["Block service"]
    Meta --> MDB[("Metadata DB<br/>sharded by namespace")]
    Meta -->|"append change"| Journal[("Journal")]
    Journal --> Notify["Notification service"]
    Notify -->|"long poll or WebSocket"| Client
    Block --> OS[("Object store<br/>chunks by hash")]
    Block --> CDN["Cache for hot chunks"]
```

- Metadata service: owns files, versions, chunk lists, and sharing.
- Block service: verifies and stores uploaded chunks in the object store. Popular chunks come from a cache.
- Notification service: tells a device that its namespace has a new journal entry.

The path that matters is a change on one device arriving on another (the notification service is folded into the metadata hop):

```mermaid
sequenceDiagram
    participant A as Device A
    participant M as Metadata
    participant B as Blocks
    participant D as Device B
    A->>A: hash
    A->>M: check
    M-->>A: missing
    A->>B: PUT chunks
    A->>M: commit
    M->>M: write version<br/>append journal
    M-->>A: version n+1
    M-)D: notify via notification service
    D->>M: GET /changes
    M-->>D: version n+1<br/>chunk list
    D->>B: GET chunks
    D->>D: assemble
```

Device B downloads only the chunks it lacks, because it holds the previous version on disk. Long polling is the simplest channel; a WebSocket saves the reconnects but holds connection state on the server. See [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md).

## 7. Bottlenecks and trade-offs

- Storage cost: deduplication and compression are the two controls, and both happen at the client.
- Sync latency against server load: notifications beat polling, which would be 100 million devices asking for nothing every few seconds.
- Metadata is the hot, consistency-critical path; chunk storage is large but simpler.
- Bandwidth and resumability: the client caps its upload rate and sends chunks in parallel. A dropped connection loses one chunk, and on restart the check call reports what arrived.

The most common follow-up is the conflict. Two devices edit the same file offline, then both commit with the same `parentVersion`. The first commit wins and becomes version n+1. The second fails with 409, because its parent is no longer current, so that device stores its content as a conflicted copy next to the original, named with the device and date. Nothing is merged and nothing is lost. A file sync service cannot merge, because it does not understand the file format, unlike a [collaborative editor](design-google-docs.md).

## The deep dives to expect

**How does restore to an old version work?** Every version row keeps its chunk list, and chunks are immutable. Restoring version n is a new commit with version n's chunk list, so it costs one metadata write and no data movement. Chunks are reference counted and removed by a background job once nothing points at them.

**What about a hot shared folder?** A folder shared with 10,000 people has 10,000 or more devices listening, so one commit means tens of thousands of notifications. Push the fan-out through a [message queue](../patterns/message-queues.md) and serve the journal range read from a cache.

**How does a shared folder work?** A shared folder is its own namespace, with one `members` row per user and role. A device syncs every namespace its user belongs to, so sharing is one row insert. The metadata service checks the role on every commit and read.

**Is deduplication across users safe?** The check call reveals whether a hash exists, so an attacker can confirm that someone holds a given file. Many services dedupe only within an account for this reason. Per-account dedup gives up most of the savings in the estimate, so say which you chose.

## Related pages

- The store underneath the chunks: [design Amazon S3](design-amazon-s3.md).
- The channel that wakes other devices: [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md).
- The contrast case, where merging is the point: [design Google Docs](design-google-docs.md).

## Go deeper

- Full worked solution: the lesson [Designing Dropbox](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-dropbox?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox).
- The API contract: the lesson [Interview Question: Design a File Storage API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-file-storage-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox).
- The mobile client design: the lesson [Photo Backup and Sync](https://www.designgurus.io/course-play/grokking-modern-mobile-system-design-interview/doc/photo-backup-and-sync?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox) in [Grokking Modern Mobile System Design Interview](https://www.designgurus.io/course/grokking-modern-mobile-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox).
- For harder problems like this: [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox)
- Read more (free): [How to Design a Cloud Storage Service (Dropbox)](https://www.designgurus.io/blog/design-cloud-storage-service?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-dropbox)
