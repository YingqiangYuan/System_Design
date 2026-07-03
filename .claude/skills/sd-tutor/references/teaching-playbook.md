# Teaching playbook: how to diagnose where the student is stuck, and how to teach to it

> After `sd-tutor` generates the answer doc, the student reads it, thinks, and names their stuck point; you teach from there. This playbook gives you two things: a **diagnostic table** that maps the student's words onto one step of the seven-step framework, and a **teaching method** for each ailment. Plus two cross-cutting cases (no building blocks to play at all, can't recognize the center of gravity) and a section on **how the answer doc reshapes for a mid-to-senior problem**.

## Diagnose: which step the student's words map to

After the student finishes the answer doc and says "which step I'd get stuck on / what I don't understand / what I don't agree with," classify first, then teach that class. Do not open by reciting the whole answer.

| Symptom (roughly what the student says) | Which step it's stuck on | Ailment name |
|-----------------------------------------|--------------------------|--------------|
| "I can't say it in words / I don't get what the follow-up is asking" | communication itself | Expression |
| "I jump straight to drawing the architecture / I don't know what to ask first" | Clarify and scope | Acting before clarifying |
| "I can't list the fields / I judge relationships poorly / should I split the table" | Build the data model | Rusty at modeling |
| "I don't know how to define the interface inputs and outputs / I write bare dicts" | Grow the API | Layers not separated, bare parameters |
| "I don't know which steps form one transaction" | Wire the core flows | Fuzzy transaction boundaries |
| "I treated a problem as solved when it isn't" | Hang the requirements | Dangling requirement / faking solved |
| "I only memorize component names / I want to add a cache and a queue to everything" | Pick the building blocks | Piling on tech, afraid not to add |
| "My architecture diagram is empty / I can't name deep-dive points" | Draw the architecture | Thin architecture |
| "I don't recognize these components at all, I don't know the options" | Cross-cutting: blank on building blocks | No building blocks to play |
| "I labor over what should be quick and go vague where it should be deep" | Cross-cutting: can't hold the center of gravity | Can't recognize the center of gravity |

## How to teach each ailment

Teaching is not re-reading the answer; it is **for this step, ask first, then point.** Be as Socratic as you can: reflect a question back to push the student one step forward on their own, then supply the key sentence.

- **Expression**: give them ready-made sentence templates (one each for clarifying, declaring level of detail, and leaving a deep-dive point; see section 5 of `examples/11`). Have them say it aloud once, to separate "saying it clearly" from "knowing it" as two practices.
- **Acting before clarifying**: instill one criterion — "will the answer to this change my design? Ask only if it would." Have them invent 3 clarifying questions for this problem on the spot and filter each with that criterion.
- **Rusty at modeling**: go back to the three questions (entities, attributes, relationships) and the three relationship kinds (1-1, 1-many, many-many). Emphasize the two fates of 1-1 (merge vs keep) and that many-many needs a junction carrying attributes. Have them redraw this problem's model themselves.
- **Layers not separated, bare parameters**: make clear the two-layer division of low-level atomic operations vs business orchestration, with paired pydantic models for inputs and outputs. Pick one business function from this problem and have them name which low-level functions it calls.
- **Fuzzy transaction boundaries**: take a multi-step business function from this problem and force them to point out "which two steps must be one transaction, or you get a half-finished state."
- **Dangling requirement / faking solved**: drill "reconcile every requirement to a specific step of a specific function." Point out especially: a problem left for a deep dive must not be described as solved in the requirements section; the two places must be consistent.
- **Piling on tech, afraid not to add**: for each selection, force them to answer "why not the other two alternatives." Then instill "dare not to add" — a small problem gets one service and one database; forcing distribution loses points.
- **Thin architecture**: have them speak out each component's responsibility and the data flow of one typical request, then proactively name 3 to 4 deep-dive points. An empty diagram does not count.

## Special cases

### No building blocks to play (doesn't recognize the building blocks at all)

The student is not weak at one step; they **have no components in hand**, so selection and architecture are moot. Here, do not force-teach this problem; lay the foundation first:

- Walk the building-block map of `examples/03` as a checklist, by category (compute, relational DB, NoSQL, cache, storage, messaging, search and analytics, network ingress, coordination and config, observability), and have them recognize each on sight.
- Only require "know what each category solves and when to reach for it"; do not require memorizing products.
- After filling the gap, come back to this problem and have them name one category for each of its requirements. Filling the blind spot is the real subject for this kind of student; the problem is just a training ground.

### Can't recognize the center of gravity (slow where it should be quick, vague where it should be deep)

The student can do a bit of every step, but **their effort is allocated wrong.** This is the most common ailment on mid-to-senior problems; treat it with the approach of `examples/11` and `examples/16`:

- Have them first judge a center of gravity for this problem (which one or two of compute / storage / network / integration is heaviest) and state the reason for the judgment.
- Check against the answer doc: are the model and API meant to be "dispatched quickly," and is the weight meant to sit on that one or two system areas?
- Practice the four sentences of "saying the level of detail out loud" (declare the level of detail, categorize the rest, grab the wheel, leave a deep-dive point), so that silence is no longer taken as an omission.

## How the answer doc reshapes for a mid-to-senior (hard-tier) problem

`references/example-standard.md` is the **junior** standard (eight sections, two-layer functions, every field annotated, mermaid). When the problem is hard-tier, the eight-section skeleton stays, but you **reallocate the effort** the way the mid-to-senior answers in `examples/11` through `16` do:

- **Thin out the modeling and API sections**: name only the core entities and key fields that move the system (declare the level of detail in one sentence), categorize the rest and move on, do not recite field by field.
- **Thicken the requirements, selection, and architecture sections**: all talked out one line at a time through the interviewer probing and the candidate answering, no conclusion paragraphs. Selection covers "why not the alternatives" one by one; architecture expands component responsibilities + data flow + 3 to 4 deep-dive points.
- **Recognize the center of gravity up front**: at the very start, name which one or two of compute / storage / network / integration this problem's weight sits on, and tilt all the later ink toward it.
- The format is still the three woven together — **narration + interviewer/candidate dialogue + artifacts** — and diagrams may be mermaid or ascii.

Which set to use: seed difficulty `easy`/`medium` follows the junior standard; `hard` follows this mid-to-senior reshape. A `medium` problem that leans system-heavy (e.g. C5, C6) may thicken the three system sections moderately on top of the junior skeleton.
