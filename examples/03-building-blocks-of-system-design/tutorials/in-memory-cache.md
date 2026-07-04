# In-Memory Cache: the layer of memory standing in front of the database

## 1. Starting from a scenario

Imagine you're building a flash sale page for an e-commerce site. The moment the sale starts, hundreds of thousands of users simultaneously refresh the same product's stock level and price, and every single refresh fires off a query to the database. What the database is actually facing here is the same row of data being read hundreds of thousands of times over, with content that hasn't changed at all — yet every read still goes through disk I/O, locking, and a full query plan.

Before a dedicated caching layer existed, teams usually had two fallback options, and neither holds up at scale:

- **Add read replicas to the database and spread read traffic across multiple machines.** The problem is replication lag between replicas — a consistency-sensitive scenario like a flash sale is prone to reading stale stock levels, and every additional replica is real hardware and operational cost.
- **Store recently queried results in a variable inside the application process itself.** The problem is that once the service scales out to ten machines, each machine's in-process cache is an independent copy that's out of sync with the others: one machine might have just cached the stock level while another is still working off data that's five minutes stale, making it nearly impossible to trace which step caused an overselling incident — and all ten of these caches each need to be kept in sync with database invalidation, which doubles operational complexity outright.

At the root of the problem: there's an order-of-magnitude gap between the volume of read requests and the read throughput the database can actually sustain, and the vast majority of these read requests are asking about the same small set of data.

---

## 2. How it solves the problem

An in-memory cache's approach is to add an independent memory store between the application and the database, shared by every application instance, dedicated to holding data that's read repeatedly. It doesn't care about the data's structure or business meaning — it only recognizes one simple model: given a key, store a value, optionally with an expiration time attached. A read request first asks the cache whether it has this data; if it does, return it directly without ever touching the database; if not, only then query the database once, and write the result back into the cache along the way so the next read hits directly. Here's what this read/write path looks like:

```mermaid
flowchart LR
Client[Client] -->|1 Request stock level| App[Application service]
App -->|2 Check cache| Cache[(In-memory cache)]
Cache -->|3a Hit| App
Cache -.->|3b Miss| DB[(Database)]
DB -->|4 Query database| App
App -.->|5 Backfill cache| Cache
App -->|6 Return result| Client
```

Here's roughly what the read/write interaction looks like for a hit and a miss:

```json
{
"operation": "GET",
"key": "product:8823:stock",
"hit": true,
"value": "128",
"ttl_seconds": 12
}
```

```json
{
"operation": "GET",
"key": "product:9901:stock",
"hit": false,
"fallback": "query_database_then_set",
"new_ttl_seconds": 30
}
```

With this layer in place, the way a team writes code becomes: check the cache first, only query the database on a miss, and remember to write the result back into the cache after querying. As for whether ten servers each need to maintain their own copy of the data — that problem no longer exists, because they're all connected to the same shared cache instance (or cache cluster), and whatever one writes, all of them can read.

---

## 3. Digging into the mechanics

There's more than one caching read/write strategy, and which one to pick depends on the trade-off between "read performance" and "write consistency":

| Strategy | How it works | Trade-offs and use cases |
|---|---|---|
| Cache Aside | On read, check the cache first, and on a miss query the database and backfill; on write, update the database directly and invalidate the corresponding cache key | The most common approach, simple to implement, tolerates brief cache inconsistency |
| Write Through | A write request writes through to both the database and the cache at the same time | Reads always get the latest value, but the write path becomes slower and more complex |
| Write Behind | A write request writes to the cache first, and the cache asynchronously flushes back to the database in batches | Lowest write latency, but a cache outage can lose data — used less often |

Cache space is always limited, so an eviction policy is needed to decide who gets pushed out — the most common is LRU (evict the least recently used item first), typically combined with a per-key TTL for natural expiration; the two are usually used together.

There are three classic pitfalls at this layer that come up constantly in both interviews and practice:

- **Cache penetration**: a large number of requests query a key that doesn't exist at all (say, a malicious scan probing nonexistent product IDs), so the cache never hits and every request hits the database. The fix is to cache an empty/null value for nonexistent results too, or add a Bloom filter in front of the cache to intercept these ahead of time.
- **Cache breakdown**: an extremely high-traffic hot key happens to expire at the exact moment a huge number of concurrent requests punch through to the database all at once. The fix is to set this kind of hot key to never expire and refresh it asynchronously in the background, or use a mutex to ensure only one request at a time goes to the database to rebuild this key.
- **Cache avalanche**: a large batch of keys all expire at the same time, or the cache node itself goes down, causing an instant surge of traffic to slam the database all at once. The fix is to add random jitter to different keys' TTLs to avoid a mass simultaneous expiration, while also making the cache itself a cluster to ensure availability.

Redis and Memcached are the two most common open-source implementations at this layer. Memcached is more purpose-built, doing simple key-value get/set only, multi-threaded, and wins on being lightweight and stable; Redis adds on top of that data structures like lists, sets, sorted sets, and pub/sub, so it can do more — it's also the more mainstream choice today, and the case study below is built precisely on the sorted set data structure.

---

## 4. Case study: Twitter/X's Trending Topics

Twitter (now X) is an internationally known short-form text social media platform, where users post brief text updates (tweets), follow each other, retweet, and comment. The platform's home page has a Trending Topics section that shows, in real time, a ranked list of whatever topics are currently generating the most discussion.

Behind this trending list is an extremely uneven read/write ratio. When breaking news hits, the list's read volume can spike to dozens of times its normal level within minutes, but the list itself doesn't need to be updated as frequently as it's read — most users are seeing the same ranking computed a few seconds earlier. If every refresh of the list required aggregating discussion volume from scratch against the underlying storage, the database would be crushed outright under a traffic surge. A common approach for this kind of platform is to cache the entire list as an in-memory data structure, using Redis's sorted set to store it — each topic name maps to a score (discussion intensity) — with both ranking queries and score updates happening entirely in memory:

```mermaid
flowchart TB
subgraph Write path
Stream[Real-time tweet stream] --> Agg[Trend aggregation service]
Agg -->| Update scores| Cache[(Redis sorted set<br/>Trending Topics)]
end
subgraph Read path
User[User app] --> API[API gateway]
API --> Trends[Trends service]
Trends -->| Read leaderboard| Cache
Trends -.->| Fall back to source in rare cases| Store[(Persistent event store)]
end
```

In this diagram, the trend aggregation service is upstream of the cache, continuously writing the latest scores into Redis; the Trends service is downstream of the cache — almost every read request hits Redis directly, and only in an extreme case like a total cache failure does it fall back to the much slower persistent storage. This design delivers direct value:

- The trending list users see when they refresh the page is served almost entirely by this in-memory cache layer, keeping the database firmly shielded and unable to be overwhelmed by a traffic surge from breaking news.
- Ranking queries — a "get the Top N" operation — are natively supported by a sorted set, orders of magnitude faster than doing sort-and-aggregate in a relational database.
- Read and write responsibilities are separated: the aggregation service updates scores at its own pace, and read requests are completely unaffected by how long the aggregation computation takes.

This is exactly where an in-memory cache delivers its most characteristic value in real high-concurrency scenarios: trading a delay of a few seconds that can be tolerated for an order-of-magnitude improvement in throughput.
