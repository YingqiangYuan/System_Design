# Building Block Tutorial Writing Standard

## 1. Purpose and Audience

This standard is the single source of truth for every tutorial under the `tutorials/` directory. Each tutorial corresponds to one H3 building block in `README.md`. The reader already has a basic grounding in system design (knows what a load balancer is, what horizontal scaling is), but has never heard of the specific open-source software or cloud service named in the tutorial. The tutorial's job is not to repeat the map-level "what it is / what problem it solves / competitors and related tools" summary from the README; it's to expand that one point on the map into a full deep-dive that builds a complete mental model.

This document is a living document. Whenever a new tutorial is written, or an existing published tutorial turns out to have a problem on a re-read, update this standard and the affected tutorials together, and don't let the standard drift out of sync with the actual articles.

`README.md` itself will keep evolving too (H2 categories and H3 components may get split, renamed, or added to), so before writing a tutorial, treat the current version of `README.md`'s H3 headings and its three-part "what it is / what problem it solves / competitors and related tools" as the source of truth, not your memory of an older version. Every time `README.md` gets a major rewrite, check whether it still carries the "Further reading" links pointing to each `tutorials/` article; an overwrite-style rewrite can drop those links, and they need to be added back.

---

## 2. Case Selection Rules

The case-study company in section 4 of every tutorial must be a real North American internet giant or well-known tech company's real product; no Chinese tech giant case studies.

The reason for this rule: this batch of Chinese-language tutorials will later get an English version, and the English version is a pure translation of the Chinese version, without re-editing the case studies or business content during translation. In other words, whatever case company is chosen now will be permanently carried over into the English version, so it must be chosen correctly the first time: a company familiar to both North American and international readers, one that still holds up after translation, so that the future translation work is purely a language conversion and doesn't require touching the content.

When choosing a case, prioritize a real architecture story that's been publicly discussed and is documented (for example, Netflix has publicly written about the design of Open Connect); only fall back to "this kind of company probably does it this way" as a reasonable inference when nothing public exists. Even for a case company that's a household name, briefly introduce in a sentence or two what it does in the body text; don't assume the reader already knows.

The table below is the finalized case-company mapping, covering all 35 H3 building blocks currently in `README.md`. It's the single source of truth for case companies in any future tutorials or revisions, and should not be swapped out casually:

| H2 category | Building block | Case company | Scenario |
|---|---|---|---|
| Compute and Runtime | Virtual Machines and Bare Compute | Airbnb | Early on, deployed dozens of microservices, split by service, across their own pools of EC2 instances |
| Compute and Runtime | Container Orchestration | Spotify | Migrated hundreds of backend services from bare VMs to Kubernetes orchestration |
| Compute and Runtime | Platform as a Service (PaaS) | Zapier | Ran its entire product on Heroku for years, managing only code, not servers |
| Compute and Runtime | Serverless Functions | Zillow | Uses Lambda, triggered by events, to generate multiple thumbnail sizes after a user uploads listing photos |
| Relational Databases | Relational Database | Instagram | Used PostgreSQL early on to store users, photos, and follow relationships, later sharding it |
| Relational Databases | Distributed SQL and NewSQL | DoorDash | Migrated part of its core transactional data to a distributed SQL system like CockroachDB |
| Relational Databases | Time-Series Database | Coinbase | Stores and queries massive volumes of real-time cryptocurrency price data |
| NoSQL Storage | Key-Value Store | Amazon.com | Shopping cart scalability problems gave rise to the Dynamo paper behind DynamoDB |
| NoSQL Storage | Wide-Column Store | Discord | Uses a Cassandra-family database to store hundreds of billions of chat messages |
| NoSQL Storage | Document Database | The New York Times | Uses MongoDB to store its article content management system, whose structure varies widely |
| NoSQL Storage | Graph Database | LinkedIn | Uses a graph structure to store professional relationships, powering "People You May Know" |
| Caching | Distributed In-Memory Cache | Twitter/X | Powers the Trending Topics list |
| Caching | Local In-Process Cache | LaunchDarkly | Client SDKs cache feature-flag rules inside the application process, so evaluation doesn't need a network call every time |
| Caching | HTTP and Reverse Proxy Caching | Reddit | Uses a reverse proxy to cache pages for popular posts and comments, absorbing sudden traffic spikes |
| Object, Block, and File Storage | Object Storage | Pinterest | Stores the massive volume of images users save to their boards in object storage |
| Object, Block, and File Storage | Block Storage | Robinhood | The database behind its trading system runs on high-performance block storage volumes |
| Object, Block, and File Storage | File Storage and Shared File Systems | Slack | Multiple backend job instances share read/write access to the same batch of export archive files |
| Messaging and Streaming | Message Queue | DoorDash | Multi-path async notifications after an order is placed |
| Messaging and Streaming | Event Streaming | LinkedIn | The birthplace of Kafka, used internally to unify the event pipeline across systems |
| Messaging and Streaming | Stream Processing | Uber | Uses Flink to compute real-time surge pricing and ETAs |
| Search and Analytics | Full-Text Search | GitHub | Code search is powered by a full-text search engine like Elasticsearch |
| Search and Analytics | Data Warehouse and OLAP | Yelp | Aggregates massive volumes of review and merchant data into a data warehouse for business analytics |
| Search and Analytics | Data Lake and Batch Processing | Netflix | Its data platform, and the open-source Iceberg table format, originated inside Netflix |
| Search and Analytics | Vector Database | Spotify | The open-source Annoy approximate-nearest-neighbor library powers music similarity recommendations |
| Networking and Traffic Entry Points | Load Balancing and Reverse Proxy | Shopify | Uses load balancing to spread order requests during Black Friday traffic surges |
| Networking and Traffic Entry Points | Content Delivery Network (CDN) | Netflix | The Open Connect video distribution network |
| Networking and Traffic Entry Points | API Gateway | Stripe | Its large developer-facing API is backed by a gateway layer that unifies auth and routing |
| Networking and Traffic Entry Points | DNS and Domain Resolution | Dropbox | Runs its own infrastructure across multiple data centers, using DNS for traffic scheduling and failover |
| Coordination, Configuration, and Secrets | Distributed Coordination | Yahoo | ZooKeeper originated inside Yahoo, used to solve distributed coordination problems across clusters |
| Coordination, Configuration, and Secrets | Service Discovery | Airbnb | Its open-source SmartStack project solves the problem of microservice instances finding each other as they dynamically come and go |
| Coordination, Configuration, and Secrets | Configuration Center | Lyft | Real-time dispatch needs to dynamically adjust rate-limit thresholds and feature flags without a redeploy every time |
| Coordination, Configuration, and Secrets | Secrets and Credential Management | Square | As a payments company, has extremely high requirements for centrally managing and rotating sensitive credentials like database passwords and API keys |
| Observability | Metrics and Monitoring | SoundCloud | Prometheus originated inside this music streaming company |
| Observability | Logging | Etsy | Long known for a culture that prioritizes observability, with heavy investment in log collection and search infrastructure |
| Observability | Distributed Tracing | Uber | Jaeger originated at Uber, used to diagnose slow requests spanning dozens of microservices |

