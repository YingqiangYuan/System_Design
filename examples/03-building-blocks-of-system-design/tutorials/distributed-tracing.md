# Distributed Tracing: mapping the full path of a request across dozens of microservices

## 1. Starting from a scenario

Imagine you're building the backend for a food delivery platform. When a user taps "place order," that single action isn't handled by one service in the backend — it kicks off a chain of six or seven services: address resolution, merchant inventory check, delivery fee calculation, coupon redemption, payment, and driver dispatch, and each of those services may call still more services or databases. One day you get paged because the P99 latency on the order endpoint has jumped from 300ms to 8 seconds, or a batch of users are getting outright errors when placing orders. The problem is, the alert only tells you "placing orders is slow" — it says nothing about which hop is the bottleneck.

Before dedicated tracing tools existed, teams usually fell back on three approaches to debug this kind of issue, and all three break down once the system grows large enough:

- **Manually cross-referencing logs by timestamp.** An engineer, armed with a user ID and an approximate request time, logs into six or seven different machines — address resolution, inventory, payment, and so on — grepping through logs on each one, then trying to guess which log lines belong to the same request based on timestamps. Once there are enough services, the time spent hopping between machines exceeds the time the outage itself lasted, and system clocks across machines are never perfectly in sync, so mismatched timestamps are the norm rather than the exception.
- **Looking only at each service's own monitoring dashboard.** Every service has its own latency and error-rate charts, but those charts are isolated from one another. The inventory service's dashboard might show everything is fine, and so might the payment service's — yet the end-to-end path is still slow, often because of waiting, retries, or queuing between services, none of which shows up on any single service's dashboard.
- **Hand-rolling a correlation ID without any supporting tooling.** Some teams agree to generate a request_id for every request and have every downstream service include it in their logs. That's a step in the right direction, but without a dedicated system to automatically collect, stitch together, and visualize all the log lines tagged with the same ID — scattered across dozens of machines — engineers are still stuck with a pile of raw text they have to compare by hand, which is essentially impossible to get through in a reasonable time once dozens of services are involved.

At the root of the problem: the causal chain of a single request gets scattered across multiple independent services and machines, and debugging a slow request requires reconstructing that entire chain, along with knowing exactly how long each hop took.

---

## 2. How it solves the problem

Distributed tracing works by assigning a single, globally unique trace ID to a request the moment it enters the system, and passing that ID along with the request through the headers of every downstream service call. Each service the request passes through generates a record of its own work, called a span, capturing which service it was, what operation it performed, when it started, how long it took, and whether the call failed. All the spans sharing the same trace ID are asynchronously reported to a dedicated collector, which reassembles them into a complete call tree based on parent-child relationships, and renders that tree as a waterfall diagram for engineers to inspect.

Here's roughly what the actual request path looks like, alongside the span reporting and reassembly path:

```mermaid
sequenceDiagram
participant Client as Client
participant GW as API Gateway
participant OrderSvc as Order Service
participant PaySvc as Payment Service
participant Collector as Trace Collector

Client->>GW: Place order request (no trace id)
GW->>GW: Generate trace id, create root span
GW->>OrderSvc: Call place-order (pass along trace id)
OrderSvc->>OrderSvc: Create child span
OrderSvc->>PaySvc: Call charge (pass along trace id)
PaySvc->>PaySvc: Create child span
PaySvc-->>OrderSvc: Return charge result
OrderSvc-->>GW: Return order result
GW-->>Client: Return response
par Async reporting, does not block the main flow
GW-->>Collector: Report root span
OrderSvc-->>Collector: Report child span
PaySvc-->>Collector: Report child span
end
```

There's an easy-to-miss but critical detail in this diagram: span reporting is asynchronous, and happens after the response has already been returned to the client — it adds no latency to the main request path. Once the collector receives multiple spans under the same trace ID, it uses each span's recorded parent span ID to stitch them back into a tree. A typical root span and child span look roughly like this:

```json
{
"trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
"span_id": "00f067aa0ba902b7",
"parent_span_id": null,
"service": "api-gateway",
"operation": "POST /orders",
"start_time": "2026-07-03T09:12:01.100Z",
"duration_ms": 812,
"status": "OK"
}
```

```json
{
"trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
"span_id": "9a3d445f6c1e2b90",
"parent_span_id": "00f067aa0ba902b7",
"service": "payment-service",
"operation": "chargeCard",
"start_time": "2026-07-03T09:12:01.640Z",
"duration_ms": 260,
"status": "ERROR",
"tags": {
"error.message": "gateway timeout",
"retry_count": 2
}
}
```

With this mechanism in place, debugging a slow request becomes: find the trace that timed out or errored, open the waterfall diagram, and immediately see that 260ms of the 800ms total was spent on this one call to the payment service, complete with two retries and an error message — no need to hop across six or seven machines cross-referencing timestamps in raw logs.

---

## 3. Digging into the mechanics

In production, request volume is enormous, so generating, reporting, and storing full span data for every single request would be unsustainable in terms of storage and network overhead. That's why virtually every tracing system samples — keeping only a subset of traces. Sampling strategy is a trade-off between "can we still catch the requests that actually matter" and "implementation complexity and decision latency":

