# Leveling Up to System Design: How Focus and Communication Change

> This is a turning-point chapter in the practice section — it doesn't cover a specific problem, it covers a gear shift. The five problems in chapters 06 through 10 practiced what junior candidates most need to nail down: carefully working out entities, fields, and APIs. That's the home turf of someone with 0-2 years of experience. Starting from the next chapter, the problems target people with 2-5 years of experience, where data modeling and APIs are assumed to already be second nature, and the center of gravity shifts up to system design: how compute is arranged, where data lives, how requests flow, and how multiple systems fit together. This chapter doesn't teach a new component — it teaches something more fundamental: once you're handed a mid-level problem, where should your attention go, and how should you talk about it. Before we walk into problems 12 through 16, let's get the gear shift right first.

---

## 1. Two Crash Scenes First

The most common failure when moving from junior to mid-level isn't "not knowing" — it's "putting effort in the wrong place." Let's look at two whiteboard scenes first; you'll probably recognize yourself in one of them.

The first candidate gets a problem: "Design a photo backup service." He immediately starts drawing tables: what fields does the User table have, what fields does the Album table have, what fields does the Photo table have — reciting them field by field, even earnestly debating "how long should a username be allowed to be." Twenty minutes go by, the whiteboard is packed with table schemas, and the interviewer cuts in: "I get all that — where are you going to store hundreds of millions of photos, and how does a user overseas view them quickly?" He freezes, because all his time and energy went into the wrong part. This is **being too slow where he should have been fast**.

The second candidate goes the other way. He knows this problem is supposed to be about "scale," so he opens with a string of buzzwords: "Add a cache here, throw in a message queue here, use object storage, put a CDN in front, break it into microservices." It sounds impressive, but the moment the interviewer asks "how exactly do you dedupe these photos, where's the hash stored, what happens if an upload gets cut off halfway," he can't answer, because he never actually thought through the data and flow underneath. This is **being too vague where he should have been concrete**.

These two crashes — one who can't come down to earth, one who can't rise above it — are actually the same underlying problem: **they don't know where to focus on a mid-level problem, and they don't know how to communicate their trade-offs to the interviewer**. This chapter is dedicated to solving exactly these two things.

---

## 2. An Analogy: Junior and Mid-Level Look at Different Parts of a House

To understand why the focus shifts, it helps a lot to picture "designing a system" as "building a house." The pieces of a system map neatly onto the pieces of a house:

| Piece of the system | Maps to in a house | What it answers |
|-------------|-----------|-----------|
| Data model | Floor plan | What rooms are there, how do they connect |
| API | Each room's door | How do you get in and out of each room |
| Compute | Plumbing, wiring, and load-bearing structure | What keeps the house standing, how it runs |
| Storage | Foundation and warehouse | Where things go, how much fits |
| Networking | Water/sewer pipes, the road out front | How things get in, how they get shipped out |
| Integration | How it connects to neighboring houses and city utilities | How this house connects to outside systems |

Here's the key point. **On junior problems, the interviewer is mainly checking whether you can draw the floor plan and the doors** — that is, the model and the API. Whether the rooms are clearly divided, whether the doors open sensibly — that's foundational skill, and that's what chapters 06 through 10 practiced.

**On mid-level problems, the interviewer assumes you already know how to draw rooms.** They stop staring at the floor plan and instead ask: this house needs to hold a million people — can your plumbing and wiring handle it (compute)? Where do you put all this stuff, does it even fit (storage)? How does a resident overseas get things quickly (networking)? How does this building connect to the payments building next door, the logistics building down the street (integration)?

So the shift in focus really comes down to one sentence: **junior looks at the floor plan, mid-level looks at the plumbing, load-bearing structure, and connectivity.** It's not that the floor plan stops mattering — a house without rooms obviously doesn't work — it's that it becomes the part you're "assumed to know, and should cover quickly," while the spotlight moves to the items after it.

Keep that sentence in mind — everything below is just unpacking it.

---

## 3. "Only Cover the Important Parts" Means Prioritizing, Not Skipping

The last section said the model and API should be "covered quickly." Beginners most easily misread those two words as "skip it entirely." That's not it. **The complete floor plan still has to be fully formed in your head — you just only speak the load-bearing walls out loud.** The picture can't be incomplete; the talking can be trimmed.

How do you trim it? Take "photo backup" as an example and look at exactly how the data model part should be covered.

You should have the complete model in your head: User, Album, and Photo entities, with Photo carrying a pile of fields — storage address, file hash, thumbnail status, capture time, geolocation, file size, upload time, and so on. A junior answer would recite every one of these fields. A mid-level answer only calls out three:

- **File hash**: used for deduplication — if two people upload the same viral image, you only store it once. This directly shapes how storage gets designed.
- **Storage address**: the photo lives in object storage, and this field points to it. This directly ties into distribution and networking.
- **Thumbnail status**: the original is huge, but list views need a small preview, so the thumbnail has to be generated asynchronously in the background after upload. This directly leads into an async pipeline.

Once you've named these three, stop, and wave off the rest in one sentence: "the rest is routine metadata like capture time, location, and file size — I won't go into those."

Why exactly these three, and wave off the rest? Because there's only one criterion: **will this field later pull on some system design decision.** If yes, name it, because it's the seed of the "system" conversation to come; if not, lump it together and wave it off, since spelling it out would only dilute the point. A table makes it clear:

| Field | Does it pull on the system? | How to handle it |
|------|------------|---------|
| File hash | Yes, determines the dedup approach | Name it, as the seed for storage design |
| Storage address | Yes, determines distribution | Name it |
| Thumbnail status | Yes, leads to async transcoding | Name it |
| Capture time, location, size | No, just stored as-is | Wave off with "routine metadata" |

The same logic applies to the API. Photo backup has a pile of endpoints — upload, download, create album, rename album, delete photo — and you only spend real time on "upload" (which touches large files, dedup, async work) and "list albums" (which touches pagination, CDN), then wave off the rest with "the rest are standard CRUD." **The standard for deciding what to expand versus wave off is identical to the one for fields: will it later surface a system-level difficulty.**

---

## 4. Breaking "System" Down Into Four Pieces You Can Answer One by One

Beginners find the term "system design" vague because it's too large and gives no obvious entry point. In reality, an interviewer's follow-ups almost always land on the same four spots. Once you memorize these four, "talking about the system" stops being a fog and becomes four concrete questions you can answer one at a time.

We'll keep using the house analogy, paired with shadows you've already seen in chapters 06 through 10 — you'll find they're not unfamiliar.

**Compute: who does the work, synchronous or asynchronous, what happens when it can't keep up.**
Like a house's plumbing and wiring — does it run all the time, or only when needed. On mid-level problems you need to answer "why split this step into its own service," "why push this action to the background," "how do you add machines when a peak hits." You've actually already seen early versions of this: chapter 07 handed "expiring stale packages" off to a background scheduled job, and chapter 08 routed delivery peaks toward idle stations to shave off load — those are entry-level moves in this same layer.

**Storage: which kind of storage the data lives in, how hot and cold data are separated, whether it all fits.**
Like the things in your home — stuff you use daily goes within arm's reach (cache), occasional-use items go in a cabinet (primary database), things unused for years get boxed up in the basement (archive). Mid-level problems need you to answer "why does this data go in a relational database rather than object storage," "does this heavily-read slice need a caching layer." Chapter 08's assignment of a storage home for each entity, and chapter 10's indexing of scanned fields, are early versions of this.

**Networking: how a request comes in, how it goes out, how a person far away gets it fast.**
Like the water/sewer pipes and the road out front. A user taps once, the request passes through a load balancer, a gateway, a cache, and finally comes back with data — that whole path is networking. Large files and long distances are especially demanding here: a user in Tokyo trying to view a photo you stored in the US will be slow unless you do something about it. Chapter 08's nearest-station recommendations and CDN distribution are the start of this.

**Integration: how this house connects to other houses.**
This is the biggest addition mid-level problems bring compared to junior ones, and it's the most worth discussing. Real systems are rarely a single service that does everything — usually, one business action has to be relayed across several systems. Say you place an order: it passes through the order system, inventory system, payment system, and logistics system in sequence. Mid-level problems need you to answer "what do these systems use to talk to each other," "what happens to the whole transaction if one step in the middle fails," "how do you make sure everything reconciles across systems." This kind of **business-process-level integration** is a level above designing a single API, and it's the centerpiece of several problems from 12 through 16.

Put these four into a pocket checklist and run through it mentally the moment you get a problem:

| Dimension | One-line summary | Everyday analogy | What interviewers commonly ask |
|------|-------|---------|-----------|
| Compute | Who does the work, sync vs. async, how to scale | How the plumbing/wiring runs | Why split a service, why go async, how to survive peak load |
| Storage | Which kind of storage, hot/cold tiering | Arm's reach / cabinet / basement | Why this storage type, do you need a cache |
| Networking | How requests come and go, how to be fast at a distance | Pipes and the road out front | How to serve large files, what to do across regions |
| Integration | How it connects to other systems | Connecting to neighbors, city utilities | How systems talk, what happens on failure, how to reconcile |

You don't need to cover all four fully on every problem, but you should be able to scan across them, judge which one or two are the centerpiece of this particular problem, and then deliberately steer toward those.

