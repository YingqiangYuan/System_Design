# Case Study 4, Splitting Expenses With Friends: A New Problem Back at the Easy Tier

> The first three pieces of the practice series followed the package-locker storyline, escalating all the way to platform scale. Starting with this piece, we switch to a brand-new problem, and the difficulty drops back to the easy tier — so you can see the same framework, the same two-layer function style, work just as well on a completely different problem. This piece's prompt is "design an app for splitting expenses among friends" — the Splitwise/Venmo feature where "I'll cover this one, we'll settle up later." It has almost no concurrency or scale pressure; the whole weight of it sits in data modeling and a bit of settlement algorithm. A nice breather, and a good demonstration of how general the framework really is.

---

## 1. Clarify and scope

New problem, same first move: clarify the vague parts and pin down scope. This time the prompt is "design an expense-splitting app for friends."

Interviewer:

> New problem: "design an expense-splitting app for friends." Same rule as always — clarify first. Go ahead and ask.

Student:

> Who are the roles? I'd guess users, plus a group of people splitting expenses together.

Interviewer:

> Right, users plus groups. A trip, a shared apartment — that's a Group, with some number of members.

Student:

> Do we actually move money around, or just keep the books and calculate who owes whom?

Interviewer:

> Just bookkeeping, just calculation — no real transfers or payments involved. Figuring out "who owes whom how much" is enough; actually sending money is something the user does themselves on Venmo.

Student:

> What about splitting method? Even split, or can it be by ratio, by shares?

Interviewer:

> This version supports "however much each person owes" being specified by whoever logs the expense — an even split is just one special case (everyone equal). Ratios, shares, that kind of flexibility can wait as a deep-dive point. No multi-currency either — everything's one currency.

Student:

> Let me pin down the scope then: users, groups, logging an expense with each person's share specified, checking who owes whom at any time, and getting the simplest way to settle up. No real payments, no multi-currency.

Interviewer:

> Clean. One more boundary: group membership — joining and leaving — is out of scope this version. Assume group membership is already set up; we're only doing bookkeeping and settlement.

Scope is locked. The technical substance of this problem isn't in the architecture — it's in two things: modeling "who paid, who owes what" correctly, and simplifying a tangle of scattered debts down to the fewest possible transfers. Everything that follows revolves around those two things.

---

## 2. Build the data model

With scope pinned down, on to modeling. Start by pulling nouns out of the prompt and figuring out their relationships.

Student:

> The nouns are user, group, expense. A group has multiple members, and a member can belong to multiple groups — User and Group are many-to-many, so we need a join entity. An expense belongs to one group and has one payer.

Interviewer:

> How does an expense record "who owes how much"?

Student:

> An expense splits into multiple share records, each one being "this person owes this much on this expense." Expense to Split is one-to-many.

Draw this set of relationships as an ER diagram — five entities, with GroupMember and Split as join entities.

```mermaid
erDiagram
GROUP ||--o{ GROUP_MEMBER : "contains"
USER ||--o{ GROUP_MEMBER : "joins"
GROUP ||--o{ EXPENSE : "incurs"
USER ||--o{ EXPENSE : "pays"
EXPENSE ||--o{ SPLIT : "splits into"
USER ||--o{ SPLIT : "owes"
```

Every field on every entity gets a one-line meaning — nothing left vague.

**User**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique user ID |
| name | str | Display name |

**Group**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique group ID |
| name | str | Group name, e.g. "Tokyo Trip" |

**GroupMember (membership)**

| Field | Type | Meaning |
|------|------|------|
| group_id | int | Which group |
| user_id | int | Which user |

**Expense**

| Field | Type | Meaning |
|------|------|------|
| id | int | Unique expense ID |
| group_id | int | Which group it belongs to |
| payer_id | int | Who fronted the money |
| amount | Decimal | Total expense amount |
| description | str | What it was for, e.g. "dinner" |
| created_at | datetime | When it was logged |

**Split**

| Field | Type | Meaning |
|------|------|------|
| expense_id | int | Which expense this belongs to |
| user_id | int | Who owes this share |
| share_amount | Decimal | How much this person owes on this expense |

There's a domain-wide rule worth calling out here: money always uses `Decimal`, never float. Being off by a penny is unacceptable when it comes to money — float's binary fractions introduce error, and this is a hard rule for any bookkeeping system. Every amount field and calculation from here on follows it.

---

## 3. Grow the API from the model (low-level atomic operations)

With the model in place, next we grow the actions on it into an interface. This bottom layer is just a handful of atomic reads and writes on these entities, each doing exactly one thing, with no business orchestration. First, define the shared structures once for reuse.

```python
from datetime import datetime
from decimal import Decimal
from pydantic import BaseModel

class Expense(BaseModel):
id: int
group_id: int
payer_id: int
amount: Decimal
description: str
created_at: datetime

class Split(BaseModel):
expense_id: int
user_id: int
share_amount: Decimal
```

Two write operations: create an expense, and add a share to an expense.

