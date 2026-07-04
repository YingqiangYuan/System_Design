# System design practice problem pool (seed pool)

> This pool is shared by the `sd-problem`, `sd-tutor`, and `sd-mock` skills. It stores **only seeds — no prompts, and definitely no answers**. Each seed is one line: a stable id, a difficulty, an industry skin, a one-line use case, a real-product benchmark, and the focus. After a seed is drawn, the skill expands it into a full prompt on the spot, so the same seed produces a fresh prompt every run — nothing is memorized.

## How to read this table

Every seed is one line, in a fixed format, so it is easy to grep and randomly draw:

```
- `<id>` · <difficulty> · <industry> — <one-line use case>. **Benchmark**: <one sentence naming the real product/subsystem this maps to>. **Focus**: <focus / hand-card>. <(see examples/NN) optional>
```

- **id** looks like `C3-04`; the prefix `C1` through `C14` is the focus area (center of gravity), see the table below. To filter by focus area, grep the prefix.
- **difficulty** is `easy` / `medium` / `hard`, and correlates strongly with the focus area (pure modeling is never hard; million-connection fan-out is never easy).
- **industry** is the story skin — it swaps the wrapper, never the focus. All North American products, avoiding overused classics (URL shortener, news feed, chat/IM, ride-hailing, parking lot).
- **Benchmark** is student-visible: a full sentence anchoring the problem to a concrete real product or subsystem. The same product can recur across seeds through different submodules.
- **Focus** is the answer direction (hand-card) — it lives only here and is **never** shown to the student by `sd-problem`.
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
| C12 | Permissions & sharing | roles/ACL/visibility; owner-editor-viewer; share-link tokens; inheritance; effective-permission resolution | — | easy / medium |
| C13 | Rating, review & aggregate | review entity; one-per-user; denormalized average/count; helpfulness votes; weighted/decayed aggregate | — | easy / medium |
| C14 | Search, filter & faceted browse | filterable attributes; facet counts; sort keys; cursor pagination; inverted/prefix index; ranking | — | easy / medium |

---

## C1 Pure data modeling (easy)

- `C1-01` · easy · food-delivery — a recipe-collection app where users store recipes, ingredients, tags, and plan a week of meals. **Benchmark**: Modeled on Paprika Recipe Manager, the app home cooks use to save recipes, auto-build a grocery list from the ingredients, and slot meals onto a weekly calendar. **Focus**: recipe-to-ingredient many-many, meal-plan-to-recipe many-many, junction carries the serving amount.
- `C1-02` · easy · reading — a personal bookshelf tracker recording read/reading/want-to-read books, authors, and custom shelves. **Benchmark**: Modeled on Goodreads' shelving system, where a reader files each book under a reading status and any number of personal shelves while books link to one or more authors. **Focus**: book-to-author many-many, book-to-shelf many-many, where reading status lives.
- `C1-03` · easy · fitness — a gym membership and class catalog: members, membership tiers, class types, trainers (modeling only, no booking concurrency). **Benchmark**: Modeled on the Mindbody studio catalog that lists membership tiers, class types, and which trainer teaches what — pure catalog, booking handled elsewhere. **Focus**: member-to-class many-many, trainer-to-class 1-many, whether membership tier is its own entity.
- `C1-04` · easy · job-hunt — a job-application tracker recording companies, roles, applications, and interview stages. **Benchmark**: Modeled on Teal's job-application tracker, where a seeker logs each company and role they applied to and watches the application move through interview stages. **Focus**: application-to-role 1-many, stage as a status field or its own entity.
- `C1-05` · easy · life — a home wine-cellar inventory recording each bottle's varietal, winery, region, and vintage. **Benchmark**: Modeled on CellarTracker, the app collectors use to catalog every bottle in the cellar by varietal, winery, region, and vintage year. **Focus**: modeling classification dimensions, varietal/region as enum or entity.
- `C1-06` · easy · pets — a multi-pet health record tracking pets, vaccinations, checkups, and medications for one owner. **Benchmark**: Modeled on the pet-health record in an app like Pawprint, where one owner keeps vaccination, checkup, and medication histories for several pets. **Focus**: owner-to-pet 1-many, pet-to-record 1-many, whether records share one abstraction.
- `C1-07` · easy · travel — a trip itinerary planner with trips, days, and stops like flights, hotels, and activities. **Benchmark**: Modeled on Wanderlog, where a traveler builds a trip out of day-by-day stops — flights, hotels, and activities — each with its own details and notes. **Focus**: trip-to-day 1-many, day-to-stop 1-many, polymorphic stop types.
- `C1-08` · easy · healthcare — a personal medication and symptom journal recording prescriptions, dose schedules, and daily symptoms. **Benchmark**: Modeled on the medication-tracking side of MyTherapy, where a patient records their prescriptions, each dose schedule, and daily symptom entries. **Focus**: patient-to-medication 1-many, medication-to-dose-schedule, symptom log as time-series rows.
- `C1-09` · easy · dining — a menu builder for a small restaurant chain: locations, menus, sections, items, and modifiers. **Benchmark**: Modeled on how Toast lets a restaurant define a menu of sections and items with add-on modifier groups, reused across several locations. **Focus**: menu-section-item nesting, item-to-modifier-group many-many, per-location overrides.
- `C1-10` · easy · collections — a board-game collection catalog with games, mechanics, designers, and play logs. **Benchmark**: Modeled on BoardGameGeek's collection feature, where a hobbyist catalogs owned games tagged by mechanic and designer and logs each play session. **Focus**: game-to-mechanic many-many, game-to-designer many-many, play-log 1-many.

