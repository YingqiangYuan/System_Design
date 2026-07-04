# Stream Processing: A Real-Time Engine That Computes the Moment Data Arrives

## 1. Starting With a Scenario

Imagine you're building dynamic pricing for a ride-hailing app. The goal is straightforward: if a region has noticeably more ride requests than available drivers online, prices should rise automatically, drawing more drivers toward that area while nudging some price-sensitive riders to travel at a different time. To pull this off, the system needs to continuously know "how many ride requests and how many online drivers are there in a given geographic grid over the last few minutes" — and that number needs to update within seconds. If it's late, it's useless: the rider has already gotten impatient, and the driver has already driven off somewhere else.

The underlying data source is a massive, continuous stream of events: every rider tap to request a ride, every few-second driver location heartbeat, the start and end of every trip. These events arrive at a rate of tens of thousands to hundreds of thousands per second, and they never stop.

Before adopting a dedicated stream processing engine, teams typically fall back on two approaches, neither of which holds up against this "continuous, sub-second, massive-scale" requirement:

- **Scheduled batch jobs.** Run an aggregation query every few minutes, tallying up request counts and driver counts from logs or a database over the past time window, then computing and writing back a new price. The problem is that a delay of several minutes is far too stale for pricing — during the exact minutes when demand spikes, riders are still seeing the old price, and by the time the price finally adjusts, the actual peak may already be over.
- **Accumulate counters inside the application process itself.** Have each service instance that processes events maintain a sliding window in memory, incrementing request and driver counts on its own. The problem is that events are scattered across many machines and many geographic partitions — each instance only sees a small slice of the global event stream, so no single instance can reconstruct the true real-time supply-and-demand ratio for a region. And the moment a machine restarts, whatever window state it accumulated in memory is wiped out, forcing it to start counting from scratch — the statistics become spotty, with no real fault tolerance to speak of.

At the root of it, the problem is this: a massive, never-ending event stream needs to be continuously aggregated into meaningful statistics, and the partially-computed results need to survive machine failures. Neither batch processing's "accumulate a batch, then compute" nor hand-rolled counters' "everyone computes independently, with no fault tolerance" can hold up to this scale and this real-time requirement.

---

## 2. How It Solves the Problem

The idea behind a stream processing engine is to turn "computation" itself into a continuously running, never-stopping process that sits directly on top of the event stream, computing the instant data arrives — rather than accumulating a batch first and then running a job over it. You're no longer "writing a SQL query, running it once, getting back a result" — instead you're "declaring a piece of continuous computation logic, deploying it as a long-running job that consumes the event stream on its own, maintains internal state, and keeps emitting the latest results over time windows."

This kind of computation typically sits downstream of an event stream (like Kafka), consuming raw upstream events, performing filtering, aggregation, windowing, and multi-stream joins, then writing the computed results downstream for business services to read in real time:

```mermaid
flowchart LR
Driver[Driver Location Heartbeat] --> Topic[(Event Stream: Kafka)]
Rider[Rider Ride Request] --> Topic
Topic --> Job[Stream Processing Job]
Job -->| aggregate by time window| State[(Job Internal State)]
State --> Job
Job -->| continuously emit results| Sink[(Result Stream/State Store)]
Sink --> Service[Pricing Service]
```

Internally, the job continuously tallies ride requests and available drivers for each geographic grid over a sliding time window (say, the last two minutes, refreshed every ten seconds). As the window moves, new results are produced immediately — no one needs to manually trigger a query. Input and output look roughly like this:

```json
{
"event_type": "ride_request",
"event_time": "2026-07-03T08:12:04Z",
"geo_cell": "H3-8a2830828",
"rider_id": "r-88213",
"requested_product": "UberX"
}
```

```json
{
"window_start": "2026-07-03T08:10:00Z",
"window_end": "2026-07-03T08:12:00Z",
"geo_cell": "H3-8a2830828",
"ride_requests": 214,
"available_drivers": 37,
"demand_supply_ratio": 5.78,
"suggested_multiplier": 1.6
}
```

With this layer in place, the downstream pricing service doesn't have to stitch together raw events itself or maintain its own window state — it just subscribes to the result stream and always gets "the latest conclusion computed for the most recent window," while the stream processing engine handles the underlying fault tolerance, state management, and out-of-order event handling.

---

## 3. Under the Hood

The core concept in stream processing is the "time window," and different window types correspond to different business semantics and implementation costs:

