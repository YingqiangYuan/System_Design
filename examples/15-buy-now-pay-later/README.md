# Case Study 9, Buy Now Pay Later Installment System: The First Question That Bets Everything on Consistency and Finance

> This is article 15 in the mid-to-senior practice track, aimed at engineers with 2-5 years of experience. The previous article (article 14, customer support ticketing) centered on integration and state machines — teaching you how to break one thing into stages, chain multiple external systems together, and make state transitions flow strictly. This article swaps in a different skeleton. The prompt is "design a buy now, pay later (installment payment) system" — think Affirm, Afterpay: you choose to split a purchase into installments at checkout, the system approves it on the spot, generates a repayment plan, then automatically charges your card every month, and has to handle late payments too. Nearly all of its difficulty is packed into two things: consistency (money and state must never be miscalculated, must never be double-charged) and finance (amounts must be exact to the penny, and every transaction must reconcile). This article will show that a finance problem's data model runs slightly heavier than other problems (because state and amount are themselves the core), but it's still thin — the real weight sits entirely on "how do you keep local bookkeeping and an external payment gateway strongly consistent."

---

## 1. Clarify and Scope

Following the mid-to-senior gear shift, the data model and API get covered quickly, saving effort for the system. But for a finance problem, clarification especially cannot be skipped, because the boundaries of "who moves the money, what are we responsible for, which mistakes are absolutely forbidden" will directly determine the whole system's skeleton.

Interviewer:

> Design a buy now, pay later installment system, similar to Affirm. The user chooses installments at checkout, the system generates a repayment plan once approved, then auto-charges monthly, and needs to handle delinquency.

A good candidate won't jump straight to a schema — they'll first nail down "which part are we actually responsible for." What financial systems fear most is a vague scope: who moves the money, who does the bookkeeping, who's on the hook when something goes wrong. Any vagueness there is a recipe for disaster.

Student:

> Let me confirm the single most critical boundary first: does actually charging the user's card involve us integrating directly with banks and card networks, or is there an external payment gateway doing that, with us only responsible for orchestration and bookkeeping?

Interviewer:

> Assume there's already a mature external payment gateway (something like Stripe) that handles the actual money movement. You're responsible for orchestrating the whole installment flow and keeping accurate local records — you don't need to integrate with banks yourself.

Student:

> That clarifies the scope a lot. I understand the core scenarios are five: applying for installments at checkout, approval, generating the repayment plan once approved, auto-charging each period, and detecting/handling delinquency. Correct?

Interviewer:

> Correct, those five. For the approval step, you don't need to build a risk model — assume a risk service gives you an approve/decline result, and you're responsible for taking that result and running with it.

Student:

> Good, I'll put the risk model itself out of scope. One more thing to confirm: my understanding is that this system's requirement for "money and state" is absolute strong consistency — no eventual consistency or temporary miscalculation is acceptable. For example, the same installment must never be charged twice, and money must never be charged without being recorded locally. Correct?

Interviewer:

> Completely correct. That's the crux of this problem.

At this point the nature of the problem is locked in. It's not a problem about scale or throughput (even a huge number of installment users falls far short of podcast-streaming-level petabytes or hundreds of thousands of writes per second) — it's a problem about correctness. The student should now converge the scope and write down the assumptions.

Student:

> Let me pin down the scope: I'll build checkout application, approval, generating the repayment plan, scheduled auto-charging, and delinquency handling — those five things. The risk model itself and actual bank money movement are out of scope; the former assumes a risk service exists, the latter assumes a payment gateway exists. I predict the technical weight falls in two places: one is consistency (money and state must be strongly consistent, using relational database transactions, never an eventually-consistent store); the other is financial correctness (amounts always computed with Decimal precision, charges must be idempotent, local records must reconcile against the gateway). I'll put all my effort there going forward.

---

## 2. Build the Data Model (Quick Pass, But Amount and State Are the Core)

The general rule for mid-to-senior answers is to move quickly through the data model. But finance problems have an exception worth stating clearly: this problem's data model runs slightly heavier than something like the podcast problem, because here, state and amount fields are themselves the carrier of the system's difficulty — not metadata you can wave past. So the callouts need to be a bit more granular than in other problems, though trivial fields still don't get read out one by one.

Student:

> I'll move quickly through the data model, but finance problems are a bit special: the amount fields and status fields here are themselves the core, so I'll call those out in more detail, while regular fields like address or notes I won't read out. Four core entities: Loan (one installment loan), Installment (one loan split into periods), Payment (one charge attempt against a given installment), and User. The relationships: one user has multiple Loans, one Loan splits into multiple Installments, and one Installment may have multiple Payment attempts (since a charge attempt can fail and be retried).

They write the key fields of the core entities on the whiteboard, calling out why each one matters.

**Loan (one installment loan)**:

| Field | Type | Why it's worth calling out |
|------|------|--------------|
| id | int | Loan ID |
| user_id | int | Which user it belongs to |
| principal | Decimal | Principal, the total amount being split into installments — amounts are always Decimal |
| term_months | int | How many periods it's split into; the repayment plan is derived from this |
| status | str | The core of the state machine: pending / approved / active / paid / defaulted |

**Installment (each period)**:

| Field | Type | Why it's worth calling out |
|------|------|--------------|
| id | int | This period's ID |
| loan_id | int | Which loan it belongs to |
| amount | Decimal | Amount due this period, Decimal; principal is allocated per period, and remainders that don't divide evenly must be handled |
| due_date | date | Due date; both scheduled charging and delinquency detection watch this |
| status | str | The core of the state machine: due (not yet charged) / paid (paid) / overdue (delinquent) |

**Payment (one charge attempt)**:

| Field | Type | Why it's worth calling out |
|------|------|--------------|
| id | int | This charge attempt's ID |
| installment_id | int | Which period it's charging against |
| amount | Decimal | Amount of this charge, Decimal |
| idempotency_key | str | The idempotency key, the lifeline of a financial system — guarantees a retried charge on the same period still only charges once |
| status | str | The result of this charge: pending / succeeded / failed |

User is a standard user entity with no systemic difficulty, so it isn't expanded further. The ER diagram looks like this:

```mermaid
erDiagram
User ||--o{ Loan : "has many"
Loan ||--o{ Installment : "splits into"
Installment ||--o{ Payment : "has many charge attempts"

Loan {
int id
int user_id
Decimal principal
int term_months
string status
}
Installment {
int id
int loan_id
Decimal amount
date due_date
string status
}
Payment {
int id
int installment_id
Decimal amount
string idempotency_key
string status
}
```

Interviewer:

> You marked all the amount fields as Decimal — why not use float, or just store cents as an integer?

Student:

> float is absolutely out — it's binary floating point, where 0.1 plus 0.2 doesn't precisely equal 0.3, and in a financial system that kind of error accumulates into real money discrepancies. Not a single cent can be off. Storing "cents" as an integer is feasible — plenty of real systems do this — but it pushes the burden of mentally tracking decimal points onto every read and write, which is error-prone. Decimal is fixed-point decimal, can represent amounts precisely, and comes with explicit rounding control, so reads and writes stay intuitive. That's why I use Decimal across the board. "How do you round when it doesn't divide evenly" is a real problem in this system (say, splitting $100 into 3 installments), and Decimal lets me control that explicitly.

Interviewer:

> That idempotency_key on Payment — why does it need its own field? Can't the Payment's id prevent duplicates?

Student:

> No. The id only exists after we've successfully charged and written the Payment record — but the risk of a duplicate charge happens precisely in the window between "initiating the charge" and "confirming success," when there's no id yet. The idempotency_key is something we compute up front, before initiating the charge — a stable identifier for "this particular charge attempt on this particular period." No matter how many times the same charge attempt is retried, this key stays the same, and both the gateway and our local table use it to recognize "this is the same charge, don't charge it again." It's the lifeline that prevents duplicate charges in this whole system — I'll expand on it in sections 6 and 7.

This exchange has already touched on the two most core systemic decisions in this problem: amounts use Decimal, charges use idempotency keys. The student stops there and saves the deep dive for later. That's the point of "calling out key fields" — the fields are doors leading to the system's real difficulties.

---

## 3. Grow the API from the Model (Only List the Core Endpoints)

The endpoints are also covered only for the core ones, with everything else classified as standard CRUD. Watch how the student first states what will and won't be covered in detail, then defines only the load-bearing low-level primitives.

Student:

> I'll only cover the core endpoints. The three low-level operations that best represent this problem's character are: changing a Loan's status, changing an Installment's status, and "initiating a charge against a period, idempotently." Everything else — creating users, querying loans, listing repayment plans — is standard CRUD, and I won't expand on it. First let me define the shared enums and models.

```python
from decimal import Decimal
from datetime import date
from enum import Enum
from pydantic import BaseModel

class LoanStatus(str, Enum):
PENDING = "pending"        # Applied, awaiting approval
APPROVED = "approved"      # Approved, awaiting repayment plan generation and disbursement
ACTIVE = "active"          # Repayment plan generated, currently paying down periods
PAID = "paid"              # All periods paid off
DEFAULTED = "defaulted"    # Severely delinquent, bad debt

class InstallmentStatus(str, Enum):
DUE = "due"                # Not yet charged
PAID = "paid"              # Paid
OVERDUE = "overdue"        # Delinquent, unpaid

class PaymentStatus(str, Enum):
PENDING = "pending"        # Initiated, awaiting gateway result
SUCCEEDED = "succeeded"    # Charge succeeded
FAILED = "failed"          # Charge failed
```

Low-level primitive one: state transitions must block illegal transitions, and status must never be edited directly.

```python
class TransitionResult(BaseModel):
ok: bool
from_status: str
to_status: str
reason: str | None = None      # Explains why an illegal transition was blocked

def transition_loan_status(loan_id: int, to_status: LoanStatus) -> TransitionResult:
# step 1: within a transaction, read this Loan's current status (with a row lock, to prevent concurrency issues)
# step 2: check the predefined table of legal transitions to see if from -> to is allowed
# (e.g. paid cannot go back to active, defaulted cannot go directly to paid)
# step 3: if illegal, return ok=False with a reason, and never write to the database
# step 4: if legal, update the status, commit the transaction, and return ok=True
...

def transition_installment_status(installment_id: int, to_status: InstallmentStatus) -> TransitionResult:
# step 1: same as above, read the current status with a row lock
# step 2: check the Installment's legal transition table (due -> paid, due -> overdue, overdue -> paid)
# step 3: block illegal transitions and return a reason
# step 4: if legal, update and commit
...
```

Low-level primitive two: initiate a charge against a period, idempotently — this is the single most important function in the whole system.

```python
class ChargeRequest(BaseModel):
installment_id: int
amount: Decimal                # Amount due this period, Decimal
idempotency_key: str           # A key stable for "this particular charge attempt against this period"

class ChargeResult(BaseModel):
status: PaymentStatus
payment_id: int
deduplicated: bool             # Whether this hit the idempotency check and returned an existing result

def charge_installment(req: ChargeRequest) -> ChargeResult:
# step 1: first look up the local Payment table by idempotency_key
#         if it already exists, return its existing result directly, deduplicated=True, never initiate a second charge
# step 2: if it doesn't exist, insert a Payment row within a local transaction (status=pending, with idempotency_key) and commit;
#         only call the gateway after committing — never nest an outbound network call inside an uncommitted database transaction
#         a unique constraint on idempotency_key backstops this: under concurrency only one insert can succeed
# step 3: call the external payment gateway to initiate the charge, using the same idempotency_key
#         the gateway also deduplicates on this key, so even if we retry, the gateway only actually moves money once
# step 4: once the gateway result comes back, update this Payment's status to succeeded or failed
# step 5: return the result; note this function only handles "charging this one item" — it's not responsible for updating Installment status (that's the business layer's job)
...
```

Interviewer:

> In this charge_installment, step 1 already checks by key once — why does step 2 need a unique constraint as a backstop too? Isn't that redundant?

Student:

> No, this is exactly what's needed under concurrency. There's a gap between step 1's "check if it exists" and step 2's "insert if it doesn't" — two concurrent retries might both check and both see "doesn't exist," then both try to insert. Step 1 alone can't block that race. What actually seals it shut is the database's unique constraint on idempotency_key: of two concurrent inserts, only one can succeed, and the other hits the constraint violation, which we catch, then fall back to reading the existing record and returning its result. So "check first is the fast path, the unique constraint is the correctness backstop" — you need both together for it to be airtight. This is the same idea as using "conditional update, check rows affected" when contending for a shared resource.

