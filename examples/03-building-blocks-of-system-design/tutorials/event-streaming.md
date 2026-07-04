# Event Streaming: treating a message as a log you can replay

## 1. Starting from a scenario

Imagine you're building a professional networking platform similar to LinkedIn. Every time a user posts an update, edits their profile, or connects with someone, that's a business event. These events are never something only one system cares about: once a post goes out, friends' feeds need to refresh their ranking, the full-text search index needs to ingest the post, the recommendation system needs to add it to its candidate pool and recompute relevance, the data warehouse needs to land it for offline analysis, and the risk system needs to scan it for anomalous behavior. The same event might need to be fully processed, independently, by five or six completely separate downstream systems.

If you try to carry this with a plain message queue, you quickly run into its design assumption: once a message is picked up and processed by a consumer, it's removed from the queue — the default assumption is that this event only needs to be processed once. Before dedicated event streaming solutions existed, teams usually fell back on a few approaches, none of which hold up in this scenario:

- Open a separate queue for each downstream system, and have the producer know about every downstream system so it can publish the same message repeatedly to several queues. The problem: adding a new downstream system means going back and modifying the code on the publishing side, tightly coupling upstream and downstream.
- Use a single queue and let all instances of every downstream service compete to consume from it. The problem: each message in a queue is only picked up and processed by one consumer at a time, so systems like search indexing and recommendations — which should each fully process every event — end up only grabbing disjoint subsets of messages from each other, and none of them gets the complete picture.
- A downstream system goes down or has a bug and misses a batch of messages. Because a message is wiped from the queue the moment it's consumed, there's no way to replay that batch of historical events — you're left watching the data go permanently missing, or patching it back manually with an ad hoc script.

At the root of the problem: the same event data needs to be fully consumed, independently, by multiple systems that are decoupled from each other and run on their own schedules, and a downstream system that errors out needs to be able to go back and re-read history. The message-queue model — where a message is deleted the moment it's consumed — was never designed for this scenario in the first place.

---

## 2. How it solves the problem

Event streaming's approach is to stop treating a message as a one-shot task dispatch, and instead store it as a durable, sequentially appended log that can be read over and over. The producer's only job is to append events to this log in order (in Kafka this log is called a topic, internally split into multiple partitions by key for parallel read/write), with no need to know who's reading downstream at all. Each downstream system acts as an independent consumer group, maintaining its own cursor — called an offset — tracking how far it has read, and advances at its own pace. Events that have been read are not deleted from the log; to replay history, you just rewind the cursor. Here's roughly what this read/write path looks like:

```mermaid
flowchart LR
Producer[Post-publishing service] -->|1 Append event| Topic[(Event log Topic<br/> sharded by partition)]
Topic -->|2a Independent read| CG1[Consumer group: Search index]
Topic -->|2b Independent read| CG2[Consumer group: Feed ranking]
Topic -->|2c Independent read| CG3[Consumer group: Data warehouse]
CG1 --> Offset1[(offset: 8823)]
CG2 --> Offset2[(offset: 8790)]
CG3 --> Offset3[(offset: 8650)]
```

Normal consumption and after-the-fact replay are just two different ways of reading the same log:

```json
{
"topic": "member-activity",
"partition": 3,
"offset": 8823,
"key": "member:552391",
"value": {
"event_type": "post_published",
"member_id": 552391,
"post_id": "9a7f21",
"timestamp": "2026-07-03T09:14:02Z"
}
}
```

```json
{
"consumer_group": "search-indexer",
"topic": "member-activity",
"partition": 3,
"current_offset": 8823,
"action": "seek",
"target_offset": 6000,
"reason": "The indexing service fixed a bug and needs to replay the last two days of events"
}
```

With this log layer in place, adding a new downstream system just means creating a new consumer group that starts reading from any position — with no need to touch the producer's code at all. Once a downstream system that failed gets fixed, it can rewind its own consumer group's offset and backfill everything it missed during that window, without affecting the reading progress of any other consumer group at all, because each consumer group's offset is maintained independently.

---

## 3. Digging into the mechanics

Event streaming has a few core mechanics that differ from a message queue.

- Events with the same key always land in the same partition, which guarantees that the sequence of events for a given key is strictly ordered within that partition — but the topic as a whole, across partitions, makes no global ordering guarantee. That's the trade-off made in exchange for parallel throughput.
- The retention policy is no longer "delete on consumption" — instead, retention is set by a time window or total size, and events stay within that window whether or not they've been consumed. This is exactly what makes replay possible.
- Consumer groups don't interfere with each other — each advances its own offset independently. How far one consumer group has read has no effect on another's progress, which is the key to feeding the same data to multiple systems simultaneously.

