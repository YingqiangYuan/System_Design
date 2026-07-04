# Case Study 10, Live Score Push and Live Chat: The Finale Problem That Bets Everything on Networking and Scale

> This is article 16 in the mid-to-senior practice track, and the finale of this section. The previous article (article 15, buy now pay later) centered on consistency and financial correctness — money can't be miscalculated, the state machine can't jump around. This article swaps in a completely different face: the prompt is "design a real-time sports score push and live chat system" — essentially layering something like ESPN's live scores with Twitch-style live chat filling the screen. A viewer opens a game, sees the score and events (goals, penalty cards) in real time, and can post and see live chat messages; a popular game might have millions of people watching simultaneously. Its data model is thin enough to almost ignore, with the weight entirely on networking (how do you maintain millions of long-lived connections and push in real time) and scale (how does one goal event fan out to millions of connections in an instant). You'll see this article's modeling and API move faster than any previous one, with almost all the ink spent on these two things: pushing and fan-out.

---

## 1. Clarify and Scope

By the mid-to-senior track, the gear shift is muscle memory: move quickly through the data model and API, save all the effort for the system. But this problem is especially unusual — it requires first asking exactly "which part of the system gets the effort," because "watch a game in real time" could mean many different things. Only once the scope is pinned down do you know where the weight lands.

Interviewer:

> Design a real-time sports score push and live chat system. A viewer opens a game, can see the score and game events in real time, and can post and see chat messages from other viewers.

A good candidate won't jump straight to drawing long-lived connections — they'll ask about boundaries first. Notice how every question the student asks is aimed at "would this answer change my design."

Student:

> Let me confirm the most critical thing first: we only push data (score, game events, chat text), not the video stream itself, correct? Video streaming is a completely different system.

Interviewer:

> Correct, only data. Video streaming isn't in scope — assume the video is handled by a different team; we're only responsible for score, events, and chat — these lightweight real-time messages.

Student:

> So also no video replays, no replaying historical chat after the game? My understanding is the focus is on real-time push "while the game is in progress."

Interviewer:

> Right, only the live-in-progress case. Replays and history aren't in scope.

Student:

> I'd like to confirm the scale, since it'll shape the whole system. Roughly what order of magnitude is the concurrent viewership for a popular game? What's the chat message rate?

Interviewer:

> A top-tier game peaks at several million concurrent viewers. Chat messages surge at key moments — after a goal, tens of thousands of messages might pour in within a second or two.

At this point, the crux of the problem surfaces: millions of long-lived connections, one event fanning out to millions of people, and a surge of massive chat writes. None of these three things have much to do with data modeling — they nail this problem down completely as a networking-and-scale problem. The student should now converge the scope and write down the assumptions.

Student:

> Let me pin down the scope. In scope: viewers receiving the score and game events for a game in real time, posting chat messages, seeing other viewers' chat messages; peak concurrency of several million viewers for one game. Out of scope: the video stream itself, video replays, historical chat replay, and collecting the game data itself (I'll assume an upstream data source feeds events like goals and penalty cards to us). I predict the technical weight falls in two areas: networking, how to maintain millions of long-lived connections and push messages with low latency; and scale, how one event fans out to millions of connections in an instant, and how to handle a chat surge. I'll put all my effort there going forward.

---

## 2. Build the Data Model (Quick Pass)

This problem's data model is the thinnest in the entire series. The reason is straightforward: the system's weight isn't in "what the data looks like or how it's stored," but in "how messages flow and fan out." Most of the state lives in memory as connection state, and very little gets persisted to a database. Watch how the student states up front, in one sentence, what will and won't get detail, then calls out only a handful of load-bearing fields.

Student:

> I'll move through the data model very quickly — this one really is thin. There are just four core entities: Match (a game), ScoreEvent (a game event, like a goal), DanmakuMessage (a chat message), and Subscription (who's watching which game — note this typically isn't a table at all, but connection state living in memory). Three key fields run through everything: match_id (everything is sharded by game), a timestamp (messages need to be ordered by time), and the content itself. I'll only call these out — I won't read off every field one by one.

