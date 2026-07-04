# Requirements Breakdown: Thinking Through Functional and Non-Functional Requirements Together

> This is the fourth article in the "Learn System Design" series. The first three articles covered what system design is (01), how to build a data model and derive actions (02), and what building blocks exist (03). Before stitching these into a complete problem-solving framework (the next article, 05), requirements deserve their own deep dive. That framework has two steps dedicated to requirements: "clarify and scope" at the start, and "attach requirements" in the middle. This article unpacks those two steps: how to dig functional requirements out of a one-line problem statement, how to systematically lay out non-functional requirements, and why the two categories must be considered together.

---

## 1. Why This Step Is So Easy to Skip

When you get a system design question, the first instinct is usually to start drawing immediately. Article 01 already covered this: it's the old habit of narrowing system design down to "stack some building blocks." But even once you've accepted "data model first," there's an even earlier trap: **skipping requirements and jumping straight into modeling**.

The problem statement is just one sentence: "design an XX." There's barely any information, so many people default to a pile of assumptions they aren't even aware they're making, and start listing entities. It's only when the interviewer follows up with "how many users does this need to support," "does it need multi-device login," "how long does historical data need to be retained," that you realize the model you built is standing on sand.

This is exactly the step requirements solves. It clears up two vague things: **what the system should actually do** (functional requirements), and **how well it should do it** (non-functional requirements). Article 01 gave an equation: system design equals the functional layer plus the quality layer. Functional requirements are the input to the functional layer; non-functional requirements are the input to the quality layer. This article's job is to turn that equation from a slogan into an actionable process.

---

## 2. Functional Requirements: Digging Out What the System Should Do From One Sentence

Functional requirements answer "what capabilities should the system provide." The raw material is usually just one sentence, so the first step isn't writing requirements, it's **asking questions**.

### Clarify and Scope

A question like "design a food delivery system like DoorDash" can unfold into three or four entirely different systems once you dig in. Before you start designing, you need to pin down the scope with a few key questions. The questions people typically ask fall into three categories.

The first category is **users and roles**. Who's using this system? A delivery platform like this has at least three roles: customers, restaurants, and drivers. Designing just the customer's ordering flow versus designing for all three sides differs in scope by several times over.

The second category is **the core scenario**. What's the one thing this system absolutely can't do without? For a food delivery platform, the core is the "order to delivery" main path; everything else, reviews, promo codes, loyalty points, are branches hanging off that main path.

The third category is **boundaries and scale**. Should payment be in scope? Should cross-city delivery be in scope? Is daily active users ten thousand or a hundred million? The answers to these questions directly determine the magnitude of the non-functional requirements later.

The output of clarifying is a **coarse-grained feature list** plus a set of **explicitly written-down assumptions**. Assumptions must be stated explicitly, because half of all disagreements in an interview come from the two sides silently having different default understandings of scope.

### Separating Core Features From Extended Features

Once you've dug out a pile of features, you can't spread your effort evenly. You need to rank them by importance, and the most common approach is a three-tier breakdown.

| Tier | Meaning | Example for a food delivery platform |
|-----|------|--------------|
| Core (Must have) | The system doesn't work without it | Browse restaurants, place an order, pay, driver accepts the order, deliver |
| Important (Should have) | Affects the experience, but can be skipped for now | Real-time order tracking, reviews, promo codes |
| Extended (Nice to have) | A nice bonus, usually left as a deep-dive topic | Loyalty program, smart recommendations, group ordering |

The point of ranking is that you never have enough time in a system design interview. The only safe order is to design the core path thoroughly first, then expand outward as time allows. Getting hung up on how promo codes stack at the very start, while the core order-placement flow is still unfinished, is a classic case of putting the cart before the horse.

---

## 3. Non-Functional Requirements: How Well the System Should Perform

Once functional requirements have made clear "what to do," non-functional requirements (NFRs) describe "how well to do it." Article 01 listed an NFR table; this section lays it out fully and adds how to quantify each dimension.

| Dimension | The question it addresses | How to quantify it |
|-----|-----------|---------|
| Performance | How low is the latency, how high is the throughput | P99 latency in milliseconds, QPS, TPS |
| Scalability | Can it still hold up at 10x the users | Whether it can scale horizontally, single-node ceiling, scaling curve |
| Availability | How much downtime is allowed per year | How many nines (99.9% is roughly 8.7 hours of downtime per year) |
| Consistency | When does data across nodes become consistent | Strong consistency vs. eventual consistency, tolerable convergence delay |
| Security | How is auth handled, how is sensitive data protected | Authentication method, encryption scope, permission model |
| Cost | How much does it cost per month | Monthly estimate for storage, bandwidth, compute |
| Observability | How do you locate a problem | Key metrics, logs, tracing coverage |
| Compliance | Does it touch any regulatory red lines | Data retention period, privacy compliance, audit requirements |