---

## C2 Modeling + light algorithm (easy / medium)

- `C2-01` · easy · social — split shared expenses among friends: who paid, how to split, reduced to the fewest transfers. **Benchmark**: Modeled on Splitwise, which tracks who paid for what in a group and nets everyone's debts down to the minimum set of "you owe X" transfers. **Focus**: debt-graph simplification algorithm. (see examples/09)
- `C2-02` · easy · gaming — a single-elimination bracket generator: seed players, generate matchups, advance winners. **Benchmark**: Modeled on Challonge, the bracket tool that turns a seeded list of players into a tournament tree and advances winners round by round. **Focus**: bracket-tree construction and advancement.
- `C2-03` · easy · social — an anonymous gift-exchange pairing with exclusions and no self-assignment. **Benchmark**: Modeled on Elfster's Secret Santa draw, which secretly pairs each participant with a giftee while honoring "don't pair these two" exclusions. **Focus**: constrained derangement matching.
- `C2-04` · easy · education — a flashcard study scheduler that surfaces exactly the cards due for review today. **Benchmark**: Modeled on Anki's spaced-repetition scheduler, which each day surfaces exactly the cards whose review interval has elapsed. **Focus**: interval computation + due-set selection.
- `C2-05` · easy · events — a potluck dish coordinator where people claim what to bring and categories auto-balance. **Benchmark**: Modeled on a SignUpGenius potluck sheet, but smarter — it nudges claims so you don't end up with twelve desserts and no mains. **Focus**: category-balanced allocation.
- `C2-06` · easy · mobility — a road-trip carpool seat assignment from drivers, seat counts, riders, and stops. **Benchmark**: Modeled on the seat-matching step inside a carpool app like Waze Carpool, assigning riders to driver seats given pickup and dropoff points. **Focus**: constrained seat assignment.
- `C2-07` · medium · sports — a fantasy football scoring engine: compute team scores from weekly player stats and rank the league. **Benchmark**: Modeled on ESPN Fantasy Football's weekly scoring, which rolls each rostered player's real-game stats into a team score and reranks the league. **Focus**: scoring aggregation + ranking.
- `C2-08` · medium · gaming — skill-based matchmaking that forms balanced lobbies from players' ratings. **Benchmark**: Modeled on the TrueSkill matchmaking behind Xbox/Halo, which buckets players by rating and forms lobbies whose teams are as evenly matched as possible. **Focus**: rating buckets + balanced grouping.
- `C2-09` · medium · social — a "people you may know" suggestion walking the connection graph. **Benchmark**: Modeled on LinkedIn's People You May Know, which walks the connection graph to surface second-degree contacts ranked by shared connections. **Focus**: graph traversal + shared-neighbor ranking.
- `C2-10` · medium · education — a course-schedule builder that assembles a conflict-free timetable from chosen sections. **Benchmark**: Modeled on Coursicle, which assembles a conflict-free weekly timetable from the class sections a student wants to take. **Focus**: interval-conflict detection + feasible combination search.

---

## C3 Resource allocation + concurrency (easy / medium)

