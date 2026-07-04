# Case Study 3, Package Lockers: Turning It Into a City-Wide Open Platform

> This is the third piece in the practice series and the hardest so far — the finale of the package-locker storyline. **The problem is still the same locker system, the same use case: drop off a package, pick up a package.** This time we loosen the last boundary: it's no longer one courier company's locker network, but an **open platform** where multiple couriers across the whole city share the same bank of lockers. The moment a user places an order, they need to be recommended a station that's both nearby and has room; and when a locker loses network connectivity, people still need to be able to open it and grab their package. The model and functions built up over the first two pieces keep growing here — nothing gets thrown out.

---

## 1. Clarify and scope: the last boundary

The first two pieces went from a single station to a city-wide locker network. This one loosens the final boundary and turns it into an open platform. Let's start by pinning down exactly what "open" changes.

Interviewer:

> In the first two pieces you went from a single station to a city-wide locker network. This time it becomes an open platform. What fundamentally changes because of the word "open"?

Student:

> The lockers no longer serve just one courier. Multiple couriers drop packages into the same bank of lockers, so we need to tell whose package is whose, and reconcile accounts with each of them.

That's the first new dimension: multi-carrier aggregation. The interviewer pushes on scale next.

Interviewer:

> That's the first new dimension. Second, scale: thousands of stations across the city, millions of packages a day. Is your "search nearby stations by district" from the last piece still good enough?

Student:

> No. We need real geo-spatial search, not a coarse filter by district.

Interviewer:

> Third one is the most interesting. Lockers are installed in apartment complexes and subway entrances — the network is flaky and drops for minutes at a time. When it's offline and the recipient is standing at the locker, can they still open it?

Student:

> If opening it requires calling back to the backend to verify the code, then losing connectivity means no pickup — bad experience. But if we don't call back, how do we know the code is genuine?

That question lands right on the technical core of this piece: how do you verify a pickup code locally on the locker when it's offline. Let's nail down the four new boundaries for this version.

Interviewer:

> Right, that's the technical core of this piece. Let's pin down the new boundaries: one, multi-carrier aggregation and reconciliation; two, dynamically recommending and reserving the best station at order time, which needs geo-search plus capacity-aware selection; three, lockers must be able to verify codes and open offline, relying on eventual consistency; four, city-wide compartment load balancing and peak shaving.

---

## 2. Build the data model: add carriers, geography, and an operation log

Every entity from the first two pieces stays. This piece only adds: a new carrier entity, a locker operation log, plus giving stations real geographic coordinates.

Interviewer:

> Building on the last piece's model, what entities and fields do you need to add this time? Lay them out.

Student:

> The existing entities stay untouched. Three additions: Carrier, LockerLog, and giving Station a latitude/longitude, and Package a carrier reference.

```mermaid
erDiagram
CARRIER ||--o{ PACKAGE : "delivers"
STATION ||--o{ COMPARTMENT : "owns"
STATION ||--o{ LOCKER_LOG : "produces"
COMPARTMENT ||--o| PACKAGE : "currently holds"
```

**Carrier**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique carrier ID |
| name | str | Courier company name |
| api_key_ref | str | Reference to this carrier's integration credential, points into a secrets manager, never stored in plaintext |

**LockerLog**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique log ID |
| station_id | int | The station that produced this log (in this version, one station = one locker controller, so station_id identifies the locker) |
| package_id | int | The package involved |
| action | str | Action type: opened, or picked_up |
| occurred_at | datetime | When the action actually happened on the locker |
| synced | bool | Whether it's been synced back to the platform; False while offline |

Two new fields on Station, one on Package:

| New field | Type | Meaning |
|------|------|------|
| Station.latitude | float | Station latitude, used for geo-search |
| Station.longitude | float | Station longitude, used for geo-search |
| Package.carrier_id | int | Which carrier this package belongs to |

Interviewer:

> You're just storing latitude/longitude as two plain fields. To support "find stations within 3 km that still have room," is a plain range condition on lat/lng fast enough?

Student:

> No. A plain range condition on lat/lng would be slow across thousands of stations — it'd have to compute distance across the whole table. Location can't be a plain field; it needs an index that supports proximity search. That's what the geo-search function in the next section is built on.

One more thing worth clarifying now, so the concepts don't get muddy later: in this version, **one station is one locker controller**, identified directly by station_id — we're not modeling a separate Locker entity. So LockerLog and offline pickup both key off station_id. If a future version needs multiple independent lockers per station, we can split Locker out as its own entity and hang the log off that instead.

