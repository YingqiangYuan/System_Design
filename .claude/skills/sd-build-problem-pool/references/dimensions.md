# Dimension definitions (the source for generating pool.md)

> This is the single authority for the dimensions when `sd-build-problem-pool` generates the problem pool. It defines three dimension enums: focus area, difficulty, and industry. Generate seeds by filling counts and building seeds according to the rules here. To change a dimension, change it only here.

## Dimension 1: focus area (center of gravity) enum — C1 to C11

Every focus area has a **natural difficulty band**: difficulty and focus area are strongly correlated — pure modeling is never hard, million-connection fan-out is never easy. When generating, only produce problems at the difficulties inside the band, and produce 0 outside the band.

| ID | Name | Focus / reusable patterns (hand-cards; answer-side, never in the prompt) | Difficulty band | Ref chapters | Industry inspiration (rotate when building; do not copy verbatim) |
|----|------|------|------|------|------|
| C1 | Pure data modeling | entities/attributes/relationships; 1-1, 1-many, many-many; junction carries attributes | easy | 02, 09 | food, reading, fitness, job-hunt, pets, collections |
| C2 | Modeling + light algorithm | a graph / allocation / matching / aggregation step on top of the model | easy, medium | 09 | social, gaming, sports, mobility, life |
| C3 | Resource allocation + concurrency | grab a shared resource; conditional update by affected rows; timeout release; cached availability | easy, medium | 06, 07 | logistics, fitness, office, dining, mobility, events |
| C4 | Scheduled jobs + notification fan-out | scan by index not full-table; decouple produce/send with a queue; idempotent, dedup | medium | 10, 07 | life, SaaS, reading, healthcare, retail, social |
| C5 | Storage tiering + content delivery | object storage; hot/cold tiering; CDN; async transcode; hash dedup; signed URLs | medium, hard | 12 | media, productivity, education, entertainment |
| C6 | Real-time + geo | location firehose split read/write; geo-index nearby query; ETA; live availability | medium, hard | 13 | mobility, food-delivery, services, transit |
| C7 | Integration + state machine | multi-channel idempotent intake; business state machine; cross-system compensation; saga; reconciliation | hard | 14 | support, retail, insurance, fintech, productivity |
| C8 | Consistency + financial correctness | Decimal money; idempotent charge; double-entry ledger; define-the-authority reconciliation; exactly-once | hard | 15 | fintech, payments, cloud, retail |
| C9 | Network + scale / fan-out | millions of long connections; two-level fan-out; long-conn vs polling; rate-limit + sampling; seq backfill | hard | 16 | live, retail, betting, media, gaming |
| C10 | Eventual consistency + offline edge | edge offline validation; self-contained signed credential; define-the-authority convergence; reconnect reconciliation | hard | 08 | logistics, productivity, retail, mobility, smart-home |
| C11 | Geo-scheduling + capacity balancing | nearby recommend-and-reserve; city-wide capacity balancing; load shedding; load distribution | hard | 08 | logistics, food-delivery, retail, mobility |
| C12 | Permissions & sharing | roles / ACL / visibility scopes; owner-editor-viewer; share-link tokens; junction carries the permission; inheritance vs override; effective-permission resolution | easy, medium | — | productivity, cloud, media, education, healthcare |
| C13 | Rating, review & aggregate | review entity; one-review-per-user; denormalized average & count; multi-facet scores; helpfulness votes; weighted / decayed aggregate; recompute on write | easy, medium | — | retail, dining, travel, media, services |
| C14 | Search, filter & faceted browse | normalized filterable attributes; facet counts; sort keys; cursor pagination; inverted / prefix index; fuzzy match; multi-signal ranking | easy, medium | — | retail, travel, dining, events, reading |

## Dimension 2: difficulty enum

| Difficulty | Matching experience | Main battleground |
|------------|--------------------|--------------------|
| easy | 0-2 years | modeling + API basically clears the bar |
| medium | top of junior / entry of mid-level | modeling narrows, systems surface (cache, queue, scheduling, early geo) |
| hard | 2-5 years | thin modeling, thick systems (distributed, fan-out, consistency, integration, scale) |

## Dimension 3: industry enum (story skin, all North American products)

Swap only the shell, never the focus. When building multiple problems for the same focus area, rotate through different industries — do not cluster on one.

retail, social, food-delivery, mobility, media, fintech, payments, cloud, productivity, travel, fitness, healthcare, live, gaming, smart-home, education, reading, dining, pets, support, insurance, events, logistics, office, services, transit, sports.

## Benchmark rule (applies to every seed)

Every seed must be anchored to a concrete, real product or subsystem — North American or globally famous — and the anchor is written as a **full explanatory sentence**, not a bare product name. The sentence says what that real system actually does, so the reader knows exactly which slice they are being asked to design. The same product may recur across many seeds as long as each maps to a **different submodule** (e.g. DoorDash's live courier-tracking map, its restaurant "near you & open now" feed, and a rating flow are three separate seeds). In the pool line this lives in the `**Benchmark**:` field, placed immediately before `**Focus**:`.

## Overused-classic problems to avoid (hard rule)

URL shortener, news feed, chat/IM, ride-hailing main flow, parking lot, elevator, vending machine, tic-tac-toe. When building problems, always steer clear of these classic interview questions. Pick real North American scenarios that readers have actually encountered in daily life and have intuition for.
