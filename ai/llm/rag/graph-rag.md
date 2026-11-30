# GraphRAG

Notes as of 2026-11-28. Star counts come from one comparison dated 2026-11-10 and are approximate; other sources disagree, especially for LightRAG. Licences and project details not listed in the sources are from general knowledge and marked "check".

## What it is

**GraphRAG** is retrieval-augmented generation (RAG) that retrieves from a **knowledge graph** instead of, or as well as, a pile of text chunks. An LLM first extracts entities and relationships from your documents into a graph. At question time, the system walks that graph to collect connected facts and hands them to the model.

```text
 INDEXING (once, LLM-heavy)
 documents ─► chunks ─► LLM extracts ─► knowledge graph ─► communities ─► summaries
                         entities +       (nodes = entities,  (clusters of    (one per
                         relations         edges = relations)   related nodes)  cluster)

 QUERYING
 question ─► find matching entities ─► expand to neighbours / paths ─┐
          └► (global questions) use community summaries ─────────────┼─► LLM ─► answer
          └► (optional) plain vector search over chunks ─────────────┘
```

### Why not plain vector RAG

Vector RAG finds chunks that *look similar* to the question. It struggles when the answer needs facts joined across documents.

| Question | Vector RAG | GraphRAG |
|---|---|---|
| "What does the refund policy say?" | good: one chunk holds the answer | works, but overkill |
| "Which suppliers of our top customer were affected by the 2025 port strike?" (multi-hop) | weak: the facts sit in different documents | good: customer → suppliers → event is a graph path |
| "What are the main themes across these 2,000 reports?" (global) | weak: no single chunk summarises everything | good: community summaries cover the whole corpus |

### Retrieval modes

* **Local search** — start from entities in the question and expand to their neighbours. Best for specific, multi-hop questions
* **Global search** — answer from community summaries. Best for "overall / main themes" questions
* **Hybrid** — combine graph results with ordinary vector or keyword search; most production systems do this

### Costs and limits

* **Indexing is expensive.** An LLM call reads every chunk to extract entities, which can cost many times more than embedding alone
* **Updates can be slow.** Microsoft GraphRAG typically re-runs community clustering over the whole dataset when documents are added. Newer libraries such as LightRAG and Graphiti support incremental updates
* **Extraction quality caps answer quality.** Missed or duplicated entities, such as "IBM" and "International Business Machines" as two nodes, break the paths
* **Not worth it for simple lookups.** Use plain vector RAG unless questions need cross-document reasoning or corpus-wide summaries

## Common open-source libraries

| Library | Maker | Approach / strength | Licence | Stars (approx.) |
|---|---|---|---|---|
| [Microsoft GraphRAG](https://github.com/microsoft/graphrag) | Microsoft Research | the original: entity graph + Leiden communities + summaries; local and global search. Described as in maintenance mode | MIT | ~36.6k |
| [LightRAG](https://github.com/HKUDS/LightRAG) | HKU Data Intelligence Lab | lighter and cheaper than Microsoft's; dual-level (low/high) retrieval; incremental updates. Recommended for document Q&A | MIT (check) | ~40.6k (another source says 15k+) |
| [Graphiti](https://github.com/getzep/graphiti) | Zep | **temporal** knowledge graph for agent memory; tracks when facts change; incremental, real-time | Apache-2.0 (check) | ~32.7k |
| [Cognee](https://github.com/topoteretes/cognee) | Topoteretes | agent memory on a self-hosted knowledge graph plus vectors | Apache-2.0 (check) | ~33.2k |
| [Neo4j GraphRAG for Python](https://github.com/neo4j/neo4j-graphrag-python) | Neo4j | first-party, long-term-supported package for graph RAG on Neo4j | Apache-2.0 | ~1.3k |
| [nano-graphrag](https://github.com/gusye1234/nano-graphrag) | community | small, hackable reimplementation of Microsoft GraphRAG | MIT (check) | not checked |
| [fast-graphrag](https://github.com/circlemind-ai/fast-graphrag) | Circlemind | PageRank-based retrieval, aimed at lower cost | MIT (check) | not checked |
| [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | OSU NLP Group | memory-inspired; Personalized PageRank over an entity graph | MIT (check) | not checked |
| [KAG](https://github.com/OpenSPG/KAG) | Ant Group (OpenSPG) | knowledge-augmented generation with logical-form reasoning; aimed at professional domains | Apache-2.0 (check) | not checked |
| [GraphRAG-SDK](https://github.com/FalkorDB/GraphRAG-SDK) | FalkorDB | graph RAG on the FalkorDB graph database | check | not checked |
| [AWS GraphRAG Toolkit](https://github.com/awslabs/graphrag-toolkit) | AWS Labs | graph RAG on Neptune and other AWS stores | Apache-2.0 (check) | not checked |

Framework building blocks, if you already use one:

* **LlamaIndex** — `PropertyGraphIndex` builds and queries a property graph from documents
* **LangChain** — `LLMGraphTransformer` extracts a graph into Neo4j and similar stores, plus graph QA chains

## Which to pick

| Need | Pick |
|---|---|
| Q&A over a document collection, low cost | LightRAG |
| Corpus-wide summaries, reference implementation | Microsoft GraphRAG, or nano-graphrag to learn how it works |
| Agent memory where facts change over time | Graphiti or Cognee |
| Neo4j is already your database | Neo4j GraphRAG for Python |
| Already on LlamaIndex or LangChain | their built-in graph indexes |
| On AWS | AWS GraphRAG Toolkit |

## Sources

* [andrew.ooo: Best GraphRAG frameworks in 2026](https://andrew.ooo/answers/best-graphrag-frameworks-2026/)
* [aicoolies: LightRAG vs GraphRAG](https://aicoolies.com/comparisons/lightrag-vs-graphrag)
* [Atlan: Neo4j GraphRAG vs LlamaIndex vs LangChain](https://atlan.com/know/ai-agent/knowledge-graph/neo4j-graphrag-vs-llamaindex-vs-langchain/)
* [Medium: GraphRAG in 2026, what to use and when](https://medium.com/@tongbing00/graphrag-in-2026-what-to-use-when-to-use-it-and-what-to-watch-out-for-a1fa1c283023)
* [AWS Open Source Blog: GraphRAG and LightRAG on one stack](https://aws.amazon.com/blogs/opensource/unified-knowledge-graph-rag-on-aws-graphrag-and-lightrag-on-one-stack/)
* [AWS Database Blog: Introducing the GraphRAG Toolkit](https://aws.amazon.com/blogs/database/introducing-the-graphrag-toolkit/)
* [ArcadeDB: Open-source knowledge graph and GraphRAG databases compared](https://arcadedb.com/blog/open-source-knowledge-graph-graphrag-databases-compared/)
