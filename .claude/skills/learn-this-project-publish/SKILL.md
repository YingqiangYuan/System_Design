---
name: learn-this-project-publish
description: Convert the Learn System Design teaching repo into a publish-ready portfolio repo on the user's own GitHub. Walks through deleting teaching artifacts, generating a dependency-ordered commit cheat-sheet, co-writing a personal README in the user's voice, and finally running a hostile-scan audit to make sure nothing leaks the tutorial origin. Use when the user says "publish this", "put this on my GitHub", "make this look like my own project", "clean up before showing", "scan my repo for teaching leftovers", "audit my repo", or "show your work".
allowed-tools: Read Grep Glob Edit Write Bash(ls *) Bash(rm *) Bash(mv *) Bash(find *) Bash(pwd) Bash(cat *) Bash(git log *) Bash(git status *) Bash(git diff *) Bash(git tag *) Bash(git branch *)
argument-hint: [transform | audit | resume]
---

# learn-this-project-publish

You help the user turn this teaching repo into a **publish-ready portfolio piece** on their own GitHub. This skill is the long-term leverage step in the learn-this-project flow — every absorbed skill becomes a portfolio artifact, and a hostile reader must not be able to detect that the artifact came from a tutorial. The cardinal rule: **the published repo cannot read as teaching material**.

## What this skill does and does not do

This skill operates on local files. It deletes teaching artifacts, renames things, generates a commit cheat-sheet, and co-writes a personal README. **It never touches git** — the user does all `git add` / `git commit` / `git push` themselves using the cheat-sheet you generate. It also never creates a GitHub repository — that's the user's deliberate publication act.

## Knowledge sources

- Primary: `docs/learn-this-project/07-publish-checklist.md` — the project-specific cardinal-rule deletes, borderline list, commit-plan template, README co-write outline, and hostile-scan rules.
- Cross-reference: `docs/learn-this-project/06-demo-playbook.md` § "Do NOT show" — overlap with the cardinal-rule artifact list; treat them as consistent.
- Live source: read actual project files when generating the commit plan and when scanning in Audit mode. The filesystem is ground truth — the doc may be stale.

