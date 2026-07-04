# Rethinking System Design: From Abstract Data Models to Building-Block Architecture

> This is the first article in the "Learn System Design" series, and it sets the shared premise for everything that follows. Before you sketch a single answer to any problem, let's calibrate what "system design" actually means.

---

## 1. A Common Misconception

Most people's first mental image of system design is a diagram crammed with boxes and arrows: a load balancer up front, a cluster of microservices in the middle, Redis and Kafka and a relational database hanging off to the side, and S3 plus a CDN at the edge. An instructor walks through why each component was chosen, students scribble notes furiously, as if memorizing every "building block" is all it takes to reassemble the same picture in the next interview.

That picture isn't wrong, but it's only **one form** system design can take, and it's often not the form an entry-level interview is actually asking for.

In practice, when questions like "design a library lending system," "design a parking lot billing system," or "design a company leave-request workflow" land in front of a junior candidate, the interviewer probably isn't looking for an architecture diagram at all. What they want to see is: can you cleanly identify the moving pieces, like "user," "book," "loan record"? Can you define the actions, like "borrow," "return," "renew"? Can you explain exactly what data changes when each of those actions happens?

Whether you'd actually use PostgreSQL or DynamoDB, whether you'd add a cache layer or skip it, that's a different layer of the problem, and usually one only more senior candidates are expected to answer in depth.

Narrowing system design down to "draw an architecture diagram, stack some building blocks" is the first misconception this series needs to correct.

---

## 2. Three Levels of Abstraction in System Design

System design is an activity with **layers of abstraction**. The same question can be answered at three different levels, from most abstract to most concrete:

| Level | Focus | Output | Typical language |
|-----|--------|---------|---------|
| Level 1: Object-oriented | What entities exist, what actions can they perform, how do they relate | Class diagram / ER diagram / interface list | "The User object has a borrow_book method" |
| Level 2: Abstract building blocks | What category of component solves what category of problem | Module diagram, abstract architecture diagram | "We need a cache here, an async queue there" |
| Level 3: Concrete technology choices | Which specific product, and why | Full architecture diagram + justification | "Use Redis instead of a local cache, because a local cache isn't shared across multiple instances" |

Every level is a legitimate form of system design. The further down you go, the closer you get to real engineering; the further up, the more it's a pure thinking exercise.

**Level 1, object-oriented design.** No specific technology is discussed at all. You just need to define what "things" (entities) exist in the system, what attributes each thing has, what operations can be performed on them, and how different entities relate to each other. For a "design a parking lot billing system" question, this level means: classes like Car, ParkingSpot, ParkingLot, Ticket, plus methods like park, leave, calculate_fee, and a class diagram tying them together. This is the classic Object-Oriented Design interview, sometimes run as its own dedicated round at large companies, and often shows up elsewhere as "draw an ER diagram plus write the core interfaces."

**Level 2, abstract building blocks.** You don't name specific technologies, but you can identify "what category of component I need." For that same parking lot question, you'd say things like: parking records need to be persisted, so we need some kind of persistent storage; users checking their billing history is a frequent read, so we need some kind of caching layer; syncing state between the parking lot entrance and the billing system can go through an async message. You're using **category nouns** like "persistent storage," "cache," "async messaging," not **product nouns** like MySQL, Redis, Kafka. This level is the bridge between junior and mid-level, and it reflects how well you can classify system components as a whole.

**Level 3, concrete technology choices.** For every abstract building block, you need to pick a specific product and explain why it's the right one rather than an alternative. This is the main battleground of mid-to-senior interviews, and it's what most public courses and interview-prep guides cover. But it is **not the starting point of system design**; it's the topic that comes up only after the first two levels have already been nailed down. Starting straight from level 3 tends to produce the classic failure mode: a lively pile of components sitting on top of a data model and entity structure that's still mush.

---

## 3. Different People, Different Questions, Different Expected Levels

Not every interview expects you to answer at all three levels. Each level has its own fitting context:

| Experience / role | Primary landing zone | Typical expectation |
|-----------|---------|---------|
| New grad / 1-2 years junior | Mostly level 1, partly level 2 | Clearly nail down entities, APIs, and the data model to pass the bar |
| 3-5 years mid-level | Mostly level 2, level 3 with justification | Identify what category of component is needed, and give a reasonable choice |
| 5+ years senior | Mostly level 3, plus edge cases, trade-offs, scalability | Not just pick correctly, but clearly explain the trade-offs behind every choice and how it evolves over time |

Different roles emphasize different levels, too. Backend engineers get tested on all three, leaning more toward level 3 the more senior they are; for frontend and mobile engineers, level 1 matters a lot (the object model of state, components, and data flow), level 2 is mostly about client-side building blocks (local cache, push notifications, CDN), and level 3 rarely goes deep on the server side; for data engineers and ML engineers, level 1 is about data modeling and the abstract structure of pipelines, while level 3 focuses on the concrete tech stack for data platforms and model serving; DevOps and SRE engineers weigh level 2 and level 3 roughly equally, focused on infrastructure and operational building blocks.

In one line: **figure out which level the interviewer expects you to answer at, then decide where to start laying things out.**

A common mistake: junior candidates, trying to "look senior," jump straight to level 3 and recite product names, only to fumble when asked to explain the entities and APIs at level 1. When the interviewer follows up with "how are you planning to store the User's friend_list field," the candidate has no answer. The reason is simple: they never took level 1 seriously in the first place.

---

## 4. Reducing System Design to: Model, Action, Interaction, Constraint

Whether what you ultimately deliver is a complete architecture diagram or a bare class diagram, system design can always be reduced to four underlying things:

| Dimension | Meaning |
|-----|------|
| Model | What "things" exist in the system, and what attributes each thing has |
| Action | What operations can be performed on those things |
| Interaction | When an operation touches multiple models, in what sequence does it happen |
| Constraint | What quality requirements the models and actions must satisfy |

The first three are the **functional layer**, answering "what should the system do"; the fourth is the **quality layer**, answering "how well should the system do it."

The output of the functional layer mostly lands in entities, APIs, and business flows. In an interview, right after clarifying the scenario, this is what you write first: list the core entities, write 3 to 5 core APIs, sketch the main business flows. This work is needed at every level of abstraction; the only difference is whether you also spell out "what the concrete storage is."

The quality layer in system design is usually called **Non-Functional Requirements** (NFRs), and it describes "how well the system should perform" across several dimensions:

| NFR dimension | The question it addresses |
|---------|-----------|
| Performance | How low is the latency? How high is the throughput? |
| Scalability | If user count grows 10x, does the system still hold up? |
| Availability | How much downtime is allowed per year? How does it recover automatically from failures? |
| Consistency | When do multiple nodes' data become consistent? Can eventual consistency be tolerated? |
| Security | How is authentication/authorization handled? How is sensitive data protected? |
| Cost | How much does storage, bandwidth, and compute cost per month? |
| Observability | How do you locate problems when they happen? How are key metrics monitored? |

Many people think of the functional and quality layers as separate: build the functionality first, then patch in the NFRs. **This is actually wrong.** NFRs constrain how the functional layer gets implemented. "High availability" might push you to split a table into primary and replicas; "low cost" might push you to move cold data to object storage; "strong consistency" might force you to drop an async cache in favor of a synchronous write to the database. Functionality and quality must be **considered together**, and the earlier the better.

Exactly how to break down each category of NFR, how to estimate it, and how to map it to level 2 and level 3 building blocks is a topic for later articles. For now, just remember one equation: **System design = functional layer (model + action + interaction) + quality layer (NFR).**

---

## 5. Where This Series Will Take You

This series has three segments: theory, practice, and retrospective, 21 articles in total.

**The theory segment (01-05)** answers "what is system design, how do you think about it, how do you break it down," and forms the foundation for everything that follows:

| # | Topic | Core question |
|-----|------|---------|
| 01 | Rethinking System Design (this article) | What system design actually is, and how many levels of abstraction it has |
| 02 | Data Modeling | How to break a problem into entities, attributes, relationships, and actions, and draw an ER diagram (no databases yet) |
| 03 | Building Blocks of System Design | What common building blocks exist, what problem each solves, and how to choose (including "which kind of storage should the data live in") |
| 04 | Requirements Breakdown: Feature and Non-Feature | How to fully separate, and then recombine, functional and non-functional requirements |
| 05 | A Universal Problem-Solving Framework | A reusable set of steps from entities to architecture; this is where actions get formally turned into APIs |

Cross-cutting topics like estimation, trade-offs, and communicating through diagrams don't get their own articles; they're folded into requirements (04), the framework (05), and the practice problems that follow.

**The practice segment (06-16)** walks through concrete problems end to end, recreating an actual interview conversation: the interviewer asks, the candidate answers, and every train of thought, sticking point, and correction is exposed rather than just handing you a polished final answer. It splits into two tiers.

First, the junior tier (06-10), aimed at 0-2 years of experience, practices nailing down entities, fields, and APIs one piece at a time:

| # | Topic | Focus |
|-----|------|------|
| 06 | Package Locker, Single Station | The purest data modeling: three entities, two layers of functions |
| 07 | Package Locker, City-Wide Network | The same problem scaled up to multiple stations: concurrent reservations, async eviction |
| 08 | Package Locker, Open Platform | Scaled up again to a platform: geo search, offline consistency, multi-party reconciliation |
| 09 | Splitting Expenses With Friends | Back to a simpler tier: modeling plus a bit of settlement math |
| 10 | Subscription Tracking and Billing Alerts | Scheduled jobs and notifications: periodic scans, reliable delivery |

Then the mid-to-senior tier (11-16), aimed at 2-5 years of experience, with the focus shifting from modeling up to systems. Article 11 is a transition piece, and after that each problem leans on a different system-level focus:

| # | Topic | Focus |
|-----|------|------|
| 11 | Leveling Up to System Design | Transition piece: where mid-level questions should put their attention, and how to talk about it |
| 12 | Podcast Streaming | Storage and networking: massive large files, global distribution |
| 13 | Scooter-Sharing Operations | Real-time and geo: high-frequency write floods, nearby queries |
| 14 | Support Ticketing System | Integration and state machines: unifying multiple channels, valid transitions |
| 15 | Buy Now, Pay Later | Consistency and finance: strong consistency, idempotency, reconciliation |
| 16 | Live Score Push and Live Comments | Networking and scale: millions of long-lived connections, event fan-out |

**The retrospective segment (17-21)** looks back, stepping away from specific problems to discuss how to turn this whole skill set into instinct, usable in real interviews and real engineering. This part is experience and methodology, not new knowledge:

| # | Topic | Core question |
|-----|------|---------|
| 17 | Practicing With Three Agent Skills | Using three skills, problem generation, tutoring, and mock interviews, to drill repeatedly |
| 18 | Reading What Level the Interviewer Wants | Judging which level of abstraction to answer at, and putting your effort exactly there |
| 19 | Four Moves for the Interview Room | Clarifying, scoping, pacing, and recovering from a stall |
| 20 | Systematically Filling Knowledge Gaps | Using the building-block map as a checklist, instead of patching gaps at random |
| 21 | After the Interview | Growing your answering ability into real engineering judgment |

There's one convention about building block choices. Starting from article 03, whenever we touch on specific technology choices, we'll consistently frame things in terms of **AWS plus mainstream open-source software**. AWS is the most comprehensively covered cloud ecosystem, and mainstream open source keeps the knowledge portable (not locked to a specific cloud vendor). This doesn't mean other cloud vendors are worse, it's just to keep a consistent frame of reference for explanation. If your target company uses GCP, Azure, or an on-prem data center, almost every concept maps over one-to-one.

That wraps up this article's job: making sure you no longer default to thinking "system design = draw a cloud architecture diagram." Starting with the next article, we'll dig into the most abstract level first and get data modeling thoroughly sorted out, including how actions grow out of a model. Formally designing actions into a full set of APIs, and deciding which storage the data should live in, are left for later articles.
