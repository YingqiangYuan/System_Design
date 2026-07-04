# Practice 2, Package Pickup Locker: From One Station to a Citywide Network

> This is the second article in the practice track, medium difficulty. **The problem is still the same locker system from the last article — the use case hasn't changed one bit**: couriers store packages, recipients pick them up with a code. What changes is only the scope, expanding from one station to **hundreds of stations across a city**. Loosening this one boundary condition sets off a chain of new problems: how does a courier reserve a compartment before setting out, what happens when two couriers race for the same compartment, how do unclaimed packages get cleared out, how do drop-off and pickup get communicated. This article is dedicated to tackling these. Article 06 already established the low-level functions and two-layer structure — this article builds on top of it without tearing it down.

---

## 1. Clarify and Scope: What's New in This Version

The previous article pinned the scope to a single station, keeping all complexity out the door behind that one assumption. The first task here is to loosen that assumption and see what new problems it drags along with it. The rule of this progressive series is additive only, never a rewrite — so this scoping step needs to explicitly list "what's new in this version compared to the last."

Interviewer:

> The last article pinned the scope to a single station. Now we loosen it to hundreds of stations across a city. Just from this one change, what new problems come up?

Student:

> Couriers need to know which station still has free compartments before they head out, otherwise they'd make a wasted trip. And multiple couriers might be delivering to the same station at the same time, so they'd compete for compartments.

That's the first core difficulty that emerges once the scope expands: concurrent contention. It forces a new action that didn't exist in the last article — couriers need to **reserve** a compartment before setting out. With more stations and more packages, more problems immediately follow.

Interviewer:

> That's the first core difficulty. So we need a new action: couriers **reserve** a compartment before setting out. With more stations and more packages, what else happens?

Student:

> There will always be a batch of packages nobody picks up, tying up compartments indefinitely. There needs to be a reclaim mechanism.

Gathering up what the student has surfaced, plus two other demands that necessarily follow from the business — notifications and finding nearby stations — pins down the new boundary for this version.

Interviewer:

> Let's nail down exactly what's new in this version: one, multiple stations; two, reserving a compartment before drop-off, which means handling concurrent contention; three, expired reservations and unclaimed packages both need automatic reclaiming; four, both drop-off and pickup need to notify the recipient; five, couriers need to be able to find which nearby station has free space. The old model doesn't change — we build on top of it.

---

## 2. Build the Data Model: Adding Two Pieces to the Old Model

Following the additive-only principle, the old model stays entirely intact — we only add entities and fields on top. Compartment, Package, and PickupCode from Article 06 all remain, with the one adjustment being that Compartment now needs to belong to a station. We add two new entities: Station and Reservation.

```mermaid
erDiagram
STATION ||--o{ COMPARTMENT : "owns"
COMPARTMENT ||--o| PACKAGE : "currently stores"
COMPARTMENT ||--o| RESERVATION : "reserved by"
PACKAGE ||--|| PICKUPCODE : "redeemed with"
```

Fields for the new entities, each with a one-line explanation:

**Station**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique station ID |
| name | str | Station name, e.g. "123 Oak Street" |
| district | str | The city district it's in, used for finding nearby stations |

**Reservation**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique reservation ID |
| courier_id | int | The courier who made the reservation |
| compartment_id | int | The specific compartment locked by the reservation |
| status | str | Status: active, used (dropped off), or expired (timed out) |
| expires_at | datetime | Reservation expiration time; invalidated if no drop-off happens by then |
| package_size | Size | The package size fixed at reservation time; used to create the package at drop-off |

Compartment also gets a new field, connecting it to stations and reservations:

| New Field | Type | Meaning |
|------|------|------|
| station_id | int | The station it belongs to |
| status | str | Expanded to three states: free, reserved, or occupied |

There's one decision at the modeling stage that has to be settled on the spot, because it directly determines how concurrency gets handled downstream.

Interviewer:

> What exactly does a reservation lock — a specific compartment, or just "one slot of a given size at this station"?

Student:

> Lock a specific compartment. That way the concurrency problem simplifies to "this one compartment can only be reserved once" — much easier to reason about. Locking a slot count would mean also having to check whether the count has been over-allocated, which is more roundabout.

