# Design a flash sale system

> Sell a limited quantity of items to a massive burst of concurrent buyers, without overselling.

This question grades one idea above all: almost every request in a flash sale is a request you must refuse. A few thousand units meet millions of buyers in the first seconds, so the design is about shedding load before it reaches inventory. The interviewer then checks that the inventory decrement stays correct under every failure.

## 1. Requirements

**Functional**
- Sell a fixed inventory (for example 10,000 units).
- Accept orders during a short, intense window.
- Never sell more than the available stock.
- Limit each buyer to a small number of units, often one.

**Non-functional**
- Handle an enormous traffic spike.
- No overselling (strong consistency on inventory).
- Be fair and responsive under load.

Worth agreeing out loud: overselling cannot be undone, because a refund after a confirmed order is a broken promise, while rejecting a buyer is a lesser failure. That asymmetry decides every trade-off below.

## 2. Estimation

Assume 10,000 units, 2 million interested buyers, and a sale that opens at a fixed second.
- Arrival shape: half of the buyers click within the first 10 seconds. One million requests in 10 seconds is 100,000 per second.
- Inventory writes actually needed: 10,000 successful decrements. Sold out in 60 seconds, that is about 170 writes per second. Sold out in 5 seconds, it is 2,000 per second.
- Ratio: 200 attempts per unit, so over 99 percent of purchase attempts must fail.

The numbers say where the problem is. The inventory store sees only admitted buyers, successful and rejected, so a few thousand writes per second, which one Redis instance can serve. The edge needs to absorb hundreds of thousands of requests per second, which only a CDN and stateless layers can do.

## 3. API

- `POST /sale/{id}/queue`: join the waiting room, returns `{ position, pollAfter }` and later `{ admissionToken }`.
- `POST /sale/{id}/reserve` with `{ admissionToken, idempotencyKey }`: returns `{ reservationId, expiresAt }` or `SOLD_OUT`.
- `POST /orders` with `{ reservationId, paymentToken, idempotencyKey }`: confirms the purchase.

An idempotency key means a retry after a timeout returns the earlier result rather than taking a second unit. See [idempotency](../patterns/idempotency.md). The admission token is signed and short-lived, so the sale API verifies it without a store lookup.

## 4. Data model

- Sale: id, product id, total stock, start time, per-user limit.
- Inventory counter: one key per sale holding the units still available.
- Reservation: id, sale id, user id, status (held, paid, released), expires_at.
- Order: id, reservation id, user id, payment id, created_at.

Access patterns: one hot counter decremented thousands of times per second, a reservation looked up by id, and a per-user count. The counter belongs in memory, because it is a single key under contention. Reservations and orders belong in a transactional database, because they are the record of money. See [SQL vs NoSQL](../cheat-sheets/sql-vs-nosql.md).

## 5. The inventory decrement

Everything upstream can be approximate. This operation cannot.

| Option | How | Trade-off |
|--------|-----|-----------|
| Database row, conditional update | `UPDATE stock SET count = count - 1 WHERE sale_id = ? AND count > 0`, check rows affected | Correct and durable, but one row takes every write, so a few thousand per second is the ceiling |
| Redis counter, conditional decrement | A Lua script reads the count, decrements only if it is above zero, and returns the result | Tens of thousands per second; memory only, so the database must be able to rebuild it |
| Pre-allocated tokens equal to stock | Push 10,000 tokens into a list before the sale; `LPOP` hands out one each | Cannot oversell by construction; a release pushes a token back |

The default is Redis, counter or token list, with reservations recorded in the database. If the counter is lost, the database holds every reservation, so the counter can be rebuilt as total stock minus held and paid reservations.

**Reservation, then payment.** A successful decrement creates a reservation with a short expiry, often 5 to 10 minutes. If payment fails or the window expires, the reservation is moved from held to released with a conditional update, and only the update that changed the row increments the counter. A sweeper and a failed payment callback therefore cannot both return the same unit, and a return after sold out adds exactly one unit for the next admitted buyer.

**One unit per buyer.** Run the per-user check and the decrement as one atomic step, in Redis a single Lua script. The script decrements and adds the user to the sale's buyer set only if the count is above zero and the user is not already in the set. Redis runs the script without interleaving other commands, so ten parallel requests from one account take one unit, not ten.