| Window type | How it works | Trade-offs and fit |
|---|---|---|
| Tumbling window | Fixed length, back-to-back, non-overlapping — e.g. compute once every two minutes | Simple to implement, good for "one result per period" scenarios, like total requests per minute |
| Sliding window | Fixed length, but advances by a fixed step, so windows overlap — e.g. a two-minute window that slides forward every ten seconds | Results update more frequently and more smoothly, but the same event gets counted in multiple windows, increasing computational cost. Good for scenarios like dynamic pricing that need second-level responsiveness |
| Session window | No fixed length — determined by gaps between events; a session is considered over once a certain idle period passes | Good for aggregating over "a continuous period of activity," like a full trip or a user session |

Beyond windowing, there are a few unavoidable core mechanisms:

- **Event time vs. processing time.** The moment an event actually happened (e.g. when a driver's heartbeat was generated) and the moment the engine actually processes it (which might arrive several seconds late due to network delay) are two different things. Windowing purely by processing time distorts results whenever there's network jitter, so mature stream processing engines support windowing by event time, using a watermark to decide "should this window keep waiting for late-arriving data or not."
- **State and fault tolerance.** The engine has to continuously maintain intermediate state per window and per key internally (e.g. the current request count for a given grid). If a compute node fails, that state can't simply be lost. The standard approach is to periodically checkpoint state, snapshotting it to durable storage, so that when a node restarts it can resume from the most recent checkpoint and keep computing — without needing to replay the entire event history from scratch.
- **Exactly-once semantics.** Whether an event could possibly get counted twice after a failure and restart directly affects whether the statistics are correct. Only with checkpointing combined with idempotent or transactional writes downstream can you achieve true end-to-end exactly-once processing — otherwise a crash and restart could leave prices computed incorrectly.

Stream processing and the event streams covered in the previous tutorial (like Kafka) are a natural pair: the event stream is responsible for durably storing data that can be replayed, while stream processing is responsible for running continuous logic on top of that data. The division of labor is clean, and the two almost always show up together. The line between stream processing and batch processing is equally clear: batch processing means "the data is already sitting there, so run a job over it once," while stream processing means "data flows in and gets computed simultaneously, with results continuously updating." The same business logic often runs on both legs — offline scenarios go to batch engines like Spark or EMR for historical backfills or reconciliation, while online scenarios go to stream engines like Flink for real-time data, with the two frequently serving as two legs of the same metric definition.

---

## 4. Case Study: Uber

Uber is a well-known North American ride-hailing platform, where riders request rides through a mobile app and the system matches and dispatches nearby drivers in real time, alongside related businesses like food delivery. Its core experience rests on two numbers that must update in real time: how much this ride will cost (dynamic pricing), and roughly when the driver will arrive (estimated time of arrival, or ETA). Both numbers are powered by continuous event streams, and Uber built its own real-time computation platform on Apache Flink to process them.

```mermaid
flowchart TB
subgraph Event Sources
AppDriver[Driver App<br/> location heartbeat] --> Kafka[(Event Stream: Kafka)]
AppRider[Rider App<br/> ride and trip events] --> Kafka
Traffic[Traffic and map data] --> Kafka
end
Kafka --> FlinkA[Flink Job<br/> supply/demand ratio and pricing]
Kafka --> FlinkB[Flink Job<br/> real-time ETA correction]
FlinkA -->| price multiplier per geo grid| Pricing[Pricing Service]
FlinkB -->| continuously corrected arrival time| Dispatch[Dispatch Service]
Pricing --> AppRider
Dispatch --> AppRider
```

In this diagram, the events reported by the driver and rider apps, along with traffic data, are upstream, all flowing into a unified event stream. Two parallel Flink jobs each consume this event stream: one continuously aggregates the supply-demand ratio by geographic grid and computes a price multiplier, while the other combines real-time traffic conditions with historical trip durations to continuously correct the estimated arrival time for every ride. The pricing service and the dispatch service are downstream, reading the continuously refreshed results from these two jobs directly and surfacing them to riders and drivers. The value this design delivers is direct:

- **Dynamic pricing responds promptly.** When ride demand suddenly spikes in a region, the price multiplier catches up within seconds to minutes, drawing more drivers toward the hot spot proactively — rather than relying on a batch job that runs every few minutes and produces an already-stale price.
- **ETA stays close to real traffic conditions.** The estimated arrival time isn't computed once by a map API and then fixed — it's continuously recomputed by Flink jobs as the driver's position and real-time congestion change, so the wait time riders see is always current.
- **Two different business problems share the same real-time infrastructure.** Pricing and ETA are two distinct business problems, but both are built on the same event stream and stream processing platform. Adding a new real-time metric only requires deploying one more Flink job — not building an entirely new data pipeline.

This is stream processing's most representative value in real, high-concurrency scenarios: turning a continuous stream of raw events into conclusions the business can use directly in real time, instead of making every business team accumulate their own data and run a batch job just to find out what's happening right now.
