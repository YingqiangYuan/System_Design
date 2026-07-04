# Full-Text Search: making a massive body of text findable in an instant

## 1. Starting from a scenario

Imagine you're building the product search box for an e-commerce website. The database holds millions of product records, each with text fields like title, description, category, and brand. A user types "wireless noise-canceling headphones" into the search box, expecting to see every product whose title or description contains those words, with the most relevant ones at the top.

The most direct implementation is a SQL query against the product table using `LIKE '%wireless noise-canceling headphones%'` against the title field. That query will run, but it won't run fast or accurately:

- **Full table scan, and it gets slower as the table grows.** When `LIKE` has wildcards on both sides, the database's index is completely unusable, so it has to scan and compare row by row. With a product table of a few tens of thousands of rows this feels fine, but once it grows into the millions, a single search can easily take several seconds or more, and the database's CPU gets dragged up too.
- **Matching is too rigid, tokenization is a dead end.** If a user searches "noise-canceling wireless headphones" with the words reordered, or searches a synonym like "earbuds," `LIKE` won't match at all, because it only does a raw substring containment check — it has no concept of word boundaries and no idea whether two words refer to the same thing.
- **There's no concept of relevance.** Even if ten products happen to match, the database still can't tell you which one should rank higher — `LIKE` just returns an unordered set of hits, leaving the application layer to sort things out on its own, blindly.
- **Adding an index doesn't save you either.** Adding a B-tree index to the title field only speeds up prefix matches like "starts with X" — it does nothing for a fuzzy search where the keyword can appear anywhere in the middle of the text.

At the root of it: a relational database's index structures are designed for exact lookups and range lookups, not for answering "does this text contain these words, and which piece of content is most relevant to them." A database can store text, but it can't read it.

---

## 2. How it solves the problem

A full-text search engine's approach is to use a different index structure entirely. Instead of storing data row by row, it first breaks each document into individual words (this step is called tokenization), and builds a table for every word recording which documents that word appears in, how many times, and at what positions. This inverted structure is called an inverted index: a normal index answers "given a row, what fields does it have," while an inverted index answers "given a word, which documents does it appear in."

With an inverted index, searching "wireless noise-canceling headphones" no longer means comparing strings row by row — the query itself gets tokenized too, into "wireless," "noise-canceling," and "headphones," and each of those three words is looked up separately in the inverted index to find which documents it hits. The results are then merged and ranked by a relevance score. This whole process happens inside a dedicated search engine cluster; the application service just forwards the query and forwards back the results:

```mermaid
flowchart LR
Client[Client] -->|1 Enter keywords| App[Application service]
App -->|2 Issue search query| Search[(Full-text search engine<br/> inverted index)]
Search -->|3 Tokenize and look up the inverted index| Search
Search -->|4 Score and rank by relevance| Search
Search -->|5 Return hit results| App
App -->|6 Display search results| Client
Writer[Write service] -.->| Asynchronously index new/updated documents| Search
```

Writing data and reading queries are two separate paths: when product info is created or edited in the database, a copy is asynchronously synced over to the search engine, which handles tokenization and indexing. A user's query never touches the database at all — it only talks to the search engine. Here's roughly what the response structure looks like for a query with hits versus one without:

```json
{
"query": "wireless noise-canceling headphones",
"took_ms": 8,
"total_hits": 342,
"results": [
{
"id": "sku_88231",
"title": "Wireless Active Noise-Canceling Headphones Pro",
"score": 9.82,
"highlight": "<em>Wireless</em> <em>Noise-Canceling</em> <em>Headphones</em> Pro, 40-hour battery life"
},
{
"id": "sku_10245",
"title": "Bluetooth Earbuds, In-Ear, Noise-Canceling Edition",
"score": 6.14,
"highlight": "Bluetooth <em>Earbuds</em> In-Ear <em>Noise-Canceling</em> Edition"
}
]
}
```

```json
{
"query": "invisible teleportation portal",
"took_ms": 5,
"total_hits": 0,
"results": []
}
```

In the first example, both products matched, but the first one — whose title contains all three keywords, more tightly clustered together — got a higher relevance score and ranked first. The response also includes a `highlight` field that wraps the matched words in tags, so the frontend can render highlighting for the user directly. The second example is a complete miss: the search engine doesn't throw an error, it just honestly returns an empty result set — a completely different failure mode from a database query throwing a syntax error or timing out.

---

## 3. Digging into the mechanics

How the inverted index gets built comes down to the analyzer, a key piece of the pipeline. A piece of text goes through tokenization first, then stop words like "the," "a," "is" get stripped out, casing and word forms get normalized (e.g., "Running" and "running" count as the same word) — only after these steps does the text turn into the final terms written into the index. Tokenizing Chinese is harder than English because there are no spaces naturally separating words; search engines typically rely on dedicated Chinese tokenization libraries or a combination of character- and phrase-based strategies to split text, and getting this wrong directly hurts search accuracy.

