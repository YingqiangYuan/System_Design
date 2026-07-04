# Writing Standard for Junior-Level System Design Example Chapters

> This document defines how to write a "junior-level system design" example chapter, and is the authoritative reference for writing this category of chapter. It is self-contained: you can write to it without depending on any other chapter. It is also general-purpose: the rules themselves apply to any problem; the document repeatedly uses the five chapters from `examples/06` through `examples/10` as illustrations only so the rules have something concrete to point to, never implying the rules apply only to those problems. Before writing a new junior-level system design example, read this standard all the way through first.

---

## 1. What this category of chapter is, and who it's for

"Junior-level system design" refers to system design problems whose center of gravity sits in **data modeling, APIs, and core business workflows**, where the systems-level concerns (large-scale computation, distributed storage, network distribution, cross-system integration) are relatively simple. This maps to what a candidate with 0-2 years of experience most needs to nail in an interview.

A chapter in this category **uses one concrete problem to walk the reader through a problem-solving framework end to end, with every step landing in an actionable artifact**, rather than staying at the level of talk. By the end, the reader should not only know the answer to this specific problem, but more importantly, should have practiced the general motion that works on any problem.

This problem-solving framework has seven steps, and forms the throughline of the whole series (Chapter 05 of this series gives the full treatment; it's listed here for self-containedness):

1. **Clarify and scope** — Turn a vague prompt into a precise one, and draw the boundary.
2. **Build the data model** — Identify entities, attributes, and relationships.
3. **Grow the API out of the model** — Turn actions on the model into interfaces.
4. **Chain together the core workflows** — Connect interfaces in business order.
5. **Hang requirements on it** — Work through functional and non-functional requirements together.
6. **Choose building blocks** — Pick a component for each requirement.
7. **Draw the architecture** — Assemble the full architecture and mark the deep-dive points.

Two beliefs run through the whole thing: **data model first, architecture last**; and **functional and non-functional requirements are considered together**. Every chapter should bear this out.

---

## 2. General principles

**Every section is woven from three things: narration, simulated dialogue, and artifacts.** The essence of a system design interview is that it's talked out, every conclusion on the whiteboard emerges from the interviewer probing and the candidate responding, turn by turn. The chapter needs to recreate that conversation, not just hand over conclusions. The three elements each have their job:

- **Narration**: the author's own teaching voice, plain paragraphs with no role prefix. It sets up what this step is trying to accomplish at the start of each section, breaks in between dialogue turns to explain why a key decision was made and why it's a good one, and wraps up with a summary at the end of the section. Narration carries all the teaching.
- **Simulated dialogue**: recreates the interview's back-and-forth, two roles, always rendered as a markdown blockquote, in a fixed format of role name followed by a colon, a blank line, then the blockquote:

Interviewer:

> The interviewer's question, follow-up, or a constraint/feedback they raise. The interviewer only asks and gives feedback, never lectures, never explains on the candidate's behalf.

Candidate:

> The candidate's answer, their thinking out loud, the trade-offs in the approach they give.

- **Artifacts**: what the candidate writes down on the "editor and whiteboard" — pydantic code stubs, data model pseudocode, a field-description table, a mermaid diagram. These are interleaved between dialogue turns, the sediment where the conversation lands. Sometimes there's only a whiteboard and no editor, in which case pseudocode, data models, and diagrams go on the whiteboard.

The division of labor: **narration teaches the reader, dialogue recreates the interview, artifacts are where the dialogue settles.** All seven sections should use this format throughout, especially don't take a shortcut in the later sections (requirements, component selection, architecture) and just write plain conclusion paragraphs — those steps are just as much talked out between interviewer and candidate in a real interview, and must be driven by dialogue in the same way, with explanation kept in the narration. Don't let any of the three go missing, and don't let the dialogue run so long it drowns out the artifacts.

**Chinese is the authoring source.** The English version is produced later in a unified translation pass; during the authoring phase, only write the Chinese `README-cn.md`.

**Examples should always use North American internet products** (e.g. DoorDash, Twitter/X, Amazon, Splitwise, Google Photos), never products with strong regional specificity, since the series is ultimately translated for an English-speaking readership. Business scenarios should stay within common-sense territory readers have intuition for, while avoiding overused standard interview questions.

**Follow the project's markdown writing conventions**: the H1 must be unique and contain no dashes, quotes, or brackets; H2s are numbered `## N. Title` and separated by `---`; body text doesn't use dashes as sentence breaks; code blocks are tagged with a language; tables and mermaid diagrams carry structured information.

---

## 3. The fixed eight-section structure

Every chapter has exactly the following eight H2 sections, corresponding one-to-one to the seven-step framework plus a summary. Progressive series (the same use case spread across several chapters that escalate in difficulty, like `examples/06` through `08`) have an additional requirement: Section 1 must explicitly state "which boundary conditions are newly added relative to the previous version," and **must only add to the previous version, never overturn it**.

### Section 1, Clarify and scope

Dialogue form. The artifacts are three things: a locked-down scope, a set of written-down assumptions, and one or two key constraints. A good clarifying question always points at one sentence: "Would the answer to this change my design?" Only ask the ones where it would. Scope should be explicitly narrowed (state plainly what's in and what's out), because half of interview disagreements come from the two sides silently assuming different defaults about scope.

### Section 2, Build the data model

Dialogue that surfaces entities, works out relationships, and produces a mermaid ER diagram.

**Hard requirement: every field of every entity needs a one-line explanation.** Present this as a table with three columns: field, type, one-line meaning. Not a single field may be listed by name only with no explanation. This is also the place to spell out domain-specific hard rules (e.g. use `Decimal`, never `float`, for anything involving money).

### Section 3, Grow the API out of the model (low-level atomic operations)

This section writes **low-level functions**: thin wrappers around simple operations on the model, CRUD-level, each doing exactly one atomic thing, with no business orchestration. Rules:

- Each interface is written as a Python function stub.
- Inputs and outputs are **defined entirely with pydantic `BaseModel`**, never bare parameters, never bare dicts.
- Function bodies **contain no implementation**, only comments like `# step 1: description`, `# step 2: description` laying out the internal logic.
- Shared structures for an entity, such as models and enums, are defined once at the top of this section and reused afterward.

### Section 4, Chain together the core workflows (business-level actions)

This section writes **business functions**: actions a user actually initiates. The form matches Section 3 (pydantic input/output plus commented steps), but there's one essential difference: **a business function's body is a composition of the low-level functions from Section 3**, and the comments must specify which low-level function each step calls, and which steps must sit inside the same transaction. Include a mermaid sequence diagram for a key business workflow.

After reading these two sections, the reader should clearly see the two-layer split: the low-level layer handles "how to change one piece of data," the business layer handles "how many steps a single action takes, in what order, and which steps share a transaction."

### Section 5, Hang requirements on it

**Text only, no code.** Go through functional and non-functional requirements one by one, and for each one, state **which step of which business function from Section 4 implements or guarantees it**. This section's job is to reconcile requirements against the implementation, and prove the design actually delivers on them.

One discipline applies here: **never claim a problem is solved when it isn't.** If some issue is deferred to a deep-dive point in Section 7, this section must not claim it's already handled; the two sections must stay consistent with each other.

### Section 6, Choose a building block for each requirement

For every building block, give three things, none optional:

- **What you chose.**
- **Why you chose it.**
- **Why not the other common alternatives in the same category.** You must name the alternatives that lost out and give the reason they were eliminated.

Also be willing to say "this doesn't need anything." Recognizing the true nature of a problem, and stating plainly that you're not adding a cache, not splitting into microservices, not introducing a queue, is just as much a component-selection judgment as saying what you would add. A small problem deserves a small architecture.

### Section 7, Draw the architecture, mark the deep-dive points

One mermaid architecture diagram, plus **expanded** prose covering: each component's responsibility, how a typical request flows between components, and why it's laid out this way. This section should not be short. End by proactively flagging three to four deep-dive points, as a signal of "I know how deep the water gets here."

### Section 8, Summary

Wrap up the chapter. In a progressive series, this section also hands off to the next chapter, stating which assumption the next version will drop and which direction the difficulty goes.

---

## 4. Code conventions

- **Two function layers**: Section 3 has low-level atomic operations, Section 4 has business orchestration; business functions only act by calling low-level functions, never touching storage directly.
- **Inputs and outputs are always pydantic models**, named in clear pairs, like `XxxRequest` and `XxxResult`.
- **Function bodies contain only commented steps, no real implementation.** The point is to make clear "how many steps, what each step does, what it calls, which steps share a transaction," so the reader understands the logic just from the comments.
- **Transaction boundaries must be called out in the comments**, e.g. "step 2 and step 3 are in the same transaction, to avoid a half-completed state."
- Handle edge cases properly: no prior history on first run, empty lists, race conditions, etc. Comments must address the base case; never default to only the happy path.

---

## 5. How to write a progressive series

When the same use case is split across several chapters that escalate in difficulty (`examples/06` through `08` is the reference example: single-site to city-wide network to open platform), keep three additional rules:

- **The use case stays the same; only the boundaries grow.** Every chapter's business is fundamentally the same thing; difficulty is layered on by adding boundary conditions (multiple instances, concurrency, scale, offline operation, multiple parties), not by swapping in a different problem.
- **Only add, never overturn.** A later chapter reuses the earlier chapter's entities, low-level functions, and two-layer structure, adding new entities and functions on top. Section 1 must explicitly list which boundaries are new in this version.
- **If a reused function's usage has changed, its signature must be redefined.** This is the easiest place to get wrong: if a function from an earlier chapter is reused but this version's call to it now exceeds the original signature (an extra parameter, a return value that changes from a single item to a list), it must be explicitly redefined in this chapter's Section 3, and flagged as belonging to the "signature changed" category — never assume the reader will infer the new version on their own.

---

## 6. Reusable design patterns

The following patterns show up repeatedly in junior-level system design problems and are general-purpose moves. Reach for them naturally when the scenario calls for them, and, as the reference chapters do, explain them thoroughly when you do.

- **When contending for a shared resource, don't "check then update"; do "update conditionally, and check the affected row count."** Under concurrency, the two-step "check if free, then mark occupied" has a gap in between that leads to double-booking; replacing it with a single `UPDATE ... WHERE still-free` and using the affected row count to determine success eliminates the race condition. (See the slot reservation in `examples/07`.)
- **Correctness belongs to the database, performance belongs to the cache, each with its own job.** A cached count can be briefly out of sync with the database, as long as the actual resource-occupation logic still falls back on the database's conditional update; the cache is only responsible for making reads fast, never for correctness. (See `examples/07`.)
- **For eventual consistency, decide who's authoritative up front.** Two replicas will be briefly inconsistent; when they reconcile, it must be clear in advance which one is treated as ground truth (whose action counts as fact), otherwise reconciliation can resolve in the wrong direction. (See `examples/08`, where the edge device's log is authoritative.)
- **Self-contained credentials support offline verification.** The way to let a verifier avoid depending on a central system is to embed everything needed for verification, including trust (e.g. a signature), inside the credential itself. (See the signed pickup code in `examples/08`.)
- **Recognize the true nature of the problem, and be willing to not add something.** For a problem that's genuinely lightweight and small in scale, the right answer is a minimal single-service, single-database design; forcing in distributed-systems machinery actually exposes a lack of judgment. (See `examples/06`, `examples/09`.)
- **Periodic jobs should use an index, not a full table scan; decouple production from delivery with a queue.** A scheduled batch job should rely on an index to touch only the small slice of data it targets; for high-volume notifications, use a message queue to separate "producing" from "sending," so the producing side stays fast and the sending side can retry slowly. (See `examples/10`.)

