# Graph Database: making relationships themselves a first-class citizen

## 1. Starting from a scenario

Imagine you're building a professional networking site, and one of the core features is "People You May Know." The product logic is straightforward: if A and B have a lot of mutual friends, or A and B both worked at the same company, recommend B to A. The most intuitive way to build this is a relational database with a users table and a connections table, where the connections table records who is friends with whom. Querying a two-hop relationship like "A's friends' friends" can be done with a self-join, and the performance is still tolerable.

The problem shows up once the product moves forward a step. Product managers soon want to expand the recommendation scope to three or four hops, and layer in additional relationship dimensions like "worked at the same company" or "graduated from the same school" into the similarity calculation. That's when the relational database's weaknesses show up:

- **Stitching together multi-hop queries with layered self-joins.** Two hops is still bearable, but three or four hops means repeatedly self-joining the same connections table, which is already painful to write in SQL, and the query optimizer struggles to produce an efficient execution plan for this kind of deeply nested join. As the number of hops increases, the intermediate result set being scanned grows exponentially — on a network with hundreds of millions of users, a four-hop query practically never finishes.
- **Precompute with offline batch processing, refreshed on a schedule.** Precompute multi-hop relationships like "friends of friends" ahead of time in a batch job and store them as a wide table, so queries just read directly from the table, avoiding the cost of a real-time join. But this means the data is inherently stale — a friend a user just added won't show up in recommendations until the next batch run, and as the relationship network grows, the time and resources that batch job itself consumes grow right along with it, making the refresh cycle harder and harder to sustain.

At the root of it: the object actually being queried repeatedly in this kind of scenario isn't a specific user record — it's the relationship itself: who has an edge to whom, whether that edge can be chained into a path, and how long the path is. A relational database demotes relationships to just another ordinary table, and every additional hop means another table join — the deeper the hops, the steeper the cost. Multi-hop traversal is exactly the kind of problem a graph structure is inherently built to handle.

---

## 2. How it solves the problem

A graph database models data directly as nodes and edges: a node represents an entity (a person, a company, a school), and an edge represents a relationship between entities (is friends with, previously worked at, graduated from). Edges can also carry direction and properties (for example, a "became friends" edge can carry a timestamp). The most fundamental difference from a relational database is that a relationship is no longer something that has to be computed on the fly via a join — it's a path that already exists in the data model and can be walked directly. Querying "A's friends' friends" is no longer an expensive table join — it's starting from node A and walking two steps outward along the "friend" edge; whatever nodes you land on at that next layer are directly the answer.

The mental model for reading and writing at this layer shifts accordingly: the application no longer assembles multiple layers of joins in SQL — it describes a traversal path, and the graph database is responsible for walking that path along the edges.

```mermaid
flowchart LR
Client[Client] -->|1 Request recommendation candidates| App[Application service]
App -->|2 Issue two-hop traversal query| Graph[(Graph database)]
Graph -->|3 From the start node<br/> walk two steps along edges| Graph
Graph -->|4 Return the set of nodes at the end of the path| App
App -->|5 Rank and return results| Client
```

Writing a relationship and querying a multi-hop path — the data structures for these two typical scenarios look roughly like this. First, the data submitted when writing a new relationship:

```json
{
"operation": "CREATE_EDGE",
"from_node": {"id": "user:1001", "label": "Person"},
"to_node": {"id": "user:2044", "label": "Person"},
"edge": {
"type": "CONNECTED_TO",
"since": "2026-06-18"
}
}
```

Next, a two-hop traversal query, starting from a given user and finding people who are "friends of friends" but not yet their own friend, to use as recommendation candidates:

```json
{
"operation": "TRAVERSE",
"start_node": "user:1001",
"pattern": "(user:1001)-[:CONNECTED_TO]->(:Person)-[:CONNECTED_TO]->(candidate:Person)",
"filter": "candidate NOT CONNECTED_TO user:1001",
"max_hops": 2,
"result": [
{"candidate": "user:3087", "common_connections": 4},
{"candidate": "user:5522", "common_connections": 2}
]
}
```

With a graph database in place, the team no longer needs to redesign a join every time a new layer of hops is added, nor rely on batch processing to flatten multi-hop relationships into a wide table ahead of time. The query logic itself is simply "walk N steps from the starting point, filtering by some condition along the way" — adding more hops just makes the traversal path longer, rather than causing a step change in query complexity.

---

## 3. Digging into the mechanics

The core mechanism that lets a graph database do multi-hop traversal far faster than a relational database is index-free adjacency: every node directly holds physical pointers to its neighboring nodes, so a single hop of traversal is just following a pointer once, and the cost depends only on how many edges that particular node actually has — not on the total size of the graph. A relational database doing a join, even with an index, is fundamentally a lookup plus a table fetch at every step, and the deeper the join, the closer the overall cost gets to a combinatorial explosion in the traditional sense.

Around this core difference, graph databases and relational databases (with a connections table) make very different trade-offs along several dimensions:

| Dimension | Graph database | Relational database with a connections table |
|---|---|---|
| Multi-hop relationship queries | Performance scales linearly with traversal path length, predictable | Every additional hop adds another join layer, performance drops sharply with depth |
| Data modeling flexibility | Adding a new relationship type is just adding a new edge type, no schema change needed | Adding a new relationship dimension often requires a new table or schema change |
| Aggregation and statistical queries | Not a strength — full-graph scans for statistics tend to be inefficient | A strength — SQL's aggregate functions and execution plans are highly mature |
| Ecosystem and operational maturity | Relatively niche, tooling and team familiarity lag behind relational databases | Mature ecosystem, cheaper to hire for and operate |

Pitfalls that commonly come up in practice at this layer fall into a few categories:

- **The supernode problem.** In real-world social networks, a small number of accounts (public figures, for example) can have connection counts orders of magnitude higher than a typical user. If a traversal passes through this kind of supernode, the number of outgoing edges explodes, and a single query's latency and resource consumption can spiral out of control. A common fix is to cap the number of neighbors expanded from a single node during traversal, or to use approximate sampling instead of exact traversal specifically for these nodes.
- **Unbounded traversal depth causing runaway queries.** If a multi-hop query doesn't cap the maximum number of hops, the number of nodes grows exponentially with the hop count, and after just a few hops the traversal can consume an entire machine's resources. In practice, an explicit upper bound is almost always set on `max_hops` — three to four hops is usually enough to cover most recommendation and risk-control scenarios.
- **Graph databases aren't good at large-scale aggregate analysis.** A graph database is deeply optimized for path traversal, but for full-graph-scan aggregate queries like "compute the average connection count across every user on the network," it's typically less efficient than a dedicated data warehouse. This kind of analytical need is usually handled through a separate offline batch or data warehouse pipeline, with the graph database only responsible for online path queries.
- **Cross-shard traversal in distributed settings.** Once a graph grows too large to fit on a single machine, it needs to be sharded — but a single traversal path can very well cross several shards, and every shard crossing adds another network round trip. How you partition the graph (along which dimension) directly determines whether most queries end up frequently crossing shards, and this is one of the most central and difficult problems in distributed graph database design.

Within the graph database space, Neo4j is the best-known open-source representative, using Cypher as its declarative graph query language; JanusGraph and NebulaGraph take the distributed route, aimed at graphs too large to fit on one machine; among cloud vendors, AWS offers the managed service Neptune. It's also worth noting that in many scenarios relationships really aren't that complex, and a relational database with a connections table plus sensible indexing is enough — bringing in a dedicated graph database is usually only worthwhile once multi-hop queries become a core, high-frequency access path.

---

## 4. Case study: LinkedIn's People You May Know

LinkedIn is the largest professional networking platform in North America, where users maintain their professional identity, build professional connections, share career updates, and look for job opportunities. The platform's homepage has long featured a recommendation module called People You May Know (PYMK), which specifically recommends other users a person might want to add as a connection. The core data structure behind this feature is exactly a professional relationship graph spanning hundreds of millions of users.

Nodes in this graph aren't just of the "person" type — they also include entities like companies, schools, and groups, while edges record different types of relationships: connections, employment history, education history. Generating recommendation candidates is essentially a multi-hop traversal on this graph: starting from the target user, walking one or two hops along the "connected" edge to find second- and third-degree connections, then further filtering and scoring using edge properties like "same company" or "same school."

```mermaid
flowchart TB
subgraph Write path
Event[User action events<br/> add friend / change job / join school] --> Writer[Relationship write service]
Writer -->| Create or update nodes and edges| Graph[(Professional relationship graph database)]
end
subgraph Read path
User[User app] --> API[LinkedIn application service]
API -->| Request candidates| PYMK[PYMK recommendation service]
PYMK -->| Multi-hop traversal query| Graph
PYMK -->| Candidates + graph features| Ranker[Ranking model]
Ranker -->| Final recommendation list| API
API --> User
end
```

In this diagram, the relationship write service is upstream of the graph database, responsible for turning ongoing user actions — adding a connection, updating employment info, joining a school — into new nodes and edges in real time; the PYMK recommendation service is downstream of the graph database, issuing a multi-hop traversal query against this graph every time it generates recommendation candidates, pulling out second- and third-degree connections as a candidate set, then handing them to a ranking model that combines other signals to compute the final display order. The graph database's role in this pipeline is clear: it makes queries like "how many degrees of separation are there between these two people" run in real time and efficiently, without needing an offline batch job over the entire relationship dataset every time. This design delivers direct value:

- **Real-time recommendations**: the moment a user forms a new connection, that edge immediately enters the graph, and the very next recommendation request can use that new relationship, with no need to wait for the next batch refresh.
- **Query efficiency**: traversing second- and third-degree connections expands directly along a node's adjacent edges, with no dependency on multi-layer joins over the entire relationship table — even as the user base scales into the hundreds of millions, the traversal cost of a single recommendation request stays bounded.
- **Modeling extensibility**: when the product later wants to fold new relationship dimensions like "same interest group" or "same online event" into the recommendation signal, that's just adding a new edge type to the graph — no need to redesign the underlying table schema.

This is exactly where a graph database delivers its most characteristic value in real relationship-dense scenarios: storing relationships themselves as edges that are naturally traversable in the graph, turning a multi-hop query that would otherwise require layer upon layer of joins into a natural act of walking along the edges.
