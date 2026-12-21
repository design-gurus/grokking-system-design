# Design a payment system

> Process payments reliably, without double-charging, with an accurate record of every transaction.

This question is graded on correctness, not throughput. The traffic is modest, so the interviewer spends the round on what happens when a call is retried, when the provider times out, and when two records of the same money disagree. Every component you draw should make one of those safe.

## 1. Requirements

**Functional**
- Charge a customer and pay out to a merchant.
- Integrate with external payment providers.
- Track the state of every transaction.
- Refund a payment, in full or in part.

**Non-functional**
- Correctness above all (no lost or double payments).
- Strong consistency for money.
- Auditable and reconcilable.

Worth agreeing out loud: you are not building a card network. A payment service provider (PSP, such as Stripe) talks to the banks; your system decides what to ask it, records the answer, and keeps the ledger.

## 2. Estimation

Assume 1 million payments per day.
- Average rate: 1 million divided by 86,400 seconds is about 12 per second.
- Peak: 10x the average, about 120 per second.
- Ledger growth: each payment writes at least two ledger entries (a debit and a credit). At 3 entries and 200 bytes each, that is 600 MB per day, about 220 GB per year.

Say what these numbers rule out. A hundred writes per second and a few hundred gigabytes per year fit in one relational database with replicas; sharding is not needed. What they force is retry handling: a card authorization takes from a few hundred milliseconds to a few seconds, so dozens of calls are in flight at once, and any can time out.

## 3. API

- `POST /payments` with `{ amount, currency, orderId, paymentMethodToken }` and an `Idempotency-Key` header returns `{ paymentId, status }`.
- `GET /payments/{paymentId}` returns the current state.
- `POST /payments/{paymentId}/refunds` with `{ amount }` and an `Idempotency-Key` header returns `{ refundId, status }`.

Every call that moves money carries a caller-chosen idempotency key, and `paymentMethodToken` is a provider-issued reference, never a card number. See [idempotency](../patterns/idempotency.md).

## 4. Data model

```
payments:        payment_id (PK) | order_id | amount_minor | currency | state | provider_ref | idempotency_key (unique) | updated_at
refunds:         refund_id (PK) | payment_id | amount_minor | state | idempotency_key (unique)
ledger_entries:  entry_id (PK) | transaction_id | account_id | direction (debit or credit) | amount_minor | created_at
accounts:        account_id (PK) | owner_type (customer, merchant, platform, provider) | currency
outbox:          event_id (PK) | payment_id | payload | published_at
```

Amounts are integers in minor units (cents), never floating point, because a float cannot represent 0.10 exactly. Access patterns are a lookup by `payment_id` or `idempotency_key`, an append to `ledger_entries`, and a sum per account. The state change and the ledger append must commit together, the argument for a relational database. See [strong vs eventual consistency](../cheat-sheets/strong-vs-eventual-consistency.md).

## 5. Making retries safe: idempotency and the double-entry ledger

The idempotency key comes first: before calling the provider, the service inserts it into `payments` under a unique constraint. If the insert fails, the request already exists, and the service returns its current state instead of charging again.

| Ledger approach | How | Trade-off |
|-----------------|-----|-----------|
| Balance column updated in place | `UPDATE accounts SET balance = balance + x` | Simple, but history is lost |
| Single-entry log | One row per movement, balance by summing | Keeps history, but a bug can create money from nothing |
| Double-entry, append-only | Each transaction writes a debit and an equal credit | More rows, but the books sum to zero and every cent is traceable |

Double-entry is the default. Every transaction must sum to zero, so one check catches a whole class of bugs. Entries are never updated or deleted; a correction is a new transaction that reverses the old one. Balances are sums, with periodic snapshots to keep the sum cheap. This is [event sourcing](../patterns/event-sourcing-cqrs.md) applied to money.

**Why the state machine is the unit of correctness.** A payment is `created`, then `authorized` (funds reserved), then `captured` (funds moved), or it ends in `failed`. A full refund later moves it to `refunded`; a partial refund is a `refunds` row and the payment stays `captured`. Settlement, the provider paying captured funds into your bank days later, is not a state; reconciliation reads it from the settlement file. Each transition is one database transaction that checks the current state, writes the new state, and appends that step's ledger entries. A transition the current state does not allow is rejected, so a duplicate webhook or a resuming worker can never move money twice. That is how at-least-once delivery becomes an exactly-once effect.