---

## 3. Grow the API from the model (low-level atomic operations)

This version introduces two brand-new low-level capabilities that weren't in the first two pieces: signed pickup codes, and geo-search. Let's start with the signed code — it's the key that makes "opening offline" possible.

Interviewer:

> When the locker is offline, it can't call the backend to check a code. So why should it trust the code it's handed? How would you design this?

Student:

> Have the platform sign the code with a private key, and preload the public key onto the locker. The locker verifies the signature locally, checks expiry, and can determine authenticity without ever calling the backend. I'll split this into two atomic operations: generate and verify.

```python
class SignedCode(BaseModel):
payload: str                     # encodes package_id, compartment_id, expires_at
signature: str                   # platform's signature over payload, made with its private key

def generate_signed_pickup_code(package_id: int, compartment_id: int,
expires_at: datetime) -> SignedCode:
# step 1: pack package_id, compartment_id, expires_at into a payload
# step 2: sign the payload with the platform's private key
# step 3: return payload + signature; together these form the recipient's pickup code
...

class LocalVerifyResult(BaseModel):
valid: bool
compartment_id: int | None = None
reason: str | None = None

def verify_signed_code_locally(code: SignedCode, now: datetime) -> LocalVerifyResult:
# this function runs locally on the locker, no backend call
# step 1: verify the signature using the locker's preloaded platform public key; failure means a forged code
# step 2: decode expires_at from the payload; if it's past now, the code is invalid
# step 3: if valid, return the compartment_id from the payload so the locker can open it
...
```

The second new capability is geo-search — it's what "location needs to support proximity search" from the previous section looks like as an API.

Interviewer:

> For this geo-search step, how do you define the input and output? Is returning nearby stations enough?

Student:

> No, it needs to also filter for "a free compartment that fits this package," otherwise we'd recommend a full station and that's useless. So the input is coordinates, radius, and package size; the output is stations sorted by distance that genuinely have room.

```python
class GeoQuery(BaseModel):
latitude: float
longitude: float
radius_km: float
package_size: Size

def find_stations_by_geo(q: GeoQuery) -> list[Station]:
# step 1: use the geo index to find stations within radius_km of (lat, lng)
# step 2: filter to stations that still have a free compartment fitting package_size
# step 3: sort by distance, nearest first, and return
...

def append_locker_log(station_id: int, package_id: int, action: str,
occurred_at: datetime) -> None:
# step 1: append a LockerLog entry locally on the locker, synced = False
# step 2: a background sync job batches these back to the platform once online
...
```

The reservation-holding key `try_reserve_compartment`, along with creating packages, occupying compartments, and the rest, all carry over unchanged from pieces 06 and 07.

---

## 4. Wire up the core flows (business-level actions)

Three new business-level actions: geo-based recommend-and-reserve at order time, offline pickup on the locker side, and log sync-and-reconcile. Let's start with recommend-and-reserve — it combines last piece's "reservation" with this piece's "geo-search."

Interviewer:

> When a user places an order, you need to recommend a station and hold a compartment. How do you wire geo-search and reservation together here? What if the nearest station is full?

Student:

> First use geo-search to find nearby stations with suitable free compartments, sorted by distance. Starting from the nearest, try to grab a reservation one by one. If you get one, return it. If the nearest is full, fall back to the next-nearest. If the whole radius is full, tell the user clearly there's no space nearby.

```python
class RecommendReserveRequest(BaseModel):
recipient_lat: float
recipient_lng: float
package_size: Size
courier_id: int

def recommend_and_reserve(req: RecommendReserveRequest) -> ReserveResult:
# step 1: find_stations_by_geo finds nearby stations with suitable free compartments, sorted by distance
# step 2: starting from the nearest station, use find_free_compartment(station_id, package_size)
#         to find candidate free compartments, then try_reserve_compartment on each
# step 3: on success, the business layer creates the reservation, decrements the cached count, and returns;
#         if the nearest station is full, fall back to the next-nearest
# step 4: if the whole radius is full -> return success=False, message="no compartments available nearby"
...
```

There's one more thing that must change to support offline pickup.

Interviewer:

> The last piece issued random codes at drop-off, and pickup would just look them up in the database to verify. Why can't we just reuse that here?

Student:

> Because the locker can go offline. A random code needs a database lookup to verify, and the locker can't do that locally when offline. So starting with this piece, drop-off has to issue a **signed code** — the locker can verify it offline using its preloaded public key. `drop_off` carries over from piece 07 except for this one step.

