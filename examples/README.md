# Learning System Design: A Complete Course from Fundamentals to Interview Mastery

> This is a complete course on system design. It isn't a pile of solved problems — it's a full path: starting from "rethinking what system design actually is," through mastering a general-purpose problem-solving framework, then ten hands-on problems ranging from easy to advanced, and finally converging on interview methodology. Every step comes with an agent you can practice with immediately. This page is the index and reading guide for the whole `examples/` directory.

---

## 1. What a system design interview actually is

A system design interview is when the interviewer hands you an open-ended prompt ("design a friend expense-splitting app," "design a real-time live-score push system for a sporting event"), and over the course of maybe 45 minutes, watches how you turn that vague sentence into a plan that can actually hold up at real-world scale.

What it tests isn't how many component names you've memorized. It's a handful of more fundamental things: can you turn an ambiguous problem into a clearly scoped one, can you grow a data model and an API out of the requirements, can you make reasonable trade-offs among performance, cost, and consistency, and can you clearly explain the reasoning behind every choice. In other words, it tests "given a problem you've never seen before, how do you get started, how do you make progress, and how do you land the plane."

---

## 2. Why this is a foundational skill for a tech career

The ability to write code determines whether you can build one module well. The ability to design systems determines whether you can own an entire system, or lead a whole direction. The more senior you get — senior, staff, architect — the more this skill weighs, whether in interviews or in the day-to-day job. You could say it's the kind of skill that doesn't separate people in the short term, but determines their ceiling in the long term.

It's also highly transferable. The instinct for data modeling, the judgment for choosing the right level of abstraction, the feel for finding balance amid trade-offs — none of that goes away when you switch tech stacks, switch companies, or switch industries. Build it up properly and it pays off across your entire career, which is exactly why it's worth a dedicated course to lay this foundation.

---

## 3. What makes this course different

The common approach to teaching system design is to throw a pile of "model answers" at you and have you memorize them. This course takes a different path: it wants you to genuinely learn how to "work through it yourself," rather than memorize what one particular problem looks like. That shows up in six ways:

- **It has theory**: it opens by calibrating your mental model (Chapter 01), explaining that system design has three levels of abstraction, and correcting the most common misconception — that system design is just drawing architecture diagrams and stacking building blocks — instead of diving straight into components.
- **It has a framework**: it gives you a seven-step problem-solving throughline (Chapter 05), from clarifying scope all the way to drawing the architecture, so that on any new problem you know exactly where to start and where to land, instead of freezing up.
- **Every skill gets fully unpacked**: the building-blocks chapter (Chapter 03) works through common components category by category, by responsibility, plus 35 standalone tutorials on individual components you can dig into whenever you need one.
- **It has hands-on practice**: ten problems from beginner to advanced level, each one recreating a real interview through "interviewer-and-student dialogue + narrated commentary + whiteboard code and architecture diagrams," walking you through that framework end-to-end so you see what every step actually looks like on a real problem.
- **It comes with agent sparring partners**: reading alone won't teach you system design. This course ships with a few slash commands so you can practice against an agent for real: `/sd-problem` draws a random problem, `/sd-tutor` generates a model answer and teaches you up to the point where you get stuck, and `/sd-mock` walks you through an entire mock interview and then debriefs it with you. The moment you finish reading, you can start practicing — and improve fast.
- **It closes with a capstone**: after working through all the hands-on problems, the review section steps back from any single problem and talks about how to prepare efficiently, how to read what depth a question is really asking for, how to systematically close knowledge gaps, and how to turn "interview skill" into real "engineering skill."

---

## 4. Course index

### Theory section (01–05): building the foundation

- [01 Rethinking system design](./01-rethinking-system-design/README.md): calibrate your thinking — system design has three levels of abstraction, and it isn't the same thing as drawing architecture diagrams.
- [02 Data modeling](./02-data-modeling/README.md): find the entities, relationships, and actions hidden in a prompt, and draw an ER diagram — before touching a database.
- [03 The building blocks of system design](./03-building-blocks-of-system-design/README.md): common components organized by responsibility, with a representative product for each category, plus 35 standalone component tutorials.
- [04 Requirements breakdown](./04-feature-and-non-feature-requirements/README.md): how to think through functional and non-functional requirements together, with back-of-the-envelope estimation.
- [05 The universal problem-solving framework](./05-universal-problem-solving-framework/README.md): the seven-step throughline from clarifying scope to architecture — every problem after this follows it.

