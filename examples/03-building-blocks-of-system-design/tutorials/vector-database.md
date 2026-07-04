# Vector Database: Retrieval by Similarity Instead of Exact Match

## 1. Starting With a Scenario

Imagine you're building a "you might also like" feature for a music streaming app. What the product manager wants is: after a user finishes listening to a song, the system immediately surfaces ten songs with a similar listening feel to slot into the playlist — not necessarily by the same artist, not necessarily the same genre, but close along more abstract dimensions like arrangement structure, rhythm, and timbre. What the engineering team has to work with is a string of numbers computed for every song — say, a few-hundred-dimensional floating-point vector — produced by an audio analysis model or a collaborative filtering model. This vector captures the song's position in a "listening feel" space: the closer two songs' vectors are, the more similar they sound.

The problem is that this kind of similarity query can't be expressed with the equality or range queries a typical database supports. SQL's WHERE clause is great at answering questions like "genre equals rock" or "release year greater than 2015" — exact matches or range queries — but it can't answer "which songs have a timbre vector closest to this one," because a vector has no natural ordering, and no single dimension on its own tells you anything about overall similarity.

Before adopting a dedicated solution, teams typically fall back on two approaches, both with an obvious ceiling:

- **Brute-force computation over the entire dataset**: compute the distance (e.g. cosine similarity) between a new song's vector and every one of the millions of songs in the catalog, sort, and take the closest batch. The logic is simple and direct, but the computation grows linearly with catalog size — once the catalog reaches tens of millions of songs, a single query has to scan the entire catalog, and there's no way to keep real-time request latency under control.
- **Fall back to manually assigned tags**: settle for coarse filtering using genre, era, mood, and other manually or semi-automatically assigned tags, treating songs with the same tag as similar. This skips vector computation entirely, but tags are discrete, a limited set of categories, and songs sharing the same tag can sound wildly different from each other. Plus, tagging new songs depends on manual effort or rules, so coverage is incomplete and can't keep pace with catalog growth.

At the root of it, the core problem is that similarity itself is continuous and high-dimensional — it can't be approximated with discrete categories or exact matches — while the brute-force approach of computing distances one by one simply doesn't hold up at scale.

---

## 2. How It Solves the Problem

The idea behind a vector database is to represent every piece of data as a high-dimensional vector (called an embedding, usually produced by a machine learning model) and store it in an index specifically optimized for similarity search. At query time, instead of providing an exact filter condition, you provide a query vector, and the database returns the closest batch of results in vector space — a process called approximate nearest neighbor search.

The word "approximate" matters here: to bring query speed down from scanning the entire dataset to milliseconds, a vector database gives up the guarantee of finding the absolute single nearest neighbor, in exchange for finding a batch of results that are close enough with very high probability. What index structures make this possible is covered in section 3.

The request flow through this layer looks roughly like this:

```mermaid
flowchart LR
Client[Client] -->|1 new song or user features| Embed[Embedding Model]
Embed -->|2 generate query vector| VDB[(Vector Database: approximate nearest neighbor index)]
VDB -->|3 return top-K IDs and distances| App[Recommendation Service]
App -->|4 look up details by ID| Meta[(Metadata Store)]
Meta -->|5 attach song info| App
App -->|6 return recommendation list| Client
```

Writing a piece of data typically means storing the vector itself alongside its business metadata:

```json
{
"operation": "UPSERT",
"id": "track_48213",
"vector": [0.0182, -0.1345, 0.0921, "...", 0.0456],
"dimensions": 256,
"metadata": {
"title": "Weightless",
"artist": "Aurora Fields",
"genre": "ambient pop"
}
}
```

Querying provides a vector, and what comes back is a batch of candidate IDs with distance scores — smaller means closer:

```json
{
"operation": "QUERY",
"vector": [0.0175, -0.1290, 0.0887, "...", 0.0502],
"top_k": 10,
"results": [
{ "id": "track_91027", "distance": 0.043 },
{ "id": "track_20456", "distance": 0.051 },
{ "id": "track_77310", "distance": 0.058 }
]
}
```

With this layer in place, the recommendation service's logic becomes: take a song's or a user's vector, and ask the vector database directly for the nearest batch of candidates. What comes back is IDs and distance scores — the title, cover art, and other information actually shown to the user is still looked up by ID from some other store and attached afterward. A vector database typically doesn't take on the job of storing and serving that kind of structured field itself.

---

## 3. Under the Hood

There are several mainstream approaches to approximate nearest neighbor indexing, each trading off index build cost, query speed, recall (how close the results are to the true nearest neighbors), and memory footprint differently:

| Index type | Core idea | Trade-offs |
|---|---|---|
| Flat (brute-force scan) | No index built; at query time, compute the distance to every vector in the dataset | 100% recall, but query latency grows linearly with data size — only suitable for small datasets or as a recall baseline |
| Tree-based, e.g. Annoy | Recursively partition the vector space with random hyperplanes into a forest of binary trees; queries descend the trees to candidate leaf nodes | Fast to build, and the index file can be memory-mapped read-only and shared across processes; low query latency, with recall traded off against the number of trees |
| Graph-based, e.g. HNSW | Organize vectors into a multi-layer proximity graph; queries descend layer by layer from a sparse top layer to find nearest neighbors | Recall and query speed are usually better than tree-based methods, but index construction is slower and updating a single item is more expensive |
| Quantization-based, e.g. IVF combined with PQ | First cluster into buckets to narrow the search space, then compress vectors into short codes to reduce memory footprint | Smallest memory footprint, good for extremely large datasets, but compression sacrifices some accuracy |

There are a few pitfalls in this layer that are hard to avoid in practice:

- **The recall vs. latency trade-off**: approximate nearest neighbor search, by definition, doesn't guarantee hitting the true nearest neighbor 100% of the time. In practice, you tune parameters like candidate count, number of trees, or graph connectivity to find a balance between query latency and recall that the business can live with — pushing any single parameter to its extreme isn't necessarily better.
- **The curse of dimensionality**: as vector dimensionality increases, pairwise distances between most points tend to converge, and distance itself becomes less discriminative. Blindly increasing embedding dimensions doesn't necessarily improve results — usually you need business experiments to settle on an appropriate dimensionality rather than assuming bigger is always better.
- **Index and data falling out of sync**: vector databases generally handle bulk index rebuilds well, but support for frequent single-item updates is generally weaker than in traditional databases. Whenever the embedding model gets upgraded, old and new vectors often end up in different semantic spaces that can't be directly compared — which usually means regenerating vectors for the entire dataset and rebuilding the index from scratch, rather than incrementally updating part of it.
- **Combining vector search with structured filtering**: business requirements often call for finding similar items while also satisfying some condition like a category or price range. Pure vector indexes aren't natively good at this kind of hybrid filtering — engineering teams typically layer structured filtering before or after retrieval, or rely on specialized optimizations that certain database products build for exactly this case.

Because this is a general enough and frequent enough problem, recent years have seen a number of dedicated products emerge, such as Milvus, Qdrant, Weaviate, and Pinecone. At the same time, many existing databases have added vector search as a new capability, such as PostgreSQL's pgvector extension, Elasticsearch, Redis, and AWS's OpenSearch and Aurora.

---

## 4. Case Study: Spotify

Spotify is a well-known North American music streaming subscription platform, where users stream a massive catalog online. One of the platform's core experiences is personalized recommendation — like the weekly-refreshed Discover Weekly playlist, its radio feature, and related-artist recommendations on song detail pages.

In 2013, Spotify's engineering team open-sourced an internal library called Annoy (short for Approximate Nearest Neighbors Oh Yeah), which uses a forest of random-projection trees for approximate nearest neighbor search, purpose-built to power music-similarity recommendation scenarios.

```mermaid
flowchart TB
subgraph Offline Pipeline
Play[User plays and saves] --> CF[Collaborative Filtering and Audio Analysis Models]
CF -->| generate song vectors| Build[Batch-build Annoy Index]
Build -->| produce read-only index file| Store[(Index File Storage)]
end
subgraph Online Serving
Store -->| distributed to serving instances| Worker[Recommendation Service Instances, memory-mapped index file]
Client[User App] -->| request related songs or radio| API[Recommendation Service API]
API --> Worker
Worker -->| return most similar candidates| API
API -->| ranking and filtering| Client
end
```

In this diagram, upstream is an offline pipeline that continuously produces user behavior data and audio features, periodically recomputing vectors for the entire catalog and batch-building them into an Annoy index file. Downstream is the user-facing recommendation service — features like related artists and personalized radio — which queries this index in real time to get candidate songs, then ranks and filters them before returning results to the client. The index file itself is designed to be read-only and can be opened via memory mapping, which means multiple service processes running on the same machine can share the same in-memory mapping of the index file, instead of each process loading its own copy and duplicating memory usage. This saves a substantial amount of memory in scenarios that require scaling out to a large number of service instances.

- **Scale**: Annoy was designed from the outset to run approximate nearest neighbor search over catalogs of tens of millions of songs, while keeping memory usage within an acceptable range.
- **Update cadence**: the index is rebuilt offline in batches, which matches the actual business cadence — the catalog and user behavior don't need second-level update freshness. Not chasing real-time writes buys a simpler architecture and more stable query performance.
- **Reusability**: the same similarity search capability is used across multiple different recommendation scenarios — related artists, personalized radio, Discover Weekly — without building a separate retrieval pipeline for each one.

This is the most representative value of vector databases, and purpose-built index libraries like Annoy, in real recommendation systems: turning the problem of finding similar items from a brute-force computation that slows down linearly with data growth into an approximate retrieval problem that trades a small amount of precision for millisecond-level response times.