Ranking relies on a relevance score, and the most widely used algorithm in the industry is BM25. It weighs several factors together: the more times a word appears in a given document, the higher the score, but if that word appears in nearly every document (like "the" or "a"), it gets downweighted; and a shorter document overall, with a higher proportion of keyword occurrences, also scores higher. This scoring mechanism is the most fundamental difference between full-text search and a database `LIKE` — `LIKE` only offers a binary match/no-match judgment, with no concept of relevance at all.

Comparing a few common text-search approaches side by side makes the trade-offs clear:

| Approach | How it works | Trade-offs and use cases |
|---|---|---|
| Database `LIKE` fuzzy matching | Row-by-row scan checking if a string contains a substring | Simple to implement, no extra components needed, but becomes a full table scan once data grows, and doesn't support tokenization or relevance ranking |
| Elasticsearch / OpenSearch | Inverted index plus BM25 relevance scoring, supports tokenization, aggregation, highlighting | The most full-featured, can also do log-analysis-style aggregation queries, but operating a distributed cluster isn't cheap |
| Meilisearch / Typesense | Also based on an inverted index, but trimmed down for ease of use and low latency | Much simpler to deploy and tune than Elasticsearch, good for small-to-medium-scale site search, weaker aggregation/analytics capability |

Nearly every team runs into a few pitfalls when standing up this layer:

- **Data sync lag.** The index is synced asynchronously from the database, so a newly written product might take anywhere from a few seconds to a few minutes before it's searchable in the search engine. This eventual consistency isn't appropriate for scenarios that need strong consistency (like inventory) — align expectations with the business side ahead of time.
- **Tokenization and synonyms not tuned properly.** The default analyzer isn't necessarily suited to domain-specific vocabulary — product model numbers and proper nouns are easily chopped up incorrectly, causing them to become unsearchable. This usually requires a custom dictionary and synonym list to fix, and it's ongoing tuning work after launch, not something you configure once and forget.
- **Index bloat and shard scaling.** An inverted index itself takes up more storage than the raw data, so once data volume grows you need to plan shard count ahead of time — too few shards and you can't scale smoothly later, too many and it drags down performance on a small cluster. This parameter usually needs to be thought through at index-creation time.
- **The cost of a full index rebuild.** Changing tokenization rules or field mappings often requires tearing down and rebuilding the entire index, which can take hours for a large dataset. In production, this is usually handled by building a new index and doing a gradual alias cutover, to avoid interrupting the search service.

Elasticsearch and its open-source fork OpenSearch are the most mainstream implementations in this space, both built on Lucene, a search library written in Java, with a distributed cluster layer, REST API, and aggregation/analytics capabilities wrapped around it. That's why it's not just used for site search — it's also the storage and retrieval engine layer in the ELK log analysis stack.

---

## 4. Case study: GitHub

GitHub is the largest code hosting platform in the world, where developers store code repositories, commit code, and collaborate. Beyond browsing a specific repository, GitHub also offers code search across every public repository site-wide, letting users find which repositories and files a given function name, config snippet, or specific pattern appears in.

The volume of text this search feature has to handle is an enormous body of code files, and repositories have new commits pushed in every day — the index has to cover the existing corpus while also keeping up with incremental updates. This kind of "find by content, and the content keeps changing" need is a textbook use case for a full-text search engine:

```mermaid
flowchart TB
Dev[Developer] -->|git push commits code| Repo[(Code repository storage)]
Repo -->| Fires change event| Pipeline[Indexing pipeline]
Pipeline -->| Tokenize and index| Search[(Elasticsearch cluster)]
User[User] -->| Enters search keywords| WebUI[Code search page]
WebUI -->| Issues query| API[Search service API]
API -->| Query the inverted index and score| Search
Search -->| Return matching files and code snippets| API
API -->| Display results with highlighting| WebUI
```

In this diagram, code repository storage is upstream of the indexing pipeline — every code push fires a change event, prompting the indexing pipeline to re-tokenize the added and modified files and write them into the Elasticsearch cluster. The code search page and the search service API behind it are downstream — a user types a keyword on the page, the request is forwarded through the search service to Elasticsearch, and the matching file list and highlighted code snippets come back to be rendered on the page. This architecture delivers direct value to GitHub:

- **Search that understands code, not just substring containment.** Thanks to tokenization and relevance scoring, searching for a function or variable name can prioritize files that actually define it or call it heavily, rather than randomly hitting a file where the same string happens to appear in a comment.
- **It scales.** The total volume of code across every public repository site-wide is on the order of tens of billions of lines — it's only the inverted index and the horizontal scalability of a distributed cluster that keep a single search's response time down to milliseconds or a few hundred milliseconds at that scale.
- **Incremental indexing keeps pace with the rate of code updates.** The indexing pipeline continuously consumes change events from the code repositories, so newly pushed code becomes searchable quickly, without needing an expensive full rebuild of the entire site's code every time.

This is exactly where full-text search delivers its most characteristic value in real engineering scenarios: turning "find things by content across a massive body of text, and do it fast, accurately, and with proper ranking" from a burden databases are inherently bad at into a capability a dedicated component can reliably handle.
