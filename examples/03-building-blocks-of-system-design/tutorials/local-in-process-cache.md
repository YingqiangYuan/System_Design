# Local In-Process Cache: Data That Never Leaves the Application Process

## 1. Starting From a Scenario

Imagine you're building the backend for a large e-commerce application, and the team has developed a habit: instead of hardcoding branches of business logic, they route many decisions through a centrally managed configuration system — things like the checkout button's color, whether a new feature is enabled for the current user, or what the rate-limit threshold should be. These checks are scattered across almost every request path — placing a single order might require asking a dozen or more of these questions in a row: should this user see the new checkout flow, should they go through the new shipping-cost calculation, which group should this A/B experiment assign them to.

The problem is how often these checks happen. The data these business-logic branches depend on lives in a centralized configuration service, and every request the application processes needs to fire off a separate query for each of those dozen-plus checks. Once QPS climbs into the thousands or tens of thousands, the configuration service ends up receiving many times more requests than the application itself, even though all those queries are asking about the same small batch of data — configuration that might not change for minutes or even hours at a stretch.

Before solutions purpose-built for this problem existed, teams generally had only two fallback options, and neither held up at scale:

- **Query a centralized configuration service or distributed cache in real time for every single check.** Even if that configuration service is fast, a single network round trip still costs a few milliseconds, and firing off a dozen-plus such calls within one request path stacks up into visibly noticeable latency. Worse, the configuration service instantly becomes the single highest-traffic point in the whole system — the moment it hiccups or gets overloaded, every piece of business logic that depends on it for a decision slows down or starts erroring out right along with it.
- **Hardcode configuration directly into the code, and route every configuration change through a normal code deployment process.** This eliminates the latency problem entirely, but at the cost of dynamism: if operations wants to temporarily disable a broken feature, or bump an experiment's rollout percentage from 5% to 20%, it has to go through a full cycle of code review, build, and deployment — and by the time that cycle finishes, the damage from an incident may already be done.

At bottom, the root issue is that this data is small in volume and rarely changes, yet every application instance needs to read it at extremely high frequency — and neither querying a remote service over the network nor requiring a deployment to update it matches the actual requirement: "every request needs this, and it needs to be fast."

---

## 2. How It Solves the Problem

A local in-process cache's approach is to pull this small, frequently-read piece of data ahead of time into the application process's own memory space, storing it as an ordinary in-memory data structure (like a hash table). When business logic needs to make a decision, it no longer sends any outbound request — it reads directly from this block of the process's own memory. This is a pure local function call: no network stack, no serialization, no waiting. Read latency is on the order of nanoseconds to microseconds.

This local copy isn't pulled once and left alone — there's a separate synchronization path behind it responsible for keeping it fresh. This path is decoupled from the path that actually handles business requests:

```mermaid
flowchart TB
subgraph sync["Background Sync Path"]
Remote[(Remote Config Service)] -->|scheduled polling or server push| Syncer[Background Sync Thread]
Syncer -->|full or incremental write| Local[(Process Memory<br/>Local Cache Copy)]
end
subgraph req["Request Handling Path"]
Req[Business Request Comes In] --> Logic[Business Logic]
Logic -->|read local data structure| Local
Local -->|nanosecond-level return| Logic
Logic --> Resp[Generate Response]
end
```

These two paths barely ever wait on each other. The background sync thread writes the latest data into the local copy at its own pace (either on a fixed polling interval, or via a persistent connection to the remote service that receives pushes). When business logic handles a request, it just reads whatever the local copy currently holds — it might be reading a version synced a few seconds ago, but it never has to wait on a network round trip. Here's what a read looks like under normal operation, versus right after startup when the copy hasn't synced any data yet:

```json
{
"operation": "evaluate",
"key": "checkout-button-color",
"source": "local_memory",
"hit": true,
"value": "blue",
"last_synced_seconds_ago": 4
}
```

```json
{
"operation": "evaluate",
"key": "checkout-button-color",
"source": "local_memory",
"hit": false,
"reason": "local_cache_not_initialized",
"fallback_value": "blue",
"action": "serve_default_until_first_sync"
}
```

With this layer in place, the way the team writes business logic changes: decisions are made against a local read, without worrying about whether the remote configuration service happens to be healthy at this exact moment. Even if it goes down briefly, the application can keep processing requests normally using the local copy from its last successful sync — it just temporarily misses out on the newest updates.

---

## 3. Digging Into the Mechanics

A local in-process cache isn't a universal substitute — compared to "call remotely every time" and "use a centralized distributed cache," it represents an explicit tradeoff among latency, consistency, and capacity:

| Approach | Latency | Consistency | Capacity & memory footprint | Availability risk |
|---|---|---|---|---|
| Local in-process cache | Nanoseconds to microseconds, pure memory read, no network round trip | Eventually consistent — different instances sync at different times, brief staleness is the norm | Bounded by a single machine's available memory, and each instance keeps its own copy, so total footprint grows with instance count | Even if the remote service goes down, the app keeps running on the last synced data — not a hard single-point dependency |
| Centralized distributed cache | Microseconds to milliseconds, still one network round trip | All instances read the same data, noticeably stronger consistency | Centralized storage, can be far larger than any single machine's memory | The cache cluster itself may become a new single point of failure or performance bottleneck |
| Remote call every time, no caching | Milliseconds to tens of milliseconds, and scales linearly with request volume against the remote service | Strongly consistent, always reads the latest value | No extra footprint on the application side | The remote service is a hard dependency — if it goes down, every decision depending on it fails right along with it |

