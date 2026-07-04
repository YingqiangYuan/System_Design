# Reading What Level of Depth an Interviewer Wants

> This is the second article in the review section. The last chapter handed you three practice partners — you can already draw your own problems, read reference answers, and be mock-interviewed. But as you keep practicing, you'll run into a subtler problem: on the very same question, you can get the content right and still fail, because you answered at the wrong level. One candidate gets asked to design a photo backup system and spends twenty minutes buried in listing entities and fields, when the interviewer actually wanted to see how you'd store and distribute hundreds of millions of photos. Another candidate does the opposite — opens with a string of product names, when what the interviewer wanted to check was whether his data model was solid. Neither of them lacked the skill — they just never figured out which level of abstraction the other side wanted. This chapter is about how to judge, both before and after you start talking, which level the interviewer wants, and how to put your effort at that level.

---

## 1. Two scenes where the level was wrong

Chapter 01 covered the three levels of abstraction in system design. Chapter 11 covered how, going from junior to mid-level, the center of gravity shifts from the model up to the system. Put the two together, and a trap emerges that beginners easily fall into: answering at a level that doesn't match what the interviewer expects. Let's look at two scenes.

The first candidate has two years of experience, interviewing for a systems-leaning role.

Interviewer:

> Design upload and playback for a short-video app.

Student:

> Sure, let me start with the data model. The Video table has a video id, author id, title, duration, thumbnail, tags — tags and videos are many-to-many, so I'll need a join table. I'd put comments in their own Comment table, one-to-many with Video...

He keeps drilling into fields. The interviewer tries a few times to pull him up a level.

Interviewer:

> That's clear. Where do tens of millions of videos actually get stored, and how do you handle load on the popular ones?

Student:

> Hmm, let's just store them for now. Let me think about whether tags need their own category table too.

He drifts right back down to fields. He leaves the interview feeling like he answered in great detail, but the interviewer had already mentally crossed him off — because the role called for systems ability, and he spent the whole session at the most junior level. This is pitching the level too low.

The second candidate is the opposite. Same question, and he knows this one calls for talking big.

Interviewer:

> Design upload and playback for a short-video app.

Student:

> Videos go in object storage, with a CDN in front. Transcoding runs on a queue plus serverless functions, metadata goes in a key-value store, and the service splits into upload, transcode, and playback...

Interviewer:

> Hold on. If an upload gets interrupted halfway through, how does it resume? If two people upload the same video, how do you dedupe?

Student:

> Uh, let me think about that.

A string of impressive-sounding product names, but underneath it he'd never actually thought through the data or the flow, and the moment the interviewer pressed, it fell apart. He jumped straight to the highest level with nothing solid underneath him. This is pitching the level too high.

Both failures run in opposite directions but share the same root cause: neither judged what level this problem, this role, this interviewer actually wanted — they just answered on autopilot, out of habit. Learning to read the level is what this chapter teaches.

---

## 2. A quick recap of the three levels

Chapter 01 broke system design into three levels of abstraction. Here, using the photo backup problem, let's lay out what each level looks like side by side, so the differences are obvious at a glance.

| Level | Focuses on | What photo backup looks like at this level | Who wants to see this level |
|------|---------|----------------------|------------|
| Level 1: Object-oriented design | Entities, fields, relationships, interfaces | Three entities — User, Album, Photo — with Photo carrying a file hash, storage address, and thumbnail status; a handful of interfaces for upload, download, create album | 0-2 years, roles focused on modeling |
| Level 2: Abstract building blocks | Component categories, how data flows | Photos go into object storage, metadata into a database, a CDN sits in front, thumbnails run through an async queue, popular albums get a cache layer | 2-5 years, roles focused on systems |
| Level 3: Concrete technology stack | Specific technology choices and their trade-offs | Object storage configured with a lifecycle policy to move cold photos to archive storage, a specific CDN for distribution, thumbnails via queue plus serverless functions, metadata in a key-value store, with clear reasoning for why not the alternatives | Senior candidates, or deep dives into a specific component |

The table alone doesn't fully convey it — the same follow-up question, answered at each of the three levels, sounds completely different. Take the question of where photos are stored.

Interviewer:

> Where do the photos get stored?

Level 1 answer:

> The Photo table has a storage_url field pointing to where the photo lives.

Level 2 answer:

> Photos themselves go into object storage, not the database — the database only holds metadata and that address; older, rarely-viewed photos then sink down into an archive tier.

Level 3 answer:

> We use S3, with a lifecycle rule that automatically moves photos to Glacier after three months of no access, to cut cost. Metadata goes in DynamoDB, because this is just key-value access by photo_id — there's no need for relational joins here.

All three answers respond to the same question, but one stops at a field, one reaches a component, and one lands on a specific product and its trade-offs. The three levels aren't a hierarchy of better and worse — they're three different altitudes. Which altitude you should answer at, for the same problem, depends on which altitude the person across the table wants to see your skill at. A junior role wants to see whether you can partition the rooms correctly. A mid-level role assumes you can already partition rooms, and wants to see whether you understand the load-bearing walls and the plumbing. A senior role wants to hear you explain why that load-bearing beam is steel and not wood. Figuring out which level to stand at is what the next two sections are about.

---

## 3. Before you open your mouth: guess a level from the role and the wording

Before you even walk into the room, you can already make a guess about the level, from two clues.

The first is the role and the seniority, which is the strongest signal. A role hiring for 0-2 years usually centers on level 1 — the interviewer wants to confirm your data modeling and API fundamentals are solid. A role hiring for 2-5 years assumes you can already model, and the center of gravity shifts up to level 2 — can you lay out a system. A senior role treats level 2 as the floor, and often digs into level 3 on some specific component, to see whether you've actually gotten your hands dirty.