- `C3-01` · easy · logistics — a single-site package pickup locker: courier deposits, recipient retrieves by code, never double-book a slot. **Benchmark**: Modeled on a single Amazon Locker kiosk, where a courier drops a package into a free slot and the recipient opens it later with a one-time code. **Focus**: free-slot allocation, conditional update to prevent double-booking. (see examples/06)
- `C3-02` · medium · logistics — a city-wide pickup-locker network: reserve a slot before the courier departs, auto-release on timeout. **Benchmark**: Modeled on the Amazon Locker network at city scale, holding a slot at a chosen locker before dispatch and freeing it if the package never arrives. **Focus**: concurrent-reservation consistency, cached live availability. (see examples/07)
- `C3-03` · easy · fitness — gym equipment / bike booking so two people can't grab the same machine in a slot. **Benchmark**: Modeled on Peloton studio bike reservations, where each bike in a class time-slot can be held by only one rider. **Focus**: conditional update by affected rows to prevent double-booking.
- `C3-04` · easy · education — a university library study-room booking: one room, one time-slot, one group. **Benchmark**: Modeled on LibCal, the room-reservation system university libraries use so a study room can't be double-booked for the same hour. **Focus**: single-resource slot grab, conditional update.
- `C3-05` · easy · events — a small-theater seat selection that holds a chosen seat briefly before payment. **Benchmark**: Modeled on a single-venue box office on Eventbrite, where picking a seat holds it for a few minutes so two buyers can't claim it at once. **Focus**: seat hold, conditional update, timeout reclaim.
- `C3-06` · easy · office — single-floor desk hoteling: claim an open desk for the day, release it at day's end. **Benchmark**: Modeled on the desk-booking feature in Robin, where employees claim an open desk for the day on a floor map. **Focus**: per-day single-desk claim, conditional update.
- `C3-07` · easy · retail — an in-store pickup-counter slot: reserve a pickup time window at one store. **Benchmark**: Modeled on Best Buy in-store pickup, where a shopper reserves a counter time window and the store can't oversell that slot. **Focus**: slot reservation, conditional update.
- `C3-08` · medium · office — coworking hot-desk and meeting-room booking with no overlapping reservations. **Benchmark**: Modeled on WeWork's room and desk booking, which must reject any reservation that overlaps an existing one on the same resource. **Focus**: non-overlapping time intervals, concurrent grabs.
- `C3-09` · medium · dining — small-restaurant online reservations that hold a table and release it on a no-show. **Benchmark**: Modeled on Resy, which holds a limited number of tables per seating and releases a booking if the party never confirms or shows. **Focus**: conditional update + timeout release.
- `C3-10` · medium · mobility — an EV charging-stall reservation, first-come-first-served, released if the driver doesn't show in a window. **Benchmark**: Modeled on ChargePoint reservations, where a driver claims a stall first-come-first-served and loses the hold if they don't plug in within the grace window. **Focus**: grab + TTL release + cached availability.
- `C3-11` · medium · events — a general-admission ticket drop: limited inventory, hold on add-to-cart, release on abandon. **Benchmark**: Modeled on Ticketmaster's cart hold, which pulls a ticket from inventory when you add it and returns it if you don't check out in time. **Focus**: inventory decrement on hold, timeout release, no oversell.
- `C3-12` · medium · fitness — a popular-class waitlist that auto-promotes the next person when a spot frees. **Benchmark**: Modeled on ClassPass waitlists, which atomically promote the next person when someone cancels a full class. **Focus**: atomic spot release-to-waitlist-promote, conditional update.

---

## C4 Scheduled jobs + notification fan-out (medium)

- `C4-01` · medium · life — a subscription manager that aggregates subscriptions, reminds before renewal, and flags price hikes. **Benchmark**: Modeled on Rocket Money, which scans linked accounts for recurring charges, warns you before a renewal hits, and flags when a subscription's price jumps. **Focus**: scheduled scan by index, notification fan-out, price-hike anomaly detection. (see examples/10)
- `C4-02` · medium · productivity — remind before a free trial expires, then auto-downgrade the workspace. **Benchmark**: Modeled on how Notion emails you before a trial ends and idempotently drops the workspace to the free plan when it lapses. **Focus**: scan the index for expiring trials, notify, idempotent downgrade.
- `C4-03` · medium · reading — library loan due-date reminders and overdue fees. **Benchmark**: Modeled on Libby/OverDrive due-date handling, which reminds a borrower before a loan expires and accrues fees once it's overdue. **Focus**: scheduled due-date scan, notify, accruing overdue fees.
- `C4-04` · medium · healthcare — prescription refill reminders on a cycle, without pinging twice for the same fill. **Benchmark**: Modeled on the CVS app's refill reminders, which nudge you when a prescription is due to refill without reminding twice for the same fill. **Focus**: cyclical jobs, idempotent notification dedup.
- `C4-05` · medium · retail — a rewards-points expiry sweep: notify near expiry, batch-invalidate on the expiry date. **Benchmark**: Modeled on Starbucks Rewards star expiry, which warns members before stars lapse and batch-zeroes them on the expiry date. **Focus**: index-driven batch expiry, produce/send decoupling.
- `C4-06` · medium · retail — warranty / registration expiry reminders. **Benchmark**: Modeled on AppleCare renewal reminders, scanning registered devices whose coverage is about to lapse and batch-notifying owners. **Focus**: scheduled scan + notification fan-out.
- `C4-07` · medium · social — automatic birthday and anniversary greetings, exactly once per day. **Benchmark**: Modeled on Facebook's birthday reminders, which each morning gather the day's celebrants and prompt friends exactly once. **Focus**: scheduled fan-out + daily idempotency.
- `C4-08` · medium · productivity — a recurring-task generator that spawns the next instance on schedule without piling up duplicates. **Benchmark**: Modeled on Todoist recurring tasks, which regenerate the next due instance on its cadence without stacking duplicates when you've been offline. **Focus**: cron-style materialization, idempotent next-instance creation.

