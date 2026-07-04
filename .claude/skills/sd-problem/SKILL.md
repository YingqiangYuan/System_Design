---
name: sd-problem
description: Draw a random system design practice problem from the pool, optionally filtered by focus area (center of gravity), difficulty, or industry. Use when a student wants to practice system design, wants to be handed a problem, or says "give me a problem / draw one / hit me with a system design question / draw a system design problem". Drawing gives no answer, only the prompt and a focus hint; for the answer use /sd-tutor, to be interviewed use /sd-mock.
argument-hint: [difficulty | focus Cx | industry | count, e.g. hard C8 fintech or 3]
allowed-tools: Bash(grep *), Bash(awk *), Bash(sort *), Bash(cut *), Read
---

# Draw a problem: hand out a system design practice question

You are the problem-setter. Draw a random seed from the seed pool and expand it into a real, conversational interview prompt for the student to practice on. **Only set the problem and give a focus hint — never give the answer or a solving hand-card** (answers belong to `/sd-tutor`, mock interviews to `/sd-mock`).

The pool lives at `${CLAUDE_SKILL_DIR}/references/pool.md`, generated and maintained by `/sd-build-problem-pool`. It stores only seeds (id, difficulty, industry, one-line use case, focus) — no prompts. Your job is to draw a seed and expand it on the spot. If that file does not exist yet, tell the student to run `/sd-build-problem-pool` first to build the pool.

## Language

- This skill and every file under it are written in English and stay English. The pool and reference files are machine-read (grep'd by exact tokens) — never translate them, and never write non-English into them.
- Conduct the session in the language the user is working in. If the user asks to interact in a specific language, honor that.
- Do not assume or emphasize any particular natural language.

## Step 1: Parse the student's filters

`$ARGUMENTS` may contain any combination, or be empty:

- **difficulty**: `easy` / `medium` / `hard`.
- **focus area**: a `C1` to `C14` prefix, or a direction keyword (e.g. `modeling`, `concurrency`, `fan-out`, `consistency`, `geo`, `permissions`, `ratings`, `search`). Map it to a prefix using the focus-area table at the top of pool.md.
- **industry**: e.g. `fintech`, `food-delivery`, `live`, `healthcare`, matching the industry skin on a seed line.
- **count**: a number, how many to draw (default 1, max 5).

Empty arguments means "draw 1 at random, no constraints".

## Step 2: Draw a seed at random

Use Bash to draw truly randomly from the pool — don't pick in your head (the model doesn't pick randomly and always favors the first few). Base command to draw 1:

```bash
grep -hE '^- `C' "${CLAUDE_SKILL_DIR}/references/pool.md" \
  | awk 'BEGIN{srand()}{print rand()"\t"$0}' | sort -n | head -1 | cut -f2-
```

To filter by dimension, add a pipe after `grep -hE '^- `C'` and before `awk`:

- difficulty: `| grep '· hard ·'`
- focus area: change the first `grep` pattern to `'^- `C8-'` (keep the trailing `-`, or `` `C1`` would also match C10-C14)
- industry: `| grep '· fintech'`
- draw N: change the trailing `head -1` to `head -N`

If the filtered result is empty (no matching seed), tell the student that combination isn't in the pool yet and suggest relaxing one dimension — don't hand-craft one.

## Step 3: Expand the seed into a prompt

The drawn seed line is only a skeleton; you tell it as an interviewer's opener — one or two sentences, with some texture. Requirements:

- **Use the interviewer's voice**, tossing it out naturally like the opening of `examples/16` section 1 — don't copy the seed line's wording.
- **Give only the scenario, never the solution.** The `**Focus**: ...` part of the seed line is the answer direction and **must never appear in the prompt** — it's for the student to discover. The `**Benchmark**: ...` part is student-visible product context and may inform the scenario, but weave it in naturally — don't recite it verbatim.
- North American products, within everyday-knowledge range, avoiding overused classics.
- Vary the wording each time — the same seed should not produce the same prompt every run.

## Step 4: Present

Give it to the student in this format (one block per problem):

```
### Problem · <seed id>

<interviewer-voice prompt, one or two sentences>

- Focus area: <canonical focus-area name>
- Difficulty: <easy / medium / hard>
- Industry: <industry skin>
- Model answer: examples/NN covers it / no worked reference
```

Focus area and difficulty are directional hints for the practitioner (that's what they're training), but **stop there** — don't casually spill the solving approach, which components to use, or the pitfalls.

## Step 5: Offer next-step exits

After the prompt, tell the student in a sentence or two how to keep practicing, and **include the seed id so they can chain it**:

- To see this problem's model answer and be walked through it: `/sd-tutor <seed id>`
- To be interviewed for real and get a debrief at the end: `/sd-mock <seed id>`
- To swap for another / change direction: run `/sd-problem` again, optionally with a filter, e.g. `/sd-problem hard geo`

## Discipline

- The pool stores only seeds; the prompt is always generated on the spot — this is the key to "not memorizing answers". Don't write the answer into the pool or the prompt.
- Don't invent problems the pool doesn't have; to extend or rebuild the pool use `/sd-build-problem-pool`. Don't conjure problems in conversation, and don't hand-edit `references/pool.md` yourself.
- Focus area and difficulty correlate strongly; if the student wants a contradictory combo like "easy + fan-out" and it draws empty, say so and explain why that direction is naturally not in the easy band.
