# Design Gmail

> An email service to send, receive, store, search, and organize mail at large scale.

Gmail looks like a messaging question, but it is graded as a storage question. Mail arrives from servers you do not control, every message must survive, and users expect search over years of history. The interviewer listens for a receive path that never drops mail, a data model that stores each message once, and per-user search.

## 1. Requirements

**Functional**
- Send and receive email.
- Store mail per user with labels or folders.
- Full-text search.
- Spam filtering.
- Group messages into conversations and sync them to web, mobile, and IMAP clients.

**Non-functional**
- Durable storage (do not lose mail).
- Fast search.
- Read-heavy with large per-user storage.
- Inbound delivery keeps accepting mail through partial outages, because remote servers stop retrying after a few days.

Worth agreeing out loud: email is federated. Half of this system speaks the mail transfer protocol (SMTP) to servers run by other organizations, so you cannot change the protocol or ask them to wait.

## 2. Estimation

Assume 1 billion active users, each keeping 20 received messages per day after spam is removed.
- Stored messages: 20 billion per day, about 230,000 per second on average and 700,000 at peak.
- Size: headers and body average 20 KB. One message in ten carries a 500 KB attachment, adding 50 KB on average, so 70 KB per message.
- Daily ingest: 20 billion times 70 KB is about 1.4 PB.
- Per user: 1.4 MB per day, about 500 MB per year.
- Total: about 510 PB per year, over 2.5 EB in five years before replication.

These numbers force the design. No single store holds exabytes, so mail is partitioned by user. Attachments are over two thirds of the bytes, so store each once. Stored spam costs 70 KB each, so the filter runs before delivery and spam expires after a short retention. A single global index over 20 billion new messages a day would be enormous, and every query would discard almost all of it.

## 3. API

```
POST /messages/send   { to[], cc[], subject, body, attachmentIds[] }  -> { messageId, threadId }
GET  /threads?label=INBOX&pageToken=...   -> { threads[], nextPageToken }
POST /messages/{id}/labels   { add[], remove[] }
GET  /changes?since={historyId}   -> { added[], removed[], labelChanges[], historyId }
```

The second API is SMTP itself, in both directions.

## 4. Data model

```
messages        (user_id, message_id) PK | thread_id | sender | subject | date | size | blob_ref | flags
message_labels  (user_id, label_id, date desc, message_id)
threads         (user_id, thread_id, message_id)
header_ids      (user_id, rfc_message_id) PK | thread_id
history         (user_id, history_id) PK | change (add, remove, label delta)
attachments     content_hash (PK) | blob_ref | size | ref_count
```

The access patterns are: list a label by date, open a thread (the `threads` index), fetch one body, and fetch changes since a history id. Every one begins with `user_id`, so that is the partition key. See [sharding and partitioning](../patterns/sharding-partitioning.md).

Bodies and attachments go to [object storage](../cheat-sheets/object-vs-block-vs-file-storage.md) under `blob_ref`, so the rows hold only metadata, a few hundred bytes per message. Metadata needs ordered scans within a user and high write rates, the profile of a wide-column store like [Bigtable](../deep-dives/bigtable-wide-column-store.md).

## 5. Store the message once, tag it many times

The defining choice in Gmail is that a label is a tag on a message, not a place the message lives. A message can carry Inbox, Work, and Starred at once.

| Model | How it works | Trade-off |
|-------|--------------|-----------|
| Folders as copies | Each folder holds its own copy | A move is a copy plus a delete, and a message in two folders is stored twice |
| Many-to-many table | One `message_labels` row per label, keyed by user, label, date | A few extra rows per message, and listing any label is one range scan |
| Per-user list with label bitmaps | One row per message with a bitmap of its labels | Smallest storage, but listing one label scans every message |

The default is the many-to-many table. The extra rows cost about 100 bytes against a 70 KB message, and the inbox query becomes one range scan on `(user_id, INBOX, date desc)`.

Conversations are a `thread_id` on the message row. On arrival, look up the `In-Reply-To` and `References` header ids in this mailbox's `header_ids` table and join the matching thread. Otherwise fall back to the normalized subject (strip `Re:` and `Fwd:`), or start a new thread.

## 6. High-level design

