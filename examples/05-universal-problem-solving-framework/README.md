# A Universal Problem-Solving Framework for System Design

> This is the fifth article in the "Learn System Design" series, and the capstone of the theory segment. The first four articles covered what system design is (01), how to build a data model and derive actions (02), what building blocks exist (03), and how to break down functional and non-functional requirements (04). This article strings them into a reusable main line: when you get any problem, where do you start, what does each step do, and where do you wrap up. Every problem in the practice segment that follows walks this same main line.

---

## 1. Why We Need a Framework

There are two common ways to crash and burn on a system design question. One is **freezing on the spot**: the problem is just one sentence, "design an XX," too vague to know where to open your mouth. The other is subtler: **jumping straight into drawing the architecture**, before even figuring out what's in the system or what it needs to satisfy, throwing up load balancers, Redis, Kafka, a screen full of boxes, while the data model underneath is still mush. As article 01 explained, this is the classic outcome of narrowing system design down to "stack some building blocks."

The framework solves exactly these two problems. It gives you a **default order of progression**, so at every step there's always a next step to take and you never get stuck; and it **puts the things that actually matter first**, thinking through the data and the requirements before talking architecture. Architecture is a conclusion, not a starting point.

This framework rests on two convictions that run through it end to end. They're worth stating up front, and every step that follows will confirm them:

- **Data model first, architecture last.** Entities and relationships come first; the API, the flows, and the technology choices all grow out of the model. Drawing the architecture first tends to produce a beautiful-looking skeleton that falls apart the moment someone asks "which field lives where, which table does this operation touch."
- **Functional and non-functional requirements are thought through together, not one after the other.** It's not "finish the functionality, then patch in performance and availability." Non-functional requirements reshape how functionality gets implemented, and the earlier the two are considered together, the less rework later.

The next seven sections are the seven steps of this framework.

---

## 2. Framework Overview

Seven steps, corresponding to sections 3 through 9 below:

| Step | In one line | Main output | Related article |
|-----|-------|---------|---------|
| Clarify and scope | Turn a vague problem into a clear, bounded one | A coarse-grained feature list, explicit boundaries and assumptions | [Requirements Breakdown](../04-feature-and-non-feature-requirements/README.md) |
| Build the data model | Identify entities, attributes, relationships | An ER diagram | [Data Modeling](../02-data-modeling/README.md) |
| Grow the API | Design the actions on the model into interfaces | A set of core APIs | [Data Modeling](../02-data-modeling/README.md) |
| String together the core flow | Connect the APIs in business-logic order | A few key flow diagrams | [Rethinking System Design](../01-rethinking-system-design/README.md) / [Data Modeling](../02-data-modeling/README.md) |
| Attach requirements | Detail functional and non-functional requirements together | A requirements list plus estimates for key metrics | [Requirements Breakdown](../04-feature-and-non-feature-requirements/README.md) |
| Choose building blocks | Pick a component for each requirement | A technology choice for every module | [Building Blocks](../03-building-blocks-of-system-design/README.md) |
| Draw the architecture | Assemble the full architecture and flag deep-dive points | An architecture diagram plus a list of deep-dive points | [Building Blocks](../03-building-blocks-of-system-design/README.md) |

```mermaid
flowchart TD
A[Clarify and scope] --> B[Build the data model]
B --> C[Grow the API]
C --> D[String together the core flow]
D --> E[Attach requirements]
E --> F[Choose building blocks]
F --> G[Draw the architecture, flag deep-dive points]
E -. discover a missing feature .-> A
F -. requirement can't be supported .-> B
```

One thing needs to be said up front: **these seven steps are scaffolding, not an assembly line.** The two dashed backtracking arrows in the diagram are the norm: while attaching requirements you discover a missing feature and go back to patch the model; while choosing building blocks you discover the current model can't support some non-functional requirement and go back to restructure it. Real problem-solving spirals forward; the framework just guarantees you have a clear landing spot on every loop, instead of spinning in place.