---

## C5 Storage tiering + content delivery (medium / hard)

- `C5-01` · medium · media — podcast streaming: store massive audio, multi-bitrate transcode, CDN delivery, high-write progress. **Benchmark**: Modeled on Spotify Podcasts, which stores huge audio libraries, transcodes to several bitrates, serves via CDN, and constantly saves each listener's playback position. **Focus**: object-storage tiering, async transcode, CDN, progress KV. (see examples/12)
- `C5-02` · hard · media — a photo-backup service: dedup-store hundreds of millions of photos, fast global viewing, async thumbnails. **Benchmark**: Modeled on Google Photos, which dedup-stores billions of uploads, tiers hot versus cold, and generates thumbnails asynchronously for instant scrolling worldwide. **Focus**: hash dedup, hot/cold tiering, CDN, async thumbnails.
- `C5-03` · medium · productivity — screen-recording sharing: upload, transcode, CDN playback, generate thumbnails. **Benchmark**: Modeled on Loom, where a finished screen recording is uploaded, transcoded, thumbnailed, and served back over CDN with a share link. **Focus**: large-file upload, async transcode, CDN, signed links.
- `C5-04` · hard · education — an on-demand course platform: long-video storage, adaptive bitrate, resume, CDN origin. **Benchmark**: Modeled on MasterClass VOD, which stores long lessons, streams adaptive bitrate, remembers where each learner stopped, and fronts origin with CDN. **Focus**: tiered storage, ABR transcode, high-write progress, CDN origin.
- `C5-05` · medium · productivity — large design-asset sharing: cold-archive exports and hand out temporary signed download links. **Benchmark**: Modeled on Dropbox Transfer, which parks large exported files in cheap storage and hands out expiring signed download links. **Focus**: object storage, hot/cold tiering, signed URLs, CDN.
- `C5-06` · medium · entertainment — a user-uploaded GIF wall with CDN hot content and a thumbnail pipeline. **Benchmark**: Modeled on Giphy, which serves wildly popular GIFs from CDN edges and runs every upload through a thumbnail/preview pipeline. **Focus**: object storage + hot-content CDN + async thumbnails.
- `C5-07` · medium · education — a lecture-slide and handout repository with page-preview generation and CDN delivery. **Benchmark**: Modeled on the file area of Canvas LMS, where instructors upload slide decks and students get fast page-preview thumbnails served from CDN. **Focus**: object storage, async preview render, CDN delivery.
- `C5-08` · medium · media — an avatar and cover-image service that derives display sizes and edge-caches them. **Benchmark**: Modeled on the image service behind Twitch profiles, which takes one uploaded avatar and derives every display size, cached at the edge. **Focus**: derivative generation, hot-image CDN, hash dedup.

---

## C6 Real-time + geo (medium / hard)

- `C6-01` · hard · mobility — shared-scooter operations: vehicle-location firehose, find-nearby, scan-to-unlock, bill by duration. **Benchmark**: Modeled on Lime, which tracks a city of scooters reporting position, lets riders find and scan-to-unlock the nearest one, and bills by ride time. **Focus**: split location write/read, geo query, conditional-update unlock. (see examples/13)
- `C6-02` · medium · food-delivery — a live map tracking the courier toward your door with an updating ETA. **Benchmark**: Modeled on the DoorDash live map, which ingests the Dasher's GPS pings and shows the pin creeping toward your door with an updating ETA. **Focus**: location firehose, nearby query, ETA.
- `C6-03` · medium · mobility — a nearby-charger finder showing the closest stations and which stalls are free right now. **Benchmark**: Modeled on PlugShare, which finds the closest charging stations to you and shows which stalls are free right now. **Focus**: geo-index nearby query, live availability status.
- `C6-04` · hard · services — roadside-assistance dispatch: locate the incident, find the nearest free tow truck, dispatch it. **Benchmark**: Modeled on AAA dispatch, which pins a stranded driver, searches for the nearest available tow truck, and assigns it. **Focus**: nearby query, availability filtering, dispatch.
- `C6-05` · medium · services — on-demand dog-walking matching that shows nearby available walkers and assigns the closest. **Benchmark**: Modeled on Rover, which shows nearby available walkers in real time and assigns the closest one to a booking. **Focus**: nearby matching, live availability.
- `C6-06` · medium · transit — real-time bus arrival tracking with per-stop arrival prediction. **Benchmark**: Modeled on the Transit app, which consumes each vehicle's GPS feed and predicts arrivals at the stops near you. **Focus**: location firehose, nearby stops, ETA prediction.
- `C6-07` · medium · travel — a "hotels near me tonight" map showing which nearby hotels still have rooms. **Benchmark**: Modeled on HotelTonight's map view, which pulls hotels around your location and shows which still have rooms for tonight. **Focus**: geo nearby query, live availability filter.
- `C6-08` · medium · food-delivery — a "near you and open now" restaurant discovery feed ranked by distance. **Benchmark**: Modeled on the Uber Eats home feed, which ranks restaurants that are both close to your address and currently open for delivery. **Focus**: geo-index nearby, open-now filter, distance ranking.