```mermaid
flowchart TB
    Remote[Remote SMTP Servers] --> GW["Inbound SMTP Gateway<br/>(auth checks, blocklists)"]
    GW --> Filter["Spam and Virus Filter"]
    Filter --> Q[Delivery Queue]
    Q --> DW[Delivery Workers]
    DW --> Blob[("Object Storage<br/>bodies, attachments")]
    DW --> Meta[(Mailbox Store<br/>sharded by user)]
    DW --> Idx[(Per-User Search Index)]
    DW --> Push[Push Service]
    Push --> Client[Web and Mobile Clients]
    Client --> API[Mail API and IMAP]
    API --> Meta
    API --> Idx
    API --> OutQ[Outbound Queue]
    OutQ --> OutSMTP[Outbound SMTP] --> Remote
```

- Inbound gateway: accepts SMTP connections, checks sender authentication (SPF, DKIM, DMARC) and blocklists, and rejects obvious spam before it costs anything.
- Spam and virus filter: scores content inline, before the acknowledgment, so it must finish well inside the remote server's timeout. Likely spam is kept under a Spam label for a limited time, so users can rescue mistakes.
- Delivery queue and workers: the gateway acknowledges only after the message is durable in a replicated [queue](../patterns/message-queues.md). Workers write the blob, the rows, and a history entry.
- Search index: an inverted index per user over subject, body, and sender, built within seconds (see [database indexing](../patterns/database-indexing.md)).
- Push service: tells connected clients to fetch the delta.
- Outbound queue and SMTP: sending is asynchronous because remote servers are often slow or down. Workers retry with growing delays for a few days, then bounce.

The receive path is where mail gets lost, so walk it:

```mermaid
sequenceDiagram
    participant R as Remote SMTP
    participant G as Gateway
    participant Q as Queue
    participant W as Worker
    R->>G: MAIL FROM, RCPT TO, DATA
    Note over G: auth checks<br/>spam score
    G->>Q: append message
    Q-->>G: replicated
    G-->>R: 250 OK
    Q->>W: deliver
    Note over W: write blob, rows, history<br/>update search index<br/>push "mailbox changed"
```

The `250 OK` is a promise. Once the gateway sends it, the remote server deletes its copy, so everything before that line must be durable and everything after it retryable. If the queue is unreachable, return a temporary failure (a 4xx reply) and the remote server retries.

## 7. Bottlenecks and trade-offs

- Index freshness vs cost: index asynchronously, so new mail is searchable within seconds.
- Strong durability for mail vs eventual consistency for secondary indexes: the rows and blob are the truth, and the index can be rebuilt from them.
- Mailing lists: a message to 100,000 recipients is one attachment blob and 100,000 small body and metadata writes across shards. A user receiving thousands of messages a minute is a hot shard, so quotas protect it.
- Outbound delivery is bounded by remote servers. Per-destination queues stop one slow domain from blocking the rest.

The most common follow-up is why the search index is per user instead of global. A query is always scoped to one mailbox, so a global index would hold billions of entries for a common word and discard almost all of them by user. A per-user index is tens to hundreds of megabytes, sits on the mailbox shard, and can be rebuilt from that user's messages.

## The deep dives to expect

**How do you deduplicate attachments across users?** Hash the content on delivery and look it up in the attachments table. If it exists, point the new message at the existing blob and increment the reference count, otherwise upload it. Access control stays on the message row, so sharing bytes never shares visibility.

**How does the spam filter improve?** It is a classifier fed by sender reputation, authentication results, and content features. Its training labels come from users pressing Report spam and Not spam.

**How does a client fetch only what changed?** Every mailbox write appends a history row with a rising id. A client sends the last id it saw and receives the adds, removes, and label changes since then. IMAP clients get the same through modification sequences. See [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md) for the push channel.

**What happens when a user deletes a message?** Deleting adds the Trash label, a metadata write. A background job purges messages past the retention period: it removes the rows, writes a tombstone to history so clients drop their copies, and decrements attachment reference counts.

## Related pages

- Deduplicated blobs with reference counts: [design Dropbox](design-dropbox.md).
- Delivering messages to devices and syncing state: [design WhatsApp](design-whatsapp.md).
- The store behind the mailbox metadata: [Bigtable](../deep-dives/bigtable-wide-column-store.md).

## Go deeper

- Full worked solution: the chapter [Designing Gmail](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-gmail-rafay?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-gmail) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-gmail), a 10-step walkthrough.
- The mobile client design: the lesson [Email Client](https://www.designgurus.io/course-play/grokking-modern-mobile-system-design-interview/doc/email-client?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-gmail) in [Grokking Modern Mobile System Design Interview](https://www.designgurus.io/course/grokking-modern-mobile-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-gmail).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-gmail)