## 6. High-level design

```mermaid
flowchart TB
    Client[Checkout Client] --> GW[API Gateway]
    GW --> PS[Payment Service]
    PS --> DB[("Payments DB<br/>payments, ledger, outbox")]
    PS --> PSP["Payment Provider<br/>(PSP such as Stripe)"]
    PSP -->|webhooks| WH[Webhook Handler]
    WH --> DB
    DB --> OR[Outbox Relay]
    OR --> MQ[Message Queue]
    MQ --> Wallet["Wallet, Notifications"]
    PSP -.->|settlement file| Recon[Reconciliation Job]
    DB -.-> Recon
```

- The payment service owns the state machine, the idempotency check, and the ledger write for charges, refunds and merchant payouts; nothing else writes to the ledger.
- The client sends the card straight to the provider and receives a token, so the number never crosses your servers and the compliance boundary (PCI DSS scope) stays small.
- The webhook handler verifies the provider's signature and applies asynchronous outcomes as state transitions.
- The outbox relay publishes events committed with the state change to a [message queue](../patterns/message-queues.md); wallet and notification services consume them.
- The reconciliation job compares the settlement file against the ledger.

The path that matters most is when the provider does not answer:

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Payment Service
    participant D as Payments DB
    participant S as Provider
    C->>P: POST /payments, key k
    P->>D: insert k, state created
    P->>S: authorize, same key k
    Note over P,S: timeout, outcome unknown
    P->>S: repeat authorize, key k
    S-->>P: authorized, original result
    P->>D: authorized, ledger, outbox
    P-->>C: 200 authorized
    Note over C,P: reply lost, client retries
    C->>P: POST /payments, key k
    P->>D: k exists, read state
    P-->>C: 200 same result
```

A timeout says nothing about the outcome; the charge may have succeeded and the reply was lost. Never retry a money-moving call with a fresh key. Repeat it with the same provider key, and an idempotent provider returns the original outcome instead of charging again.

## 7. Bottlenecks and trade-offs

- Provider outages: a [circuit breaker](../patterns/circuit-breaker.md) holds new payments in `created` instead of timing out every request.
- Latency vs safety: writing state before and after every provider call adds two database round trips, a few milliseconds next to the provider call.
- Webhook ordering: events arrive late, twice, or out of order; the state machine drops a transition that no longer applies.

The most common follow-up is reconciliation. Your ledger says what you believe happened; the settlement file says what moved. A daily job matches the two by provider reference and amount; every mismatch becomes a case, such as a payment you marked failed that the provider captured. Reconciliation is not a sign of failure; it bounds how long a disagreement can survive.

## The deep dives to expect

**What if the service crashes between writing `created` and recording the outcome?** A sweeper job queries the provider for every payment stuck in `created` longer than a minute and applies the answer as a normal transition.

**How do you publish payment events without losing them?** The outbox row commits in the same transaction as the state change, and a relay publishes it. If the relay crashes after publishing but before marking the row, the event goes out twice, so consumers must be idempotent.

**How does a refund work?** A refund is a new transaction in the opposite direction, never a deletion of the originals. It carries its own idempotency key and is capped at the captured amount less earlier refunds.

**Why strong consistency here when so many systems choose eventual?** A balance that is briefly wrong can authorize a payout that should not exist. The database is small enough that one primary with synchronous replicas is not a bottleneck. See [consistency models](../patterns/consistency-models.md).

## Related pages

- The pattern that carries this design: [idempotency](../patterns/idempotency.md).
- Publishing events atomically with the state change: [outbox pattern](../patterns/outbox-pattern.md).
- A system that calls this one under load: [design Ticketmaster](design-ticketmaster.md).

## Go deeper

- Full worked solution: the chapter [Designing Payment System](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-payment-system?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system), an 8-step walkthrough.
- A second, condensed walkthrough: the lesson [Design Stripe Payment Gateway](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-stripe-payment-gateway?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system).
- The API contract: the lesson [Capstone: Design a Payment API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-payment-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system).
- The same system as microservices: the lesson [Case Study: A Payments and Wallet Platform](https://www.designgurus.io/course-play/grokking-microservices-for-system-design-interviews/doc/case-study-a-payments-and-wallet-platform?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system) in [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-payment-system)
- The API contract for this system: [Design a payments API](https://github.com/design-gurus/api-design-interview/blob/main/questions/design-a-payments-api.md), in the free API Design Interview guide