There are generally two mechanisms for syncing data from remote to local, and they represent their own tradeoff:

- **Scheduled polling (pull)**: the local sync thread checks the remote service for updates on a fixed interval. Simple to implement, but any update inherently has a delay window equal to the polling interval — a shorter interval means better freshness, but also more requests hitting the remote service.
- **Server push**: the local process maintains a persistent connection to the remote service (say, based on SSE or WebSocket), and the moment remote data changes, it's actively pushed down — the local copy updates almost immediately. Freshness is far better than polling, at the cost of maintaining a long-lived connection and higher implementation and operational complexity.

There are a few pitfalls in this layer that show up often in practice:

- **Cold-start gap**: right at process startup, the local cache hasn't had time to complete its first sync yet — what should happen if a request comes in during that window? The usual fix is to block during startup until the first sync completes before serving traffic, or to build in a conservative default value as a fallback, avoiding an outright error or a wrong decision made against empty data.
- **The eventual-consistency window across multiple instances**: after a configuration change, different instances sync at different times, creating a brief window where different users at the same moment — or the same user across two consecutive requests — might hit either the old or new version. This is an inherent cost of local caching; for scenarios with extremely high consistency requirements (say, hard rules involved in money calculations), it's not appropriate to rely directly on a local cache for the decision — you can shorten the sync interval or switch to a push mechanism to compress the window to an acceptable size.
- **Unbounded memory growth**: this cache layer is only meant to hold small, predictably-sized data (configuration, feature flags, small lookup tables). If it's mistakenly used to store an ever-growing large dataset, it competes with the application's own business logic for memory, and can even drag down garbage collection, slowing the whole process. Think through the upper bound on this data's size before using it.
- **Total memory amplification from one copy per instance**: a distributed cache holds one shared copy of the data across all instances; a local in-process cache is the opposite — doubling instance count doubles this data's total memory footprint across the cluster. Services with a large instance count need to do the total-cost math before adopting local caching.

This pattern isn't meant to replace a distributed cache — in practice the two are often used together in what's called a two-tier cache: check the local in-process cache first, fall back to the distributed cache if it misses, and only fall back further to the underlying database or configuration service if the distributed cache misses too — balancing the extreme speed of local reads with the larger capacity and stronger consistency of a distributed cache.

---

## 4. Case Study: LaunchDarkly

LaunchDarkly is a North American feature-flag management platform. By integrating its SDK, companies can control in real time which users a given feature is enabled for and at what rollout percentage, without redeploying code. Common use cases include gradual rollouts of new features, running A/B experiments, and hitting a kill switch to instantly disable a feature that's causing problems.

LaunchDarkly's core design puts the evaluation of flag rules entirely inside the customer's own application process memory. When business code calls the SDK's evaluation API, it's querying a rule copy already cached locally — it doesn't fire off a network request to LaunchDarkly's servers for that specific decision:

```mermaid
flowchart TB
subgraph cloud["LaunchDarkly Cloud"]
Dash[Admin Dashboard<br/>Adjust flag rules and rollout %] --> Stream[Streaming Push Service]
Events[Evaluation Event Collection Service]
end
subgraph proc["Customer Application Process"]
App[Business Code] -->|call evaluation API| SDK[LaunchDarkly SDK]
SDK -->|nanosecond to microsecond read| Local[(Process Memory<br/>Local Rule Copy)]
Local -->|return result| SDK
SDK -->|flag evaluation result| App
end
Stream -.->|SSE persistent connection pushes rule updates| SDK
SDK -.->|write update| Local
SDK -.->|async batch report of evaluation results| Events
```

In this diagram, LaunchDarkly's admin dashboard and streaming push service are upstream, responsible for getting rule changes made by a product manager or operations person in the console out to every customer process as fast as possible. The customer's own business code is downstream, triggering evaluations through the interface the SDK exposes. What this architecture carries is the evaluation step itself:

```json
{
"flag_key": "new-checkout-flow",
"user_context": { "key": "user-88213", "plan": "premium" },
"evaluation": {
"source": "local_memory",
"value": true,
"variation_index": 1,
"reason": "RULE_MATCH"
}
}
```

- **Evaluation latency never slows down business requests**: a single flag check is a pure memory read — no matter how many flags a single request needs to evaluate in a row, none of them add any network round-trip time to that request path.
- **Rule updates arrive via push, not polling**: the SDK maintains a streaming persistent connection to LaunchDarkly's servers — changing a rule in the console gets pushed to nearly every connected SDK almost instantly, and the local copy updates in turn, with no need for the customer to redeploy any code.
- **A network disconnect doesn't affect existing decisions**: if the SDK's connection to LaunchDarkly's servers is briefly interrupted, evaluation logic keeps working normally against the local copy from its last successful sync — a single network blip doesn't cause every flag decision across the whole application to fail or error out.
- **Evaluation events travel on an async side channel**: events used for analytics and debugging — whether a given evaluation was used, and what the result was — are reported back to LaunchDarkly's cloud asynchronously in batches, never blocking the main evaluation path.

This is exactly the value a local in-process cache delivers at its most typical in a real high-frequency-call scenario: it turns a decision that would otherwise require confirming across the network every single time into a local copy of data that lives in the application's own memory, trading a brief eventual-consistency window for almost zero added latency on the decision path.
