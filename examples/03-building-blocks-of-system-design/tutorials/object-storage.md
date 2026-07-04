# Object Storage: Storing Files as Independent Objects

## 1. Starting From a Scenario

Imagine you're building a social app that lets users upload photos. In the early days, user volume is small — only a few thousand new photos a day. To keep things simple, the team stores each photo's binary content directly in a BLOB column in a relational database, in the same table as user info and photo descriptions — one query pulls back both the photo and its metadata together, and development feels smooth.

Six months later, user volume grows tenfold, and new photos climb to hundreds of thousands a day — the database starts to buckle. The team realizes large files don't belong in a database, so they switch to writing images directly to the local disk of an application server (or attaching a dedicated block storage volume to that machine), keeping only a file path in the database. Not long down this path, new problems surface:

- **The same old problem of shoving large files into a database**: BLOB columns balloon the database's file size fast, slowing down backups, primary-replica replication, and index rebuilds. Transaction logs also have to fully record every change to a large file — the logging overhead of updating one image is nowhere near the same order of magnitude as editing one line of text.
- **Files scattered across a single machine's disk**: this works fine when there's only one server, but once the business scales horizontally to a second, third instance to share traffic, images end up scattered across different machines' local disks. Which machine a given photo actually lives on can only be guessed at via rules encoded into the path — there's no unified read entry point across machines, and adding a new machine also raises the question of which machine new photos should be written to.
- **Single-point-of-failure risk**: whether it's the machine hosting the database or some application server, if its disk fails, the photos stored on it are permanently gone. The team has to write its own scripts for cross-machine replication and backup, and that operational cost grows linearly with the number of photos.

At bottom, large files like images and videos have no real need for structured queries — what users want was never "filter by some field inside the image," but "give me an address, and let me store or retrieve the whole thing." But neither a relational database nor an ordinary server disk was designed for this kind of massive-volume, large-chunk, simple-access-pattern data — forcing it in just drags down the capabilities each was actually good at.

---

## 2. How It Solves the Problem

Object storage's approach is to treat every file as an independent "object," indifferent to whether it holds an image, a video, or a zip archive — all it needs is a globally unique key to identify it, plus some optional metadata (content type, custom tags). It doesn't provide a real directory tree like a file system — slashes in the key just make it look like a path visually; underneath, the entire storage space is really one giant flat key-value table. Reading and writing an object is no longer "open a file descriptor and modify content at a byte offset" — it's a handful of simple HTTP-style verbs: upload the whole object (PUT), fetch the whole object (GET), delete it (DELETE).

```mermaid
flowchart LR
Client[Client] -->|1 upload photo| App[Upload Service]
App -->|2 PUT, generate unique key| Store[(Object Storage Bucket)]
Store -->|3 return ETag and version ID| App
App -->|4 save key to metadata DB| DB[(Metadata DB)]
App -->|5 return access URL| Client
Reader[Another Client] -->|6 GET by key| Store
Store -->|7 return file stream directly| Reader
```

On upload, the client hands the file to the application service, which generates a unique key (usually a path-like string built from business rules, say segmented by date and user ID), stores the whole file with a PUT request into object storage, and on success gets back an ETag (a checksum of the content) and a version ID, then saves this key into its own metadata database so it can be looked up later by business criteria. On read, as long as you know the key, any client can send a GET request directly to object storage and pull the whole object back, with no need to pass through the application server at all:

```json
{
"operation": "PUT",
"bucket": "user-uploads",
"key": "photos/2026/07/03/8f2a91c4.jpg",
"content_type": "image/jpeg",
"size_bytes": 2485760,
"response": {
"status": 200,
"etag": "9bb58f26192e4ba00f01e2e7b136bbd8",
"version_id": "3sL4kqtJlcpXroDTDmJrmSpXd3dIbrHY"
}
}
```

```json
{
"operation": "GET",
"bucket": "user-uploads",
"key": "photos/2026/07/03/does-not-exist.jpg",
"response": {
"status": 404,
"error": "NoSuchKey",
"message": "The specified key does not exist in this bucket"
}
}
```

With this layer in place, the application service no longer needs to worry about which machine's disk a file should be written to, or write its own cross-machine sync scripts. Storage, scaling, and redundancy for large files like images are entirely handed off to object storage to manage — the application service just needs to keep a key, and can ask object storage for anything else it needs based on that key.

---

## 3. Digging Into the Mechanics

Object storage's read/write model looks simple, but it has a few characteristics that differ from structured storage — understanding them is the key to understanding its tradeoffs:

- **Consistency model**: many early object storage systems (including early S3) were eventually consistent across regions — shortly after a write, a read from another replica might return an old version or nothing at all, which is a trap for a "display immediately after upload" scenario. Mainstream managed object storage today has moved to strong consistency, where a write is immediately readable, but self-hosted solutions don't necessarily guarantee this — confirm it explicitly when choosing a solution.
- **Durability and availability are two different things**: object storage often advertises "11 nines" of data durability, meaning the probability of an object being lost is extremely low — achieved by automatically replicating or erasure-coding each object and spreading copies across multiple availability zones. This is a separate metric from "can it be accessed right now" (availability) — extremely high durability doesn't mean a given request won't briefly fail due to a network blip or node maintenance.
- **No real directories, and renaming is expensive**: the slashes in a key only look like a path visually — object storage doesn't actually maintain a directory tree underneath. "Renaming a folder" for a batch of objects really means copying each object under a new key and deleting the old one. As object count grows, this operation's time and cost can far exceed expectations — don't apply file-system intuitions here.
- **Large files need multipart upload**: objects above a certain size (commonly tens to hundreds of MB) get split by the client into multiple parts uploaded in parallel, supporting resumable uploads — if one part fails, only that part needs to be retransmitted, not the whole file.
- **Presigned URLs offload server pressure**: an application service can generate a temporary, signed, time-limited URL that lets a client upload or download directly against object storage — the actual file traffic never passes through the application server at all. The server's only job is issuing that authorization, dramatically cutting its own bandwidth load.

