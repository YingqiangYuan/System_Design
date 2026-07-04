# Service Discovery: Letting Service Instances Find Each Other Without Hardcoded Addresses

## 1. Starting With a Scenario

Imagine you're building the backend for a ride-hailing platform, and the order service needs to call the inventory service to confirm whether a driver is available for dispatch. In the early days there's only one inventory service instance, so the order service's config file just has its internal IP and port hardcoded — no big deal. As the business grows, the inventory service gets split into its own microservice cluster running across a dozen or more instances, and because it has to absorb morning and evening traffic swings, those instances are constantly scaling up, scaling down, restarting, and changing IPs.

Suddenly the order service's job gets tricky: it needs to know exactly which inventory service instances are alive right now, at which addresses, and it needs to make sure requests only go to healthy instances — never to one that was just killed or hasn't finished starting up yet. Before adopting a dedicated service discovery mechanism, teams typically limp along with one of these approaches:

- **Hardcode instance addresses in a config file, and manually update the config and redeploy the caller every time instances scale.** Every time the inventory service adds an instance or restarts with a new IP, the order service's config has to change to match — tying the deployment cadence of two services tightly together, and it's easy to get the ordering wrong.
- **Keep a database table listing instances, and have callers poll it on a timer.** This solves the "hardcoded in config" problem, but nothing guarantees the table stays current, and nothing automatically removes an instance that's already down. If the polling interval is even slightly too long, a request can land on an instance that went offline a while ago, and just waits out a timeout for nothing.
- **Manually configure a load balancer between the two services, and point the caller at the load balancer's fixed address instead.** This does hide backend instance changes from the caller, but every new pair of services that need to talk to each other requires manually requesting and configuring a new load balancer — and across dozens of microservices with tangled call relationships, manual configuration eventually can't keep up.

At the root of it, the problem is that microservice instance lifecycles are simply too unstable — scaling, restarts, deployments, and failures happen almost every day — while what the caller needs is a real-time, accurate, auto-updating address book. Maintaining that address book by hand can never keep pace with how fast instances change.

---

## 2. How It Solves the Problem

The idea behind service discovery is to introduce an independent registry that maintains a dynamic address book: which healthy instances exist under which service name, and at which addresses. When a service instance starts up, it registers itself with the registry and keeps sending heartbeats to prove it's still alive. When an instance goes offline or fails its health check repeatedly, the registry automatically removes it from the list. Callers no longer care about any specific machine's IP — they just ask the registry for a service name, and the registry returns the current list of healthy instance addresses.

```mermaid
flowchart LR
subgraph Inventory Service Instances
I1[Instance 1]
I2[Instance 2]
I3[Instance 3]
end
I1 -->|1 register + heartbeat| Reg[(Registry)]
I2 -->|1 register + heartbeat| Reg
I3 -->|1 register + heartbeat| Reg
Order[Order Service] -->|2 query inventory-service| Reg
Reg -->|3 return healthy instance list| Order
Order -->|4 call one instance directly| I2
```

The two kinds of interaction here — instance registration and caller lookup — carry data that looks roughly like this. When an instance comes online, it sends a registration request to the registry, including its health check URL and heartbeat interval:

```json
{
"operation": "REGISTER",
"service_name": "inventory-service",
"instance_id": "i-0af3e2c1",
"address": "10.0.4.23:8080",
"health_check_url": "http://10.0.4.23:8080/healthz",
"ttl_seconds": 10
}
```

When a caller queries, it gets a snapshot of every instance that's healthy at that exact moment — instances that have already gone offline won't appear in the list:

```json
{
"operation": "DISCOVER",
"service_name": "inventory-service",
"healthy_instances": [
{ "instance_id": "i-0af3e2c1", "address": "10.0.4.23:8080" },
{ "instance_id": "i-0bd91a77", "address": "10.0.4.31:8080" }
],
"instances_removed_since_last_query": ["i-09912ffe"]
}
```

With this layer in place, the way teams write code changes: callers always ask the registry for an address by service name, and never worry about whether some specific machine is still alive. Scaling, shrinking, or restarting the inventory service with a new IP is just an addition or removal on the registry's list — the order service never needs to redeploy, and its next query naturally picks up the latest instance list.

---

## 3. Under the Hood

There are two main patterns for how a caller actually gets a service instance's address, and the trade-off between them comes down to "who makes the load-balancing decision" and "how much complexity does the caller take on":

| Pattern | How it works | Trade-offs and fit |
|---|---|---|
| Client-side discovery | The caller queries the registry directly to get the instance list, then does its own local load balancing to pick one instance | One fewer network hop, lower latency, but every caller in every programming language needs to reimplement the lookup and load-balancing logic |
| Server-side discovery | The caller only ever talks to a fixed proxy or load balancer address; the proxy queries the registry and forwards the request | Simple, language-agnostic caller logic, but adds an extra proxy hop, and the proxy itself has to be made highly available |

