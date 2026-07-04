# Turn Three Agent Skills into Your System Design Practice Partner

> This is the first article in the review section. Chapters 01 through 16 walked you from how to think about system design, through modeling and technology choices, all the way to more than a dozen real problems. But there's a real gap between reading how someone else solves a problem and calmly walking through a brand new one yourself. There's only one way to close that gap: practice, over and over. This chapter doesn't teach anything new. It hands you a toolkit: three agent skills, paired with a problem bank we've been building all along, that turns this whole course from something you read into something you drill. By the end, you'll have a personal practice partner on call — one that hands you problems, one that walks you through answers, and one that sits across the table and interviews you.

---

## 1. From reading once to practicing on your own

Chapters 06 through 16 were, at heart, demonstrations. We put a problem on the table and walked through it step by step: how to clarify, how to model, how to trace requirements into implementation, how to choose technology, how to draw the architecture. Reading them, you were probably nodding along — yeah, that makes sense, that's the right move here. But nodding along and actually being able to do it are two different things. Whether that whole sequence of moves can run on its own inside your head only shows up once you've actually stood at the whiteboard and tried.

That's the reason these three skills exist. Each plays a different role, and together they form a loop you can run again and again.

The first, `sd-problem`, is the question-setter. It draws a problem for you from the problem bank — randomly, or filtered by the focus area and difficulty you want to practice — but it only hands you the prompt, never the answer.

The second, `sd-tutor`, is the teacher. You pick a problem, and it writes a full reference answer on the spot, in the same format as chapters 06 through 16, then walks you through wherever you get stuck. This is the one that actually explains things.

The third, `sd-mock`, is the interviewer. It gives you a whiteboard, plays interviewer for roughly thirty rounds of back-and-forth, asking but never teaching, then writes you a debrief afterward.

Strung together, the three form the loop below.

```mermaid
flowchart LR
Pool[Problem bank pool.md] --> Problem[sd-problem draws a problem]
Problem --> Try[Work through it yourself first]
Try --> Mock[sd-mock mock interview]
Try --> Tutor[sd-tutor study the answer]
Mock --> Debrief[debrief review]
Debrief --> Tutor
Tutor --> Problem
```

One thing worth keeping in mind: none of this is meant for memorizing problems. The problem bank never stores answers — each entry only gets expanded into a full prompt at draw time, so every draw is a fresh phrasing. What you're practicing isn't the standard answer to any one problem, but the sequence of moves that works no matter which problem you land on. Let's walk through how to use each piece.

---

## 2. Get to know the problem bank first

The foundation of this whole practice setup is a problem bank file at [../../.claude/skills/sd-problem/references/pool.md](../../.claude/skills/sd-problem/references/pool.md). All three skills draw from it. Before you start practicing, it's worth reading through it once — it's plain markdown, so you can just open and read it directly.

> This problem bank gets added to and rebuilt over time — `sd-build-problem-pool` can regenerate it — so the exact seeds, entries, and count you see right now may differ later on. But its organizing logic is stable: it's always structured around the same three dimensions — focus area, difficulty, and industry — and the center of gravity is always that same taxonomy distilled from real practice. So the way of reading it described below holds regardless of how the bank grows.

The point of reading it isn't to memorize which problems are in there — it's to build a map in your head. That map tells you something valuable: the center of gravity of a system design problem can be named and categorized. The bank is organized along three dimensions, and it's worth keeping all three in mind as you read.

| Dimension | What it is | Examples |
|------|-------|------|
| Focus area | Where a problem's center of gravity sits — the same focus areas we named throughout chapters 06 to 16 | pure modeling, resource allocation plus concurrency, consistency plus financial correctness, networking plus fan-out at scale |
| Difficulty | Maps to years of candidate experience | easy for 0-2 years, medium spans junior through early mid-level, hard for 2-5 years |
| Industry skin | The story wrapper — only the setting changes, never the point being tested | e-commerce, food delivery, fintech, live streaming, healthcare |

The bank currently holds several dozen seeds spanning eleven focus areas, from pure data modeling all the way to fan-out across millions of connections. Each seed records exactly three things: which focus area the problem targets, what difficulty, and which industry story it's wrapped in — plus a one-line note on what it's actually testing. It never writes out the prompt itself, and never the answer.