Choosing to lock a specific compartment costs some utilization (during peak times there might be scattered free compartments that can't be matched to a reservation) — that trade-off is left as a deep-dive point, not solved in this version.

---

## 3. Grow the API from the Model (Low-Level Atomic Operations)

Most of the low-level functions from Article 06 can be reused directly. The only genuinely new low-level function in this version is the one at the heart of the whole article, so let's look at it first.

Interviewer:

> Two couriers try to reserve the same compartment at the same time. At the low level, how do you guarantee only one of them gets it?

Student:

> You can't do "check if it's free, then change it to reserved" — there's a gap between those two steps. I combine them into a single conditional update: it only succeeds if the compartment is still free, then I check how many rows were affected to determine success.

This is the go-to key for concurrent contention over a shared resource: never "check then change" — instead, "conditionally change, then check the affected row count." Turned into code, that's the function below.

```python
class TryReserveResult(BaseModel):
    success: bool                    # whether this compartment was successfully claimed
    compartment_id: int | None = None

def try_reserve_compartment(compartment_id: int) -> TryReserveResult:
    # step 1: execute a conditional update:
    #         UPDATE compartment SET status='reserved'
    #         WHERE id = compartment_id AND status = 'free'
    # step 2: check the number of rows affected
    #         1 row affected  -> claimed successfully, success=True
    #         0 rows affected -> someone else already claimed it, success=False
    # step 3: only change the compartment status here; don't create the reservation record —
    #         that's done by the business-layer reserve function, so the reservation can
    #         store the full picture: courier, package_size, etc.
    ...
```

Student:

> I get it now — merge "check if it's free, then change to reserved" into a single "only change it if it's still free" update, and use the affected row count to determine success.

Besides this new function, there's one old function from Article 06 that must have its signature redefined in this version. This is the easiest place for a progressive series to trip up: reusing an old function whose usage has actually changed requires an explicit rewrite — you can't assume readers will mentally patch in the new version.

Interviewer:

> Article 06's `find_free_compartment` only takes a single `package_size` and returns a single compartment. Can this version still use it as-is?

Student:

> No, the signature has to change. Now there are multiple stations, so it needs to know which station first; and since reservations require trying candidates one at a time, it can't just return a single compartment — it needs to return a batch of candidates for the business layer to try one by one.

So `find_free_compartment` falls into the "signature changed" category in this version and needs to be redefined. The rest of the low-level functions follow below, all consistent in spirit with Article 06.

```python
class FindFreeCompartmentsRequest(BaseModel):
    station_id: int
    package_size: Size

def find_free_compartment(req: FindFreeCompartmentsRequest) -> list[Compartment]:
    # step 1: within station_id, filter to compartments with status==free that fit package_size
    # step 2: sort by "smallest size that fits," return the candidate list (may be multiple, may be empty)
    ...

def release_reservation(reservation_id: int) -> None:
    # step 1: change Reservation.status to expired
    # step 2: change the corresponding compartment's status from reserved back to free, and increment
    #         the free count for that station/size by 1
    ...

def get_station_free_counts(station_id: int) -> "FreeCountBySize":
    # step 1: count compartments with status == free at this station, grouped by size
    # step 2: return the free count for each size (this result gets cached)
    ...
```

The drop-off and pickup functions `create_package`, `occupy_compartment`, `release_compartment`, `generate_pickup_code`, `validate_pickup_code`, `mark_package_picked` are all reused from Article 06 with unchanged signatures.

---

## 4. String Together the Core Flows (Business-Level Actions)

The business function layer gains reservation and reclaiming compared to Article 06, and drop-off itself changes from "just drop off" to "drop off against a reservation." Let's start with reservation, whose difficulty lies in automatically trying another compartment if the first candidate is already taken.

Interviewer:

> `reserve` tries to claim from a list of candidates. If the first candidate has already been claimed by someone else, what do you do?

Student:

> Try them one by one. After getting the candidate list, call `try_reserve_compartment` on each in turn until one returns success=True; once claimed, the business layer creates the Reservation record, storing the courier, size, and expiration time. If all candidates are exhausted, return "this station is full."

```python
class ReserveRequest(BaseModel):
    station_id: int
    package_size: Size
    courier_id: int

class ReserveResult(BaseModel):
    success: bool
    reservation_id: int | None = None
    compartment_id: int | None = None
    message: str | None = None

def reserve(req: ReserveRequest) -> ReserveResult:
    # step 1: find_free_compartment(station_id, package_size) to get the list of candidate free compartments
    # step 2: call try_reserve_compartment on each in turn until one returns success=True
    # step 3: once claimed, the business layer creates a Reservation, storing courier_id, compartment_id,
    #         package_size, expires_at, and gets back a reservation_id;
    #         also decrement the cached free count for that station/size by 1
    # step 4: return success=True, reservation_id, compartment_id
    # step 5: if all candidates are already claimed -> return success=False, message="station is full"
    ...
```

Drop-off no longer finds its own compartment — it drops off against a reservation. It first validates the reservation is still active, then puts creating the package, occupying the compartment, and marking the reservation used into a single transaction, to avoid ending up in a half-finished state.

Interviewer:

> `drop_off` now drops off against a reservation. Which steps have to be in one transaction?

Student:

> Creating the package, changing the compartment from reserved to occupied, and marking the reservation as used — those three need to be in the same transaction, otherwise you could end up with a package created but the compartment not occupied, or the reservation not cleared. Generating the pickup code can happen outside the transaction, and the notification gets thrown onto a queue asynchronously.

```python
class DropOffRequest(BaseModel):
    reservation_id: int
    recipient_phone: str

def drop_off(req: DropOffRequest) -> DropOffResult:
    # step 1: look up the reservation by reservation_id, validate it's active and not expired
    # step 2: create_package to create the package, using the package_size stored on the reservation,
    #         assigned to the compartment locked by the reservation
    # step 3: occupy_compartment to change the compartment from reserved to occupied
    # step 4: change the reservation's status to used
    #         steps 2, 3, 4 in the same transaction
    # step 5: generate_pickup_code to generate the pickup code
    # step 6: push the notification message onto a message queue (send to recipient asynchronously)
    # step 7: return the compartment number and pickup code
    ...
```

Reclaiming is a new periodic chore added in this version, triggered by a scheduled job. It has to clear two things — expired reservations and unclaimed packages — and marking packages runs into a race condition with pickup.

Interviewer:

> `reclaim_expired` goes to mark a package as expired, but the recipient happens to have just picked it up. Would that mark an already-picked-up package back as needing reclaim?

Student:

> A conditional update handles this. The mark operation includes `WHERE status='stored'`; if the recipient already picked it up, the status is now picked_up, so the update affects 0 rows and quietly does nothing — no conflict with pickup. Same key as before: "conditionally change, then check affected rows."

```python
def reclaim_expired() -> None:
    # called periodically by a scheduled job
    # step 1: find all reservations where expires_at has passed and status is still active,
    #         call release_reservation on each (returns the compartment to free)
    # step 2: find all packages stored longer than N days with status still stored,
    #         mark them for reclaiming with a conditional update:
    #         UPDATE package SET status='to_reclaim'
    #         WHERE id = ? AND status = 'stored'
    #         if the recipient happened to just pick it up (status is now picked_up), the update
    #         affects 0 rows and quietly does nothing, avoiding conflict with pickup
    # step 3: for packages marked for reclaiming, push a notification for a courier to retrieve them
    ...
```

Pickup and finding nearby stations are relatively simple by comparison. `pick_up` is nearly identical to Article 06, with one addition: after a successful pickup, increment the cached free count for that station/size by 1. Finding nearby stations is a new business-level query.

```python
class FindNearbyStationsRequest(BaseModel):
    district: str
    package_size: Size

def find_nearby_stations(req: FindNearbyStationsRequest) -> list[Station]:
    # step 1: filter to stations in the same district
    # step 2: read each station's free count for that size from cache, filter out stations with no space
    # step 3: return the list of stations that still have space
    ...
```

The sequence diagram where reservation meets concurrency is the one thing to really internalize from this article:

```mermaid
sequenceDiagram
participant CourierA as Courier A
participant CourierB as Courier B
participant Service
participant DB as Relational DB
CourierA->>Service: reserve(station, large compartment)
CourierB->>Service: reserve(same station, large compartment)
Service->>DB: A: UPDATE this compartment SET reserved WHERE still free
Service->>DB: B: UPDATE same compartment SET reserved WHERE still free
DB-->>Service: A affects 1 row (claimed)
DB-->>Service: B affects 0 rows (try next candidate)
```

---

## 5. Map to Requirements

This section maps requirements back onto the functions above, one by one, to prove the design holds up. Functional requirements first.

Interviewer:

> Five functional requirements — reserve, drop off, pick up, reclaim, find nearby — which function does each land on?

Student:

> One-to-one: reserve is `reserve`, drop-off is `drop_off`, pickup is `pick_up`, reclaim is `reclaim_expired`, find nearby is `find_nearby_stations`. All mapped to functions.

The non-functional requirements are noticeably heavier in this version — this is where the real weight of this problem lives. Let's map each one, stating which function handles it and which step covers it.

Interviewer:

> Non-functional requirements got heavier in this version. Start with the most critical one: under concurrency, how do you guarantee reservations are never over-allocated?

Student:

> Through `reserve`'s call to `try_reserve_compartment`. That `WHERE status='free'` conditional update guarantees the same compartment can only ever be claimed by one person — everyone else gets 0 rows affected and automatically moves to the next candidate. This is exactly the gap that Article 06 glossed over and that gets amplified here.

Interviewer:

> What about compartments getting tied up indefinitely? Does reclaiming conflict with pickup?

Student:

> Timely reclaiming is handled by `reclaim_expired`, called periodically by a scheduled job — expired reservations get returned to free, and stale packages get marked for reclaiming. The race condition between reclaiming and pickup is handled by the conditional update in step 2 — whichever update succeeds first wins, so an already-picked-up package never gets marked back for reclaiming.

Interviewer:

> How do you guarantee notifications aren't lost, without slowing down drop-off?

Student:

> Through step 6 of `drop_off` — notifications go through a message queue asynchronously, with retries on failure. Drop-off is never blocked by an SMS that hasn't gone out yet, and nothing gets lost either.

Interviewer:

> What about read performance? Where's the hot spot in this version?

Student:

> The hot spot is finding nearby stations — both couriers and recipients query it. Handled by `find_nearby_stations` reading station free counts from cache, rather than doing a live database aggregation every time. Writes aren't the bottleneck — hundreds of stations, tens of thousands of packages a day, writes per second are only in the single digits to low tens.

---

## 6. Pick Building Blocks for Each Requirement

With requirements accounted for, pick components one by one. Each choice states what's picked, why, and why not the common alternative.

Interviewer:

> Still using a relational database for primary storage? With multiple stations now, should you switch to NoSQL for scale?

Student:

> Still a relational database (PostgreSQL / RDS). Same reasoning as Article 06 — reserving, dropping off, and reclaiming all need atomic multi-row updates and conditional updates, transactions are a hard requirement. Not switching to NoSQL: multiple stations haven't pushed the data volume anywhere near what a relational database can't handle — the total compartment count across hundreds of stations is still small, no reason to sacrifice transactions for horizontal scaling we don't need.

Interviewer:

> Finding nearby stations is a hot path. How do you handle that? Can you just query the database directly?

Student:

> Add a layer of in-memory cache (Redis / ElastiCache) holding the free count per station per size — high-frequency reads become cheap. Not querying the database directly without caching: live aggregation at high read volume would overwhelm the primary database. Not using a local in-process cache: with multiple service instances, each instance's cache would drift out of sync — one instance decrements a count and the others don't know.

There's a trade-off worth calling out explicitly here: the cached number might briefly diverge from the database, but **correctness is guaranteed by the database's conditional update; the cache is only responsible for making "which station to pick" fast, not for preventing over-allocation** — each does its own job. This is the classic split of "correctness belongs to the database, performance belongs to the cache."

Interviewer:

> What about notifications — Article 06 called the SMS API synchronously. Can this version still do that?

Student:

> Switch to a managed message queue (SQS). Chosen because notifications can't be lost and need to be async — a queue is built exactly for "push it in, consume it slowly, retry on failure." Not calling the SMS API synchronously: that was fine at single-station volume, but at hundreds of stations and tens of thousands of packages, synchronous calls would let SMS slowness drag down drop-off, and SMS outages would take drop-off down with them. Not using Kafka: this is just simple task dispatch, doesn't need Kafka's high-throughput log and replay capabilities — SQS is much less operational overhead.

Interviewer:

> Where does the reclaim job run? Why not just scan for expired items as part of each request?

Student:

> A managed scheduler (like EventBridge triggering on a timer) plus a background task. Reclaiming is a classic periodic batch job, decoupled from the main flow. Not scanning for expirations inline with each request: that would slow down user requests, and when there are no requests, nothing gets reclaimed. Not a custom always-on polling process: a managed scheduler is much less operational burden, and there's no risk of the process crashing with nobody around to restart it.

---

## 7. Draw the Architecture, Mark the Deep-Dive Points

Assemble the chosen building blocks into a complete architecture. Compared to Article 06, this diagram has three new pieces, each corresponding to a requirement that got amplified.

```mermaid
flowchart LR
Courier[Courier App] --> Svc[Locker Service]
Recip[Recipient / Locker Hardware] --> Svc
Svc --> DB[(Relational DB<br/>Station / Compartment / Reservation / Package)]
Svc --> Cache[(Capacity Cache<br/>free count per station per size)]
Svc -. drop-off notification .-> MQ[Message Queue SQS]
MQ --> Notify[Notification Service]
Sched[Scheduler] --> Reclaim[Reclaim Job]
Reclaim --> DB
```

Compared to Article 06, this diagram adds three pieces: the capacity cache, the message queue, and the scheduled reclaim job, each corresponding to a requirement that got amplified. The **locker service** is still the sole business entry point — `reserve`, `drop_off`, and `pick_up` all run here; it performs all strongly consistent writes against the **relational database**, while moving reads of free counts onto the **capacity cache**, updating the cache alongside every database write. The **message queue** absorbs all notifications, letting drop-off return as soon as the database write completes. The **reclaim job** sits independently outside the main flow, woken periodically by the **scheduler**, only talking to the database.

The data flow for one reservation: a courier picks a station and size in the app, the service calls `reserve`, which first finds candidate free compartments at that station from the database, then tries them one by one with conditional updates; once claimed, it creates the reservation, decrements the cache count, and returns a reservation number; when the courier arrives at the station, they use the reservation number to call `drop_off`, which — in a single transaction — creates the package, occupies the compartment, marks the reservation used, generates the code and saves it, and pushes the notification onto the queue. Along this entire path, only the "claim a compartment" step touches concurrency at all — and that's fully handled by the conditional update.

With the main structure laid out, proactively call out the deep-dive points this article is aware of but doesn't expand on — a signal of "I know how deep this rabbit hole goes."

Interviewer:

> What deep-dive points did you leave unexpanded in this version?

Student:

> Four. One, reservation concurrency consistency — conditional updates plus candidate retries, and a backoff strategy for when claims fail. Two, the race between the reclaim job and pickup — resolved by conditional updates, whoever changes it first wins. Three, the consistency boundary between the capacity cache and the database — who guarantees correctness, who guarantees speed. Four, the utilization loss from reservations locking specific compartments — during peak times there might be scattered free compartments that can't be matched to a reservation. This fourth point, along with real geographic search, is for the next article.

---

## 8. Summary

Same locker problem, scope expanded from one station to a whole city, and the difficulty jumped from "pure modeling" to "modeling plus concurrency plus async." But notice — **we didn't tear down anything from Article 06**: the low-level functions are all reused as-is; we only added Station and Reservation to the model, added reservation, reclaiming, and notifications to the business layer, and hung a cache, a queue, and a scheduler off the architecture. The framework is still the same seven steps.

The one thing most worth taking away from this article is that key idea: **when contending for a shared resource, don't "check then change" — "conditionally change, and use the affected row count to determine success."** Reserving a compartment uses it. Preventing the reclaim race condition uses it too.

In the next article, we remove the last layer of boundary: no longer one company's locker network, but an **open platform** aggregating lockers from multiple courier companies across the city; at order time, the system needs to intelligently recommend the nearest station with space; locker hardware can go offline, and it still needs to be able to open doors even then. That's where the difficulty truly reaches an advanced level.