This table isn't meant to be recited front to back for every problem. Use it as a **checklist**: for every problem you get, quickly scan the eight dimensions and judge which ones matter most for this particular problem. An internal admin dashboard might not care much about availability or cost, but permissions and auditing are a big deal; a consumer-facing flash-sale system has performance and scalability as make-or-break, and can usually live with eventual consistency. **The same table lights up different cells for different problems**, and that's exactly its value.

The availability dimension's "nines" deserve special emphasis. It looks like just a percentage, but it translates into a world of difference in the design. 99.9% means you can afford nearly 9 hours of downtime a year, and a primary-replica setup with a health check is roughly enough; 99.99% leaves only 52 minutes a year, and that forces you into full active-active setups, automatic failover, and rate-limiting/degradation. **One extra nine can double your architectural complexity**, so this number needs to be aligned with the interviewer during the requirements stage, not guessed at on your own.

---

## 4. Functional and Non-Functional Requirements Shape Each Other

Article 01 planted a line: don't build the functionality first and patch in NFRs afterward, because NFRs constrain how functionality gets implemented. This section unpacks that fully, since it's the single thing this article most wants you to remember.

The relationship between the two categories is **bidirectional**.

In one direction, **non-functional requirements reshape how a feature gets implemented**. Take the same feature, "post an update visible to all your followers." At a scale of a few hundred followers, you can just pull the feed fresh at read time. At a scale of tens of millions of followers, to hold up under the performance and scalability targets, you have to switch to fan-out-on-write, pushing the post asynchronously into every follower's inbox at post time. The feature hasn't changed, but a high-throughput NFR target has forced its implementation from "pull at read time" to "push at write time."

In the other direction, **the scope of the feature determines which NFR targets are even feasible**. If you've committed to "transfers must be strongly consistent, money can never be lost," then a performance target of "single-digit-millisecond global latency" becomes very hard to hit at the same time, because strong consistency usually requires synchronous cross-node waiting. If you want both, you either cut scope (say, only guarantee strong consistency within the same region) or relax the target. **Requirements can conflict with each other, and the earlier you catch it the better**, otherwise you discover the contradiction only after the architecture is drawn, and the rework cost is enormous.

It's exactly because of this bidirectional pull that the next article's (article 05) framework designs "attach requirements" as detailing functional and non-functional requirements **together**, rather than as two sequential steps. The diagram below sketches this mutual constraint.

```mermaid
flowchart LR
F[Functional requirements<br/>what to do] -->|scale and scenario determine targets| N[Non-functional requirements<br/>how well to do it]
N -->|targets reshape the implementation| F
F --> A[Architecture and technology choices]
N --> A
A -. exposes new contradictions .-> F
```

---

## 5. Estimation: Translating Non-Functional Targets Into Numbers

Non-functional requirements aren't useful as adjectives alone. "High performance" and "massive storage" don't translate directly into a design; they have to become numbers. This step is called **back-of-the-envelope estimation**: it doesn't aim for precision, only for the right order of magnitude, enough to guide technology choices.

Estimation usually revolves around four quantities: **read/write QPS, storage capacity, bandwidth, and whether a cache is needed**. The method is to start from an assumption about user scale and multiply your way through.

Let's use a URL shortener as an example. Assume: 100 million daily active users, each clicking 10 short links a day on average, with a read-to-write ratio of about 100 to 1.

```text
Read QPS (accessing short links)   ≈ 100M × 10 ÷ 86400          ≈ 12,000/sec
Write QPS (creating short links)   ≈ Read QPS ÷ 100              ≈ 120/sec
Short links stored over 5 years    ≈ 120/sec × 86400 × 365 × 5   ≈ 19 billion records
Each record is about 500 bytes → total storage ≈ 19 billion × 500B ≈ 9.5 TB
```

Once these numbers are calculated, the direction of your technology choices becomes immediately clear. Reads far outnumber writes, which means a cache is a must to absorb reads; the total volume is in the low tens of TB with a simple per-record structure, which means a single key-value store is enough, no need for a complicated relational database; write QPS is only in the low hundreds, which means writes are nowhere near the bottleneck, and the focus should be on the read path. **The point of estimation isn't precision, it's turning "where should the optimization effort go" from a guess into something evidence-based.**

