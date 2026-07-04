# HTTP Reverse Proxy Cache: keeping repeat requests from ever reaching the backend

## 1. Starting from a scenario

Imagine you're building a content community website where users post, comment, and upvote. You've already followed standard practice and added an in-memory cache in front of the database, checking the cache first for posts and comments and only falling through to the database on a miss. One day a post goes viral, and thousands of users pile onto the same post detail page within a few minutes. Watching your monitoring dashboard, you notice the problem hasn't gone away: the database really is calm this time, but the application servers' CPUs are pegged.

The reason is that every single page request, even when the content is identical to what was returned to someone else a second ago, still fully goes through load balancer routing, lands on some application server, runs through route matching, executes the auth middleware, assembles the post and comment data into a template to render a full block of HTML, and only then sends the response back. The database is being shielded, but the computation involved in generating that response hasn't been saved a single time.

Before a layer dedicated to caching entire HTTP responses existed, teams usually had two fallback options, neither of which really solved the problem:

- **Add more application servers and scale horizontally.** This just spreads the wasteful work of "re-rendering the same content" across more machines — the waste itself isn't reduced, and server costs scale linearly with traffic peaks, getting less and less cost-effective the sharper the spike.
- **Hand-roll a result cache in the application code.** Every business module has to decide for itself what to cache, for how long, and when to invalidate it, which easily sprawls into a pile of ad hoc patched-together code — and the request still has to fully run through route matching, the middleware chain, and auth logic before it even reaches this cache layer, so none of the framework's own overhead is saved.

At the root of the problem: a huge volume of requests all want the exact same, short-term-unchanging, full HTTP response, yet every single request is still triggering a complete application processing pipeline from routing all the way to rendering.

---

## 2. How it solves the problem

A reverse proxy cache's approach is to add an independent proxy layer in front of the application servers (Varnish, or Nginx's caching module, are representative examples) that intercepts incoming HTTP requests directly. This proxy computes a cache key from the request method, URL, and some request headers, and checks whether there's a corresponding complete response that's still within its validity window. If there is, it returns that cached response as-is straight to the client — the request never even reaches the backend application server. If not, the proxy forwards the request to the application server, waits for the app to process it as usual, and stores the resulting response body, status code, and the cache-control directives from the response headers, so the next client requesting the same URL can hit it directly.

```mermaid
flowchart LR
Client[Client] -->|1 Request post page| Proxy[Reverse proxy cache]
Proxy -->|2a Hit, return directly| Client
Proxy -.->|2b Miss, forward| App[Application server]
App -->|3 Render response| Proxy
Proxy -.->|4 Store response and return| Client
```

Here's roughly what the responses for a hit and a miss look like — the hit response never touches the application server at all:

```json
{
"request": {
"method": "GET",
"url": "/r/technology/comments/8823/hot-post"
},
"response": {
"status": 200,
"x_cache": "HIT",
"age_seconds": 34,
"cache_control": "public, max-age=60",
"served_by": "proxy_node_7"
}
}
```

```json
{
"request": {
"method": "GET",
"url": "/r/technology/comments/9901/new-post"
},
"response": {
"status": 200,
"x_cache": "MISS",
"origin_render_ms": 182,
"cache_control": "public, max-age=60",
"served_by": "app_server_12"
}
}
```

With this proxy layer in place, the volume of requests the application servers actually need to handle becomes "each piece of content is rendered roughly once within its validity window, with everything after that absorbed directly by the proxy layer," rather than every single refresh from every single user re-running the entire application processing pipeline.

---

## 3. Digging into the mechanics

Whether a reverse proxy can cache a response, and for how long, is determined by the cache-control directives in the response headers — the most important one being `max-age` inside `Cache-Control` (along with whether it can be stored in a shared cache at all — `public` versus `private`). The cache key defaults to the request method plus URL; if the response header includes `Vary`, the proxy also folds certain request headers into the key, for example storing a separate copy per language or per compression format.

This layer isn't the only place HTTP-level caching happens — the browser's local cache, the reverse proxy, and CDN edge nodes are actually the same caching idea deployed three times at different distances from the user:

| Deployment location | Distance from the user | Use cases and limitations |
|---|---|---|
| Browser local cache | Right on the user's device, zero network overhead | Only effective for this one user, can't help anyone else's request, and the user can clear it manually |
| Reverse proxy cache | Deployed near the origin data center, shared by all users | Sits in front of the application servers, lets all users share the same cached copy, but doesn't reduce physical distance |
| CDN edge cache | Spread across locations worldwide, physically closest to each user | Both shared and nearby, at the cost that content updates need to propagate to every edge node worldwide, introducing propagation delay |

There are a few common pitfalls at this layer that come up constantly in both interviews and practice:

- **Caching personalized content as if it were public content.** If the cache key doesn't distinguish requests carrying a login session, a private response — like a user's personal homepage or shopping cart — can get cached and then returned as-is to a completely unrelated user. This is a serious data leak. The fix is to explicitly set `Cache-Control: private` or `no-store` on any response tied to a user identity, excluding it from this shared cache layer entirely, and only caching content that's genuinely identical for everyone.
- **A hot key expiring all at once triggers a thundering herd.** A popular post's cache entry happens to expire in the same second, and hundreds or thousands of concurrent requests punch through to the backend all at once — this is the same problem as cache stampede in an in-memory cache, just showing up again at this layer. The fix is request coalescing: for the same URL at the same moment, only let one of the many miss requests actually hit the backend, while the rest queue up waiting for that one result to come back; you can also add random jitter to the TTL to avoid a large batch of keys expiring in perfect unison.
- **Content changed but the cache didn't catch up.** After a post is edited or deleted, the proxy layer's cached old version is still sitting there, and users refreshing the page still see stale content. The fix is either to actively issue a purge instruction for that URL, or simply set the TTL short enough to trade a brief staleness window for the simplicity of not having to manage active invalidation — exactly which trade-off makes sense depends on how tolerant the business is of "how quickly must content update."

---

## 4. Case study: Reddit

Reddit is a well-known North American community discussion site where users post, comment, and vote across thousands of topic-based communities called subreddits, with posts and comments displayed ranked by popularity. Its traffic has a distinctive characteristic: the vast majority of visits are anonymous, logged-out browsing, where the posts and comment lists these users see are exactly identical, with no information tied to a personal account mixed in — only logged-in users see personalized content like their subscription list or their own vote status. This characteristic makes it a natural fit for using a reverse proxy cache to absorb the enormous volume of anonymous traffic.

Once a post gets heavily shared or hits the front page, its traffic within a short window can be dozens of times normal levels. Reddit caches the full page for these anonymous-facing post pages and comment listings at a reverse proxy layer in front of the application servers — a hit request never reaches the application cluster at all:

```mermaid
flowchart TB
User[User browser] --> Edge[Edge CDN node]
Edge --> Proxy[Reverse proxy cache layer]
Proxy -->| Anonymous user hit, return directly| User
Proxy -.->| Miss, or logged-in user personalized request| App[Reddit application server cluster]
App --> MemCache[(In-memory cache)]
App --> DB[(Database)]
App -.->| Backfill after rendering| Proxy
```

In this diagram, the reverse proxy layer's upstream is the application server cluster — a request only actually reaches the application layer, in turn triggering downstream queries against the in-memory cache and database, when there's a cache miss or the request carries a login session requiring personalized content. Downstream are the edge CDN nodes and users' browsers — the vast majority of anonymous browsing requests are absorbed directly at the proxy layer. This design delivers direct value:

- **Absorbing sudden traffic spikes.** The traffic surge from a post hitting the front page or being cited by outside media is mostly absorbed by the reverse proxy layer, so the application server cluster doesn't need to scale in proportion to the instantaneous peak — significantly cutting the cost of redundant compute capacity that would otherwise sit idle year-round just to handle occasional spikes.
- **Reducing pressure on the application layer and the database.** The same popular post is rendered roughly once within the cache's validity window, and every subsequent anonymous request avoids re-triggering template rendering and comment queries, meaningfully cutting both application server CPU usage and database query volume.
- **A clear boundary.** Personalized content that a logged-in user sees, like their own vote status and subscribed communities, is never cached by this shared cache layer, and still hits the application server as usual. This is the precondition that lets this cache layer be used safely at scale, and it's the boundary that has to be drawn clearly first when designing this layer.

This is exactly where a reverse proxy cache delivers its most characteristic value in real high-concurrency scenarios: keeping a huge volume of repeated, undifferentiated requests out of the application servers entirely, using a shared cached copy close to the origin to absorb the traffic surge, so the backend only has to be responsible for the portion of requests that genuinely require computation.