---

## C7 Integration + state machine (hard)

- `C7-01` · hard · support — customer-support ticketing: multi-channel intake, ticket state machine, SLA scan, cross-system compensation. **Benchmark**: Modeled on Zendesk, which funnels email/chat/web into one ticket, drives it through a status state machine, scans for SLA breaches, and reconciles across connected systems. **Focus**: multi-channel idempotent intake, state machine, SLA index scan, compensation. (see examples/14)
- `C7-02` · hard · retail — order-fulfillment orchestration chaining inventory, payment, and shipping, compensating on mid-flow failure. **Benchmark**: Modeled on Shopify's order fulfillment, which after checkout coordinates inventory reservation, payment capture, and shipping, rolling back partial steps when one fails. **Focus**: saga orchestration, state machine, cross-system compensation reconciliation.
- `C7-03` · hard · insurance — a claims-processing pipeline running appraisal, review, and payout across parties, rolling back on a failed step. **Benchmark**: Modeled on Lemonade's claims flow, which after a report runs appraisal, review, and payout across parties and compensates when a downstream step fails. **Focus**: claims state machine, multi-party integration, compensation.
- `C7-04` · hard · fintech — a loan-application approval pipeline with a multi-stage state machine gated by external checks. **Benchmark**: Modeled on Rocket Mortgage, which advances an application through document, underwriting, and approval stages gated by external credit and verification systems. **Focus**: multi-stage state machine, external-system integration, idempotency.
- `C7-05` · hard · productivity — multi-channel scheduling and reminder integration chaining a video link and calendar events with dedup. **Benchmark**: Modeled on Calendly, which takes bookings from several channels, provisions a Zoom link and calendar events, and dedupes duplicate confirmations. **Focus**: multi-channel idempotent intake, state machine, cross-system integration.
- `C7-06` · hard · retail — a return (RMA) flow chaining refund, restock, and carrier pickup, compensating on mid-flow failure. **Benchmark**: Modeled on Amazon Returns, which on an RMA coordinates refund, restock, and carrier pickup and compensates when one leg fails. **Focus**: return state machine, multi-system integration, compensation reconciliation.

---

## C8 Consistency + financial correctness (hard)

- `C8-01` · hard · fintech — buy-now-pay-later installments: Decimal amounts, idempotent charge, gateway reconciliation, strict installment state machine. **Benchmark**: Modeled on Affirm, which splits a purchase into scheduled installments, charges each idempotently, reconciles against the gateway, and marches the plan through a strict state machine. **Focus**: amount precision, idempotency, define-the-authority reconciliation, state machine. (see examples/15)
- `C8-02` · hard · payments — a digital-wallet peer-to-peer transfer on a double-entry ledger with no double-spend. **Benchmark**: Modeled on Venmo, which moves money between wallets on a double-entry ledger, makes each transfer idempotent, and never lets a balance go wrong. **Focus**: Decimal, double-entry, idempotency, no double-spend.
- `C8-03` · hard · cloud — usage-based billing: accumulate usage, invoice idempotently, reconcile against the raw meters. **Benchmark**: Modeled on AWS metered billing, which aggregates fine-grained usage events, invoices idempotently, and reconciles the bill back to the raw meters. **Focus**: usage aggregation, idempotent charge, reconciliation.
- `C8-04` · hard · retail — a gift-card / store-balance ledger with idempotent top-up and redemption that can never overspend. **Benchmark**: Modeled on the Amazon gift-card balance, which ledgers every top-up and redemption idempotently so the balance can never be overspent. **Focus**: balance ledger, idempotent redemption, no double-spend.
- `C8-05` · hard · fintech — payroll disbursement: a scheduled batch payout, exactly-once, reconciled against the bank. **Benchmark**: Modeled on Gusto payroll, which on payday fires a batch of direct deposits exactly once and reconciles them against the bank's return file. **Focus**: scheduled batch, exactly-once, bank reconciliation.
- `C8-06` · hard · fintech — brokerage order settlement (no HFT): an order-to-fill-to-settlement state machine with penny-correct amounts. **Benchmark**: Modeled on Robinhood's post-trade settlement, which moves an order through fill and settlement with penny-correct cash and share accounting. **Focus**: order-fill-settlement state machine, amount consistency.

