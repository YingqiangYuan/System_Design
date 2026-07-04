# API Gateway, the Single Front Door for Auth and Routing in Front of Microservices

## 1. Starting From a Scenario

Imagine your team has split a monolithic e-commerce application into dozens of microservices: an order service, a payment service, an inventory service, a user service, a coupon service. Each is deployed and released independently. That's a good thing in principle — teams can develop in parallel and scale independently — but a new problem surfaces: every externally exposed endpoint, whether it's called by your own app or by third-party developers, first has to verify the caller's identity, then check whether the request has exceeded its rate limit, and only after that does the actual business logic run. These three concerns have nothing to do with orders, payments, or inventory, yet they end up duplicated across dozens of services.

Things aren't easy on the client side either. The app needs to know the order service's address to call it, and the payment service's address to call that. The moment a service's address changes — because of scaling or a refactor, or because it gets split into two services — every caller has to update its code.

Without a single unified entry point, teams typically fall back on workarounds, each with obvious drawbacks:

- **Each service implements its own authentication and rate-limiting logic.** Dozens of services end up with dozens of nearly identical copies of the same code. When the auth logic needs an upgrade (say, adding a new token format), every service has to be modified, tested, and redeployed one by one — and any service that gets missed becomes a security hole.
- **Clients hard-code each service's address and call it directly.** The internal topology of the services becomes a secret the client is forced to know. Any migration, merge, or split of a service directly breaks the callers, and the team loses all freedom to refactor its internal architecture.
- **Cross-cutting concerns like logging and monitoring get crammed into each service's business logic.** Business code and infrastructure code become tangled together, and nobody wants to touch it — even a small change to business logic now requires carefully working around the logging instrumentation, and maintenance costs keep piling up.

At bottom, the problem is that a set of generic logic — authentication, rate limiting, routing, logging — that every request must pass through but that has nothing to do with any particular business domain, gets forced to scatter into every individual business service, with no central place to handle it.

---

## 2. How It Solves the Problem

An API gateway's approach is to insert a unified entry point between the client and the pile of backend services. Every request first hits the gateway, which handles the generic work — authentication, rate limiting, routing — in one place, then forwards the request to whichever backend service should actually handle it. From then on, backend services no longer need to worry about who the caller is, whether they have permission, or whether they've exceeded their rate limit — they just receive the request and process the business logic. The gateway can also handle protocol translation (say, REST on the outside but gRPC internally) and unified logging, since these are also things every request passes through but that have nothing to do with business logic.

```mermaid
flowchart LR
Client[Client / Third-party developer] -->|1 Send request| GW[API Gateway]
GW -->|2 Verify identity| Auth{Auth & rate limiting}
Auth -->|3a Pass| Route[Route by path]
Auth -.->|3b Reject| Reject[Return error directly]
Route -->|4 Forward| SvcA[Order service]
Route -->|4 Forward| SvcB[Payment service]
Route -->|4 Forward| SvcC[User service]
SvcA -->|5 Return result| GW
SvcB -->|5 Return result| GW
SvcC -->|5 Return result| GW
GW -->|6 Unified response| Client
```

When a request successfully passes authentication and rate limiting and gets forwarded to the right service, it looks roughly like this — the gateway logs which service it routed the request to:

```json
{
"request": {
"method": "POST",
"path": "/v1/orders",
"headers": {
"Authorization": "Bearer sk_live_9k2f..."
}
},
"gateway_decision": {
"auth_result": "valid",
"rate_limit_remaining": 998,
"routed_to": "orders-service",
"route_version": "v1"
}
}
```

If the token itself is invalid, or the caller has already exceeded their quota, the gateway rejects the request outright without ever forwarding it to a backend service — the backend service is completely unaware the call ever happened:

```json
{
"request": {
"method": "POST",
"path": "/v1/orders",
"headers": {
"Authorization": "Bearer sk_live_invalid"
}
},
"gateway_decision": {
"auth_result": "invalid_token",
"routed_to": null,
"response": {
"status": 401,
"error": {
"type": "authentication_error",
"message": "Invalid access token"
}
}
}
}
```

With a gateway in place, writing a backend service becomes simpler: it only has to handle requests forwarded by the gateway that have already passed authentication — the business code never has to contain a single line that validates a token or checks a rate limit. Things get simpler on the client side too: no matter how many services the backend is split into, or how it's reorganized internally, the only address ever exposed externally is the gateway's own, stable address.

---

## 3. Digging Into the Mechanics

For a gateway to work properly, a few things are central:

- **Routing.** The gateway maintains a mapping from paths (or domains) to backend services. An incoming request is first matched against this mapping, which then determines where it gets forwarded. This mapping is usually configuration-driven, and it can also be tied to service discovery so that routing targets update automatically as backend instances come online or go offline.
- **Authentication.** The gateway itself validates the legitimacy of an API key, JWT, or OAuth token — or it can delegate this step to a dedicated auth service and simply attach the validation result (say, the caller's account ID) to the request headers. Backend services then trust this result directly instead of re-validating it themselves.
- **Rate limiting.** Each caller (identified by API key or IP) is assigned an allowed request rate; anything beyond that is rejected outright. Common algorithms are the token bucket or leaky bucket, which allow short bursts while capping the average rate.
- **Protocol translation and logging.** The gateway can translate an externally exposed REST API into internal gRPC calls, letting backend services communicate using a more efficient internal protocol. And since every request passes through this single layer, it's far more efficient to do unified logging and collect call-volume metrics here than to have dozens of services each report their own.

Whether to self-host an open-source gateway or use a managed cloud offering involves real trade-offs:

| Option | How it works | Cost and fit |
|---|---|---|
| Self-hosted open-source gateway (Kong, APISIX, Envoy) | You deploy and operate it yourself; routing, auth, and rate-limiting rules can be deeply customized, with a rich plugin ecosystem | Requires a dedicated team to tune and operate; wins on flexibility and avoids cloud vendor lock-in; suits large-scale teams with high customization needs |
| Managed cloud gateway (e.g. AWS API Gateway) | Fully managed by the cloud provider; routing and auth rules are generated via configuration, elastic scaling is handled by the platform, often paired with serverless functions | Fast to get started, no operational burden, but deep customization is limited and cost rises with call volume; suits small-to-midsize teams or those wanting to launch quickly |

A gateway's responsibilities overlap somewhat with a load balancer's — both sit at the traffic entry point and distribute requests — but a gateway leans toward application-layer governance (it understands HTTP paths and business tokens), while a load balancer leans toward transport-layer distribution (it doesn't care about request content, just spreads connections evenly). In practice the two are often paired: a load balancer first spreads traffic across multiple gateway instances, and the gateway then handles application-layer authentication and routing.

There are a few common pitfalls at this layer that come up repeatedly in both design and troubleshooting:

- **The gateway becomes a single point of failure or a performance bottleneck.** All traffic must pass through the gateway, so if the gateway itself goes down or slows down, the entire site's requests are affected. The fix is to make the gateway stateless and horizontally scalable as a cluster, with a load balancer in front distributing traffic across multiple gateway instances; the gateway itself shouldn't hold any state tied to a particular request.
- **Business logic gradually creeps into the gateway.** For convenience, teams start stuffing business-specific decisions into the gateway's routing rules, and the gateway slowly turns into a de facto monolith that nobody dares touch. The fix is to draw a clear boundary: the gateway only handles generic cross-cutting logic, and anything related to specific business rules stays in the backend services.
- **Rate limits are set too coarsely.** A single site-wide rate-limit threshold ends up throttling large customers' legitimate traffic while still letting small customers overwhelm the system with concurrency. The fix is to tier quotas by caller (API key or account), giving different rate ceilings to different customer tiers.
- **Routing rules and service addresses are hard-coded.** Once a backend service migrates or splits, the gateway's routing configuration has to change everywhere in lockstep. The fix is to externalize routing rules into a configuration center, or tie the gateway into service discovery so it automatically senses changes in service instances.

---

## 4. Case Study: Stripe

Stripe is a developer-facing online payments infrastructure company, offering payment collection, subscription billing, and platform payouts through a set of payment-related APIs, and it's widely regarded as having one of the best developer experiences among API products. Its core product is essentially one giant API: nearly every customer integrates payment capability by calling endpoints, not by using some graphical interface.

An API of this scale and importance necessarily needs a unified entry layer to handle authentication and routing — otherwise every new business module (charges, subscriptions, invoices, platform payouts) would have to reimplement identity verification and call-volume control from scratch:

```mermaid
flowchart TB
Dev[Third-party developer app] -->| Calls with API key| GW[Stripe API Gateway]
Dashboard[Stripe Dashboard frontend] -->| Calls with session token| GW
GW -->| Validate key & permission scope| AuthSvc[Account & permissions service]
GW -->| Route by path| Charges[Charges & payments service]
GW -->| Route by path| Subs[Subscriptions & billing service]
GW -->| Route by path| Connect[Platform payouts service]
GW -.->| Unified call metrics & logging| Observability[(Rate-limit counters & log pipeline)]
```

In this diagram, the gateway's upstream consists of thousands of third-party developer applications worldwide plus Stripe's own frontend interfaces, while its downstream consists of independent business services for charges, subscriptions, and platform payouts. The gateway takes on a few responsibilities that are especially critical for a company like this:

- **Unified authentication.** Every request carries the same kind of API key, and the gateway validates the key's legitimacy, owning account, and permission scope in one place — hundreds of backend services don't each have to reimplement identity verification, which also avoids the security risk of some service accidentally skipping the auth check.
- **Version-based routing.** Stripe is well known for supporting multiple historical API versions over the long term, letting developers stay on whatever version they originally integrated against without being disrupted by later breaking changes. This kind of version-related routing and request-format translation is naturally suited to being handled centrally at the entry layer, rather than having every business service figure out which version the caller is using.
- **Unified rate limiting and auditing.** Because every API call passes through the same layer, it's easy to set call quotas per account and per endpoint type, and it's easy to retain a complete call record centrally — something especially important for risk control and compliance auditing in the payments industry.

This is exactly where an API gateway delivers its most typical value in a real, large-scale open API scenario: consolidating authentication, routing, and rate limiting — work that every request must pass through but that has nothing to do with specific business logic — into a single layer, so that hundreds of business services only need to focus on getting their own business logic right.