When a consumer commits its offset relative to processing a message determines the delivery semantics the system exhibits during failures — this is a core trade-off point:

| Semantics | How it's achieved | Trade-off |
|---|---|---|
| At most once | Commit the offset first, then process the message | A crash during processing means this message is permanently missed, but never duplicated — fine for scenarios that can tolerate occasional data loss, like monitoring samples |
| At least once | Fully process the message first, then commit the offset | A crash after successful processing but before the offset commit causes the same message to be reprocessed on restart — downstream logic must be written to be idempotent |
| Exactly once | Bind the message-processing result and the offset commit into a single atomic transactional write | The cleanest semantics, but the highest implementation and operational complexity, with some throughput cost — not worth it for every scenario |

A few pitfalls that come up often in practice and in interviews:

- Consumer lag: a consumer group's processing speed can't keep up with the production rate, so the gap between its offset and the latest write position keeps growing, showing up in the business as downstream data getting increasingly stale. The fix is to continuously monitor the lag for every consumer group and scale out consumer instances horizontally — the ceiling on scaling is the number of partitions in the topic, since a single partition can only be read by one instance within a given consumer group at a time.
- A poorly chosen partition key causing hot partitions: if a large number of events share the same key (say, everything gets dumped into one fixed key), those events all pile onto the same partition, and the broker hosting that partition becomes a bottleneck while the rest of the partitions sit idle. The fix is to choose a partition key with sufficiently even distribution, like a user ID, rather than a fixed value or a field whose values are heavily concentrated.
- Consumer group rebalancing storms: a change in the number of consumer instances (scaling up, scaling down, crash-restart) triggers a reassignment of every partition within that group, during which consumption briefly stalls or stutters. The fix is to set heartbeat timeouts sensibly and use an incremental rebalancing strategy to reduce how much a single change disrupts the entire group.

Kafka is the de facto standard at this layer; comparable open-source projects include Pulsar and Redpanda, and on the cloud side there's AWS MSK (managed Kafka) and proprietary streaming services like Kinesis. This model was actually born inside the very company described below, to solve exactly the problem described at the start of this article — one event needing to feed multiple systems.

---

## 4. Case study: LinkedIn

LinkedIn is the largest professional networking platform in North America, where users maintain their professional identity, build career connections, browse feeds, and apply for and search jobs. Around 2010, LinkedIn had already accumulated dozens of backend systems evolving independently — internal messaging, the activity feed, search, recommendations, monitoring, and the offline data warehouse were spread across different teams. These systems needed to frequently exchange user behavior and business events with each other, and at the time this ran on a patchwork of custom point-to-point channels and batch export scripts. As the number of systems grew, maintenance cost ballooned, and no one could say for certain how many downstream systems depended on a given piece of data. LinkedIn's engineering team designed Kafka to solve exactly this, consolidating event delivery between every internal system onto a single bus — this is also the birthplace of the Kafka open-source project.

```mermaid
flowchart TB
subgraph Event producers
Web[Website and mobile clients] --> Track[User behavior tracking service]
API[Internal messaging and business services] --> Track
end
Track -->| Write events| Kafka[(Kafka cluster<br/> hundreds of topics)]
Kafka -->| Consumer group: Feed ranking| Feed[Activity feed service]
Kafka -->| Consumer group: Search indexing| Search[Search index builder]
Kafka -->| Consumer group: Offline analytics| Warehouse[(Data warehouse)]
Kafka -->| Consumer group: Real-time monitoring| Monitor[Operations monitoring system]
Kafka -->| Consumer group: Relevance computation| Reco[Recommendation and relevance service]
```

In this diagram, the upstream side of the Kafka cluster consists of user behavior and state-change events generated by the website, mobile clients, and various business services, all written into the corresponding topics through a shared tracking service; downstream hang five or six mutually independent consumer groups, each reading the same events at its own pace, with no dependency on any of the others. This design delivered direct value to LinkedIn:

- Decoupling: adding a new downstream system — say, a later iteration of some recommendation algorithm — just requires subscribing to an existing topic with a new consumer group, with no changes needed to the tracking or event-publishing code at all.
- Replayability: when a downstream system's processing logic gets upgraded, or a bug is found requiring recomputation, its offset can be rewound to reprocess events from a historical window, with no need to ask the upstream side to resend the data.
- A unified event bus: the way data flowed between dozens of previously independent systems converged into a single unified model, with old and new systems alike reading and writing events through the same interface, unifying operational and monitoring conventions as well.

This is exactly where event streaming delivers its most characteristic value in real systems: turning a piece of event data from a one-shot, point-to-point delivery into a shared log that every system can read independently, on demand, and repeatedly — and this is the most fundamental difference from the message-queue model, where consuming a message destroys it.
