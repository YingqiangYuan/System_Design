# Building Blocks of System Design: A Categorized Checklist of Common Components

> This is the third article in the "Learn System Design" series. By the end of article 02, you had a logical data model in hand, but it was still floating in the air, with no answer for which storage each piece of data should land in, or which kind of component should carry each action. This article is that landing map: it sorts the commonly used "building blocks" of system design by responsibility, and for each category gives representative open-source software along with the matching AWS managed service.

---

## 1. Overview

Starting from this article, whenever a specific product comes up, we'll consistently frame it as "AWS plus mainstream open source" (the convention set in article 01). The reasoning is that AWS's ecosystem has the broadest coverage, while mainstream open source keeps the knowledge from being locked to any one cloud. If your company uses GCP, Azure, or runs its own data center, nearly every component maps over one-to-one.

This article does two things. First, it **categorizes** building blocks: the components that keep showing up across systems really only fall into about a dozen categories (compute, relational databases, caching, messaging, storage, search, network entry points, and so on), and we build out that categorical skeleton first. Second, it **fills in representative products** for each category: a handful of notable open-source options in each slot, along with the matching AWS managed service.

This is also the article in the series that **formally answers "which component should data and responsibilities land in."** You come into this article carrying the logical model from article 02: should entities like User, Order, and Follow relationships go into a relational database or a key-value store? Should a high-frequency read like a like count get a cache in front of it? Which kind of messaging component should the async notification after checkout go through? By the end of this article, you'll be able to find the right building block for every piece of your model.

One thing needs to be said up front, or the long list of product names below will be intimidating: **you don't need to be familiar with every single piece of software.** This article touches on 30-plus components and mentions over a hundred product names, and no one expects you to have used all of them. The real skill isn't memorizing what every piece of software is; it's having a structured method for stringing these modules into a network using architecture diagrams and knowledge graphs. Even for a product you've never used, you should be able to quickly locate and understand it based on its position in the architecture. With this method, you can work through the entire map in about a week. That method itself isn't unpacked in this article; this article's job is just to lay the map out in front of you.

How to read this article: starting from section 3, every H2 is **one category** of building block, and every H3 under it is a representative product (or a group of interchangeable products) within that category. Products that are nearly functionally equivalent and interchangeable, like Kafka and Pulsar, are covered together under the same H3. The same product will sometimes **appear repeatedly across multiple categories** (Redis, for instance, is both a cache and a distributed lock), and that's expected, not redundant.

---

## 2. How to Categorize a Component

Categorizing a component isn't about what it's called; it's about asking: **where does it sit in the architecture, and what category of problem does it solve.** They're all "storing data," but a relational database solves "structured data that needs transactions and joins," object storage solves "large files, retrieved whole by key," and a cache solves "high-frequency reads that can tolerate occasional staleness." Identify the problem first, then identify the product.

Following this logic, building blocks roughly break down into these categories: **compute** (where the code runs), **relational databases** (structured data plus transactions), **NoSQL storage** (key-value, wide-column, document, graph, non-relational models), **caching** (a fast in-memory layer in front of slower storage), **storage forms** (object, block, and file, three kinds), **messaging and streaming** (async decoupling and event pipelines), **search and analytics** (full-text search, large-scale aggregation, vector search), **networking and traffic entry points** (load balancers, CDN, gateways, DNS), **coordination, configuration, and secrets** (distributed locks, service discovery, config centers, credential management), and **observability** (metrics, logs, tracing).

Two things to keep in mind. First, **products within the same slot are interchangeable**; PostgreSQL and MySQL compete for the same slot, and when making a choice, you just pick one per slot rather than adopting all of them. Second, **a single product can wear multiple hats**: Redis is a cache, but it can also serve as a lightweight pub/sub for messaging, and as a distributed lock, so it shows up in more than one category. Don't get stuck on "which category does it really belong to"; use it for whatever problem you're solving right now.

There's also the layer of **self-hosted open source versus cloud-managed**. Most slots have two forms: an "open-source software you operate yourself" and "a service AWS operates for you." The former is flexible, portable, and saves on licensing costs, but you carry the operational burden; the latter is low-maintenance and scales elastically, but costs more and comes with some lock-in. For every product below, I'll flag both forms side by side.

---

## 3. Compute and Runtime

