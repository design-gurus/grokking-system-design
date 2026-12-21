# Design WhatsApp

> A real-time messaging service for one-to-one and group chats, with delivery status and presence.

This question is graded on what a request-response design cannot do: holding millions of open connections, finding the server that holds a recipient, and proving that no message is lost.

## 1. Requirements

**Functional**
- Send and receive messages in one-to-one and group chats.
- Delivery and read receipts (sent, delivered, read).
- Online and last-seen presence.
- Message history.
- Share images, video, and files.

**Non-functional**
- Low latency (messages feel instant).
- High availability.
- Ordered delivery within a conversation.
- At-least-once delivery; no lost messages.
- Private: the server cannot read message content.

Worth agreeing out loud: history lives on the phone, and the server deletes each message once delivered, so it stores only undelivered messages. Also agree on a group size cap.

## 2. Estimation

Assume 500 million daily users and 100 billion messages per day.
- Messages: 100 billion divided by 86,400 seconds is about 1.2 million per second, or 3.5 million at 3x peak.
- Connections: 20 percent of daily users online at once is 100 million connections. An idle connection costs tens of kilobytes, so at 200,000 per server that is about 500 chat servers.
- Undelivered storage: 5 percent of messages waiting a day for an offline recipient is 5 billion messages at 200 bytes, about 1 TB.

100 million connections cannot fit on one machine, so a connection fleet plus a registry mapping each user to a server is the center of the design. Storage stays small, and every per-message step must be cheap: one write, one lookup, one push.

## 3. API

- `send_message { conversation_id, client_msg_id, ciphertext, media_ref? }` is a WebSocket frame and returns `{ server_msg_id, seq }`.
- `ack { server_msg_id, state }` where state is `delivered` or `read`, sent by the recipient's device.
- `POST /media/upload-url` returns a signed URL for object storage and the `media_ref` the message will carry.

`client_msg_id` is the retry key: a resend returns the same `server_msg_id` instead of storing a duplicate. See [idempotency](../patterns/idempotency.md).

## 4. Data model

```
connections:  user_id (partition)  |  device_id (sort)  |  chat_server_id  |  expires_at
messages:     conversation_id (partition)  |  seq (sort)  |  server_msg_id  |  sender_id  |  ciphertext  |  media_ref
deliveries:   server_msg_id (partition)  |  recipient_device (sort)  |  state
groups:       group_id (PK)  |  member_ids[]  |  admin_ids[]
presence:     user_id (PK)  |  status  |  last_seen
```

Access patterns: find each device's server by user id, append a message to a conversation, read a conversation's undelivered tail on reconnect, and read a group's member list. All are key lookups or short range reads under one partition key, so a wide-column store partitioned by `conversation_id` and sorted by `seq` fits, with connections and presence in memory. See [sharding](../patterns/sharding-partitioning.md).

## 5. Pushing a message to the right phone

| Approach | How | Trade-off |
|----------|-----|-----------|
| Short polling | Client asks every few seconds | Simple, but wasteful and seconds late |
| Long polling | Server holds a request until a message arrives | Near real time, but one HTTP request per message |
| WebSocket | One persistent two-way connection per device | Cheapest per message, but the server tracks every connection |

WebSocket is the default: at this volume an HTTP request per message is the deciding cost, and the price is state on the chat servers. See [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md).

**The connection registry.** On connect, the chat server writes `user_id, device_id -> chat_server_id` into a shared in-memory store with a short TTL (time to live), refreshed by each heartbeat. The message service looks up the recipient's devices and forwards to their servers; no entry means offline.

**The three states.** *Sent*: the message was written durably and the sender's server replied, one tick. *Delivered*: the recipient's device acked and the ack traveled back, two ticks. *Read*: the recipient opened the chat, blue ticks.

**Offline recipients.** The message waits in the store as `undelivered` while a push notification with no content wakes the phone. On reconnect, the client reports its last `seq` per conversation and the server streams the rest. Once every device has acked delivered, the server deletes its copy.

**Ordering.** Phone clocks disagree, so timestamps cannot order messages. An atomic counter per conversation assigns `seq` at write time, clients render in that order, and a gap triggers a fetch.

**Groups.** The sender transmits one copy; the server reads the member list, writes one delivery row per member, and pushes to those online. A group of 1,024 costs 1,024 pushes per message, so size is capped.

**End-to-end encryption.** The devices agree on keys, and the server stores and forwards ciphertext only, so it cannot search, moderate, or back up content.

**Media.** The client uploads to [object storage](../cheat-sheets/object-vs-block-vs-file-storage.md) through a signed URL, the message carries only the reference, and the recipient downloads the same way, so the bytes never cross the chat servers.