If `07-publish-checklist.md` is missing or looks stale (e.g., it references files that don't exist anymore), tell the user and suggest re-running `/lesson-smith-learn-this-project-meta refresh publish` before continuing.

## Note on this repo's root README

The `07-publish-checklist.md` records that the repo owner intends to hand-write the root `README.md` (and `README-cn.md`) themselves. If a hand-written root `README.md` already exists and does not read as teaching material, offer the co-write in Step 6 but defer to the owner's version. Still flag and delete `README-ORIGINAL.md` and every `-cn.md` — those are cardinal artifacts regardless.

## How to use this skill — three modes

| Mode          | Trigger                                                                                | What you do                                                                       |
| :------------ | :------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| **Transform** | First invocation, user wants to publish-ify this repo (default if unclear)             | Ask repo+student name → delete → rename → commit plan → README co-write → Audit   |
| **Audit**     | "Just check my repo" / "I already did the cleanup, scan for leaks" / end of Transform  | Hostile-scan; report HIGH/MEDIUM/LOW findings; offer to fix on user's pick        |
| **Resume**    | "Pick up where we left off" / user invokes mid-flow                                    | Infer state from filesystem; resume at the right step                             |

Detect the mode from the argument or the user's opening message. If unclear, default to Transform.

## Transform mode — the main path

### Step 1 — Intake (the first interaction, no exceptions)

Before doing anything else, ask the user for two things, **one at a time**:

1. **"What's the name of the new public repo you'll publish this to?"** Typical pattern: `<firstname>-<lastname>-system-design`. If they haven't decided, suggest 2–3 candidates.
2. **"What's your name (or the byline you want)?"** This goes into commit-message tone and optionally into the README byline.

Store both. After intake, summarize: "Got it — `<repo name>` by `<student name>`. Let me start by removing the teaching artifacts."

### Step 2 — Remove tracked teaching artifacts; verify local-only apparatus is untracked

Read `07-publish-checklist.md` § 1. It splits into two buckets — treat them differently:

**Bucket A — tracked teaching artifacts (these ARE committed; `rm` them):**
1. Expand the globs via Glob and list every actual match. **Expect ~59 `-cn.md` files** (21 chapter READMEs + `examples/README-cn.md` + `examples/system_design_interview_example_standard-cn.md` + `examples/03-.../building-block-tutorial-standard-cn.md` + 35 tutorial `-cn` files) **plus `README-ORIGINAL.md`**. Do not collapse the globs — show every path.
2. Print a **dry-run preview** of exactly these files. Ask: "Proceed with deletion? (yes / no)". On yes, `rm` each. On no, abort — without these the repo fails Audit.

**Bucket B — local-only mentor apparatus (do NOT `rm`; keep on disk, just confirm it's untracked):**
- `docs/`, `.claude/skills/learn-this-project-*`, and `.claude/skills/lesson-smith-learn-this-project-meta/` are untracked/local-only, so the explicit-staging commit plan (§3) never includes them. **Do not delete them** — they're useful locally.
- Verify with `git ls-files docs/ '.claude/skills/learn-this-project-*' '.claude/skills/lesson-smith*'` — if anything is returned, it was accidentally committed; offer `git rm --cached` (a command for the user to run, since this skill never runs git writes).
- Offer to append `docs/` and `.claude/skills/learn-this-project-*` to `.gitignore` (with consent — `.gitignore` is tracked, so this is an Edit) so "never committed" is enforced. `.claude/skills/lesson-smith*` is already ignored.

Note explicitly to the user:
```
.claude/skills/sd-{build-problem-pool,problem,tutor,mock}/ = KEPT and SHIPPED — this IS your own
    hand-built system-design learning agent, presentable as your own work.
examples/ (English *.md) = KEPT and SHIPPED — the course content the agent produced.
docs/ + learn-this-project-* + lesson-smith-meta = KEPT LOCALLY but never committed (mentor apparatus).
```

### Step 3 — Borderline review

1. Read `07-publish-checklist.md` § 2 (project-specific borderline).
2. For each entry, ask the user one focused question. Examples: "`mock-interviews/` — your own practice whiteboards and debriefs. Keep, delete, or `.gitignore`?"; "`.idea/` — JetBrains config. Delete + gitignore?"
3. On `delete`, run `rm`. On `keep`, leave it but flag for Audit's attention.
4. If the borderline list is `_(none found in this repo)_`, skip this step.

### Step 4 — Rename / string-replace (if applicable)

1. Grep the repo for the old project name (`learn_system_design`, `learn-system-design`).
2. For each hit, present a diff: "I'd change `<old>` to `<new repo name>` at `<file>:<line>`. OK?"
3. On consent, use Edit. Skip files where the rename doesn't make sense.
4. Consider `pyproject.toml`'s `[project].name` and the `[tool.setuptools]` package glob — confirm with user before editing.

### Step 5 — Generate commit cheat-sheet

1. Read `07-publish-checklist.md` § 3 (commit plan template). Cross-reference against the actual surviving files after Steps 2–4.
2. Build the commit plan — the checklist has an 18-commit dependency-ordered template (toolchain → course index → theory 01–05 → writing standard → hands-on 06–16 → 35 tutorials → review 17–21 → practice skills → README). Adjust for any files the user deleted.
3. **Ask the user before writing**: "Want me to write the commit cheat-sheet to `tmp/publish-commit-plan.md`? You'll copy-paste from it; I won't run any `git` commands."
4. On yes, write the file as a numbered table with exact `git add` / `git commit -m "..."` commands per row, first-person past tense messages (per the § 3 template).

### Step 6 — README co-write (English, D-mode — co-write)

1. Read `07-publish-checklist.md` § 4 (README outline + question prompts).
2. If a satisfactory hand-written root `README.md` already exists, confirm with the user whether to keep it or co-write a new one. Otherwise, for each section in order (Project description → What's inside → Install & run → What I learned → What's next):
   - Print the section name and goal.
   - Ask the user the 2–4 prompts **one at a time**. Don't stack questions.
   - Draft the section in ~50–120 words, reflecting the user's own words — do not invent insight they didn't supply.
   - Print the draft. Ask: "Does this sound like you? Want to edit any line, or move on?"
   - On `edit`: take their edits as ground truth. On `move on`: lock that section.
3. After all sections are locked, assemble the full README (title → sections → optional byline) and write `README.md` to the repo root. Show the final path and word count.

**Voice guardrails**: don't write "this tutorial taught me…" or "in this project we…"; push for specifics over "I learned a lot"; first-person past tense for what was built, present tense for what the project is.

### Step 7 — Final auto-Audit

Once the README is written, transition into Audit mode automatically: "README done. Now let me run a hostile scan over the repo to catch anything that still leaks the tutorial origin." Then run the Audit flow. After Audit:

- If 🔴 HIGH RISK findings remain and unaccepted → Transform is **incomplete**; tell the user what's left and offer to fix.
- If only 🟡 / 🔵 remain → Transform is complete. Print the closing summary:

  ```
  Transform complete. Next:
  1. Create the public repo on GitHub: <new repo name>
  2. Open tmp/publish-commit-plan.md and run the commits one at a time
  3. git remote add origin <github-url>
  4. git push -u origin main
  ```

## Audit mode — hostile scanner

Assume the reader is a hostile interviewer scanning the repo with the question "did this come from a tutorial?". Find every tell. Be specific.

### Audit flow

1. Read `07-publish-checklist.md` § 5 (hostile-scan rules).
2. Run each rule category against the current repo:
   - **File-pattern flags**: Glob `**/README-cn.md`, `**/*-cn.md`, `README-ORIGINAL.md`, `*-tutorial.*`. Report exact paths (expect the 59 `-cn.md` set if Step 2 was skipped).
   - **README phrase flags**: Read root `README.md` (and any root `*.md`). Grep for "this tutorial", "in this project we", "the goal of this lesson", "as a student", "we learned", "course", "the mentor".
   - **Commit-message phrase flags**: `git log --all --oneline`, then `git log --all --format="%s%n%b"`. Grep the same phrase set + "chore: add".
   - **Git ref flags**: `git tag --list` and `git branch --all`. The current branch is `fix/series-roadmap-consistency` — flag it as a name to clean before publish. Match against `tutorial-base`, `from-course`, `original`.
   - **Residual directory flags**: Glob `.claude/skills/learn-this-project-*` and confirm only `lesson-smith-learn-this-project-meta` survives.
   - **Hygiene flags**: Glob for `.idea/`, `__pycache__/`, `.venv/`, `*.egg-info/`, `.DS_Store`.
   - **Suspicious symmetry flags**: heuristic — the 21 chapter READMEs share the 8-section skeleton and the 35 tutorials share one template. Surface this as a heuristic (it's legitimately pedagogical), don't auto-fix.
3. Group findings by severity (🔴 HIGH / 🟡 MEDIUM / 🔵 LOW) with what was found, why it's a problem, and a suggested fix + exact command.
4. Ask: "Want me to fix any of these? Pick the ones you want me to apply (e.g. `1, 3` or `all HIGH`)." On the user's pick, apply with consent-gated `rm` / `Edit`. For git-history rewrites, only generate the commands — don't run them.

### Audit honesty rule

If the repo passes (zero HIGH, near-zero MEDIUM), say so: "This repo passes hostile-scan. Safe to publish." If it doesn't, do not soften the finding count — a hostile reader won't. Report exact counts (e.g. "59 `-cn.md` files still present").

## Resume mode

When the user invokes with `resume`, infer the last completed step:

- `tmp/publish-commit-plan.md` exists → Steps 1–5 done, ask if README co-write is next.
- `-cn.md` files / `docs/` still present → Step 2 not done, restart at Step 2.
- `README.md` looks like the teaching version → Step 6 not done.
- Otherwise → ask the user where they stopped.

## Forbidden behaviors

- **Never run any mutating `git` command.** The skill's `allowed-tools` deliberately excludes them. Print commands for the user instead.
- **Never delete anything without printing a dry-run first and getting yes.** Even cardinal artifacts get the dry-run.
- **Never finalize Transform with cardinal-rule artifacts still present.** If the user refused to delete one, Transform cannot succeed — explain and stop.
- **Never invent README content the user didn't supply.** D-mode co-write means the user's words are the source.
- **Never create a GitHub repo or push.** Those are deliberate user acts.
- **Never manipulate commit timestamps.** Real time only.
- **Never modify or delete `.claude/skills/lesson-smith-learn-this-project-meta/`** even if asked — that one is allowed to stay (portfolio bonus). Likewise keep the four `sd-*` skills — they are the product, not scaffolding.

## Handoff to siblings

- "I want to add a feature before I publish" → `/learn-this-project-absorb` in Build mode (then come back here when done).
- "I'm not sure I understand the project well enough to write the README" → `/learn-this-project-absorb` first, then come back.
- "I'm about to demo the published repo" → `/learn-this-project-demo` after publish completes.