They write only two entities' key fields on the whiteboard, covering the rest in one line.

**ScoreEvent (game event)**, key fields only:

| Field | Type | Why it's worth calling out |
|------|------|--------------|
| id | int | Event ID; also used for client-side deduplication and locating retransmissions |
| match_id | int | Which game it belongs to; both fan-out and sharding go by this |
| type | str | Event type: goal / card / score_update (score refresh) |
| payload | dict | The event content, e.g. who scored, the current score |
| seq | int | A monotonically increasing sequence number within this game, letting clients reconstruct order and detect which events they've missed |
| ts | datetime | When the event occurred |

**DanmakuMessage (chat message)**, key fields only:

| Field | Type | Why it's worth calling out |
|------|------|--------------|
| id | int | Message ID |
| match_id | int | Which game; chat is also sharded by game |
| user_id | int | Who sent it, used for rate limiting and display |
| text | str | The chat text, short, a few dozen characters |
| ts | datetime | Send time, used to lay out messages on the display side by time |

Subscription doesn't get a table drawn for it. It's the fact that "a particular user's particular connection is subscribed to a particular game" — for the most part it lives only in the connection gateway's memory, and disappears once the game ends and the connection closes. Everything else, like a game's team names or schedule, is regular static metadata, stored in a relational database, with no systemic difficulty.

Interviewer:

> Why does ScoreEvent need this monotonically increasing seq within a game? Can't you just sort by timestamp?

Student:

> Timestamps can collide (two events in the same millisecond), and can also go out of order due to clock issues — and this problem has a high bar for "can the client detect whether it missed one." seq is a strictly incrementing integer within a game — if a client receives 5 and then jumps straight to 7, it knows 6 was missed and can go fetch it. That's far more reliable than guessing off a timestamp. The whole reconnect-and-retransmit mechanism relies entirely on it.

This exchange has already touched on a key decision in this problem: the orderability and retransmittability of push messages. The student doesn't expand on it, just plants a hook, saving it for section 7. That's the point of "calling out key fields" — they're doors leading to the system, not a checklist to read exhaustively.

---

## 3. Grow the API from the Model (Only List the Core Endpoints)

The endpoints are also covered only for the core few, with the rest classified away. This problem's endpoints differ from previous ones — much of the "API" here is actually message pushes over a long-lived connection, not one-off request/response calls. Watch how the student states this up front, then defines only the load-bearing few.

Student:

> I'll only cover the three that best represent this system's character: subscribing to a game (establishing a long-lived connection and getting the latest state), pushing a message down to a connection (this is a push, not a pull), and posting a chat message. Browsing schedules, viewing score history — those are standard CRUD, I won't expand on them for now. Let me define a few low-level primitives first.

```python
from pydantic import BaseModel

class ScoreEvent(BaseModel):
id: int
match_id: int
type: str                        # "goal" | "card" | "score_update"
payload: dict
seq: int                         # monotonically increasing within this game
ts: str

class MatchSnapshot(BaseModel):
match_id: int
status: str                      # "live" | "halftime" | "ended"
current_score: dict              # current score, so a newly-joined viewer can align in one shot
last_seq: int                    # the latest event sequence number right now; the client receives incrementally from here on

def subscribe_match(user_id: int, conn_id: str, match_id: int) -> MatchSnapshot:
# step 1: register this subscription relationship (conn_id -> match_id) in the connection gateway's memory
# step 2: read the latest snapshot for this game (current score, last_seq) from cache
# step 3: return the snapshot to this newly-connected client in one shot, so it aligns to "now" first
# step 4: subsequent incremental events are pushed via the pub/sub system, delivered through push_to_connection (see section 4)
...

def push_to_connection(conn_id: str, message: dict) -> None:
# step 1: look up this long-lived connection by conn_id (in this gateway node's local in-memory connection table)
# step 2: serialize message and write it into this connection's send buffer, pushing it down to the client
# step 3: if the connection is already closed, discard it and clean up the subscription record; no retries (retransmission is handled by the client pulling proactively on reconnect, see section 7)
...

def submit_danmaku(user_id: int, match_id: int, text: str) -> None:
# step 1: rate-limit first: if this user is posting too fast in this game, discard immediately (see section 6)
# step 2: write the chat message into this game's buffer queue, without synchronously persisting or synchronously fanning it out
# step 3: return immediately; subsequent sampling, aggregation, and pushing happen asynchronously on the consumer side (see section 4)
...
```

