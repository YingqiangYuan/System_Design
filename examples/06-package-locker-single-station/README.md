# Practice 1, Package Pickup Locker: Get One Station Right First

> This is the first article in the "Learn System Design" practice track, and it's the lightest difficulty tier. Starting here, we stop lecturing on theory alone and instead reconstruct a mock interview: the interviewer asks, we (the candidate, labeled "Student" in the dialogue) answer, with narration woven in to explain what's happening, putting the seven-step framework from Article 05 to real use on an actual problem — and every step lands on something concrete and executable, not just talk. The problem is "design a package pickup locker" — the kind of Amazon Locker you've seen in an apartment lobby or outside a grocery store. This version starts with the simplest form: a single station. Articles 07 and 08 will take the same problem and scale it up, step by step, to a citywide platform.

---

## 1. Clarify and Scope

The problem is one sentence: "design a package pickup locker." A seasoned engineer's first move isn't to draw an architecture diagram — it's to pin down that vague sentence and nail down the scope. Let's walk through this first step, with the interviewer posing the problem and constraints, and the student doing the clarifying.

Interviewer:

> The problem is one sentence: "design a package pickup locker." Don't rush into drawing architecture — walk through the clarification step first. You ask, I'll define.

Student:

> How many roles does this system need to manage? I can think of couriers and recipients.

Interviewer:

> Just those two. Couriers drop off packages, recipients pick them up with a code. No admin role for now.

Student:

> How many stations are we talking about? One set of lockers for a single apartment complex, or a locker network for an entire city?

Interviewer:

> That question directly determines the difficulty. This version is just one station, one set of lockers, a few dozen compartments. Multi-station and cross-city dispatch come later.

Student:

> Do we need to handle payment? Some lockers charge a fee for overstaying.

Interviewer:

> No payment, no overtime fees. This version focuses on just the one core thing: safely storing a package, then letting the right person take it out.

Student:

> Let me pin down the scope: one station, several compartments, couriers drop off, recipients pick up with a code, no payment, no multi-station.

The scope converges cleanly. But there's still one detail that determines the data model that hasn't been asked about, so the interviewer brings it up.

Interviewer:

> There's one key detail you haven't asked about: do compartments have sizes?

Student:

> They should. An envelope and a large box can't fit in the same size compartment.

Interviewer:

> Right. Compartments come in three sizes — small, medium, large — and packages have sizes too. When dropping off, the package goes into the smallest compartment it fits in. Note this constraint down — it's the only part of this otherwise simple problem with any real technical substance.

The output of this step is a locked-down scope plus one key constraint: single station, three compartment sizes, two actions (drop-off and pickup), size matching without overbooking. Scoping explicitly (stating clearly that this is single-station only, no payment) exists to avoid the most common source of disagreement in interviews — the two sides having different default assumptions about "how far to take this."

---

## 2. Build the Data Model

With the scope locked down, step two is to pull entities out of the problem statement, define their attributes, and connect their relationships — without touching architecture yet. This is "data model first" in practice.

Student:

> Following the habit from Article 02, I'll find entities first without touching architecture. The nouns here are compartment, package, pickup code.

Interviewer:

> Starting from nouns, good. Give each a few attributes — how do the relationships connect?

Student:

> One package goes into one compartment — a one-to-one relationship while occupied. One package maps to one pickup code — also one-to-one. I'm torn on whether the pickup code deserves its own entity.

Interviewer:

> Which way are you leaning, and why?

Student:

> I lean toward making it its own entity. Because the code has its own lifecycle — it expires, it gets used — and something with independent state is worth modeling as an entity.

The student's judgment lands right on the principle from Article 02: anything with independent state and a lifecycle deserves to be an entity. The pickup code is exactly that, so the three entities are finalized, and the relationships become an ER diagram.

```mermaid
erDiagram
COMPARTMENT ||--o| PACKAGE : "currently stores"
PACKAGE ||--|| PICKUPCODE : "redeemed with"
```

Fields for the three entities, each with a one-line explanation:

**Compartment**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique compartment ID |
| size | Size | Compartment size: small / medium / large |
| status | str | Current status: free or occupied |
| current_package_id | int \| None | ID of the package currently stored, None when free |

