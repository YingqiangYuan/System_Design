# CDN, Moving Content Closer to Users Ahead of Time

## 1. Starting From a Scenario

Imagine you're building a video streaming site for a global audience, with your origin servers and storage all deployed in Singapore. A user in Brazil clicks to watch an episode, and the request has to travel nearly halfway around the world — the physical distance alone adds close to two hundred milliseconds of network latency, before even counting the transfer time for a video file that's tens or hundreds of megabytes. The user experience is obviously slow loading, with frequent buffering. What's worse, the moment a particularly popular episode goes viral, users worldwide all converge on the same video file at once, and every single request has to hit that one (or one cluster of) origin server in Singapore — its bandwidth and compute quickly get saturated.

Before dedicated content-delivery solutions existed, teams' usual fallback was to deploy a full stack of servers and storage on each continent, manually syncing content over so Brazilian users could access a data center in Brazil nearby. This approach brings two unavoidable problems:

- **Costs double.** Every additional region means a whole extra set of compute and storage resources, and keeping multiple copies of data consistent is a real operational burden.
- **It doesn't solve the underlying problem.** This setup only solves half the problem — physical distance. Within a single region there can still be a huge number of concurrent users requesting the same content at once. The moment popular content drops, a regional data center gets overwhelmed by traffic just the same — it's the same problem as having only one Singapore data center, just fought on a smaller battlefield.

At bottom, static content (videos, images, JS, CSS — files that basically never change once published) gets requested repeatedly by a massive, geographically scattered user base, and every user ends up getting the exact same bytes. Having the origin re-transmit the same file to every single user is a massive waste.

---

## 2. How It Solves the Problem

A CDN's (content delivery network) approach is to cache this rarely-changing static content ahead of time on hundreds or thousands of edge nodes scattered around the world, close to users. When a user makes a request, it gets routed to whichever edge node is physically closest and has the best network conditions, rather than hitting the origin directly:

```mermaid
flowchart LR
User[User] -->|1 Request video| DNS[Proximity-based routing]
DNS -->|2 Assign nearest node| Edge[(Edge node)]
Edge -->|3a Cache hit, return directly| User
Edge -.->|3b Cache miss, fetch from origin| Origin[(Origin)]
Origin -.->|4 Return content| Edge
Edge -.->|5 Cache and return| User
```

If the edge node already has the file the user wants cached, it returns directly from the edge — the round trip goes from crossing continents to staying within the same city or region. If the edge node doesn't yet have this content, it fetches it from the origin on the user's behalf, returning it to the user while also caching it so the next user requesting the same file gets a direct hit:

```json
{
"request": {
"url": "https://cdn.example.com/videos/ep12/720p.mp4",
"edge_node": "GRU-3"
},
"response": {
"status": 200,
"cache_status": "HIT",
"age_seconds": 118,
"ttl_seconds": 3600
}
}
```

```json
{
"request": {
"url": "https://cdn.example.com/videos/ep12/1080p.mp4",
"edge_node": "GRU-3"
},
"response": {
"status": 200,
"cache_status": "MISS",
"origin_fetch_ms": 340,
"ttl_seconds": 3600
}
}
```

With a CDN in place, the traffic the origin has to deal with becomes "roughly one fetch-from-origin per piece of content, with everything after that absorbed by edge nodes," rather than every single request from every single user hitting the origin directly — the origin's bandwidth pressure and request volume both get cut down drastically.

---

## 3. Digging Into the Mechanics

Whether a piece of content can be cached, and by whom for how long, is determined by cache directives in the HTTP response headers (like `max-age` in `Cache-Control`) — this is fundamentally the same idea as the TTL concept covered in the in-memory caching section, except here the "memory" is a set of edge nodes spread across the globe. The cache key is usually a combination of the URL plus some request headers or query parameters — the same URL with different query parameters may be treated as a different cached object.

How to invalidate stale caches across all edge nodes after content is updated is an unavoidable operational question in running a CDN. There are two common approaches:

| Approach | How it works | Cost and fit |
|---|---|---|
| Active purge/invalidation | Notify edge nodes across the whole network to immediately discard the old version of a given URL | Takes effect quickly, but sending a purge instruction to every node globally itself carries latency and cost |
| Versioned filenames | Embed a version number or content hash into the static asset's filename (e.g. `app.a1b2c3.js`) — the filename changes whenever the content changes | Caches under the old filename naturally stop being referenced, no active purge needed; this is standard practice in modern frontend build tooling |

A CDN also has a less obvious but important value:

- **A first line of defense against traffic surges.** Large volumes of malicious or abnormal traffic pass through edge nodes spread across the globe before ever reaching the origin. Because edge nodes are themselves distributed and redundant, they naturally absorb and disperse a portion of abnormal traffic (including some DDoS attacks), so the origin is never directly exposed to the full pressure of the public internet.
- **Dynamic content usually bypasses the CDN.** A CDN is generally only suited to caching static or infrequently-changing content. Dynamic endpoints involving user identity or real-time state usually bypass the CDN and hit the origin directly, or are handled with finer-grained processing via edge computing.

---

## 4. Case Study: Netflix's Open Connect

Netflix is a well-known North American subscription video streaming platform where users pay monthly to watch movies and shows online. Its video traffic accounts for a substantial share of global internet traffic — an ordinary third-party CDN would struggle to support that volume at a reasonable cost, so Netflix built its own CDN, called Open Connect.

Open Connect's approach is to place its own custom-built edge caching appliances (Open Connect Appliances, or OCAs) directly inside the data centers of internet service providers (ISPs) around the world, so a user's playback request can get content almost without ever leaving the local network:

```mermaid
flowchart TB
subgraph Netflix backend
Encode[Encoding & content processing] --> Control[Open Connect control plane]
Control -->| Pre-distribute during off-peak hours| OCA
end
subgraph ISP data center
OCA[(Open Connect Appliance)]
end
User[User device] -->| Playback request| OCA
OCA -.->| Rare cache misses| Control
```

In this diagram, Netflix's own encoding and content-processing system is upstream, responsible for processing new content and pre-pushing it, during off-peak hours when the network is idle, to OCAs deployed in ISP data centers worldwide; user devices are downstream, and the vast majority of playback requests hit directly on the OCA within the local ISP network, almost never needing to cross the backbone network back to Netflix's central data centers. This design delivers direct value:

- **User experience.** Video is served from the location physically closest to the user, so playback starts quickly, buffering is minimal, and playback quality stays stable even during network peak hours.
- **Cost.** By keeping the massive volume of video traffic absorbed within the local ISP network as much as possible, the traffic that needs to travel over expensive backbone networks is drastically reduced.
- **Predictability.** Because content updates and distribution are mostly scheduled during off-peak hours, daytime viewing peaks generate almost no additional origin-fetch traffic, keeping pressure on the origin predictable and controllable.

This is exactly where a CDN delivers its most typical value in a real, high-concurrency content-delivery scenario: keeping a massive volume of repeated content requests away from the origin, absorbed instead by a cached copy that sits closer to the user.
