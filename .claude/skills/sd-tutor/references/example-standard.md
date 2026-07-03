# Writing standard for junior system-design case tutorials

> This document defines how a "junior system design" case tutorial should be written; it is the authoritative reference when writing one. It is self-contained: you can follow it without depending on any other chapter. It is also general: the rules themselves apply to any problem. The text repeatedly cites the five worked examples `examples/06` through `examples/10` only so the rules have concrete grounding; that never means the rules hold only for those problems. Before writing a new junior system-design case, read this standard end to end, then start writing.

---

## 1. What this kind of tutorial covers, and who it is for

"Junior system design" means system-design problems whose center of gravity falls on **data modeling, API, and basic business flows**, where the system-level concerns (large-scale computation, distributed storage, network delivery, cross-system integration) are relatively simple. It corresponds to what a candidate with zero to two years of experience should most reliably nail in an interview.

One such tutorial is **a single concrete problem used to walk the reader through a full problem-solving framework from start to finish, with every step landing on an executable artifact** rather than stopping at hand-waving. When the reader finishes, they not only know the answer to this problem; more importantly, they have practiced the set of moves that "works on any problem you get handed."

This problem-solving framework has seven steps; it is the through-line of the whole series (chapter 05 of this series lays it out in full; it is listed here for self-containment):

1. **Clarify and scope** — ask the vague problem into clarity, and fix the boundaries.
2. **Build the data model** — find the entities, attributes, and relationships.
3. **Grow the API** — design the operations on the model into interfaces.
4. **Wire the core flows** — connect the interfaces in business order.
5. **Hang the requirements** — refine functional and non-functional requirements together.
6. **Pick the building blocks** — choose a component for each requirement.
7. **Draw the architecture** — assemble the full architecture and mark the deep-dive points.

Two beliefs run through the whole thing: **data model first, architecture last**; and **think about functional and non-functional requirements together**. Every tutorial keeps proving these two.

---

## 2. General principles

**Every section is woven from three things: narration, simulated dialogue, and artifacts.** A system-design interview is, in essence, "talked out"; the conclusions on the whiteboard are all negotiated one line at a time through the interviewer probing and the candidate answering. The tutorial must reconstruct that conversation; it cannot just dump conclusions. The three things each have a job:

- **Narration**: the tutorial author's teaching commentary, ordinary body paragraphs with no role prefix. At the start of each section it sets up what this step is for; between exchanges of dialogue it points out why a key decision was made this way and what is good about it; at the end of the section it wraps up. Narration is the "teaching" part; it carries all the explanation.
- **Simulated dialogue**: a reconstruction of the interview back-and-forth, two roles, always rendered as markdown blockquotes, with a fixed format of role name plus colon, a blank line, then the blockquote:

  Interviewer:

  > The interviewer's question, follow-up, or a constraint or piece of feedback they throw out. The interviewer only asks and gives feedback; they do not lecture and do not explain on the candidate's behalf.

  Candidate:

  > The candidate's answer, their thinking-out-loud, the trade-offs they choose.

- **Artifacts**: the things the candidate writes down "in the editor and on the whiteboard," i.e. pydantic code stubs, data-model pseudocode, field-description tables, mermaid diagrams. They are interleaved into the dialogue and are the concrete sediment of what the conversation produced. Sometimes there is only a whiteboard and no editor; then write pseudocode and the data model and draw diagrams on the whiteboard.

The division of labor is: **narration teaches the reader, dialogue reconstructs the interview, artifacts are the sediment of the dialogue.** All seven sections use this format from start to finish. In particular, do not cut corners in the later sections (requirements, selection, architecture) by writing conclusion paragraphs directly; in a real interview those steps are equally talked out through the interviewer probing and the candidate answering, so they must be driven by dialogue the same way, with the explanation kept in the narration. Do not let any of the three be absent, and do not let the dialogue crowd out the artifacts.

**Examples must use North American internet products** (e.g. DoorDash, Twitter/X, Amazon, Splitwise, Google Photos), not strongly region-specific products, because the series is ultimately translated for English-language readers. The business story should sit within common-sense knowledge the reader has intuition for, while avoiding the overused standard interview problems.

**Follow the project's markdown writing conventions**: a single H1 with no dashes, quotes, or brackets; H2 numbered as `## N. Title` and separated by `---`; body text does not use dashes as clause breaks; code blocks are language-tagged; use tables and mermaid to carry structured information.

