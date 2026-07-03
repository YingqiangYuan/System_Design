# System design practice problem pool (seed pool)

> This pool is shared by the `sd-problem`, `sd-tutor`, and `sd-mock` skills. It stores **only seeds — no prompts, and definitely no answers**. Each seed is one line: a stable id, a difficulty, an industry skin, a one-line use case, and the focus. After a seed is drawn, the skill expands it into a full prompt on the spot, so the same seed produces a fresh prompt every run — nothing is memorized.

## How to read this table

Every seed is one line, in a fixed format, so it is easy to grep and randomly draw:

```
- `<id>` · <difficulty> · <industry> — <one-line use case>. **Focus**: <focus / hand-card>. <(see examples/NN) optional>
```

- **id** looks like `C3-04`; the prefix `C1` through `C11` is the focus area (center of gravity), see the table below. To filter by focus area, grep the prefix.
- **difficulty** is `easy` / `medium` / `hard`, and correlates strongly with the focus area (pure modeling is never hard; million-connection fan-out is never easy).
- **industry** is the story skin — it swaps the wrapper, never the focus. All North American products, avoiding overused classics (URL shortener, news feed, chat/IM, ride-hailing, parking lot).
- **(see examples/NN)** means the problem is worked through in the book text, serving the "mock first, then read the model answer" loop.

## Focus-area (center of gravity) overview

| Prefix | Focus area | Focus / reusable pattern | Ref chapters | Natural difficulty |
|--------|-----------|--------------------------|--------------|--------------------|
| C1 | Pure data modeling | entities/relationships/CRUD; 1-1, 1-many, many-many | 02, 09 | easy |
| C2 | Modeling + light algorithm | a graph / allocation / matching step on top of the model | 09 | easy / medium |
| C3 | Resource allocation + concurrency | grab a shared resource; conditional update by affected rows; timeout release | 06, 07 | easy / medium |
| C4 | Scheduled jobs + notification fan-out | scan by index not full-table; decouple produce/send with a queue; idempotent | 10, 07 | medium |
| C5 | Storage tiering + content delivery | object storage; hot/cold tiering; CDN; async transcode; dedup | 12 | medium / hard |
| C6 | Real-time + geo | location firehose split read/write; nearby query; geo-index | 13 | medium / hard |
| C7 | Integration + state machine | multi-channel idempotent intake; state machine; cross-system compensation | 14 | hard |
| C8 | Consistency + financial correctness | Decimal money; idempotent charge; define-the-authority reconciliation; double-entry ledger | 15 | hard |
| C9 | Network + scale / fan-out | millions of long connections; two-level fan-out; polling vs long-conn; rate-limit + sampling | 16 | hard |
| C10 | Eventual consistency + offline edge | edge offline validation; self-contained signed credential; define-the-authority convergence | 08 | hard |
| C11 | Geo-scheduling + capacity balancing | nearby recommend-and-reserve; city-wide balancing; load shedding | 08 | hard |

---

## C1 Pure data modeling (easy)

- `C1-01` · easy · food-delivery — recipe-collection app where users store recipes, ingredients, tags, and plan a week of meals (like Paprika). **Focus**: recipe-to-ingredient many-many, meal-plan-to-recipe many-many, junction carries the serving amount.
- `C1-02` · easy · reading — personal bookshelf tracker recording read/reading/want-to-read books, authors, and lists (a trimmed Goodreads). **Focus**: book-to-author many-many, book-to-shelf many-many, where to put reading status.
- `C1-03` · easy · fitness — gym membership and class catalog: members, membership tiers, class types, trainers (modeling only, no booking concurrency). **Focus**: member-to-class many-many, trainer-to-class 1-many, whether membership is its own entity.
- `C1-04` · easy · job-hunt — job-application tracker recording companies, roles, applications, and interview stages (Teal / Huntr style). **Focus**: application-to-role 1-many, stage as a status field or its own entity.
- `C1-05` · easy · life — home wine-cellar inventory recording each bottle's varietal, winery, region, and vintage (CellarTracker style). **Focus**: modeling classification dimensions, varietal/region as enum or entity.
- `C1-06` · easy · pets — multi-pet health record tracking pets, vaccinations, checkups, and medications (many pets, one owner). **Focus**: owner-to-pet 1-many, pet-to-record 1-many, whether records share one abstraction.

---

## C2 Modeling + light algorithm (easy / medium)