**Presence.** Each device sends a [heartbeat](../patterns/heartbeats.md) every 30 seconds; two misses mark it offline and record `last_seen`. Push presence changes only to contacts with that chat open, or presence becomes the largest fan-out.

## 6. High-level design

```mermaid
flowchart TB
    A[Sender device] -->|WebSocket| CS1[Chat Server A]
    CS1 -->|register on connect| REG[(Connection Registry)]
    CS1 --> MQ[Message Queue]
    MQ --> MS[Message Service]
    MS --> DB[(Message Store)]
    MS -->|look up recipient| REG
    MS --> CS2[Chat Server B]
    CS2 -->|WebSocket| B[Recipient device]
    MS --> PN[Push Notification Service]
    A -.->|upload| OBJ[(Object Storage)]
    B -.->|download| OBJ
```

- Chat servers hold the WebSockets and forward frames; they hold no message data.
- The [message queue](../patterns/message-queues.md) absorbs spikes before the message service, which assigns `seq`, writes the store, looks up and routes to the recipient's servers, and calls the push provider for offline devices.

The send path is what matters, so walk it with all three acks:

```mermaid
sequenceDiagram
    participant A as Sender
    participant S1 as Chat Server A
    participant M as Message Service
    participant B as Recipient
    A->>S1: send_message
    S1->>M: publish to queue
    Note over M: assign seq, write store
    M-->>S1: stored
    S1-->>A: sent (one tick)
    M->>B: push, via Chat Server B
    B-->>M: ack delivered
    Note over M: delete copy once<br/>all devices acked
    M->>S1: delivered
    S1-->>A: delivered (two ticks)
    B-->>M: ack read
    M->>S1: read
    S1-->>A: read (blue ticks)
```

Only the sent tick waits for the durable write; nothing else blocks the sender. Chat Server B relays each push and ack.

## 7. Bottlenecks and trade-offs

- A chat server crash drops 200,000 connections; clients reconnect with randomized backoff while stale registry entries expire.
- The registry is read on every message, so shard it by user id and replicate it.
- Delivery guarantees vs latency: at-least-once plus client-side dedup by `server_msg_id` beats exactly-once.

The most common follow-up is "what if a server dies mid-delivery?" Before the durable write, the sender saw no tick and resends with the same `client_msg_id`. After it, the queue redelivers the unacked event or the recipient's reconnect pulls the message, and a lost ack only causes a duplicate the client drops by id. Every failure reduces to a retry or a reconnect pull, both safe to repeat.

## The deep dives to expect

**How does a message reach the recipient's server?** The message service finds that server in the registry, then uses a direct internal call or a queue keyed by server. The direct call is faster and the queue survives a slow server, so most answers use both.

**How does a user with three devices get every message?** Each device is its own connection and registry entry. The deliveries table keeps a state per device, and the copy is deleted only when every device has acked.

**How is the registry kept correct when a server dies?** Entries carry a TTL of two heartbeat intervals, so a dead server's entries expire while its clients reconnect elsewhere. In between, a forward fails and falls back to the offline path.

**Why not keep history on the server?** Encrypted content cannot be searched or deduplicated there, and keeping 100 billion messages a day forever is a different product.

## Related pages

- The connection mechanism: [long polling, WebSockets, and SSE](../patterns/long-polling-websockets-sse.md).
- Waking offline users: [design a notification system](design-notification-system.md).
- Groups of hundreds of thousands: [design Discord](design-discord.md).

## Go deeper

- Full worked solution: the lesson [Design WhatsApp](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-whatsapp?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp), free to read as a preview.
- The same one-to-one messaging core: the lesson [Designing Facebook Messenger](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-facebook-messenger?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp).
- The same system as microservices: the lesson [Case Study: A Real-Time Chat and Presence System](https://www.designgurus.io/course-play/grokking-microservices-for-system-design-interviews/doc/case-study-a-realtime-chat-and-presence-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp) in [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp).
- The mobile client design: the lesson [Chat App](https://www.designgurus.io/course-play/grokking-modern-mobile-system-design-interview/doc/chat-app?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp) in [Grokking Modern Mobile System Design Interview](https://www.designgurus.io/course/grokking-modern-mobile-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp).
- The API contract: the lesson [Interview Question: Design a Chat API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-chat-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp).
- Read more (free): [How to Design a Real-Time Chat Application (WhatsApp)](https://www.designgurus.io/blog/design-chat-application?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-whatsapp)
- The client side of this design: [Design a chat app](https://github.com/design-gurus/frontend-system-design-interview/blob/main/questions/design-a-chat-app.md), in the free Frontend System Design Interview guide
- The mobile client for this design: [Design a chat app](https://github.com/design-gurus/mobile-system-design-interview/blob/main/questions/design-a-chat-app.md), in the free Mobile System Design Interview guide