**Package**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique package ID |
| size | Size | Package size, determines which compartments it fits |
| recipient_phone | str | Recipient's phone number, used to send pickup notifications |
| status | str | Package status: stored in the locker or picked_up |
| compartment_id | int \| None | ID of the compartment it's in, None after pickup |

**PickupCode**

| Field | Type | Meaning |
|------|------|------|
| code | str | Randomly generated pickup code, used by the recipient to open the door |
| package_id | int | Which package this code corresponds to |
| expires_at | datetime | Expiration time, invalid after this |
| used | bool | Whether it's already been used, set to True after pickup |

There's a relationship detail worth calling out explicitly: the one-to-one between Package and Compartment is a "while occupied" one-to-one. Once a package is picked up, the compartment frees up and can hold a different package next — so this relationship is expressed dynamically via Compartment's status and current_package_id, not as a permanent binding.

---

## 3. Grow the API from the Model (Low-Level Atomic Operations)

With the model in place, step three is to grow an interface out of it. Start with low-level functions — simple wrappers around operations on the model. Each does exactly one atomic thing, inputs and outputs are defined with pydantic, and function bodies are just commented steps, no implementation. Shared data structures are defined up front in this section and reused later.

```python
from datetime import datetime
from enum import Enum
from pydantic import BaseModel

class Size(str, Enum):
    small = "small"
    medium = "medium"
    large = "large"

class Compartment(BaseModel):
    id: int
    size: Size
    status: str                      # "free" | "occupied"
    current_package_id: int | None = None

class Package(BaseModel):
    id: int
    size: Size
    recipient_phone: str
    status: str                      # "stored" | "picked_up"
    compartment_id: int | None = None

class PickupCode(BaseModel):
    code: str
    package_id: int
    expires_at: datetime
    used: bool = False
```

Then a handful of low-level atomic functions.

```python
class FindFreeCompartmentRequest(BaseModel):
    package_size: Size

class FindFreeCompartmentResult(BaseModel):
    compartment: Compartment | None  # None if no suitable compartment found

def find_free_compartment(req: FindFreeCompartmentRequest) -> FindFreeCompartmentResult:
    # step 1: from compartments with status == free, filter down to those large enough for package_size
    # step 2: among candidates, pick the smallest size that still fits, to avoid wasting large compartments on small packages
    # step 3: if there are multiple of the same size, pick any; if none, compartment = None
    ...
```

```python
class OccupyCompartmentRequest(BaseModel):
    compartment_id: int
    package_id: int

def occupy_compartment(req: OccupyCompartmentRequest) -> Compartment:
    # step 1: change this compartment's status from free to occupied
    # step 2: point current_package_id at package_id
    # step 3: return the updated compartment
    ...

def release_compartment(compartment_id: int) -> Compartment:
    # step 1: change status back to free
    # step 2: clear current_package_id to None
    # step 3: return the updated compartment
    ...
```

```python
class CreatePackageRequest(BaseModel):
    size: Size
    recipient_phone: str
    compartment_id: int

def create_package(req: CreatePackageRequest) -> Package:
    # step 1: create a new Package with status = "stored"
    # step 2: point compartment_id at the compartment it's stored in
    # step 3: return the new package
    ...

def generate_pickup_code(package_id: int) -> PickupCode:
    # step 1: generate a sufficiently long random code, not sequential, not predictable
    # step 2: set an expiration time, e.g. 3 days out
    # step 3: used = False, save and return
    ...
```

```python
class ValidatePickupCodeResult(BaseModel):
    package_id: int | None           # None if invalid
    reason: str | None = None        # reason for invalidity

def validate_pickup_code(code: str) -> ValidatePickupCodeResult:
    # step 1: look up PickupCode by code; not found means invalid
    # step 2: if used is already True, invalid (already redeemed)
    # step 3: if expires_at has passed, invalid (expired)
    # step 4: if all checks pass, return the corresponding package_id
    ...
```

```python
def mark_package_picked(package_id: int) -> Package:
    # step 1: change the package's status to picked_up, clear compartment_id
    # step 2: set the corresponding PickupCode.used to True
    # step 3: return the updated package
    ...
```

Each of these functions is deliberately dumb — just a few lines of change. They're building blocks; they don't know anything about "dropping off" or "picking up" as business concepts. The business logic ties them together in the next section.

---

## 4. String Together the Core Flows (Business-Level Actions)