Let's unpack each step below. To avoid being abstract, I'll thread a familiar example through all of them: a simplified **e-commerce order-placement system**, using the same User, Order, OrderItem, Product model from article 02.

---

## 3. Clarify and Scope

Don't start designing the moment you get the question; ask questions first. System design questions are almost always deliberately vague, and what the interviewer wants to see is precisely whether you can narrow it down to a workable scope.

You need to ask about three categories of things. First, **what exactly needs to be built**: coarsely list the core features; is "order-placement system" just about placing orders, or does it also cover payment, inventory, and refunds? Second, **where the boundaries are**: what's explicitly out of scope for now (no promo codes, no gift cards in this version)? Stating what's out of scope is just as important as stating what's in scope. Third, **scale**: how many users, how many orders per second, how long is data retained? These numbers will be used later when attaching non-functional requirements.

A common beginner mistake is either not asking at all, and quietly building the version they assumed, or asking a pile of irrelevant details. Good clarifying questions all point to one test: **would this answer change my design?** Asking "should refunds be supported" is useful, because it adds a whole set of entities and flows; asking "what color is the button" is not.

The output is a coarse feature list and a set of assumptions written down in black and white. For this e-commerce order-placement example, we'll narrow it down to: only order placement and viewing orders, treating products and inventory as already existing, leaving payment as just a placeholder, and skipping refunds and promotions. Once the scope is pinned down, every step after this gets easier.

At this stage, only a coarse pass over features is needed; pinning down the scope is enough. How to rank features by priority, and how to systematically break down non-functional requirements, is already covered thoroughly in article 04, and is also what this framework's fifth step revisits in detail.

---

## 4. Establish the Data Model First

Scope is set; the first thing you write down isn't the architecture, it's the data model. This is the habit this framework most wants you to build: **start from the entities, not from the components.**

The method was covered thoroughly in article 02: identify the entities (the nouns in the problem), define the attributes, determine the relationships between every pair (one-to-one, one-to-many, many-to-many), and draw an ER diagram. For this e-commerce example, the entities are User, Order, OrderItem, and Product; the relationships are one user to many orders, one order to many order line items, one product to many order line items, where OrderItem is the junction entity for the many-to-many relationship between orders and products, and it also carries the snapshot attribute "unit price at time of order."

Why must the model come first? Because it's the foundation everything else stands on. The API operates on the model, the flow orchestrates the API, and the technology choice is "which storage should this entity land in." Skew the foundation by an inch, and everything above it tilts. And the model is the clearest signal of whether you've actually thought things through; the interviewer's single question, "which entity does this field live on," reveals your depth immediately.

Don't get hung up on "should this be MySQL or DynamoDB" at this step. What you're drawing right now is a logical model, concerned only with what things exist and how they relate; which database it lives in is a question for step six. Mixing these two together is the most common tangle for beginners.

---

## 5. Grow the API Out of the Model

Once the model is set, actions surface almost automatically. As article 02 explained, actions are just CRUD, plus "acting on one versus acting on a batch," plus list actions derived from relationships. This step's job is to **formally design these actions into a set of APIs**, pinning down each endpoint's name, inputs, outputs, and granularity.

The core APIs for e-commerce order placement come down to just a few: create an order (batch-inserting multiple OrderItem rows in one go), fetch a single order's details, list all of my orders, cancel an order. You'll notice they map neatly onto the model: create maps to Create, fetch details maps to Read, list orders maps to a one-to-many-derived List, and cancel maps to an Update that changes the status.

When designing the interface, you need to get a few things right: **granularity** (a single "place order" endpoint handles creating the order and its line items together internally, instead of forcing the client to make several calls), **inputs and outputs** (what does placing an order need to send, does it return just an order ID or the whole order), and **naming** (resource- and action-oriented, not vague). These are the craft of turning "actions" into "contracts."

The division of labor between this step and article 02 should be kept clear: article 02 shows you how actions surface from the model, answering "what actions exist"; this step designs those actions into interfaces that can withstand real calls, answering "what do the actions look like." API design itself can expand into a lot more (idempotency, pagination, versioning, error codes); here we just touch on it, and the practice problems will drill it repeatedly.