For estimation, it's enough to remember three commonly used magnitudes: a day is roughly 100,000 seconds (86400 rounded), a typical record is a few hundred bytes to a few KB, and a year is roughly 30 million seconds. Everything else is just multiplication.

---

## 6. Walking Through a Problem: A Social Feed System

Three sections of theory later, let's put it all together with one problem. Take the social following-and-liking example from article 02 (User, Post, Follow, Like), and imagine designing a Twitter-like social feed system. Let's walk through what this requirements step looks like on a real problem.

**Clarify and scope first.** I'd first ask three things. On roles: are we only building the regular user side, or also an admin backend? On the core scenario: what's absolutely essential, posting, following, and scrolling the feed, or does it also include direct messages? On scale: what's the daily active user count, and how large can a top account's (a celebrity's) follower count get? After asking, I'd settle on: only the consumer-facing regular user side, with posting, following, viewing the feed, and liking as the core, daily active users estimated at 10 million, and top accounts estimated at tens of millions of followers.

**Then list functional requirements, ranked by priority.** Core features are posting, following/unfollowing, fetching the feed, and liking; important features are comments and reposts; extended features are a recommendation feed, trending topics, and hashtags. Design the core "post to someone else's feed" path thoroughly first, and push everything else to later.

**Light up NFRs against the checklist.** Scanning the eight dimensions, the ones that actually matter for this problem are performance (the feed needs to load fast, targeting a P99 of two to three hundred milliseconds), scalability (reads far outnumber writes, and it needs to scale horizontally), and availability (failing to load the feed is worse than it loading a few seconds late, so availability is a priority). For consistency, it's completely fine if a post takes a second or two to show up in someone else's feed, so eventual consistency is enough; strong consistency isn't required. Security and compliance around content moderation matter too, but can be left as a deep-dive topic for now.

**Do the estimation.** With 10 million daily active users, each posting 1 update and scrolling through 100 posts a day: post write QPS ≈ 10M ÷ 100,000 sec ≈ 100/sec; feed read QPS ≈ 10M × 100 ÷ 100,000 sec ≈ 10,000/sec. The read-to-write ratio is a hundred to one, the same conclusion as the URL shortener above: reads are the clear hotspot, and it has to be handled with caching and feed precomputation.

**Finally, reconcile the conflicts.** There's a classic case of functional and non-functional requirements clashing hidden here. To make the feed load fast (performance), the most direct approach is to fan out a post's content to every follower's inbox at post time; but the moment you hit a top account with tens of millions of followers (which the functional requirements allow to exist), a single post would require ten million writes, and fan-out-on-write blows up on the spot. To satisfy both at once, you split the feature by case: regular users go through fan-out-on-write, while top accounts go through fan-out-on-read (pulled fresh when followers scroll their feed), which is exactly the hybrid push-pull model used by systems like Twitter. Catching this contradiction during the requirements stage saves far more effort than discovering it after the architecture is already drawn.

Walking through this exercise, you'll notice that the output of this requirements step isn't a pile of adjectives, but a set of judgments that directly guide the design: which features come first, which NFRs are make-or-break, roughly how big the system is, and where trade-offs are unavoidable. Handing these judgments off to the next article's problem-solving framework is what gives the architecture its foundation.

---

## 7. Tying This Article Together

Let's pull the method in this article into one clean flow: **first clarify and scope, asking about roles, the core scenario, and scale**; **then list functional requirements and split them into core and extended**; **then scan the eight-dimension NFR checklist and light up whichever dimensions actually matter for this problem**; **then do back-of-the-envelope estimation, turning the dimensions that matter into numbers**; **and finally check whether functional and non-functional requirements conflict, and reconcile it on the spot if they do**.

The output of this mini-flow feeds directly into the framework's later steps: the feature list feeds into data modeling and API design (article 02), and the lit-up NFR dimensions plus the estimation numbers feed into building-block selection and architecture (article 03). Getting this requirements step solid is what gives the technology choices that follow an evidence base, instead of stacking components on a hunch.

That's the last piece of the puzzle for the theory segment. Article 01 calibrated your understanding of system design, article 02 covered data modeling, article 03 covered building blocks, and this article covered requirements breakdown. The next article (article 05) stitches these four together into a universal problem-solving framework, telling you exactly where to start and where to wrap up when you get a new problem. Once the framework is covered, the theory segment ends, and we move into the practice segment, where we'll take a concrete problem and recreate an actual interview conversation (the interviewer asks, the candidate answers), walking through this entire method from start to finish so you can see what each step looks like on a real problem.
