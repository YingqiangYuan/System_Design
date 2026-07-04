# Case Study 5, Subscription Tracker: Bringing Back Scheduled Jobs and Notifications

> This is the last problem in the introductory practice tier, medium difficulty, and another brand-new, everyday problem: modern life means a pile of subscriptions — Netflix, Spotify, iCloud, the gym — auto-billed and often forgotten. This piece designs a system that **rounds up all your subscriptions, reminds you before they renew, and warns you when a price goes up** — the kind of thing Rocket Money does. It's a much bigger scale than the expense-splitting problem — millions of users, each with a pile of subscriptions — so the two things piece 09 barely needed come back: scheduled jobs and notifications. You'll see them earn their keep again in a setting completely different from package lockers.

---

## 1. Clarify and scope

New problem, so the first step as always is to nail down scope. This one is called "design a subscription-management and billing-reminder app" — the prompt sounds casual, but the boundaries still need to be pinned down first.

Interviewer:

> New problem: "design a subscription-management and billing-reminder app." Let's clarify — what do you think the core roles and core functionality are?

Student:

> The role should just be the user. Core functionality, I'd guess: track all of a user's subscriptions, remind them before a charge is coming, and warn them if a price goes up.

That covers all three things: aggregation, renewal reminders, price-hike detection. Next come the clarifying questions whose answers actually change the design. Where the data comes from is the most important one.

Interviewer:

> Right, three things: aggregation, renewal reminders, price-hike detection. One more clarifying point: is subscription info entered manually by the user, or do we automatically pull it from their bank statements?

Student:

> Automatically pulling bank statements is a whole separate project involving bank integrations. Let's do manual entry for this version?

The student just cut out the heaviest boundary on their own initiative — the right call. Bank integration would rewrite the whole nature of the problem; it's worth a mention as a deep-dive point and nothing more. The interviewer follows up by locking in this version's assumptions and scale.

Interviewer:

> Right, this version assumes subscriptions are entered by the user or imported from an already-parsed statement — we don't do bank integration. The actual charge happens externally in real life too — we're only responsible for **recording and reminding**, not actually charging anything. Give me the scale: millions of users, roughly a dozen subscriptions each, so tens of millions of subscription records, with a batch coming due every day. Recap the scope.

Student:

> Scope: users enter subscriptions, get reminded before renewal, get warned on price hikes, and can see an overview. No bank integration, no real charging. Scale up to tens of millions of subscriptions.

Scope is locked. The difficulty here isn't in any single operation — it's in two things at scale: efficiently pulling out the batch of soon-to-renew subscriptions from tens of millions of records every day, and reliably getting the reminders sent out. One is scheduled batch processing, the other is notifications — these two threads run through everything that follows.

Interviewer:

> Good. Remember this problem's two difficulties: efficiently pulling the soon-to-renew batch out of tens of millions of subscriptions every day, and reliably sending out the reminders. One's scheduled batch processing, one's notifications — we'll get to both.

---

## 2. Build the data model

With scope set, build the data model first. Pull nouns out of the prompt and work out relationships.

Student:

> The nouns are user, subscription. Price-hike detection needs to compare against past charges, so we also need to record every charge. I'll set up three entities: User, Subscription, ChargeRecord. One user has multiple subscriptions, one subscription has multiple charge records.

```mermaid
erDiagram
USER ||--o{ SUBSCRIPTION : "has"
SUBSCRIPTION ||--o{ CHARGE_RECORD : "generates"
```

Three entities, two one-to-many relationships. Price-hike detection needs historical charges to compare against, so ChargeRecord isn't optional. Here's the meaning of each field.

**User**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique user ID |
| name | str | Display name |
| email | str | Contact address for sending reminders |

**Subscription**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique subscription ID |
| user_id | int | Which user it belongs to |
| service_name | str | Service name, e.g. Netflix |
| amount | Decimal | Current per-cycle cost |
| billing_cycle | str | Billing cycle: monthly or yearly |
| next_charge_date | date | Next charge date; both reminders and scanning rely on it |
| status | str | active or canceled |

**ChargeRecord**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique record ID |
| subscription_id | int | Which subscription it belongs to |
| amount | Decimal | Amount actually charged this time |
| charged_at | date | The date of this charge |

Amounts always use `Decimal` — the domain rule that applies wherever money is involved; floating-point error would cause mistakes when comparing prices. There's also a pivotal field hiding in this table, worth pointing out right now.