Interviewer:

> In push_to_connection, step 3 says a closed connection just gets discarded, no retry. If a score update is lost, doesn't the user just miss seeing the goal?

Student:

> No retry for a single message, because with millions of connections, retrying one at a time would bring down the gateway, and the user is likely mid-reconnect at that moment anyway and wouldn't receive it regardless. I move "backfilling" to a different place entirely: every event has a seq, and after reconnecting, the client takes the last seq it received and pulls back everything it missed in between, in one batch. That way, "real-time push" only has to worry about being fast, not about reliability — "retransmission" is handled separately by a pull on reconnect. Separating the two keeps each one simple.

This small function has already planted a core trade-off for this problem: pushing is "best-effort, unreliable but fast," and reliability is guaranteed separately by the client reconnecting with its seq and pulling backfill. The student stops there, saving the expansion for section 7. This is the rhythm of a mid-to-senior answer — the API just frames the skeleton, the weight comes later.

---

## 4. Chain Together the Core Flows (Business-Level Actions)

This problem has just two business-action storylines: how one score event fans out from the data source to millions of connections, and how a flood of chat messages gets sampled down before being displayed. These two lines are exactly where this problem's weight sits; the business functions themselves are thin — thin because they merely chain together system mechanisms like "pub/sub, fan-out, rate limiting, aggregation." Let's look at score event fan-out first.

Student:

> A goal event comes in, and here's the path it takes: persist a copy to short-term storage (so newly-joined viewers can pull the latest state), publish it to this game's channel, and once each connection gateway is subscribed and receives it, push it down individually to the connections on that node subscribed to this game. The core difficulty is the amplification in that last step — one event gets multiplied by millions here.

```python
class FanoutEventRequest(BaseModel):
match_id: int
event: ScoreEvent

def fanout_score_event(req: FanoutEventRequest) -> None:
# step 1: assign the event the next seq within this game (guaranteeing strict ordering within one game)
# step 2: write it into this game's short-term event cache (relational database or Redis), for new joiners to pull the latest state
#         steps 1 and 2 must guarantee seq stays contiguous with no gaps — this is the precondition for backfill to line up correctly
# step 3: publish the event to the pub/sub system's channel for "this game" (channel = match_id)
# step 4: the "distribution" part of fan-out ends here — one publish corresponds to dozens of gateway nodes each receiving one copy
#         the real amplification happens inside each gateway node (see deliver_to_local_subscribers)
...

def deliver_to_local_subscribers(match_id: int, event: ScoreEvent) -> None:
# step 1: a gateway node receives an event for this game from pub/sub
# step 2: look up all conn_ids subscribed to this game in this node's local memory (could be hundreds of thousands)
# step 3: iterate over these connections, pushing to each one via push_to_connection
#         this step is the "one times hundreds of thousands" amplification, done locally at the gateway closest to the connections
...
```

Interviewer:

> Let me zoom in on this amplification. You said one publish corresponds to dozens of gateways each receiving a copy, and then each gateway multiplies again by hundreds of thousands. So the data source only sends once, but ultimately millions of pushes happen — and that millions-of-pushes work is spread across the dozens of gateways running in parallel, correct?

Student:

> Correct, that's the key point. The amplification can't happen in one place, or that place becomes the bottleneck. The data source sends once (a single publish); pub/sub replicates that single send into dozens of copies (one per gateway — that's dozens-of-times amplification); each gateway then pushes to its own hundreds of thousands of local connections in memory (that's hundreds-of-thousands-of-times amplification). Two stages of amplification: the first stage is carried by pub/sub, which is a small volume; the second stage is carried in parallel by dozens of gateways, each handling only its own share. Millions of pushes get flattened out this way.

