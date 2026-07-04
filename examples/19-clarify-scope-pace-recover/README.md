# Four in-the-moment moves that make an interview run smoothly

> This is the third piece in the review series. The first two taught you how to read a prompt correctly and how to read its level, both of which are judgment calls you make before and right as you walk in. But even if you judge correctly, an interview can still fall apart in the moment. Plenty of candidates know the material cold, yet ask questions that miss the point, dive in without pinning down scope, blow the pacing so the back half gets rushed, and freeze the second they hit a snag. This piece covers four in-the-moment moves: clarifying, scoping, pacing, and recovering. Chapter 11 already taught you to say your level of detail out loud; this piece spreads that same kind of control across the entire interview, so you're not just capable, you can carry an interview steadily from start to finish. We'll use one running example throughout: designing an online restaurant reservation system.

---

## 1. Knowing the material isn't the same as running the room

Here's a counterintuitive thing about system design interviews: very few candidates lose points on content. Most lose points because they never took control of the room. What does "knowing the material but still stumbling" look like? One exchange makes it obvious.

Interviewer:

> Design an online restaurant reservation system.

Candidate:

> Uh, okay, let me start with tables, tables have sizes... no wait, I should start with users... actually concurrency is pretty important, maybe I should start there? So like...

He genuinely understands every piece — tables, users, concurrency — he could talk about any of them individually. But he's jumping around with no opening clarification, no scope, and no pacing. What the interviewer perceives isn't how much he knows; it's that he doesn't seem to know what he's doing.

These four moves map exactly onto the four checkpoints of an interview from start to finish. At the opening, you need to clarify — turn a vague prompt into a precise one. Right after that, you need to scope — nail down exactly what this session will and won't cover. Throughout, you need to pace — don't let the time budget get lopsided. And somewhere in the middle you'll inevitably get stuck, so you need to be able to climb back out on your own. Clear all four checkpoints, and you've run the interview smoothly. Let's go through them one at a time.

---

## 2. Clarify: only ask questions that would change your design

The first thing to do at the opening is clarify — but clarifying doesn't mean dumping out every question you can think of. There's exactly one test for whether a clarifying question is worth asking: would the answer change my design? If yes, ask it. If no, it's a waste of time.

Take the reservation problem. Asking whether the restaurant needs to support a waitlist is a good question, because if the answer is yes, you need an entire extra model and notification flow for waitlisting; if the answer is no, you skip that whole area. That's a question that changes the design. On the other hand, asking how many characters a user's nickname can be is a wasted question — no matter the answer, your design doesn't change by a single line.

Clarifying also needs restraint. Ask two to four questions that genuinely bear on the design, then move on. Don't keep asking forever — that just signals you're afraid to start.

Candidate:

> Before I start, let me pin down a couple of boundaries. First, are we building reservations for a single restaurant, or a platform with many restaurants? That determines whether I need to handle multi-tenancy.

Interviewer:

> Let's go with a platform, many restaurants.

Candidate:

> Got it. Second, beyond advance reservations, do we need to handle a same-day walk-in waitlist? That's a separate system, and I want to confirm up front whether it's in scope.

Interviewer:

> Skip the waitlist for now — just advance reservations.

Two questions, each capable of reshaping a large chunk of the design. By the time you're done asking, the interviewer already senses you have a method. That's what clarifying looks like: every question points back to one sentence — would this answer change my design?

---

## 3. Scope: nail down what's in and what's out

Right after clarifying, you need to scope — explicitly state the boundaries of this session: what you will do, and what you won't. This is the step new candidates skip most often, figuring it's enough to have it clear in their own head. But half of the disagreements that surface in an interview trace back to exactly this: the two of you silently assumed different scopes. You think payment is out of scope; the interviewer assumed you'd cover it. In the end they think you missed something, you think they never said so — and the whole thing could've been avoided if someone had just laid the scope out loud.

The key move in scoping is to state your boundaries explicitly — especially what you're *not* doing. What you are doing is usually easy to align on; what you're skipping is where misalignment creeps in, so you have to draw that line yourself.

Candidate:

> Let me lock down the scope. What I'm building: a user picks a restaurant on the platform, picks a time, picks a party size, and reserves a table; if they don't show up within a time limit, the table auto-releases; and the restaurant can see its own reservations. What I'm not building: the same-day waitlist, payments and deposits, food ordering, and the restaurant's floor plan/seating layout — I'll assume those are out of scope for this session. Does that sound right to you?

Interviewer:

> Sounds good, let's go with that.

That statement nails the boundary of the whole session in place. Later on, when you skip payments or the waitlist, the interviewer won't think you missed anything, because you already declared them out of scope. Scoping gives you a safe frame — inside it, you can dig as deep as you want; outside it, nobody can accuse you of missing anything.

---

## 4. Pacing: treat time like a budget

A system design interview usually runs about forty-five minutes. The most common way pacing goes wrong is spending too long on the front half and running out of time on the back half. Someone spends twenty minutes polishing the data model, and by the time they get to the system-level discussion there's only five minutes left, so they rush the ending — and no matter how elegant the model was, what the interviewer remembers is a strong start and a weak finish.

The fix is to walk in with a time budget already in your head, splitting the forty-five minutes across seven steps, and then actually follow it.