Interviewer:

> Same rule, `Decimal` for amounts. There's a field here that's the linchpin of the whole piece — can you spot which one?

Student:

> `next_charge_date`. Reminders need it to find "the ones coming due soon," and scanning performance depends entirely on it.

Exactly. The renewal scan does a range query on this field, and the whole reminder chain's performance rests on it. Keep this field in mind — it'll directly determine which index we build in section 6.

Interviewer:

> Right, keep it in mind — it'll determine which index we build in section 6.

---

## 3. Grow the API from the model (low-level atomic operations)

First define the models for the three entities, for reuse later.

```python
from datetime import date
from decimal import Decimal
from pydantic import BaseModel

class Subscription(BaseModel):
id: int
user_id: int
service_name: str
amount: Decimal
billing_cycle: str               # "monthly" | "yearly"
next_charge_date: date
status: str                      # "active" | "canceled"

class ChargeRecord(BaseModel):
id: int
subscription_id: int
amount: Decimal
charged_at: date
```

Low-level atomic operations, each doing exactly one thing, no business orchestration. Create a subscription, record a charge.

```python
class CreateSubscriptionRequest(BaseModel):
user_id: int
service_name: str
amount: Decimal
billing_cycle: str
next_charge_date: date

def create_subscription(req: CreateSubscriptionRequest) -> Subscription:
# step 1: create a new Subscription, status = "active"
# step 2: return the new subscription
...

def record_charge(subscription_id: int, amount: Decimal, charged_at: date) -> ChargeRecord:
# step 1: add a new ChargeRecord
# step 2: return the record
...
```

Then three query and advance-type atomic operations. Note that step 2 of `find_active_due_within` explicitly states "must use the index, no full table scan" — this constraint gets revisited repeatedly in sections 5 and 6.

```python
def find_active_due_within(days: int) -> list[Subscription]:
# step 1: query subscriptions where status=active and next_charge_date is within the next `days` days
# step 2: this query uses the index on next_charge_date, must not do a full table scan
# step 3: return this batch of soon-to-be-charged subscriptions
...

def get_recent_charges(subscription_id: int, n: int) -> list[ChargeRecord]:
# step 1: return the most recent n charge records for this subscription, ordered by charged_at descending
...

def advance_next_charge_date(subscription_id: int) -> Subscription:
# step 1: push next_charge_date forward by one cycle, per billing_cycle
# step 2: return the updated subscription
...
```

---

## 4. Wire up the core flows (business-level actions)

With the low-level layer ready, start orchestrating the business logic. This layer is what users actually trigger — the function bodies are combinations of section 3's low-level functions.

Interviewer:

> Low-level layer's ready. What business-level actions do you have in mind?

Student:

> Four: add a subscription, scan and send reminders, record a charge and check for a price hike, and view the overview. Let's start with the two the user directly triggers: adding a subscription, and viewing the overview.

```python
class AddSubscriptionRequest(BaseModel):
user_id: int
service_name: str
amount: Decimal
billing_cycle: str
first_charge_date: date

def add_subscription(req: AddSubscriptionRequest) -> Subscription:
# step 1: create_subscription to create this subscription, next_charge_date set to first_charge_date
# step 2: return the subscription
...

class DashboardItem(BaseModel):
service_name: str
amount: Decimal
next_charge_date: date

class Dashboard(BaseModel):
items: list[DashboardItem]
monthly_total: Decimal           # total spend across all subscriptions, normalized to a monthly figure

def get_dashboard(user_id: int) -> Dashboard:
# step 1: pull all of this user's active subscriptions
# step 2: normalize yearly costs down to a monthly figure and sum with the monthly ones
# step 3: return the subscription list and the monthly total
...
```

Both of these are ordinary reads and writes. What's actually the core of this problem is the other two actions, and the thing most easily overlooked about them is that **they're triggered differently**.

Interviewer:

> That leaves scan-and-remind and price-hike detection. Who triggers these two actions, and when?

Student:

> Renewal reminders run "once a day," triggered periodically by a scheduled job. Price-hike detection is different — it should happen every time a charge gets recorded, comparing the price on the spot. So it's triggered by the "record a charge" event, not on a schedule.

The student nailed the key distinction: one is driven by a scheduled job, the other by a charge event. Let's look at renewal reminders first — triggered once a day by a scheduled job, a classic fan-out.

