# RAG Foundation

> **RAG (Retrieval-Augmented Generation):** an architecture that retrieves relevant external knowledge and supplies it to an LLM as context *before* generation, instead of relying only on what the model memorized during training.

---

## 1. High-Level Architecture

RAG separates **knowledge preparation**, **retrieval**, and **generation** into distinct stages.

```text
                    RAG SYSTEM
                        │
          ┌─────────────┴─────────────┐
          │                           │
      INGESTION                    QUERY TIME
     (offline)                     (online)
          │                           │
      Documents                    Query
          ↓                           ↓
       Chunking               Query Embedding
          ↓                           ↓
      Embedding              Search / Retrieval
          ↓                           ↓
     Search Index                  Top-K
                                      ↓
                              Context Assembly
                                      ↓
                                     LLM
                                      ↓
                                    Answer
```

**Core idea:** `Knowledge → Search → Evidence → Generation`

RAG never hands the LLM the whole knowledge base — it retrieves only the relevant slice first.

---

## 2. Ingestion vs Query-Time

**Ingestion (offline)** — makes documents searchable. Runs once, or whenever docs are added/updated.

```text
Documents → Parse → Chunk → Embed → Index
```

**Query-time (online)** — finds evidence for the current question. Runs on every request.

```text
User Query → Query Embedding → Search → Top-K Chunks → Context → LLM → Answer
```

> Ingestion prepares knowledge; query-time retrieves it. Different lifecycles, different performance concerns (ingestion optimizes for throughput, query-time optimizes for latency).

---

## 3. Chunking

A document is split into smaller retrievable units.

```text
Document
├── Chunk 1
├── Chunk 2
├── Chunk 3
└── ...
```

**Why:** retrieval should return the relevant passage, not a 100-page doc.

```text
Bad unit  → entire document
Good unit → relevant section/passage
```

> Chunking determines the granularity at which knowledge can ever be retrieved. Get this wrong and no amount of downstream tuning fixes it.

---

## 4. Embeddings

A model that maps text → vector representing its semantic meaning.

```text
"How do I reset my password?"
             ↓
      Embedding Model
             ↓
     [0.12, -0.43, 0.81, ...]
```

Similar meaning → nearby vectors, even with different wording:

```text
"How do I reset my password?"  ↕  "I forgot my credentials"
```

> Purpose: turn meaning into something comparable mathematically (cosine similarity, dot product, etc.).

---

## 5. Vector Retrieval

**Ingestion side:** `Chunk → Embedding → Vector Index`

**Query side:** `Query → Embedding → Vector Search → Similarity Score → Top-K`

```text
                 Query Vector
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
       Chunk A      Chunk B      Chunk C
        0.91         0.32         0.87
          │                       │
          └──────────┬────────────┘
                     ↓
                  Top-K
```

> Finds chunks whose *representations* are close to the query — not chunks that share exact words.

---

## 6. Retriever vs LLM — the key architectural boundary

```text
User Query → RETRIEVER ("find evidence") → Relevant Context → LLM ("generate answer") → Answer
```

| Component | Responsible for |
|---|---|
| Retriever | Finding relevant evidence |
| LLM | Understanding query + evidence, generating response |

> Retrieval finds the evidence; generation communicates the answer. Keep these mentally separate — most RAG debugging is figuring out *which side* actually failed.

---

## 7. Why Retrieval Quality Is the Bottleneck

```text
Bad Retrieval → Bad Context → LLM → Bad Answer (regardless of model strength)
```

A powerful LLM cannot compensate for missing/irrelevant evidence — it can only reason well over what it's given.

This is why production RAG effort concentrates here, not on the LLM:

```text
Chunking → Embeddings → Search → Ranking → Context Selection
```

---

## 8. Three-Layer Mental Model (keep this one in your head)

```text
┌─────────────────────────────────┐
│           KNOWLEDGE             │   What do we have?
│   Documents → Chunks → Index    │
└────────────────┬────────────────┘
                  ↓
┌─────────────────────────────────┐
│           RETRIEVAL             │   What do we need?
│   Query → Search → Evidence     │
└────────────────┬────────────────┘
                  ↓
┌─────────────────────────────────┐
│           GENERATION            │   How do we answer?
│  Query + Evidence → LLM → Answer│
└─────────────────────────────────┘
```

---

## 9. Where Basic RAG Stops and Production RAG Begins

Basic/tutorial RAG:

```text
Query → Vector Search → Top-K → LLM
```

**Retrieval ≠ vector search.** Production retrieval layers grow into something like:

```text
                    Query
                      ↓
              Query Processing
                      ↓
             ┌────────┴────────┐
             ↓                 ↓
        Vector Search        BM25
             │                 │
             └────────┬────────┘
                      ↓
               Hybrid Retrieval
                      ↓
                   Ranking
                      ↓
                  Context
                      ↓
                     LLM
```

This is where deeper RAG engineering starts — hybrid search, rerankers, query rewriting, context compression. Not today's scope, just know it's coming.

---

## 🎯 Foundation — One Diagram

```text
                         RAG
                          │
              ┌───────────┴───────────┐
              │                       │
          INGESTION                QUERY
          / OFFLINE               / ONLINE
              │                       │
          Documents                  Query
              ↓                       ↓
           Chunking             Query Embedding
              ↓                       ↓
          Embeddings                Search
              ↓                       ↓
        Search Index                Top-K
                                      ↓
                                  Context
                                      ↓
                                     LLM
                                      ↓
                                   Answer
```

**One-sentence definition:**
> RAG is a retrieval architecture that prepares external knowledge for search, retrieves relevant evidence at query time, and supplies that evidence to an LLM for grounded generation.

---

