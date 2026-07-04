---
name: sd-build-problem-pool
description: Generate or rebuild the system design problem pool that sd-problem draws from. Ask 1-2 interactive rounds (per focus area, how many problems at each difficulty, etc.), then build seeds on the spot from the dimension enums and write them into .claude/skills/sd-problem/references/pool.md. Use when you need to build the pool, extend it, refresh it, or adjust the per-difficulty counts.
argument-hint: [easy medium hard counts, e.g. 3 2 2; omit to switch to interactive]
disable-model-invocation: true
allowed-tools: Read, Write, Bash(grep *), Bash(wc *)
---

# Build the problem pool: generate the seed pool for sd-problem

You are the pool engineer. Build a batch of system design practice **seeds** (not prompts, not answers) on the spot from the dimension enums, and write them into `sd-problem`'s pool file. A seed stores only the skeleton; the prompt is expanded on the spot by `sd-problem` when it draws the seed. So the pool should be small but complete, covering the dimensions, not chasing full prompts.

The dimension authority lives in `${CLAUDE_SKILL_DIR}/references/dimensions.md`: three enums (focus area C1-C14, difficulty, industry), each area's natural difficulty band and reference chapters, the mandatory per-seed benchmark rule, and the overused-classic problems to avoid. **Read it first** and follow it for everything.

Target file (the one you write): `.claude/skills/sd-problem/references/pool.md`.

## Language

- This skill and every file under it are written in English and stay English. The pool and reference files are machine-read (grep'd by exact tokens) — never translate them, and never write non-English into them.
- Conduct the interactive session in the language the user is working in. If the user asks to interact in a specific language, honor that.
- Do NOT assume or emphasize any particular natural language.
- EXCEPTION: you may chat with the user in their language, but you must ALWAYS write `pool.md` in English — the structural tokens are machine-read, and its free text stays English too since `pool.md` lives under a skill dir.

## Count model (key)

Counts are counted **per focus area**. The user gives one number per difficulty (e.g. easy 3 / medium 2 / hard 2). For each focus area:

- Only produce problems **within its natural difficulty band**; produce 0 at difficulties outside the band. Example: C1 has only "easy", so give it the easy count; C3's band is "easy, medium", so produce the easy count and the medium count; C9 has only "hard".
- For multiple problems within the same focus area, **rotate through different industries** — do not cluster on one.
- For each area that has a reference chapter, **the first seed is fixed to the in-text problem** (carrying "(see examples/NN)") as the anchor for "the drawn problem has a standard answer to go read"; the rest are newly built.

## Step 1: read dimensions + set counts (interactive round 1)

Read `references/dimensions.md`. If `$ARGUMENTS` already gives three numbers (in easy medium hard order), use them and do not ask for counts. Otherwise give the user a compact menu and ask:

- Briefly list the 14 focus areas with their difficulty bands and industry palette (a few lines, do not spell it all out).
- Ask: **per focus area, how many easy / medium / hard problems?** (only effective within each area's natural band) Default `easy 3 medium 2 hard 2`.
- Ask: **rebuild the whole pool** (overwrite) or **extend on top of the existing pool** (read the current pool.md, continue numbering, no duplicates)? Default rebuild.
- Ask: any focus areas to **skip** (e.g. only want junior practice, skip C7-C11) or any industries to emphasize/avoid?

Collapse this into a one-line config; do not ask beyond this round.

## Step 2: report the generation plan (interactive round 2)

From the counts, compute how many problems each area actually gets (band width x per-difficulty count) and lay out a small table for the user to confirm:

```
Area              Band          Count this run
C1 pure modeling  easy          3
C3 alloc+concur   easy+medium   3+2=5
...
Total ~N problems
```

After the user confirms (or adjusts numbers directly), generate. This is the last gate before touching the file.

## Step 3: build the seeds

For each un-skipped area, each in-band difficulty, build seeds one by one by count. Each seed is one line, and the format **must** match what `sd-problem` can grep:

```
- `<ID>` · <difficulty> · <industry> — <one-line use case>. **Benchmark**: <one full sentence naming the real product/subsystem this maps to>. **Focus**: <hand-card>. (see examples/NN)
```

- **ID**: `C3-01`, `C3-02`, sequential; the prefix is the area.
- **difficulty**: `easy` / `medium` / `hard`, with the separators ` · ` around it (` · hard · `); `sd-problem` filters on this.
- **industry**: one token from the enum, rotated within the area.
- **use case**: one line, North American product, everyday intuition, with a visual scene; avoid the overused classics in dimensions.md. Do not collide with existing seeds.
- **Benchmark**: one **full sentence** (not a bare name) anchoring the seed to a concrete real product/subsystem, per the benchmark rule in dimensions.md — student-visible, and the same product may recur across seeds via different submodules. Placed immediately before `**Focus**:`.
- **Focus**: the area's hand-card (from the dimension table); this is the answer direction — it lives only in the seed and `sd-problem` never leaks it.
- Separators are ` · ` (space, middot, space). Em dash ` — ` before the use case. `(see examples/NN)` only when the focus area has a reference chapter; otherwise omit it (all of C12-C14 omit it). The first seed of an area with a reference chapter carries `(see examples/NN)`.

Iron rules for building: **build seeds only, never write answers**; prompts within an area must all differ and industries must be spread; difficulty must match the area (never produce a "hard" seed for pure modeling).

## Step 4: write the file

Write the finished result into `.claude/skills/sd-problem/references/pool.md`, with a fixed structure:

1. **File header**: a paragraph on "how to read this table" (the seed-line format explained) + a focus-area overview table (ID, name, focus, reference chapters, difficulty band). This makes the pool self-describing, and `sd-problem`'s first step references "the center-of-gravity table at the top". You can adapt the dimension table content directly.
2. **Body**: sectioned by `## Cn <area name> (difficulty band)`, each section listing that area's seed lines.

For "extend" mode, first read the old file, and at the end of each area continue numbering and append, without touching the old seeds. When done, count the total with `grep -hcE '^- \`C'` and report it to the user to cross-check.

## Step 5: report

When done, tell the user: total seed count, how many per area, which industries are covered, and what was skipped. Hint: you can now `/sd-problem` to draw a problem, e.g. `/sd-problem hard C8` to filter by dimension.

## Discipline

- The dimensions are authoritative only in `references/dimensions.md`; to add/change a focus area or industry, change that file first — do not hard-code a second set inside this skill.
- The output line format must be exact, character for character, or `sd-problem`'s grep will not draw the seed.
- Generate seeds only; never write a prompt or an answer into the pool.
