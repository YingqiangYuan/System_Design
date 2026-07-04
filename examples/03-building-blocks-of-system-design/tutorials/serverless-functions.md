# Serverless Functions: Letting Code Exist Only at the Moment an Event Happens

## 1. Starting With a Scenario

Imagine you're building an e-commerce platform, and sellers upload product photos through a back-office tool. The front end needs several sizes of every image: a small thumbnail for the listing grid, a large image for the product detail page, and an even smaller thumbnail for the shopping cart. Every time a seller uploads an original photo, the backend needs to generate all of these sizes immediately.

The problem is that these upload requests arrive in wildly uneven bursts. On a normal day it might be a few dozen uploads an hour, but the night before a big promotion, hundreds or thousands of sellers upload new product photos all at once, and processing volume spikes dozens of times over — then drops right back to zero.

Before adopting a dedicated event-driven compute solution, teams typically fall back on a few options, none of which pencil out:

- **Keep a dedicated server running around the clock for image processing.** To survive the nightly upload spike, this server has to be provisioned for peak CPU and memory, but it sits idle most of the day, racking up an hourly bill for capacity nobody's using.
- **Do image compression and resizing synchronously, right in the same request path as the upload.** Now the seller has to wait for image processing to finish before seeing a success message. When processing is slow, the request itself risks timing out, and it ties up resources that should be serving other users' requests.
- **Build your own task queue plus a fleet of worker processes to handle it asynchronously.** This does decouple the processing logic from the main flow, but now you have to stand up the queue yourself, deploy and patch the workers yourself, and write your own scaling policy. The operational burden doesn't go away — it just changes shape, from "synchronous blocking" to "maintaining your own small distributed system."

At the core, this kind of workload has one thing in common: the events that trigger it are sparse, uneven, and unpredictable, but each individual unit of work is short and well-defined. Keeping a full fleet of standing compute on call for events like this is wasted capacity most of the time.

---

## 2. How It Solves the Problem

The idea behind serverless functions is to remove the concept of "a server" from your list of concerns entirely. You no longer deploy and maintain a long-running process — you just upload a piece of function code and tell the platform: when this kind of event happens, run this code. Which machine or container it runs on, when the platform spins up an execution environment, and when it tears that environment back down afterward — all of that is the platform's decision, not yours.

Mentally, your relationship with the system becomes: register a function, wire it to an event source that triggers it, and the function code itself only cares about processing the event data it's handed — once it's done, it's done. It shouldn't assume it will keep running afterward. The request flow looks roughly like this:

```mermaid
flowchart LR
Upload[Seller uploads original photo] -->|1 write| Storage[(Object Storage)]
Storage -->|2 trigger event| Platform{Serverless Platform}
Platform -->|3a warm instance available| Warm[Reuse execution environment]
Platform -.->|3b no warm instance| Cold[Provision new environment, cold start]
Warm --> Run[Execute function code]
Cold --> Run
Run -->|4 generate multiple sizes| Result[(Write back to object storage)]
Run -.->|5 after a period of inactivity| Reclaim[Reclaim execution environment]
```

For a single triggered event, the invocation input and execution result look roughly like this — one for a cold start, one where a warm function instance is already available:

```json
{
"event_source": "object_storage",
"event_type": "ObjectCreated",
"bucket": "product-photos-raw",
"key": "sellers/4471/photo-09.jpg",
"size_bytes": 3820441,
"invocation_type": "cold_start"
}
```

```json
{
"function": "generate-thumbnails",
"status": "succeeded",
"invocation_type": "warm_start",
"duration_ms": 96,
"billed_duration_ms": 100,
"memory_used_mb": 128,
"outputs": [
"sellers/4471/thumb-150x150.jpg",
"sellers/4471/thumb-600x600.jpg",
"sellers/4471/thumb-1200x1200.jpg"
]
}
```

With this layer in place, the team's response to traffic fluctuation becomes simple: whether tonight brings ten photos or ten thousand, the functions scale out concurrently to match the event volume and scale back down the moment they're no longer needed. The bill only reflects actual invocations and runtime — no more guessing at peak load ahead of time or provisioning a whole standing server for it.

---

## 3. Under the Hood

Serverless functions support more than one invocation model, and which one you pick depends on whether the caller needs the result immediately:

| Invocation model | How it works | Trade-offs and fit |
|---|---|---|
| Synchronous (request-response) | The caller sends a request and blocks until the function finishes, getting the return value directly | Good for lightweight APIs that need an immediate result; the caller absorbs the full latency of the function's execution, including any cold start |
| Asynchronous (event-driven) | The event source drops the event into the platform's internal queue first; the function processes it asynchronously, and the caller doesn't wait for a result | Good for background tasks like image processing or sending notifications; the platform typically retries failed invocations automatically |
| Streaming or polling invocation | The platform continuously pulls batches of records from a data stream, triggering an invocation once a batch fills up or a timeout is hit | Good for handling continuously-produced data streams; a single invocation processes a batch of records rather than one at a time, giving higher throughput |