The compute category answers "what exactly does your code run on." From raw virtual machines, to container orchestration, to managed platforms, to serverless where you don't even manage a server, the abstraction level rises and the operational burden on you keeps shrinking.

### Virtual Machines and Bare Compute

**What it is.** A virtual server you can install any OS and deploy any program on, the most primitive and flexible form of compute. You get a "bare machine," and the OS, runtime, and process management are entirely yours to handle.

**What problem it solves.** When a program has unusual dependencies, needs to run persistently long-term, or needs full control over its environment, a VM is the universal fallback, capable of running almost anything. The cost is that you handle ops, scaling, and patching yourself.

**Competitors and related tools.** On AWS this is EC2; other clouds have GCP Compute Engine and Azure VM. For self-hosted open source, you can build virtualization with KVM or Proxmox. One layer below is bare metal (AWS Bare Metal); one layer above is containers, covered next.

**Further reading.** [Virtual Machines and Bare Compute Tutorial](tutorials/vm-bare-compute.md).

### Container Orchestration

**What it is.** Packaging applications into containers, then having an orchestration system uniformly schedule, scale, and self-heal them. Kubernetes (K8s) is the de facto standard at this layer, deciding which container runs on which machine and automatically restarting it if it dies.

**What problem it solves.** When you have dozens or hundreds of services to deploy, need rolling upgrades, and need to auto-scale with load, managing VMs by hand collapses. Container orchestration abstracts "a pile of machines" into "a single resource pool"; you just declare the state you want, and it works to approximate it.

