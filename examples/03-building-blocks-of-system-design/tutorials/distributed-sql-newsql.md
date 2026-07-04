# Distributed SQL, a Database That Wants Both Transactions and Horizontal Scaling

## 1. Starting From a Scenario

Imagine you're building the order system for a food delivery platform. When the business first started, one orders table, one merchant table, and one driver table, with foreign key constraints and transactions, were easily handled by a single relational database. A few years later, the platform has expanded from a handful of cities to hundreds, and at any given moment hundreds of thousands of orders are simultaneously being placed, dispatched, updated, and settled. This database's write throughput hits a ceiling, and disk and memory capacity start running out too. Making things harder, the business now requires order data to be writable and strongly consistent across multiple geographic regions — a data center outage in any one region must not cause lost or incorrect orders.

Before distributed SQL existed, teams facing this situation typically had two fallback options, both with clear costs:

- **Manual sharding.** Split the orders table across multiple database instances by merchant ID or city ID, with the application layer maintaining its own routing rules. The problem is that cross-shard transactions and joins become extremely awkward — if an order involves cross-city dispatch, you either sacrifice transactional consistency or hand-write a two-phase commit in the application code. Complexity and error rates both climb steeply, and adding or removing shards and rebalancing data becomes a major undertaking.
- **Switch to NoSQL storage.** Give up the relational model for a key-value or document database that's natively horizontally scalable. The problem is that orders, payments, and settlement inherently demand strong transactional consistency — abandoning SQL's transaction semantics means a large amount of business rules that used to be guaranteed by the database (like balances never going negative, inventory never being oversold) now have to be reimplemented in the application layer, at no small risk and effort.

At bottom, what the team wants is the transaction semantics and SQL ease-of-use of a relational database, combined with the horizontal scaling of NoSQL — where you scale out by adding machines — but traditional relational databases and early NoSQL systems each only cover one end of that spectrum.

---

## 2. How It Solves the Problem

Distributed SQL (also called NewSQL) disguises itself externally as an ordinary relational database — supporting standard SQL, transactions, foreign keys, and indexes — while internally automatically splitting data into shards (usually called ranges or shards), distributed across multiple nodes in the cluster, with each shard also kept in multiple replicas across different nodes for fault tolerance. The application never needs to know which machine a piece of data actually lives on: it writes a SQL statement, and the database figures out which shard to route it to, while transactions spanning multiple shards have their atomicity guaranteed by the database's internal consensus protocol.

```mermaid
flowchart TB
App[Application service] -->|1 Start SQL transaction| Router[SQL layer / query router]
Router -->|2 Locate shard| Node1[(Node A<br/>Shard 1 primary replica)]
Router -->|2 Locate shard| Node2[(Node B<br/>Shard 2 primary replica)]
Node1 <-.->|3 Replica sync consensus protocol| Node1b[(Node C<br/>Shard 1 replica)]
Node2 <-.->|3 Replica sync consensus protocol| Node2b[(Node D<br/>Shard 2 replica)]
Node1 -->|4 Two-phase commit coordination| Node2
Router -->|5 Transaction commit result| App
```

From the application's point of view, interacting with this cluster is almost indistinguishable from connecting to an ordinary relational database: open a transaction, run a few SQL statements, commit. Behind the scenes, distributed SQL locates each row involved in that transaction to the shard it lives on, coordinates the nodes hosting those shards using a consensus protocol (usually something in the Raft family) to confirm the write has been safely replicated to a majority of replicas, then packages the multiple cross-shard writes into a single atomic commit. A successful write transaction and one that fails due to conflict look roughly like this:

```json
{
"transaction_id": "txn-88f21a",
"statement": "UPDATE orders SET status = 'dispatched' WHERE order_id = 'ord-552013'",
"shard": "orders_shard_07",
"replicas_acked": 3,
"result": "committed",
"commit_latency_ms": 14
}
```

```json
{
"transaction_id": "txn-88f21b",
"statement": "UPDATE driver_balance SET amount = amount - 20 WHERE driver_id = 'drv-9931'",
"shard": "balance_shard_02",
"replicas_acked": 1,
"result": "aborted",
"reason": "write_conflict_retry_required"
}
```

With this layer in place, teams write business code almost exactly the way they would with a single-node relational database — use foreign keys where they're needed, open transactions where they're needed. But the cluster's scale is no longer bounded by one machine's disk and compute — when more write throughput or storage capacity is needed, you just add nodes to the cluster, and the database automatically moves shards around to rebalance the load.

---

## 3. Digging Into the Mechanics

Distributed SQL's ability to have both transactions and horizontal scaling comes at the cost of the low latency a single-node database can easily deliver, traded for cross-machine consistency guarantees. This trade-off shows up at several levels:

| Dimension | Single-node relational database | Distributed SQL |
|---|---|---|
| Scaling approach | Mainly upgrading single-machine hardware (vertical scaling); read/write splitting eases read pressure but writes are still bounded by the primary | Add nodes to scale write and storage capacity (horizontal scaling) |
| Cross-node transaction support | Naturally single-node transactions, no cross-node issue exists | Supports cross-shard transactions, but requires extra consensus protocol and two-phase commit coordination, with higher latency |
| Single write latency | Low — a write only needs to land on one machine's disk | Higher — a write must wait for a majority of replicas to confirm before it's considered committed |
| Operational complexity | Relatively simple, but sharding has to be done manually | Sharding, rebalancing, and failover are all automated, but deploying and tuning the cluster itself is more complex |
| Typical cost | Hard to scale further once capacity and throughput hit a ceiling | In cross-region strongly consistent scenarios, network latency directly slows down every commit |

A few common pitfalls that come up in both interviews and real practice:

- **Amplified latency for cross-shard transactions.** If a transaction's rows are spread across nodes in far-apart regions, the consensus protocol has to wait for a majority of replicas to confirm across regions, noticeably increasing commit latency. The fix is to keep data that's frequently read and written together in the business logic (say, orders from the same city) on the same shard or in the same region, reducing the proportion of cross-region coordination.
- **Hot shards.** Data corresponding to a particular shard gets abnormally concentrated read/write traffic (say, all orders for one viral merchant land on the same shard), and the node hosting that shard becomes a bottleneck while other nodes sit idle. The fix is that the database usually supports automatically splitting and migrating shards based on access volume, and when designing primary keys and shard keys, it's worth avoiding patterns like monotonically increasing IDs that tend to produce hotspots.
- **Mistakenly treating it as a free universal horizontal-scaling cure-all.** Distributed SQL solves capacity and throughput scaling problems, not latency problems — cross-region strongly consistent write latency will not be lower than a single-node database, and could well be higher. Before choosing this, think carefully about whether the business truly needs cross-region strong consistency; if what you really want is more read throughput, adding read replicas or a caching layer might be a simpler answer.

CockroachDB and TiDB are the most common open-source implementations in this category. Vitess takes a somewhat different route — it's sharding middleware built on top of MySQL, not rewriting the storage engine but instead orchestrating a set of existing MySQL instances into a cluster that behaves consistently from the outside. On the cloud side, Google Spanner is the earliest representative system in this direction, with AWS's Aurora Limitless as a later entrant. By comparison, traditional manual sharding is more like hand-rolling, in business code and operational processes, the very problems distributed SQL is designed to solve automatically.

---

## 4. Case Study: DoorDash

DoorDash is one of the largest food delivery platforms in North America, connecting merchants, drivers, and consumers, with a core business of accepting orders, dispatching them, tracking delivery status, and settling payments. This kind of transactional data demands extremely high consistency — an order's status, inventory deductions, and driver payout settlement can all lead to duplicate charges, lost orders, or drivers being underpaid if any single step goes wrong. At the same time, the business has grown large enough that a single relational database can no longer withstand the continuously growing write pressure and cross-region availability requirements. DoorDash migrated some of its core transactional data from a monolithic relational database to distributed SQL, represented by CockroachDB, to support scenarios that demand both strong consistency and large-scale horizontal scaling.

```mermaid
flowchart TB
subgraph Upstream business services
OrderSvc[Order service]
DispatchSvc[Dispatch service]
PaymentSvc[Settlement service]
end
OrderSvc -->| Write order transactions| CRDB[(Distributed SQL cluster<br/>CockroachDB)]
DispatchSvc -->| Read/write dispatch state| CRDB
PaymentSvc -->| Write settlement transactions| CRDB
CRDB <-.->| Cross-region replica sync| CRDB2[(Nodes in other regions)]
CRDB -->| Downstream async events| Stream[Messaging & event stream]
Stream --> Notify[Notification & analytics downstream]
```

In this diagram, the order service, dispatch service, and settlement service are upstream of the distributed SQL cluster, turning core transactional writes that used to land on a single-node relational database into transactions against this cluster instead; nodes inside the cluster are spread across different regions, with a replica sync protocol guaranteeing no data loss and no service interruption if any one region fails; downstream are systems like message queues and event streams, consuming transaction state changes to drive notifications, reconciliation, analytics, and other asynchronous flows. The value delivered by this migration centers on a few points:

- **Write throughput and storage capacity are no longer bounded by a single machine.** As transaction volume keeps growing with the business, the distributed SQL cluster can handle it by adding nodes, without needing downtime migrations to pricier hardware the way a single-node database would.
- **Transaction and SQL semantics were preserved.** Business logic with high consistency requirements — orders, dispatch, settlement — didn't need to have large amounts of consistency guarantees ripped out of the database and reimplemented in application code, the way a move to NoSQL would require; the business team's existing SQL and transaction development habits largely didn't need to change.
- **Cross-region disaster recovery.** Data is kept in synchronized replicas across multiple regions, so a problem in any single region's data center doesn't make core transactional data unavailable — a hard requirement for a platform processing large volumes of orders every minute during peak hours.

This is exactly where distributed SQL delivers its most typical value in real, high-concurrency transactional scenarios: raising scalability and cross-region disaster recovery to a level neither a single-node database nor traditional manual sharding can match, all without giving up a relational database's transaction semantics and SQL ease-of-use.