---

## 6. String Together the Core Business Flow

Once individual APIs are nailed down, you also need to see **how they string together to accomplish something**. A single business action often touches multiple entities, multiple APIs, and sometimes external systems, too, which is the "interaction" article 01 talked about.

The core flow for e-commerce order placement: the user submits an order request, the system validates the product and checks inventory, deducts inventory, creates the Order and OrderItem records, calls the payment service, and once payment succeeds, updates the order status to paid, then asynchronously notifies fulfillment. Draw this chain out as a flowchart or sequence diagram, and it becomes obvious at a glance which steps are synchronous, which can be async, and which steps might fail and need a rollback.

```mermaid
sequenceDiagram
participant User
participant OrderService
participant InventoryService
participant PaymentService
User->>OrderService: Submit order
OrderService->>InventoryService: Validate and deduct inventory
InventoryService-->>OrderService: Deduction succeeded
OrderService->>OrderService: Create Order and OrderItem
OrderService->>PaymentService: Initiate payment
PaymentService-->>OrderService: Payment succeeded
OrderService->>OrderService: Update order status to paid
OrderService-->>User: Return order result
```

The flow diagram is where you discover "hidden requirements" and "hidden difficulties." Drawing the order-placement flow, you naturally start asking: what happens if deducting inventory and creating the order aren't in the same transaction? What happens if the payment callback never arrives? These questions feed directly into the next step's non-functional requirements. If you can't draw the flow, it means your understanding of the system is still stuck at the noun level.

---

## 7. Requirements: Thinking Through Functional and Non-Functional Together

By this step, you have the model, the API, and the flow, a **functional skeleton** is up and standing. Now formally attach the requirements, and attach functional and non-functional requirements **together**, which is where this framework's second conviction is put into practice.

On the functional side, refine the coarse list from step one: which are core features (placing an order, viewing an order), which are extensions (order search, bulk export), and rank them, keeping the core covered first.

