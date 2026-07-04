# Relational Databases: Where Tables, Foreign Keys, and Transactions Organize Data

## 1. Starting From a Scenario

Imagine you're building the checkout flow for an e-commerce platform. When a user clicks submit on an order, at least four things need to happen behind the scenes: create an order record, write a line item for each product in the order, deduct the corresponding stock from inventory, and deduct the charge from the user's account balance. If any single one of these four steps fails on its own — say, the money gets deducted but inventory doesn't, or the order gets created but inventory still shows the old number — the books between the user and the platform stop matching, and this kind of accounting mismatch is nearly impossible to cleanly fix after the fact.

Before dedicated relational storage existed, teams generally had two fallback options, and neither held up for this kind of scenario involving multiple entities with a strong consistency requirement:

- Store each entity in its own separate file or a simple key-value store — orders, order line items, and inventory each living in unrelated places, with application code responsible for executing these writes one after another. The moment there's a crash or network blip midway, there's no mechanism to undo the steps that already got written — you're left manually digging through logs and reconciling after the fact, and at scale this manual intervention simply can't keep up.
- Cram all the related data into one single record — user, order, and inventory all squeezed together, avoiding the hassle of multi-table operations, but that also means if a user submits two orders at once, the two concurrent writes can easily overwrite each other, and problems like overselling inventory become nearly impossible to prevent.

At bottom, the root problem is that data in this kind of business scenario is naturally made up of multiple interrelated entities — user, order, order line item, and inventory are all connected to each other by relationships — and the business requires this whole group of changes to either all take effect or none of them do, something ordinary storage has no built-in mechanism to guarantee.

---

## 2. How It Solves the Problem

A relational database's approach is to split data into tables according to business entities, each table with a fixed set of columns, with rows referencing each other through foreign keys — for instance, the orders table has a column that specifically stores which user it belongs to. At query time, SQL can join multiple tables together via foreign keys to pull related data back in a single pass. More importantly, it turns "a group of changes either all take effect or none do" into a database-built-in transaction mechanism: business code just needs to wrap a few write operations inside a transaction, and the database guarantees these operations are atomic — if anything goes wrong midway, whatever's already been written gets automatically rolled back. Here's roughly what this path looks like:

```mermaid
sequenceDiagram
participant C as Client
participant App as Application Service
participant DB as Relational Database
C->>App: Submit order
App->>DB: BEGIN transaction
App->>DB: INSERT order
App->>DB: INSERT order line items
App->>DB: UPDATE inventory, deduct quantity
alt All steps succeed
App->>DB: COMMIT
DB-->>App: Commit complete
App-->>C: Order succeeded
else Any step fails
App->>DB: ROLLBACK
DB-->>App: Rollback complete
App-->>C: Order failed, order and inventory unchanged
end
```

Here's roughly what the transaction record looks like for a successful commit versus a rollback:

```json
{
"transaction": "create_order",
"steps": ["insert_order", "insert_order_items", "update_inventory"],
"result": "committed",
"order_id": "ORD-20260703-8842",
"inventory_after": 47
}
```

```json
{
"transaction": "create_order",
"steps": ["insert_order", "insert_order_items", "update_inventory"],
"failed_step": "update_inventory",
"reason": "insufficient_stock",
"result": "rolled_back",
"order_id": null
}
```

With this layer in place, the way the team writes code becomes: wrap a group of writes that must live or die together inside a transaction, and leave atomicity and concurrency isolation to the database, without hand-writing compensation logic in the application layer to deal with half-finished writes. Querying "all of a user's orders, plus each order's line items" also doesn't need to be split into several application-layer queries stitched together manually — a single SQL statement with a join pulls it all back.

---

## 3. Digging Into the Mechanics

The promise a relational database makes is universally known in the industry as ACID: atomicity (a group of operations either all take effect or none do), consistency (data always satisfies its predefined constraints, both before and after a transaction), isolation (multiple concurrently running transactions don't interfere with each other — the effect is as if they ran one after another in sequence), and durability (once a commit succeeds, that write won't be lost even if the system crashes afterward). The order transaction diagrammed in Section 2 relies specifically on the atomicity and durability guarantees.

Query performance largely comes down to indexing. Querying a table with tens of millions of rows, if the relevant column has no index, forces the database to scan from the first row to the last — a full table scan. An index is essentially an extra, pre-sorted data structure built over one column or a combination of columns, letting the database locate the target row directly the way you'd look something up in a dictionary. The cost is that every write now has to additionally maintain this index structure — the more indexes you build, the slower writes get, and the more storage it consumes. Deciding which columns to index is fundamentally a tradeoff of write performance for query performance.

A single-machine relational database always has a ceiling on capacity and throughput. As the business grows, it's generally scaled out in this order:

| Scaling approach | How it works | Cost and use case |
|---|---|---|
| Vertical scaling | Move to a single, more powerful machine — more CPU, more memory, faster disks | Simplest to implement, requires no code changes at all, but a single machine's specs always have a physical ceiling, and cost rises exponentially with higher specs |
| Read/write splitting, primary-replica replication | Write requests only hit the primary, read requests are spread across several read-only replicas | Substantially boosts read throughput, but there's replication lag between replica and primary — reads sensitive to consistency need to be careful about reading stale data |
| Horizontal sharding | Split data across multiple independent database instances based on some key, like user ID | Breaks through the ceiling on single-machine capacity and write throughput, but cross-shard joins and transactions can no longer be guaranteed by the database — the complexity shifts to the application layer |

There are a few classic pitfalls in this layer that come up in both interviews and real practice:

- N+1 queries: to get the product name for every order, code first queries the order list, then fires off a separate query for each order's product name one at a time — as the order count grows, the query count grows right along with it. The fix is to use a join or a single batch query to pull the related data back all at once.
- Long transactions holding onto row locks: cramming too many operations into one transaction, or not committing for a long time, keeps holding locks on any rows it's touched — other transactions wanting to modify the same rows are forced to wait in line, and under high concurrency this can easily cause widespread stalling. The fix is to keep transactions as short as possible, wrapping only the specific steps that genuinely need an atomicity guarantee.
- Adding a column or index to a large table locking the whole table: running a schema change directly against a live table with hundreds of millions of rows locks the entire table on many databases and versions, blocking all reads and writes for the duration. The fix is to use tools that support online schema changes, or migrate gradually using batching or a shadow-table approach.
- Joins and transactions breaking down after sharding: once data is split across multiple physical instances by some key, a cross-user join or cross-user transaction that used to be a single SQL statement can no longer be guaranteed by the database — the application layer has to figure out its own way to aggregate or compensate.

PostgreSQL and MySQL are the two most common open-source implementations at this layer, closely matched in functionality — teams usually pick one or the other based on familiarity, and MySQL's fork MariaDB is also common. On the cloud provider side, AWS's RDS directly hosts these open-source engines, managing backups and patches for you; Aurora is AWS's own cloud-native version, compatible with the MySQL and PostgreSQL wire protocols, that pushes availability and scalability further with a storage-compute-separated architecture. The case study below uses PostgreSQL.

---

## 4. Case Study: Instagram

Instagram is a North American photo-sharing social app where users upload photos, follow each other, and like and comment — later acquired by Facebook (now Meta). In its early days, with a very small team, Instagram chose to store nearly all of its core data on a single PostgreSQL instance: user accounts, image metadata, and follow relationships, connected across tables via foreign keys, relying on transactions to guarantee that operations like posting a photo or following someone would never fail halfway through.

Once user count climbed into the tens of millions, single-machine PostgreSQL's capacity and write throughput both hit their ceiling in turn. The team didn't abandon the relational database and SQL — instead, they designed a sharding scheme that split data horizontally across multiple physical PostgreSQL instances. At the core is a custom-generated ID scheme: every newly created object (like a photo) gets a primary key that's a fairly long integer encoding both a timestamp and a logical shard number, guaranteeing that data belonging to the same logical shard always lands on the same physical instance. On insert, you can determine where to write without a lookup first, and multiple logical shards are then packed onto a handful of physical machines.

```mermaid
flowchart TB
subgraph app["Instagram Application Layer"]
Web[Web & API Servers]
Worker[Async Tasks]
end
Web -->|route by shard key| Router[Shard Routing Layer]
Worker -->|route by shard key| Router
Router --> Shard1[(PostgreSQL Shard 1)]
Router --> Shard2[(PostgreSQL Shard 2)]
Router --> ShardN[(PostgreSQL Shard N)]
```

In this diagram, the web and API servers, along with the async workers handling post-processing tasks after a photo is uploaded, are upstream of the relational database — they don't connect directly to any one specific database. Instead, they go through a shard routing layer first, which computes which shard a request should land on based on the user or object ID it carries, then forwards the connection to the corresponding PostgreSQL instance. This design delivers direct value:

- The team preserved what matters most about a relational database — full SQL, joins, and transactions still work within a single shard, so tightly related data like users, photos, and follow relationships doesn't have to be broken apart into unrelated key-value pairs.
- Every additional physical PostgreSQL instance absorbs more write and storage load, so capacity and throughput are no longer locked to a single machine's physical ceiling.
- The cost is real too: cross-user aggregate statistics that used to be a single SQL statement now have to be queried across multiple shards separately in the application layer and then aggregated by hand — the complexity shifts from the database to business code, which is exactly the real-world manifestation of the cost noted in the horizontal sharding row of the table in Section 3.

This is exactly the most typical path for a relational database in a real high-growth scenario: get the business running first on a single machine's transactions and SQL, and once that single machine can no longer keep up, figure out how to make sharding solid — rather than switching to a completely different data model the moment scale becomes a problem.