In practice, many systems land on a middle ground: run a local proxy process on every host, so the caller always talks to this proxy on localhost, and the proxy handles the registry lookup and load balancing internally on that same machine. This avoids reimplementing discovery logic per language, and since the proxy is local, traffic goes over loopback and adds almost no extra latency. Airbnb's SmartStack, covered in the case study below, uses exactly this pattern.

Beyond choosing a discovery pattern, there are a few unavoidable pitfalls in service discovery in practice:

- **How to trade off the registry's own consistency versus availability.** Some registries (e.g. those built on ZooKeeper or etcd) favor strong consistency — during a network partition they'd rather reject writes than return a possibly stale answer. Others (e.g. Consul's gossip protocol) favor eventual consistency and high availability — during a network partition, different nodes might briefly see slightly different versions of the list. When choosing, you need to be clear about which failure mode your system fears more: "reading stale data" or "the registry becoming entirely unavailable."
- **Heartbeat intervals and TTLs set too long, causing the address book to lag when an instance goes offline.** If an instance is killed abruptly rather than shut down gracefully, the registry has to wait for several missed heartbeats in a row before removing it — and during that window, requests can still be routed to an instance that no longer exists. The mitigation is to shorten the heartbeat interval, and add fast-retry and circuit-breaking on the caller side, rather than relying entirely on how quickly the registry removes dead instances.
- **Mass restarts triggering a registration storm.** A full rollout, or a batch restart across an availability zone, can cause hundreds or thousands of instances to register and send heartbeats to the registry within seconds, instantly saturating its write capacity. A common mitigation is to rate-limit and add jitter to registration and heartbeat requests, spreading out the spike.
- **The registry itself becoming a single point of failure.** If the service discovery system goes down, every service loses the ability to find every other service — effectively pushing the availability of an entire distributed system onto one component. The registry itself needs to be a multi-node cluster, and callers should ideally cache the most recent instance list locally, falling back to the cache during any brief registry outage.

---

## 4. Case Study: Airbnb's SmartStack

Airbnb is an internationally known online lodging platform where hosts list properties and travelers search, book, and pay, all in one place. In its early days, Airbnb gradually broke a large monolithic application into hundreds of microservices, with intricate call relationships between them and very frequent deployments — large volumes of code changes ship every day, and instances restart and migrate constantly as a result. Manually maintaining the call addresses between services stopped scaling quickly, so the team open-sourced a service discovery solution called SmartStack.

SmartStack consists of two companion components: Nerve runs on every host alongside a service instance, performing health checks on the local service and registering it into a backend coordination store (originally ZooKeeper) whenever it's healthy. Synapse also runs on every host, continuously reading the current list of healthy instances for a given service from the coordination store, dynamically generating configuration, and driving a local HAProxy instance that forwards requests the caller sends to a fixed localhost port on to the real target instance.

```mermaid
flowchart TB
subgraph Inventory Service Host
Inv[Inventory Service Instance]
Nerve[Nerve: health check + register]
Inv --- Nerve
end
Nerve -->| register + heartbeat| ZK[(ZooKeeper Coordination Store)]
subgraph Order Service Host
Order[Order Service Code] -->| request to fixed localhost port| HAProxy[Local HAProxy]
Synapse[Synapse: watches service list] -->| dynamically generates forwarding config| HAProxy
end
Synapse -->| continuously reads| ZK
HAProxy -->| forward to real instance address| Inv
```

In this diagram, Nerve is upstream of service discovery, continuously writing every instance's health status into ZooKeeper as the coordination store. Synapse and the local HAProxy are downstream — the order service's code has no idea where inventory service instances are actually deployed; it just sends requests to a fixed port on localhost, and all the lookup and forwarding is handled entirely by the local Synapse and HAProxy. The value this design delivered for Airbnb is direct:

- **Caller code is completely decoupled from service discovery logic.** No matter what language the business code is written in, as long as it can send an HTTP request to localhost, it automatically gets the benefit of service discovery and load balancing, without needing to reimplement registry lookup logic in every language.
- **Latency is barely affected.** Requests are forwarded to the local HAProxy rather than routed through a cross-network centralized load balancer — that hop travels over the local loopback network, at essentially negligible cost.
- **Each service's deployment cadence becomes fully independent.** However many instances the inventory service wants to scale to, and whenever it wants to restart, all of that is just a real-time update to the list in ZooKeeper. The order service never needs to redeploy in response, and no one needs to manually maintain an address configuration.

This is service discovery's most representative value in real microservice environments: taking the constantly-changing question of "where is this instance right now" out of every caller's code, and handing it off to a component whose entire job is maintaining that dynamic address book.