```python
class CreateExpenseRequest(BaseModel):
group_id: int
payer_id: int
amount: Decimal
description: str

def create_expense(req: CreateExpenseRequest) -> Expense:
# step 1: create a new Expense, created_at set to now
# step 2: return the new expense
...

def add_split(expense_id: int, user_id: int, share_amount: Decimal) -> Split:
# step 1: add a new split record for a given expense
# step 2: return the split
...
```

Two read operations: list a group's expenses, and list an expense's splits.

```python
def list_group_expenses(group_id: int) -> list[Expense]:
# step 1: return all expenses for this group
...

def list_expense_splits(expense_id: int) -> list[Split]:
# step 1: return all splits for a given expense
...
```

---

## 4. Wire up the core flows (business-level actions)

With the low-level layer ready, the business layer orchestrates them in business order. This version has three business actions: log an expense, view balances, and get a settlement suggestion. Logging is a composition of the low-level operations; the other two are pure computation.

Start with logging an expense — it chains validation, creating the expense, and creating the splits.

```python
class ShareItem(BaseModel):
user_id: int
share_amount: Decimal

class AddExpenseRequest(BaseModel):
group_id: int
payer_id: int
amount: Decimal
description: str
shares: list[ShareItem]          # how much each person owes

class AddExpenseResult(BaseModel):
success: bool
expense_id: int | None = None
message: str | None = None

def add_expense(req: AddExpenseRequest) -> AddExpenseResult:
# step 1: validate that the sum of all shares' share_amount equals amount; reject if not
# (payer and each user are assumed to already be group members; membership validation
# is out of scope this version, see section 1)
# step 2: create_expense to create this expense
# step 3: call add_split for each ShareItem
#         steps 2 and 3 run in the same transaction, so we never end up with an expense
#         but missing splits
# step 4: return expense_id
...
```

Viewing balances is the first key point of this problem. Each person's net balance equals what they fronted, minus what they owe in shares.

```python
class UserBalance(BaseModel):
user_id: int
net: Decimal                     # positive means others owe them, negative means they owe others

def compute_balances(group_id: int) -> list[UserBalance]:
# step 1: list_group_expenses pulls all expenses for the group
# step 2: for each expense, add amount to the payer's net balance
# step 3: for each expense, call list_expense_splits to get its splits,
#         and for each split, subtract share_amount from that user's net balance
# step 4: aggregate and return each person's net balance; the sum across everyone must always be 0
...
```

Getting a settlement suggestion is the second key point of this problem, and the only algorithm here. A group of people might owe each other back and forth in a tangle; paying it off literally would generate a pile of small scattered transfers. We simplify that down to the fewest possible transfers.

```python
class Transfer(BaseModel):
from_user: int                   # who pays
to_user: int                     # who receives
amount: Decimal

def suggest_settlement(group_id: int) -> list[Transfer]:
# step 1: compute_balances to get everyone's net balance
# step 2: split into two piles: debtors (negative net) and creditors (positive net)
# step 3: greedily pair them up: have whoever owes the most pay whoever is owed the most,
#         with the amount being the smaller of the two absolute values; offset and update both balances
# step 4: repeat step 3 until everyone's net balance is zero
# step 5: return this set of transfers, with the count already squeezed down to a minimum
...
```

Student:

> I notice neither of these two functions touches any "write" — they're all read-then-compute. The only thing that actually mutates data is `add_expense`.

Interviewer:

> Right, that's the shape of this problem — "light on writes, a bit heavier on computation." Balances and settlement are both pure computation, not persisted, computed fresh each time.

This observation matters — it determines the direction of the tech choices later: since there's only one write path and everything else is instant computation, there's no need for the architecture to pay complexity for "precomputing" or "async."

---

## 5. Hook up the requirements

With the code written, let's go back and hang every requirement onto the implementation, to prove the design really holds up. Functional requirements first.

Interviewer:

> There are only three functional requirements: log expenses, view balances, settlement suggestions. Where does each land?

Student:

> A clean match: logging is `add_expense`, viewing balances is `compute_balances`, settlement suggestion is `suggest_settlement`. Three business functions, three requirements, no more, no less.

Interviewer:

> On the non-functional side, let's start with correctness. If the math is wrong, the whole app is useless. What guarantees it doesn't get the math wrong?

Student:

> Two lines of defense. One, `add_expense`'s step 1 requires the sum of shares to equal the total amount, blocking "a book that doesn't balance from the start" at the source. Two, amounts use `Decimal` throughout, ruling out floating-point error.

These two defenses together also come with a free self-check tool. With them in place, the identity "everyone's net balance sums to zero" in `compute_balances` is guaranteed to hold. That's not just a mathematical coincidence — it's your best assertion for verifying correctness: sum up everyone's net balance after computing it, and if it's not zero, there's a bug somewhere.

Interviewer:

> What about consistency? Could an expense and its splits ever end up only half written?

Student:

> No. `add_expense`'s step 3 puts creating the expense and creating the splits in one transaction — either it all goes in, or none of it does.

Interviewer:

> How much do scale and concurrency matter here?

Student:

> Barely at all in this problem. A group has a handful of people, maybe dozens to a hundred expenses, and only a few writes a day. Computing balances live is no strain at all. So this version adds no cache, doesn't precompute balances, doesn't shard — computing live is both the simplest and the least error-prone option.

Interviewer:

> So what's the one possible point of concurrency, and does it need special handling?

Student:

> Two people logging expenses in the same group at the same time. But each expense is an independent insert, they don't conflict with each other — a normal transaction is enough, no extra locking needed.

Every requirement is accounted for, and none of the deliberately deferred deep-dive questions (extending splitting rules, who eats rounding errors, etc.) got quietly claimed as solved — consistent with what section 7 will say.

---

## 6. Pick a building block for each requirement

With requirements accounted for, pick a component for each. This problem's tech choices are half about "what to pick," and half about "having the confidence to pick nothing."

Interviewer:

> What's your primary store?

Student:

> A relational database, PostgreSQL or RDS. The data is naturally regular, multi-table relationships (groups, members, expenses, splits), and `add_expense` needs the expense and its splits to go in or out together in a transaction — relational databases are naturally good at both.

Interviewer:

> Some people would want to bundle an expense with its splits into a single document and use MongoDB. Why not do that?

Student:

> Bundling it into a document makes reading a single expense convenient, but computing balances requires aggregating across every expense in the whole group — the document model would actually have to unpack every document to accumulate totals, which is clunkier than one aggregate query in a relational database. And this problem has no unstructured or massive-scale data to play to a document store's strengths anyway.

Interviewer:

> What about a key-value store, like Redis as the primary store?

Student:

> Also no. Computing balances is a classic multi-dimensional aggregation, and a key-value store only supports single-key lookups — it can't do this kind of aggregation.

Interviewer:

> Does the settlement algorithm need a dedicated compute component or search engine?

Student:

> No extra building block needed at all. `suggest_settlement` is a pure in-memory computation — the input is a few dozen people's net balances, run a greedy algorithm and out comes the result. No search engine, no dedicated compute service required.

There's a judgment call here worth calling out that's easy to overlook: recognizing "this doesn't need a component, a few lines of code is enough" is itself a tech decision — don't force one in just to make the architecture look substantial. Following that same logic, skip everything else too: no cache (live computation is fast enough), no message queue (no async actions), no scheduled jobs (nothing periodic). This problem is one service plus one database.

---

## 7. Draw the architecture, mark the deep-dive points

With the tech choices settled, assemble the full architecture.

Student:

> This might be the simplest architecture in the whole practice series.

```mermaid
flowchart LR
App[Expense-splitting app] --> Svc[Splitting service]
Svc --> DB[(Relational DB<br/>Group / Member / Expense / Split)]
```

One client, one service, one database, no fourth block. The **splitting service** carries the three business functions from section 4: `add_expense` does one transactional write, `compute_balances` and `suggest_settlement` are pure reads plus in-memory computation. The **relational database** holds all the facts across four tables and is the single source of truth. There's no async, no cache, no external dependency anywhere in this chain, because section 5 already established this problem doesn't need any of them.

Interviewer:

> Walk me through the data flow of logging an expense. And checking balances?

Student:

> Logging an expense is short enough to say in one sentence: the app sends "who paid how much, how each person's share breaks down," the service validates that the shares sum correctly, inserts the expense and splits in one transaction, and returns success. Checking balances: the service reads all of that group's expenses and splits, accumulates them in memory into each person's net balance, then runs the greedy algorithm once more to produce the settlement suggestion.

The value of this problem lies precisely in its simplicity. It's a reminder that not every system design problem needs a screen full of components; when the requirements really are this small, having the confidence to hand in a one-service-one-database design shows better judgment than forcing a distributed system.

Interviewer:

> Last thing — flag a few deep-dive points where you know there's more depth to explore.

Student:

> Four of them. One, extending the splitting rules — by shares, by ratio, someone not participating in a given expense — how to accommodate that naturally in the Split model. Two, the minimum-transfers algorithm — is the greedy solution good enough, or should we pursue the theoretical optimum? Three, amount precision and rounding — when an even split doesn't divide evenly, who eats that last cent? Four, read consistency when the same group's ledger is being edited concurrently.

These four deep-dive points are all flagged in this piece, with the full treatment deferred — consistent with section 5's stance of "don't claim them as solved."

---

## 8. Wrap-up

Even with a completely new problem, the framework hasn't changed at all: still the same seven steps — clarify, model, grow the API, wire up flows, hook up requirements, pick components, draw the architecture — and still the same two layers of low-level atomic functions plus business orchestration. What changes is just the shape of this problem: light on writes, a bit heavier on computation, tiny scale — so we have the confidence to shrink the architecture down to its simplest form and put the effort into "is the ledger modeled correctly, is the debt simplified well."

Next up is the last problem in the introductory practice tier — a subscription-management and billing-reminder system, back to medium difficulty. It'll bring back two things this piece barely needed: scheduled jobs and notifications. You'll see them earn their keep again in a setting completely unlike the package lockers.