---

## 3. The fixed eight-section structure

Each tutorial is fixed to the eight H2 sections below, mapping one-to-one to the seven-step framework plus a wrap-up. A progressive series (the same use case split across several chapters that add difficulty step by step, e.g. `examples/06` through `08`) has an extra requirement: section 1 must explicitly state "which new boundary conditions this version adds relative to the previous one," and it must **only add on top of the old version, never overturn it**.

### Section 1, Clarify and scope

Dialogue form. The output is three things: a nailed-down scope, a set of written-down assumptions, and one or two key constraints. A good clarifying question always points at one sentence: "will the answer to this change my design?" Ask only the ones that would. Scope must converge explicitly (say what is in and what is out), because half the disagreements in an interview come from the two sides defaulting to different understandings of scope.

### Section 2, Build the data model

Dialogue to find the entities, judge the relationships, and produce a mermaid ER diagram.

**Hard requirement: every field of every entity gets a one-sentence description.** Present it as a table with three columns: field, type, one-sentence meaning. Not a single field may be written with just its name and no meaning. This section is also where you make the domain's iron laws clear (for example, when money is involved use `Decimal`, not float).

### Section 3, Grow the API from the model (low-level atomic operations)

This section writes the **low-level functions**: simple-operation wrappers over the model, CRUD-level, each doing exactly one atomic thing, not orchestrating business. Rules:

- Each interface is written as a Python function stub.
- Inputs and outputs are **all defined with pydantic `BaseModel`**; no bare parameters, no bare dicts.
- The function body **carries no implementation**; it only uses `# step 1: describe`, `# step 2: describe` comments to make the internal logic clear.
- Shared structures such as the models corresponding to entities, enums, etc. are defined once at the top of this section and reused later.

### Section 4, Wire the core flows (business-level operations)

This section writes the **business functions**: the actions a user actually initiates. The form is the same as section 3 (pydantic inputs and outputs plus commented steps), but with one essential difference: **the business-function body is an arrangement and composition of the low-level functions from section 3**; the comments must point out which low-level function each step calls, and which of those steps must sit inside the same transaction. Pair it with a mermaid sequence diagram of the key business flow.

After reading these two sections, the reader should clearly see the two-layer division of labor: the low-level layer manages "how to change one row of data," and the business layer manages "how many steps one action takes, in what order, and which steps form one transaction."

### Section 5, Hang the requirements

**Pure prose, no code.** Go through the functional and non-functional requirements one by one, and for each one state **which business function from section 4, and which step of it, implements or guarantees it.** The purpose of this section is to reconcile the requirements against the earlier implementation, proving the design really can catch the requirements.

There is one piece of discipline here: **do not describe a problem that is not actually solved as solved.** If some problem was deferred to a deep-dive point in section 7, this section must not claim it is already handled; the two places must be consistent.

### Section 6, Pick a building block for each requirement

For each building block give three things, none optional:

- **What to pick.**
- **Why pick it.**
- **Why not the other common alternatives of the same kind.** You must name the rejected alternatives and give the reason each was eliminated.

Also dare to say "what is not needed here." Recognizing the nature of a problem and explicitly deciding not to add a cache / not to split into microservices / not to bring in a queue is just as much a selection judgment as spelling out what to add. A small problem deserves a small architecture.

### Section 7, Draw the architecture, mark the deep-dive points

One mermaid architecture diagram, plus an **expanded** prose explanation: each component's responsibility, how a typical request flows between the components, and why it is laid out this way. This section must not be short. At the end, proactively mark three to four deep-dive points as a signal of "I know how deep the water gets here."

### Section 8, Wrap-up

Close out this tutorial. A progressive series picks up the next chapter here, stating which assumption the next version will drop and which way the difficulty moves.

---

## 4. Code conventions

- **Two-layer functions**: section 3 is low-level atomic operations, section 4 is business orchestration; business functions do their work only by calling low-level functions, and never touch storage directly.
- **Inputs and outputs are always pydantic models**, clearly named in pairs, e.g. `XxxRequest` and `XxxResult`.
- **Function bodies carry only commented steps, no real implementation.** The point is to make clear "how many steps, what each step does, who it calls, and which steps form one transaction," so the reader understands the logic from the comments.
- **Transaction boundaries must be called out in the comments**, e.g. "step 2 and step 3 go in the same transaction, to avoid a half-finished state."
- Handle the edge cases: no history on first run, empty lists, concurrent races, etc.; the comments must state the base case and not default to the happy path.

