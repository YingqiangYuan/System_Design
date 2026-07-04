# Practice Seven, Scooter-Sharing Operations: The First Problem Weighted Toward Real-Time and Geography

> This is the second mid-to-senior-level problem in the practice section, continuing the gear-shift approach set out in chapter 11: the data model and API get covered quickly, hitting only the load-bearing walls, and the time and space go to the system. The previous chapter's podcast streaming problem had its crux in storage and networking (where do massive large files go, how do you make them start instantly worldwide) — this chapter wears an entirely different face. The problem is "design a scooter-sharing operations system," like Lime or Bird, the kind of electric scooter service where you scan a code on the street and ride off. Its difficulty also lives in two things: real-time (tens of thousands of scooters in a city, each reporting its location and battery every few seconds — a never-ending flood of high-frequency writes) and geography (a user standing on a street corner needs to instantly find a nearby ride-able scooter, which is a range query over a massive number of real-time moving points). You'll see the modeling wrap up just as fast, with all the effort spent on "how to withstand this flood, and how to run geo-queries on top of it."

---

## 1. Clarification and Scoping

Shifting gears doesn't mean skipping clarification. This problem in particular has several clarifying questions that directly determine the system's skeleton, especially "how frequently do scooters actually report" — once that number comes out, the nature of the entire problem is set.

Interviewer:

> Design a scooter-sharing operations system, similar to Lime or Bird. Users can find a nearby scooter, scan to unlock it, ride it, and get charged by ride duration when they return it. Operations needs to be able to see fleet status and do dispatch/rebalancing.

A good candidate doesn't jump straight to a diagram — they ask about scope and scale first. Notice that every question the student asks below is aimed at "would this answer change my design."

Student:

> Let me separate the two sides first. This system has a rider side (find, unlock, return a scooter) and an operations side (view the fleet, dispatch and recover). Do I need to build both, or is the rider side primary?

Interviewer:

> Both are needed, but the rider side is the main line. On the operations side, just get the dispatch story clear — you don't need to build a complete back office.

Student:

> I understand the rider side's core scenarios to be four things: find a nearby available scooter, scan to unlock, ride, and return with duration-based billing. Correct? I'd like to put payment details and the scooter's onboard firmware out of scope.

Interviewer:

> Correct, just those four. For payment, stop at "calculate how much to charge" — the actual charge goes through a third party, don't build that. Firmware is also out of scope — you just handle the data the scooter reports up.

With scope narrowed, next comes scale. The real watershed of this problem is hiding in the next question.

Student:

> I want to confirm scale. Roughly how many scooters in one city? How often does each scooter report its location and battery?

Interviewer:

> Tens of thousands of scooters in one city. Each scooter, while online, reports its latitude/longitude and battery level every few seconds.

At this point, the crux of the problem surfaces. Tens of thousands of scooters, every few seconds, means **tens of thousands of writes per second, nonstop** — this isn't an ordinary user-request volume, it's a continuous flood. At the same time, users finding scooters means running "which available scooters are nearby" geo-range queries over this constantly moving point cloud. Put together, this pins the problem down from a modeling problem to a real-time-plus-geography problem. The student should now write down both the scope and the technical prediction.

Student:

> Let me set the scope: rider side primary, covering find, unlock, ride, and return-with-billing, plus dispatch on the operations side; not doing payment/charging details, not doing hardware firmware. I predict the technical center of gravity is in two places: real-time (tens of thousands of scooters reporting every few seconds is a flood of tens of thousands of writes per second — can we withstand it) and geography (querying "nearby available scooters" over a massive number of real-time moving points — can we query it fast). I'll put my effort there going forward.

---

## 2. Building the Data Model (Quickly)

The ER diagram in your head needs to be complete, but you only speak the load-bearing walls out loud. Watch the student declare the level of detail in one line, then only call out key fields that pull on the system.

Student:

> I'll move quickly through the data model, only calling out core entities and key fields that pull on the system, without reciting every detail field, to save time for the system. Three core entities: Scooter, Ride (one trip), and User. A scooter can be in at most one active ride at a time; a ride belongs to one user and one scooter.

On the whiteboard, they write out key fields for only two entities, waving off the rest in one line.

**Scooter** — only the key fields:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| id | int | Scooter identifier |
| lat | Decimal | Latitude, used directly by the nearby-scooter geo-query |
| lng | Decimal | Longitude, same as above |
| battery | int | Battery percentage; below a threshold it goes to maintenance, affecting rideability |
| status | str | Scooter state: available / riding / low_battery / maintenance — determines whether it can be unlocked |

**Ride** — only the key fields:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| id | int | Ride identifier |
| user_id | int | Who rode it |
| scooter_id | int | Which scooter |
| started_at | datetime | Start time — billing is calculated from this to the end time |
| ended_at | datetime | End time, written when the ride is returned |
| fare | Decimal | This ride's fare, using Decimal rather than float |

User only has id and account fields — routine, no system-level difficulty, waved off in one line. Scooter brand, model, and rollout date are similarly static metadata, just stored in the relational database.

Interviewer:

> I notice you put `lat`, `lng`, `battery`, and `status` directly on Scooter. These are fields that change every few seconds — are you really going to keep them right on this table, updated every few seconds?

This question lands squarely on the problem's first system decision. The student can't be vague here.

Student:

> Good question — the answer is no. I drew them on Scooter to keep the domain model complete, to express that "a scooter logically has a location, battery, and status." But physically, they will absolutely not all sit in one relational table being updated every few seconds. Location in particular — changing every few seconds and used for range queries — will go into a dedicated geo-store on its own; the relational Scooter table only keeps relatively stable information and a possibly-delayed status snapshot. This split is the core system decision in this problem, and I'll go into it during component selection.

The student doesn't expand here, just plants the seed. That's the point of "naming key fields": `lat`, `lng`, `battery`, and `status` are the door into the system, not a checklist to recite exhaustively. Their high-frequency-change nature directly determines how storage gets split later.

---

## 3. Growing an API From the Model (Only the Core Endpoints)

The API also only covers two or three core endpoints, with the rest grouped and waved off. Watch the student declare this first, then define only the load-bearing primitive operations.

Student:

> I'll only cover the core endpoints too. What best captures this problem's system character are three: a scooter reporting its location (high-frequency write), querying nearby available scooters (geo read), and updating a scooter's status (both unlock and return need to change it). The rest, like ride history and user lookups, are standard CRUD, and I won't expand on them. Let me define a few low-level primitive operations first.

```python
from decimal import Decimal
from datetime import datetime
from pydantic import BaseModel

class ScooterLocation(BaseModel):
scooter_id: int
lat: Decimal
lng: Decimal
battery: int
reported_at: datetime             # timestamp when the scooter sent this report

class NearbyQuery(BaseModel):
lat: Decimal                      # user's latitude
lng: Decimal                      # user's longitude
radius_m: int                     # search radius, meters

class NearbyScooter(BaseModel):
scooter_id: int
lat: Decimal
lng: Decimal
battery: int
distance_m: int                   # distance from the user

def ingest_location(loc: ScooterLocation) -> None:
# step 1: receive one scooter's location and battery report
# step 2: this write is extremely high-frequency (tens of thousands of scooters every few seconds), so it can't go straight to the primary database
# step 3: write into a dedicated geo-store / stream buffer, choice covered in section 6
...

def query_nearby(q: NearbyQuery) -> list[NearbyScooter]:
# step 1: run a range query in the geo-store, centered on (lat, lng) with radius radius_m
# step 2: only return scooters with status available (exclude low-battery, maintenance, and in-ride ones)
# step 3: sort by distance and return; this read is also very high-frequency, needs a geo-index, not a full scan
...

def update_scooter_status(scooter_id: int, expect: str, to: str) -> int:
# step 1: conditionally change the status: only change it to `to` if the current status equals `expect`
# step 2: return the number of affected rows (1 means it succeeded, 0 means the status was no longer `expect`, so nothing changed)
# step 3: this is the key mechanism preventing two people from unlocking the same scooter at once — see section 4
...
```

