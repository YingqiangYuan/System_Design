# Practice Six, Podcast Streaming: The First Problem Weighted Toward Storage and Networking

> This is the first mid-to-senior-level problem in the practice section, targeting 2-5 years of experience. Starting with this chapter, we shift gears as described in chapter 11: the data model and API get covered quickly, hitting only the highlights, and the time and space are handed over to the system. The problem is "design a podcast (or audiobook) streaming app" — think Spotify Podcasts or Apple Podcasts, where you subscribe to shows, listen online, and can also download episodes for offline listening. Its difficulty lives almost entirely in two things: storage (where do you put a mountain of audio files without burning money) and networking (how do you get a file that's hundreds of MB to start instantly worldwide, play without stalling, and support seeking). This chapter is also a demonstration — you'll see just how quickly the modeling part wraps up, and just how much room the system part gets.

---

## 1. Clarification and Scoping

Per the gear shift from chapter 11, starting with this chapter the data model and API get covered quickly, saving the effort for the system. But shifting gears doesn't mean skipping clarification — quite the opposite: this problem has several clarifying questions that directly determine what the system ends up looking like, so they need to be asked up front.

Interviewer:

> Design a podcast streaming app, similar to Spotify Podcasts. Users can subscribe to shows, listen online, and also download episodes for offline listening.

A good candidate doesn't start sketching immediately — they ask about scope first. Notice that every question the student asks below is aimed at "would this answer change my design," not small talk.

Student:

> Let me confirm a few boundaries first. Is this system mainly about the listener's listening experience, or do we also need the creator's upload and management back office?

Interviewer:

> Focus on the listener experience. Creator uploads you can handle simply — no need to build a full creator back office.

Student:

> I understand the core scenarios to be four things: browsing shows, playing an episode online, seeking during playback, and downloading for offline listening. Correct?

Interviewer:

> Correct, just those four.

Student:

> I'd also like to confirm scale. How large is a typical episode file, how many files total, and where are listeners located?

Interviewer:

> An episode is tens to a couple hundred MB. Shows and episodes combined add up to several million files. Listeners are spread across the globe.

At this point the crux of the problem has surfaced: large files, massive scale, global. These three words nearly rule out "this is a data modeling problem" and pin it down as a storage-plus-networking problem. The student should now narrow the scope and write down their assumptions.

Student:

> Let me pin down the scope: focus on the listener side, support online playback, seeking, and offline downloads; skip recommendation algorithms and payment/subscriptions, and keep creator uploads minimal. My prediction is that the technical center of gravity is storage (where to put a mountain of large files without burning money) and networking (how to make playback start instantly worldwide, and support seeking). I'll put my effort there going forward.

---

## 2. Building the Data Model (Quickly)

Chapter 11 covered the mid-level answer: the ER diagram in your head needs to be complete, but you only speak the load-bearing walls out loud. Watch how the student first declares the level of detail in one line, then only calls out the key fields.

Student:

> I'll move quickly through the data model, only calling out core entities and key fields that pull on the system — I won't recite every detail field, to save time for the system part. The core entities are Podcast, Episode, User, and PlaybackProgress. One show has many episodes, and one user has one playback-progress record per episode.

On the whiteboard, they write out key fields for only two entities, and wave off the rest in one line.

**Episode** — only the key fields:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| id | int | Episode identifier |
| podcast_id | int | Which show it belongs to |
| duration_sec | int | Duration, needed for seeking and display |
| status | str | Transcoding status: uploaded / processing / ready — determines whether it can be played |
| variants | list | List of transcoded files at different bitrates — the core of playback and distribution |

**PlaybackProgress**:

| Field | Type | Why it's worth naming |
|------|------|--------------|
| user_id | int | Who |
| episode_id | int | Which episode |
| position_sec | int | Seconds listened to — resume playback depends on this |
| updated_at | datetime | Last update time |

The rest — show title, description, cover art, publish date — are routine metadata, stored in the relational database, with no system-level difficulty.

Interviewer:

> I didn't quite follow the `variants` field — why does one episode need to store "a list of files at different bitrates"?

Student:

> Because one episode's audio isn't stored as a single file — it's transcoded into several quality levels (bitrates). Good network gets high bitrate, poor network gets low bitrate, and `variants` is that list.

This exchange has already brushed up against the problem's first system decision: multiple bitrates. The student doesn't expand on it — they just plant the seed and leave it for the selection and architecture discussion later. That's the point of "naming key fields": it's a door leading into the system, not a checklist to recite exhaustively.

---

## 3. Growing an API From the Model (Only the Core Endpoints)

The API also only covers two or three core endpoints, with the rest grouped and waved off. Watch the student declare this first, then define only the load-bearing ones.

Student:

> I'll only cover the core endpoints for the API too. What best captures this problem's system characteristics are "get a playback URL" and "save playback progress" — the rest, like browsing and subscribing, are standard CRUD, and I won't expand on them. Let me define a few low-level primitive operations first.

```python
from pydantic import BaseModel

class Variant(BaseModel):
bitrate_kbps: int                # bitrate, e.g. 64 / 128 / 320
file_key: str                    # this bitrate's file key in object storage

class Episode(BaseModel):
id: int
podcast_id: int
duration_sec: int
status: str                      # "uploaded" | "processing" | "ready"
variants: list[Variant]

def get_episode(episode_id: int) -> Episode:
# step 1: read this episode from the metadata store, including its variants list
...

def build_cdn_url(file_key: str) -> str:
# step 1: turn the object-storage file_key into a signed, time-limited CDN playback URL
# step 2: the signature prevents hotlinking; the expiry keeps the link from being forwarded indefinitely
...

def save_progress(user_id: int, episode_id: int, position_sec: int) -> None:
# step 1: write or update this user's playback progress for this episode
# step 2: this write is very high-frequency (every few seconds during playback), so where it's stored needs special thought (see section 6)
...
```

Interviewer:

> Why doesn't `build_cdn_url` just return the object storage address directly — why turn it into a CDN URL, and a signed one at that?

Student:

> If we return the object storage address directly, users worldwide would fetch across oceans from the origin, which is both slow and risks overwhelming the origin. So we route through a CDN so people fetch from somewhere nearby. The signature and expiry prevent hotlinking — a URL shouldn't be capturable and reshared indefinitely to freeload bandwidth.

This one small function already embeds two key decisions for this problem: distributing via CDN, and signed/time-limited URLs. The student stops there, leaving "why CDN, how to prevent hotlinking" for sections 6 and 7. That's the rhythm of a mid-level answer — the interface just sketches the skeleton, the weight comes later.

---

## 4. Stringing Together the Core Flow (Business-Level Actions)

There are three business actions: start playback, save progress, and download for offline. Playback is the main flow — let's see how it strings the primitives together first.

Student:

> The playback business function strings together "fetch the episode, pick a bitrate based on network speed, build the CDN URL, and read the resume position."

```python
class StreamRequest(BaseModel):
user_id: int
episode_id: int
network_kbps: int                # client-reported current network speed

class StreamResponse(BaseModel):
playable: bool
stream_url: str | None = None    # CDN playback URL at the chosen bitrate
resume_at_sec: int = 0           # where playback last stopped, for resume
message: str | None = None

def stream_episode(req: StreamRequest) -> StreamResponse:
# step 1: get_episode fetches the episode; if status isn't ready (still transcoding), return not-playable
# step 2: pick a suitable bitrate variant based on network_kbps
#         good network picks high bitrate, poor network picks low bitrate — this is "adaptive bitrate"
# step 3: build_cdn_url turns the chosen file into a signed CDN URL
# step 4: read this user's playback progress for this episode, to get resume_at_sec
# step 5: return the CDN URL plus the resume position; the player starts from resume_at_sec
...
```

Interviewer:

> Step 5 says "start from minute 30" — how does the player do that without downloading the first 30 minutes entirely?

Student:

> Through HTTP Range requests. The player can ask the CDN for just "bytes X through Y of this file" rather than the whole thing. Seeking, streaming while downloading, and resume-from-last-position are all built on top of it.

Range requests are a key mechanism at the networking layer — the student names it here and leaves the details for section 7. The other two business actions are much thinner — let's look at both together.

Student:

> Saving progress and offline download are both very thin.

```python
def resume_or_save_progress(user_id: int, episode_id: int, position_sec: int) -> None:
# step 1: the player calls this every few seconds; save_progress updates the progress
# step 2: this is a high-frequency write, so it needs to land somewhere that can afford it, then get aggregated asynchronously (see section 6)
...

class OfflineDownloadResponse(BaseModel):
file_urls: list[str]             # download URLs at each bitrate; the client picks one to download in full

def prepare_offline_download(user_id: int, episode_id: int) -> OfflineDownloadResponse:
# step 1: get_episode to fetch the variants
# step 2: build_cdn_url for each variant, with a longer expiry, enough time for the user to finish downloading
#         return all the bitrate URLs, and let the client pick one based on its own preference
# step 3: return the download URLs; offline download just means pulling the whole file to the device, and playback afterward needs no network
...
```

All three of these business functions are thin — the real weight isn't in their code, but in what they depend on behind the scenes: where the file lives, how the CDN distributes it, whether progress can be written that fast, and who does the transcoding. That's the hallmark of a mid-level problem — the functions are thin, the system is thick. Now let's get into the main event.

---

## 5. Attaching Requirements

At this point, the interviewer usually steers the conversation toward "how good does this system need to be." This section's dialogue walks through the non-functional requirements one by one, with each one tied back to something in the implementation.

Interviewer:

> I understand the functionality. What do you think this system should care about most at the non-functional level?

Student:

> Let me count them — five main ones: playback needs to start fast and not stall; storing a massive number of files without burning money; being fast for users worldwide; smooth seeking and resume; and handling this high-frequency progress write.

Interviewer:

> Start with the first one, fast startup. When a user taps play, how quickly do you want sound to come out, and how do you achieve that?

Student:

> The target is one to two seconds. Two things make that happen: first, step 3 of `stream_episode` places the file on a CDN edge node close to the user, so the first byte arrives fast; second, step 2's adaptive bitrate automatically drops quality when the network is poor, preferring lower audio quality over stalling.

Interviewer:

> On the massive file count — how big exactly, and why is it a problem?

Student:

> Millions of episodes, each tens of MB, each stored at multiple bitrates — the total reaches hundreds of TB, even petabytes. That alone rules out putting audio in a relational database; it has to go into object storage. And the cost would be frightening otherwise, so we need hot/cold tiering: popular new episodes go in the standard tier, episodes nobody's listened to in years automatically sink to a much cheaper archive tier, at several times the price difference. I'll go into this more during the component-selection discussion.

Interviewer:

> Being fast for users worldwide — where's the actual difficulty?

Student:

> The difficulty is physical distance. A user in Tokyo listening to audio stored in the US is going to be slow and stall no matter what, because of the speed of light. We rely on a CDN to cache popular content at the edge node closest to them, so they fetch nearby instead of crossing the Pacific every time.

Interviewer:

> Seeking and resume — you mentioned Range earlier. Say more about progress itself.

Student:

> Seeking and resume rely on two things working together: the position (seconds listened to) is stored in PlaybackProgress, and the on-demand audio fetch relies on Range requests. Put together, they support "close the app, pick up tomorrow on a different device, right where you left off."

Interviewer:

> Last one, high-frequency progress writes. Why call that out specifically?

Student:

> Because its write load is on an entirely different scale from everything else. Every listener currently playing has their player writing progress every few seconds — with hundreds of thousands of concurrent listeners, that's hundreds of thousands of writes per second. But each write is tiny, and losing a second or two doesn't matter. This "high-frequency, small, loss-tolerant" write needs its own dedicated storage choice — shoving it straight into the primary database would flood it.

Notice that this entire section barely mentions data-modeling correctness, because that's not this problem's difficulty. Every requirement here is asking "is it big enough, far enough, frequent enough, can it hold up." This is exactly the watershed between junior and mid-level problems: junior problems' requirements mostly ask "did the numbers come out right," mid-level problems' requirements mostly ask "can it hold up under the volume."

---

## 6. Choosing Building Blocks for Each Requirement

In real interviews, the component-selection step is almost entirely the interviewer pressing on component after component, asking "what do you pick, and why not something else." Let's follow that pattern.

Interviewer:

> Start with storage. Where do these audio files go?

Student:

> Object storage, like S3, with hot/cold tiering enabled. Audio is large, numerous, static files — object storage is cheap, scales close to infinitely, and pairs naturally with a CDN.

Interviewer:

> Why not a relational database? Why not build your own distributed file system?

Student:

> A relational database won't work — stuffing tens-of-MB audio files in as BLOBs would blow up the database, and backup and scaling would become a nightmare; a relational database should store metadata, not the files themselves. Building a distributed file system yourself isn't worthwhile either — deploying storage globally, maintaining multiple replicas, and tolerating failures is all operational work that a managed object storage service already handles for you, so there's no reason to reinvent it. Hot/cold tiering means popular new episodes go in the standard tier, and episodes untouched for years sink to the archive tier, which is how we bring the cost down.

Interviewer:

> For global distribution, you mentioned a CDN. Why not let users fetch straight from object storage?

Student:

> Two reasons. One, it's slow — the origin lives in one place, and users fetching across oceans directly hit high latency. Two, it's dangerous — if one episode suddenly goes viral, hundreds of thousands of users hitting the origin in the same second would take it down. A CDN caches content at edge nodes worldwide, so users fetch nearby, which is both fast and resilient to sudden spikes, and the origin only gets hit once per cache miss at the edge.

Interviewer:

> What about running your own edge nodes?

Student:

> Theoretically possible, but the cost and operational burden of deploying globally far exceed a managed CDN, unless you're at a scale so massive that self-hosting becomes cheaper — otherwise it's not worth it.

Interviewer:

> Where does metadata go?

Student:

> Relational database, storing Podcast, Episode, User, and so on. The data is neatly relational, and the volume is several orders of magnitude smaller than the audio — just a few million rows — which a relational database handles easily, with transactions and joins working more smoothly too. No need for NoSQL here.

Interviewer:

> That high-frequency playback-progress write you mentioned needing special handling — what do you pick?

Student:

> A key-value store built for high-frequency writes, like Redis or DynamoDB, with asynchronous batch aggregation back to the relational database for long-term retention. Why not write straight to the relational database — because this kind of tens-of-thousands-per-second high-frequency small write would flood the database's connections and transactions, which isn't worth it. A key-value store is built for high-concurrency small reads and writes — absorb the writes first, then aggregate slowly, balancing write pressure against durability.

Interviewer:

> What about transcoding?

Student:

> An asynchronous task pipeline, a queue plus a transcoding service. Transcoding is slow, and it absolutely can't block the upload endpoint and leave the creator waiting. It also can't happen in real time during playback — otherwise the same episode being listened to ten thousand times means transcoding it ten thousand times, pure waste. Transcode once after upload, store it as multiple variants, and every playback afterward just fetches — much more efficient.

After a full round of questions, the selection skeleton is in place. What's worth reflecting on in this section is that the reasoning behind each "why not this" is different every time: a relational database is a capability mismatch for storing files, direct-to-object-storage can't survive hot spots, real-time transcoding is wasteful duplication. Component selection isn't reciting a list of components from memory — it's clearly explaining the trade-offs specific to this problem's actual pressures, one at a time.

---

## 7. Drawing the Architecture, Marking Where to Dig Deeper

With the previous six steps talked through, the architecture diagram nearly draws itself. The student sketches it on the whiteboard, and the interviewer follows up along the diagram with deep-dive questions — that's where this section's weight lives.

Student:

> Let me sketch the architecture. It's really two chains: one is the write chain for content coming in, the other is the read chain for users pulling content out.

```mermaid
flowchart TB
Creator[Creator uploads raw audio] --> Ingest[Upload intake]
Ingest --> Raw[(Object storage: raw file)]
Ingest --> MQ[Transcoding queue]
MQ --> Transcode[Transcoding service: generate multiple bitrates]
Transcode --> Store[(Object storage: bitrate variants<br/> hot in standard tier / cold sinks to archive)]
Transcode --> Meta[(Metadata DB: update status=ready, write variants)]

Listener[Listener app] --> Svc[Streaming service]
Svc --> Meta
Svc --> Prog[(Progress KV<br/> asynchronously aggregated back to metadata DB)]
Svc -->|returns signed CDN URL| Listener
Listener -->|Range request pulls audio| CDN[CDN edge node]
CDN -->|cache miss falls back to origin| Store
```

Student:

> The write chain works like this: the creator uploads the raw audio, which lands in object storage first, while a task also goes into the transcoding queue; the transcoding service converts it to bitrates like 64, 128, and 320 in the background, stores them back to object storage, and finally updates the metadata database to mark the episode ready and write the variants. It's all asynchronous, so the creator can move on right after uploading. The read chain works in reverse: the listener taps play, the request hits the streaming service, which looks up the metadata, picks a bitrate based on network speed, generates a signed CDN URL, and returns it along with the resume position read from the progress KV store; the player takes the URL and uses Range requests against the nearest CDN edge node — served directly if cached, and falling back to object storage once, then caching it, if not.

These two chains barely overlap, and that's exactly why the system can handle the volume: the write chain's slowness (transcoding) doesn't affect reads, and the read chain's heat (CDN caching) doesn't push back on storage. Next, the interviewer picks a few spots to dig into — these are the deep-dive points.

Interviewer:

> A hit episode just went live and edge nodes haven't cached it yet — what happens?

Student:

> You'd get an origin stampede. The moment it goes live, a flood of users arrives, every edge node misses, and they all fall back to origin at once, potentially overwhelming it. The fix is proactive warming — push popular content to edge nodes before it goes live, so the first wave of users also hits the cache instead of waiting on natural cache-fill. Which content should be pre-warmed can be predicted from subscriber count and anticipated demand.

Interviewer:

> A user walks from WiFi into the subway and their network speed suddenly drops — what happens?

Student:

> That's exactly what adaptive bitrate handles. The player continuously monitors download speed and buffer margin while playing; when it detects a network drop, it switches to a lower bitrate at the next audio segment boundary, so playback doesn't stop, it just drops a quality notch; when the network recovers, it switches back up. The key is the switch happens at a segment boundary, so it feels smooth.

Interviewer:

> How do you prevent someone from downloading an offline file and sharing the link everywhere?

Student:

> Through the signature and expiry in `build_cdn_url`. The download URL is signed and only valid long enough for this user to finish this one download — once it expires, any forwarded link stops working quickly. For stronger protection you could also bind the URL to the user.

Interviewer:

> Progress written every few seconds — isn't that too frequent?

Student:

> It can be, so you can batch it client-side — say, only report every 10 to 15 seconds, or only on pause, episode switch, or exit — trading a small amount of "at most a dozen seconds of lost progress" for a large drop in write volume. It's a classic case of trading a tolerable precision loss for reduced system pressure.

Rounding up these deep-dive points, each one pulls on a different system dimension: warming pulls on networking and caching, adaptive bitrate pulls on networking and user experience, offline authorization pulls on security, and progress reporting pulls on write pressure. You don't have to cover every one of them in an interview, but proactively calling them out and thoroughly digging into one or two is the signal that "I know how deep the water goes here."

---

## 8. Summary

This is the first problem that truly "goes upstairs." Looking back, its data model is thin — only three or four entities and a few key fields — and its API has only three core actions, together taking up less than a third of the whole discussion; the real weight sits entirely on system questions like how storage gets tiered, how the CDN distributes content, how transcoding runs asynchronously, and how progress writes survive high frequency — and nearly all of it came out through the interviewer asking follow-ups and the candidate responding, one exchange at a time. This is exactly the mid-level answer described in chapter 11: wrap up the foundation in one sentence, and spend the effort upstairs.

Also notice that the seven-step framework from chapter 05 wasn't shortened at all — clarify, model, API, flow, requirements, component selection, architecture — every step still happened, just with the effort reallocated: the modeling steps get a light touch, while requirements, component selection, and architecture land hard.

Next chapter switches to a different problem: a shared scooter operations system, where the center of gravity moves from "storage and networking" to "real-time and geography" — you'll see another face of system design.