### Hands-on section · Beginner (06–10): mostly data modeling and API design

- [06 Package locker (single station)](./06-package-locker-single-station/README.md): the simplest form — pure data modeling plus slot assignment, a warm-up problem (Practice 1).
- [07 Package locker (citywide network)](./07-package-locker-network/README.md): adds concurrent reservations and scheduled cleanup, introduces conditional updates, caching, and queues (Practice 2).
- [08 Package locker (open platform)](./08-package-locker-platform/README.md): aggregating multiple carriers, geo-dispatch, eventual consistency for offline lockers (Practice 3).
- [09 Splitting expenses with friends](./09-shared-expense-splitter/README.md): debt modeling plus a minimum-transfer settlement algorithm, and having the nerve to ship one service, one database (Practice 4).
- [10 Subscription tracker](./10-subscription-tracker/README.md): scheduled scans plus notification fan-out, and price-increase detection (Practice 5).

### Transition chapter (11): shifting gears

- [11 Leveling up to system design](./11-leveling-up-to-system-design/README.md): moving from modeling-and-API work to full system design — how your focus and how you talk to the interviewer both need to change.

### Hands-on section · Intermediate/Advanced (12–16): mostly system design

- [12 Podcast streaming](./12-podcast-streaming/README.md): storage plus networking — tiered object storage, CDN distribution, asynchronous transcoding (Practice 6).
- [13 Scooter-sharing operations](./13-scooter-sharing-operations/README.md): real-time plus geospatial — splitting reads and writes under a flood of location updates, geo-queries, unlock concurrency (Practice 7).
- [14 Customer support ticketing](./14-support-ticketing/README.md): integration plus state machines — idempotent multi-channel ticket intake, state transitions, SLA scanning (Practice 8).
- [15 Buy now, pay later](./15-buy-now-pay-later/README.md): consistency plus finance — precise Decimal amounts, idempotent charges, gateway reconciliation (Practice 9).
- [16 Live score push](./16-live-score-push/README.md): networking plus scale — two-tier fan-out, long-lived connections, rate-limiting and aggregating a flood of reactions (Practice 10, the capstone).

### Review section (17–21): methodology and closing the loop

After finishing every hands-on problem, this closing section steps back from any single problem to talk method: how to prepare efficiently without drowning in practice problems, how to read a question to tell what depth it's really asking for, how to control your pacing in the room, how to systematically close knowledge gaps, and how to turn interview skill into real engineering skill.

- [17 Three agent skills to practice with](./17-interview-practice/README.md): use three skills — drawing a problem, walking through a model answer, and running a mock interview — to turn this whole course from something you read into something you practice.
- [18 Reading what level the interviewer wants](./18-reading-the-interviewers-level/README.md): judge which level of abstraction this problem and this role are really asking for, and put your effort exactly there.
- [19 Four in-the-moment moves](./19-clarify-scope-pace-recover/README.md): clarify, scope, pace, and recover — how to run an entire interview smoothly from start to finish.
- [20 Systematically filling knowledge gaps](./20-filling-knowledge-gaps/README.md): use the building-blocks map from Chapter 03 as a checklist, and close gaps systematically instead of by luck.
- [21 After the interview](./21-from-interview-to-engineering/README.md): grow your interview answering skill into real engineering judgment — the interview is a starting point, not the destination.

---

## 5. How to use this course

If you're starting from zero, read the theory section (01–05) in order to build your foundation, then work through the hands-on section problem by problem, practicing along the way with `/sd-problem` and `/sd-mock`. If you already have a foundation and want to jump straight into practice, skim the framework in Chapter 05 and the gear-shift in Chapter 11, then pick whichever hands-on problems interest you, using the agent to find and close your own gaps. Whichever path you take, remember that the point of this course isn't to get you to memorize answers — it's to make that "I can work through any problem" framework part of your muscle memory.
