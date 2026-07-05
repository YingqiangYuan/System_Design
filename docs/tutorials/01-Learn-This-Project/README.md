# Learn System Design: a course you can actually absorb

This repo teaches one thing: **system design** — how to take a vague, open-ended prompt ("design an expense-splitting app for friends", "design a real-time live-score push system for a sporting event") and turn it, step by step, into an architecture that holds up at real-world scale. It isn't about memorizing solved problems; it's about building the reflex to *reason any unseen problem all the way through yourself*. The course itself lives under `examples/` (21 chapters: theory + ten hands-on problems + interview review), plus four agent sparring partners you can run immediately (`/sd-problem`, `/sd-tutor`, `/sd-mock`).

This README teaches you **how to learn this repo** — using the six interactive skills below to go from "read it" to "own it", and finally to a portfolio piece on your own GitHub.

## What is this — the methodology in 30 seconds

This is a "learn-this-project" repo: a small, deliberately-scoped codebase that teaches one vertical skill end-to-end. The point isn't to ship the code — it's to **absorb** the skill by running it, reading it, being able to defend every design choice, and finishing with a portfolio version on your own GitHub.

Six interactive skills make up the process:

- **`/learn-this-project-absorb`** — on-call mentor for the repo. Multi-mode: Orient (gives you the map + a `files to READ` vs `files to RUN/DO` split), Context-dive (you bring a spot, it unpacks it), Next-step, Build (helps you extend the repo). It's a mentor, not a curriculum — use it when you need help, not as something to sit through linearly.
- **`/learn-this-project-quiz`** — discussion-style Q&A. Each answer is scored against the 3-part standard: **where to look + what + why**. A factually correct one-liner doesn't pass. Two modes: the pre-written bank (a lower-bound check) and open-ended (you name a topic, it generates fresh questions).
- **`/learn-this-project-elevate`** — what's beyond this repo's current state. For each upgrade direction it walks you through current state → senior target → alternatives → prerequisite knowledge, and **converges into a concrete starter deliverable** you can hand back to Absorb's Build mode to actually build.
- **`/learn-this-project-interview`** — a full-project mock interview with pushback. Tests whether you can defend the work to a stranger.
- **`/learn-this-project-demo`** — script your live walk-through; the highest-value part is the "don't show teaching artifacts" cardinal-rule list.
- **`/learn-this-project-publish`** — convert this teaching repo into a portfolio version on your own GitHub. Deletes teaching artifacts, generates a commit cheat-sheet for you to copy-paste, co-writes your README in your own voice, finishes with a hostile-scan audit.

**Recommended order**: absorb → quiz → elevate → interview → demo → publish. The skills are mentors on call — invoke when you need orientation, context, or help. Not a curriculum to follow linearly.

> One easy mix-up: `/sd-mock` interviews you on a **system-design problem** (whiteboard + debrief) — that's course content. `/learn-this-project-interview` interviews you on **this project itself**, as a portfolio piece. Different tools.

## What's in this repo

```
learn_system_design/
├── examples/                       the course (21 chapters, read in order)
│   ├── README.md                   index + reading guide (start here)
│   ├── 01-05                       theory: three levels → data modeling → building blocks → requirements → the 7-step framework
│   ├── 06-10                       hands-on · beginner: modeling + API (Practice 1-5)
│   ├── 11                          gear-shift chapter: junior → mid thinking
│   ├── 12-16                       hands-on · advanced: full system design (Practice 6-10)
│   ├── 17-21                       review: interview craft + interview-to-engineering
│   ├── system_design_interview_example_standard.md   the writing standard (8-section skeleton)
│   └── 03-.../tutorials/           35 building-block deep-dives (reference on demand)
├── .claude/skills/
│   ├── sd-problem / sd-tutor / sd-mock / sd-build-problem-pool   the four practice skills
│   └── learn-this-project-*        this set of six learning skills (what you're using)
├── docs/learn-this-project/        the knowledge base (source for the six skills; also human-readable)
├── mise.toml / pyproject.toml      toolchain (Python 3.12 + uv)
└── CLAUDE.md                       project conventions (examples always use North American apps)
```

`examples/` is what you **read**; the four `/sd-*` skills are what you **run** — draw a problem with `/sd-problem`, self-test with `/sd-mock`, check the model answer with `/sd-tutor`. A seed id (like `C13-01`) chains one problem across all three: `/sd-problem C13-01` → `/sd-mock C13-01` → `/sd-tutor C13-01`.

## Tech stack and setup

This is a **content + agent-skills** repo — there's no service to run and no runtime dependencies (`pyproject.toml` has `dependencies = []`). The toolchain only exists to keep the environment uniform:

- **Python 3.12**, versioned by **mise**, with **uv** for the virtual environment.
- From the repo root:

  ```bash
  mise install          # install the tools mise declares (Python 3.12, uv, gh, claude)
  mise run venv-create  # uv venv → .venv/
  mise run inst         # uv sync --all-extras
  ```

- To actually *use* the course, all you really need is a Claude Code session open at the repo root so `.claude/skills/` is in scope — then read the chapters and type the `/sd-problem`, `/sd-mock` slash commands.

## Recommended learning flow

Walk **absorb → quiz → elevate → interview → demo → publish**, but remember they're mentors, not a curriculum — reach for them when you're stuck or need direction:

1. **`/learn-this-project-absorb`** — run Orient for the map and the read/run lists; return in Context-dive with a specific chapter or concept.
2. **`/learn-this-project-quiz`** — clear the floor in Bank mode (a 10-question round with no ⚠️ / ❌), then drill weak topics in open-ended mode.
3. **`/learn-this-project-elevate`** — explore one or two upgrade directions (e.g. add a cross-session learning ledger to `/sd-mock`, or actually build one of the designed systems), converging on a concrete starter deliverable.
4. **`/learn-this-project-interview`** — run a full mock session; take the three weak-spot questions back to quiz / absorb.
5. **`/learn-this-project-demo`** — rehearse at least the 5-minute version; walk the "do NOT show" list.
6. **`/learn-this-project-publish`** — convert the repo into a portfolio artifact when you're done.

## Publish: turn it into a portfolio artifact

When you're done, `/learn-this-project-publish` (Transform mode) converts this teaching repo into a portfolio version on your own GitHub. It walks you through:

- Removing the genuinely-tracked teaching artifacts (every `-cn.md` and `README-ORIGINAL.md`), then generating a dependency-ordered commit cheat-sheet you copy-paste yourself (the skill never runs git for you).
- Co-writing a fresh `README.md` in your own voice.
- A final hostile-scan audit to confirm nothing leaks the tutorial origin.

The cardinal rule is just one line: **don't be detectable as a teaching project**. The four `/sd-*` skills and the English `examples/` chapters are the core you can present as your own work — provided you've genuinely absorbed them and can defend every design choice.

## What mastery looks like

When you can take a prompt you've never seen and drive it, via the seven-step framework, from clarifying scope all the way to a defensible architecture; when you can read the level of abstraction an interviewer actually wants; when you can carry a full `/sd-mock` alone and understand the debrief; and when you can reach fluently between recurring patterns like conditional update, define-the-authority, and idempotency — that's when you've stopped "reading a course" and made the "I can reason any problem through" framework part of your muscle memory.