The second clue is the wording of the question itself. For the same photo backup problem, the verbs and qualifiers in how it's phrased are often a quiet signal of where the interviewer is aiming. Listen to these three openings.

Interviewer:

> Help me design the data structures for this photo app.

"Data structures" is steering you toward level 1 — he wants to see your model.

Interviewer:

> Design a photo backup system that can handle hundreds of millions of users.

"Handle hundreds of millions of users" pushes you straight to level 2 — he wants to see the system.

Interviewer:

> How would you choose the storage for this, and why not something else?

This is already a level 3 question — he wants to hear a specific product and the trade-offs behind it.

Combine these two clues before you walk in, and form a hypothesis — something like, this is probably a mid-level, systems-leaning question, so I'll lead with level 2. That hypothesis gives your opening a direction, instead of stumbling in out of habit. But remember, it's only a hypothesis — the real calibration happens after you're in the room.

---

## 4. After you open your mouth: calibrate from the follow-ups

An interview is a conversation, and which level the interviewer wants is hidden in their follow-up questions. Whichever direction they push after your first pass at an answer is telling you which level they want to see. Learning to read this signal beats any amount of guessing beforehand.

| The interviewer's follow-up | The level they probably want |
|------------|-----------------|
| Still asking about fields — is this one-to-many or many-to-many, should this table be split | Level 1 |
| Starts asking where all these photos get stored, whether reads need caching, how to make it fast for people far away | Level 2 |
| Presses into which specific storage product, why not another one, how replicas are configured, how to estimate cost | Level 3 |

The signal often arrives abruptly. You're in the middle of describing the model field by field, and the interviewer raises the level with a single sentence — and whoever catches it needs to shift gears immediately.

Interviewer:

> The fields are clear. With this many photos, and reads being this heavy, how do you make it hold up?

Student:

> Got it — I'll wrap up the model there. Moving to the system: photos go into object storage with a CDN in front, popular albums get a cache layer in front of them, and that cache absorbs the read-heavy traffic.

He caught that "how do you make it hold up" was asking for level 2, and immediately wrapped up the model and shifted his focus upward. If he'd missed it and kept reciting fields, the interviewer would conclude he can't read the signal. Once you have a sense of direction, keep following it — don't cling to the hypothesis you formed before walking in. Over the course of an interview, the interviewer's attention may shift between levels more than once, and your job is to track it.

---

## 5. Say the level out loud, and let the interviewer set you straight

Guessing and calibrating both happen silently in your head — but there's a more efficient option: just say out loud which level you plan to stand at, and let the interviewer confirm or correct you. Chapter 11 covered this move — putting a decision about depth that's normally silent out into the open — and it works just as well applied to level.

Student:

> For this one, I'll spend a few minutes on the data model and core APIs, then focus most of my time on how the system handles scale — storage, distribution, and async processing. Does that split work for you, or is there a layer you'd like me to spend more time on?

Interviewer:

> Move quickly through the model — I'm more interested in the systems part.

One sentence, and the level is locked in. You've shown that you're aware of all three levels, and you've handed the choice to the other side, who then calibrates you straight to the level they want. That beats silently gambling on a level by a wide margin — guessing right is luck, asking outright is skill.

This move is especially valuable when you're unsure of the level. If your pre-interview hypothesis feels shaky, don't force it — open with this question instead, and the interviewer will almost always give you a clear direction.

---

## 6. When in doubt, start a notch low — never open with a wall of jargon

If you genuinely can't read the level, there's a fallback principle: better to start a notch low than to open with a wall of jargon. Why starting low is safe and opening high is dangerous shows up clearly in two exchanges. First, the low-start version.

Student:

> I'll start with the data model and core APIs to establish the basics, then move up into the system.

Interviewer:

> Move quickly through the model — I want to get straight to the system.

Student:

> No problem — I'll move through the model quickly and focus on the system.

He gets pulled upward and climbs right along with it, at a cost of maybe a few dozen seconds. Now the high-opening version.

Student:

> I'll go straight to architecture on this one — S3 plus a CDN plus a transcoding queue, split into three services...

Interviewer:

> So how does resumable upload work, and how do you handle deduplication?

Student:

> Uh... that...

There's nothing underneath him, and one follow-up exposes it — and that kind of exposed gap is hard to recover from. The costs of the two mistakes aren't symmetric: starting low can always be climbed out of, but exposing a gap after opening high leaves you nowhere to hide. So when unsure, starting steady from a slightly lower level and climbing quickly is the safer path.

But this principle comes with a condition: you still need to read the role at the same time. If you're interviewing for a senior role and you're still reciting fields one by one from the very bottom, that's not "safe" — that's failing to realize the other side already assumes you know this, and it costs you points all the same. So the fallback is exactly that — a fallback: when unsure, start a notch low and climb quickly, not a license to pin every problem to the lowest level. The real goal is always to land at the level the interviewer wants — starting low is just a safer path up the hill.

---

## 7. Summary

This chapter introduced no new components and no code — what it taught is a way of seeing: guess a level from the role and the wording before you walk in, calibrate from the follow-ups once you're in the room, say the level out loud and let the interviewer set you straight when you're unsure, and start a notch low and climb quickly when you truly can't read it. Get the level right, and every sentence you say lands exactly where the interviewer wants to hear it.

This same eye for level is exactly what you can train using last chapter's `sd-mock`. As it interviews you, pay attention to which direction its follow-ups keep pushing, try to judge in the moment which level it's testing you on, and then check that against the debrief afterward. Practice a few sessions, and reading the level stops being deliberate and becomes instinct.

Next chapter, we walk into the room itself and cover the whole in-the-moment playbook: how to ask clarifying questions, how to declare scope, how to control pacing, and how to climb back out on your own when you get stuck.