- `C2-01` · easy · social — split expenses among friends: who paid, how to split, who owes whom, reduced to the fewest transfers (Splitwise). **Focus**: debt-graph simplification algorithm. (see examples/09)
- `C2-02` · easy · gaming — single-elimination bracket generator: seed a set of players, generate matchups, advance winners (Challonge style). **Focus**: bracket-tree construction and advancement.
- `C2-03` · easy · social — anonymous gift exchange (Secret Santa) pairing: who gives to whom, no self-assignment, honoring exclusions. **Focus**: constrained derangement matching.
- `C2-04` · medium · sports — fantasy football league scoring: compute team scores from weekly player stats, rank the league (ESPN Fantasy). **Focus**: scoring aggregation + ranking.
- `C2-05` · medium · life — potluck dish coordinator: let people claim what to bring, auto-balance categories so it isn't all desserts. **Focus**: category-balanced allocation.
- `C2-06` · medium · mobility — road-trip carpool seat assignment: given drivers, seat counts, riders, and pickup/dropoff points, assign seats. **Focus**: constrained seat assignment.

---

## C3 Resource allocation + concurrency (easy / medium)

- `C3-01` · easy · logistics — single-site package pickup locker: courier deposits a package, recipient retrieves with a code, never double-book a slot (Amazon Locker). **Focus**: free-slot allocation, conditional update to prevent double-booking. (see examples/06)
- `C3-02` · medium · logistics — city-wide pickup-locker network: many sites, reserve a slot before the courier departs, auto-release on timeout (Amazon Locker extended). **Focus**: concurrent-reservation consistency, cached live availability. (see examples/07)
- `C3-03` · easy · fitness — gym equipment / bike booking: don't let two people grab the same machine in a time slot (Peloton studio). **Focus**: conditional update by affected rows to prevent double-booking.
- `C3-04` · medium · office — coworking hot-desk and meeting-room booking: no overlapping bookings for a desk/room (WeWork). **Focus**: non-overlapping time intervals, concurrent grabs.
- `C3-05` · medium · dining — small-restaurant online reservations: limited tables, hold a table and release it if the party is a no-show (Resy / OpenTable). **Focus**: conditional update + timeout release.
- `C3-06` · medium · mobility — EV charging-stall reservation: first-come-first-served, release the stall if the driver doesn't show within a window (ChargePoint). **Focus**: grab + TTL release + cached availability.
- `C3-07` · medium · events — small-theater seat selection and ticketing: limited seats, hold a chosen seat for a window before payment (single-venue scale). **Focus**: seat hold, conditional update, timeout reclaim.

---

## C4 Scheduled jobs + notification fan-out (medium)

- `C4-01` · medium · life — subscription manager: aggregate all subscriptions, remind before renewal, flag price hikes (Rocket Money). **Focus**: scheduled scan by index, notification fan-out, price-hike anomaly detection. (see examples/10)
- `C4-02` · medium · productivity — remind before free trial expiry and auto-downgrade (Notion / Figma trial). **Focus**: scan the index for expiring trials, notify, idempotent downgrade.
- `C4-03` · medium · reading — library loan due-date reminders and overdue fees (Libby / public library). **Focus**: scheduled due-date scan, notify, accruing overdue fees.
- `C4-04` · medium · healthcare — prescription refill reminders on a cycle, without reminding twice for the same fill (CVS / Walgreens). **Focus**: cyclical jobs, idempotent notification dedup.
- `C4-05` · medium · retail — gift-card / points expiry sweep: notify near expiry, batch-invalidate on expiry (Starbucks Rewards). **Focus**: index-driven batch expiry, produce/send decoupling.
- `C4-06` · medium · retail — warranty / registration expiry reminders (AppleCare style): scan expiring devices and batch-notify. **Focus**: scheduled scan + notification fan-out.
- `C4-07` · medium · social — automatic birthday / anniversary greetings: scan the day's honorees, batch-send, exactly once per day. **Focus**: scheduled fan-out + daily idempotency.

---

## C5 Storage tiering + content delivery (medium / hard)

