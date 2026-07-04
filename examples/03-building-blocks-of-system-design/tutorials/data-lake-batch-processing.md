# Data Lakes and Batch Processing, Stockpile the Raw Data First, Figure Out How to Use It Later

## 1. Starting From a Scenario

Imagine you're on the data platform team at a video streaming company. The product team keeps adding new instrumentation events every day: one day it's playback buffering events, the next it's impression logs for a new homepage layout, then it's click feedback for the recommendation algorithm. The fields in this data change every few days — a new field gets added today, some field gets deprecated tomorrow, and the formats are all over the place: some teams use JSON, others use a custom binary format. The volume is massive too, generating tens or hundreds of terabytes a day.

Before data lakes existed, teams handling this kind of data typically had two fallback options, neither of which could hold up at this scale or pace of change:

- **Model the schema first, then write into a data warehouse or relational database.** The problem is the table structure has to be defined before data can be written in (schema on write), but instrumentation fields change almost every week — every change requires going through a table-alteration and migration process, with the data team perpetually chasing the business team's field changes. Often by the time the table structure is finally updated, the business requirements have already changed again.
- **Have each team export its own files, scattered across their own servers or shared drives for offline analysis.** The problem is there's no unified place or directory for the data — nobody can say for certain whether a given dataset is the latest version or what the fields mean. Doing a cross-team joint analysis means spending days just tracking down all the data and reconciling formats.

At bottom, the root cause is that this kind of data is enormous in volume, constantly changing in structure, and most of the individual records may never be queried a second time. Requiring every single record to be properly modeled and cleaned before it can be written in is a prerequisite cost that simply doesn't scale at this volume.

---

## 2. How It Solves the Problem

A data lake flips this around: it doesn't require data to have a clean structure at write time. Raw data is dumped as-is into a low-cost storage layer (usually object storage, like S3), with no need to create a table or define a schema beforehand. Only when the data actually needs to be used does someone decide what structure to interpret it with and what engine to compute it with — this is called schema on read, the opposite of the schema on write approach used in data warehouses, where the table structure must be defined before writing. The computation step is handed off to distributed batch-processing engines like Spark or Hadoop, which scan the massive volume of files in the lake on demand and run aggregation, cleaning, and join computations. The overall flow looks roughly like this:

```mermaid
flowchart LR
Logs[Application logs] --> Ingest[Ingestion pipeline]
Events[Instrumentation events] --> Ingest
Dump[Periodic export from business DBs] --> Ingest
Ingest -->| Land as-is, no upfront modeling| Lake[(Object storage data lake)]
Lake -->| Scan on demand| Batch[Batch engine: Spark or Hadoop]
Batch -->| Cleaned/aggregated results| Output[(Result tables for reports or downstream jobs)]
Lake -.->| Can also query raw files directly| SQL[Interactive SQL engine]
```

When data is written into the lake, it's stored as records close to their raw form, with no enforced table structure:

```json
{
"event": "playback_buffering",
"timestamp": "2026-07-03T08:12:44Z",
"device_type": "smart_tv",
"buffering_ms": 3200,
"extra": {
"cdn_node": "GRU-3",
"bitrate_kbps": 4200
}
}
```

Only when this data actually needs to be used is a batch job submitted, specifying how to parse it and what computation to run. The job returns a description of the results of that particular scan and computation:

```json
{
"job_id": "spark-20260703-0091",
"input_path": "s3://data-lake/raw/playback_events/2026-07-03/",
"operation": "aggregate_avg_buffering_by_device",
"status": "SUCCEEDED",
"rows_scanned": 184320551,
"duration_seconds": 642,
"output_path": "s3://data-lake/curated/buffering_by_device/2026-07-03/"
}
```

With this layer in place, writing data becomes a matter of landing it as-is, without waiting for anyone to finish designing a table structure. When the data is actually needed, the analytics or data engineering team decides what schema to interpret these files with and what computation to run. Data accumulation and data usage are completely decoupled in time.

---

## 3. Digging Into the Mechanics

The storage layer of a data lake is fairly simple by itself — the hard part is the computation engine and the table format layer. First, how to choose a computation engine:

| Engine | How it works | Cost and fit |
|---|---|---|
| Hadoop MapReduce | Splits computation into map and reduce phases, with intermediate results written to disk | Stable throughput, but every step reads and writes disk, resulting in high latency — now mostly replaced by Spark |
| Spark | Keeps intermediate results in memory as much as possible for pipelined computation | Several times to tens of times faster than MapReduce; currently the dominant batch-processing engine |
| Trino (formerly Presto) | Heavily optimized for interactive SQL queries, not designed for long-running batch processing | Analysts run SQL directly against files in the lake, getting results back in seconds to tens of seconds; not suited for heavy ETL jobs that run for hours |