Object storage, block storage, and file storage are all called "storage," but they differ significantly in access method and use case — this is where selection most often gets confused:

| Storage type | Access method | Typical use case | Limitation |
|---|---|---|---|
| Object storage | Store/retrieve whole objects by key over an HTTP API, no real directory tree | Images, video, backups, log archives, static assets | Doesn't support random byte-level modification — changing content means a full replace |
| Block storage | Mounted as a raw disk, supports random read/write at the OS level | Database files, system disks, scenarios needing low-latency random I/O | Generally can only be attached to a single machine, scaling requires manually resizing the volume |
| File storage | Standard file-system interface, multiple machines can mount and read/write concurrently | Shared upload directories across instances, shared config, log aggregation | Throughput and total capacity scale worse than object storage |

Beyond this distinction in choosing a solution, using object storage in practice comes with a few common pitfalls:

- **Huge numbers of small files hurt performance**: if a use case produces a massive number of very small objects (say, a few KB each for thumbnails), the fixed overhead of every request (establishing a connection, authentication, metadata lookup) becomes a much larger share of the total, and List operations get slower too. The common fix is to bundle small files together into a larger archive object, or switch to a storage type better suited to frequent small-file reads and writes.
- **Not tiering hot and cold data inflates cost**: most object storage supports tiering data by access frequency — frequently accessed data stays in a standard tier, while data untouched for months automatically moves down to a cheaper, slightly-slower-to-retrieve cold or archive tier (like S3 Glacier). Without lifecycle rules, all data sits forever in the most expensive tier, and the bill stays inflated indefinitely.
- **Overlooking request-count and cross-region transfer fees**: object storage billing isn't just based on storage capacity — every PUT, GET, and List request, and every byte transferred out of its region, is billed separately. In scenarios with frequent small requests or cross-region reads, this portion of the bill can easily exceed the storage cost itself and is easy to underestimate.

---

## 4. Case Study: Pinterest

Pinterest is a well-known North American platform for image discovery and saving inspiration — users browse images (called Pins) and save the ones they like into their own organized boards for later reference, whether for shopping, home decor, or outfit ideas. The core asset of this product is the image itself — the number of photos uploaded and saved daily is astronomical, and a single image often needs to be generated in several different sizes to serve different surfaces: the home feed, the detail page, thumbnails, and so on.

Pinterest has publicly shared for years that its infrastructure runs on AWS, using object storage like S3 to hold massive volumes of original and derived images, with an image-processing pipeline in front generating thumbnails of various sizes, and a CDN ultimately serving accelerated access to users:

```mermaid
flowchart TB
subgraph write["Write Path"]
User[User Uploads or Saves an Image] --> PinService[Pin Service]
PinService -->|1 write original| S3Origin[(Object Storage: Originals Bucket)]
S3Origin -->|2 trigger processing event| Resizer[Image Processing Pipeline]
Resizer -->|3 generate multiple sizes| S3Thumb[(Object Storage: Thumbnails Bucket)]
PinService -->|4 record Pin metadata| MetaDB[(Pin Metadata DB)]
end
subgraph read["Read Path"]
Browser[User Browses Feed] --> CDN[CDN Edge Node]
CDN -.->|origin fetch on miss| S3Thumb
end
```

In this diagram, the Pin service and image-processing pipeline are the upstream writers to object storage: a user's upload or save action first writes the original image into object storage, and that write event triggers the image-processing pipeline to asynchronously generate feed thumbnails, detail-page full-size images, and other formats, each written back to object storage as its own independent object. The CDN and end-user browser are the downstream readers — the vast majority of requests are served directly from the CDN edge node's thumbnail cache, and object storage is only hit on a cache miss. This architecture delivers direct value:

- **Removing the scale ceiling**: the total number of images on Pinterest has long since reached the tens of billions, with each image also needing multiple derived sizes. Object storage's key-based access and near-limitless scaling fit this volume precisely — the team doesn't need to worry about a physical ceiling on storage capacity.
- **Decoupling writes from processing**: the image-processing pipeline only needs to listen for write events from object storage to trigger, fully decoupled from the Pin service's core upload logic. Adding a new thumbnail format just means adding a generation step to the processing pipeline, with no changes needed to the main upload flow.
- **Cost stays controllable**: how often an image gets viewed decays quickly over time — a photo saved years ago is accessed far less often than something uploaded recently. Moving that older data down to a cheaper storage tier significantly reduces overall storage cost without affecting user experience.
- **Pairing with a CDN to absorb most read traffic**: nearly all the high-frequency read requests that actually face users are absorbed by CDN edge nodes, and object storage only handles origin-fetch requests when the CDN misses — the share of requests hitting object storage directly is kept very low, keeping origin-side load manageable.

This is exactly the value object storage delivers at its most typical in a real massive-image-scale scenario: it frees large files with a huge volume and a simple access pattern from relational databases and single-machine disks, and hands them off to a storage layer purpose-built for exactly this shape of data.