What the student pinpointed here — "check first, then backstop with a unique constraint" — is the core detail of implementing idempotency in practice. They didn't stop at the slogan "just use an idempotency key," but explained clearly where the concurrency gap is and what seals it shut.

---

## 4. Chain Together the Core Flows (Business-Level Actions)

There are only three business actions: apply for installments and get approved, generate the repayment plan, and charge a period that's come due. They all string together the low-level functions from section 3 in sequence, with the comments highlighting which steps must be in the same transaction.

Student:

> Let's look at the main flow first, from application to disbursement. It needs to chain together "create the loan, get the risk result, transition through approval status, generate the repayment plan."

```python
class ApplyLoanRequest(BaseModel):
user_id: int
principal: Decimal
term_months: int

class ApplyLoanResult(BaseModel):
loan_id: int
approved: bool
installments: list["InstallmentView"] = []

class InstallmentView(BaseModel):
installment_id: int
amount: Decimal
due_date: date

def apply_and_approve_loan(req: ApplyLoanRequest) -> ApplyLoanResult:
# step 1: create a Loan, status=pending
# step 2: call the external risk service, get an approve/decline result
# step 3: if declined, transition_loan_status to some terminal state (or mark it directly), return approved=False
# step 4: if approved, transition_loan_status to approved
# step 5: call generate_repayment_plan to generate each period's Installment
# step 6: once generation succeeds, transition_loan_status to active (the loan officially starts being paid down per period)
#         note: step 5 and step 6 must be in the same transaction,
#         otherwise you could end up with "repayment plan generated but Loan not activated" or the reverse half-finished state
...
```

Generating the repayment plan is a focal point for this problem's financial correctness — worth looking at on its own.

```python
class RepaymentPlanRequest(BaseModel):
loan_id: int
principal: Decimal
term_months: int
first_due_date: date

def generate_repayment_plan(req: RepaymentPlanRequest) -> list[InstallmentView]:
# step 1: divide principal evenly by term_months, using Decimal division
# step 2: when it doesn't divide evenly, quantize each period to the cent (two decimal places) using an explicit rounding rule (e.g. round half up to the cent)
# step 3: critical: fold the remainder from quantization (the difference between the sum of all periods and the principal) into the last period,
#         guaranteeing that all periods sum exactly to principal, not a penny more or less
# step 4: compute each period's due_date (first period is first_due_date, subsequent periods roll forward month by month)
# step 5: bulk-insert all Installments within a single transaction, status=due
# step 6: return the view for each period
...
```

Interviewer:

> That "fold the remainder into the last period" in step 3 — can you give a concrete example?

Student:

> Say the principal is $100 split into 3 periods. 100 divided by 3 is 33.333..., quantized to the cent that's 33.33 per period, and the three periods sum to 99.99 — one cent short of the principal. If we just left it that way, once the user finishes all three periods we'd be one cent short on our books, and over time that compounds into a reconciliation hole. So I fold that one cent into the last period: the first two periods are 33.33 each, the last period is 33.34, summing to exactly 100.00. Which period absorbs the remainder is a policy choice (folding into the last period or the first both work), but the ironclad rule is "the sum across all periods must exactly equal the principal" — that invariant must never be broken.

Interviewer:

> What about interest? You haven't factored that in here.

Student:

> Installments can be interest-free (many BNPL products are marketed as no-interest), or they can carry interest. With interest, this step isn't simply splitting the principal evenly — instead you compute each period's principal-plus-interest amount using some interest rate formula (e.g. equal principal and interest), but the skeleton stays the same: still computed precisely with Decimal, still handling rounding for amounts that don't divide evenly, still preserving the invariant that "the sum of all periods equals the total amount due." I'm walking through the flow with the interest-free case first — interest is a matter of swapping in a different algorithm for steps 1 and 2 within this skeleton, without changing the system's structure.

Finally there's the auto-charge business action, which chains the idempotent charge together with the state transition.