---

## 5. Say the Trade-off Out Loud — Don't Let Silence Take the Blame

Knowing how to trade off isn't enough — you need the interviewer to **know that you're trading off on purpose**. This is the step beginners most easily miss, and the consequence is the most unfair one: you deliberately rushed through the model, but the interviewer assumes you don't know it and simply missed it. **A compression you don't say out loud gets read as an omission.** So the following few lines are worth just as much as any technical point.

Before you start modeling, declare your level of detail up front:

> I'll move quickly through the data model — I'll only call out the core entities and key fields, and I won't recite every detail — so we can save time for the system design part.

This sentence does one job: **it tells the interviewer in advance that "I'm about to go fast, and it's on purpose."** With that groundwork laid, when you skip a bunch of fields afterward, they won't read it as an omission — just as you having a sense of pacing.

Once you've named the core endpoints, proactively group the rest:

> These two are the core endpoints; the rest are standard CRUD, and I won't go into them unless you'd like me to look at one closely.

The elegance here is **handing the choice back to the interviewer**. You've made clear both "I know there are other endpoints, they're just not important" and given them an opening: "then walk me through delete." Whether they take it or not, you come across as someone with a clear picture.

When you steer the conversation toward the system, proactively call out the centerpiece:

> I think the crux of this problem is storage and distribution — I'd like to dig into those two first and move quickly through the rest of the architecture. Does that work for you?

This is **grabbing the wheel**. By proactively stating where you think the hardest part of this problem lies, you're telling the interviewer "I understand where the difficulty is" — which itself is a signal of seniority, and much stronger than being chased through the problem question by question.

Finally, after drawing the architecture, proactively flag where to dig deeper:

> There are three spots worth digging into here: deduplication, async transcoding, and CDN cache-miss handling. I find dedup the most interesting, so I can start there, or you can point me at a direction.

This sentence **demonstrates both breadth and depth simultaneously**: you name three difficulties in one breath (breadth), then proactively drill into one of them (depth), while still handing the choice back to the other side. Whether the interviewer lets you continue or redirects you somewhere they'd rather look, either way you stay in control.

The common thread across these four lines is really just one thing: **put the prioritization decision you've made in your head out in the open, and keep handing the choice back.** Master this, and you'll come across as composed and in control, rather than chased around by the questions.

---

## 6. The Same Problem, Two Answers Side by Side

Putting everything together, look at the difference between how a junior and a mid-level answer open "design a photo backup service." Note that the ER diagram in both candidates' heads is actually identical — the entire difference is **how much they talk about it, and where they put the weight**.

| | Junior answer (0-2 years) | Mid-level answer (2-5 years) |
|---|-----------------|------------------|
| Opening | Lists User/Album/Photo fields one by one, draws the ER diagram | Names three entities and three key fields in one line, waves off the rest |
| API | Defines inputs/outputs for upload, download, create album, delete photo one by one | Only covers upload and list-albums, rest is "standard CRUD" |
| Focus | Almost entirely on the model and API, eating up most of the time | Model and API wrapped up in five minutes, then pivots into the system |
| Main battlefield | Basically meets the bar once the ER diagram and endpoints are done | Storage tiering, async transcoding, CDN distribution — takes up thirty minutes |
| Interviewer's impression | Solid fundamentals (good enough for junior) | Knows how to find the important part, can go deep (what mid-level needs) |

One sentence to sum up this table: **junior lays the foundation brick by brick in front of you; mid-level explains the foundation in one sentence and takes you straight upstairs to look at the load-bearing walls and the wiring.** What you need to practice across problems 12 through 16 is exactly this "going upstairs" move — spending the time and effort you save on the genuinely hard parts upstairs.

---

## 7. Summary

This chapter had no code and no architecture diagram, but it's a watershed for the whole series. Before it, chapters 06 through 10 taught you to lay a solid foundation for junior problems; after it, chapters 12 through 16 take you up to build the system on top of that foundation.

The essence of the gear shift comes down to three lines worth remembering:

- **Go fast where you should go fast**: for the model and API, only speak the load-bearing walls, wave off the rest in one line.
- **Go deep where you should go deep**: pick out this problem's centerpiece among compute, storage, networking, and integration, and dig hard into it.
- **Say what needs to be said**: use a line or two to lay your prioritization decisions out in the open, and keep the pacing in your own hands.

With these three in hand, we move into the next chapter's first mid-to-senior-level problem. From here on, you'll notice the data model gets thinner and thinner while the system gets thicker and thicker — and the seven-step framework from chapter 05 hasn't changed at all, it's just that how much effort each step gets has been reallocated.