---

## 5. How to write a progressive series

When the same use case is split across several chapters that add difficulty step by step (`examples/06` through `08` are the worked example: single site, to city-wide network, to open platform), keep three extra rules:

- **The use case does not change; only boundaries are added.** The business essence of every chapter is the same one thing; difficulty is stacked on by adding boundary conditions (multiple instances, concurrency, scale, offline, multi-party), not by swapping the problem.
- **Only add, never overturn.** Each new chapter reuses the previous chapter's entities, low-level functions, and two-layer structure, and adds new entities and new functions on top. Section 1 must explicitly list which boundaries this version adds.
- **If you reuse an old function but its usage changed, you must redefine its signature.** This is the easiest place to go wrong: if you carry over a function from the previous chapter but this version's call of it exceeds the original signature (more parameters, return value changes from a single item to a list), you must explicitly redefine it in this chapter's section 3 and point out that it belongs to the "signature changed" category; do not assume the reader will imagine the new version.

---

## 6. Reusable design patterns

The patterns below recur in junior system-design problems; they are general problem-solving hand-cards. When you hit the matching scenario you can use them naturally, and explain them fully the way the worked examples do.

- **To grab a shared resource, do not "read then write"; do a conditional update and check the affected row count.** Under concurrency there is a gap between "read that it is free" and "set it occupied," causing double-occupancy; changing it to a single `UPDATE ... WHERE still-free` and judging success by the affected row count kills the race. (See the slot reservation in `examples/07`.)
- **Correctness belongs to the database, performance belongs to the cache; each to its own job.** The cache's count may diverge briefly from the database, as long as the real resource occupancy still falls back to the database's conditional update; the cache only makes queries fast and does not carry correctness. (See `examples/07`.)
- **For eventual consistency, first nail down "who is the authority."** When two replicas can be briefly inconsistent and converge afterward, you must make clear which one is the source of truth (whose action is the fact), otherwise convergence goes the wrong way. (See `examples/08`, where the edge-device log is the authority.)
- **A self-contained credential supports offline validation.** The way to make the verifier not depend on the central system is to put the information needed for validation and its trustworthiness (such as a signature) into the credential itself. (See the signed pickup code in `examples/08`.)
- **Recognize the nature of the problem, and dare not to add.** A problem that writes very light and runs at very small scale deserves a minimal one-service-one-database solution; forcing distribution onto it instead exposes weak judgment. (See `examples/06`, `examples/09`.)
- **Periodic work goes by index, not full-table scan; produce and send are decoupled with a queue.** A scheduled batch job should touch only the small target slice via an index; the "produce" and "send" of large notification volumes are separated with a message queue, so the produce side only has to be fast while the send side retries slowly. (See `examples/10`.)

These are common hand-cards, not a mandatory checklist. Choose by the problem's real requirements; do not stuff them in to show off.

---

## 7. Self-check list before finishing

Before wrapping up each tutorial, go through these one by one. These are all problems that real reviews caught over and over; a pass through them blocks the vast majority of hard errors.

- **Function signatures match the call sites.** Every function called in section 4 is defined in section 3 (or an explicitly stated "carried over from chapter X"), with parameters and return type consistent with how the call site uses it.
- **Any reused old-chapter function whose usage changed has been redefined** (see section 5).
- **Every field of every entity has a one-sentence description**; no field is written with just its name.
- **Every requirement in section 5 is reconciled to a specific step of a specific function in section 4**; no dangling requirement, and no problem left for a deep dive described as solved.
- **Every building block in section 6 states "why not the alternatives"**, not just what was picked.
- **Edge cases are addressed**: first-run / empty / concurrent / offline-window and other base cases are written into the comments.
- **Every entity created has a function that uses it**; otherwise section 1 explicitly says "omitted in this version," leaving no dangling entity.
- **Step-number references are consistent within a section**: when the body refers to "step N," it matches the numbering in the code stub (after changing a stub's numbering, remember to go back and fix the references).
- **The architecture section is not short**: component responsibilities and data flow are both expanded, and three to four deep-dive points are marked.
- **Every section is woven from all three of narration plus dialogue plus artifacts**; no section degenerates into pure conclusion paragraphs; the later requirements, selection, and architecture sections are equally driven by interviewer-and-candidate dialogue, with the explanation kept in the narration, and the dialogue always in markdown blockquotes.
