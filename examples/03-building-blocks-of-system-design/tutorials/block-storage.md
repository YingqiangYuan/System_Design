# Block Storage, a Bare Disk for Your Database That Can Move Anywhere

## 1. Starting From a Scenario

Imagine you're choosing storage for an application's core database. This database has to handle thousands of random reads and writes per second: landing an order means writing a row, decrementing inventory means updating an index page, and committing a transaction means flushing the write-ahead log (WAL) to disk. These reads and writes jump around almost randomly across the disk, and every write has to be genuinely durable on disk, not just sitting in memory — if the machine loses power, the data can't disappear with it.

Before dedicated block storage products existed, teams typically ran into two dead ends:

- **Using the local instance storage that comes with a virtual machine.** This disk is physically soldered to the host machine, so read/write latency really is low — but its lifecycle is tied to that one VM. If the VM gets migrated because the host fails, or the instance gets reclaimed and rebuilt, the data on the local disk disappears with it. A stateful service like a database, which must survive long-term, simply cannot tolerate this risk.
- **Cramming database files into object storage.** Object storage's interface is "give a key, get or put a whole object back." What a database engine needs is small, random reads and writes at arbitrary offsets within a file, plus support for append-only log writes and in-place page updates. Object storage simply has no such fine-grained random-addressing interface — a database engine's storage layer (B-trees, WAL) just can't run on top of it.

At bottom, a stateful workload like a database needs storage that "behaves like a local hard disk": randomly addressable, low latency, supporting a standard filesystem — but without being tied to the life and death of one specific physical machine the way a local disk is.

---

## 2. How It Solves the Problem

Block storage's approach is to mount a virtual disk volume to a VM over the network, and have the operating system treat it like a local hard disk: it can be partitioned, formatted with a filesystem, and the database engine can open files on it, do random reads and writes at arbitrary offsets, and call fsync to force a flush to disk — almost indistinguishable from operating a real disk plugged into the motherboard. The difference is that the volume's data actually lives in the storage service's backend cluster, transmitted as block-level I/O requests over a high-speed network, and the volume's lifecycle is managed separately from the compute instance: if the instance dies or needs to be migrated, you detach the volume from the old instance and attach it to a new one, and the data is right there, untouched.

```mermaid
flowchart LR
App[Database engine] -->|1 Write data page| FS[Filesystem]
FS -->|2 Block-level I/O request| Driver[Block storage driver]
Driver -->|3 Network transfer| Backend[(Block storage backend cluster)]
Backend -->|4 Persist & replicate| Replica[(Replicas)]
Backend -->|5 Write acknowledgment| Driver
Driver -->|6 fsync returns| App
```

From the application's point of view, creating a volume and writing data to it roughly correspond to these two typical interactions:

```json
{
"operation": "create_volume",
"volume_id": "vol-0a1b2c3d",
"size_gb": 500,
"volume_type": "provisioned_iops_ssd",
"provisioned_iops": 16000,
"availability_zone": "us-east-1a",
"attached_to": "i-0f9e8d7c"
}
```

```json
{
"operation": "write",
"volume_id": "vol-0a1b2c3d",
"offset_bytes": 4194304,
"length_bytes": 4096,
"durable": true,
"latency_ms": 0.6
}
```

With this layer in place, capacity planning and high-availability design change shape: how big and how fast a volume the database needs is chosen directly from its read/write throughput and latency requirements; whether the VM itself needs to be swapped out or migrated across machines no longer touches the data on the volume — the volume can be detached, reattached, and snapshotted independently.

---

## 3. Digging Into the Mechanics

Block storage volumes don't come in just one flavor — which type to pick depends on the workload's requirements for IOPS (I/O operations per second), throughput, and latency, as well as cost tolerance:

| Volume type | Characteristics | Cost and fit |
|---|---|---|
| General-purpose SSD | Balances performance and cost; IOPS scale roughly linearly with capacity, and can also be separately provisioned for an extra fee | Default choice for most application servers, dev/test environments |
| High-performance provisioned IOPS SSD | IOPS and throughput are provisioned independently of capacity, delivering far more stable performance than general-purpose | Core workloads like databases that are latency-sensitive and need stable, high IOPS |
| Throughput-optimized HDD | Lowest cost per unit, but optimized for sequential throughput, not good at small random I/O | Big-data batch processing, log archiving, and other mostly-sequential scenarios |