```python
def drop_off(req: DropOffRequest) -> DropOffResult:
# step 1-4: same as piece 07 — create the package from the reservation, occupy the compartment,
#           mark the reservation used, all in one transaction
# step 5: now calls generate_signed_pickup_code(package_id, compartment_id, expires_at)
#         expires_at is the storage period starting from drop-off, e.g. 3 days later;
#         the self-contained signed code sent to the recipient can be verified offline by the locker —
#         this is exactly the precondition for offline_pickup
# step 6-7: same as piece 07 — enqueue the notification, return the compartment number and signed code
...
```

With the signed code in place, offline pickup itself can now be written. It runs entirely on the locker's edge and works even when offline.

Interviewer:

> While offline, the locker can't mark a code as "used." So what happens if the same code gets entered twice — does it open the door twice?

Student:

> The signed code itself carries no "used" state. During the offline window I dedupe using the locker's local log: before opening, check the local log first, and reject a repeat if this code has already opened this station once.

```python
class OfflinePickupRequest(BaseModel):
code: SignedCode
station_id: int

def offline_pickup(req: OfflinePickupRequest) -> PickUpResult:
# this action runs on the locker's edge and completes even when offline
# step 1: verify_signed_code_locally checks the signature and expiry locally, no backend call
# step 2: if invalid -> return failure
# step 3: check the local log; if this code has already opened this station, reject the repeat
# (the signed code itself carries no "used" state; dedup during offline windows relies on the local log)
# step 4: open the compartment door for compartment_id from the payload
# step 5: append_locker_log records a picked_up entry locally (synced=False)
# step 6: return success; the platform doesn't know yet — it'll find out once synced
...
```

Interviewer:

> What happens once the locker comes back online? The platform still thinks the package is in the locker — how does the state converge? Who has the final say?

Student:

> Once the locker is back online, it batches up its local logs and syncs them back. The platform converges package state based on the logs, and **the log is the source of truth** — even if the platform had previously assumed the package was still in the locker, it corrects itself based on the log. While we're at it, we reconcile the logs against what each carrier claims they delivered and picked up.

```python
def sync_and_reconcile(station_id: int) -> None:
# called once the locker is back online
# step 1: pull all locally stored synced=False logs and batch-send them to the platform
# step 2: the platform converges package state based on the logs:
#         for picked_up logs, use a conditional update to mark the package picked_up and free the compartment,
#         treating the log as authoritative — even correcting a prior mistaken belief that it was still in the locker
# step 3: mark successfully synced logs as synced=True
# step 4: reconciliation: batch-cross-check the logs against what each carrier claims for drop-off/pickup,
#         flag any mismatches
...
```

The sequence of offline pickup followed by after-the-fact sync is the heart of this piece:

```mermaid
sequenceDiagram
participant Recipient
participant Locker
participant Platform
Note over Locker, Platform: Offline window
Recipient->> Locker: enters signed pickup code
Locker->> Locker: verifies signature locally, checks expiry, opens
Locker->> Locker: append_locker_log(picked_up, synced=False)
Note over Locker, Platform: connectivity restored
Locker->> Platform: sync_and_reconcile sends logs back
Platform->> Platform: treats log as authoritative, marks package picked_up, frees compartment
```

---

## 5. Hook up the requirements

The first four sections grew the model and the functions. This section follows the same rule as the previous two pieces: hang every functional and non-functional requirement on a specific function, and confirm there's nothing dangling and nothing written for no reason.

Interviewer:

> Let's go through the functional requirements first. Multi-carrier drop-off, geo-based recommend-and-reserve, offline pickup, and sync-and-reconcile — where does each land?

Student:

> They land on Package.carrier_id, `recommend_and_reserve`, `offline_pickup`, and `sync_and_reconcile` respectively — a clean one-to-one match.

Functional requirements check out. Now the non-functional ones, one by one. The interviewer starts with the most critical: availability.

Interviewer:

> What's the hardest non-functional requirement in this version? Which action carries it?

Student:

> Availability — pickup must never stop. It's carried by `offline_pickup`: the locker opens using local signature verification, so even when offline, or even if some region of the platform is having an outage, pickup keeps working as normal. This is the key action that props up availability in this version.

Interviewer:

> What about consistency? You kept emphasizing across the first two pieces that reservations can't be overbooked. Now that we've added offline operation, can consistency still be guaranteed?

