# Load Balancers and Reverse Proxies: The Gate That Spreads Traffic Across a Fleet

## 1. Starting From a Scenario

Imagine you're building the order system for an e-commerce site. Before a big promotion launches, every checkout request hits the same single application server. Under normal traffic that one machine handles it fine. On the day of the promotion, order volume jumps to dozens of times the usual level — that server's CPU and connection count max out almost instantly, new requests either queue up and time out or get their connections refused outright, and users mash refresh on the checkout page but can never actually submit an order.

There's nothing wrong with the server itself — it's simply one machine trying to do the work of dozens. At this point teams usually reach for one of two fixes, and neither holds up for long:

- **Move to a bigger machine (vertical scaling).** Doubling CPU and memory buys some headroom, but a single machine's specs have a ceiling, and the cost climbs disproportionately as you push higher. Worse, that machine is still a single point of failure — if it crashes or needs a restart for a deploy, checkout goes down entirely.
- **Spin up a few more servers and split traffic manually.** For example, configure multiple A records under the same domain in DNS, so different clients resolve to different server IPs. This spreads traffic out a bit, but DNS records have no idea whether a backend machine is actually still alive — if one goes down, users who resolved to it stay stuck until their local DNS cache expires, and traffic distribution is essentially left to chance based on each client's own resolution. Scaling up or retiring a machine can't be done smoothly either.

At bottom, the problem isn't that any one machine is inadequate — it's that there's no unified role standing at the front, tracking in real time which machines are alive, how loaded each one is, and routing every incoming request to the best one based on that information.

---

## 2. How It Solves the Problem

A load balancer's approach is to insert a unified entry point between clients and the fleet of backend servers. Every request lands here first, and this layer decides which specific machine to forward it to. The client only ever knows this one entry-point address and never needs to know how many machines sit behind it or where they are. It continuously runs health checks against every backend instance, and the moment one stops responding or times out, it's immediately pulled from the pool of available instances — no further requests go to it until it recovers. Here's what the request flow through this layer looks like:

```mermaid
flowchart LR
Client[Client] -->|1 send request| LB[Load Balancer]
LB -->|2a health check| A[Instance A]
LB -->|2b health check| B[Instance B]
LB -.->|2c health check failed| C[Instance C removed]
LB -->|3 forward per algorithm| B
B -->|4 process and respond| LB
LB -->|5 return result| Client
```

This forwarding work a load balancer does is really a form of reverse proxy. A reverse proxy broadly refers to any middle layer that sits on the server side, receiving and forwarding requests on behalf of the backend. It does more than just distribute traffic — common responsibilities also include SSL termination (concentrating the encryption/decryption work at this layer so application servers behind it only handle plaintext traffic), header rewriting, compression, and simple caching. Load balancing is just the most central of a reverse proxy's many responsibilities, which is why the two terms almost always show up together in real systems.

A single forwarding decision, inside the load balancer, roughly looks like this — the pool of healthy and unhealthy instances is the direct input to that decision:

```json
{
"backend_pool": "checkout-service",
"algorithm": "least_connections",
"instances": [
{ "id": "app-7a", "healthy": true, "active_connections": 42 },
{ "id": "app-7b", "healthy": true, "active_connections": 38 },
{ "id": "app-7c", "healthy": false, "last_health_check": "2026-07-03T02:14:00Z", "reason": "timeout" }
]
}
```

Given this instance pool information, the routing decision the load balancer produces for each incoming request looks roughly like this:

```json
{
"request_id": "req_9f2a",
"client_ip": "203.0.113.42",
"selected_instance": "app-7b",
"reason": "least_connections",
"excluded_instances": ["app-7c"],
"tls_terminated_at": "load_balancer"
}
```

With this layer in place, scaling out for the team just means adding machines to the backend instance pool — the load balancer automatically folds them into rotation. Retiring a machine only requires marking it as no longer accepting new requests and letting existing connections drain before removing it — the whole process is invisible to users.

---

## 3. Digging Into the Mechanics

Which layer of the network protocol stack a load balancer operates at directly determines how much information it can see, how fine-grained its decisions can be, and its ceiling on throughput. This is the core tradeoff in this space:

| Type | How it works | Cost and use case |
|---|---|---|
| Layer 4 load balancing (L4, e.g. NLB) | Only looks at IP and port at the TCP/UDP layer, doesn't parse application-layer content, purely forwards packets | Extremely high performance, lowest latency, but can't see HTTP paths, headers, or make fine-grained decisions like routing by URL |
| Layer 7 load balancing (L7, e.g. ALB, Nginx) | Parses up to the HTTP layer, can see path, headers, cookies, and route, rewrite, or terminate SSL based on them | Feature-rich, can route paths like `/api/orders` to different backends, at the cost of an extra protocol parse per request, so throughput is somewhat lower than L4 |
| Service mesh data plane (e.g. Envoy) | Deployed as a sidecar next to each service instance, handling load balancing, retries, and circuit breaking for service-to-service calls | Suited to east-west traffic inside microservices, with granularity down to every single inter-service call, at the cost of higher operational complexity |