| Phase | Rough time |
|------|---------|
| Clarify + scope | 3 to 5 minutes |
| Data model + API | 8 to 12 minutes |
| Core flow | 5 minutes |
| Requirements + tech choices | 10 minutes |
| Architecture + deep dive | 10 minutes |
| Buffer, for follow-ups and getting stuck | 5 minutes |

This budget isn't fixed — it should track the "levels" concept from chapter 18. For a problem that leans toward modeling at a junior level, you can spend more time on the model; for a mid-level problem that leans toward systems, you need to compress the model down to a few minutes and pour the time you saved into requirements, tech choices, and architecture instead. Once you've judged where a problem's center of gravity sits, you know where to tilt the budget.

There are also two small, sayable moves for controlling pace. One is declaring your level of detail before you start modeling.

Candidate:

> I'll move quickly through the data model, just hit the key entities and fields, and save time for the concurrency and notification piece later.

With that said up front, when you compress the earlier section, the interviewer knows it's intentional, not that you don't know the material. The other move is noticing you're running long and cutting yourself off.

Candidate:

> I'll stop here on the table model — let's move to concurrent reservation attempts and notifications, that's the harder part of this problem.

Cutting yourself off is far better than waiting for the interviewer to do it for you — that way you're always the one holding the wheel. Don't wait for them to interrupt; that puts you on the back foot.

---

## 5. Recovering: getting stuck is fine, freezing is not

Even the most prepared candidate gets stuck sometimes. Getting stuck itself doesn't cost you points — freezing after you get stuck, going silent, is what actually costs you points. The interviewer can't see what's going on in your head; every second of silence, by default, reads as "they don't know this." So the first rule of recovering is: never go silent — say out loud what you're currently thinking. Beyond thinking out loud, there are a few concrete paths back out: go back to the framework and figure out which step you're stuck on, shrink the problem down to a specific special case, plant an assumption and keep moving, pull out a technique from your toolkit to bail yourself out, or ask the interviewer one precise question. Here's what it looks like when someone recovers well.

Interviewer:

> What happens if two users book the same table for the same time slot at the same time?

Candidate:

> Let me think this through. If my approach is to check whether the table is free and then reserve it if it is, both requests could see it as free at the same time and both try to reserve it — a double-booking. Let me pull in a pattern here: instead of check-then-write, I'll do a single conditional update — reserve the table only if it's still marked free, and check how many rows were affected. One row affected means I won the race; zero rows means someone beat me to it. That eliminates the race condition.

Notice he never froze. He talked through the sticking point as he thought, then pulled the "compete for a shared resource" pattern out of his toolkit and resolved it on the spot. All those techniques you've been accumulating are exactly what bail you out here. If you genuinely can't push through, you can also hand the ball back to the interviewer — precisely.

Candidate:

> There's a tradeoff here I'm not sure about. For table availability, should I query the database every time, or cache it and accept it being slightly stale, relying on that conditional update to guarantee correctness underneath? Do you think this problem cares more about fast reads, or about implementation simplicity?

Interviewer:

> What do you think? Walk me through the tradeoffs on both sides.

Notice how specific his question is. He's stuck at one clear fork in the road, not lost across the board — and that kind of precise ask actually signals skill rather than weakness. Keep these moves in mind, and getting stuck turns from a disaster into just another step you handle calmly.

---

## 6. What it looks like when all four moves flow together

These four moves aren't used in isolation — in a real interview they flow together as one continuous thread. A short excerpt shows how they interlock.

Candidate:

> Before I start, two things to confirm: one restaurant or a multi-restaurant platform, and is the waitlist in scope?

Interviewer:

> Multi-restaurant platform, no waitlist.

Candidate:

> Then I'll scope this as reservations plus timeout-based release, no waitlist, payments, or food ordering. I'll move quickly through the model, and focus on concurrent booking and notifications... Here, two people competing for the same table — I'll use a conditional update and check the affected row count to prevent double-booking, that covers the race condition.

In that short passage, clarifying, scoping, a pacing declaration, and pulling a technique out at a sticking point all show up in sequence, each flowing into the next. Content is *what* you answer; these four moves are *how* you answer it. Two candidates can draw an equally good model, but if one moves calmly and coherently start to finish while the other stumbles and never even states the scope, they will not get the same score. That's the weight of in-the-moment execution.

---

## 7. Summary

This piece covered four moves: clarifying means only asking questions that would change your design; scoping means explicitly stating what's in and what's out; pacing means treating time as a budget you allocate deliberately; and recovering means, when you get stuck, never freezing — instead having concrete paths back out. Together, they're the in-the-moment craft of carrying an interview smoothly from start to finish. They don't add to your knowledge, but they determine whether the knowledge you already have actually comes across.

The best way to practice these four moves is the `sd-mock` skill mentioned in the previous chapter. It's already a complete mock interview, so it's the perfect place to practice clarifying and scoping at the opening, pacing throughout, and recovering when you get stuck — and the debrief afterward will tell you exactly which checkpoint you didn't clear. Run enough of these, and this set of moves becomes muscle memory.

Next, we'll shift direction and talk about how to systematically fill in your knowledge gaps — using the building-blocks map from chapter 03 as a checklist, so you can patch gaps deliberately instead of picking things up piecemeal.