Beyond picking the right invocation model, there are a few pitfalls in this layer that come up constantly in interviews and in production:

- **Cold start latency**: after a period without invocations, the previously allocated execution environment gets reclaimed, so the next request forces the platform to spin up a brand-new environment — a process that can take anywhere from a few hundred milliseconds to a few seconds. The fix is to enable provisioned concurrency so the platform keeps a pool of warm instances ready ahead of time, or to choose a faster-starting runtime and trim your dependency footprint to shrink the cold start itself.
- **Execution time has a hard ceiling**: functions can't run indefinitely like a standing process — there's usually a cap of a few minutes, which makes them a poor fit for long-running batch jobs. The fix is to break a long task into a chain of shorter functions stitched together with an orchestration service, or to simply move that kind of workload back onto container orchestration or a standing service.
- **Function instances are inherently stateless**: every invocation might land in a brand-new execution environment, so you can't maintain a stable database connection pool the way a standing service would. A sudden burst of concurrent invocations can open hundreds or thousands of database connections at once, blowing through the database's connection limit. The fix is to put a connection proxy between the functions and the database, collapsing a flood of short-lived connections into a small number of long-lived ones the backend can actually handle.
- **Surprisingly more expensive under high, steady load**: billing by invocation count and runtime is a great deal when call volume is low and bursty, but if a function runs at consistently high frequency year-round, the accumulated bill can end up costing more than a standing, hourly-billed server. The fix is to run a separate cost analysis for stable, high-throughput workloads, and switch back to containers or a standing service once invocation frequency crosses a certain threshold.

The pioneer of this category is AWS Lambda, which was the first to popularize the event-driven, pay-per-invocation model; GCP Cloud Functions and Azure Functions followed with equivalent implementations of the same idea. If you don't want to be locked into a single cloud vendor, open-source options like Knative and OpenFaaS let you run the same model on your own Kubernetes cluster, trading greater autonomy for taking on the underlying operations yourself.

---

## 4. Case Study: Zillow

Zillow is a well-known North American real estate listing platform, where sellers and agents post homes for sale, fill in details like price, address, and floor plan, and upload listing photos, while buyers use it to search, browse, and compare properties.

Listing photos are some of the most central content on the platform, and the same original photo needs different sizes across different pages: a small thumbnail in search results, a large image on the listing detail page, and yet another, even smaller size for the map's hover card. Agents uploading photos is an extremely uneven process over time — right before the weekend house-hunting rush, or during a period when a batch of new listings goes live, upload volume can spike sharply in a short window. An event-triggered thumbnail generation pipeline looks roughly like this:

```mermaid
flowchart TB
Agent[Agent/Seller] -->|1 upload original listing photo| API[Upload Service]
API -->|2 write original| Raw[(Object Storage: raw bucket)]
Raw -->|3 ObjectCreated event| Lambda[Serverless Function<br/> generates multiple thumbnail sizes]
Lambda -->|4 write back multiple sizes| Thumb[(Object Storage: thumbnail bucket)]
Lambda -.->| after retries are exhausted| DLQ[(Dead-letter queue, manual intervention)]
Thumb --> CDN[CDN Edge Nodes]
CDN --> Buyer[Buyer's browser/app]
```

In this diagram, the upload service is upstream of the function — it's only responsible for writing the agent's uploaded original photo into object storage, and that write is itself the event that triggers the function. The upload service doesn't need to wait for thumbnail generation to finish before telling the agent the upload succeeded. The CDN and the buyer's client are downstream, reading whichever set of thumbnail sizes the function wrote back after processing. The value this design delivers is direct:

- **Elastic scaling**: listing photo upload volume swings dramatically over time, and functions scale out concurrent instances automatically to match event volume, without needing to permanently reserve a peak-sized fleet of servers just to handle the spikes.
- **Cost**: for most of the day, almost no new photos are being uploaded, and during that time no functions are running and no charges accrue — the bill tracks actual processing volume.
- **Decoupling and user experience**: the upload flow and the thumbnail generation logic are fully separated, so the response time an agent experiences when uploading a photo is never dragged down by downstream image processing time. A failure in image processing doesn't affect an upload that already completed — at worst the thumbnail shows up a little later, and it can still land in a dead-letter queue for retries and manual intervention.

This is serverless functions' most representative value in real-world scenarios: freeing an event-driven, short-lived, highly bursty task from needing a whole fleet of standing compute — letting it exist only at the moment the event actually happens, and disappear the instant it's done.