Step four wires the low-level building blocks together in business order, producing business functions — the actions a user actually initiates. The form is the same as the previous section (pydantic input/output plus commented steps), but the key difference is: the body of a business function is an arrangement of lower-level function calls, and the comments must spell out which low-level function each step calls, and which steps must share a transaction. Let's start with drop-off.

```python
class DropOffRequest(BaseModel):
    package_size: Size
    recipient_phone: str

class DropOffResult(BaseModel):
    success: bool
    compartment_id: int | None = None
    pickup_code: str | None = None
    message: str | None = None       # failure reason, e.g. "station full"

def drop_off(req: DropOffRequest) -> DropOffResult:
    # step 1: find_free_compartment to find the smallest empty compartment that fits
    # step 2: if none found -> return success=False, message="no suitable empty compartment"
    # step 3: create_package to create the package (status=stored), assigned to that compartment
    # step 4: occupy_compartment to mark the compartment occupied, pointing at the package
    #         steps 3 and 4 run in the same database transaction,
    #         to guarantee we never end up with "compartment occupied but no package created" or vice versa
    # step 5: generate_pickup_code to generate the pickup code
    # step 6: send the notification asynchronously (hand the phone number and code to the notification service, don't block the return)
    # step 7: return success=True, compartment ID, pickup code
    ...
```

```python
class PickUpRequest(BaseModel):
    code: str

class PickUpResult(BaseModel):
    success: bool
    compartment_id: int | None = None
    message: str | None = None

def pick_up(req: PickUpRequest) -> PickUpResult:
    # step 1: validate_pickup_code to validate the code (exists, unused, not expired)
    # step 2: if invalid -> return success=False, message=reason for invalidity
    # step 3: look up the package's compartment, return compartment_id so the locker can open it
    # step 4: mark_package_picked to mark it as picked up, invalidate the code
    # step 5: release_compartment to free up the compartment
    #         steps 4 and 5 run in the same transaction
    # step 6: return success=True, compartment ID
    ...
```

```python
class FreeCountBySize(BaseModel):
    small: int
    medium: int
    large: int

def list_free_compartments() -> FreeCountBySize:
    # step 1: group by size, count compartments with status == free
    # step 2: return the free count for each size
    ...
```

Student:

> I get this division of labor now. `drop_off` never touches the database directly — it just calls `find_free_compartment`, `create_package`, `occupy_compartment`, `generate_pickup_code` in sequence, wiring the business logic together.

Interviewer:

> So tell me, what do you actually get by splitting it into these two layers?

Student:

> The low-level layer manages "how to change one piece of data"; the business layer manages "how many steps make up one action, in what order, and which steps need to share a transaction." Changing one atomic operation doesn't ripple into business ordering, and reading a business function makes the transaction boundaries obvious at a glance.

It's exactly this two-layer split that lets "changing data" and "orchestrating business logic" evolve independently. Drawing the drop-off flow as a sequence diagram makes the relationship between the two layers immediately clear:

```mermaid
sequenceDiagram
participant Courier
participant BusinessLayer as drop_off
participant LowLevel as Atomic Operations
Courier->>BusinessLayer: drop_off(size, phone)
BusinessLayer->>LowLevel: find_free_compartment
BusinessLayer->>LowLevel: create_package + occupy_compartment (same transaction)
BusinessLayer->>LowLevel: generate_pickup_code
BusinessLayer-->>Courier: return compartment ID and pickup code
BusinessLayer-)Notification Service: send SMS asynchronously
```

---

## 5. Map to Requirements

The first four steps built out the model and the two-layer function structure. Step five maps requirements back onto this design, one by one, to prove it actually holds up. This section doesn't touch code — it's a conversation walking through functional and non-functional requirements, with each one tied back to a specific step in a specific function from the previous section.

Interviewer:

> Let's start with functional requirements. What are the handful of things this system offers externally, and which function does each land on?

Student:

> There are really just three: drop off, pick up, check available compartments — `drop_off`, `pick_up`, `list_free_compartments` respectively, all already mapped to functions. The size-matching rule is hidden in steps 1 and 2 of `find_free_compartment` — that's where "the smallest compartment that fits" gets picked.

Every functional requirement is accounted for — nothing is left dangling. Next up are non-functional requirements. This problem is tiny in scale, and the interviewer wants to push the student to distinguish "what really matters" from "what can honestly be skipped."

Interviewer:

> Which non-functional requirements do you actually care about here? Don't try to cover everything — pick the ones that truly matter.

Student:

> There are really only two I care about. One is correctness — absolutely no overbooking. Two is pickup code security.

Interviewer:

> Let's start with correctness. How do you guarantee the same compartment never holds two packages at once?

Student:

> Through step 4 of `drop_off`: `create_package` and `occupy_compartment` run in the same transaction, so they either both succeed or both fail — you'll never get "compartment occupied but no package created." Same logic on the pickup side: step 5 of `pick_up` puts "mark as picked up" and "release compartment" in one transaction, to avoid releasing the compartment too early. A single station has almost no concurrency, so one database transaction is enough — no need for anything heavier.

Interviewer:

> Now pickup code security — specifically, two fears: codes being guessed, and codes being reused. How do you block each?

Student:

> On the generation side, steps 1 and 2 of `generate_pickup_code` — random, long enough, time-limited — make the code unguessable. On the validation side, steps 2 and 3 of `validate_pickup_code` reject anything already used or expired, blocking reuse.

Both of the requirements that actually matter are mapped to specific steps in specific functions. For the remaining non-functional dimensions, the interviewer wants to confirm the student is willing to explicitly say "not doing this."

Interviewer:

> What about performance, scalability, availability?

Student:

> None of them are a concern in this version. One station, a few dozen compartments, a few hundred drop-offs and pickups a day each — that works out to a QPS far below 1.

This is an important thing to recognize: it's precisely because the scale is this small that we can confidently skip caching, sharding, and message queues, and save ourselves the complexity. There's a discipline to maintain here too: never claim an unsolved problem is solved. The concurrency gap in compartment allocation is, in this version, just "barely any concurrency so we're not worrying about it yet" — it's left as a deep-dive point for Section 7. So we can't claim it's already handled here — the two statements need to be consistent.

---

## 6. Pick Building Blocks for Each Requirement

With requirements clear, step six picks components for each one. The rule is: for every choice, state three things — what you're picking, why you're picking it, and why you're not picking the common alternative. The interviewer probes each choice in turn, with explanations woven into the narration.

Interviewer:

> What's your primary storage, and why not something else?

Student:

> A relational database — PostgreSQL, managed via RDS. Because both `drop_off` and `pick_up` need atomic updates across multiple records (creating a package plus occupying a compartment), and relational database transactions handle exactly this — a single `BEGIN...COMMIT` locks down correctness.

Interviewer:

> Why not a key-value or document store, like DynamoDB or MongoDB?

Student:

> Their support for transactions spanning multiple records is either absent or heavily limited — using them for compartment occupancy would mean reinventing multi-row consistency by hand. And this problem doesn't have massive data volume or horizontal scaling pressure, so none of NoSQL's strengths would even come into play.

Interviewer:

> Then why not just use Redis as primary storage — everything in memory, isn't that faster?

Student:

> No. Compartment and package state must be persistent — it absolutely cannot be lost on power failure. Pure in-memory storage as the source of truth can't satisfy that.

All three parts of the primary storage decision are covered: pick a relational database because of multi-row transactions, and skip NoSQL and pure in-memory storage each for a solid reason. Next, notifications.

Interviewer:

> How do notifications get sent? Why not just send the SMS synchronously inside `drop_off`?

Student:

> A managed push/SMS service, sent asynchronously — something like SNS. Drop-off should return the moment the write completes; SMS is slow and can fail, so it needs to be kicked out of the main flow and done async. If you called the SMS API synchronously inside `drop_off`, you'd drag drop-off down to SMS speed, and any SMS service hiccup would take drop-off down with it.

Interviewer:

> Should notifications go through a message queue like Kafka?

Student:

> No. Notification volume here is tiny — Kafka's partitions, consumer groups, and cluster operations would all be overkill. A managed SNS gets the job done in one step.

Which brings us to the step that best demonstrates judgment: having the confidence to say "we don't need this here."

Interviewer:

> Caching, microservices, scheduled jobs — should any of these be added?

Student:

> None of them. No caching, because read volume is small and hitting the database directly is no problem at all. No microservices split, one service is enough. No scheduled jobs, because this version doesn't do overtime reclaiming.

Explicitly stating "what's not needed" is just as important as stating "what is needed" — it proves you're choosing components based on requirements, not stacking up whatever's popular. A small problem deserves a small architecture.

