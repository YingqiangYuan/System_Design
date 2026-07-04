# Practice Eight, Support Ticketing System: The First Problem Weighted Toward Integration and State Machines

> This is the 14th chapter, in the mid-to-senior-level practice section, targeting 2-5 years of experience. The previous chapter (13, scooter-sharing operations) was weighted toward real-time and geography — this chapter wears a different face. The problem is "design a customer support ticketing system," like Zendesk or Freshdesk: customers submit issues through various channels, support agents pick them up, a ticket flows through a lifecycle, and SLA deadlines keep it from dragging on too long. Its difficulty lives almost entirely in two words: integration (tickets come in through email, live chat, web forms, and an open API — several channels that all need to become the same kind of ticket; a ticket goes from intake to assignment to notification to closing, crossing several systems along the way) and state machine (a ticket's lifecycle isn't freely editable — open to pending to resolved to closed — some transitions are legal, others illegal and must be blocked). In this chapter, you'll see the modeling wrap up fast, while the system's main thread — "how a business process flows across systems" — gets discussed at length.

---

## 1. Clarification and Scoping

Since chapter 11 we've been in a different gear: the data model and API get covered quickly, saving effort for the system. But shifting gears isn't skipping clarification — this problem in particular has several clarifying questions that directly determine the system's skeleton, and they need to be asked up front, especially "how many intake channels are there exactly," "how does status flow," and "do we need AI."

Interviewer:

> Design a customer support ticketing system, similar to Zendesk. Customers can submit issues, agents handle them, an issue has a status throughout the process, and there needs to be an SLA deadline.

A good candidate doesn't start drawing tables immediately — they ask about boundaries first. Notice that every question the student asks is aimed at "would this answer change my design."

Student:

> Let me confirm the core scenario first. I understand the main thread is: a customer submits an issue, which becomes a ticket; an agent picks it up; the ticket's status changes throughout handling; it's constrained by an SLA deadline along the way; and whenever status changes, the relevant people get notified. Is that the main thread?

Interviewer:

> Correct, that's the main thread.

Student:

> I especially want to confirm the intake channels. Does the customer submit an issue only through one web form, or are there multiple entry points?

Interviewer:

> Multiple. A customer might send an email, might use live chat on the website, might fill out a web form, and we also have an open API for enterprise customers whose systems submit tickets directly. Regardless of which channel it comes through, it all needs to become the same kind of ticket.

This single sentence lights up nearly the entire first crux of this problem: unifying multiple channels. Four entry points, one kind of ticket — that's a textbook integration problem. The student needs to grab onto it.

Student:

> Understood, that's a key point. Let me also pin down the ticket's states. I'll assume for now: open (newly created, pending), pending (agent has taken it, waiting on the customer or internally), resolved (agent considers it solved), closed (fully closed). And not every pair of states can transition freely into each other — for instance, closed shouldn't be able to jump straight back to open. Do I have the transition rules right?

Interviewer:

> Correct. One addition: if a customer says a resolved ticket isn't actually solved, it should be reopenable. Closed is generally a terminal state.

Student:

> Good, so the state machine is the second centerpiece. Let me confirm one last thing: does this system need AI auto-reply, smart categorization, that kind of thing?

Interviewer:

> No. AI is out of scope for this round — treat it as purely manual support. Assignment can have rules, but no AI.

Student:

> Then let me pin down scale too. This isn't a massive consumer-facing system — it's more like an internal enterprise tool. Ticket volume is moderate (tens of thousands to a few hundred thousand per day), but it needs to connect to many external channels and cross several internal systems. So my prediction is that the technical center of gravity isn't "can it handle huge volume," but integration (how to unify multiple channels into intake, how a ticket flows through the whole process across systems) and state machines (how the lifecycle transitions legally, how illegal transitions get blocked). I'll put my effort into those two going forward.

With scope narrowed, write down the assumptions:

- **In scope**: unified multi-channel intake, ticket state machine, SLA deadline scanning and escalation, assignment routing, status-change notifications.
- **Out of scope**: AI auto-reply and smart categorization, customer self-service knowledge base, phone call centers, reporting and analytics.
- **Scale**: moderate ticket volume; the emphasis is on many channels and long cross-system processes, not massive throughput.

---

## 2. Building the Data Model (Quickly)

Chapter 11 covered the mid-to-senior-level answer: the ER diagram in your head needs to be complete, but you only speak the load-bearing walls out loud. Watch the student declare the level of detail in one line, then only call out key fields.

Student:

> I'll move quickly through the data model, only calling out core entities and key fields that pull on the system, waving off routine fields in one line. Four core entities: Ticket, Message (the back-and-forth messages on a ticket), Agent, and Customer. A ticket belongs to one customer, can be assigned to one agent, and has multiple messages hanging off it.

On the whiteboard, they write out key fields for only two entities, and group the rest.

**Ticket** — only the key fields:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| id | int | Ticket identifier |
| customer_id | int | Who submitted it |
| assignee_id | int \| None | Which agent it's assigned to; empty when unassigned |
| status | str | Lifecycle state: open / pending / resolved / closed — the core of the state machine |
| priority | str | Priority: low / normal / high / urgent — determines the SLA deadline and assignment order |
| sla_due_at | datetime | The time by which this ticket must be responded to or resolved — SLA scanning relies on it |
| channel | str | Source channel: email / chat / web_form / api — the imprint left by intake integration |

**Message**:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| id | int | Message identifier |
| ticket_id | int | Which ticket it belongs to |
| sender | str | Who sent it: customer or agent |
| body | str | The content |
| created_at | datetime | Sent time — orders the ticket's back-and-forth timeline |

The rest — an Agent's name, skill tags, and queue, a Customer's email and company, a ticket's title, tags, and creation time — are all routine metadata, stored in the relational database, with no system-level difficulty, standard CRUD.

Interviewer:

> You specifically called out `channel`. What system implication does a source marker like this have?

Student:

> Because it's the sole trace that "unifying multiple channels into intake" leaves in the data. Once a ticket is created, everything downstream shouldn't care whether it originally came from email or chat — it should all be treated the same. But at the moment of intake, the adaptation and dedup logic differs completely by channel (email dedups by thread, the API dedups by idempotency key), and `channel` records where it came from, both for troubleshooting and as part of the dedup basis. This field is the door into the "intake integration" system challenge.

This exchange has already brushed up against the problem's first system decision: unifying multiple channels. The student stops there and leaves the expansion for later. That's the point of "naming key fields": it's a door leading into the system, not a checklist to recite exhaustively.

Here's an ER diagram to wrap up:

```mermaid
erDiagram
CUSTOMER ||--o{ TICKET : "submits"
AGENT ||--o{ TICKET : "assigned"
TICKET ||--o{ MESSAGE : "contains"
TICKET {
int id
int customer_id
int assignee_id
string status
string priority
datetime sla_due_at
string channel
}
MESSAGE {
int id
int ticket_id
string sender
string body
datetime created_at
}
```

---

## 3. Growing an API From the Model (Only the Core Endpoints)

The API also only covers two or three core endpoints, with the rest grouped and waved off. Watch the student declare this first, then define only the load-bearing ones.

Student:

> I'll only cover what best captures this problem's system character for the API. It's all in two primitive operations: "create a ticket (must be idempotent)" and "change a ticket's status (must go through the state machine)." The rest — reading tickets, adding messages, changing priority — are all standard CRUD, and I won't expand on them. Let me first define the shared structures and these two low-level primitive operations.