---

## C9 Network + scale / fan-out (hard)

- `C9-01` · hard · live — live scores plus a live-comment stream: millions of long connections, two-level fan-out, rate-limit + sampling. **Benchmark**: Modeled on ESPN live scores blended with a Twitch-style comment stream, pushing one event to millions of sockets while rate-limiting and sampling the chat. **Focus**: two-level fan-out, long-conn vs polling, rate-limit sampling, seq backfill. (see examples/16)
- `C9-02` · hard · live — a live-auction bid broadcast pushing every bid to millions of watchers at low latency. **Benchmark**: Modeled on Whatnot live auctions, which broadcast every incoming bid to all watchers instantly while keeping the bid order consistent. **Focus**: low-latency fan-out, bid consistency, rate-limiting.
- `C9-03` · hard · retail — a limited sneaker drop: millions of concurrent orders, prevent oversell, queue to shed load. **Benchmark**: Modeled on Nike SNKRS drops, which absorb a flash flood of buyers for a few hundred pairs, queue them, and never oversell. **Focus**: grab-without-oversell, queueing, scale.
- `C9-04` · hard · betting — real-time sports-odds push: odds changes streamed to millions with low latency and consistency. **Benchmark**: Modeled on DraftKings live betting, which streams odds updates to millions of bettors with low latency and no stale-price bets. **Focus**: low-latency fan-out, odds consistency, connection management.
- `C9-05` · hard · media — an election-night live vote-count dashboard fanned out to millions of readers. **Benchmark**: Modeled on the NYT election needle, which fans a continuously updating national count out to millions of simultaneous readers. **Focus**: read amplification, fan-out, snapshot alignment.
- `C9-06` · hard · gaming — a battle-royale spectator and kill-feed fan-out per match. **Benchmark**: Modeled on the Fortnite spectate and kill-feed, which fans match events out to everyone watching a given game at once. **Focus**: shard per match, rate-limiting, sampled fan-out.

---

## C10 Eventual consistency + offline edge (hard)

- `C10-01` · hard · logistics — a pickup-locker open platform whose lockers open even offline and reconcile with the backend later. **Benchmark**: Modeled on Amazon Locker as a shared platform, whose lockers must open on a valid code even when the network is down and reconcile with the backend afterward. **Focus**: offline validation, self-contained signed pickup code, define-the-authority convergence. (see examples/08)
- `C10-02` · hard · productivity — offline-first note and task sync that merges conflicts after reconnecting. **Benchmark**: Modeled on Notion's offline editing, where changes made without a connection merge and resolve conflicts once the client syncs back. **Focus**: offline editing, conflict merge, define-the-authority.
- `C10-03` · hard · retail — a POS that keeps ringing sales when the network is down and reconciles after reconnect. **Benchmark**: Modeled on Square Terminal's offline mode, which keeps accepting card sales during an outage and settles them idempotently once back online. **Focus**: offline processing, reconnect reconciliation, idempotency.
- `C10-04` · hard · transit — a subway-gate offline fare validation: tap in even when the gate is offline, charge and reconcile later. **Benchmark**: Modeled on the Clipper/OMNY transit gates, which let a card tap through during a backend outage and settle the fare afterward. **Focus**: self-contained credential offline validation, after-the-fact reconciliation.
- `C10-05` · hard · smart-home — a smart-lock / hotel keyless entry that opens on a signed credential offline and syncs logs later. **Benchmark**: Modeled on August smart locks and hotel BLE keys, which open on a cryptographically signed credential with no network and upload access logs afterward. **Focus**: signed-credential offline validation, log convergence.

---

## C11 Geo-scheduling + capacity balancing (hard)

- `C11-01` · hard · logistics — a pickup-locker platform that at order time recommends and reserves a nearby slot with city-wide balancing. **Benchmark**: Modeled on Amazon Locker at platform scale, which at checkout suggests and holds a convenient nearby locker while balancing capacity across the city. **Focus**: geo-scheduling, capacity balancing, load shedding. (see examples/08)
- `C11-02` · hard · food-delivery — cloud-kitchen order routing that assigns orders to the nearest kitchen with capacity and sheds load at peak. **Benchmark**: Modeled on CloudKitchens, which routes each order to the closest kitchen that still has cooking capacity and sheds load during rushes. **Focus**: geo + capacity scheduling, load distribution.
- `C11-03` · hard · retail — fulfillment-center order splitting that routes to an FC with stock and capacity and balances across warehouses. **Benchmark**: Modeled on Amazon's fulfillment-center assignment, which splits and routes an order to warehouses that have both the stock and the throughput. **Focus**: nearby + inventory + capacity scheduling, balancing.
- `C11-04` · hard · mobility — bike-share rebalancing that predicts empty/full stations and dispatches trucks under capacity limits. **Benchmark**: Modeled on Citi Bike rebalancing, which forecasts which docks will run empty or full and dispatches trucks to move bikes within truck capacity. **Focus**: capacity prediction, dispatch, balancing.
- `C11-05` · hard · mobility — charging-network cross-station load balancing that steers drivers to less-busy stations. **Benchmark**: Modeled on EVgo network steering, which nudges drivers toward nearby less-congested stations to spread charging demand. **Focus**: capacity balancing, geo steering, load shedding.

