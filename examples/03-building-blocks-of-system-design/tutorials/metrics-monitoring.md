# Metrics and Monitoring: Getting the System to Tell You When It's Unhealthy

## 1. Starting From a Scenario

Imagine you're responsible for maintaining an order service, and at 3 AM it suddenly starts timing out heavily. You're not the first person to find out — that's whoever on the support team opens the ticket queue the next morning and finds dozens of complaints piled up. By the time the message reaches you, the problem has already been running in production for six hours, and inventory and payment data may already show cascading corruption. You open the server, wanting to see what actually happened at the time, but there's no record telling you whether CPU was maxed out, at what moment request latency started climbing, or whether the error rate degraded gradually or jumped all at once. All you have is a log file after the fact, and logs record discrete events one by one — not a curve you can plot a trend from.

Before dedicated metrics and monitoring systems existed, teams generally cobbled together a sense of "how is the system doing right now" using a few methods, none of which held up at scale or held up in terms of timeliness:

- **Manually log into servers and check dashboard commands**: engineers periodically type commands like `top` and `vmstat` to check CPU and memory, but that only shows a snapshot of this one instant — nobody can realistically sit staring at a terminal all night, so by the time a problem is spotted, the window has long passed.
- **Grep through logs after the fact for statistics**: export error logs and write a script to count how many times some error keyword appears — this is purely after-the-fact forensics, and the moment a problem is discovered always lags behind when it actually happened. Logs also weren't designed for trends — plotting a curve of change over time takes a fair amount of ad hoc scripting.
- **Rely on user complaints as the alerting system**: by the time a real user finally can't stand it anymore and contacts support, the system has already been running impaired for a long time, and the damage is done — this is the slowest, most expensive link in the whole chain.

At bottom, the root problem is that a system has a huge number of numeric signals constantly changing inside it — requests per second, response latency, error rate, CPU usage — and if nobody is continuously collecting, storing, plotting, and setting thresholds on these signals, there's no mechanism to actively speak up the moment something goes wrong. You're left relying on someone happening to notice.

---

## 2. How It Solves the Problem

The approach behind metrics and monitoring is to have applications and infrastructure continuously expose a set of numeric metrics (QPS, latency, error rate, CPU, memory, and the like), have an independent collection system scrape these values on a fixed interval, store them as timestamped time series, then layer dashboards on top for visualization and alerting rules that proactively notify people when a metric crosses a threshold. The whole system doesn't care what happened during any one specific request (that's the job of logging and tracing) — it cares about the trend line of how a value changes over time.

Taking a mainstream open-source implementation like Prometheus as an example, the mental model for interacting with it is simple: each service maintains a set of counters and measurements internally, and exposes their current values as-is through an HTTP endpoint (usually `/metrics`); the monitoring system periodically and proactively scrapes that endpoint, writing the values it collects, along with a timestamp, into a time-series store; dashboards query that store to render charts, and alerting rules continuously run queries against the same store, pushing to notification channels the moment a trigger condition fires. The whole chain looks like this:

```mermaid
flowchart LR
App[Application Service] -->|1 expose /metrics endpoint| Exporter[(Metrics Endpoint)]
Collector[Monitoring Collector] -->|2 periodic scrape| Exporter
Collector -->|3 write| TSDB[(Time-Series Store)]
Dashboard[Visualization Dashboard] -->|4 query & plot| TSDB
Ruler[Alert Rule Engine] -->|5 continuously evaluate thresholds| TSDB
Ruler -.->|6 threshold crossed| Alert[Alert Notification]
Alert -.->|7 push| OnCall[On-Call Engineer]
```

Here's roughly what a query and evaluation result looks like under normal conditions versus when an anomaly triggers an alert:

```json
{
"query": "rate(http_requests_total{service=\"order-service\",status=\"5xx\"}[5m])",
"timestamp": "2026-07-03T03:12:00Z",
"result": [
{
"labels": { "service": "order-service", "status": "5xx" },
"value": 0.4
}
],
"alert_state": "ok"
}
```

```json
{
"query": "rate(http_requests_total{service=\"order-service\",status=\"5xx\"}[5m])",
"timestamp": "2026-07-03T03:41:00Z",
"result": [
{
"labels": { "service": "order-service", "status": "5xx" },
"value": 47.8
}
],
"alert_state": "firing",
"alert_name": "OrderServiceHighErrorRate",
"notified": ["oncall-pager", "slack-incidents"]
}
```

With this layer in place, engineers no longer have to guess by hand whether the system is healthy. The moment the error rate spikes from 0.4 per second to 47.8 per second, crossing the threshold automatically triggers an alert pushed straight to the on-call engineer — instead of waiting until the next morning for support to relay user complaints. The curve on the dashboard also makes it immediately obvious, at a glance, when the problem started degrading and how fast it's getting worse, rather than relying on memory and guesswork.

---

## 3. Digging Into the Mechanics

Metrics collection breaks down into two main models: the monitoring system actively scraping data (pull model), or the application actively pushing data out (push model). This choice directly affects how service discovery works and the system's scalability:

| Model | How it works | Cost and use case |
|---|---|---|
| Pull | The monitoring system periodically requests each service's metrics endpoint, based on a configured list of targets | Comes with built-in health probing for free (a failed scrape means the target is down), and pairs with service discovery to automatically pick up new instances — but the target must be directly reachable by the monitoring system, which doesn't suit short-lived batch jobs |
| Push | The application actively sends metric data to a receiving gateway or aggregator | Suits scheduled tasks and short-lived batch jobs that might not survive to the next scrape — but the gateway itself needs to account for single points of failure and scalability, and the application takes on the extra responsibility of actively reporting out |