On the non-functional side, go through each dimension: how fast does this system need to be (order-placement latency), how much volume does it need to handle (peak orders-per-second during a promotional surge like Black Friday), how available does it need to be (can order placement afford to go down), how strong does its consistency need to be (inventory and orders absolutely can't be oversold), what's the cost, how is security handled. Article 01 gave a table of non-functional dimensions; here you go through it item by item against this specific problem.

The key is in the word "together." Non-functional requirements **reshape how the functionality gets implemented**. A few examples from e-commerce order placement: because the business "can never oversell" (strong consistency), deducting inventory can't rely on an async cache, and needs to go through a database transaction or a distributed lock; because peak promotional traffic needs to be absorbed (high concurrency), the post-order notification and fulfillment step needs to move from synchronous to being dropped into a message queue asynchronously; because orders need to be retained long-term but historical orders are rarely queried (cost), cold data can be archived to cheaper storage. See how every single non-functional requirement forces the design from the earlier steps to bend? That's exactly why you can't "finish the functionality first and patch in requirements later."

This step also requires a **rough estimation**: daily order volume, peak QPS, how large a single order record is, total storage volume. These numbers are what the next step's technology choices rest on, like at what QPS level you need to add a cache, or at what data volume a single-node relational database stops holding up.

Breaking down and estimating requirements is a discipline in its own right, and article 04 already covered the complete method for splitting functional and non-functional requirements, the details within each category, and the estimation playbook. This step just asks you to apply that method to the problem in front of you, and to remember the one move: "think through both categories of requirements together, since non-functional requirements reshape functionality."

---

## 8. Choose a Building Block for Every Requirement

Requirements are clear; now pick a component for each one. This step is the formal application of article 03's building-block map: take your requirements and go find their cell on the map.

The first and most important thing to do is **find a storage home for every entity in the data model**, which is exactly article 03's repeated emphasis on "which kind of component should the data land in." For this e-commerce example: Order and OrderItem need transactions and strong consistency, so they go into a relational database (PostgreSQL on RDS); Product details are read far more than written, so add a cache layer in front (Redis on ElastiCache); large files like product images go into object storage (S3); async notifications after order placement go through a message queue (SQS or Kafka); order-history reporting and analytics go through a data warehouse (Redshift), kept off the business database.

There's also an order to making choices: **pick the category first, then land on a specific product only as needed.** For junior-to-mid-level answers, landing on "we need a cache here, a message queue there" (level 2 abstraction) is often enough; only when the interviewer probes deeper, or a choice has an obvious trade-off, do you need to go all the way to "why Redis and not Memcached" (level 3). Don't recite product specs right out of the gate; that's the classic crash-and-burn covered in article 01.

Also remember: every building block has a cost. Add a caching layer and you have to deal with cache consistency; add a message queue and you have to think about duplicate consumption and ordering. Don't stack components just to "look technical"; every one you add should be traceable to a specific requirement it solves.

---

## 9. Draw the Architecture, Flag Deep-Dive Points

Only now, at the last step, does the architecture diagram come up. By this point, the diagram almost draws itself: lay out the chosen building blocks in the order requests flow through them, entry points up front (load balancer, gateway), services in the middle, and the various storage and messaging components hanging behind, with caching off to the side and async paths sitting behind the queue. Because the first six steps already did the thinking, this diagram is a natural conclusion, not a pile of components assembled out of thin air.

Don't stop once it's drawn. The move that actually demonstrates depth is **proactively flagging deep-dive points**, pointing out which parts of the diagram are hard, involve trade-offs, or are worth expanding on. For e-commerce order placement, "how to guarantee no overselling," "how to make the payment callback eventually consistent," and "how to shed load during a Black Friday peak" are natural deep-dive points. Pointing them out yourself tells the interviewer "I know exactly how deep the water is here," and also keeps the pacing in your own hands, steering the conversation toward the places you're prepared for.

You can't deep-dive into every point in one problem; there simply isn't time. The smart move is to draw the full picture, flag three or four deep-dive points, and say something like "I think X is the most critical piece here, we could start by expanding on that," spending your limited time on the place that best shows off your level.

---

## 10. Summary: The Framework Is Scaffolding, Not a Cage

Let's boil this framework down to one sentence: **start with clarifying, end with the architecture, with the data model coming first in between, and functional and non-functional requirements developed in lockstep.** Walking through all seven steps produces a complete solution that grows layer by layer from requirements to architecture, rather than a pile of assembled components.

Let's emphasize those two convictions again, because they're the soul of the framework. Data model first gives your solution a foundation; thinking through functional and non-functional requirements together makes your solution withstand follow-up questions. You can forget the steps, but not these two.

Finally, the framework is scaffolding, not a cage. Once you're fluent, many of these steps happen in parallel in your head, jumping around and backtracking, and you won't even notice you're walking through these seven steps. But while you're not yet fluent, walking through it in order, honestly, step by step, is the fastest way to keep from panicking, missing something, or going off track. Before we move into practice for real, let's use that same e-commerce order-placement example to string these seven steps into one complete interview monologue, so you can see what it looks like in motion.

---

## 11. Walking Through the Whole Thing: A Complete Interview Dialogue

That's the theory. Now let's run through all seven steps in one pass. Below, in block quotes, we simulate what a strong candidate would say in a real interview, using that same e-commerce order-placement system.

First, a note on the nature of this dialogue. In a real interview, every step is a back-and-forth with the interviewer, settled only after repeated follow-ups and corrections; the clarifying stage alone might take a dozen rounds. Here, to make the skeleton clear, it's **radically condensed**, keeping only the two most important lines per step: one clarifying question thrown to the interviewer, and the decision and design that immediately follows. When you practice this yourself, slow this exchange down, stretch it out, and fill in more back-and-forth, and that's the complete problem-solving process.

**Step one, clarify and scope.** Don't start designing yet; pin down the scope first.

> I'd like to confirm a few boundaries first: should this order-placement system include payment and refunds, or should it focus on order placement itself? And what scale should we design for, normal traffic or a promotional peak like Black Friday?
>
> Okay, then I'll scope it to just placing orders and viewing orders, treating products and inventory as an existing service, leaving payment as a placeholder interface, and skipping refunds and promotions for now. I'll estimate the peak at two thousand orders per second, Black-Friday scale.

**Step two, build the data model.** Scope is set, and the first thing to write down is the entities, not the architecture.

> Just to confirm, do we own products and pricing, or does that come from an external catalog service? And should the price at the time of order be frozen?
>
> Then I'll start with four entities: User, Order, OrderItem, Product. User to Order is one-to-many, and Order and Product connect through OrderItem into a many-to-many relationship. I'll put the "unit price at time of order" snapshot on OrderItem, so that a later price increase on the product doesn't affect historical orders.

**Step three, grow the API.** The model is set, and actions surface naturally along CRUD lines.

> Does the client submit the entire cart at once, or add items one at a time? I'll design around a one-time submission, is that fine?
>
> Then the core comes down to four endpoints: create an order (batch-inserting multiple OrderItem rows in one go), fetch order details, list my orders, cancel an order. The order-creation endpoint handles creating the order and its line items together internally, instead of forcing the client to make several calls.

**Step four, string together the core flow.** Individual endpoints are clear; now see how they chain together into one thing.

> Is inventory deducted synchronously in this flow, or is there a separate inventory system? I'll assume there's an independent inventory service.

> Then the main order-placement flow is: validate and deduct inventory first, create the Order and OrderItem, initiate payment, update the order status to paid once payment succeeds, then asynchronously notify fulfillment. I want to flag two risk points here specifically: deducting inventory and creating the order aren't in the same cross-service transaction, and the payment callback might be delayed.

**Step five, attach requirements.** The functional skeleton is up; now attach functional and non-functional requirements together.

> Is the business's tolerance for overselling zero? And roughly how many times normal traffic is the Black Friday peak, can I use that scale for capacity estimation?
>
> Then I'll lock in three non-functional priorities: never oversell (strong consistency), handle the Black Friday peak (high concurrency), and orders are retained long-term but historical ones are rarely queried (cost). These three will reshape the implementation: deducting inventory goes through a database transaction instead of an async cache, the post-order notification moves to an async message queue, and cold orders get archived to cheaper storage. Roughly estimating, at two thousand orders per second with each record around 1 KB, write load isn't heavy, but reading orders is a hotspot, so it needs a cache.

**Step six, choose building blocks.** Requirements are clear; take them to article 03's map and find their cells.

> I'll default to describing the stack in terms of AWS plus mainstream open source, is that okay?
>
> Then here's how it lands: Order and OrderItem need transactions, so they go into a relational database (RDS PostgreSQL); Product is read far more than written, so add a cache in front (ElastiCache Redis); product images go into object storage (S3); async notifications go through a message queue (SQS); order-report analytics goes through a data warehouse (Redshift), keeping it off the business database.

**Step seven, draw the architecture, flag deep-dive points.** The first six steps are settled, and the architecture diagram almost draws itself.

> Given the time, I'll draw the overall architecture first, then pick one or two points to go deep on; which would you like to hear first?
>
> For the architecture: the entry point is a load balancer plus a gateway, the order service sits in the middle, backed by the relational database, cache, and object storage, with the async path sitting behind the message queue. I'll flag three deep-dive points: how to guarantee no overselling, how to make the payment callback eventually consistent, and how to shed load during the Black Friday peak. Personally, I think preventing overselling is the most critical one, so I can start there.

See how, from a single sentence, "design an order-placement system," to an architecture diagram with deep-dive points flagged, not a single step came out of nowhere; at every step, they asked first, then moved forward. That's the value of the framework. In the practice segment next, we'll take real problems and walk through this same back-and-forth in finer, truer detail, and you'll gradually internalize it as instinct.