This exchange has thoroughly explained "how one event amplifies into millions of pushes" — the single most core mechanism in this whole problem. Next, let's look at the chat line, whose difficulty runs in the opposite direction: it's not one-becomes-millions, but millions-pouring-in needing to be narrowed down to something displayable.

Student:

> Chat runs the opposite direction — it's about how massive writes converge down. Tens of thousands of messages pour in per second; you can't persist every single one, and you can't fully push every single one to millions of people either (that would be tens of thousands times millions — an astronomical number). So you need buffering, rate limiting, sampled aggregation, and in the end only push out a small representative handful.

```python
class DanmakuBatch(BaseModel):
match_id: int
window_ms: int                   # aggregation time window, e.g. 500 milliseconds
sampled: list[str]               # sampled chat text to display
total_count: int                 # how many messages actually came in during this window, used to show "chat density"

def aggregate_and_push_danmaku(match_id: int) -> None:
# step 1: pull all chat messages within a time window from this game's chat buffer queue (could be tens of thousands)
# step 2: sample, keeping only a small handful (say a few dozen) for display; the rest aren't pushed individually
# step 3: tally total_count, so the client can show "chat is dense right now" without needing to receive every message
# step 4: package this batch of sampled + total_count together, and push it down via the same fan-out path as scores
# step 5: asynchronously and in batches, persist the raw chat messages to cold storage (if retention is needed) — never synchronously on the push path
...
```

Interviewer:

> Step 2 only keeps a few dozen sampled messages — for the tens of thousands that get dropped, those users posted and nobody saw them. Isn't that a pretty bad experience?

Student:

> No, it's actually the right call. In a screen-filling-chat scenario, what users want is "atmosphere," not "reading every single message." With tens of thousands flooding in at once, the human eye can't read a single one clearly anyway. So keeping a few dozen representative ones filling the screen, plus using total_count to convey density (e.g. the denser the chat, the fuller the screen looks), gives almost the same feel as "pushing every single one," but at a push volume several orders of magnitude smaller. The person who sent the message also gets immediate feedback (their own client can echo their own message back locally right away) — it's just that others aren't guaranteed to see it. This is a classic trade of "not guaranteeing every message is seen" for "the system can actually hold up."

These two business lines — one about the amplification of fan-out, one about the convergence of writes — are two sides of the same coin for this problem. The functions themselves are thin; the real weight is in the mechanisms they depend on underneath: how pub/sub is chosen, how connections are sharded, how rate limiting works. Now, on to the main event.

---

## 5. Attach the Requirements

At this point, the interviewer will typically steer the conversation toward "how good does this system need to be." This section's dialogue walks through the non-functional requirements one by one, tying each back to the implementation covered earlier. You'll notice this section barely mentions data correctness at all, because that isn't this problem's difficulty — every one of its requirements is asking "can this handle this many connections, this much fan-out, this dense a chat stream."

Interviewer:

> I understand the functionality now. At the non-functional level, what do you think this system cares about most?

Student:

> Let me count them off — mainly five: one, low latency — from a goal happening to appearing on the user's screen, ideally within one or two seconds; two, sustaining millions of long-lived connections; three, the fan-out amplification of one event to millions of people needs to hold up; four, chat surges need to be handled on the write side without overwhelming the push side; five, a reconnect after a dropped connection must not lose events — it must be able to backfill.

Interviewer:

> Let's start with low latency. Goal to screen in one or two seconds — what makes that possible?

Student:

> Two things. One, pushing entirely over long-lived connections rather than polling — the moment an event reaches the gateway it's pushed immediately, saving the waiting gap of polling (I'll expand on why not polling in section 6). Two, fanout_score_event's path is short — data source publishes, gateway subscribes, local push — with no slow steps in between; the persistence step (step 2) is a side path and doesn't block the push.

Interviewer:

> Sustaining millions of long-lived connections — where's the difficulty in that?

Student:

> The difficulty is that a single machine can't handle it — millions of connections won't fit on one box, so it has to be spread across dozens or hundreds of gateway nodes. And it needs to be sharded by match_id, keeping the connections for the same game clustered together as much as possible, so that one event reaching one gateway covers a large batch of subscribers locally, keeping fan-out efficient. I'll go into detail on this in the technology-selection and architecture sections.

Interviewer:

> Why does the fan-out amplification get called out as its own item?

Student:

> Because it's the place most likely to break in this system. One event times millions — if the amplification is concentrated at a single point (say, the data source itself trying to push to every connection), that point will inevitably blow up. It has to be spread across two stages: pub/sub carries the first stage (one becomes dozens), and the gateways locally carry the second stage (dozens becomes millions) — no single place bears the full load alone. This is the core of the whole problem, corresponding to the two-stage amplification in section 4.

Interviewer:

> What about the chat surge?

Student:

> Its pressure runs in a different direction from the others. Score events are "few events, massive fan-out"; chat is "massive writes that need to be narrowed before fan-out." Tens of thousands of messages a second pouring in — writing directly to storage would overwhelm it, and pushing all of them out would overwhelm the network. So you need a buffer queue to shave the peak, per-user rate limiting, then sampled aggregation down to a small handful before pushing. This corresponds to aggregate_and_push_danmaku in section 4.

Interviewer:

> Finally, reconnect-and-backfill. Why is this a hard requirement rather than optional?

Student:

> Because with millions of mobile connections, dropped connections are the norm, not the exception — users switch from WiFi to cellular, go into an elevator, put the app in the background — connections drop constantly. If a goal happens during those few dropped seconds, it must be backfilled on reconnect, or the user sees the wrong score. This is exactly why seq exists from section 2: the client remembers the last seq it received, and pulls whatever it missed in between after reconnecting. I'm explicitly deferring this to section 7 as a deep-dive point — I won't treat it as already solved here.

Notice — this entire section barely mentions "could the data be wrong." It's all about "can it handle the volume, can it backfill after a drop." This is exactly the nature of this finale problem: it hits both of the mid-to-senior track's hardest areas — networking and scale — simultaneously and at full intensity.

---

## 6. Pick Building Blocks for Each Requirement

In real interviews, this technology-selection step is almost entirely the interviewer pressing on each component one by one, asking "what would you pick, why not something else." Let's follow that pattern.

Interviewer:

> Let's start with the most central piece — how do the client and server connect? You want low-latency push.

Student:

> WebSocket long-lived connections, with a connection gateway layer in front. A connection is established once and stays open; when the server has an event, it pushes it down that connection immediately, and the client receives it without doing anything.

Interviewer:

> Why not HTTP polling? If the client asks "any new score?" once a second, doesn't that get you close to real-time too?

Student:

> Short polling doesn't work — two fatal flaws. One is latency: asking once a second means an event waits half a second on average before the next poll picks it up, and the moment a goal happens, everyone polling at once instantly hammers the server. The other is overhead: millions of clients each firing an HTTP request every second, each one rebuilding the connection, carrying a bunch of headers, authenticating — pure waste, since the vast majority of polls come back "nothing new" anyway. Long polling is a bit better (the server holds the request open until there's a message), but each message still means rebuilding a request round trip, and the server has to hold open millions of pending requests. Fundamentally it's still not as good as just using one always-open WebSocket — after a single handshake, messages can be pushed either direction freely, with the overhead flattened down to nearly zero.

Interviewer:

> How does an event get distributed from the data source to those dozens of gateway nodes?

Student:

> Pub/sub. The data source publishes the event to "this game's" channel, and every gateway node subscribed to this game each gets a copy — that's the first stage of amplification. It's a natural one-to-many fit, matching exactly "one event needs to reach dozens of gateways."

Interviewer:

> There's Redis Pub/Sub and there's Kafka for pub/sub — which do you pick, and why not the other?

Student:

> It depends on the need, split into two parts. For purely "fanning out real-time events to each gateway," Redis Pub/Sub is the better fit — it's extremely lightweight, extremely low latency (sub-millisecond), and latency is exactly what matters most on this push path; its lack of persistence is actually fine here, since the push is already best-effort, and anything dropped gets backfilled via the client's seq. I wouldn't use Kafka on this hot path, because it's designed for persistence and high-throughput logging, with latency a notch higher than Redis — heavier than needed for a push that must reach the screen within one or two seconds. But I would use Kafka somewhere else: buffering and shaving the chat surge, and short-term retention of events, where what's needed is "absorb massive writes, be replayable, be consumed asynchronously" — exactly Kafka's home turf. So it's not either-or, it's each in its own role — Redis Pub/Sub handles low-latency fan-out, Kafka handles massive buffering and retention.

Interviewer:

> For chat's massive writes, you said buffering and rate limiting are needed. Why not write every chat message directly to storage, or push every single one?

Student:

> Because the scale doesn't allow it. Tens of thousands per second, writing directly to storage: no storage system can withstand that kind of instantaneous write spike — it would get crushed or badly delayed. Pushing every single one: that's tens of thousands times millions, an astronomical push volume — the network would simply explode. So both ends need to be reined in: on the write side, a queue (Kafka) buffers and shaves the peak, absorbing the surge first, then the consumer side processes it at a manageable pace; then per-user rate limiting drops anyone posting dozens a second; on the push side, sampled aggregation takes tens of thousands of messages in a time window down to a representative few dozen to push, paired with a density counter so the visual impression doesn't feel off. If the raw chat needs to be retained, it's persisted asynchronously in batches to cold storage — never synchronously on the hot path.

Interviewer:

> For a newly-joined viewer, with the game already halfway through, how do they immediately see the current score?

Student:

> Via a short-term event cache. Besides being fanned out, a score event also gets written to short-term storage (Redis, or a small table in a relational database), holding this game's current snapshot and recent event sequence. When a new connection comes in, subscribe_match first pulls a snapshot from here to align to "now," and only then starts receiving increments. This cache also conveniently serves reconnect backfill — a reconnecting client comes with its seq, and the missed events get fetched from here. Why not query the primary database or replay all of Kafka — too slow, and unnecessary; a nearby small cache holding the recent state is enough, one read and you're done.

After going through the full round, the technology-selection skeleton is complete. What's worth reflecting on in this section is that the same category of component (pub/sub) gets split into two roles each with its own job in this problem: Redis Pub/Sub eats latency, Kafka eats throughput, because this problem's read path and write path pressures point in completely opposite directions. Technology selection isn't reciting a list of components — it's clearly working through the trade-offs for this problem's two opposing pressures, one at a time.

---

## 7. Draw the Architecture, Mark the Deep-Dive Points

With the first six steps covered, the architecture diagram is almost self-evident. The student sketches it on the whiteboard, and the interviewer follows up with deep-dive questions along the diagram — this section's weight is entirely in those follow-ups.

Student:

> Let me draw the architecture. It's really two flows running in opposite directions: score events are a "one-in, many-out" fan-out flow, chat is a "many-in, few-out" convergence flow, and both flows ultimately converge at the same connection gateway layer, pushing down to clients.

```mermaid
flowchart TB
Source[Game data source<br/> produces goal/card events] --> FE[Event ingestion service<br/> assigns seq]
FE --> Cache[(Short-term event cache<br/> current snapshot + recent events)]
FE --> PS[[Pub/Sub<br/>Redis Pub/Sub<br/> channel = match_id]]

PS --> GW1[Connection gateway node A<br/> hundreds of thousands of local connections]
PS --> GW2[Connection gateway node B<br/> hundreds of thousands of local connections]
PS --> GW3[Connection gateway node C<br/> hundreds of thousands of local connections]

GW1 -->| individually push| U1[Hundreds of thousands of viewer connections]
GW2 -->| individually push| U2[Hundreds of thousands of viewer connections]
GW3 -->| individually push| U3[Hundreds of thousands of viewer connections]

U1 -. posts chat.-> DQ[[Chat buffer queue<br/>Kafka, shaves the peak]]
DQ --> AGG[Rate limit + sampled aggregation<br/> keep a small handful per window]
AGG --> PS
AGG -. async batch.-> Cold[(Chat cold storage<br/> if retention needed)]

U1 -. reconnect with seq, backfill.-> Cache
```