```python
from enum import Enum
from datetime import datetime
from pydantic import BaseModel


class Status(str, Enum):
OPEN = "open"
PENDING = "pending"
RESOLVED = "resolved"
CLOSED = "closed"


class Channel(str, Enum):
EMAIL = "email"
CHAT = "chat"
WEB_FORM = "web_form"
API = "api"


class Ticket(BaseModel):
id: int
customer_id: int
assignee_id: int | None
status: Status
priority: str
sla_due_at: datetime
channel: Channel


class CreateTicketRequest(BaseModel):
customer_id: int
channel: Channel
priority: str
body: str                        # the customer's first message content
idempotency_key: str             # the unique identifier for this intake event, used for dedup


class CreateTicketResult(BaseModel):
ticket_id: int
created: bool                    # True means genuinely new, False means a dedup hit, returning the existing ticket


def create_ticket(req: CreateTicketRequest) -> CreateTicketResult:
# step 1: look up the dedup table by idempotency_key; on a hit, return the existing ticket_id directly, created=False
# step 2: on no hit, create a new ticket, set status to open, compute sla_due_at from priority
# step 3: write the customer's first Message
# step 4: record the idempotency_key in the dedup table
# step 5: steps 2 through 4 happen in the same transaction, to avoid creating a ticket but failing to record the dedup key, causing a duplicate next time
...


class TransitionRequest(BaseModel):
ticket_id: int
to_status: Status
actor: str                       # who initiated the transition: agent, customer, or system


class TransitionResult(BaseModel):
ok: bool
from_status: Status | None = None
to_status: Status | None = None
message: str | None = None       # explains why an illegal transition was blocked


def transition_ticket(req: TransitionRequest) -> TransitionResult:
# step 1: read the current ticket and its status (as from_status)
# step 2: check the legal-transition table to determine whether from_status -> to_status is allowed
# step 3: if illegal, return ok=False with a reason, and never write to the database
# step 4: if legal, write with a conditional update: UPDATE ... SET status=to WHERE id=? AND status=from
#         using from_status as the condition, to block state corruption from two people changing it concurrently
# step 5: an affected row count of 0 means someone else already changed the status — return ok=False and let the caller retry
...
```

Interviewer:

> You put an `idempotency_key` into `create_ticket` and even opened a dedicated dedup table. Why not just create a ticket for every request that comes in?

Student:

> Because intake channels are unreliable, and the same issue can arrive more than once. The most typical case is email: a single email might get delivered twice by the mail gateway, or the customer might send a follow-up in the same email thread — if every arrival created a new ticket, one issue would splinter into several tickets and agents would end up handling it redundantly. The API channel has the same problem — a client-side timeout retry can send the same request twice. So intake has to be idempotent: each intake event carries a stable idempotency_key, and when it arrives a second time, the key lets us recognize "I already created this one" and return the original ticket instead of creating a new one. How this key is computed differs by channel — I'll cover that in the deep-dive section.

Interviewer:

> In `transition_ticket`'s step 4, why not read the status, check legality, then write it back normally — why does it need a `WHERE status=from` condition?

Student:

> Because "read status, check legality, write back" as three steps has a gap in between. Under concurrency, two agents both see an open ticket at the same moment — one wants to change it to pending, the other to resolved — both judge it legal, both write, and the later write clobbers the earlier one, corrupting the state. A conditional update fuses "checking" and "writing" into one atomic statement: it only updates if the database still shows the from_status I originally read; if the affected row count is 0, someone beat me to the change, and this attempt is void and should retry. This is the "don't contend for a shared resource by checking then updating — use a conditional update and check the affected row count" move, applied here to a state machine.

These two small functions already embed the two most core mechanisms in this problem: idempotent dedup on intake, and conditional state-machine transitions. The student stops there, leaving expansion for later.

---

## 4. Stringing Together the Core Flow (Business-Level Actions)

The weight of the business actions lives entirely in the cross-system main thread of "a ticket comes in from an external channel, gets assigned, gets notified." Let's look first at how the intake flow strings the primitives together — it's where this problem's integration flavor is strongest.

Student:

> The intake business function strings together "adapt the channel into a unified format, create the ticket idempotently, assign it, and notify asynchronously." The key is that it crosses several systems, so I've marked in the comments exactly which system each step lands in.

```python
class InboundEvent(BaseModel):
channel: Channel
raw_payload: dict                # raw data per channel: email body for email, request body for API
dedup_hint: str                  # dedup hint computed by each adapter, see build_idempotency_key below


class InboundResult(BaseModel):
ticket_id: int
is_new: bool


def handle_inbound(event: InboundEvent) -> InboundResult:
# step 1: pick the adapter for this channel and normalize raw_payload into unified intake fields
# (who submitted it, what the content is, default priority)
# step 2: build_idempotency_key computes this intake event's idempotency key (see the state-machine deep-dive)
# step 3: call create_ticket, idempotent; a dedup hit returns the existing ticket directly, is_new=False
# step 4: only continue if is_new is true: call route_ticket to assign an agent to this ticket
# step 5: push a "ticket created" event onto a message queue, handed off to notification fan-out to send asynchronously (see the note below)
# step 6: step 3's ticket creation is synchronous and must succeed; step 4's assignment and step 5's notification are follow-up actions,
# and shouldn't roll back an already-created ticket just because notification failed, so notification goes through a queue, asynchronous, retryable
...


class RouteRequest(BaseModel):
ticket_id: int


class RouteResult(BaseModel):
assignee_id: int | None          # who it's assigned to; empty if no one's available right now, stays queued


def route_ticket(req: RouteRequest) -> RouteResult:
# step 1: read the ticket's priority and which queue it belongs to (by channel or product line)
# step 2: within that queue, find the agent with matching skills and the lightest current load
# step 3: if found, update assignee_id on the ticket; if not, leave it empty, the ticket waits in the queue
# step 4: assignment alone doesn't change the ticket's open/pending status, it only fills in assignee;
# the ticket moving from open to pending happens only when the agent actually clicks "take it," triggered by transition_ticket
...
```

Interviewer:

> Step 5 says notifications go through a queue asynchronously. Why not just synchronously send the email or in-app message right after the ticket is created?

Student:

> Three reasons. One, it's slow: a single status change might need to notify the customer, notify the assigned agent, and possibly notify the agent's manager — doing this synchronously means serially waiting on several external systems (email service, IM), which would drag out the intake endpoint. Two, it's fragile: if any downstream notification target is down or times out, doing it synchronously would drag the main "create ticket" operation, which should otherwise succeed, down into failure or rollback with it — backwards priorities. Three, it needs retries: the email service occasionally hiccups, and notifications need to be able to slowly resend themselves, which is naturally a job for an async queue. So I split "create the ticket" and "send the notification" apart with a queue: creating just focuses on writing quickly, and the notification event gets dropped into the queue, with a consumer sending it at its own pace and retrying on failure.

This business function well represents this problem's character: its own code is thin, but it acts like a thread stringing together channel adaptation, idempotent dedup, assignment, and asynchronous notification. This is this problem's biggest highlight: business-process-level integration. Let's look at what requirements this flow needs to satisfy.

---

## 5. Attaching Requirements

At this point, the interviewer steers the conversation toward "how good does this system need to be." This section's dialogue walks through functional and non-functional requirements one by one, each tied back to the implementation.

Interviewer:

> I understand the functional main thread. What do you think this system should care about most functionally and non-functionally?

Student:

> Let me count them — five main ones. Two functional: multiple incoming channels must unify into one kind of ticket, without duplicate creation; ticket status can only transition legally, and illegal transitions must be blocked. Three non-functional: tickets nearing their SLA deadline need to be detected in time and escalated; tickets need to be assigned fairly across agents, without some overloaded and others idle; and status-change notifications need to be delivered, without dragging down the main flow.

Interviewer:

> Let's start with unifying multiple channels and no duplicates. What guarantees that?

Student:

> Through `handle_inbound`'s first two steps plus `create_ticket`'s idempotency. Step 1's per-channel adapter normalizes email, chat, form, and API into the same set of intake fields — that's "unification." Steps 2 through 3 look up the dedup table by idempotency_key, and a second arrival of the same intake event hits it and returns the original ticket instead of creating a new one — that's "no duplicates." Together, four entry points go in, one kind of ticket comes out, without duplication.

Interviewer:

> Status only transitioning legally — what does that tie back to?

Student:

> It ties back to `transition_ticket`. Every status change must go through it: it first checks the legal-transition table to block illegal transitions (steps 2 and 3), then uses a conditional update with the from_status condition to block state corruption under concurrency (steps 4 and 5). As long as no bypass can change status directly, the state machine stays sealed. I should be honest here: guaranteeing "no bypass" is a real open question, and I'll dig into it in section 7 — I won't claim it's already airtight in this section.

Interviewer:

> Timely SLA detection and escalation — what powers that?

Student:

> A periodic scheduled scan that sweeps for tickets whose sla_due_at is approaching but still unresolved, to escalate or notify. The key is that it goes through an index on sla_due_at, only touching the small slice of tickets close to their deadline, not a full table scan. This is the same move as chapter 10's subscription-renewal scan: for periodic work, use an index, don't scan the whole table. I'll leave the exact scan frequency and precision for the component-selection and deep-dive sections.

Interviewer:

> What about fair assignment?

Student:

> Through `route_ticket`'s step 2, picking the least-loaded, skill-matched agent within the queue, rather than round-robin blindly assigning. The goal is that a busy agent stops getting new tickets and an idle one gets them first, avoiding some agents piling up while others have nothing to do. I'll leave the finer fairness details (like high-priority jump-the-queue, an agent going temporarily offline) for the deep-dive.

Interviewer:

> Finally, notification delivery without dragging down the main flow.

Student:

> Through pulling notifications out of the main flow and into a message queue (`handle_inbound`'s steps 5 and 6). Ticket creation succeeds synchronously; the notification event is sent asynchronously with automatic retry on failure, so the slowness and instability of notifications never push back on ticket creation. Delivery is guaranteed by the queue's retries; the main flow staying unaffected is guaranteed by the async decoupling.

This entire section barely mentions "is the data correct," because that's not this problem's difficulty. Every requirement here is either asking "how do you twist multiple external channels into one strand" (integration), or "how does the lifecycle only ever take legal paths" (state machine), or "how do the cross-system steps avoid dragging on each other." That's the character of this problem.

---

## 6. Choosing Building Blocks for Each Requirement

In real interviews, the component-selection step is almost entirely the interviewer pressing on component after component, asking "what do you pick, why not something else." Let's follow that pattern.

Interviewer:

> Start with where the ticket and messages themselves are stored.

Student:

> A relational database, like PostgreSQL. Two hard reasons: one, we need a state machine — legal ticket transitions and conditional updates depend on row-level transactions and consistency; two, we need transactions — creating a ticket needs to write the ticket, the first message, and the dedup key all together. A relational database naturally provides both.

Interviewer:

> Why not a NoSQL document store? A ticket looks a lot like a document.

Student:

> A ticket does resemble a document, but its core operation isn't "read/write the whole thing" — it's "safely change one status field under concurrency, across a cross-row transaction." A document store's eventual consistency and weak transactions are precisely bad at this — I'd have to bolt on locks and compensation logic at the application layer myself, which isn't worth it. Ticket volume is also only moderate (not billions), so a relational database's capacity is plenty. There's no reason to give up the transactions and consistency I need most here just to be "document-like."

Interviewer:

> You keep saying intake buffering and notification fan-out go through a message queue. Why not do them synchronously? Why does it have to be a queue?

Student:

> Two separate cases. Intake buffering: external channels are bursty — say an enterprise customer's system malfunctions and floods tens of thousands of API ticket requests in an instant. If that hit the ticket-creation endpoint and database synchronously, it would saturate the database. Putting a message queue in between lets intake events queue up first to absorb the spike, while consumers create tickets at whatever pace the database can handle — the burst gets smoothed out. Notification fan-out: a single status change might need to notify several parties (customer, agent, manager) across multiple external systems; sending synchronously is both slow and fragile and needs retries, as I mentioned earlier. A queue decouples "generating a notification event" from "sending the notification": the producer just drops an event quickly, the sender sends at its own pace and retries on failure, without either side dragging on the other.

Interviewer:

> Then why not just use a database task table and poll it, instead of bringing in a dedicated message queue (like SQS or RabbitMQ)?

Student:

> At small volume, a database task table can indeed get by, but here there are explicit needs for burst absorption and fan-out that a dedicated message queue provides out of the box: burst absorption comes from its natural buffering, retry and dead-lettering come from its built-in mechanisms, and fanning one event out to multiple consumers comes from its subscription model. Using database polling means building all these wheels yourself, and it would load extra polling pressure onto the primary database that's already handling ticket reads and writes. So when there's a clear need for burst-absorption and fan-out, a dedicated queue is the better deal.

Interviewer:

> For SLA scanning, you said periodic scanning. Why not real time — say, a timer per ticket that fires on schedule?

Student:

> Giving every single ticket a real-time timer means, once the volume grows, tens of thousands of timers floating in memory, all lost on a process restart — very fragile. Switching to periodic scheduled scanning (say, a batch job running every minute) that scans the sla_due_at index for tickets "due within the next short window" keeps the cost controllable, and it survives restarts (the next cycle will catch it again). The trade-off is precision only down to the scan interval (say, up to a minute's delay), but being a minute late to escalate an SLA is entirely acceptable. Trading a small, tolerable loss of precision for implementation simplicity and robustness is worthwhile.

Interviewer:

> Last one, ticket search. Agents need to search past tickets by keyword — what do you use?

Student:

> A full-text search engine, like Elasticsearch, with ticket titles, content, and message threads synced into it.

Interviewer:

> Why not just use the relational database's fuzzy matching, a LIKE query?

Student:

> A relational database's LIKE has two hard flaws: one, it's slow — a leading-wildcard LIKE can't use an index, so as tickets and messages grow, it becomes a full table scan; two, it's dumb — it only does literal matching, no tokenization, no relevance ranking, no handling of synonyms or misspellings. Agents searching tickets is a textbook full-text-search need (multiple keywords, ranked by relevance, at non-trivial volume), which is exactly a search engine's home turf. The relational database keeps being the authoritative store and handling transactions; the search engine is just a search-only replica — each does its own job.

After a full round of questions, the selection skeleton is in place. What's worth reflecting on is that the reasoning behind each "why not this" differs: NoSQL loses out because it's weak at exactly the transactions and state consistency this problem needs most; database polling loses out because it lacks out-of-the-box burst absorption and fan-out; real-time timers lose out because they're fragile and vanish on restart; LIKE loses out because it's slow and doesn't understand relevance. Component selection isn't reciting a list of components — it's clearly working out the trade-offs specific to this problem's actual pressures, one by one.

---

## 7. Drawing the Architecture, Marking Where to Dig Deeper

With the previous six steps talked through, the architecture diagram nearly draws itself. The student sketches it on the whiteboard, and the interviewer follows up along the diagram with deep-dive questions — that's where this section's weight lives.

Student:

> Let me sketch the architecture. Its main thread is a left-to-right business process: multiple channels come in, get unified into intake, enter the ticket service (where the state machine lives), get assigned, then branch off in two directions — one is asynchronous notification, the other is SLA scanning.

```mermaid
flowchart TB
Email[Email channel] --> AdaptE[Email adapter]
Chat[Live chat] --> AdaptC[Chat adapter]
Form[Web form] --> AdaptF[Form adapter]
API[Open API] --> AdaptA[API adapter]

AdaptE --> In[Unified intake<br/> idempotent dedup]
AdaptC --> In
AdaptF --> In
AdaptA --> In

In --> MQin[Intake queue<br/> burst buffering]
MQin --> Svc[Ticket service<br/> state machine]
Svc --> DB[(Relational DB<br/> tickets / messages / dedup table)]
Svc --> Route[Assignment routing]
Route --> Agents[Agent queues]

Svc --> MQnotify[Notification queue]
MQnotify --> Notify[Notification fan-out<br/> customer / agent / manager]

Scan[SLA scheduled scan] -->|via sla_due_at index| DB
Scan -->|escalate if nearing deadline| MQnotify

Svc -. synced search replica .-> ES[(Search engine<br/> ticket search)]
```

Student:

> Let me walk through the flow. On the left, each of the four channels has its own adapter, normalizing its own format and converging on "unified intake," where the idempotency key gets computed and dedup happens. Intake events first go into an intake queue for burst buffering; the ticket service pulls from the queue, creates the ticket in the relational database, and every status change goes through the state machine inside the ticket service, following legal transitions. A newly created ticket is handed to assignment routing, assigned to an agent by queue and load. Then it splits two ways: one path drops an event onto the notification queue every status change, with notification fan-out asynchronously sending to customer, agent, and manager; the other path is the SLA scheduled scan periodically going through the sla_due_at index, finding tickets close to their deadline, and dropping an escalation event onto the notification queue. Tickets are also synced into the search engine for agent search.

The weight of this diagram isn't in how strong any single component is, but in the business process running horizontally across the whole diagram: a ticket comes in from the leftmost channel and crosses adaptation, queue, state machine, assignment, and notification — several systems — before its life is complete. Crossing systems is exactly this problem's difficulty. Next, the interviewer picks a few spots to dig into — these are the deep-dive points.

Interviewer:

> First deep-dive: multi-channel idempotency. You keep saying email is prone to duplicates — specifically, how do you compute that idempotency key, and how do you guarantee the same email thread doesn't splinter into several tickets?

Student:

> Let me go channel by channel. Email is the trickiest: under the email protocol, every email has a Message-ID, and replies within the same thread carry In-Reply-To and References pointing back to the original email. So the email adapter, when computing the idempotency key, first checks whether this email is a reply within an existing thread (by following References); if so, it doesn't create a new ticket — it appends this message to the existing ticket instead; only a genuinely new thread creates a new ticket. Preventing duplicate delivery then uses the Message-ID itself as the idempotency key, so the same email delivered twice hits the dedup directly. The chat channel uses the session ID as the key — one session, one ticket. The API channel requires the caller to pass an idempotency_key, and a retry with the same key hits the dedup. The form uses a one-time token per submission to prevent duplicate double-clicks. The unifying idea across all of them: every channel needs to be able to compute a stable identifier for "the same intake event," recorded in the dedup table, so a second arrival gets recognized.

Interviewer:

> Second, protecting against illegal state-machine transitions. You said yourself in section 5 that "guaranteeing no bypass" is a real open question — expand on it now.

Student:

> Two layers of defense. The first is centralizing the logic: every path that changes status must call `transition_ticket`; no code anywhere is allowed to UPDATE status directly — this gets welded shut through code review and encapsulation, making the state machine the sole entry point. The second is a data-level backstop: even if a bypass somehow exists, the conditional update (WHERE status=from) itself is the last line of defense — it only allows jumping from a legal preceding state, and jumping incorrectly means an affected row count of 0, a failure. For even more rigor, you could add a constraint or trigger at the database layer, encoding the legal-transition table directly, so any illegal write gets rejected by the database outright. The legal-transition table itself is short: open to pending, pending to resolved, resolved to closed, resolved to open (reopen), everything else is illegal. Put the two layers together and the state machine is sealed.

Interviewer:

> Third, the scale and accuracy of SLA scanning. As tickets grow, could scanning every minute become a problem?

Student:

> On scale, it relies on the sla_due_at index plus a time window. Each scan only touches tickets whose sla_due_at falls within a short upcoming window and whose status hasn't reached resolved/closed yet — with the index, that's always a small slice, and it doesn't grow linearly with total ticket count. On accuracy, there are two pitfalls to guard against. One is duplicate escalation: a ticket escalated in this minute's scan shouldn't get escalated again next minute, so after escalating, mark it (say, record escalated_at) and exclude already-escalated tickets from the scan condition. Two is missed scans: the scan job itself might occasionally fail to run, so the window should overlap slightly — better to rescan than to miss, and rescanning causes no harm precisely because the escalation marker from before guards against it. This is the same idea as chapter 10's renewal scan: use the index, be idempotent, overlap windows to prevent gaps.

Interviewer:

> Fourth, compensation when some step in the cross-system integration fails. The ticket was created successfully, but assignment or notification afterward fails — what then?

Student:

> This is the core of this problem as an integration problem. The principle is separating "the operation that must succeed" from "the follow-up actions that can be made up later." Creating the ticket (writing the ticket, message, and dedup key) is the main operation, wrapped in one local transaction — all-or-nothing. Assignment and notification are follow-up actions, not in that transaction — they go through a queue asynchronously, naturally retryable. This way, even if the notification step temporarily fails, the ticket is already safely created with the correct status, and the notification event still sits in the queue, automatically resent once things recover — it won't roll back an already-created ticket just because notification failed. For "assignment failure," the ticket just stays at open with an empty assignee, sitting in the queue waiting for the next assignment retry round, which doesn't affect it already being a valid ticket. The core is not pursuing strong cross-system consistency, but guaranteeing the main operation is atomic and follow-up actions are retryable and idempotent, letting the system eventually converge to consistency.

Rounding up these four deep-dive points, each pulls on a different dimension of this problem: multi-channel idempotency pulls on the integration entry point, illegal-transition protection pulls on the state machine, SLA scanning pulls on scale and scheduling, and failure compensation pulls on cross-system reliability. You don't need to cover every one of them fully in an interview, but proactively calling them out and thoroughly digging into one or two is the signal that "I know how deep the water goes here."

---

## 8. Summary

This is the first problem in the mid-to-senior-level practice section weighted toward integration and state machines. Looking back, its data model is thin — only four entities and a few key fields — and its API only deeply covers two primitive operations, "idempotent ticket creation" and "state transition," together taking up less than a third of the whole discussion; the real weight sits entirely on system questions like how multiple channels unify into intake, how a ticket transitions legally, and how a single ticket lives its whole life crossing adapters, queues, the state machine, assignment, and notification — and nearly all of it came out through the interviewer asking follow-ups and the candidate responding, one exchange at a time.

Also notice that the seven-step framework from chapter 05 wasn't shortened at all — clarify, model, API, flow, requirements, component selection, architecture — every step still happened, just with the effort reallocated: the modeling steps get a light touch, while requirements, component selection, and architecture land hard, and the architecture section especially thoroughly covers "how the business process flows across systems" — that's the crux of an integration problem.

A few recurring moves in this chapter are worth remembering too: intake idempotency relies on "a stable identifier plus a dedup table"; the state machine relies on "an update conditioned on the preceding state" to prevent concurrent corruption; periodic work goes through an index rather than a full scan, and stays idempotent to prevent duplicates; cross-system integration relies on "the main operation is atomic, follow-up actions are asynchronous and retryable" to backstop reliability, rather than forcing strong consistency. These aren't unique to this problem — they're general-purpose moves for integration-and-state-machine-style problems.

Next chapter switches to a different problem: a "buy now, pay later, installment payments" system (like Affirm or Klarna), where the center of gravity moves from "integration and state machines" to "consistency and finance" — you'll see that when every step touches money and the books can't be off by a cent, system design wears yet another, even more tightly-wound face.