These are common patterns, not a required checklist. Pick based on what the problem genuinely calls for; don't force one in just to show it off.

---

## 7. Final self-check checklist

Before wrapping up a chapter, go through this list item by item. These are all issues real reviews catch repeatedly, and running through this list will catch the vast majority of hard defects.

- **Function signatures match their call sites.** Every function called in Section 4 is defined in Section 3 (or explicitly noted as "reused from chapter X"), and the parameters, return type, and usage at the call site all agree.
- **Reused functions whose usage changed have had their signatures redefined** (see Section 5).
- **Every field of every entity has a one-line explanation**, no field listed by name only.
- **Every requirement in Section 5 is reconciled against a specific step of a specific function in Section 4**, no dangling requirements, and nothing deferred to a deep-dive point is claimed as already solved.
- **Every building block in Section 6 states "why not the alternatives,"** not just what was chosen.
- **Edge cases are addressed**: base cases like first-time/empty/concurrent/offline windows are spelled out in the comments.
- **Every entity that's created has a function that uses it**, otherwise Section 1 explicitly states "out of scope for this version," with no dangling entities left over.
- **Step-number references are consistent within a section**: when the prose references "step N," it matches the numbering in the code stub (remember to update the prose if you renumber the stub).
- **The architecture section isn't short**, component responsibilities and data flow are both spelled out, and three to four deep-dive points are flagged.
- **Every section weaves together narration, dialogue, and artifacts**, none degrade into plain conclusion paragraphs; the later requirements, component-selection, and architecture sections are likewise driven by interviewer-candidate dialogue, with explanation kept in the narration and dialogue always rendered as a markdown blockquote.