| Strategy | How it works | Trade-offs and use cases |
|---|---|---|
| Head-based sampling | The moment a request enters the system, randomly decide whether to sample this trace at a fixed rate (say, 1%) | Simple to implement, predictable overhead, but the decision is made before the request has even finished — likely to miss exactly the rare requests that are genuinely slow or erroring |
| Tail-based sampling | Buffer all the spans for a trace first, and only decide whether to keep it after the request has fully completed, so you can specifically prioritize keeping traces that errored or timed out | Precisely captures anomalous requests, but requires temporarily holding the entire chain's spans at the collection layer, which is more complex to implement and introduces some latency |

Beyond sampling, there are a few pitfalls that come up constantly in real systems and in interviews:

- **Broken context propagation.** The trace ID has to be actively read and passed along by every hop in the chain, typically via HTTP headers (e.g., the traceparent field from the W3C Trace Context standard) or RPC metadata. If even one service in the chain uses an older framework that doesn't support propagation, or if a message queue in the middle drops the request headers, the call chain downstream breaks into a separate, orphaned trace that can never be reassembled. The fix is to standardize on a single version of the instrumentation library, and to explicitly handle context injection and extraction at asynchronous boundaries like message queues.
- **Clock skew.** Each span's start and end times come from that machine's local system clock. Even a difference of tens of milliseconds between machines can produce a waterfall diagram where a child span appears to start before its parent — a causality violation. The fix is either to have the visualization tool correct for clock skew, or to only trust relative durations between spans on the same machine, rather than comparing absolute timestamps across machines.
- **Instrumentation overhead and coverage.** Tracing requires every service to integrate an instrumentation library that creates and propagates spans at every request boundary. This is cross-team integration work, and if even one service skips it, the call chain will have a blank gap at that hop. Larger companies typically make this the default behavior via a shared service framework or sidecar, rather than leaving it to each team to instrument manually.
- **Disconnected from metrics and logs.** Metrics are good for spotting macro trends and triggering alerts; logs are good for the detailed context of one specific error; tracing is good for connecting a single request's path across multiple services into one line. Together these are known as the three pillars of observability, each with a distinct role that the others can't substitute for. A common mature practice is to embed the trace ID into logs and into some metric labels too, so an engineer who spots an anomalous latency spike on a monitoring graph can jump straight to the corresponding trace, then from the specific slow span in that trace, jump to the detailed logs for that service at that exact moment — all three connected by the same ID.

The most common open-source implementations at this layer are Jaeger and Zipkin, and instrumentation standards have largely converged on OpenTelemetry; among cloud vendors, AWS offers X-Ray. If you'd rather not build and operate this entire stack of collection, storage, querying, and visualization infrastructure yourself, commercial all-in-one platforms like Datadog or the Grafana stack bundle metrics, logs, and tracing into a single product.

---

## 4. Case study: Uber

Uber, the well-known North American ride-hailing and food delivery platform, has a backend where a single ride request or food order touches dozens of interdependent internal microservices — pricing, route planning, driver matching, payment, notifications, and more. Jaeger, the distributed tracing system, was actually born inside Uber, precisely because engineers found that manually tracking down a slow or failing ride request across dozens of services' logs led to exactly the same dead end described in section 1 — completely unable to keep pace with the growth in team size and service count.

Here's roughly where Jaeger sits in Uber's system:

```mermaid
flowchart TB
subgraph Main request path
RiderApp[Rider App] --> Gateway[API Gateway]
Gateway --> Trip[Trip Service]
Trip --> Pricing[Pricing Service]
Trip --> Dispatch[Driver Matching Service]
Dispatch --> Driver[Driver-side Service]
end
subgraph Trace collection and storage
Gateway -. async span report .-> Agent[Jaeger Agent]
Trip -. async span report .-> Agent
Pricing -. async span report .-> Agent
Dispatch -. async span report .-> Agent
Agent --> Collector[Jaeger Collector]
Collector --> Storage[(Trace Storage)]
Storage --> UI[Jaeger Query UI]
end
Eng[Engineer] -->| query by trace id / service name / duration | UI
```

In this diagram, every service on the main request path (gateway, trip service, pricing service, driver matching service, and so on) creates its own span while handling its portion of the logic, and passes the trace context along to the next hop — these services are the upstream data source for the tracing system. Once a span is created it doesn't block the main flow; instead it's sent asynchronously to a local Jaeger Agent, which batches and forwards it to the Collector for storage in the backend. Engineers using Jaeger's query UI are the true downstream consumers of this pipeline — they can search by trace ID, service name, or duration range, and immediately view the full waterfall diagram for a specific slow request. The value this system delivered to Uber was direct:

- **Pinpointing exactly which hop is slow.** When latency spikes on a ride request, engineers no longer need to check services one by one — they open the relevant trace and can immediately see whether a call to the driver matching service is dragging things down, or whether the pricing service is retrying.
- **Self-service debugging, no dependency on a central team.** Each microservice team can inspect the call chains involving their own service without needing a dedicated infrastructure team to step in and localize cross-service issues — a hard requirement once a company's service count grows into the hundreds or thousands.
- **Giving back to the industry.** Uber later open-sourced Jaeger, and the project was accepted into the Cloud Native Computing Foundation (CNCF), gradually merging with standards like OpenTracing and OpenTelemetry to become one of the most widely used distributed tracing implementations in the industry.

This is exactly where distributed tracing delivers its most characteristic value in real large-scale microservice environments: taking a causal chain that's been scattered across dozens of services and dozens of machines, and reassembling it into a path an engineer can understand at a glance.