Which algorithm picks the forwarding target is another commonly asked question. Common choices include round robin (send to each instance in turn), least connections (send to whichever instance is currently handling the fewest requests), and IP hash (hash by client IP so the same client always lands on the same instance). Round robin is the simplest to implement, but if backend machines have uneven processing capacity and heavy requests happen to pile onto the same one, its effectiveness suffers; least connections better reflects real backend load and is the more commonly used default strategy today.

Beyond picking a layer and an algorithm, there are a few pitfalls that show up again and again in practice:

- **Session affinity**: if an application stores user session state in the local memory of one specific instance, and the load balancer routes the same user's requests to different instances, users get mysteriously logged out or find their cart emptied. The fix is either to use IP hash or cookies so a given user always lands on the same instance, or to move session state to shared external storage (like the distributed in-memory cache discussed earlier) so any instance can handle any request.
- **Health check flapping**: if the health check threshold is too sensitive, a single network blip can misclassify a perfectly healthy instance as unhealthy and pull it from rotation, piling extra load onto the remaining instances and potentially triggering a cascading failure. The fix is to require several consecutive failures before marking an instance down, with some buffer built into both removal and recovery.
- **The load balancer itself becoming a single point of failure**: once all traffic funnels through one layer, if that layer is just a single machine, it becomes a new single point of failure. The fix is to cluster the load balancer itself, backed by DNS or lower-level Anycast for high availability at the entry point.
- **Security of internal traffic after SSL termination**: once the load balancer decrypts traffic at this layer, traffic between it and the application servers behind it is often plaintext — if the internal network isn't fully trusted, that plaintext traffic could be intercepted. The fix, in scenarios with high compliance requirements, is to add another layer of internal TLS between the load balancer and the backend.

---

## 4. Case Study: Shopify

Shopify is a North American e-commerce platform-building company — merchants open storefronts on it to sell goods, while Shopify runs the underlying technical infrastructure, including product management, shopping carts, and the core checkout flow. Black Friday through Cyber Monday (known industry-wide as BFCM) is its highest-traffic stretch of the year — order requests from tens of thousands of stores worldwide pour in over the course of a few dozen hours, and checkout, among all the steps, has the strictest availability requirements: a dropped order damages trust in both the merchant and the platform.

Shopify splits merchant data and compute into multiple independent units, each with its own complete set of application servers, databases, and caches, serving a slice of merchant traffic. Within a single unit, an incoming checkout request first passes through a layer of load balancing before reaching the specific application instance that will process that order:

```mermaid
flowchart TB
User[Merchants & Buyers Worldwide] -->|1 checkout request| Edge[Edge Entry Layer]
Edge -->|2 route by merchant| LB[Unit-Level Load Balancer]
LB -->|3a health check passed| App1[Checkout App Instance]
LB -->|3b health check passed| App2[Checkout App Instance]
LB -.->|3c health check failed, removed| App3[Checkout App Instance]
App1 --> DB[(This Unit's Database & Cache)]
App2 --> DB
```

In this diagram, the edge entry layer is upstream of the load balancer, responsible for first directing requests to the correct processing unit based on merchant ownership; the load balancer inside that unit then further distributes requests to whichever checkout application instances are currently healthy and lightly loaded within that unit — its direct downstream. During the BFCM traffic surge, the value this layer delivers is concrete:

- **Shaving peaks**: hundreds of thousands of order requests don't pile onto one fixed application server — they're dynamically spread across a batch of instances in that unit based on real-time load, so no single machine gets instantly overwhelmed.
- **Automatically removing failed instances**: if an application instance slows down or stops responding altogether under extreme load, health checks quickly detect it and pull it from the forwarding list — subsequent requests never hit that broken machine, and users barely notice the incident.
- **Smooth scale-out**: the operations team spins up a batch of extra checkout application instances ahead of the traffic surge based on expected load, and the load balancer automatically folds the new instances into rotation without touching any client configuration.

This is exactly the value a load balancer delivers at its most typical in a real high-concurrency scenario: without changing the logic for processing any single request, simply by spreading a massive volume of requests across a horizontally scalable fleet of machines, it multiplies the system's usable capacity and absorbs traffic surges dozens of times greater than normal.