Metrics themselves also come in several types, and picking the wrong type produces a curve that doesn't mean anything:

- **Counter**: a cumulative value that only increases, like total request count. When queried, it's usually paired with a function like `rate()` to compute the rate of change per unit time, rather than looking at the raw cumulative value directly.
- **Gauge**: an instantaneous value that can go up or down, like current memory usage or current active connections — directly reflects what the value is right now.
- **Histogram**: buckets observed values (like per-request latency) into counts, used to compute percentiles like P99 latency — this reflects the real long-tail experience far better than a plain average.

There are a few classic pitfalls in this layer that come up in both interviews and real practice:

- **High-cardinality labels causing a time-series explosion**: tagging a metric with a label like `user_id` that has near-unlimited possible values turns every distinct value combination into its own separate time series — storage and query load grows exponentially and can drag down the monitoring system itself. The fix is to only tag with dimensions that have a bounded set of values (service name, endpoint path, status code, and the like), leaving user-level detail to logging or tracing.
- **Poorly set alert thresholds causing alert fatigue**: if a threshold is set too sensitively, the smallest blip triggers an alert, and the on-call engineer gets pestered by meaningless noise over and over until they eventually just mute notifications — and then miss the real, major incident when it finally happens. The fix is to build alerts around signals that genuinely affect user experience (symptom metrics like error rate and latency, rather than a separate alert for every low-level resource metric), and to set sensible duration windows and severity tiers so a single blip doesn't trigger anything.
- **Looking only at averages hides long-tail problems**: an average latency can look perfectly healthy while actually being the illusion produced by most requests being fast and a small minority being extremely slow — and it's usually that slow minority that actually hurts the user experience. The fix is to measure metrics like latency using percentiles (P95, P99) rather than averages.
- **The tradeoff between retention precision and storage cost**: if raw-precision data is kept forever, storage cost grows linearly or faster. The common approach is to downsample historical data past a certain age, keeping only a coarse-grained trend, while retaining full precision for recent data used in troubleshooting.

Metrics, logs, and traces are the three pillars of observability, and their responsibilities don't overlap: metrics answer how the system is doing right now and what the trend looks like; logs answer what specific event happened; traces answer which services a specific request passed through and where it got stuck. The three are often used together — metrics surface an anomaly first, and logs and traces then pin down the root cause.

---

## 4. Case Study: SoundCloud's Prometheus

SoundCloud is a Berlin-headquartered, globally used music streaming platform where creators upload their own music and listeners stream, follow, and comment online. After splitting its architecture from a handful of large monolithic services into a large number of microservices, SoundCloud's engineering team found that their old monitoring approach couldn't keep up: the number of service instances changed constantly, and metric dimensions had grown far more complex than before. The team urgently needed a monitoring system that could work with dynamic service discovery and support freely combining queries across multiple dimensions. Prometheus was born out of exactly this internal need at SoundCloud around 2012, and later grew into an independent open-source project, eventually becoming the de facto standard in this space.

Inside SoundCloud, this system ran roughly like this:

```mermaid
flowchart TB
subgraph sc["SoundCloud Microservice Cluster"]
Play[Playback Service]
Upload[Upload Service]
Rec[Recommendation Service]
end
SD[Service Discovery] -->|dynamically update target list| Prom[(Prometheus Server)]
Play -.->|expose /metrics| Prom
Upload -.->|expose /metrics| Prom
Rec -.->|expose /metrics| Prom
Prom -->|store time series| TSDB[(Local Time-Series Store)]
Grafana[Grafana Dashboard] -->|query| TSDB
Prom -->|evaluate alert rules| AM[Alertmanager]
AM -.->|notify| OnCall[On-Call Engineer]
```

In this diagram, the playback, upload, and recommendation microservices are the source of the metrics, each exposing its own `/metrics` endpoint; the service discovery component keeps Prometheus synced in real time with the addresses of currently live service instances, so newly scaled-out instances are automatically picked up for collection without anyone maintaining a static list by hand; the Prometheus server continuously scrapes these metrics into local time-series storage, Grafana renders various dashboards on top of it, and anomalies surfaced by alert rule evaluation get handed to Alertmanager for grouping and deduplication of repeated alerts before being pushed to the on-call engineer. This design delivers direct value:

- **Keeping pace with microservice elasticity**: services frequently scaling instances up and down is the norm in a microservices architecture, and pull-based collection paired with service discovery lets the monitoring system automatically keep up with that churn, without anyone manually updating monitoring config on every scale event.
- **Free multi-dimensional querying**: metrics can be freely queried and aggregated by combining labels like service name, endpoint, and status code — engineers can slice data along multiple dimensions when troubleshooting, rather than being boxed in by a fixed set of predefined reports.
- **Faster incident troubleshooting**: when the playback service misbehaves, the team can immediately see, from the error rate and latency curves, where the problem started and how far its impact spread, dramatically shortening the time from incident occurring, to being detected, to being pinpointed.

This is exactly the value metrics and monitoring deliver at their most typical in a real high-concurrency system: continuously collecting and visualizing numeric changes inside the system that would otherwise go completely unnoticed, and proactively speaking up the moment they cross a line — so engineers find out before users ever do.