- `C5-01` · medium · media — podcast streaming: where to store massive audio, multi-bitrate transcode, CDN delivery, high-write progress (Spotify Podcasts). **Focus**: object-storage tiering, async transcode, CDN, progress KV. (see examples/12)
- `C5-02` · hard · media — photo-backup service: dedup-store hundreds of millions of photos, fast global viewing, async thumbnail generation (Google Photos). **Focus**: hash dedup, hot/cold tiering, CDN, async thumbnails.
- `C5-03` · medium · productivity — screen-recording sharing: upload after recording, transcode, CDN playback, generate thumbnails (Loom). **Focus**: large-file upload, async transcode, CDN, signed links.
- `C5-04` · hard · education — on-demand course platform: long-video storage, adaptive bitrate, CDN, resume-from-where-you-left-off (MasterClass / Coursera VOD). **Focus**: tiered storage, ABR transcode, high-write progress, CDN origin.
- `C5-05` · medium · productivity — large design-asset sharing: upload exported large assets, cold-archive, temporary signed download links (Dropbox / Figma export). **Focus**: object storage, hot/cold tiering, signed URLs, CDN.
- `C5-06` · medium · entertainment — user-uploaded meme/GIF wall: CDN for popular content, thumbnail pipeline (Giphy). **Focus**: object storage + hot-content CDN + async thumbnails.

---

## C6 Real-time + geo (medium / hard)

- `C6-01` · hard · mobility — shared-scooter operations: vehicle-location firehose, find-nearby, scan-to-unlock, bill by duration (Lime / Bird). **Focus**: split location write/read, geo query, conditional-update unlock. (see examples/13)
- `C6-02` · medium · food-delivery — real-time courier tracking: courier reports location, user sees where the courier is, compute ETA (DoorDash map). **Focus**: location firehose, nearby query, ETA.
- `C6-03` · medium · mobility — nearby charger / gas-price finder: find the closest station by location, show live availability (PlugShare / GasBuddy). **Focus**: geo-index nearby query, live availability status.
- `C6-04` · hard · services — roadside-assistance dispatch: locate the incident, find the nearest free tow truck, dispatch (AAA). **Focus**: nearby query, availability filtering, dispatch.
- `C6-05` · medium · services — on-demand dog-walking / home-services nearby matching: see nearby available providers in real time and assign the closest (Rover / Wag). **Focus**: nearby matching, live availability.
- `C6-06` · medium · transit — real-time bus arrival tracking: vehicle-location firehose, nearby stops, arrival prediction (Transit app). **Focus**: location firehose, nearby stops, ETA prediction.

---

## C7 Integration + state machine (hard)

- `C7-01` · hard · support — customer-support ticketing: multi-channel intake, ticket state machine, SLA scan, cross-system compensation (Zendesk). **Focus**: multi-channel idempotent intake, state machine, SLA index scan, compensation. (see examples/14)
- `C7-02` · hard · retail — order-fulfillment orchestration: after checkout, chain inventory, payment, shipping, compensating on mid-flow failure (Shopify fulfillment). **Focus**: saga orchestration, state machine, cross-system compensation reconciliation.
- `C7-03` · hard · insurance — claims-processing pipeline: after a report, run appraisal, review, and payout across parties, rolling back on a failed step (Lemonade / Geico). **Focus**: claims state machine, multi-party integration, compensation.
- `C7-04` · hard · fintech — loan-application approval pipeline: multi-stage state machine, external credit check, conditional transitions (Rocket Mortgage). **Focus**: multi-stage state machine, external-system integration, idempotency.
- `C7-05` · hard · productivity — multi-channel scheduling and reminder integration: web/email/SMS intake, chaining Zoom and calendar, dedup (Calendly). **Focus**: multi-channel idempotent intake, state machine, cross-system integration.
- `C7-06` · hard · retail — return (RMA) flow: initiate a return chaining refund, restock, and carrier pickup, compensating on mid-flow failure (Amazon Returns). **Focus**: return state machine, multi-system integration, compensation reconciliation.

---

## C8 Consistency + financial correctness (hard)

- `C8-01` · hard · fintech — buy-now-pay-later installments: Decimal amounts, idempotent charge, gateway reconciliation, strict installment state machine (Affirm / Klarna). **Focus**: amount precision, idempotency, define-the-authority reconciliation, state machine. (see examples/15)
- `C8-02` · hard · payments — digital-wallet peer-to-peer transfer: double-entry ledger, idempotent transfer, balances never wrong (Venmo / Cash App). **Focus**: Decimal, double-entry, idempotency, no double-spend.
- `C8-03` · hard · cloud — usage-based billing: accumulate usage, idempotent invoicing, reconcile against usage events (AWS-style metered billing). **Focus**: usage aggregation, idempotent charge, reconciliation.
- `C8-04` · hard · retail — gift-card / store-balance ledger: idempotent top-up and redemption, never overspend (Amazon gift-card balance). **Focus**: balance ledger, idempotent redemption, no double-spend.
- `C8-05` · hard · fintech — payroll disbursement: scheduled batch payout, exactly-once, reconcile against bank statements (Gusto). **Focus**: scheduled batch, exactly-once, bank reconciliation.
- `C8-06` · hard · fintech — brokerage order settlement (no HFT): order-to-fill-to-settlement state machine, correct amounts (a trimmed Robinhood). **Focus**: order-fill-settlement state machine, amount consistency.