```python
class PayInstallmentRequest(BaseModel):
installment_id: int

class PayInstallmentResult(BaseModel):
installment_id: int
paid: bool
message: str | None = None

def pay_installment(req: PayInstallmentRequest) -> PayInstallmentResult:
# step 1: read this Installment; if it's already paid, return immediately (idempotent, prevents duplicate processing)
# step 2: compute the idempotency_key using a stable rule (e.g. installment_id + period number + scheduled charge date)
#         critical: every retry of this same period's charge must compute the same key
# step 3: call charge_installment with this key to initiate the charge
# step 4: if the charge succeeds, transition_installment_status to paid
#         note: the charge in step 3 and the status update in step 4 must be aligned within the same transactional semantics,
#         guaranteeing "if money was charged, status must follow; if status changed, money must have been charged" — the two must never drift apart
# step 5: if all of this Loan's Installments are now paid, transition_loan_status to paid
# step 6: if the charge fails, don't change status; return paid=False, and hand off to the delinquency flow for subsequent handling
...
```

These three business functions embody this problem's division of labor: the low level handles "how to change one piece of money and state, idempotently"; the business level handles "how many steps make up one action, which steps share a transaction, how state follows money." The real weight isn't in the function code itself, but in the handful of systemic questions that must be thought through underneath it: how idempotency is guaranteed, how strict the state machine is, how charging and bookkeeping stay strongly consistent, and how reconciliation with the gateway works. Now, on to the main event.

---

## 5. Attach the Requirements

At this point, the interviewer will steer the conversation toward "how good does this system need to be." This section's dialogue walks through the requirements (especially non-functional ones) one by one, and ties each back to the implementation covered earlier. A finance problem's requirements are almost entirely about "correctness" — a very different face from a podcast-style problem's "can it handle the scale."

Interviewer:

> I understand the functionality now. At the non-functional level, what do you think this system cares about most?

Student:

> Let me count them off — mainly five, and almost all about correctness: one, money and state must be strongly consistent, never half-finished; two, charges must be idempotent, retries only charge once; three, the state machine must be strict, illegal transitions must be blocked; four, local records must reconcile against the payment gateway, and any discrepancy must be resolvable; five, amounts must be precise — computed with Decimal, rounding controlled, and the sum of all periods equals the principal.

Interviewer:

> Let's start with the first one, strong consistency. Where is "money and state drifting apart" most likely to happen, and what backstops it?

Student:

> The place most prone to drift is the auto-charge step: the charge succeeds but locally the Installment isn't marked paid, or it's marked paid but the money actually wasn't charged. Two things backstop this: one, pay_installment's step 4 aligns the charge result and the status update within the same transactional semantics; two, all money and state live in a relational database that supports transactions, never an eventually-consistent store. I'll leave one thread hanging here for the deep-dive section: charging requires calling an external gateway, and the gateway call can't naturally sit inside the same database transaction as the local one — how do we guarantee consistency across that boundary? I'll expand on that in section 7 — I won't claim it's fully solved here.

The student is upholding a discipline that's part of the standard here: don't claim an unsolved problem is solved. The truly hard bone — cross-system consistency — is explicitly deferred to the deep-dive section, not glossed over as already handled in the requirements section.

Interviewer:

> The second one, idempotency — what guarantees it?

Student:

> It's the idempotency_key running through everything end to end: pay_installment's step 2 computes the key with a stable rule, charge_installment's step 1 checks first and step 2 backstops with a unique constraint, and the gateway side also recognizes this key for deduplication. All three places agree on the same key, so no matter how many times a charge on the same period is retried, money is only actually moved once.

Interviewer:

> Third one, a strict state machine — how is that guaranteed?

Student:

> It's guaranteed by the two low-level functions transition_loan_status and transition_installment_status: every status change must go through them, they check the predefined table of legal transitions, and illegal transitions (like paid going back to active, or defaulted jumping straight to paid) get blocked on the spot, never written to the database. Nowhere in the business layer is it allowed to write the status field directly.

Interviewer:

> Fourth one, reconciliation — what does that rely on?

Student:

> A scheduled reconciliation job: it periodically pulls the gateway's charge ledger and compares it record by record against our local Payment table, finding discrepancies (say, the gateway shows a successful charge but locally it's still pending), and resolves them according to a predefined authority rule. Which side is the authority is a critical question — I'll save that for the technology selection and deep-dive sections.

Interviewer:

> Fifth, precise amounts — you covered that earlier?

Student:

> Right, that's already handled in generate_repayment_plan: computed with Decimal, rounded to the cent, with the remainder folded into the last period to guarantee the sum of all periods equals the principal. That one was already backstopped in section 4.

