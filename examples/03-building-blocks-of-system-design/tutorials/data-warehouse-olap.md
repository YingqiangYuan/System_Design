# Data Warehouses and OLAP, a Database Built Specifically for Aggregation

## 1. Starting From a Scenario

Imagine you're building a local business review website. The product and ops teams want answers to some business-level questions: how many new reviews were added per city over the past thirty days, which business category has the most repeat reviewers, how the distribution of one-to-five-star ratings has shifted over the past quarter. These questions all require scanning tens of millions or even hundreds of millions of historical records, grouping by dimension, and computing aggregates.

Meanwhile, the database keeping the site running is busy with something entirely different: a user opens a restaurant's page, and the database has to look up that business's name, address, and latest few reviews within milliseconds; when a new review is written, the database has to guarantee that write doesn't conflict with another user's write. This database is designed to excel at "quickly find a row, safely modify a row" — what's usually called OLTP (online transaction processing).

If analytical queries are run directly against this OLTP database, problems surface quickly. Before dedicated analytical storage existed, teams typically tried a few workarounds, none of which held up:

- **Run analytical SQL directly against the production database.** A query that scans hundreds of millions of rows to do a group-by will tie up database resources for a long time, slowing down normal user requests that are simultaneously loading review detail pages — in severe cases it can even lock tables.
- **Set up a read replica dedicated to analytical queries.** The replica does move read traffic off the primary, but its storage engine and index structures are identical to the primary's — fundamentally still designed for "quickly locate one row." It's still slow for "scan the whole table and aggregate" queries, and large queries consuming resources will slow down replication itself, making the replica's data even more stale.
- **Manually export data to spreadsheets every night for manual analysis.** This approach is neither real-time nor able to scale with growing data volume, and any moderately complex multi-dimensional cross-analysis is simply beyond what a human can do in a spreadsheet — and error-prone besides.

At bottom, the problem is that an OLTP database's storage structure and query optimizer were designed from the ground up to serve "precisely locate and process a small number of rows" — a completely different load pattern from "scan a massive number of rows to compute statistical patterns." Forcing the same system to bear both loads means one of them will inevitably get crushed.

---

## 2. How It Solves the Problem

The approach of data warehouses and OLAP (online analytical processing) systems is to build a dedicated, separate storage and compute engine specifically for analytical queries, completely split apart from the OLTP database serving live business traffic. Data here isn't inserted, updated, or deleted in real time — instead, it's periodically extracted from various business systems, cleaned and transformed, and batch-loaded into the warehouse, never touched again, used only to be scanned and aggregated repeatedly. This extract-transform-load process is usually called ETL, and common tools for this step are Spark and dbt.

Warehouses at the storage layer overwhelmingly use columnar storage, which is the key to withstanding massive aggregation queries. An analytical query usually only cares about a handful of columns in a table (say, only city and rating, not the review text). Columnar storage keeps data from the same column stored contiguously, so a query only reads the columns it needs instead of pulling entire rows from disk into memory — combined with high compression within a column, this saves a huge amount of I/O.

The mental model for interacting with a warehouse is completely different from interacting with a business database: instead of asking what the current state of a particular row is, you're asking what statistical pattern the entire dataset shows along some dimension. How a request flows through this whole system looks like this:

```mermaid
flowchart LR
OLTP[(Business database<br/>OLTP)] -->|1 Periodic extraction| ETL[ETL pipeline<br/>Spark / dbt]
Events[Instrumentation & event streams] -->|1 Periodic extraction| ETL
ETL -->|2 Cleaned, transformed, batch write| DW[(Data warehouse<br/>Columnar storage)]
Analyst[Data analyst] -->|3 Submit aggregate query| DW
BI[BI dashboard / reporting tool] -->|3 Submit aggregate query| DW
DW -->|4 Return aggregate result in seconds| Analyst
DW -->|4 Return aggregate result in seconds| BI
```

The same review data looks very different depending on whether you query it on the OLTP side or after it's landed in the warehouse. Looking up a single review in the business database returns the full set of fields for that row:

```json
{
"query_type": "oltp_point_lookup",
"table": "reviews",
"filter": {"review_id": "rv_88213"},
"result": {
"review_id": "rv_88213",
"business_id": "biz_4471",
"user_id": "usr_9932",
"rating": 5,
"text": "Great food, and the service was wonderful too",
"created_at": "2026-06-28T10:15:00Z"
}
}
```

Asking the same batch of data about a statistical pattern in the warehouse no longer returns a single row, but a grouped summary result:

```json
{
"query_type": "olap_aggregate",
"table": "fact_reviews",
"group_by": ["city", "rating"],
"date_range": "2026-06-01_to_2026-06-30",
"result": [
{"city": "San Francisco", "rating": 5, "review_count": 18420},
{"city": "San Francisco", "rating": 1, "review_count": 612},
{"city": "Austin", "rating": 5, "review_count": 9103},
{"city": "Austin", "rating": 1, "review_count": 340}
],
"elapsed_ms": 840
}
```

With this layer in place, the analytics team can write queries and run reports without worrying about dragging down production, because the warehouse and the OLTP database are physically two separate systems, each optimized for its own load pattern.

---

## 3. Digging Into the Mechanics