## 6. High-level design

```mermaid
flowchart TB
    U[Buyers] --> CDN["CDN: product page, countdown"]
    U --> Edge["Edge: rate limit, bot check"]
    Edge --> WR["Waiting room: admission tokens"]
    WR -->|admit at a fixed rate| API[Sale API]
    API --> Inv[(Redis inventory counter)]
    API --> DB[("SQL: reservations, orders")]
    API --> Pay[Payment service]
    Pay --> MQ[["Queue: confirmations, releases"]]
```

- The CDN serves everything but the buy button, so a buyer who refreshes twenty times never reaches an origin. See [CDN](../patterns/cdn.md).
- The edge drops obvious abuse: per-IP and per-account limits, a bot challenge, and rejection of requests before the start time. See [rate limiting](../patterns/rate-limiting.md).
- The waiting room gives everyone a position and admits a fixed number of buyers per second, set to what the sale API can serve. See [backpressure](../patterns/backpressure.md).
- Confirmations and releases flow through a queue. See [message queues](../patterns/message-queues.md).

The purchase path, including the release when payment fails:

```mermaid
sequenceDiagram
    participant B as Buyer
    participant A as Sale API
    participant R as Redis
    participant D as SQL
    B->>A: reserve + token
    A->>R: Lua: limit, DECR
    alt stock remains
        A->>D: insert reservation
        A-->>B: reservation id
        B->>A: pay
        A->>A: charge card
        alt payment succeeds
            A->>D: mark paid, order
            A-->>B: confirmed
        else fails or times out
            A->>D: held to released
            A->>R: INCR stock
            A-->>B: expired
        end
    else sold out
        A-->>B: sold out
    end
```

The order of operations is the point. The admission token is verified before any store is touched. The limit and the decrement happen in one atomic step, and payment, the slowest and least reliable step, runs only for buyers who already hold a reservation.

## 7. Bottlenecks and trade-offs

- Fairness vs first come first served: strict ordering needs one global queue, which becomes the bottleneck. Random admission among buyers who arrived in the same second scales better.
- Redis as a single point: run a replica with automatic failover. Replication is asynchronous, so a failover can lose recent decrements, and a count that is too high oversells. Pause admission and rebuild the counter from the reservation table before resuming. See [replication](../patterns/replication.md).
- Hot key: one sale is one key, and no sharding scheme removes that. Splitting the stock across several counters raises throughput, but one counter may read zero while another still has units.

The most common follow-up is what happens when the inventory store fails during the sale. Stop admitting buyers at the waiting room. Rebuild the counter from the reservation table, which is the durable record, then resume admission. A decrement whose reservation insert never happened is recovered the same way, since the rebuild counts reservations, not decrements. The counter is a performance device over a durable truth.

## The deep dives to expect

**How do you handle bots?** Require an account older than the sale announcement, add a browser challenge at the waiting room, and cap purchases per payment instrument and shipping address. The per-user limit inside the inventory step is the final guard.

**Why not let the database handle the decrement?** It can, up to a few thousand writes per second on one row. The risk is that one slow query during the spike stalls the whole order path behind the row lock.

**What does the buyer see while waiting?** A position in line, refreshed by polling every few seconds. Polling is cheaper than a million open connections, and the waiting page itself is static.

**How is this different from Ticketmaster?** Flash sale inventory is counted, not identified, so one counter replaces a table of seats. The waiting room, the hold with expiry, and payment with release are the same shape.

## Related pages

- The same hold and release shape with identified seats: [design Ticketmaster](design-ticketmaster.md).
- The admission layer in depth: [design a rate limiter](design-rate-limiter.md).
- Charging the card and handling payment failures: [design a payment system](design-payment-system.md).

## Go deeper

- Full worked solution: the chapter [Designing Flash Sale System](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-a-flash-sale-for-an-ecommerce-site?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-flash-sale-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-flash-sale-system), a 7-step walkthrough.
- The Redis design: the lesson [Design Flash-Sale Inventory](https://www.designgurus.io/course-play/grokking-redis/doc/86-design-flashsale-inventory?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-flash-sale-system) in [Grokking Redis](https://www.designgurus.io/course/grokking-redis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-flash-sale-system).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-flash-sale-system)