Notice — this entire section barely mentions "can it handle the scale." It's all about "could this be miscalculated, could things drift apart, could something get double-charged." This is precisely the dividing line between a finance problem and a storage/networking problem: the latter's requirements are about "can it handle the volume," the former's are about "the books can't be off by even a penny."

---

## 6. Pick Building Blocks for Each Requirement

In real interviews, this technology-selection step is almost entirely the interviewer pressing on each component one by one, asking "what would you pick, why, why not something else." Let's follow that pattern.

Interviewer:

> Let's start with primary storage. Where do money and state live?

Student:

> A relational database, like PostgreSQL. There's one reason, and it's an absolute one: it gives me strongly-consistent ACID transactions. This problem's money and state must be changed together within a transaction — all-or-nothing — and it also needs row locks to prevent concurrency issues. That's exactly what relational databases are built to do.

Interviewer:

> Why never use an eventually-consistent NoSQL store? This problem's scale isn't small either.

Student:

> Because money doesn't tolerate eventual consistency. Eventual consistency means two replicas will briefly show different values before converging later — that's completely fine for something like social media counters or playback progress, where a bit of loss or lag doesn't matter. But on a financial ledger, a window where "the user briefly appears to still owe money when they've actually already paid it off" is unacceptable — it could lead to duplicate charges or wrongful collections. And the scale here (even with a lot of installment loans, it's nowhere near hundreds of thousands of writes per second) is something a relational database can easily handle — there's no need to sacrifice consistency for a manufactured requirement. So I'm explicitly not using NoSQL here — pairing a small-scale problem with a strongly-consistent database. That's judgment, not conservatism.

Interviewer:

> How do you implement idempotency?

Student:

> An idempotency key table, or equivalently, a unique constraint on the idempotency_key column of the Payment table. Before initiating a charge, check by key first — if it hits, return the existing result; if not, rely on the unique constraint to guarantee only one row gets inserted under concurrency. Why not use something else, like Redis setnx for idempotency? Redis can work as a dedup lock, but it isn't in the same transaction as our primary database — the lock and the bookkeeping could drift apart. Keeping the idempotency key and the Payment record in the same relational database, in the same transaction, makes deduplication and bookkeeping naturally atomic — it's the least worry and the most reliable. So I keep idempotency inside the primary database, not bolted on externally.

Interviewer:

> What do you use for scheduled charging and delinquency detection?

Student:

> A scheduler plus a batch job. Every day, scan for "Installments due to be charged" and initiate charges; scan for "past due date and still unpaid" and mark them overdue. The key is going through an index on due_date to only touch that small target slice of data, never a full table scan. This is the same idea as the periodic task in article 10: lock onto the target via an index, don't scan the whole table. Why not use real-time triggers (like a delay queue firing at the due time)? A delay queue could work too, but installment charging happens on a day-level cadence, the volume is predictable, and there's no requirement for "exact to the second" timing. A daily batch job is simpler, easier to reconcile, and easy to rerun on failure — there's no need to add the complexity of a delay queue.

Interviewer:

> What about notifications, like charge success or delinquency reminders?

Student:

> Notifications go out asynchronously through a message queue. Once a charge is confirmed successful in the primary database, a notification event gets dropped onto the queue, and consumers handle sending SMS, email, and push at their own pace, retrying on failure, without blocking the main flow. But I want to stress a boundary: async is only used for side paths like notifications where "a bit of delay doesn't matter." Charging and bookkeeping themselves must never be handled asynchronously in a sloppy way — they must be synchronous and strongly consistent. Separating "charge and record" from "send notification" with a queue lets the former stay strict and the latter gain elasticity — each gets what it needs.

Interviewer:

> What do you use for reconciliation?

Student:

> The same scheduled batch job, plus a reconciliation interface with the gateway. Periodically pull the gateway's ledger, compare it record by record against local data, and resolve discrepancies according to an authority rule. Here I need to pin down one thing: who is the authority. The money is actually moved by the gateway, so whether a charge actually happened is determined by the gateway's ledger — local records fall in line with the gateway. This is the same ironclad rule as article 8's "for eventual consistency, first pin down who the authority is" — just that here the authority is an external gateway.