OLTP and OLAP face two fundamentally different kinds of load, and the difference isn't just "fast vs. slow" — it spans a full set of trade-offs from storage layout to scaling strategy:

| Dimension | OLTP (business database) | OLAP (data warehouse) |
|---|---|---|
| Typical query | Precisely look up one or a few rows by primary key | Scan a massive number of rows, group and aggregate by dimension |
| Storage layout | Row storage, one row's data stored contiguously | Columnar storage, one column's data stored contiguously |
| Write pattern | High-frequency, low-latency single-row inserts/updates/deletes, emphasizing transactions | Batch writes (ETL loads periodically), almost no single-row updates |
| Consistency requirements | Strong consistency, must guarantee transaction ACID | Usually tolerates some data lag, freshness discounted between batches |
| Scaling approach | Mostly vertical scaling, paired with read/write splitting and sharding | Natively designed for horizontal scaling, MPP architecture spreads queries across multiple nodes in parallel |

Beyond the trade-offs in this table, there are a few unavoidable pitfalls at the warehouse layer:

- **Data freshness lags behind production.** ETL usually runs in hourly or even daily batches, so data seen in the warehouse is naturally a step behind the business database. Using warehouse numbers for decisions that need minute-level real-time accuracy will produce errors. To get fresher data, either increase the ETL frequency or switch to incremental extraction (CDC — capturing change logs from the business database and streaming them into the warehouse), rather than expecting batch processing itself to become real-time.
- **Treating the warehouse like a business database.** A warehouse's storage engine is optimized for large-batch sequential scans, not good at high-frequency single-row lookups or frequent small-transaction writes. If the application layer treats the warehouse as its primary database directly, query latency and throughput will both suffer badly. The warehouse is always downstream of the OLTP database, never a replacement for it.
- **Errors in the ETL pipeline itself make the data untrustworthy.** A problem in any step of extract, transform, or load can leave the numbers in the warehouse out of sync with the business database, and any conclusions the analytics team draws from them could be wrong. A common practice is to add data-quality checks and lineage tracking to the ETL pipeline, so that when a table's numbers show an abnormal swing, you can trace back to exactly which step caused it.

Common product combinations at this layer: on AWS, Redshift is the representative managed warehouse; in the open-source and third-party camp, ClickHouse is known for extremely fast columnar queries, while Snowflake and Google BigQuery are cloud-native warehouses that separate compute from storage and scale elastically with usage. The segment where data flows from the business database into the warehouse is usually handled by Spark or dbt for cleaning and transformation.

---

## 4. Case Study: Yelp

Yelp is a well-known North American local business review platform where users write reviews and ratings for restaurants, retail stores, service providers, and other local businesses, while businesses can claim their own pages, run ads, and view their business performance data.

Yelp's business naturally and continuously accumulates two kinds of massive data: reviews and ratings written by users, and updates to business profiles themselves (new openings, changed hours, address changes). All of this data initially lands in the business database supporting live page browsing and review submission, but the questions the company really wants answered are usually at the aggregate level: is a given business category's rating trend up or down over the past quarter, how much exposure and clicks has ad spend brought a business, how much does user activity differ across cities. These questions require periodically rolling up review and business data from the business database and loading it into a dedicated analytical data warehouse:

```mermaid
flowchart TB
subgraph Live business systems
ReviewSvc[Review service] --> OLTP[(Review/business<br/>database)]
BizSvc[Business service] --> OLTP
AdSvc[Ad impression & click events] --> Stream[Event stream]
end
OLTP -->| Periodic batch extraction| ETL[ETL pipeline]
Stream -->| Continuous extraction| ETL
ETL -->| Cleaned, transformed, written| DW[(Data warehouse)]
DW --> BizDash[Business performance dashboard]
DW --> InternalBI[Internal business analytics BI dashboard]
DW --> DataTeam[Data analyst ad-hoc queries]
```

In this diagram, the business databases behind the review service and business service, along with the event stream recording ad impressions and clicks, are upstream of the warehouse, each producing data on its own schedule; downstream of the warehouse there are three kinds of consumers: one is the business-facing performance dashboard (telling a business how many impressions and clicks their page got this week), one is the company's internal business analytics dashboard, and another is data analysts doing ad-hoc multi-dimensional exploration. Data flows from upstream into the warehouse and is then consumed downstream, and the whole process never touches the business database currently serving live traffic.

This division of labor delivers direct value:

- **Live services aren't dragged down by analytical queries.** No matter how complex a cross-city, cross-category aggregation query the ops team wants to run, it all happens in the separate warehouse — the latency of users browsing business pages or submitting reviews is unaffected.
- **Business performance analytics becomes a reliably deliverable product capability.** Only by continuously rolling up massive review and business data into the warehouse is it possible to provide each business with aggregate metrics like impressions and clicks — this is also the data foundation for the value-added service Yelp charges businesses for.
- **A single dataset supports multiple consumption scenarios.** Data in the same warehouse serves both business-facing product features and internal BI reports used for company decisions, without needing to build a separate extraction pipeline for each consumption scenario.

This is exactly where data warehouses and OLAP systems deliver their most typical value in real business: completely separating analytics from online transaction processing, using a storage and compute engine built specifically for aggregation to turn massive historical data into business insight that returns in seconds, any time it's needed.