**Competitors and related tools.** Open source is Kubernetes, which has essentially taken over the space; earlier options like Docker Swarm and Mesos have faded. AWS managed forms include EKS (managed K8s) and ECS (AWS's own orchestrator), plus Fargate for running containers without managing servers at all.

**Further reading.** [Container Orchestration Tutorial](tutorials/container-orchestration.md).

### Platform as a Service (PaaS)

**What it is.** You just push your code up, and the platform automatically sets up the runtime environment, deployment, scaling, and domain binding, a tier of managed hosting between "manage your own containers" and "pure functions."

**What problem it solves.** Good fit for small teams and standard web applications that want to launch quickly without touching K8s or low-level ops. You trade away some flexibility for an extremely low barrier to entry.

**Competitors and related tools.** AWS has Elastic Beanstalk, App Runner, and Amplify (leaning full-stack frontend). Independent platforms include Heroku, Render, Fly.io, and Vercel. One tier down, with more flexibility, is container orchestration; one tier up, with even less to manage, is serverless.

**Further reading.** [Platform as a Service Tutorial](tutorials/paas.md).

### Serverless Functions

**What it is.** You just upload a piece of function code, without managing servers or containers at all; the platform spins it up only when there's a request and reclaims it when done, billing by invocation count and execution time.

**What problem it solves.** Good fit for event-driven workloads and bursty traffic where you don't want to pay for idle capacity, like triggering image compression after an upload, scheduled jobs, or lightweight APIs. The downside is cold-start latency and a cap on execution duration per invocation.

**Competitors and related tools.** AWS is Lambda, the pioneer of this category; other clouds have GCP Cloud Functions and Azure Functions. For self-hosted open source, you can use Knative or OpenFaaS, built on top of your own K8s cluster.

**Further reading.** [Serverless Functions Tutorial](tutorials/serverless-functions.md).

---

## 4. Relational Databases

Relational databases are the default primary storage for the vast majority of systems. Data has a clear table structure, rows connect to each other through foreign keys, and transaction guarantees are built in. Most of the entities and relationships you drew in article 02 end up landing here.

### Relational Database

**What it is.** A database that organizes structured data using tables, rows, columns, and foreign keys, supporting SQL queries, multi-table joins, and ACID transactions. PostgreSQL and MySQL are the two leading open-source options, functionally close to equivalent, and you can pick either based on team preference.

**What problem it solves.** When the data structure is clear, the relationships between entities are well defined, and you need strong consistency and transactions (transfers, order placement, inventory deduction), a relational database is the first choice. Models like User, Order, and OrderItem from article 02 naturally fit here.

**Competitors and related tools.** Open source is PostgreSQL and MySQL (and its fork, MariaDB). AWS managed options are RDS (managed hosting for these engines) and Aurora (AWS's own cloud-native, MySQL- and PostgreSQL-compatible engine).

**Further reading.** [Relational Database Tutorial](tutorials/relational-database.md).

### Distributed SQL and NewSQL

**What it is.** A database that keeps SQL and transaction semantics on the outside, while automatically sharding data across multiple nodes on the inside for horizontal scaling, aiming for "the convenience of a relational database" and "the scalability of NoSQL" at once.

**What problem it solves.** When a single-node relational database hits its ceiling on writes and capacity, but you're unwilling to give up transactions and SQL, this is what carries you to massive scale, typical for globally active, high-concurrency transactional systems. The cost is higher latency and more operational complexity.

**Competitors and related tools.** Open source is CockroachDB, TiDB, and Vitess (a MySQL sharding middleware). In the cloud there's Google Spanner and AWS Aurora Limitless. The traditional approach is manual sharding on top of a relational database.

**Further reading.** [Distributed SQL and NewSQL Tutorial](tutorials/distributed-sql-newsql.md).

### Time-Series Database

**What it is.** Purpose-built for "timestamped, append-only" data (monitoring metrics, sensor readings, market prices), optimized for high-throughput time-based writes and range aggregations, with automatic downsampling and expiration.

**What problem it solves.** Monitoring, IoT, and financial market data scenarios with huge volumes and predominantly time-based queries; storing this in a regular relational database gets slow and bloated, while a time-series database is purpose-built for this access pattern.

**Competitors and related tools.** Open source is InfluxDB, TimescaleDB (built on PostgreSQL), and Prometheus's storage layer. AWS is Timestream. This category closely relates to metrics monitoring in the observability section below.

**Further reading.** [Time-Series Database Tutorial](tutorials/time-series-database.md).

---

## 5. NoSQL Storage

When a relational database's table structure and single-node capacity become bottlenecks, or when the data itself isn't naturally tabular, NoSQL steps in. It trades away some consistency and join capability for horizontal scalability and a flexible data model. It splits into four data models: key-value, wide-column, document, and graph.

### Key-Value Store

**What it is.** The simplest data model: one key maps to one value, accessed only by key with no complex queries, which is what enables extremely high throughput and effortless horizontal scaling.

**What problem it solves.** High-frequency "fetch a value by key" scenarios like user sessions, shopping carts, config, and counters; a key-value store is both fast and can scale out indefinitely. Weak query capability is the trade-off.

**Competitors and related tools.** AWS is DynamoDB (fully managed, extremely elastic). Open source has Riak, and Redis is also commonly used as a key-value store. Wide-column and document databases are fundamentally key-value stores with richer structure layered on top.

**Further reading.** [Key-Value Store Tutorial](tutorials/key-value-store.md).

### Wide-Column Store

**What it is.** Data organized by "row key plus column family," where a single row can hold a massive, sparse set of columns, designed for extremely high write throughput and horizontal scaling. Cassandra is the open-source flagship.

**What problem it solves.** Massive-scale scenarios like timelines, message logs, and like-activity streams, "write extremely heavily, read by row-key range." A wide-column store can hold up far better than a relational database, and it fits write-heavy, read-light workloads with a relatively fixed schema.

**Competitors and related tools.** Open source is Cassandra and HBase. AWS is Keyspaces (managed Cassandra), and Google has Bigtable. The line between this and key-value stores isn't rigid; many systems lump the two into one category.

**Further reading.** [Wide-Column Store Tutorial](tutorials/wide-column-store.md).

### Document Database

**What it is.** Stores data as JSON documents, with nested fields and arrays allowed within a single document, and no need to define a strict table schema up front. MongoDB is the open-source flagship.

**What problem it solves.** When the data structure varies a lot, records don't share identical fields, and you'd rather "fetch a whole object at once" than join across multiple tables, a document database is a natural fit, for things like product details, content management, and user profiles.

**Competitors and related tools.** Open source is MongoDB, plus Couchbase. AWS managed is DocumentDB (MongoDB-compatible interface). Many relational databases (PostgreSQL's JSONB) also have built-in document capabilities, so simple scenarios may not need a dedicated document database.

**Further reading.** [Document Database Tutorial](tutorials/document-database.md).

### Graph Database

**What it is.** Stores data as "nodes plus edges," optimized directly for traversing relationships, so queries like "friends of friends" or "is there a path between these two points" don't require layers of joins. Neo4j is the open-source flagship.

**What problem it solves.** Scenarios like social relationships, recommendations, fraud detection, and knowledge graphs, where the relationship itself is the star of the show; a relational database forces painful multi-level joins, while a graph database handles it naturally. Think back to the follow relationship in article 02.

**Competitors and related tools.** Open source is Neo4j, JanusGraph, and NebulaGraph. AWS is Neptune. Often the relationships aren't that complex, and a relational database with a join table is enough; you don't always need a dedicated graph database.

**Further reading.** [Graph Database Tutorial](tutorials/graph-database.md).

---

## 6. Caching

Caching is a fast in-memory layer sitting in front of slower storage, keeping high-frequency read data in memory and trading a small risk of "possibly reading a stale value" for an order-of-magnitude improvement in latency and throughput. It splits into three tiers by deployment location: distributed, in-process, and edge.

### Distributed In-Memory Cache

**What it is.** An independently deployed, in-memory key-value layer shared across multiple application instances. Redis is feature-rich (lists, sets, sorted sets, pub/sub, Lua scripting), while Memcached is more minimal and lightweight; these are the two leading open-source options.

**What problem it solves.** Sitting in front of a database to absorb high-frequency reads (popular products, sessions, counters, leaderboards), turning millisecond-level database queries into microsecond-level memory hits. Multiple instances share the same cache, avoiding each keeping its own separate copy.

**Competitors and related tools.** Open source is Redis and Memcached. AWS is ElastiCache and MemoryDB (a Redis-compatible option with persistence). Redis can also do distributed locks and lightweight messaging, so it reappears in the coordination and messaging sections.

**Further reading.** [Distributed In-Memory Cache Tutorial](tutorials/in-memory-cache.md).

### Local In-Process Cache

**What it is.** A cache that lives directly in the application process's memory, with zero network overhead on read, at nanosecond speed, but each instance keeps its own separate copy, limited by that machine's memory.

**What problem it solves.** Small data that's extremely hot, rarely changes, and is needed by every instance (lookup tables, config, feature flags); keeping it in-process is even faster than going through Redis. The cost is potential brief inconsistency across instances.

**Competitors and related tools.** In Java there's Caffeine, Guava Cache, and Ehcache; in Go there's bigcache and ristretto. Often paired with a distributed cache to form a two-tier cache: check locally first, and fall back to Redis on a miss.

**Further reading.** [Local In-Process Cache Tutorial](tutorials/local-in-process-cache.md).

### HTTP and Reverse Proxy Caching

**What it is.** Caching an entire HTTP response at the reverse proxy or gateway layer; a cache hit is returned directly, and the request never reaches the backend at all. Varnish and Nginx's caching module are representative.

**What problem it solves.** For pages and API results where "the same request returns the same content," caching at the entry-point layer blocks a huge amount of redundant computation and backend traffic, the easiest layer of acceleration to add.

**Competitors and related tools.** Open source is Varnish and Nginx cache. A CDN (CloudFront and Cloudflare, covered in the next section) is fundamentally this same idea deployed globally at the edge; all three are different deployment locations for the same concept.

**Further reading.** [HTTP and Reverse Proxy Caching Tutorial](tutorials/http-reverse-proxy-cache.md).

---

## 7. Object, Block, and File Storage

Storage isn't just one shape. Split by access pattern into three categories: object storage retrieves whole files by key, suited to massive numbers of large files; block storage behaves like a raw hard disk, mounted to a single machine; and file storage provides a shared directory, readable and writable from multiple machines at once.

### Object Storage

**What it is.** A storage system that treats each file as an "object," retrieved whole via a unique key, scaling to nearly unlimited capacity and billed by usage. AWS S3 defined this category and is the de facto standard.

**What problem it solves.** Storing images, videos, user uploads, backups, static website assets, and raw data-lake files; anything that's "large, read-only or replaced as a whole, needs to be cheap and durable" belongs here, not stuffed into a database.

**Competitors and related tools.** AWS is S3, whose interface has become an industry standard. Self-hosted open source has MinIO (S3-compatible) and Ceph. Other clouds have GCP Cloud Storage and Azure Blob. Cold data can sink further into the cheaper S3 Glacier.

**Further reading.** [Object Storage Tutorial](tutorials/object-storage.md).

### Block Storage

**What it is.** Provides a mountable raw disk volume that the OS treats as a local hard drive, supporting random read/write with low latency. AWS's EBS is the typical example.

**What problem it solves.** Serving as a high-performance persistent disk for VMs and databases, in scenarios needing frequent random reads/writes and low latency (database files, system disks). Generally a single volume is mounted to only one machine.

**Competitors and related tools.** AWS is EBS (paired with EC2), other clouds have GCP Persistent Disk and Azure Disk. In self-hosted data centers, the equivalent is SAN and iSCSI. The distinction from object storage is "raw disk random read/write" versus "retrieving whole files."

**Further reading.** [Block Storage Tutorial](tutorials/block-storage.md).

### File Storage and Shared File Systems

**What it is.** Provides a standard file system interface (directories, paths), allowing multiple machines to mount and read/write simultaneously. AWS's EFS and FSx are the managed forms.

**What problem it solves.** When multiple instances need to share the same set of files (user upload directories, shared config, content management) and you want a familiar file read/write interface, this fits, positioned between block storage and object storage.

**Competitors and related tools.** AWS is EFS (NFS protocol) and FSx (Windows and Lustre). Self-hosted open source has NFS and GlusterFS/CephFS. If you need massive scale, low cost, and can accept whole-file access, go back to object storage.

**Further reading.** [File Storage and Shared File Systems Tutorial](tutorials/file-storage-shared-filesystem.md).

---

## 8. Messaging and Streaming

When two modules shouldn't wait on each other synchronously, or one event needs to broadcast to multiple downstream consumers, messaging components decouple them. There are three layers here: queues, event streams, and stream processing; the first two handle delivery, the third computes on the stream in real time.

### Message Queue

**What it is.** Producers push messages into a queue, and consumers pull them off at their own pace; the queue handles buffering, retries, and smoothing traffic spikes. RabbitMQ is the classic open-source implementation, strong at flexible routing and task distribution.

**What problem it solves.** Making time-consuming or non-urgent work asynchronous (sending a notification after checkout, generating reports, image processing) so the main flow isn't slowed down, and absorbing traffic spikes. A message is generally removed once consumed.

**Competitors and related tools.** Open source is RabbitMQ and ActiveMQ. AWS managed is SQS (fully managed queue) and SNS (pub/sub for fan-out). If you need "an event consumed repeatedly by multiple parties" rather than "consumed once and gone," look at event streaming below.

**Further reading.** [Message Queue Tutorial](tutorials/message-queue.md).

### Event Streaming

**What it is.** Treats messages as a **durable, replayable log**; multiple consumers each track their own read position and can replay from any point. Kafka is the de facto standard at this layer, designed for extremely high throughput.

**What problem it solves.** Good fit for event-driven architectures, log aggregation, real-time data pipelines, and multiple downstream systems consuming the same event stream. The biggest difference from a queue is that messages aren't deleted after being read; they can be replayed, well suited to "one dataset feeding multiple systems."

**Competitors and related tools.** Open source is Kafka, with functionally comparable alternatives like Pulsar and Redpanda. AWS managed is MSK (managed Kafka) and Kinesis (AWS's own streaming service).

**Further reading.** [Event Streaming Tutorial](tutorials/event-streaming.md).

### Stream Processing

**What it is.** An engine that performs real-time aggregation, filtering, joining, and windowed computation directly on message streams, computing as data arrives rather than batching it up first. Flink is the open-source standard-bearer at this layer.

**What problem it solves.** Real-time dashboards, real-time fraud detection, real-time recommendations, scenarios where "results are needed the moment an event arrives." It's often placed behind Kafka, turning a raw event stream into useful conclusions in real time.

**Competitors and related tools.** Open source is Flink, Spark Streaming, and Kafka Streams. AWS is Kinesis Data Analytics and Managed Flink. Its counterpart is offline batch processing (Spark and EMR, covered in the next section).

**Further reading.** [Stream Processing Tutorial](tutorials/stream-processing.md).

---

## 9. Search and Analytics

A relational database is great at precise lookups by primary key and index, but it struggles once you need "fuzzy full-text search," "aggregation over hundreds of millions of rows," or "similarity-based retrieval." This category specifically fills those gaps.

### Full-Text Search

**What it is.** A search engine that builds an inverted index over text, supporting fuzzy keyword matching, relevance scoring, highlighting, and aggregation. Elasticsearch (and its open-source fork OpenSearch) is the mainstream representative, built on Lucene underneath.

**What problem it solves.** Needs like product search, log search, and in-site document search, "finding by content"; a database's LIKE operator is both slow and weak, while a search engine gets you fast, accurate, and rankable results. Also commonly used for log analysis (the ELK stack).

**Competitors and related tools.** Open source is Elasticsearch and OpenSearch, with lightweight alternatives Meilisearch and Typesense. AWS managed is OpenSearch Service. It's often paired with Logstash and Kibana to form a log analytics suite, connecting to the observability section.

**Further reading.** [Full-Text Search Tutorial](tutorials/full-text-search.md).

### Data Warehouse and OLAP

**What it is.** A columnar database purpose-built for "large-scale aggregation over massive historical data"; scanning a hundred million rows for a group-by still returns in seconds, a different world from a transaction-focused relational database (OLTP).

**What problem it solves.** BI reporting, business analytics, and user behavior analysis, "scan a lot of rows, compute aggregates" queries. Pushing these onto a warehouse keeps them from dragging down the live business database; this is the classic OLTP/OLAP split.

**Competitors and related tools.** AWS is Redshift. Open source and third-party options include ClickHouse (extremely fast columnar database), Snowflake, and Google BigQuery. Upstream, Spark and dbt are commonly used for ETL, cleaning business data before loading it into the warehouse.

**Further reading.** [Data Warehouse and OLAP Tutorial](tutorials/data-warehouse-olap.md).

### Data Lake and Batch Processing

**What it is.** Dumping massive volumes of raw data (logs, tracking events, exports) cheaply into object storage to form a "data lake," then scanning and batch-computing over it on demand with a distributed engine. Spark and Hadoop are the main compute engines.

**What problem it solves.** When data volume is too large and structure too messy to model up front before loading, dump the raw data into the lake first, then run batch jobs with Spark or query files directly with SQL when needed.

**Competitors and related tools.** Open-source compute engines include Spark, Hadoop, and Trino. AWS has EMR (managed Spark and Hadoop), Athena (query S3 directly), and Glue (ETL). The lake's foundation is usually S3 plus a table format like Iceberg, Hudi, or Delta Lake.

**Further reading.** [Data Lake and Batch Processing Tutorial](tutorials/data-lake-batch-processing.md).

### Vector Database

**What it is.** A database that stores high-dimensional vectors and retrieves by "similarity" rather than exact match, the infrastructure behind semantic search and LLM RAG. Given a query vector, it returns the closest matches.

**What problem it solves.** Needs like reverse image search, semantic search, recommendations, and LLM retrieval-augmented generation (RAG), "finding what's similar, not what's equal," powered by approximate nearest-neighbor search.

**Competitors and related tools.** Dedicated options include Milvus, Qdrant, Weaviate, and Pinecone. Many existing systems have also added vector capabilities: PostgreSQL's pgvector, Elasticsearch, Redis, and AWS's OpenSearch and Aurora all support vector search.

**Further reading.** [Vector Database Tutorial](tutorials/vector-database.md).

---

## 10. Networking and Traffic Entry Points

A user's request comes in from the public internet and has to pass through a series of "entry-point facilities" before it reaches your service: first DNS resolution, possibly hitting a CDN, then being distributed by a load balancer, and maybe passing through a gateway for unified auth and rate limiting.

### Load Balancing and Reverse Proxy

**What it is.** Sits in front of a group of backend services, distributing incoming traffic across multiple instances, while also doing health checks, SSL termination, and reverse proxying. Nginx and HAProxy are the leading open-source options.

**What problem it solves.** When a single server can't handle the load, you scale out horizontally, and the load balancer's job is spreading requests evenly and automatically avoiding dead instances; it's foundational infrastructure for horizontal scaling and high availability.

**Competitors and related tools.** Open source is Nginx, HAProxy, and Envoy. AWS managed is ELB, split into ALB (layer 7, HTTP-based routing) and NLB (layer 4, extremely high performance). Envoy is also commonly used as the data plane for a service mesh (Istio).

**Further reading.** [Load Balancing and Reverse Proxy Tutorial](tutorials/load-balancer-reverse-proxy.md).

### Content Delivery Network (CDN)

**What it is.** Caches static content at edge nodes distributed around the world, so users fetch it from somewhere nearby, both fast and blocking a huge amount of traffic from hitting the origin.

**What problem it solves.** Accelerating access to static assets like images, video, JS/CSS, and downloadable packages, reducing latency, easing load on the origin server, and absorbing some DDoS traffic. Nearly every product serving a global audience needs one.

**Competitors and related tools.** AWS is CloudFront. Independent vendors include Cloudflare, Fastly, and Akamai. A CDN is typically paired with object storage: the origin sits in S3, and the CDN distributes from the edge.

**Further reading.** [CDN Tutorial](tutorials/cdn.md).

### API Gateway

**What it is.** The unified entry point for all API requests, centrally handling authentication, rate limiting, routing, protocol translation, and logging, so backend services don't each have to reimplement this cross-cutting logic.

**What problem it solves.** Once you have many microservices, things like auth, rate limiting, and monitoring shouldn't be written separately in every service. A gateway consolidates them at the entry-point layer, leaving backends to focus purely on business logic. Also commonly used to expose a unified API to the outside world.

**Competitors and related tools.** Open source is Kong, APISIX, and Envoy. AWS managed is API Gateway, which pairs with Lambda to quickly build serverless APIs. A gateway's responsibilities overlap with load balancing, but it leans more toward application-layer governance.

**Further reading.** [API Gateway Tutorial](tutorials/api-gateway.md).

### DNS and Domain Resolution

**What it is.** The system that translates domain names into IPs, the first hop of every network request. Beyond basic resolution, modern DNS also does intelligent routing based on geography and health status.

**What problem it solves.** Beyond the most basic "find the server for this domain," it's also used for global traffic scheduling, failover (automatically routing away from a downed region), and traffic switching during blue-green deployments.

**Competitors and related tools.** AWS is Route 53 (with health checks and multiple routing strategies). Self-hosted open source has CoreDNS (K8s's default DNS) and Bind. CoreDNS also handles service discovery in containerized environments.

**Further reading.** [DNS Tutorial](tutorials/dns.md).

---

## 11. Coordination, Configuration, and Secrets

In a distributed system, multiple nodes need to agree on some "global truth": who's the leader, what the configuration is, where services are, what the secrets are. This category of components specifically manages that shared state.

### Distributed Coordination

**What it is.** A low-level coordination service providing distributed locks, leader election, and strongly consistent metadata storage, relying on a consensus protocol (Paxos, Raft) to guarantee every node sees the same truth. ZooKeeper and etcd are representative.

**What problem it solves.** Hard problems like electing a single leader node, grabbing a global lock, and storing cluster metadata. Many higher-level systems (Kafka, K8s) use it internally as their foundation.

**Competitors and related tools.** Open source is ZooKeeper and etcd (K8s's storage foundation). Redis can also do simple distributed locks. There's no single fully equivalent cloud product; the capability is split across the service discovery and config center categories below.

**Further reading.** [Distributed Coordination Tutorial](tutorials/distributed-coordination.md).

### Service Discovery

**What it is.** Maintains a dynamic registry of "which service has which healthy instances, at what address," so services can find each other without hardcoding IPs.

**What problem it solves.** Microservice instances scale, restart, and change IPs frequently; callers can't manually maintain addresses. Service discovery lets instances auto-register on startup and auto-deregister on shutdown, while callers look things up by name.

**Competitors and related tools.** Open source is Consul, etcd, and CoreDNS. AWS is Cloud Map, and ELB target groups can also achieve this. K8s has built-in service discovery based on CoreDNS.

**Further reading.** [Service Discovery Tutorial](tutorials/service-discovery.md).

### Configuration Center

**What it is.** Pulls application configuration out of the code into central management, dynamically pushed out; changing config no longer requires a redeploy, and it can be distributed by environment or gradual rollout.

**What problem it solves.** Parameters that need frequent tweaking, like feature flags, rate-limit thresholds, and database addresses, would otherwise require a redeploy every time they're hardcoded and changed. A configuration center makes them hot-updatable, rollback-able, and auditable.

**Competitors and related tools.** Open source is Apollo, Nacos, and Spring Cloud Config. AWS is AppConfig and Systems Manager Parameter Store. Nacos and Consul double as both configuration and service discovery.

**Further reading.** [Configuration Center Tutorial](tutorials/configuration-center.md).

### Secrets and Credential Management

**What it is.** Centrally and encryptedly stores passwords, API keys, certificates, and database credentials, distributing them by permission and rotating them automatically, keeping secrets from scattering across code and config.

**What problem it solves.** Database passwords and third-party keys are sensitive credentials that shouldn't be written in plaintext into code or config files. Secrets management stores them encrypted in one place, grants fine-grained authorization, rotates them periodically, and is a basic requirement for security compliance.

**Competitors and related tools.** Open source is HashiCorp Vault. AWS is Secrets Manager (credentials, automatic rotation) and KMS (encryption keys). This connects to the security needs of sensitive-data storage discussed in article 02's case one (identity verification).

**Further reading.** [Secrets and Credential Management Tutorial](tutorials/secrets-management.md).

---

## 12. Observability

Once a system is live, when something goes wrong, you need to be able to see what happened. Observability rests on three pillars, one per H3: metrics show trends and trigger alerts, logs let you look up discrete events, and tracing reconstructs the full path of a single request.

### Metrics and Monitoring

**What it is.** Periodically collects numeric metrics (QPS, latency, CPU, error rate), stores them as time series, and pairs them with dashboards and alerting. Prometheus handles collection and storage, and Grafana handles visualization; the golden open-source pair.

**What problem it solves.** Answers "is the system healthy right now, what's the trend, should we be alerting." Plotting key metrics as curves and setting alert thresholds lets you catch anomalies before users start complaining.

**Competitors and related tools.** Open source is Prometheus plus Grafana. AWS managed is CloudWatch (metrics, alerting, and dashboards all in one). Other time-series databases include InfluxDB and VictoriaMetrics.

**Further reading.** [Metrics and Monitoring Tutorial](tutorials/metrics-monitoring.md).

### Logging

**What it is.** Collects discrete events produced throughout a system (requests, errors, state changes) by time, stores them centrally, and supports full-text search. ELK and Loki are the mainstream open-source options.

**What problem it solves.** When something breaks, answers "where, when, and what error was thrown." Consolidating logs scattered across dozens of machines makes fast searching, correlation, and alerting possible, instead of logging into each machine one by one to grep.

**Competitors and related tools.** Open source is ELK (Elasticsearch, Logstash, Kibana) and Loki (lighter weight). AWS is CloudWatch Logs and OpenSearch. This shares the Elasticsearch foundation with the full-text search section.

**Further reading.** [Logging Tutorial](tutorials/logging.md).

### Distributed Tracing

**What it is.** Tags a single request with the same correlation ID as it flows across multiple services, stringing together the full call chain to reconstruct which services it passed through and how long each hop took.

**What problem it solves.** In microservices, a slow request or error might span five or six services. Tracing tells you exactly which hop it got stuck on; without it, diagnosing cross-service performance and failure issues is nearly impossible.

**Competitors and related tools.** Open source is Jaeger and Zipkin, with OpenTelemetry as the collection standard. AWS is X-Ray. Metrics, logs, and tracing together form the three pillars of observability; commercial all-in-one options include Datadog and the Grafana suite.

**Further reading.** [Distributed Tracing Tutorial](tutorials/distributed-tracing.md).

---

## 13. Summary

Let's wrap up this article. Even though system design building blocks come in a bewildering number of product names, the skeleton is only about a dozen categories: compute, relational databases, NoSQL, caching, storage, messaging and streaming, search and analytics, network entry points, coordination/configuration/secrets, and observability. Each category solves one class of problem, products within a slot are interchangeable, and you pick one per slot when making a choice.

Going back to the logical model from article 02: you're now equipped to find a home for every part of it. Regular, transaction-needing entities go into a relational database; massive, key-accessed data goes into NoSQL; when the relationship itself is the star, consider a graph database; high-frequency reads get a cache; large files go into object storage; async work across modules uses messaging or streaming. That's the answer to "which kind of storage should the data land in."

One more reminder of the opening point: you don't need to be familiar with every product here right now. This article is a map, not a textbook; look things up as you need them. Systematically working through the entire map is a separate method, and it's out of scope for this article. Up next, article 04 covers how to separate functional and non-functional requirements and then bring them back together, and article 05 stitches the data modeling, actions, and building blocks from the first three articles together with requirements into a complete problem-solving framework, so that when you face a new problem, you know exactly where to start and where to wrap up.
