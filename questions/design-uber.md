# Design Uber

> A ride-hailing service that matches riders with nearby drivers in real time and tracks the trip.

This question grades two things that conflict. Location updates arrive at a rate no database wants, and they may be slightly wrong. The trip record changes rarely, and it may never be wrong. The interviewer wants both handled, joined by a matching step that never gives one driver to two riders.

## 1. Requirements

**Functional**
- Drivers publish their location continuously.
- A rider requests a ride and is matched with a nearby driver.
- Both sides see live location during the trip.
- The rider sees the price, with any surge, before requesting.

**Non-functional**
- Low latency for matching and location updates.
- High availability.
- Handles dense, hot areas (city centers at rush hour).
- Location is best-effort. Trip state and payment are strongly consistent.

Worth agreeing out loud: a driver position four seconds old is fine, because the car has moved at most a block. A trip matched twice, or paid twice, is a refund, so the two kinds of data get different stores.

## 2. Estimation

Assume 2 million drivers online at the global peak, each sending a position every 4 seconds.
- Location writes: 2 million divided by 4 is 500,000 updates per second.
- Index memory: a driver entry (id, coordinates, timestamp, cell id) is about 40 bytes, 100 with overhead. For 5 million known drivers that is 500 MB, so the index fits in memory.
- Ride requests: 1 million rides per hour at peak is under 300 per second.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

The numbers rule out a database write per ping, because each write is replaced four seconds later. They also say what to shard: the index, by region, so matching never crosses regions.

## 3. API

- `POST /drivers/location` with driver id and coordinates, every 4 seconds, in practice a message on a persistent connection. See [WebSockets, SSE, and long polling](../patterns/long-polling-websockets-sse.md).
- `POST /rides` with pickup, destination, and quoted fare id; returns a trip id in state `requested`.
- `POST /rides/{id}/accept` from the driver app, in reply to an offer.
- `GET /rides/{id}/location` for live trip tracking.

## 4. Data model

Two key spaces:

```
drivers_live (memory):  driver_id -> lat, lng, updated_at, cell_id, status
cell_index (memory):    cell_id -> set of driver_id
trips (durable):        trip_id (PK) | rider_id | driver_id | state | pickup | dropoff | surge
trip_locations:         trip_id, ts -> lat, lng   (append only, sampled)
```

Access patterns: update one driver by id, list drivers by cell, conditionally update one trip by id, append locations by trip. The live data needs no durability, so it lives in memory with the latest ping winning. The trip row needs conditional updates, which a relational store provides; the append-only trail suits a wide-column store.

## 5. Finding nearby drivers and dispatching one

To find nearby drivers quickly, you need a spatial index, not a full scan. With cells, the search becomes a key lookup: compute the rider's cell, then read it and its eight neighbors.

| Technique | Idea | Update cost | Query cost |
|-----------|------|-------------|------------|
| Plain lat/long grid | Fixed squares of equal size | Constant | Nine cells, but a downtown square holds thousands |
| Geohash or S2 cells | Encode lat/long into a cell id; nearby points share a prefix | Constant: move the id between two sets | Cell plus neighbors; a finer level where dense |
| Quadtree | Recursively divide space into quadrants; dense areas split deeper | A move can split or merge nodes; hard to shard | Tree walk; adapts to density by itself |

The default is S2 cells (or geohash) about a kilometer across, in memory and sharded by region. Updates are constant time, which matters most at 500,000 per second, and hot areas get a finer level. The index is a cache, rebuilt from the stream after a restart.

The matching flow runs on top of the index:

```mermaid
sequenceDiagram
    participant R as Rider app
    participant D as Dispatch
    participant G as Geo index
    participant V as Driver app
    R->>D: POST /rides
    D->>G: drivers in cell + neighbors
    G-->>D: candidate ids
    D->>D: rank by ETA
    D->>D: lock best driver, 15s TTL
    D->>V: offer trip
    alt accepts in time
        V-->>D: accept
        D-->>R: matched, driver details
    else timeout or decline
        D->>D: release lock, offer next
    end
```

Ranking uses ETA from the road graph, as in [Google Maps](design-google-maps.md), not straight-line distance: a driver across a river may be 200 meters away and ten minutes out. The offer goes to one driver, or a small batch, under a lock on each driver id that expires in about 15 seconds. See [distributed locking](../patterns/distributed-locking.md).

## 6. High-level design