---

## 7. Draw the Architecture, Mark the Deep-Dive Points

The first six steps worked out the model, functions, requirements, and component choices. Step seven assembles them into an architecture diagram. By this point, the architecture practically draws itself.

Student:

> After thinking through the first six steps, the architecture basically emerges on its own — just these three roles, three components.

```mermaid
flowchart LR
Courier[Courier App] --> Svc[Locker Service]
Locker[Locker Hardware] --> Svc
Recipient[Recipient] --> Svc
Svc --> DB[(Relational DB<br/>Compartment / Package / PickupCode)]
Svc -. async .-> Notify[Notification Service SNS]
Notify --> SMS[SMS to Recipient]
```

Interviewer:

> Walk me through this diagram: what does each component manage, and why is it laid out this way?

Student:

> The locker service is the sole business entry point — the business functions from Section 4 all run on it. The courier app calls `drop_off`; the locker hardware calls `pick_up` when the recipient enters a code — both paths converge on this one service. The relational database is the single source of truth — all state for the three entities lives here, and the drop-off/pickup transactions are guaranteed here too. The notification service hangs off to the side of the main flow — after a successful drop-off, the service hands off "who to notify with what code" and moves on; the SMS gets sent in the background, and whether it's slow or fails doesn't affect the fact that the drop-off already succeeded.

Interviewer:

> Now walk me through the data flow for one drop-off, then one pickup, so I can see how the request moves between components.

Student:

> For a drop-off: the courier app sends size and phone number, the service calls `drop_off`, which — in a single database transaction — picks a compartment, creates the package, occupies the compartment, generates the code and saves it, then hands the notification off to SNS, and finally returns the compartment number and code to the app; the locker opens the corresponding door so the courier can place the package. Pickup runs in reverse: the recipient enters the code at the locker, the service calls `pick_up`, and once validated, returns the compartment number so the locker opens the door, then in one transaction marks the package as picked up and frees the compartment.

This diagram has only three roles and three components, but the responsibility of each piece and the path of every request are completely clear: one business service funnels all entry points, one relational database guarantees correctness, and one notification service hangs off to the side sending SMS asynchronously. At this point the core architecture is complete, and the last step is to proactively call out the deep-dive points — a signal that says "I know how deep this rabbit hole goes."

Interviewer:

> Now that the diagram's done, call out the deep-dive points — this is where you show depth. How many would you pick for this version?

Student:

> Three. One, concurrency safety in compartment allocation: a single station has almost no concurrency, but if two couriers drop off at nearly the same moment and both go for the same empty compartment, there's a gap between `find_free_compartment` and `occupy_compartment` that needs a transaction or a lock to close. Two, the details of generating and validating pickup codes: how long counts as long enough, how long the expiration should be, whether to cap the number of failed attempts. Three, the trade-offs of the allocation strategy: when small compartments run out, should a small package be downgraded to occupy a large compartment, and would that leave large packages with nowhere to go?

Interviewer:

> Good picks. Remember the first one, because it's going to get amplified in the next article. With a single station, you can get away with saying "barely any concurrency, don't worry about it" — but once there are hundreds of stations, couriers will need to reserve compartments before they even set out, and "two packages racing for one compartment" turns from an edge case into a real, everyday failure. That gap you're glossing over now is exactly what the next article has to seal shut.

This remark from the interviewer is exactly the setup for this progressive series: the same problem, the same model — loosen the boundary a little, and something you could shrug off today becomes a core problem you must solve head-on tomorrow.

---

## 8. Summary

In this version, we took a locker problem down to its cleanest possible form: three entities, two layers of functions, two business flows, one relational database plus a bit of asynchronous notification. It's simple, but none of the seven steps were skipped, and every step landed on something concrete — the model has documented fields, the interface has function signatures, requirements map to the implementation, and every component choice comes with a stated reason.

It's simple only because the scope was pinned firmly to a single station. That one assumption is what makes concurrency, dispatch, and scale disappear entirely, leaving only the purest data modeling and allocation logic. In the next article, we remove that assumption: a city with hundreds of stations, couriers reserving compartments before setting out, packages that overstay getting reclaimed, notifications needed for both drop-off and pickup. You'll see the same problem, the same model — loosen the boundary, and the difficulty jumps up a level immediately.