The same company is allowed to be reused across different building blocks (in reality, a single company genuinely does use dozens of components), but the same company should not repeat within a single H2 category, and priority should go to pairing "a company that genuinely publicly invented or used this technology" with the building block it fits best (for example, Kafka with LinkedIn, ZooKeeper with Yahoo, Prometheus with SoundCloud, Jaeger with Uber, Iceberg with Netflix, Annoy with Spotify, the Dynamo paper with Amazon.com).

---

## 3. Structural Standard

Every tutorial uses exactly four fixed H2 sections, with the following responsibilities.

**## 1. Starting From a Scenario.** Open with a concrete, relatable scenario that surfaces the root cause of the problem, without naming the component you're about to cover. Make clear what workaround was unavoidable before this thing existed. At the end, wrap up "what workarounds existed, and what was wrong with each" as a short bullet list; don't fold this into a wall of narrative prose either.

**## 2. How It Solves the Problem.** Explain the core solution at the conceptual level: what mental model should the reader use when interacting with it, and what does doing things look like once you have it. This section needs a mermaid diagram (flowchart or sequence diagram) showing how a request flows through the component. Keep the JSON data model, covering at least two typical scenarios (for example, a cache hit and a cache miss).

**## 3. Digging Into the Mechanics.** Medium depth, covering only the core mechanisms and common pitfalls directly relevant to system design interviews and practice, without going down to implementation details or source-code level. Core trade-offs should land in a comparison table (for example, the trade-offs among several strategies); common pitfalls should be listed item by item as bullets, each one framed as "what's the problem, how do you solve it," not written as a continuous wall of narrative.

**## 4. Case Study: [Case Company].** Start with a sentence or two introducing the company or product itself. There must be a mermaid architecture diagram showing where this building block sits in that company's real system: who's upstream, who's downstream, how the request flows through it. After the diagram, use narrative plus bullets to explain what business it supports, what value it delivers, and what metric it improved, wrapping up the whole article's summary here as well; don't open a fifth H2 for a separate summary.

---

## 4. Formatting Standard

Narrative prose is the backbone, but it can't be the only presentation format. Every tutorial must satisfy all of the following:

- At least one mermaid diagram; required in the case study section (section 4), and strongly recommended in section 2 as well.
- At least one table, used for trade-off comparisons; don't describe naturally parallel information in a wall of text when it should be a table.
- At least one JSON code block, showing the input/output data structure.
- Bullet lists interleaved with narrative paragraphs, especially when enumerating naturally parallel information like "several approaches," "several pitfalls," or "several steps in a flow"; prefer a list over cramming it into one sentence.

The length target is roughly 30% longer than an earlier, purely narrative version, and that increase should mainly come from the newly added diagrams and structured content, not from padding out the narrative paragraphs.

---

## 5. Low-Level Formatting Standard

This standard reuses the low-level formatting rules defined in `.claude/skills/markdown-style`; they aren't repeated here. Refer to that skill directly when writing or self-reviewing, including: a single H1 with no dashes, quotation marks, or brackets; H2 headings numbered as `## 1. Title`, with `---` separators between sections; no dashes in body text; avoid H4 and deeper heading levels; no ASCII-art diagrams.