Storage and compute alone aren't enough. Early data lakes were widely criticized for degenerating into "data swamps" that nobody dared touch, because they inherently lacked some capabilities that databases take for granted — this is also why table formats like Iceberg, Hudi, and Delta Lake later emerged:

| Table format | How it addresses the problem | Cost and fit |
|---|---|---|
| Raw files with Hive-style partitioning | Simulates a table using directory structure, with metadata stored in a separate metastore | Simple to implement, but concurrent writes easily conflict, and adding fields or changing partitions is costly |
| Apache Iceberg | Maintains a transaction log and snapshots for each table, recording which files belong to which version | Supports safe concurrent writes, schema evolution, and time-travel queries to look back at historical versions — currently one of the most mainstream open-source table formats |
| Delta Lake, Apache Hudi | Similar approach to Iceberg, also introducing a transaction log to support ACID updates and deletes | Substantial functional overlap among the three; the choice often comes down to ecosystem lock-in (e.g. whether you're deeply invested in Databricks) |

Digging deeper into practice at this layer, a few classic pitfalls are unavoidable:

- **The small-files problem.** Massive, high-frequency writes, left unchecked, produce tens of millions of files just a few KB each in the lake. Every scan then has to open all these files first, and the metadata overhead far exceeds the actual cost of reading data. The fix is to periodically run compaction jobs that merge small files into larger ones — modern table formats usually come with this kind of maintenance capability built in.
- **Lack of transactions causes concurrent write conflicts.** Early data lakes only supported wholesale appends, so two jobs writing to the same table at the same time could easily overwrite each other or produce dirty data. The fix is to adopt a table format with a transaction log, like Iceberg, where writes are committed atomically as new snapshots, so reads and writes don't interfere with each other.
- **A schema change causes downstream jobs to collectively break.** A field gets renamed or removed, and every downstream job depending on the old field name errors out. The fix is to use a table format that supports schema evolution — adding columns or changing column types doesn't require rewriting historical data, and historical snapshots can still be read correctly under the old schema.
- **The data lake turns into an unmanaged swamp.** Files keep piling up, and nobody knows which dataset is authoritative and which is a deprecated old version. The fix is to pair the lake with a data catalog that centrally manages table metadata and lineage, requiring basic information to be registered before new data lands in the lake.

---

## 4. Case Study: Netflix

Netflix is a well-known North American subscription video streaming platform where users pay monthly to watch movies and shows online. Its data platform processes massive volumes of event data every day from dozens of sources — playback behavior, recommendation feedback, A/B experiments, device telemetry — on the order of trillions of records. In its early years, Netflix stored this data in Hive-style tables on S3, and quickly ran into the concurrent-write conflicts and schema-evolution difficulties mentioned above. So its internal engineering team built a new table format from scratch to solve these problems — this later became Apache Iceberg, now one of the industry's mainstream standards after being open-sourced.

```mermaid
flowchart TB
subgraph Data sources
Play[Playback events]
AB[Experiments & instrumentation]
Device[Device telemetry]
end
Play --> Pipe[Real-time ingestion pipeline]
AB --> Pipe
Device --> Pipe
Pipe -->| Write| Lake[(S3 with Iceberg tables)]
Lake --> Spark[Spark batch jobs]
Lake --> Trino[Trino interactive queries]
Spark -->| Cleaned feature tables| Model[Recommendation & personalization model training]
Trino -->| Ad-hoc analysis| Analyst[Data analysts & product team]
```

In this diagram, the various real-time ingestion pipelines are upstream of the data lake, continuously writing events into an S3 data lake managed with the Iceberg table format; downstream splits into two paths — one is Spark batch jobs that periodically run large-scale cleaning and feature computation, producing feature tables that feed recommendation model training, and the other is interactive query engines like Trino, letting analysts and the product team run ad-hoc SQL directly against the data in the lake without waiting for dedicated data-engineering work to be scheduled. This setup delivers direct value:

- **Concurrency safety.** Massive numbers of jobs read and write the same tables simultaneously, with Iceberg's snapshot and transaction-log mechanism guaranteeing they don't conflict — no more relying on manual scheduling to avoid write conflicts.
- **Schema can evolve safely.** Business and instrumentation fields changing constantly is the norm; adding fields or changing types doesn't require rewriting historical data — old jobs read old snapshots and new jobs read new snapshots, without affecting each other.
- **Batch processing and interactive queries share the same data.** There's no need to build a separate warehouse and sync another copy of data just to satisfy analysts' ad-hoc query needs — Spark and Trino read the same Iceberg table directly, reducing data redundancy and sync latency.

This is exactly where data lakes and batch processing deliver their most typical value in a real, massive-scale scenario: stockpiling raw data at extremely low cost first, then relying on table formats and batch-processing engines to turn that stockpiled data into an asset that can be used safely and flexibly, without having to decide on all future use cases at the moment the data is written.
