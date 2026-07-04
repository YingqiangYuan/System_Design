# Time-Series Database: A Storage Engine Purpose-Built for Massive Timestamped Data

## 1. Starting With a Scenario

Imagine you're maintaining the monitoring platform for a large-scale distributed system. Thousands of servers each report metrics like CPU usage, memory consumption, and request latency every few seconds, adding up to hundreds of thousands of incoming data points per second. The team's first instinct is natural: spin up a relational database table with columns for timestamp, metric name, dimension tags, and value, and insert one row per incoming data point.

This table hits its limits fast. On the write side, hundreds of thousands of inserts per second means the database is constantly maintaining indexes and fighting lock contention, and write latency keeps climbing. On the query side, when an engineer wants to see "the per-minute average request latency curve for some service over the past 24 hours," that query has to scan tens of millions of raw rows from the last 24 hours and then aggregate them — a query taking tens of seconds is routine, and dashboards feel painfully sluggish to refresh. The table itself keeps growing without bound — a month in, it's already billions of rows, and backups and index rebuilds turn into major undertakings.

Before adopting a dedicated time-series store, teams typically lean on a few stopgaps, none of which fix the underlying problem:

- **Trim collection frequency, or keep only core metrics.** Drop from per-second collection to per-minute, or cut most dimension tags down to just a handful of key metrics. The problem is that troubleshooting often needs exactly those few seconds of fine-grained spikes — and once that data is discarded, it's gone for good.
- **Partition tables by day, and manually separate hot from cold data.** Create a new table every day, and stitch multiple tables together by time range at query time. The problem is the number of tables grows linearly, cross-table aggregation queries require increasingly complex union logic, and the operational burden only grows heavier over time.
- **Periodically hard-delete old data.** When storage capacity gets tight, delete data from months ago in bulk. The problem is this cuts the ground out from under anything that genuinely needs long-term history — trend analysis, capacity planning, year-over-year or period-over-period comparisons.

At the root of it, this kind of data shares a common trait: it's nearly append-only, almost never updated, and the vast majority of queries aggregate over a time range rather than look up an exact row by primary key. Using a relational table designed for random reads/writes and transactions to absorb a write-heavy, aggregate-read-heavy workload is a mismatch from the very start.

---

## 2. How It Solves the Problem

The idea behind a time-series database is to organize data in time order and optimize specifically for this write-heavy, range-aggregated-read workload, rather than storing it as generic row data. Its data model typically looks like this: a metric name (e.g. request latency), paired with a set of dimension tags (e.g. service name, data center, instance ID), plus a timestamp and a value — together these form one data point on a time series. Writes are almost always appending a new point in time; modifying a value that was already written in the past is extremely rare.

Internally, the storage engine slices data into time blocks in chronological order, storing data within the same block in a compact columnar layout, with compression applied. This design brings two direct benefits: writes only need to append to the end of the currently active time block, without needing to search around and acquire locks the way random writes do; and querying a time range only requires locating and reading the handful of blocks involved, without scanning the entire table. As data ages, the system also automatically downsamples the original high-resolution data into coarser aggregates (e.g. compressing per-second data into per-minute averages), while the original high-resolution data expires and gets deleted automatically according to a retention policy, keeping storage cost from growing without bound.

```mermaid
flowchart LR
Agent[Collector] -->|1 report metric point| Ingest[Write API]
Ingest -->|2 append by time| Block[(Current Time Block)]
Dash[Dashboards and Alerts] -->|3 query by time range| Query[Query Engine]
Query -->|4a hits raw resolution| Block
Query -.->|4b hits downsampled result| Rollup[(Downsampled Archive)]
Block -.->|5 auto-downsampled once aged| Rollup
```

A single raw write looks roughly like this — the timestamp is precise to the millisecond, and the tags identify which dimensional combination this series belongs to:

```json
{
"metric": "request_latency_ms",
"tags": {
"service": "checkout-api",
"region": "us-east-1"
},
"timestamp": "2026-07-03T08:15:22.104Z",
"value": 187
}
```

When querying a time range, what comes back isn't millions of raw points, but a result already aggregated to the requested granularity:

```json
{
"query": {
"metric": "request_latency_ms",
"range": "2026-07-02T00:00:00Z/2026-07-03T00:00:00Z",
"aggregation": "avg",
"interval": "1m"
},
"points": [
{ "time": "2026-07-02T00:00:00Z", "value": 142 },
{ "time": "2026-07-02T00:01:00Z", "value": 156 },
{ "time": "2026-07-02T00:02:00Z", "value": 149 }
]
}
```

With this layer in place, the way teams write code and query data changes: the collector only has to append data points to a single unified write endpoint, and the query side simply asks "give me this aggregated result over this time range." How the system locates the right time blocks, and how it chooses between raw data and downsampled archives, is all handled internally by the time-series database — the application layer no longer needs to hand-write table-stitching logic.

---

## 3. Under the Hood

There are generally two models for how a collector gets data points into a time-series database, and which one to pick depends on whether you value real-time freshness more, or a uniform, centrally-controlled collection process more:

| Collection model | How it works | Trade-offs and fit |
|---|---|---|
| Push | Each monitored node or service actively pushes its metric points to the time-series database or a collection gateway | Good real-time freshness — data can be reported the instant it's produced — but a surge in node count can easily overwhelm the receiving end, requiring extra rate limiting and buffering |
| Pull | The time-series database or a dedicated scraper actively fetches metrics from each target's exposed endpoint on a fixed schedule; Prometheus is the classic example of this model | Collection cadence is uniform and centrally controlled, and it naturally comes with service discovery and health probing built in (failing to scrape a target implies it's down) — but every target must expose a scrapable endpoint |

Beyond the choice of collection model, there are a few classic pitfalls in this layer that come up often in interviews and in practice:

- **High cardinality.** If a metric is tagged with too many dimension labels that have a huge range of possible values — say, using each user ID or each request's unique ID as a tag — the theoretical number of time series explodes combinatorially, and index and memory usage quickly spirals out of control, slowing down queries too. The fix is to push high-cardinality fields into the value itself, or hand them off to a logging system instead, and reserve tags for dimensions with a bounded range of values that are genuinely used for filtering and grouping.
- **Out-of-order writes.** Network delays, or edge devices reconnecting after being offline and backfilling data, both cause data points to arrive later than the timestamp they carry. If the storage engine assumes data is appended in strict chronological order, out-of-order writes disrupt the compression and aggregation done per time block. Modern time-series databases typically keep a buffer that tolerates out-of-order writes for a recent time window, while extreme out-of-order data beyond that window is either dropped or routed through a separate backfill process.
- **How to set downsampling granularity.** Keeping all raw high-resolution data forever means storage cost grows linearly or faster over time; downsampling too aggressively loses exactly the instantaneous spikes that troubleshooting most needs to see. A common approach is tiered retention — e.g. keeping per-second raw data for the last few days, per-minute downsampled data for a few weeks, and only hourly or daily granularity beyond that, with queries automatically selecting the appropriate tier based on the requested time span.

The most common open-source implementations in this layer are InfluxDB and TimescaleDB. TimescaleDB is built on top of PostgreSQL, implementing time-series chunking and compression as a PostgreSQL extension — its advantage is being able to directly reuse the SQL ecosystem and transactional capabilities. InfluxDB is a standalone storage engine natively designed for time-series workloads, generally with an edge in write throughput and compression ratio. Prometheus's built-in storage layer is also a form of time-series database, though it's more narrowly focused on monitoring use cases and relies primarily on the pull model for collection. The cloud equivalent is AWS Timestream. This layer is closely tied to the metrics and monitoring building block within observability — the underlying storage for a monitoring system is almost always a time-series database.

---

## 4. Case Study: Coinbase

Coinbase is a well-known North American cryptocurrency exchange, where users buy and sell assets like Bitcoin and Ethereum. One defining trait of the crypto market is that it never closes and moves violently — the price of any given trading pair can change every single second — while the app and web client need to display real-time price charts and candlestick charts, and support features like price alerts and risk monitoring that depend on historical price data.

Market data originates from the matching engine — every trade generates a precisely timestamped price point. These raw trade price points first pass through a market data aggregation service, which generates candlestick charts at multiple time granularities, before being written into a time-series database for downstream systems to query as needed:

```mermaid
flowchart TB
subgraph Matching and Market Data Generation
Match[Matching Engine] -->| individual trades| Tick[Market Data Aggregation Service]
end
Tick -->| write trade prices and multi-granularity candlesticks| TSDB[(Time-Series Database)]
subgraph Downstream Consumers
App[App and Web Charts]
Alert[Price Alert Service]
Risk[Risk Monitoring and Backtesting]
end
App -->| query candlesticks by time range| API[Market Data Query API]
API --> TSDB
Alert -->| subscribe to latest price range| TSDB
Risk -->| bulk-fetch historical market data| TSDB
```

In this diagram, the matching engine and the market data aggregation service behind it are upstream of the time-series database, continuously writing every trade and the resulting multi-granularity candlesticks into it. The app's chart queries, the price alert service, and the risk monitoring and backtesting systems are downstream, each pulling data from the same underlying store at its own pace, without interfering with one another. The value this architecture delivers is direct:

- **The write path holds up under high-frequency volatility.** Crypto markets have no opening or closing bell — during a trading peak, a popular pair can see a huge volume of trades every single second, and a time-series database's append-by-time write design is naturally suited to this kind of sustained, high-frequency write load.
- **Charts load fast.** The 1-minute, 1-hour, 1-day, and other granularities of candlestick charts commonly seen in the app don't need to be aggregated from individual trades on the fly — they're read directly from pre-computed downsampled results, so the chart loads instantly whenever a user switches time granularity.
- **The same historical data serves multiple purposes.** The risk team investigating suspicious trades, and the product team running historical backtests, can both pull data in bulk by time range directly from the same time-series store, without needing to maintain a separate data warehouse sync pipeline.

This is the time-series database's most representative value in a real, high-frequency financial market scenario: handing data that continuously pours in by timestamp, and is primarily read back through range aggregation, over to a storage engine purpose-built for exactly this pattern, from the write path all the way through to the query path.