Interviewer:

> Why not write `update_scooter_status` as a straightforward two-step "check current status, and if it's available, set it to riding"? Why does it have to be a conditional update, checking affected rows?

Student:

> Because there's a gap between "check first, then update" as two steps. Two users scan the same idle scooter at the same time — both see available, both think they can unlock it, and both go update it, resulting in the scooter being unlocked twice. Turning it into a single conditional update — "only change to riding if it's still available" — plus checking the affected row count, welds that gap shut: the database guarantees this "peek plus change" is atomic, so of the two users, only one can get a row count of 1, and the other necessarily gets 0, meaning "you were too late."

This one small function already embeds a key mechanism for this problem: conditional updates to contend for a shared resource. The student stops there, leaving the full concurrency walkthrough for section 4. That's the rhythm of a mid-level answer: the interface just sketches the skeleton, the weight comes later.

---

## 4. Stringing Together the Core Flow (Business-Level Actions)

There are three business actions: unlock to start a ride, return and bill, and the scooter's own reporting. Unlock is the most demanding main flow — let's see how it strings the primitives together, especially the concurrency part.

Student:

> The unlock business function strings together "confirm the scooter is ride-able, atomically claim it, and open a ride" — the key is the concurrency safety in the middle step.

```python
class UnlockRequest(BaseModel):
user_id: int
scooter_id: int

class UnlockResponse(BaseModel):
success: bool
ride_id: int | None = None
message: str | None = None

def unlock_scooter(req: UnlockRequest) -> UnlockResponse:
# step 1: read this scooter's status and battery; if it's not available, or battery is too low, return not-unlockable immediately
# step 2: atomically claim the scooter: call update_scooter_status(scooter_id, expect="available", to="riding")
#         check the affected row count. 0 means someone else claimed it a moment earlier — return "scooter already taken"
# step 3: only a count of 1 counts as a successful claim; create a Ride, started_at = now, record the start location
# step 4: steps 2 and 3 happen in the same transaction, to avoid a half-finished state of "claimed the scooter but never opened a ride"
# step 5: send the unlock command to the hardware, return ride_id
...
```

Interviewer:

> You already checked status is available in step 1 — why does step 2 check `expect="available"` again? Looks redundant.

Student:

> It's not redundant — that's exactly the point. Step 1's check is only a "pre-check," used to quickly weed out obviously unrideable scooters (in maintenance, too low battery), giving the user a friendly message. But between step 1's check and step 2's actual update, there's a time gap — during that gap, someone else may already have claimed the scooter. So the thing that actually guarantees concurrency correctness is step 2's conditional update — that's the authoritative judgment. The pre-check serves the experience (an early heads-up); the conditional update serves correctness (who really got it). This is a recurring move throughout this series: correctness belongs to the database's atomic conditional update, don't rely on check-then-act.

Interviewer:

> Good. What about returning the scooter?

Student:

> Returning strings together "end the ride, calculate the fare, and put the scooter back in the available pool." Billing lands in this step.

```python
class EndRideRequest(BaseModel):
ride_id: int
end_lat: Decimal
end_lng: Decimal

class EndRideResponse(BaseModel):
fare: Decimal
duration_min: int

def end_ride(req: EndRideRequest) -> EndRideResponse:
# step 1: read this Ride, get started_at; if it's already ended, return directly (idempotent, prevents duplicate returns)
# step 2: ended_at = now, compute duration = ended_at - started_at
# step 3: calculate fare by duration (base fare plus per-minute rate, using Decimal), write it back to Ride
# step 4: put the scooter back into the available pool: update_scooter_status(scooter_id, expect="riding", to="available")
#         and record this scooter's location at the drop-off point
# step 5: steps 2, 3, and 4 happen in the same transaction, guaranteeing "end, bill, and release" succeed or fail together
...
```