Student:

> Walking through the diagram: for the score fan-out flow, the data source produces a goal event, the event ingestion service assigns it the next seq for this game, writes it into the short-term cache (for new joiners to align and for reconnect backfill) on one side, and publishes it to the Redis Pub/Sub channel corresponding to match_id on the other; the dozens of gateway nodes subscribed to this game each receive a copy (first-stage amplification), and each gateway looks up its own hundreds of thousands of local connections subscribed to this game in memory and pushes to each individually (second-stage amplification). The chat convergence flow runs the opposite direction: chat messages sent up from viewers' long-lived connections first go into a Kafka buffer to shave the peak, the consumer side does rate limiting and sampled aggregation, narrowing tens of thousands of messages in a time window down to a few dozen plus a density count, and then it flows through the same Redis Pub/Sub fan-out push as scores; if the raw chat needs retention, it's persisted asynchronously in batches to cold storage, never blocking the push path.

The key to these two flows is that both the amplification and the convergence are spread out, never concentrated at any single point: the fan-out amplification is split across two stages, shared between pub/sub and dozens of gateways; the chat convergence completes before pushing, so the volume entering the network is already small. Next, the interviewer picks a few spots to dig into — these are the deep-dive points.

Interviewer:

> First deep-dive point. How are millions of connections sharded by game? For a popular game with millions of connections, are they scattered randomly across all gateways, or is there a scheme to it?

Student:

> There's a scheme — connections for the same game need to be clustered onto as few gateways as possible, based on match_id. The reason is fan-out efficiency: if a game's connections were spread evenly across all one hundred gateways, every single gateway would have to subscribe to that game and receive a copy of every event, making the first-stage amplification a hundredfold; if clustered onto ten gateways, the first-stage amplification is only tenfold. So when a client connects, it gets routed by match_id to the group of gateways responsible for that game (say, using consistent hashing to map games to gateway groups). When a popular game has too many connections for one group to hold, it gets assigned more gateways to spread out horizontally. This keeps fan-out concentrated and efficient, while still scaling elastically with popularity.

Interviewer:

> Following up — one game has millions of connections, another game barely has any viewers, load differs enormously. What then?

Student:

> This is the hot-game problem. You can't allocate the same fixed number of gateways to every game — allocation needs to be dynamic based on popularity: several unpopular games can share one gateway, while a popular game gets its own group, even a dozen gateways. Popularity can be judged by real-time connection count — once it crosses a threshold, trigger scaling up gateways for that game and route new connections to the new gateways. The key is that the sharding granularity is "the game," not "the user," keeping the unit of scaling aligned with the unit of hotness.

Interviewer:

> Second deep-dive point. You've repeatedly said the fan-out amplification splits into two stages. If a game really explodes to ten million connections, would the second stage — "the gateway iterating over hundreds of thousands of connections and pushing to each" — itself become slow enough to break the low latency?

Student:

> It would be a pressure point, and there are two ways to ease it. One, spread a game's connections across more gateways, keeping each gateway's local connection count down to a level that can be pushed through within tens of milliseconds (say, on the order of a hundred thousand per gateway). Two, parallelize and batch the push inside the gateway — use multiple sending coroutines to iterate over connections in parallel, and serialize only once (the same event has the same content for everyone, so serialize once and reuse the bytes). This way each gateway's "hundreds of thousands of pushes" can complete in a very short time, and with dozens of gateways running in parallel too, the whole thing still lands within one or two seconds. The core idea throughout is cutting a big fan-out into many small fan-outs done in parallel.

Interviewer:

> Third deep-dive point. Reconnect-and-backfill. A user drops for three seconds, and two goals happen during those three seconds — how does reconnecting backfill exactly those two, no more, no less?

Student:

> Via seq. The client remembers locally "the last one I received was seq=104." Once it reconnects successfully, it sends a backfill request to the short-term event cache with last_seq=104, the cache returns events 105 and 106, and after the client catches up it continues receiving live increments. Why exactly right, no more no less: because seq is strictly contiguous within a game, and the cache returns the range (104, now] — naturally neither duplicating nor missing anything. I've also thought through the edge case: if the disconnection was too long, and the earliest seq in the cache already exceeds 104 (the backfill range is too large, or it's already been evicted), it degrades to pulling a fresh full snapshot to align to "now," giving up on backfilling event by event, because at that point what the user wants is just "what's the score right now," not every event they missed.

Interviewer:

> One last one. Ordering of push messages. Within the same game, could a user see "score 2-1" before seeing the "goal" event, in the wrong order?

Student:

> Within a single game, I guarantee ordering via seq, and pushing is written in order along a single connection, so events on the same connection won't be out of order. What really needs care is "could passing through multiple stages of fan-out scramble the order": the event ingestion service assigns seq at a single serial point (guaranteeing ordered numbering), Redis Pub/Sub delivers in order for a single channel, and the gateway pushes in order along a single connection — none of the three stages introduces disorder, so the whole path stays ordered end to end. If, for scalability, "assigning seq" were split into multiple parallel instances, that would introduce a risk of disorder — at that point you'd either partition by match_id so the same game always goes through the same numbering instance, or have the client take the seq and do its own reordering buffer. I lean toward the former — keeping numbering serial per game, simple and reliable.

Pulling these deep-dive points together, each covers a different systemic dimension: sharding by game covers connection management, two-stage amplification covers fan-out scale, dynamic hot-game allocation covers burst pressure, seq-based backfill covers reliability, and ordering covers correctness. Together, these dimensions are the entire deep end of this "networking and scale" problem. You don't need to cover every one of these exhaustively in an interview, but proactively raising them and thoroughly explaining one or two is the signal that "I know how deep the water runs here."

---

## 8. Summary

This is the finale of the mid-to-senior practice track, and the article that pushes "thin modeling, thick systems" to its extreme. Looking back, its data model is thin enough to only call out four entities and a few key fields, and among them the most important one, Subscription, isn't even persisted — it only lives in memory. The API also has only three core actions: subscribe, push, post chat. Together these take up less than a third of the article. The real weight rests entirely on the system: how long-lived connections are maintained, how one event fans out to millions of people through two stages of amplification, how a chat surge gets buffered, rate-limited, and sampled down to converge, how connections are sharded by game, how hot spots dynamically scale up, and how a dropped connection backfills via seq. And nearly all of this got worked out through the interviewer probing and the candidate answering, one exchange at a time.

Also notice that the seven-step framework from article 5 wasn't shortened by a single step here either: clarify, model, API, flow, requirements, building blocks, architecture — it all got walked through, just with the effort reallocated, with modeling and API given a light touch, and requirements, building blocks, and architecture landing hard. This is exactly the shared answering approach across the entire mid-to-senior track.

With this, the mid-to-senior practice track (articles 12 through 16) is complete. Five problems, each representing a different center of gravity, together covering the faces most worth practicing at this stage: article 12, podcast streaming, weighted toward storage and networking; article 13, shared scooter operations, weighted toward real-time and geography; article 14, the ticketing system, weighted toward integration and state machines; article 15, buy now pay later, weighted toward consistency and financial correctness; and article 16, this one, weighted toward networking and scale. Looking at these five together, you'll notice that a system design problem's "center of gravity" can be identified and named. Recognizing where a problem's weight sits tells you where to put your effort, what to gloss over in a sentence, and what needs to be explained thoroughly. This ability to "recognize the center of gravity" is worth more than the answer to any single problem.

The next section won't introduce new problems — instead, we move into the retrospective section, going back to lay out the methodology of interview preparation clearly: how to identify a problem's center of gravity within limited time, how to organize your delivery, how to handle follow-up questions, and how to distill these dozen-plus problems into a general playbook that works on any new problem. After doing this many problems, it's time to consolidate them into a method.