After going through the full round, the technology-selection skeleton is complete. What's worth reflecting on in this section is that the reasoning behind each "why not this" is different: NoSQL is out because money can't tolerate eventual consistency; Redis for idempotency is out because it needs to share a transaction with the bookkeeping; delay queues are out because day-level batch processing reconciles better; async is reserved only for notifications. Technology selection isn't reciting a list of components — it's clearly working through the trade-offs specific to this problem's "correctness pressure," one at a time.

---

## 7. Draw the Architecture, Mark the Deep-Dive Points

With the first six steps covered, the architecture diagram almost draws itself. The student sketches it on the whiteboard, and the interviewer follows up with deep-dive questions along the diagram — this section's weight is entirely in those follow-ups.

Student:

> Let me draw the architecture. It has one main chain (application through disbursement) and one recurring chain (scheduled charging, reconciliation, delinquency), with a strongly-consistent relational database as the core store.

```mermaid
flowchart TB
User[User selects installments at checkout] --> App[Installment service]
App -->| Apply| Risk[Risk service: approve or decline]
Risk --> App
App -->| Once approved, same transaction:<br/> generate repayment plan, activate loan| DB[(Relational DB: Loan/Installment/<br/>Payment/idempotency keys<br/> strongly consistent transactions)]

Scheduler[Scheduler] -->| Scan due periods daily| Charge[Charging batch job]
Charge -->| With idempotency_key| DB
Charge -->| Initiate charge with same key| Gateway[External payment gateway: moves the actual money]
Gateway -->| Charge result| Charge

Scheduler -->| Scan for delinquency daily| Overdue[Delinquency batch job]
Overdue --> DB

Recon[Reconciliation batch job] -->| Pull ledger| Gateway
Recon -->| Resolve with gateway as authority| DB

DB -->| Charge success event| MQ[Notification queue]
MQ --> Notify[Notification service: SMS/email/push]
```

Student:

> Walking through the main chain: the user selects installments at checkout, the request goes to the installment service, which creates a Loan (pending) and calls the risk service for a result; if approved, it generates each period's Installment within the same transaction and activates the Loan to active — this transaction boundary is critical, guaranteeing there's never a half-finished state where "the plan was generated but the loan wasn't activated." The recurring chain works like this: a scheduler kicks off the charging batch job daily, scans today's due periods via the due_date index, computes a stable idempotency_key for each period, and using that key both writes the local Payment and calls the gateway to initiate the charge, with the gateway also deduplicating on this key; once a charge succeeds, the Installment is marked paid, and once all periods are paid off, the Loan is marked paid. At the same time, a separate delinquency batch job scans for past-due unpaid periods and marks them overdue. A reconciliation batch job periodically pulls the gateway's ledger, compares it against local records, and resolves discrepancies with the gateway as the authority. Notifications flow from the primary database's success events, going out asynchronously through the queue without blocking the charging process.

The key to this architecture holding up is tightly enclosing the "must be strongly consistent core" (money and state, charging and bookkeeping) within the relational database's transactions, while offloading the "can be relaxed" side path (notifications) to an asynchronous queue. Next, the interviewer picks a few spots to dig into — these are the deep-dive points.

Interviewer:

> First deep dive. Charging requires calling an external gateway, but the gateway call can't be in the same transaction as your local database. What if "the gateway side successfully charged, but your process crashed before your local transaction committed" — the local record never got written. What then?

Student:

> This is the hardest bone in this problem — cross-system consistency. The core technique is idempotency plus safe retries — never rely on "praying both sides succeed together." Specifically: I first write a Payment row within a local transaction (status=pending, with idempotency_key), and only call the gateway after committing. If the process crashes before or after calling the gateway, on rerun this period is still pending, and I call the gateway again with the same idempotency_key. The gateway recognizes this key, sees this charge has already been processed, and returns the previous result directly — it won't actually charge a second time. So a safe retry is feasible: because of idempotency, the worst case of a retry is "just re-confirming the result," never a duplicate charge. Once the definitive result comes back from the gateway, the local Payment gets updated from pending to succeeded or failed. The key is these three beats — "record as pending first, call with an idempotency key, converge the result through retries" — which collapse the uncertainty across the boundary.

Interviewer:

> Second deep dive. A concurrency scenario: scheduled jobs overlap, or a manual charge and a scheduled charge collide, and the same period gets charged by two processes at once — how do you prevent a double charge?

Student:

> Two lines of defense. The first is the stability of the idempotency_key plus a database unique constraint: two concurrent processes computing the key for the same period get the same key, both race to insert into the Payment table, the unique constraint guarantees only one insert succeeds, the other hits the constraint violation and falls back to reading the existing result — so there's only ever one real charge. The second is a row lock on the Installment: when processing a given period, lock it first; another process that can't get the lock just waits, and once it does get the lock, it sees the period is already paid and skips it. With both defenses stacked, double-charging gets sealed shut even under concurrency.

Interviewer:

> Third deep dive. During reconciliation, you find the gateway says a charge succeeded, but locally it's failed — which do you trust? And the reverse?

Student:

> The gateway is always the authority, because the money is actually moved by the gateway — its ledger is the fact of "did the money actually move." If the gateway says success and locally it's failed, that means we failed to record the result properly, and we correct the local record to succeeded, marking the corresponding Installment paid. Conversely, if the gateway has no record of this charge but locally it's succeeded, that's a local recording error, and it needs to be reversed. Pinning down "the gateway is the authority" is what keeps the direction of resolution from going wrong — if both sides were treated as equal, you'd be stuck the moment there's a conflict. This is the same ironclad rule from article 8, applied to a financial context.

Interviewer:

> Fourth deep dive. Delinquency rules and state transitions — if a period isn't charged successfully, what happens next, and when does the whole loan become bad debt?

Student:

> Delinquency is a graduated progression of states, not an all-at-once jump. If a period comes due and isn't charged successfully, first mark that Installment overdue (from due), trigger a collections notification, and schedule a retry according to policy. If it's paid within the grace period, overdue reverts to paid and the loan continues as active. If multiple consecutive periods are delinquent, past some threshold, the entire Loan progresses from active to defaulted (bad debt). Every step here goes through the transition_ functions, allowing only legal transitions — for example, defaulted is a fairly terminal state and can't casually revert back to active. Decimal precision gets one more backstop here too: delinquency can involve late-fee calculations, still computed with Decimal, rounding controlled, no floating-point error introduced.

Pulling these four deep-dive points together, each covers a different dimension of correctness: cross-system consistency covers "charging and bookkeeping don't drift apart," concurrency prevention covers "the same period doesn't get double-charged," reconciliation authority covers "which direction discrepancies resolve," and the delinquency state machine covers "strict state transitions." You don't need to cover every one of these exhaustively in an interview, but proactively raising them and thoroughly explaining one or two is the signal that "I know how deep the water runs in financial systems."

---

## 8. Summary

This is the first problem in the mid-to-senior track that truly bets its weight on consistency and finance. Looking back, its data model, while slightly heavier than the podcast problem's (because amount and state are themselves the core), still only calls out four entities and a dozen or so key fields; the API also has only three low-level primitives plus three business actions. The real weight rests entirely on a handful of correctness questions: how money and state stay strongly consistent within a single transaction, how a charge uses an idempotency key to guarantee retries only charge once, how the state machine strictly blocks illegal transitions, how local records reconcile against an external gateway, and how Decimal computes amounts precisely down to the penny. And nearly all of this got worked out through the interviewer probing and the candidate answering, one exchange at a time.

Also notice that the seven-step framework from article 5 wasn't shortened by a single step here — clarify, model, API, flow, requirements, building blocks, architecture — it all got walked through, just with the effort reallocated: modeling gets a light touch (a finance problem runs slightly heavier but is still thin), while requirements, building blocks, and architecture land hard, especially hammering repeatedly on "how does money stay strongly consistent between local records and the gateway." This problem also reuses moves from earlier articles: don't check-then-update when contending for a shared resource — rely on the database's atomic guarantees as the backstop (article 7 used conditional updates checking rows affected, this article uses a unique constraint on an idempotency key); periodic tasks should go through an index, not a full table scan (article 10); for eventual consistency, first pin down who the authority is (article 8) — just all converged under this harder constraint of "the money can't be off by a single penny."

The next article is the finale of the mid-to-senior track, switching to a different problem: a real-time sports score push system (think of watching a game on your phone, with the score ticking up almost with zero delay). The weight will shift entirely from "consistency and finance" to "networking and scale": millions of people watching the same game at once, a goal that needs to be pushed to everyone in an instant — you'll see system design pivot from "the books can't be wrong" to a completely different extreme: "there are a lot of people, it needs to be fast, it needs to be real-time."