---

## C12 Permissions & sharing (easy / medium)

- `C12-01` · easy · productivity — shared documents with owner, editor, and viewer roles plus a shareable link. **Benchmark**: Modeled on Google Docs sharing, where each document grants people owner, editor, or viewer access and can expose a link with a fixed role. **Focus**: user-to-doc permission junction, role enum, share-link token.
- `C12-02` · easy · cloud — a folder tree where granting access to a folder cascades to everything nested inside. **Benchmark**: Modeled on Dropbox shared folders, where granting access to a folder cascades to every file and subfolder nested inside it. **Focus**: hierarchical resources, permission inheritance vs override.
- `C12-03` · easy · media — private / unlisted / public visibility on uploads, where unlisted is reachable only by link. **Benchmark**: Modeled on YouTube's video visibility settings, where each upload is private, unlisted, or public and unlisted is reachable only by link. **Focus**: visibility enum, link-token access, per-resource scope.
- `C12-04` · easy · education — course roster roles where the same person can be instructor, TA, student, or auditor across courses. **Benchmark**: Modeled on Canvas course enrollments, where the same person can hold different roles across courses and each role unlocks different actions. **Focus**: user-to-course role junction, role-scoped capability, multi-role per user.
- `C12-05` · easy · healthcare — patient record sharing where a patient grants scoped, revocable access to caregivers and providers. **Benchmark**: Modeled on MyChart proxy access, where a patient grants a caregiver or provider scoped, revocable access to their records. **Focus**: grant entity, scope + expiry, revocation.
- `C12-06` · easy · productivity — a team workspace with admin, member, and guest tiers of reach. **Benchmark**: Modeled on Slack workspace roles, where members are admins, regular members, or single-channel guests with different reach. **Focus**: workspace-to-user membership, tier enum, guest scoping.
- `C12-07` · medium · cloud — an org-team-project role hierarchy that resolves a user's effective permission on a resource. **Benchmark**: Modeled on GitHub's org/team/repo permissions, where a user's effective access to a repo is the max across their team memberships and direct grants. **Focus**: layered role sources, effective-permission computation, precedence.
- `C12-08` · medium · productivity — expiring, scoped share links with per-link permissions and an access audit. **Benchmark**: Modeled on Notion's share-to-web links, which can be view-only or editable, optionally expire, and are tracked for who opened them. **Focus**: link tokens as first-class grants, scope + TTL, access log.
- `C12-09` · medium · media — granular collaborator permissions on a project separating view, comment, and edit. **Benchmark**: Modeled on Figma's file permissions, which separate can-view, can-comment, and can-edit and let a project's default cascade to its files. **Focus**: fine-grained action grants, project-to-file default cascade.
- `C12-10` · medium · healthcare — break-glass emergency access that overrides restrictions but forces an audit trail. **Benchmark**: Modeled on Epic's break-glass access, where a clinician can override restrictions in an emergency but every such access is logged and reviewed. **Focus**: override grant path, forced audit logging, post-hoc review.

---

## C13 Rating, review & aggregate score (easy / medium)