Beyond choosing the right type, block storage has a few classic pitfalls that are unavoidable when designing stateful services:

- **A volume can usually only be attached to one machine.** This is the opposite of a shared filesystem in file storage, which allows multiple machines to mount and read/write concurrently. If multiple instances need to share the same data, block storage is the wrong tool — look at file storage, or move the data into a database or object storage system that natively supports multi-party access.
- **A volume itself is a single point, and needs additional durable backups.** The storage backend cluster underneath a volume is usually already replicated, but that doesn't protect against logical errors (an accidentally dropped table, corrupted data overwriting good data) or an entire availability-zone-level failure. The standard practice is to snapshot volumes regularly, with snapshots landing in a more durable, cross-availability-zone store like object storage.
- **IOPS and throughput are often tied to capacity or to a separately paid provisioned amount — they aren't unlimited.** As write pressure on a database climbs, if the volume's own IOPS ceiling hasn't been planned for accordingly, it will become a bottleneck before CPU or memory do — capacity planning needs to account for this up front.
- **Volumes are typically bound to a single availability zone.** Moving data to another availability zone or region relies on taking a snapshot first and rebuilding a new volume from that snapshot at the destination — you can't expect to mount directly across availability zones.

The boundary between block storage and object storage is clear: block storage gives you bare-disk-level random read/write capability, at the cost of managing your own filesystem, and a volume basically serves one machine at a time; object storage gives you whole-object read/write capability, in exchange for near-unlimited scaling and concurrent multi-party access. On the cloud, the representative is AWS's EBS (used together with EC2); the equivalents are GCP's Persistent Disk and Azure's Disk, while on-premises the traditional counterparts are SAN and iSCSI.

---

## 4. Case Study: Robinhood

Robinhood is a US mobile-first securities brokerage that built its business on commission-free trading of stocks, options, and crypto, letting users open an account, place orders, and check positions entirely from a phone app. Behind its core matching and order system sits a whole cluster of relational databases, and the place where those databases actually persist data to disk is a set of high-performance block storage volumes attached to the database servers.

A trading system's requirements of its database are extremely demanding: from the moment an order is submitted to when it's written into the orders table, available funds are decremented, and positions are updated, every step along the way requires low-latency, durable writes that cannot be lost. What makes it harder is that trading volume is far from a smooth curve: the market open, a major earnings release, or a stock going viral on social media can all cause order volume to spike to dozens of times its normal level within minutes, and the database suddenly has to absorb a massive volume of random writes.

```mermaid
flowchart TB
Client[Trading app] --> API[Order service]
API --> DB[(Primary trading database)]
DB --> Vol[(High-performance block storage volume)]
DB -.->| Replication| Replica[(Read replica)]
Vol -.->| Periodic snapshot| Snap[(Snapshot in object storage)]
Ops[Monitoring & capacity planning] -.->| Adjust based on IOPS utilization| Vol
```

In this diagram, the order service is upstream of the database, turning every order placement, cancellation, and fill notification into database writes; the block storage volume is where the database actually persists data, directly downstream of the database; snapshots periodically copy the volume's state into object storage as a durability guarantee independent of the volume itself. This layering delivers direct value:

- **Controllable latency.** A trading system's user experience depends directly on the latency between placing an order and receiving a fill notification. Putting database files on a block storage volume that provides stable, low-latency, high-IOPS performance is the foundation for keeping this path from being dragged down by disk I/O.
- **Absorbing sudden write spikes.** Provisioned-IOPS volumes let you plan write throughput ceilings ahead of time based on historical peaks and expected growth, so when the market open or a trending stock produces a flood of writes, the database doesn't become the bottleneck because the disk can't keep up.
- **Operational flexibility from decoupling compute and storage.** If the instance hosting the database needs maintenance, replacement, or migration, the block storage volume can be detached from the old instance and attached to a new one — the data itself never has to go through a costly migration.
- **A clear division of labor between block storage and object storage.** The live block volume handles real-time random reads and writes, while periodically generated snapshots land in cheaper, more durable object storage — together they form a complete solution for trading data that needs to be both fast and durably protected.

This is exactly where block storage delivers its most typical value in a real, high-performance scenario: giving the most critical, latency-sensitive stateful workloads storage that behaves as fast as a local disk, without paying the price of being tied to one specific physical machine.
