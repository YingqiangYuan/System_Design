# TICKET: System Design — Learning Checklist

[Tutorial](https://github.com/easyscale-academy/learn_system_design-project/tree/01-Learn-This-Project/)

## Objective

Track your progress from "opened a system-design course" to "can reason any open-ended design problem through on your own, defend every choice, and publish a clean portfolio version". Work the six `learn-this-project-*` skills against this repo; use the four `/sd-*` skills as the hands-on practice partners.

## Checklist

### Setup
- [ ] Clone the repo and switch to the `01-Learn-This-Project` branch
- [ ] (Optional) Bootstrap the toolchain from the repo root: `mise install && mise run venv-create && mise run inst`
- [ ] Open a Claude Code session at the repo root and confirm the slash commands are available: `/sd-problem`, `/sd-tutor`, `/sd-mock`, and the six `/learn-this-project-*` skills
- [ ] Draw your first problem with `/sd-problem` and confirm it returns a **prompt only** (no answer) — this is the run-list entry point, per `docs/learn-this-project/01-knowhow-inventory.md`'s read-vs-run split

### Absorb (learn the content)
- [ ] Run `/learn-this-project-absorb` in **Orient mode** for the high-level map and the `files to READ` (the `examples/` chapters) vs `files to RUN/DO` (the `/sd-*` skills) lists
- [ ] Read the theory chapters `examples/01-05` in order, then do the run-list: draw a problem, attempt it, then `/sd-mock` it, then `/sd-tutor` it (the same seed id chains all three)
- [ ] Come back to `/learn-this-project-absorb` in **Context-dive mode** whenever a specific chapter or concept needs unpacking
- [ ] Be able to explain the **three levels of abstraction** (ch01) and *why* the course installs this vocabulary before any technique
- [ ] Be able to explain why the **seven-step framework** builds the data model (step 2) before choosing building blocks (step 6) — the "data-model-first" principle (ch05)
- [ ] Trace at least one **reusable pattern across chapters** and say why it recurs: conditional update (07/13/14), define-the-authority (08/15), or idempotency (06/14/15)
- [ ] Be able to describe the **gear-shift** (ch11): what changes between the beginner block (06-10, thick model + API) and the advanced block (12-16, thin model + thick system)

### Quiz (verify understanding)
- [ ] Run `/learn-this-project-quiz` in **Bank mode** — clear the floor (no ⚠️ partial / ❌ wrong on a 10-question round), where a passing answer engages **where to look + what + why**
- [ ] Use **Open-ended mode** to drill 2-3 topics where you came up shallow (e.g. eventual vs strong consistency, the two-stage fan-out, the seed-pool architecture)
- [ ] (If anything keeps coming up partial, go back to the relevant chapter or analysis doc, then re-quiz)

### Elevate (see what's beyond)
- [ ] Run `/learn-this-project-elevate`, explore 1-2 upgrade directions (e.g. a spaced-repetition ledger over `/sd-mock` sessions, or actually *building* one of the designed systems per the roadmap's `[learner]` axis)
- [ ] **Converge each chosen direction into a concrete starter deliverable** (e.g. "add a `learner_state.json` schema + an append step at the end of the `/sd-mock` flow")
- [ ] (Optional, high-value) Hand the deliverable to `/learn-this-project-absorb` in **Build mode** and actually build the first iteration
- [ ] Note down "next small projects" that interest you

### Interview (pressure-test yourself)
- [ ] Run `/learn-this-project-interview`, complete a full mock session
- [ ] Review the debrief; for the 3 weak-spot questions, return to quiz / absorb and re-cover the gap

### Demo (learn to present)
- [ ] Run `/learn-this-project-demo`, rehearse at least the 5-minute version (headline beat: run `/sd-mock` live, then show a graded debrief)
- [ ] Walk through the cardinal-rule "do NOT show" list (the `-cn.md` files, `docs/`, and the `learn-this-project-*` skills must not appear on screen during the demo)

### Mastery Gate
- [ ] You can answer ~70% of quiz questions to the 3-part standard (where + what + why), not just factually
- [ ] You can survive at least one pushback round per interview question
- [ ] You have a clear list of "what I'd study next" from the elevate session
- [ ] You can deliver the demo without notes, without exposing any cardinal artifact

### Publish (turn it into a portfolio artifact)
- [ ] Decide on a new public repo name (pattern: `<firstname>-<lastname>-system-design-poc`)
- [ ] Run `/learn-this-project-publish` in **Transform mode** — the skill walks you through:
  - [ ] Intake: new repo name + your name
  - [ ] Delete the tracked cardinal teaching artifacts — every `-cn.md` (59 files) and `README-ORIGINAL.md` (skill does this with your consent; `docs/` and the `learn-this-project-*` skills are local-only and stay off git)
  - [ ] Borderline review (your call on each file)
  - [ ] Generate `tmp/publish-commit-plan.md` (your copy-paste cheat-sheet)
  - [ ] Co-write your `README.md` in your own voice (D-mode — it asks, you answer, it drafts, you edit)
- [ ] Verify **Audit mode** returns 0 🔴 HIGH RISK findings before publishing
- [ ] Create the public GitHub repo yourself (skill won't do this)
- [ ] Open `tmp/publish-commit-plan.md` and run the ~17 commits one at a time
- [ ] `git remote add origin <github-url>` and `git push -u origin main`