```mermaid
flowchart TB
    Driver[Driver app] -->|location every 4s| GW[Connection gateway]
    GW --> Stream[Location stream]
    Stream --> Loc[Location service]
    Loc --> Geo[(In-memory geo index<br/>sharded by region)]
    Rider[Rider app] --> Match[Dispatch service]
    Match --> Geo
    Match --> ETA[ETA and routing]
    Match --> Trip[Trip service]
    Trip --> DB[(Trip store)]
    Trip -->|completed event| Pay[Payment service]
    Match --> Surge[Surge pricing<br/>per cell]
```

- Location updates flow through a stream (see [message queues](../patterns/message-queues.md)) into the in-memory geo index.
- Dispatch reads the index for the rider's area, applies rules (rating, car type), and runs the offer loop.
- The trip service owns the state machine: `requested`, `matched`, `en_route`, `in_progress`, `completed`, `canceled`. Every change is a conditional update such as `UPDATE trips SET state = 'matched' WHERE id = ? AND state = 'requested'`, so a retried accept or a late cancel is rejected unless the state matches.
- Surge pricing watches, per cell, the ratio of open requests to available drivers over a sliding window. The multiplier is shown with the quote and frozen at request time.
- On `completed`, the [payment service](design-payment-system.md) charges the card with the trip id as the idempotency key, so a retry never charges twice and a slow card network never blocks dispatch.
- Live tracking pushes the driver's latest indexed position to the rider over the persistent connection and samples it into `trip_locations`.

The ride request is the path that matters: index, ETA, lock, push to the driver, all while the rider waits, inside one region's shard.

## 7. Bottlenecks and trade-offs

- Location write volume: a stream and in-memory index, never a database write per ping. If the stream falls behind, drop a driver's old pings rather than queueing them.
- Geo hotspots: one cell at an airport or stadium can hold thousands of drivers. Use finer cells there, cap candidates per query, and at airports run a first-in first-out queue for waiting drivers.
- Matching latency vs match quality: waiting one or two seconds lets you batch requests and minimize total ETA; a greedy instant match gives worse pickups.

The most common follow-up is how two riders are kept from getting the same driver. The index alone cannot do it, because two dispatch workers can read the same candidate list at the same instant. The lock on the driver id covers the offer window: one worker may offer that driver, and the expiry means a crashed worker never strands them. The conditional update covers the accept: moving the trip from `requested` to `matched` succeeds once, so a second accept, from a batched offer or a late reply, is rejected.

## The deep dives to expect

**Why not write pings to the database?** Half a million writes per second, each overwritten four seconds later, is waste. A sampled trail goes to a cheap append-only store for receipts and disputes.

**What happens at a cell boundary?** A rider at the edge of a cell has nearby drivers in the next cell. That is why the query reads the neighbors, and widens to the next ring if nine cells return too few.

**How do you compute ETA for many candidates fast?** Precompute travel times per cell pair on the road graph, then refine only the top few with a live route.

**How does surge avoid oscillation?** If every rider in a cell sees the price double and waits, demand collapses and then returns at once. Move the multiplier in small steps and freeze each quote for a minute.

## Related pages

- The index on its own: [design a proximity service](design-proximity-service.md).
- The same loop with couriers carrying several orders: [design food delivery](design-food-delivery.md).
- What happens after `completed`: [design a payment system](design-payment-system.md).

## Go deeper

- Full worked solution: the lesson [Designing Uber backend](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-uber-backend?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber) in [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber).
- A second, condensed walkthrough: the lesson [Design Uber/Lyft](https://www.designgurus.io/course-play/system-design-interview-crash-course/doc/design-uberlyft?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber) in [System Design Interview Crash Course](https://www.designgurus.io/course/system-design-interview-crash-course?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber).
- The same system as microservices: the lesson [Case Study: A Ride-Hailing Platform](https://www.designgurus.io/course-play/grokking-microservices-for-system-design-interviews/doc/case-study-a-ridehailing-platform?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber) in [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber).
- The Redis design: the lesson [Design Uber Driver Matching](https://www.designgurus.io/course-play/grokking-redis/doc/85-design-ubers-driver-matching?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber) in [Grokking Redis](https://www.designgurus.io/course/grokking-redis?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber).
- The mobile client design: the lesson [Ride Hailing](https://www.designgurus.io/course-play/grokking-modern-mobile-system-design-interview/doc/ride-hailing?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber) in [Grokking Modern Mobile System Design Interview](https://www.designgurus.io/course/grokking-modern-mobile-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber).
- For harder problems like this: [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-uber)
- The mobile client for this design: [Design a ride-hailing app](https://github.com/design-gurus/mobile-system-design-interview/blob/main/questions/design-a-ride-hailing-app.md), in the free Mobile System Design Interview guide