Interviewer:

> Step 3 says you bill by duration. If the scooter was reporting location the whole ride, do you use any of those location points to calculate the fare?

Student:

> This problem's billing model is duration-based (base fare plus per-minute rate), so billing only needs the two timestamps `started_at` and `ended_at`; the string of location reports in between has nothing to do with billing. Those locations are for operations to view the trail and for geo-queries — they don't feed into billing. I deliberately made billing depend only on two timestamps, to keep it simple, reproducible, and unaffected by any loss or delay in the high-frequency reporting data.

Last is the flood itself, scooter reporting. It's the entire source of this problem's write pressure, but its business logic is extremely thin.

Student:

> The scooter-reporting action is almost a one-liner in code, but it's the source of the entire problem's write pressure.

```python
def report_location(loc: ScooterLocation) -> None:
# step 1: directly call ingest_location(loc), swallowing this report into the geo-store / stream buffer
# step 2: if battery is found below a threshold, asynchronously trigger a status transition (available -> low_battery, see the state machine at the end of section 4)
# step 3: this function gets called tens of thousands of times per second, so it must stay extremely lightweight — any heavy work (aggregation, persisting) must be done asynchronously, never on the reporting path
...
```

These three business functions: unlock is heavy on concurrency, return is heavy on transactions and billing, and reporting is thin to the point of being nearly invisible yet carries the entire write load. The real weight isn't in their code, but in what's behind them: where location needs to live to withstand tens of thousands of writes per second, how the geo-query stays fast, and how status stays consistent under concurrency. That's the hallmark of a mid-level problem — the functions are thin, the system is thick.

Before moving into the main event, let's draw out the scooter state machine on its own, since unlock, return, low-battery, and dispatch all coordinate through it.

```mermaid
stateDiagram-v2
[*] --> available: scooter comes online
available --> riding: unlock succeeds (conditional update)
riding --> available: returned
available --> low_battery: reported battery below threshold
low_battery --> maintenance: dispatched for recovery/charging
maintenance --> available: fully charged, redeployed
```

Every arrow in the state machine corresponds to a business action or an operations rule: available to riding via unlock's conditional update, riding back to available via return, available to low_battery via the battery check in reporting, low_battery to maintenance via dispatch recovery, and maintenance back to available via redeployment. There's a deliberate trade-off here: if the battery drops below the threshold mid-ride, this version doesn't transition directly from riding to low_battery — it waits until the ride ends and returns to available, and lets the next report's battery check push it to low_battery, so a scooter doesn't get marked unrideable in the middle of someone's ride. Having it drawn out means selection and deep-dives later can just point at it.

---

## 5. Attaching Requirements

At this point, the interviewer steers the conversation toward "how good does this system need to be." This section's dialogue walks through non-functional requirements one by one, each tied back to the implementation. You'll notice this section barely discusses "is the billing correct" — it's entirely about "can it hold up given how frequent and real-time this is."

Interviewer:

> I understand the functionality. What do you think this system should care about most at the non-functional level?

Student:

> Let me count them — five main ones: the massive volume of location reporting needs to be a high-frequency write we can withstand; finding nearby scooters needs to be fast, and it's a query over constantly moving points; unlocking must not let a scooter get unlocked twice under concurrency; billing needs to be accurate; and operations dispatch, a broad-sweep task, mustn't drag down production.

Interviewer:

> First one, high-frequency writes. How big is the volume exactly, and why is it the hardest bone in this problem?

Student:

> Tens of thousands of scooters, every few seconds, means tens of thousands of writes per second, and unlike user requests, it doesn't have peaks and valleys — it's a constant, nonstop flood. This directly rules out writing every report straight to the relational primary database, which would instantly saturate its connections and transactions. It has to go through the path in `report_location` calling `ingest_location`, landing first in storage or a stream buffer built for high-frequency writes, then aggregated asynchronously. And each report is small, and losing one or two is tolerable (the next one arrives seconds later) — this "high-frequency, small, loss-tolerant" write is inherently a different animal from the primary database and should be kept separate.

Interviewer:

> Second, finding nearby scooters fast, and you said it's over moving points. Where's the difficulty?

Student:

> The difficulty is two things stacked together. One is the range query itself — "which scooters are within 300 meters of me" — if you run that as a relational database range scan over lat/lng, computing distance for tens of thousands of points every time is slow and CPU-heavy. Two, these points keep changing constantly, so both writes and reads are high-frequency. So we need a dedicated geo-index (for example Redis's GEO, backed by geohash), which encodes 2D coordinates into a sortable one-dimensional key, so range queries can use the index to quickly locate candidates rather than computing distance over the full table. I'll go into this more during component selection.

Interviewer:

> Third, unlock concurrency. You already covered the conditional update — let's reconcile it once more here.

Student:

> It relies on `unlock_scooter`'s step 2, the `update_scooter_status(expect="available", to="riding")` call plus checking the affected row count. Two people scanning the same scooter at once — the database guarantees only one update can match the "still available" condition and get row count 1, the other necessarily gets 0. Correctness rests entirely on this atomic update, not on the pre-check.

Interviewer:

> Fourth, accurate billing. Is this actually hard in this problem?

Student:

> Honestly, no, and I won't overstate it. Billing only depends on Ride's `started_at` and `ended_at`, computed by duration, using Decimal to avoid floating-point error, calculated once inside `end_ride`'s transaction. It's a standard relational-database transaction task, and correctness is easy to guarantee. I'll cover it clearly, but I won't pretend it's as hard as the high-frequency writes or the geo-query. This problem's center of gravity is clearly in real-time and geography.

Interviewer:

> Finally, dispatch — this broad-sweep task — why call it out separately?

Student:

> Because it runs on a completely different rhythm from online requests. Dispatch needs to answer "which low-battery scooters need recovery, which regions are short on scooters and need restocking" — it has to scan the whole city's scooter locations and batteries, a large-scale batch analysis that might read tens of thousands of records per run and compute aggregates. This kind of work absolutely can't be shoved into the online request path, or it'll compete for resources with finding scooters and unlocking. It should be offline batch processing: periodically export a snapshot from the location store, compute dispatch recommendations offline, then push them to operations. That way online only handles real-time, offline only handles batch, and they don't interfere with each other.

This entire section barely mentions data-modeling correctness (aside from lightly touching on billing), because that's not this problem's difficulty. Every requirement here is asking "is it frequent enough, real-time enough, large-scale enough, can it hold up." This is the character of this real-time-and-geography problem.

---

## 6. Choosing Building Blocks for Each Requirement

In real interviews, the component-selection step is almost entirely the interviewer pressing on component after component, asking "what do you pick, why not something else." Let's follow that, and for each one clearly explain why not the alternative.

Interviewer:

> Start with the hardest one, the massive location reporting. Where do these tens of thousands of writes per second land?

Student:

> Split into two parts. The hot part (each scooter's latest location, needed for geo-queries) goes into an in-memory store with a geo-index — I'd pick Redis's GEO. It encodes each scooter's latest lat/lng using geohash into a sorted set; a single GEOADD updates the location, and GEOSEARCH runs the range query, both reads and writes staying in memory and extremely fast. The cold part (historical location trails, for operations and dispatch) doesn't go into Redis — it's written into a stream buffer (like Kafka), then asynchronously aggregated into cheaper storage.

Interviewer:

> Why not write every report straight to the relational primary database? Why not just use a relational table with geo extensions (like PostGIS)?

Student:

> Writing straight to the relational primary database won't work — tens of thousands of constant writes per second would saturate the primary's connection pool and transaction log, dragging down the normal ride and billing transactions too; using a high-frequency location stream to squeeze out the database that needs to guarantee correctness is trading your lifeline for secondary data. A geo-extended relational database (PostGIS) can do geo-queries, but its strength is complex spatial analysis and durability, not refreshing location tens of thousands of times per second — that frequency would still overwhelm it, and my location data here can tolerate loss, so it doesn't need that level of durability and transactionality. Redis GEO is the opposite: it sacrifices strong durability in exchange for in-memory-level high-frequency reads and writes, which matches "latest location" data — hot and loss-tolerant — perfectly.

Interviewer:

> For location history, you said it goes into a stream buffer then gets aggregated. Why not just periodically dump it out of Redis directly?

Student:

> That could supplement it, but I'd prefer the main path to have reporting go into the stream buffer at the same time. The reason is decoupling: Redis only keeps each scooter's "single latest point," which gets overwritten — the historical trail wouldn't survive there; but operations viewing trails and dispatch doing analysis need a time series. Letting reports flow into a stream like Kafka means the write side just appends quickly and can absorb bursts, while the consumer side aggregates in batches at its own pace into columnar storage or a data lake — production and consumption speeds are completely decoupled. This is another recurring move in this series: put a queue between high-frequency production and slow processing.

Interviewer:

> Where do scooter metadata and ride orders go?

Student:

> Relational database. Scooter's static info, Ride, User — the data is neatly structured and not that large (tens of thousands of scooters, tens of thousands to a few hundred thousand rides per day), and billing and returns need transactional correctness — a relational database's transactions and joins fit perfectly. No need for NoSQL here — this is exactly what a relational database is best at.

Interviewer:

> What do you use to guarantee unlock concurrency?

Student:

> Just a row-level conditional update on the relational database's `Scooter.status` — `UPDATE ... WHERE status='available'`, checking the affected row count. No need for a separate distributed lock.

Interviewer:

> Why not add a distributed lock (like Redlock) to lock the scooter?

Student:

> Because that's overkill, and it introduces a new failure point. The database's row-level conditional update is already atomic — a single SQL statement resolves the race, with correctness backed by the database transaction. Layering a distributed lock on top means maintaining an additional lock service, handling lock timeouts and release failures, and worrying about the lock going out of sync with database state — complexity goes up while reliability goes down. If a single conditional UPDATE solves it, there's no reason to bring in an entire lock service.

Interviewer:

> Finally, that large-scale dispatch batch job — what do you use?

Student:

> An offline batch-processing framework, a scheduled job plus batch computation. Periodically (say, every few minutes or every hour) pull a snapshot of the whole city's scooter locations and batteries from the location store, compute "which low-battery scooters need recovery, which regions are short on scooters" offline, and push the results to operations. Why not compute it online in real time — because it needs to scan tens of thousands of records across the city and aggregate, and putting that online would compete for the database and Redis with finding scooters and unlocking, dragging down the real-time path. Put it offline, run it off a snapshot, off-peak, and the online path is completely unaffected.

After a full round of questions, the selection skeleton is in place. What's worth reflecting on is that the reasoning behind each "why not this" differs every time: writing straight to the primary can't survive a constant flood, PostGIS is too heavy on durability and not fast enough for writes, a distributed lock is overkill introducing new failure points, and real-time online dispatch is large-batch work crowding out the real-time path. Component selection isn't reciting a list of components — it's clearly working out the trade-offs specific to this problem's actual pressures, one by one.

---

## 7. Drawing the Architecture, Marking Where to Dig Deeper

With the previous six steps talked through, the architecture diagram nearly draws itself. The student sketches it on the whiteboard, and the interviewer follows up along the diagram with deep-dive questions — that's where this section's weight lives.

Student:

> Let me sketch the architecture. It's really three nearly non-overlapping chains: the scooter-reporting write chain, the rider find/unlock/return read-write chain, and the operations dispatch offline chain.

```mermaid
flowchart TB
Scooter[Scooter: reports location and battery every few seconds] --> Ingest[Reporting intake]
Ingest --> Geo[(Redis GEO<br/> each scooter's latest location<br/> for geo-queries)]
Ingest --> Stream[Location stream buffer Kafka]
Stream --> Warehouse[(Columnar store / data lake<br/> historical trails)]

Rider[Rider app] --> API[Ride service]
API -->|query nearby available scooters| Geo
API -->|unlock: conditional state-machine update| RDB[(Relational DB<br/>Scooter status / Ride / User)]
API -->|return: end, bill, release within a transaction| RDB

Warehouse --> Batch[Dispatch batch job: compute recovery and restocking]
Geo --> Batch
Batch --> Ops[Operations: dispatch recommendations]
```

Student:

> Walking through each of the three chains. The write chain: every few seconds, scooters send location and battery to the reporting intake layer, which splits in two: the latest location goes to Redis GEO for querying, and the history goes to the Kafka stream buffer for later aggregation into columnar storage. The read-write chain: the rider app requests the ride service, which queries Redis GEO's range for finding scooters, only pulling `available` ones; unlocking claims the scooter through the relational database's conditional update, opening a Ride; returning ends the ride, calculates the fare, and puts the scooter back into the available pool, all inside one relational-database transaction. The offline chain: the dispatch batch job periodically reads history from columnar storage and the current snapshot from Redis, computes which low-battery scooters need recovery and which regions are short on scooters, and pushes recommendations to operations.

These three chains barely overlap, and that's exactly why the system holds up: the write chain's flood (high-frequency reporting) pours into Redis and Kafka without touching the relational primary; the read-write chain's correctness-critical parts (unlock, billing) run through the relational database, insulated from the flood; and the offline chain runs off snapshots and the data lake, without competing for online resources. Next, the interviewer picks a few spots to dig into — these are the deep-dive points.

Interviewer:

> First deep-dive. Every scooter writes its latest location to Redis GEO every few seconds, tens of thousands of scooters continuously — can this geo-index actually hold up on updates? Could it become a bottleneck?

Student:

> Yes, there's real pressure here, and this is the most substantive deep-dive point in this problem. Every GEOADD has to update the geohash ordering inside a sorted set, and tens of thousands of scooters every few seconds is a sustained write load. A few mitigations: one, lower the reporting frequency or aggregate client-side — a scooter that hasn't moved much can extend its reporting interval, since a stationary scooter doesn't need to refresh its coordinates every few seconds; two, shard Redis GEO by city or region, so one key holds one region's scooters, spreading writes across multiple instances rather than letting a single sorted set get too large; three, merge at the intake layer, so multiple reports from the same scooter within a few seconds only keep the latest one before writing. The core idea: the latest location value can tolerate slight delay, so trading "write a little less, a little later" for reduced index write pressure is worthwhile.

Interviewer:

> Second. GPS drifts, so a stationary scooter's reported coordinates jitter around; a scooter might also go into a parking garage with no signal and batch up a bunch of locations to report once signal returns. Will this dirty and out-of-order data pollute the finding and billing?

Student:

> Yes, it needs dedicated handling, in two parts. On GPS drift: a stationary scooter's small coordinate jitter barely affects "find nearby scooters" (radius is hundreds of meters, a few meters of jitter doesn't matter), but it would inflate billing if you calculated fares by distance traveled — fortunately this problem bills by duration, not distance, so it sidesteps that pitfall entirely, since billing only reads two timestamps. On delayed batch reports: the key is that every report carries a `reported_at` timestamp, and aggregation goes by timestamp, not arrival order — a late-arriving old report must not overwrite an already-updated newer location. Redis GEO only keeps the latest location, so the intake layer can compare timestamps, and a batch report older than what's currently there doesn't overwrite GEO, only flows into the history stream. This is "decide who's authoritative up front" — the authority is the record with the newest timestamp, not the one that arrives last.

Interviewer:

> Third. During morning rush hour downtown, thousands of scooters cluster in a hot spot, and users there are all querying nearby scooters. How do you handle this kind of geo hot spot?

Student:

> Hot spots are a classic case in geo-queries. The problem is that region's scooter density is extremely high, so one range query might match thousands, making the return and sort heavy, and the query traffic in that area is also concentrated. Responses: one, limit the return count — a user really only needs the closest dozen or so, so the query truncates nearby rather than returning all several thousand; two, since uniform-grid geo-sharding would overload a hot grid cell, apply finer dynamic subdivision to high-density regions so a hot spot gets its own shard, scaled independently; three, add a very short cache (say one or two seconds) to hot-spot query results, since similar queries flooding in from the same area within that window can reuse them — the set of available scooters barely changes in one or two seconds anyway. Trade a tiny bit of freshness for stability under a hot spot.

Interviewer:

> Fourth. The dispatch algorithm itself — how do you decide which scooter gets recovered, and where to restock?

Student:

> This belongs to the offline chain's strategy — I'll cover the approach without expanding into a full algorithm. The recovery side has clear rules: the batch job scans the whole city, flags scooters below the battery threshold for recovery, groups them by geographic clustering so operations staff can pick up a batch in one trip rather than crisscrossing the city. The restocking side requires prediction: look at historical ride data for which regions and time windows see high demand (say, subway stations during morning rush, bar districts at night), and prioritize routing fully-charged scooters there. Going further, you could do simple supply-demand balancing — compare available scooter counts against predicted demand across regions, and move scooters from oversupplied to undersupplied areas. The key is all of this runs in the offline chain, producing recommendations for operations staff, without ever touching the online real-time path.

Rounding up these deep-dive points, each pulls on a different system dimension: geo-index write pressure pulls on real-time writes, GPS drift and delayed batch reports pull on data quality and authority, hot-spot queries pull on geo-read skew, and the dispatch algorithm pulls on offline batch processing. You don't need to cover every one of them fully in an interview, but proactively calling them out and thoroughly digging into one or two is the signal that "I know how deep the water goes here."

---

## 8. Summary

This is the second problem in the mid-to-senior-level practice section, and the first weighted toward real-time and geography. Looking back, its data model is thin — only three entities and a handful of key fields — and its API has only three core actions, together taking up less than a third of the whole discussion; the real weight sits entirely on system questions like how to withstand tens of thousands of writes per second from tens of thousands of scooters, how the latest location goes into Redis GEO for geo-queries, how history flows into a stream buffer for asynchronous aggregation, how unlock prevents duplicates via conditional updates, and how dispatch runs as offline batch processing — and nearly all of it came out through the interviewer asking follow-ups and the candidate responding, one exchange at a time.

Also notice that the seven-step framework from chapter 05 wasn't shortened at all — clarify, model, API, flow, requirements, component selection, architecture — every step still happened, just with the effort reallocated: the modeling steps get a light touch, while requirements, component selection, and architecture land hard. It's clearer side by side with the previous chapter: the podcast problem's flood was "reads of large files," handled with a CDN and tiered storage; this problem's flood is "high-frequency writes of small data points," handled with Redis GEO, stream buffering, and offline diversion. Both are "can it hold up under volume," but the shape of the pressure is completely different, so the component selection is completely different too. One familiar move showed up again: don't contend for a shared resource by checking then updating — use a conditional update and check the affected row count. This time it protects "a scooter can't be unlocked twice."

Next chapter switches to a different problem: a customer support ticketing system, where the center of gravity moves from "real-time and geography" to "integration and state machines" — you'll see yet another face of system design.