You'll notice a few focus areas are tagged with a reference chapter — those are exactly the problems we worked through in depth in chapters 06 through 16. They're left in the bank on purpose: you can mock-interview yourself on one first, then go back and read the corresponding chapter to compare your performance against the reference answer.

Once you've read through it, you'll have a feel for the whole landscape of system design problems. The three skills that follow all use this same map to guide your practice.

---

## 3. sd-problem: get oriented on the bank and what's being tested

`sd-problem` is your entry point into the problem bank. Just type `/sd-problem` and it draws a random problem, expands it into an interviewer-style prompt, and tells you the focus area and difficulty — but not how to solve it. It also understands filters: if you want to drill a specific focus area or difficulty, just add them after the command.

Interviewer:

> /sd-problem hard consistency

Student:

> Sure, here's one for you. Design peer-to-peer transfers for a digital wallet — users send money to each other, check balances, view transaction history, something like Venmo or Cash App. How would you approach this? This one's centered on consistency and financial correctness, difficulty: hard.

Notice where it stops. It calls out the focus — consistency and financial correctness — because that's your targeting cue, that's the direction you're meant to practice. But it stops right there; it never goes on to suggest what kind of ledger to use or how to ensure idempotency. Those are yours to discover.

It's worth being clear about what this stage is for: it's for understanding the problem, not solving it. Centered on understanding, there are a couple of habits worth building.

First, have the AI walk you through the problem bank itself. You can just ask it directly what taxonomy the bank uses, and what each category is actually testing, and it'll walk you through all eleven focus areas along those three dimensions, turning the map from section 2 from something on paper into something in your head. This is especially valuable early on — it makes clear exactly where problems differ from one another.

Second, have the AI restate a specific problem in simpler terms. Whether it's a problem you just drew or one you spotted while scanning pool.md yourself, if the wording feels convoluted or you're not sure what it's really asking, have it restate it in simpler, more concrete language — laying out the scenario, the constraints, and the actual problem to solve — until you fully understand what the question is asking.

Draw a clear line here: at this stage, you're not solving the problem or breaking it down. You're not designing a solution, listing entities, or drawing architecture — that's the job of the next two skills. The only thing happening here is making sure you fully understand the problem itself, and that your reading of it matches the question-setter's intent.

One small habit worth keeping: every problem `sd-problem` gives you comes with a seed ID — write it down. Early on, it's fine to draw a few without filters just to get a feel for things. Once you want to target a weak spot, use the filters precisely — say you keep tripping up on fan-out problems, just keep running `/sd-problem hard fan-out` to drill it specifically. Both `sd-tutor` and `sd-mock` recognize this same ID, so you can carry the same problem seamlessly across all three skills. The real solving and the real interviewing start with the next two.

---

## 4. sd-tutor: master every point

`sd-tutor` is study mode. Give it a seed ID, or just give it a focus area and let it draw one for you, and it generates a complete reference answer on the spot, written into a file for you to read. This answer follows exactly the same format you saw in chapters 06 through 16: the eight-section structure, the two-layer function breakdown, a one-line explanation for every field, technology choices explained by why the alternatives were rejected, and an architecture diagram with deep-dive points marked.

The key is how you use it. The most wasteful way is to draw a problem, immediately ask for the answer, and read it start to finish. That just turns you back into a reader who nods along. The right way to practice works in reverse.

Step one: don't look at the answer yet. Take the problem and walk through all seven steps yourself, on paper or in your head — design the data model, the API, the flow, the technology choices, and the architecture all on your own. If you get stuck, don't rush to flip to the answer — getting stuck is itself information; it tells you exactly which step you haven't nailed down yet.

Step two: once you're truly stuck, have `sd-tutor` produce the answer, and compare. The point isn't to read what it wrote — it's to see exactly where it differs from yours: which entity you missed, which two steps you didn't realize needed to sit in one transaction, which component you picked wrong or never considered at all.

Step three: master every decision point. Every choice in the answer has a reason behind it, and you need to chase that reason down. Why does this field need to be pulled out on its own, why is it safe to skip caching here, why does this problem's center of gravity sit on storage rather than compute. Once you understand the reasoning, you can carry it with you.

Step four: ask when you don't understand something. This is the biggest difference between `sd-tutor` and the mock interview that follows — this is the one that actually explains. If anything in the answer confuses you, just ask, and it'll walk through the underlying principles, the trade-offs, and why things are arranged the way they are.

Student:

> In this problem you put the debit and the transaction-log write in one transaction, but why did you push the user notification outside the transaction?

Teacher:

> Good question — this is exactly where problems like this trip people up. The debit and the log write are both facts about money — they have to succeed together or fail together, so they're bundled into one transaction. The notification is a side effect: if it fails, the money is still correct, and you can just retry it later. If you stuffed the notification into the transaction too, a slow notification system would drag the whole transfer down with it — and if it crashed, it could roll back a transfer that had already gone through, which gets things backwards. Keep this rule in mind: only the steps that correctness absolutely requires go inside the transaction; anything that can be retried later stays out.

Working through a problem this way, what you take away isn't the answer to that one problem — it's judgment that transfers to other problems.

---

## 5. sd-mock: test whether you can walk through it on your own

There's still a gap between understanding an answer and being able to produce it yourself. `sd-mock` exists to close that gap — it's a simulated interview.

Give it a seed ID, and it first sets up a whiteboard — a file called `design.md` — then plays interviewer, running roughly thirty rounds of question and answer, and afterward writes you a debrief in `debrief.md`.

It's a completely different experience from `sd-tutor`. First, it never reveals the problem's focus — recognizing where the emphasis of the problem lies is exactly what it's testing you on. Second, it only asks, never teaches. If you get stuck, at most it'll rephrase the question or throw an edge case at you to force movement, but it will never give you the answer or judge whether you're right or wrong. All evaluation is saved for the debrief at the end. Third, you draw the whiteboard yourself. The data model, the API, the flow, the architecture diagram — all of it goes into `design.md`, hand-drawn by you.

The process should feel uncomfortable — that's by design. A real interview feels exactly like this: no one gives you hints, and all the pressure sits on your shoulders.

Interviewer:

> With this transfer endpoint, what happens if two people send money to each other at the same time?

Student:

> Uh, let me think. Two transactions updating two account balances at the same time — that could deadlock.

Interviewer:

> So what would you do about it?

The student writes the fix onto the whiteboard, and the interviewer keeps pressing forward. It never tells you whether your answer was right, just keeps asking until time runs out.

Once the interview's over, `debrief.md` is where the real payoff is. It walks through, step by step, where you did well and where you fell short, and every point is tied back to something you actually wrote on the whiteboard — never a vague "you should strengthen this." It also tells you what to go study — which building blocks from chapter 03 to review, or which chapters to reread.

Don't skip the last step: take the same seed ID and run it through `sd-tutor` to see the reference answer, and lay it side by side with the whiteboard you just produced. Having worked through it yourself first makes the gaps you see land much harder — and stick with you far longer than just reading an answer cold.

---

## 6. Want a different language? Just say so

All three skills default to whatever language you're speaking to them in. Talk to it in Chinese, and it replies in Chinese and writes its documents in Chinese; talk to it in English, and it runs entirely in English.

If you want to lock in a particular language, or switch mid-session, just say so directly. Want Chinese? Just say "interact with me and write documents in Chinese." Want Spanish? Say "usa español para hablar conmigo y escribir los documentos." Same for any other language — just say clearly which language you want for interaction and for the written files.

There's a choice worth thinking through here. System design interviews at North American companies run entirely in English — how you express yourself is part of what's being evaluated. So if that's your target, it's worth practicing with these three skills directly in English, training your spoken English and your thinking at the same time. Once English expression becomes your bottleneck, go back and do a separate pass in Chinese to fill in any remaining knowledge gaps. Which language you practice in should follow your actual goal.

---

## 7. Summary

This chapter had no code and no architecture diagrams — what it handed you was a way of practicing. Up to this point, chapters 01 through 16 taught you how to think about and do system design; from here, the review section helps you turn what you've learned into something your hands can actually do.

A suggested rhythm: spend some time reading through the problem bank first, and build that map of focus areas in your head. Then draw a problem with `sd-problem`, and force your way through it yourself until you get stuck. If you want to really master it, switch to `sd-tutor` — design it yourself first, then compare against the answer, and chew through every decision point until it clicks. If you want to test yourself, switch to `sd-mock` — let it interview you without mercy, then compare the debrief against the reference answer. Working through problems this way, one at a time, you're never really practicing any single problem — you're practicing the sequence of moves that lets you calmly walk through any new one.

Next chapter, we continue the review section and talk about how to read what level of depth an interviewer actually wants, so you can put this practice method to sharper use.