```python
def scan_and_send_reminders() -> None:
# called once a day by a scheduled job
# step 1: find_active_due_within(3) pulls subscriptions coming due within the next 3 days (uses the index)
# step 2: build a reminder message for each one, carrying user_id and subscription info
# ("your Netflix will be charged $15.99 in 3 days"); the recipient's email isn't looked up here,
#         that's left for the notification service to resolve from user_id right before sending —
#         the scan only cares about producing messages fast
# step 3: push each reminder onto the message queue, to be sent by email asynchronously by the notification service
#         not sent synchronously here — hundreds of thousands of them would grind the job to a halt,
#         and retries would be a mess
...
```

Now price-hike detection. It doesn't run on a schedule — it's **triggered by an externally reported charge**. As noted in section 1, a charge is a real event that happens externally, and we're only responsible for recording it — so whenever a charge gets reported in, we call the function below to record it and compare prices on the spot. In other words, this function is itself the entry point for "reporting a charge" — its caller is an external billing event, not a scheduler.

```python
class RecordChargeResult(BaseModel):
price_hiked: bool
old_amount: Decimal | None = None
new_amount: Decimal | None = None

def record_and_detect_hike(subscription_id: int, amount: Decimal,
charged_at: date) -> RecordChargeResult:
# step 1: get_recent_charges(subscription_id, 1) fetches the previous charge amount
# step 2: record_charge to log this charge
# step 3: advance_next_charge_date to push the next charge date forward by one cycle
# step 4: if there's no previous charge (this is the first one), it's not a price hike, return directly
# step 5: otherwise compare prices; if this one is higher than the last, update the subscription's amount
#         to the new price, and push a "price increased" reminder onto the message queue
# step 6: return whether it was a price hike
...
```

Student:

> I notice neither `scan_and_send_reminders` nor `record_and_detect_hike` sends email directly — they just push messages onto a queue. Is that intentional?

This observation lands right on the most important decision in this problem. The **production** of a reminder (scanning, detection) is decoupled from its **delivery** (sending the email) by a queue. The producing side just cares about pulling data fast and dropping a message; the sending side consumes slowly, retries on failure. The two sides are decoupled and don't drag each other down. The sequence of a renewal scan makes this clearer.

```mermaid
sequenceDiagram
participant Scheduler as Scheduled trigger
participant Scan as scan_and_send_reminders
participant DB as Relational DB
participant MQ as Message queue
participant Notify as Notification service
Scheduler->> Scan: triggers daily
Scan->>DB: find_active_due_within(3) (uses next_charge_date index)
DB-->> Scan: batch of soon-to-be-charged subscriptions
Scan->>MQ: pushes each reminder message
MQ->> Notify: consumes asynchronously, sends email, retries on failure
```

---

## 5. Hook up the requirements

With the implementation in place, this section hangs every requirement back onto its function to prove the design really holds up. Functional requirements first.

Interviewer:

> The four functional requirements — where does each one land?

Student:

> Adding a subscription is `add_subscription`, viewing the overview is `get_dashboard`, renewal reminders is `scan_and_send_reminders`, price-hike detection is `record_and_detect_hike`. All four functional requirements map cleanly onto functions.

Functional requirements check out. The non-functional ones are what's genuinely heavy in this problem — noticeably more demanding than the expense-splitting piece — and we need to pin down exactly which step of which function carries each one.

Interviewer:

> Functional requirements are fine. Non-functional requirements are much heavier this time. Start with the most critical: pulling the soon-to-renew batch out of tens of millions of subscriptions every day — how do you guarantee that scan actually completes in reasonable time?

Student:

> It's carried by step 2 of `find_active_due_within`. The query uses the index on `next_charge_date`, touching only that small slice of the near future, never a full table scan. This index is the lifeline of this problem's performance — it's the difference between that daily scan taking seconds versus hours.

This is where the pivotal field flagged in section 2 pays off. "Periodic work should use an index, not a full scan" is a recurring move across the introductory tier, and this problem is its textbook case. Next, the notification side.

Interviewer:

> Good. Second: how do hundreds of thousands of reminders get sent out reliably, and hold up under that volume?

Student:

> Carried by step 3 of `scan_and_send_reminders` and step 5 of `record_and_detect_hike` — reminders are always pushed onto a message queue and sent asynchronously. Sending hundreds of thousands of them synchronously would grind the scheduled job to a halt, and any hiccup in the email service would take down the scan with it. Going through a queue decouples production from delivery, retries automatically on failure, and one failed send doesn't affect the rest.

Decoupling production and delivery via a queue is exactly the payoff of that key decision from section 4. Next, the correctness of price-hike detection itself.

Interviewer:

> What guarantees the correctness of price-hike detection?

Student:

> Carried by steps 1 and 5 of `record_and_detect_hike` — compare the previous charge amount against this one, and only alert and update the recorded price if it's actually higher. `Decimal` keeps the comparison free of floating-point error.

The last requirement needs extra care, because it surfaces a boundary that can't be glossed over. There's a rule here: never claim something is solved when it isn't.

Interviewer:

> There's also the recurring advance-the-date requirement — every time a charge is recorded, the next date has to move forward. Does that incidentally guarantee reminders don't repeat?

Student:

> That's carried by `advance_next_charge_date` inside `record_and_detect_hike` — every recorded charge pushes the next date forward by one cycle, moving the subscription into its next billing cycle. But it only guarantees that once a charge is recorded, we stop computing off the old date — **it does not guarantee reminders won't repeat**. The scan pulls anything due within the next 3 days every day, so the same subscription can get pulled several days in a row before it's actually due — deduplication is a separate matter.

The student didn't claim deduplication as solved — exactly the stance to hold. Reminder deduplication is listed among the deep-dive points in section 7; this version doesn't solve it, and the two places need to stay consistent — no quietly claiming it's handled here.

Interviewer:

> Right, don't claim dedup is solved here — leave it for the deep-dive points, and keep the two consistent.

---

## 6. Pick a building block for each requirement

With requirements accounted for, pick a tech choice for each one. Every choice needs a clear reason for what you picked, why you picked it, and why not the common alternative. Start with primary storage.

Interviewer:

> What's your primary store? Why not a key-value store or a document store?

Student:

> A relational database (PostgreSQL / RDS), with an index on `next_charge_date`. The data is a regular three-layer relationship — user, subscription, charge — and the scan heavily depends on "grab a date range" — a relational database's B-tree index is exactly built for range queries. Not a key-value store (DynamoDB): it's fast for single-key lookups, but "get all subscriptions due within the next three days" is a range scan across a large number of records — a key-value store would need extra secondary-index design to barely manage it, nowhere near as direct as one index in a relational database. Also not stuffing subscriptions into a document store: the data structure is fixed, the relationships are clear, a document model's flexibility doesn't help here, and it would sacrifice the convenience of range indexing.

Cover what you picked, why, and why not two alternatives — all three boxes checked. Next, scheduling.

Interviewer:

> Who drives the scan job? Why not real-time polling, or piggybacking the scan on user requests?

Student:

> Pick a managed scheduled trigger (e.g. EventBridge, daily) to drive the scan job — renewal reminders are naturally a "run once a day" batch job. Not real-time polling (checking every minute who's coming due soon) — that's wasteful and unnecessary; reminders only need day-level precision. And definitely not piggybacking it on a user request: a request and a "full-table scan" are two completely different things — you should never stuff a scan across tens of millions of rows into some user's API call.

Notifications are where the tech judgment really shows, because it involves a decision that's the exact opposite of an earlier piece.

Interviewer:

> How do you send notifications? Why not send email synchronously, why not Kafka?

Student:

> Pick a managed message queue (SQS) plus a standalone notification service. Reminder volume is high, needs to be async, needs failure retries — a queue is built to handle exactly that, and it also offloads the sending burden from the scan job. Not synchronous email: the scan job would get dragged into hours-long delays by email latency, and an email service outage would fail the entire batch of reminders. Not Kafka: this is just simple "hand off reminder tasks to consumers for sending" — it doesn't need Kafka's high-throughput log and replay capabilities; SQS is simpler and sufficient.

This point is worth calling out on its own: it's the exact opposite of piece 08. There, locker logs needed ordering and replay, so it used Kafka; here, it's just task distribution, so SQS is enough. The tech choice follows the requirement, not "heavier is always better." And finally, we need the confidence to say "this doesn't need anything."

Interviewer:

> Does the overview view need a cache?

Student:

> Not for this version. When a user looks at their dashboard, we're live-aggregating their dozen or so subscriptions — the cost is tiny. If we later get something like "total revenue across the whole platform per month" — a heavy aggregation across all users — that's when we'd bring in a cache, not before.

Recognizing the nature of the problem and having the confidence not to add something is just as much a tech decision as knowing what to add — again, judge the need first, don't default to adding a layer.

---

## 7. Draw the architecture, mark the deep-dive points

With the tech choices settled, assemble the full architecture. Here's the diagram.

```mermaid
flowchart LR
App[Subscription-management app] --> Svc[Subscription service]
Svc --> DB[(Relational DB<br/>User / Subscription / ChargeRecord<br/>next_charge_date index)]
Sched[Scheduled trigger] --> Scan[Renewal scan job]
Scan --> DB
Scan --> MQ[Message queue SQS]
Svc -. price-hike alert.-> MQ
MQ --> Notify[Notification service email]
```

Interviewer:

> Walk me through this diagram — what's the responsibility of each block?

Student:

> Three more blocks than the expense-splitting problem, and each one maps to a requirement it props up. The **subscription service** carries the actions users trigger directly — adding a subscription is one write, viewing the overview is one small aggregate read. The **relational database** holds the three-layer data, and that `next_charge_date` index is the performance foundation of the whole reminder chain. The **renewal scan job** sits outside the user-request path entirely, woken up once a day by the **scheduled trigger** — its only job is to use the index to pull soon-to-renew subscriptions and drop each reminder onto the queue. The **message queue** catches both the renewal reminders from the scan and the price-hike reminders from recording a charge; the **notification service** consumes from the other end at its own pace, sends email, retries on failure.

Component responsibilities are covered. The most interesting thing about this architecture is that it has two reminder chains, produced completely differently, yet sharing the same delivery channel — worth walking through the full data flow.

Interviewer:

> How do the two reminder chains flow through this diagram? What's different about them?

Student:

> Renewal reminders are "pulled" — the scheduled trigger kicks off the scan, the scan pulls target subscriptions by date index, pushes messages, the notification service sends them. Price-hike reminders are "pushed" — when a charge gets recorded by `record_and_detect_hike`, it compares against the last price on the spot, and if it's higher, immediately pushes a message. Both chains eventually converge into the same queue and the same notification service — different production paths, shared delivery channel.

One pull, one push, two production points, one shared delivery channel — this structure is a very common skeleton for notification-type systems. Before wrapping up, let's proactively flag the deep-dive points, as a signal of "I know how deep this goes."

Interviewer:

> Last thing — where do you think the depth is in this design, the parts this version didn't dig into?

Student:

> I can flag four. One, scaling the scan job — how do you shard the scan across tens of millions of subscriptions, should the scan itself run in parallel. Two, notification dedup and idempotency — when the scan reruns or a message gets redelivered, the same reminder can't go out twice (that's the one left over from section 5). Three, timezone issues with `next_charge_date` — "due in 3 days" means a different absolute moment for users spread across different timezones. Four, the big boundary we cut out — automatically pulling bank statements — and how that would reshape the whole system if we ever did it.

All four deep-dive points are properly flagged, and notification dedup ties back directly to the thread left open in section 5 — consistent front to back.

---

## 8. Wrap-up

The subscription tracker is shaped the opposite of expense-splitting: that one was "light writes, heavier compute, tiny scale," letting us shrink the architecture to its simplest form; this one is "large scale, needs scheduled scanning, needs reliable notification," so scheduled triggers, message queues, and index optimization all come back. But look back and you'll see the framework is still the same seven steps, the two-layer function style is still the same pattern — what changes is just the distribution of the requirements, and the requirements are what decide which building blocks belong and which don't.

That wraps up the five introductory practice pieces. The three-stage escalation of the package-locker problem showed you how one problem grows up; expense-splitting and subscription tracking, two independent problems, showed you the framework works just as well in a different setting. More importantly, you should have built some muscle memory for the sequence of moves by now: given any problem, clarify first, then model, grow the API, wire up the flows, hook up the requirements, pick components as needed, and only then draw the architecture — instead of piling on components right out of the gate. Next up is a transitional piece on how emphasis and delivery shift going from introductory to intermediate difficulty, before we move into the intermediate-to-advanced practice tier (pieces 12 through 16), where the problems get noticeably bigger and harder; once those are done, we move into the review section to talk interview methodology.