---

## C9 Network + scale / fan-out (hard)

- `C9-01` · hard · live — live scores and live-comment push: millions of long connections, one event two-level fan-out, comment rate-limit + sampling (ESPN + Twitch). **Focus**: two-level fan-out, long-conn vs polling, rate-limit sampling, seq backfill. (see examples/16)
- `C9-02` · hard · live — live-auction bid broadcast: each bid instantly broadcast to millions of watchers, low latency (Whatnot / eBay Live). **Focus**: low-latency fan-out, bid consistency, rate-limiting.
- `C9-03` · hard · retail — limited-drop / sneaker release: instantaneous millions of concurrent orders, prevent oversell, queue to shed load (Nike SNKRS / Supreme drop). **Focus**: grab-without-oversell, queueing, scale.
- `C9-04` · hard · betting — real-time sports-odds push: odds changes pushed to millions with low latency and consistency (DraftKings live). **Focus**: low-latency fan-out, odds consistency, connection management.
- `C9-05` · hard · media — election-night live vote-count dashboard: real-time counts fanned out to millions of readers (AP / NYT needle). **Focus**: read amplification, fan-out, snapshot alignment.
- `C9-06` · hard · live — livestream chat at scale: room per streamer, millions concurrent, rate-limited sampling fan-out (Twitch chat). **Focus**: shard per channel, rate-limiting, sampled fan-out.

---

## C10 Eventual consistency + offline edge (hard)

- `C10-01` · hard · logistics — pickup-locker open platform: edge lockers open even offline, eventual consistency with the backend, multi-party reconciliation (Amazon Locker as a platform). **Focus**: offline validation, self-contained signed pickup code, define-the-authority convergence. (see examples/08)
- `C10-02` · hard · productivity — offline-first note / task sync: edit offline, merge conflicts after reconnecting, define who's authoritative (Notion / Todoist offline). **Focus**: offline editing, conflict merge, define-the-authority.
- `C10-03` · hard · retail — store POS keeps ringing sales when the network is down: offline transactions, reconcile after reconnect, idempotency (Square Terminal). **Focus**: offline processing, reconnect reconciliation, idempotency.
- `C10-04` · hard · transit — subway-gate / transit-card offline validation: tap in even when the gate is offline, charge and reconcile afterward (Clipper / subway gates). **Focus**: self-contained credential offline validation, after-the-fact reconciliation.
- `C10-05` · hard · smart-home — smart-lock / hotel keyless entry: the lock opens on a signed credential even offline, logs sync afterward (August / hotel BLE key). **Focus**: signed-credential offline validation, log convergence.

---

## C11 Geo-scheduling + capacity balancing (hard)

- `C11-01` · hard · logistics — pickup-locker open platform: at order time, recommend-and-reserve a nearby suitable slot, city-wide capacity balancing (Amazon Locker as a platform). **Focus**: geo-scheduling, capacity balancing, load shedding. (see examples/08)
- `C11-02` · hard · food-delivery — cloud-kitchen order routing: assign orders to the nearest kitchen with capacity, shed load at peak (CloudKitchens). **Focus**: geo + capacity scheduling, load distribution.
- `C11-03` · hard · retail — fulfillment-center order splitting: route orders to an FC that has stock and capacity, balance load across warehouses (Amazon FC). **Focus**: nearby + inventory + capacity scheduling, balancing.
- `C11-04` · hard · mobility — bike-share rebalancing: predict empty/full stations, dispatch trucks to move bikes, capacity constraints (Citi Bike). **Focus**: capacity prediction, dispatch, balancing.
- `C11-05` · hard · mobility — charging-network cross-station load balancing: steer drivers to less-busy stations, shed load (EVgo / Electrify America). **Focus**: capacity balancing, geo steering, load shedding.
