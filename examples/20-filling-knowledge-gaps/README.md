# Use the building-blocks map as a checklist to systematically fill knowledge gaps

> This is the fourth piece in the review series. By this point, you can read a prompt correctly, read its level, and carry an interview smoothly from start to finish. But no amount of smooth execution can paper over gaps in your knowledge. Once system design gets to the tech-choice stage, it comes down to how many open-source frameworks and cloud services you're carrying around in your head — how broadly you've seen, how deeply you understand. The moment you hit something you've never heard of, the whole thing falls apart. Everyone patches their gaps; the problem is *how*. Most people patch randomly — whatever question stumped them, they go look that one thing up. But the entire categories of components you've never been asked about, and therefore don't even know you're missing, stay dark forever. This piece is about systematic gap-filling: use the ten-category building-blocks map from chapter 03 as a checklist, sweep through it category by category, and patch deliberately instead of picking up random scraps here and there.

---

## 1. Random patching versus systematic patching

Let's first look at what random patching looks like — you'll probably recognize yourself in it.

Interviewer:

> How do you usually work on your system design weak spots?

Candidate:

> I mean, whatever question I couldn't answer, I go back and look up that topic. Last time I got stuck on CDNs, so I went and studied CDNs.

That's random patching. Its problem isn't that it's wrong — it's that it leaves gaps. You only ever patch the specific points you happen to stumble on, and nobody goes out of their way to patch something they don't even know they don't know. Entire categories of components you've never run into in a problem — say, you may have never hit a problem that needed a graph database or a coordination service — simply don't exist in your head, so there's nothing to patch.

Systematic patching flips this around. Instead of waiting for a problem to expose a gap, you lay out as complete a checklist as possible up front, listing every major category you're supposed to know, and then go category by category asking yourself: do I actually know this? That way, the dark spots get lit up by the checklist itself, instead of by some interview finding them for you — at which point it's already too late. Where does this checklist come from? That's the next section.

---

## 2. Your checklist is the map from chapter 03

You don't need to build this checklist yourself — chapter 03 already gave you one: the map of ten building-block categories. When patching gaps, treat it like a checkup sheet and go down the list checking each item off.

| Category | What it solves |
|------|----------|
| Compute | Who does the work, sync vs. async, and how to choose among VMs, container orchestration, and serverless |
| Relational databases | Where structured data with transactions and joins lives |
| NoSQL | Key-value, wide-column, document, graph — which access patterns each one carries |
| Cache | Making hot data fast to read: distributed cache, in-process cache, reverse-proxy cache |
| Storage | Where large files and objects live: object storage, block storage, file storage |
| Messaging | Decoupling things asynchronously: the division of labor between queues and event streams |
| Search & analytics | Full-text search, OLAP, data lakes, vector search |
| Network entry | How requests get in: load balancers, CDN, API gateway, DNS |
| Coordination, config, secrets | Distributed coordination, service discovery, config centers, secrets management |
| Observability | Metrics, logs, distributed tracing |

> One thing needs to be said up front: these ten categories aren't some definitive, world-complete list — no such list exists — and on top of that, chapter 03 deliberately simplified and made tradeoffs for teaching purposes. You'll eventually run into things it doesn't cover. But that doesn't stop it from working as a checklist — it covers the large majority of what you'll actually encounter in interviews and in most systems. More importantly, it gives you a coordinate system: when you run into something new that isn't on the list, you can immediately guess roughly which box it belongs in — which is exactly what section 4 is about — instead of being completely lost. Treat it as a foundational skeleton, not an exhaustive dictionary.

The way to use this table isn't to memorize it, but to use it as an index. For every category, you should be able to say in one sentence what problem it solves and when you'd reach for it. Whichever category you can't say that about is your blind spot. Treat these ten rows as ten checkup items, go through them one at a time, and at minimum you'll make sure you're not leaving entire categories dark.

---

## 3. Let practice expose the blind spots first

The checklist solves the coverage problem, but which items on it you're actually shaky on isn't something you can tell just by looking at the list. This is where the three practice skills from earlier come in — what they're best at is forcing your blind spots out into the open through real practice. And the way a blind spot usually surfaces is a name popping up in an answer that you don't recognize.

You run `/sd-tutor` on a write-heavy logging problem, and read the answer it generates.

Student (reading answer.md):

> I followed along fine up to this point, then got stuck on this line: "for heavy write logging, use Cassandra." I have no idea what Cassandra is.

`sd-mock`'s debrief is even more direct — it will call out by name which category from chapter 03 you need to go back and patch. Either way, you now have a concrete blind spot in hand — a name. But the most important next step is: don't rush off to search for that name.

---

## 4. Don't stop at the name — place it on the map first

When you run into a name you've never studied, the most wasteful thing to do is search for just that one name — by the end, all you've gained is one more isolated word. The right move is to put it back on the map: ask what category it belongs to, what class of problem it solves, and what alternatives exist.

Student:

> I've never heard of Cassandra. What category of system is it in, what class of problem does it solve, and are there alternatives?

AI:

> Cassandra is a wide-column store, part of the NoSQL family. It solves the problem of massive write throughput plus horizontal scaling — data is spread across many nodes, so writes are extremely fast, at the cost of weaker support for complex queries and strong consistency. Comparable alternatives include HBase and ScyllaDB, and the closest managed cloud equivalent is DynamoDB. Discord, for instance, uses a Cassandra-based system to store hundreds of billions of chat messages.

Look at what this step accomplished. It didn't leave you stuck on the single name "Cassandra" — it placed it back on the map. What you walk away with isn't one isolated product name, but the entire wide-column category, its division of labor within NoSQL alongside key-value, document, and graph stores, and a handful of its alternatives. One name cracks open an entire box. This is exactly how the checklist from section 2 is meant to get lit up — from a single stumble expanding into understanding of a whole category.

---

## 5. Have the AI write you a deep-dive article, following chapter 03's structure

Once you've placed something on the map, you know you need to patch wide-column stores as a category. But just knowing what it is isn't enough — to really learn it, you need a piece of writing thorough enough to build a complete mental model. You don't have to write this yourself: in chapter 03's `tutorials/` directory, every building block already has exactly this kind of article. They aren't just the three sentences from the map repeated — they expand a single point into a full deep dive complete with a real North American company case study. All you need to do is have the AI follow the structure of these existing tutorials and write the categories you're missing.

List out the blind spots you've placed on the map, and use a prompt like this.

```text
First, randomly pick 3 tutorials from examples/03-building-blocks-of-system-design/tutorials/
and read them to get a feel for their structure and depth of explanation. Then, following that
same structure, write me deep-dive articles for the following building blocks, which are blind
spots that showed up recently in my practice: wide-column stores, time-series databases, event
streaming. Each one needs to build a complete mental model and include a real North American
company case study.
```

This prompt does three things. It has the AI read three real tutorials first, so it absorbs their structure and depth, meaning what it writes for you matches the quality of the actual chapters. It follows that same template to write you one article for each category you're missing. And it grounds each article in a real North American company case study, so you have something concrete to anchor the concept to. Once you've read these, you're no longer just recognizing a name — you've built a mental model for an entire category. And these articles are yours to keep, gradually building up your own personal gap-filling library.

---

## 6. How much patching is enough

The dead end people most easily wander into is trying to memorize every parameter of every product — that's both impossible and unnecessary. Chapter 03 already made this point: you don't need to be familiar with every single product. There's exactly one test for whether you've patched a gap well enough: given a problem, can you name the right category for each requirement, and clearly explain why that category and not a neighboring one?

Student:

> For photo storage in this problem, I'll go with object storage.

AI:

> Why not a regular database, or block storage?

Student:

> Photos are large files that just need to be stored and fetched whole by address — putting them in a database would be expensive and wouldn't scale. Block storage is meant for disks mounted to virtual machines, not for serving files out to the public. Object storage is purpose-built for massive file counts plus HTTP-based access, and it pairs naturally with a CDN.

That level of answer is enough. He didn't memorize a single product's configuration options, but he picked the right category and clearly ruled out the alternatives. That's exactly the depth an interview is looking for — knowing your categories clearly and being able to explain the tradeoffs, not reciting spec sheets. At that point, consider that category solidly patched — check it off.

---

## 7. A sustainable gap-filling loop

Put the previous sections together, and patching gaps isn't a one-time slog through ten categories — it's a loop you keep running.

```mermaid
flowchart LR
A[Practice / mock interview<br/> exposes an unfamiliar name] --> B[Ask the AI to place it<br/> which category, what it solves, what the alternatives are]
B --> C[Follow chapter 03's structure<br/> have the AI write a deep-dive article]
C --> D[Back to practice<br/> test it with a new problem]
D --> A
```

Practice, through real problems, exposes a blind spot — a name you don't recognize. You place it on the map, expanding it into an entire category. Then, following chapter 03's tutorial structure, you have the AI write a deep-dive article that builds a mental model for that category. Then you go back to practice, using a new problem to test whether what you patched actually stuck. Run this loop a few times, and the dark boxes on the checkup sheet from section 2 light up one by one — and you'll even add new boxes to the map that weren't there originally. Its strength is being both accurate and broad at once: practice keeps your patching accurate, the map keeps it broad, and without either one, you end up patching either off-target or too narrow.

---

## 8. Summary

The core idea of this piece is one sentence: don't wait for a problem to expose what you're missing — lay out chapter 03's ten-category building-blocks checklist first, use practice to expose your real blind spots, and whenever you hit an unfamiliar name, place it on the map, expand it into a full category, then follow chapter 03's tutorial structure to have the AI write you an in-depth patching article. Practice handles accuracy, the checklist handles breadth, and writing the article handles depth — put together, you're patching deliberately instead of relying on luck. And the checklist itself is never finished — it keeps thickening as you patch in new material.

Patch until you can name the right category for every requirement and clearly explain the tradeoffs — that's enough; don't fall into the trap of memorizing parameters. Keep running this loop, and your knowledge stops being something an interviewer randomly punctures and becomes something you deliberately illuminate yourself.

That wraps up the review series' coverage of how to prepare, how to execute in the moment, and how to patch gaps. In the final piece, we'll take a step back and talk about where system design in interviews actually differs from system design in real engineering work — and how to keep growing this skill set after you've landed the offer.