Student:

> You have to look at it in two layers. Within the platform, reservations and compartment occupancy are still strongly consistent, via the conditional update inside `recommend_and_reserve` — no overbooking, same as before. Between the locker and the platform, it's **eventually consistent**: the two sides are briefly out of sync during the offline window, and `sync_and_reconcile`'s step 2 converges them.

The student just touched on the trickiest part of eventual consistency, and the interviewer follows up on authority.

Interviewer:

> The trickiest part of eventual consistency is always "who has the final say." When the locker and the platform disagree, which one wins?

Student:

> The locker's log is authoritative. Because the physical action at the door is the ground truth — the platform's state is just a copy of it. This has to be locked in, or convergence turns into a tug-of-war.

Interviewer:

> What about the remaining two — performance and peak shaving? Which actions cover them?

Student:

> For performance, the geo recommendation has to be fast — a user placing an order can't wait several seconds — handled by `find_stations_by_geo`'s geo index quickly narrowing candidates, instead of computing distance across the whole table. For peak shaving, popular stations shouldn't get slammed full — handled by the selection logic in steps 1 through 3 of `recommend_and_reserve`: proactively steering packages toward a slightly farther but empty station, spreading load spatially instead of just absorbing the peak head-on.

That covers all four non-functional requirements — availability, consistency, performance, and peak shaving — each hung on a concrete action. The "locker log is authoritative" point is the throughline for the tech choices in the next section and the deep-dive points in section 7 — keep it in mind.

---

## 6. Pick a building block for each requirement

With the requirements pinned down, this section assigns a building block to each one. Same rule as always: every choice needs a clear reason for why it, and why not something else. We won't re-litigate choices already settled in the first two pieces — just the four new ones here.

Interviewer:

> Still a relational database for the primary store?

Student:

> Still relational (PostgreSQL / RDS), managing stations, compartments, reservations, packages, and carriers, guaranteeing strong consistency for reservations. Same rationale as the first two pieces, won't repeat it.

Interviewer:

> For geo-search, you said in the last section that full-table distance computation won't do. So what do you actually store it in? Why not just query lat/lng ranges directly on the primary database, and why not Redis's geo commands?

Student:

> Pick a storage layer with a geo index — PostGIS, or Elasticsearch's geo type. It has a dedicated spatial index for "points within a radius," so even with thousands of stations it can narrow candidates in milliseconds. We skip plain lat/lng range queries on the primary database because that's full-table distance computation — it gets slow as stations grow, and it drags down the primary database's transactional load. We skip Redis geo because while it can compute nearby points, you'd still have to hop back to the relational database to filter "does it have a free compartment" — an extra round trip. A geo store that can filter on business fields at the same time is smoother.

Interviewer:

> Thousands of lockers are syncing operation logs back. What do you use to receive them? Won't last piece's SQS do?

Student:

> Pick a message streaming platform, Kafka. Thousands of lockers continuously syncing operation logs is high volume, needs per-locker ordering, and may need replay for reconciliation — exactly what a log stream is built for. We skip last piece's SQS because SQS is suited to simple task distribution — it doesn't guarantee strict ordering within a partition and isn't convenient to replay, so it can't handle this log volume or the reconciliation replay need.

Interviewer:

> The entire offline verification chain hangs on keys. Where do you put the keys and device config? Why can't you just take the shortcut of storing them in the database?

Student:

> Pick a secrets manager plus a config service — KMS / Secrets Manager plus a configuration service. The entire trust chain for offline verification hangs on keys — the public key preloaded on lockers, the platform's private key, and each carrier's integration credentials — and these all need to be securely distributed and rotated, which is a hard requirement. We don't store keys in plaintext in code or the database because if leaked, forging pickup codes would open every locker — the most dangerous attack surface in this version.

Interviewer:

> Last one — where does reconciliation live? Real-time or offline?

Student:

> Pick offline batch processing — a scheduled job plus a data warehouse. Reconciliation naturally tolerates delay; checking day by day is enough. We don't put it in the real-time path because it would slow down the main flow, and there's no need anyway — settling money and responsibility daily is sufficient.

---

## 7. Draw the architecture, mark the deep-dive points

With the tech choices locked in, let's connect every piece of this version into one diagram. Every block added beyond the first two pieces should map back to one of the requirements pinned down in section 5.

Interviewer:

> Draw the whole architecture. As you draw it, I want to be able to see which requirement each added block corresponds to.

Student:

> Sure, I'll draw it following the data flow from entry point to the edge.

```mermaid
flowchart TB
User[User/Recipient] --> API[Platform service]
Courier[Couriers from each carrier] --> API
API --> DB[(Relational DB<br/>Station/Compartment/Reservation/Package/Carrier)]
API --> Geo[(Geo-search<br/>nearby stations with free space)]
API --> Cache[(Capacity/hotspot cache)]
Locker[Locker edge terminal] -->| operation log| Stream[Message stream Kafka]
Stream --> Ingest[Log ingestion and state convergence]
Ingest --> DB
Sched[Scheduled expiry / reconciliation] --> DB
KeyCfg[Key management and config center] --> Locker
API -. notify.-> MQ[Message queue] --> Notify[Notification service]
```

Every block added beyond the first two pieces maps to a requirement it props up. The **platform service** is still the business entry point, where `recommend_and_reserve` combines geo-search with reservation. The **geo-search store** specifically answers "which nearby station has room," offloading that kind of query from the primary database. The **locker** is a distributed edge terminal — its `offline_pickup` can open the door without depending on the platform, and the logs it produces flow back to the platform through the **message stream**, where the **log ingestion** stage converges state according to the "locker is authoritative" rule. The **key management and config center** distributes the verification public key and carrier credentials to lockers — it's the root of the entire offline trust chain. Reconciliation happens day-by-day in **offline batch processing**, never touching the real-time path.

Interviewer:

> Walk me through the data flow of an offline pickup end to end, following the diagram, so I can see clearly where "trust" and "ground truth" each live.

Student:

> At drop-off, the platform signs a self-contained pickup code with its private key and sends it to the recipient; the recipient enters the code at the locker, and even if the locker is offline, it can verify the signature locally with the preloaded public key, check expiry, open the door, and record a log entry locally. Once the locker is back online, the log flows back through the message stream, and the platform treats that log as authoritative to mark the package picked up and free the compartment — even correcting itself if it had previously assumed the package was still inside. Throughout this chain, "trust" is embedded in the code itself, and "ground truth" is whatever the locker did — these two points are the pillars of offline consistency.

With architecture and data flow covered, let's mark the points in this piece worth digging into further, to expand one at a time later.

Interviewer:

> Which parts of this version do you think are most worth digging into? If I asked you to pick one to expand on right now in an interview, which would you choose?

Student:

> I'd mark four deep-dive points. One, eventual consistency for offline unlocking — how the signed code is designed, how inconsistency during the offline window converges, and who has authority. Two, geo recommendation plus reservation — how to pick a geo index, how to balance "nearby" against "has room," and how reservation failure falls back. Three, peak shaving — how to spread drop-off load across space and time. Four, multi-carrier reconciliation — how to adjudicate when the logs don't match what each carrier claims. If I had to pick one to expand first, I'd choose offline consistency — it's the most interesting part of this piece.

By volunteering "I think offline consistency is the most interesting part, let's expand on it," the student keeps control of the pace. These deep-dive points are just marked here for now — full treatment comes later.

---

## 8. Wrap-up: three rungs of one ladder, one problem

Having walked through all three pieces, the path is clear in hindsight. **It was the same locker problem the whole way through, the use case never changed** — we did exactly one thing: added boundary conditions back, layer by layer.

- Piece 06 pinned the scope to a single station, making it a pure data-modeling problem: three entities, two layers of functions, one relational database.
- Piece 07 loosened it into a city-wide locker network, bringing in concurrent reservations and asynchronous expiry — it became a concurrency-plus-async problem, adding a cache, a queue, scheduled jobs.
- Piece 08 loosened it into an open platform, layering on multi-party aggregation, geo-search, offline eventual consistency, and peak-shaving reconciliation — it became a full architecture problem.

And at every step, we never threw out the previous step: the model kept growing, the functions kept accumulating, the building blocks kept multiplying — but the foundation has always been those same three entities and two layers of functions from piece 06. This is exactly what real interviews look like: interviewers rarely swap problems on you; they **stick with one problem and keep piling on pressure**, watching whether your design can grow along with it. You should now feel the weight of that line from piece 05: the framework is scaffolding, not an assembly line — the same scaffolding holds up a single station just as well as a whole city-wide platform.

The package-locker storyline ends here. Next up, we switch to a brand-new problem — a system for splitting expenses among friends — back to the easy tier. You'll see the same framework, the same two-layer function style, work just as well on a completely different problem.
