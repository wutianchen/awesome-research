# RAG for Codebases

Notes as of 2026-11-28, from general knowledge and earlier research; tool details were not re-checked. See [graph-rag.md](graph-rag.md) for GraphRAG in general.

RAG for code means retrieving the right source (functions, callers, configs, tests) and giving it to an LLM to answer a question or make an edit. RAG doesn't require embeddings or a vector database: it only means *retrieve, then generate*. For code, exact methods usually beat semantic similarity.

## Methods

```text
question ─► agent loop
             ├─ 1. structure: definition, references, callers  (LSP / Serena / code graph)
             ├─ 2. keyword: names, strings, error codes          (grep / BM25 / Zoekt)
             ├─ 3. graph walk: impact, paths, data flow          (code graph)
             ├─ 4. embeddings: vague natural-language questions  (optional)
             └─ read the files found, follow imports, repeat
           ─► answer / edit
```

| Rank | Method | How it works | Best for | Weak at |
|---|---|---|---|---|
| 1 | **Structure (symbols, AST, language server)** | parse code into definitions, references, imports and types | "where is X defined", "who calls X", safe renames | questions without a known name |
| 2 | **Keyword (grep, BM25, trigram)** | exact token match, ranked by rarity | identifiers, error messages, config keys, log strings | synonyms ("refund" vs "reimburse") |
| 3 | **Code graph (GraphRAG for code)** | nodes and edges (calls, imports, inherits, reads/writes tables or topics) extracted by a parser, then walked | impact analysis, request paths, cross-repo "who uses this", architecture | needs building and keeping fresh |
| 4 | **Embeddings (semantic)** | code chunks turned into vectors; nearest-neighbour search | "where do we handle retries?" with no known names | identifiers, near-duplicate code, staleness |
| — | **Agentic search** | the LLM runs the methods above in a loop, refining queries | almost everything; how Claude Code, Codex and Cursor's agent find code | many tool calls on large repos |

### Why exact methods win for code

* Questions have **one correct answer** ("who calls `charge()`?"), not a "similar" one
* Identifiers such as `calc_tx_v2` carry little meaning for embedding models
* Codebases are full of **near-duplicates**, which swamp similarity search
* Fixed-size chunks **cut functions in half**
* A vector index goes **stale with every commit**; grep and language servers are always current

### GraphRAG for code

Code suits GraphRAG better than prose does: the graph already exists and a parser extracts it **exactly, with no LLM and no hallucinated edges**.

```text
BUILD   repo ─► tree-sitter / LSP / SCIP ─► code graph
                nodes: module, class, function, config, test, table, topic
                edges: CALLS, IMPORTS, INHERITS, IMPLEMENTS, READS/WRITES, TESTED_BY
        └─ optional LLM ─► summary per module / community  (for "global" questions)

QUERY   question ─► entry symbols (grep / BM25 / names)
                 ─► walk graph (callers, callees, paths, neighbours)
                 ─► read actual source of found nodes ─► LLM
```

| Question | Graph query |
|---|---|
| "What breaks if I change `charge()`?" | transitive callers of `charge`, plus their tests |
| "How does a request reach the database?" | path from route handler along `CALLS` to a node that `WRITES` a table |
| "Which services consume the `orders` topic?" | nodes with `READS → topic:orders`, across repos |
| "Explain the architecture" | communities in the module graph, then cluster summaries |

### Embeddings, if you use them

* Chunk by **function or class** with tree-sitter, not by fixed size
* Use a **code embedding model** and index names, signatures and docstrings, not just bodies
* Combine with BM25 that **splits identifiers** (`getUserById` → `get user by id`) — hybrid search
* **Rerank** the top 20–50 results with a cross-encoder or the LLM
* Re-index **incrementally** on commit

## Tools

### Structure and language servers

| Tool | What it does |
|---|---|
| [Serena](https://github.com/oraios/serena) | MCP toolkit that exposes language servers to agents: find symbol, references, rename, symbol-level edits |
| LSP servers (pyright/Pylance, ty, gopls, rust-analyzer, typescript-language-server, …) | definitions, references, diagnostics per language |
| [tree-sitter](https://tree-sitter.github.io/) | fast parsers for 100+ languages; the base of most chunkers and code graphs |
| ctags / universal-ctags | simple symbol index |

### Keyword and code search

| Tool | What it does |
|---|---|
| [ripgrep](https://github.com/BurntSushi/ripgrep) | very fast regex search; what coding agents use most |
| [Zoekt](https://github.com/sourcegraph/zoekt) | trigram code search across many repos |
| Elasticsearch / OpenSearch, SQLite FTS5, Tantivy, `rank_bm25` | BM25 indexes for a RAG app |
| [ast-grep](https://ast-grep.github.io/) | structural search and replace by syntax pattern |

### Code graphs

| Tool | What it does |
|---|---|
| [okf-generator](https://umairbaig8.github.io/okf-generator/) | builds a Markdown "bundle" of every function, class and dependency with tree-sitter (no LLM); serves it over MCP with tools such as `lookup`, `find_callers`, `find_callees`, `get_related`. One bundle per `okf mcp` server; bundle a parent directory to cover several repos |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | knowledge graph of a codebase for agents and people, with a dashboard |
| [code-graph-rag](https://github.com/vitali87/code-graph-rag) | tree-sitter into a graph database, queried in natural language |
| [Sourcegraph](https://sourcegraph.com/) + SCIP | precise cross-repo code navigation and search |
| [Joern](https://joern.io/) | code property graph, mainly for security analysis |
| [CodeQL](https://codeql.github.com/) | code as a queryable database; security and pattern queries |
| Neo4j / FalkorDB + tree-sitter | build your own graph and expose it as MCP tools |

### Embedding-based code search

| Tool | What it does |
|---|---|
| Code embedding models (Voyage code, Jina code, Nomic Embed Code) | vectors tuned for source code |
| LlamaIndex `CodeSplitter`, LangChain language splitters | AST-aware chunking |
| Vector stores (Chroma, FAISS, pgvector, Qdrant) | store and search the vectors |

### Agents that do codebase retrieval for you

| Tool | How it retrieves |
|---|---|
| Claude Code | agentic grep, glob and file reads; no vector index; add Serena or LSP tools via MCP or plugins |
| Codex, Gemini CLI, opencode, pi | agentic grep and file reads |
| Cursor, Windsurf | agentic search plus their own codebase embeddings index |
| Sourcegraph Amp / Cody | Sourcegraph's code search and graph |

## Which setup to use

| Situation | Setup |
|---|---|
| Coding agent in your own repo | agent + grep + Serena or LSP (the default, and usually enough) |
| Many repos, architecture or "who uses this" questions | code graph (okf bundle, Sourcegraph, or custom) + grep |
| Chat / RAG app answering natural-language questions about code | hybrid: identifier-aware BM25 + code embeddings over function chunks, then rerank |
| Cross-service data flow (Kafka topics, tables, APIs) | custom graph with `READS`/`WRITES` edges in Neo4j or FalkorDB, exposed over MCP |
| Security review | CodeQL or Joern |

**Rules of thumb**

* Start with grep plus a language server; add a graph before you add embeddings
* Find the entry point with keywords, expand with the graph, answer from the real source
* Edges come from parsing, never from an LLM; use LLM summaries only for the global layer
* Keep indexes fresh on every commit — a stale call graph is worse than none