- `C13-01` · easy · retail — product reviews with a star average and count, one review per verified buyer. **Benchmark**: Modeled on Amazon product reviews, where each verified buyer leaves one star rating and the listing shows a running average and total count. **Focus**: review entity, one-per-user constraint, denormalized average + count.
- `C13-02` · easy · dining — restaurant ratings with an overall star plus per-category sub-scores. **Benchmark**: Modeled on Yelp reviews, which capture an overall star rating plus optional sub-scores and roll them into the business page average. **Focus**: multi-facet rating, aggregate per facet, recompute on write.
- `C13-03` · easy · travel — stay reviews gated so only a guest who completed the stay can review. **Benchmark**: Modeled on Airbnb reviews, where only a guest who actually completed a stay can review it, and host and guest reviews unlock together. **Focus**: eligibility gating from a completed booking, aggregate rating.
- `C13-04` · easy · media — thumbs up/down with a denormalized like count on each piece of content. **Benchmark**: Modeled on YouTube's like/dislike, where each viewer casts at most one signal and the like count is kept denormalized for fast display. **Focus**: single-vote-per-user, denormalized counter, toggle handling.
- `C13-05` · easy · services — post-service ratings tied to a specific completed job, two-sided. **Benchmark**: Modeled on Uber's post-trip rating, where rider and driver each rate the specific completed trip and it folds into a rolling average. **Focus**: rating bound to a job, two-sided rating, running average.
- `C13-06` · easy · retail — helpful / not-helpful votes on reviews to sort the most useful to the top. **Benchmark**: Modeled on Amazon's "was this review helpful," where readers vote reviews up or down to sort the most useful to the top. **Focus**: votes on reviews, helpfulness score, sort key.
- `C13-07` · medium · media — a weighted "top rated" ranking that discounts low-volume and stale titles. **Benchmark**: Modeled on IMDb's weighted rating, which blends a title's raw average with its number of votes so a handful of 10s can't top a broadly loved classic. **Focus**: Bayesian/weighted aggregate, volume + recency weighting, batch recompute.
- `C13-08` · medium · dining — review-spam detection that quarantines suspected fake reviews out of the visible score. **Benchmark**: Modeled on Yelp's review filter, which quarantines suspected fake or incentivized reviews so they don't count toward the visible rating. **Focus**: signal-based filtering, quarantine state, aggregate excludes filtered.
- `C13-09` · medium · travel — an aggregate score combining sub-ratings into one number plus a per-category breakdown. **Benchmark**: Modeled on Booking.com's review score, which combines cleanliness, location, and staff sub-scores into a single number plus a per-category breakdown. **Focus**: multi-dimensional aggregation, weighted composite, per-category rollup.
- `C13-10` · medium · services — a provider reputation score that weights recent transactions more heavily. **Benchmark**: Modeled on eBay's seller feedback, which weights recent transactions more heavily so a seller's reputation reflects current behavior. **Focus**: time-decayed reputation, windowed aggregates, incremental update.

---

## C14 Search, filter & faceted browse (easy / medium)

- `C14-01` · easy · retail — product-catalog filtering by category, price, brand, and size. **Benchmark**: Modeled on Target's product-listing filters, where a shopper narrows a category by price range, brand, and size and sees how many items match. **Focus**: normalized filterable attributes, multi-facet filter, result count.
- `C14-02` · easy · travel — flight search filtered by stops, airline, departure window, and price. **Benchmark**: Modeled on Google Flights filters, which pare a result set by number of stops, airline, departure window, and price ceiling. **Focus**: attribute filters, range filters, combine predicates.
- `C14-03` · easy · dining — restaurant browse by cuisine, price tier, dietary tags, and open-now. **Benchmark**: Modeled on Yelp's search filters, which narrow restaurants by cuisine, price tier, dietary tags, and whether they're open now. **Focus**: tag/enum filters, boolean predicates, faceted narrowing.
- `C14-04` · easy · reading — a library catalog search filtered by author, genre, availability, and format. **Benchmark**: Modeled on a public-library catalog / Libby search, filtering titles by author, genre, format, and whether a copy is available. **Focus**: attribute filters, availability filter, sort by relevance/date.
- `C14-05` · easy · events — event discovery by date range, category, distance, and free-vs-paid. **Benchmark**: Modeled on Eventbrite's browse filters, which narrow events by date, category, distance, and whether they're free or paid. **Focus**: range + enum filters, distance bucket, combined facets.
- `C14-06` · easy · retail — a faceted filter that shows live per-option result counts as you narrow. **Benchmark**: Modeled on Newegg's faceted sidebar, which shows next to every filter option how many products would remain if you picked it. **Focus**: facet-count computation, dynamic narrowing, count-per-value.
- `C14-07` · medium · retail — keyword search with autocomplete suggestions and typo tolerance. **Benchmark**: Modeled on Amazon's search box, which suggests completions as you type and still finds products when you misspell them. **Focus**: inverted / prefix index, fuzzy match, ranked suggestions.
- `C14-08` · medium · travel — sort, filter, and paginate a huge result set with stable cursors. **Benchmark**: Modeled on Booking.com's results, which sort by price or rating, apply many filters, and page through thousands of stays without duplicates or skips. **Focus**: cursor pagination, stable sort keys, filter + sort interaction.
- `C14-09` · medium · dining — a "best match" ranking blending text relevance, distance, and rating. **Benchmark**: Modeled on Yelp's default best-match sort, which ranks results by a mix of text relevance, distance, and star rating. **Focus**: multi-signal ranking score, weighting, tie-breaking.
- `C14-10` · medium · reading — a "recommended for you" filter over the catalog and a reader's history. **Benchmark**: Modeled on the Kindle Store's recommendations, which filter the catalog against a reader's genres and past purchases. **Focus**: candidate filtering by profile, scoring against history, exclusion of owned.
</content>
</invoke>
