# RAG Engineering

A systematic study of Retrieval-Augmented Generation, from fundamental retrieval concepts to production-grade RAG systems.

This repository focuses on understanding how RAG systems work internally, why different retrieval strategies exist, and how to design, evaluate, optimize, and operate RAG systems in production.

The goal is not to learn a framework's API.

The goal is to understand the engineering behind reliable retrieval systems.

---

## Scope

The repository covers the complete RAG lifecycle:

```text
                         RAG SYSTEM
                              |
              +---------------+---------------+
              |                               |
          INGESTION                         QUERY
              |                               |
          Documents                          Query
              |                               |
           Parsing                     Query Transformation
              |                               |
          Chunking                      Retrieval / Search
              |                               |
          Embeddings                    Ranking / Reranking
              |                               |
           Indexing                     Context Engineering
              |                               |
              +---------------+---------------+
                              |
                         Generation
                              |
                         Evaluation
                              |
                         Production
````

---

## Topics

### Foundation

* RAG architecture
* Ingestion vs query-time processing
* Knowledge, retrieval, and generation
* Retrieval and generation boundaries

### Ingestion

* Document parsing
* Metadata
* Document normalization
* Indexing
* Incremental ingestion
* Document versioning

### Chunking

* Fixed-size chunking
* Recursive chunking
* Semantic chunking
* Structure-aware chunking
* Parent-child chunking
* Contextual chunking
* Chunk size and overlap trade-offs

### Embeddings

* Embedding fundamentals
* Vector representations
* Similarity metrics
* Embedding models
* Model selection
* Query/document embeddings
* Embedding evaluation

### Search and Retrieval

* Vector search
* Exact nearest-neighbor search
* Approximate nearest-neighbor search
* HNSW
* BM25
* Hybrid search
* Metadata filtering

### Query Transformation

* Query rewriting
* Query expansion
* Multi-query retrieval
* Query decomposition
* HyDE

### Ranking

* Candidate generation
* Score fusion
* Reciprocal Rank Fusion
* Reranking
* Cross-encoders
* Retrieval precision and recall

### Context Engineering

* Context selection
* Deduplication
* Context ordering
* Context compression
* Token budgeting
* Parent context expansion

### Generation

* Grounded generation
* Citation generation
* Source attribution
* Abstention
* Hallucination control

### Evaluation

* Evaluation datasets
* Recall@K
* Precision@K
* MRR
* NDCG
* Hit Rate
* Context relevance
* Context recall
* Faithfulness
* Answer relevance
* Citation correctness
* Failure analysis

### Production RAG

* System architecture
* Scalability
* Performance
* Latency optimization
* Caching
* Reliability
* Retries and fallbacks
* Observability
* Cost optimization
* Security
* Multi-tenancy
* Access control

### Advanced RAG

* Multimodal RAG
* Graph RAG
* Agentic RAG
* Corrective RAG
* Adaptive RAG
* Multi-hop retrieval

---

## Repository Structure

```text
rag-engineering/
│
├── 00-foundation/
├── 01-ingestion/
├── 02-chunking/
├── 03-embeddings/
├── 04-search/
├── 05-query-transformation/
├── 06-retrieval/
├── 07-ranking/
├── 08-context-engineering/
├── 09-generation/
├── 10-evaluation/
├── 11-production/
├── 12-advanced-rag/
│
├── experiments/
├── system-design/
└── projects/
```

The repository separates conceptual understanding from practical experimentation.

### Conceptual notes

Explain how a technique works, why it exists, its trade-offs, and where it fits in a RAG architecture.

### Experiments

Test retrieval strategies against real datasets and measure their behavior rather than relying only on theoretical assumptions.

### System design

Capture architectural decisions for building RAG systems at different scales.

### Projects

Apply the concepts to complete RAG applications.

---

## Engineering Principles

This repository follows several principles:

### Understand before abstracting

Frameworks such as LangChain and LlamaIndex are useful, but the underlying retrieval and indexing concepts should be understood independently of any framework.

### Retrieval is a search problem

RAG is not simply:

```text
documents -> embeddings -> vector database -> LLM
```

Production retrieval may involve:

```text
Query
  |
  +---- Vector Search
  |
  +---- BM25
  |
  +---- Metadata Filtering
  |
  +---- Query Transformation
  |
  v
Candidate Generation
  |
  v
Fusion
  |
  v
Reranking
  |
  v
Context Selection
  |
  v
LLM
```

### Measure instead of guessing

Retrieval strategies should be evaluated using measurable metrics and representative datasets.

A more sophisticated retrieval pipeline is not automatically a better retrieval pipeline.

### Optimize for the actual system

Every architectural decision involves trade-offs between:

* Retrieval quality
* Latency
* Cost
* Complexity
* Scalability
* Reliability

The goal is not maximum complexity.

The goal is the right system for the problem.

---

## Learning Method

Each major topic is studied using a consistent progression:

```text
Problem
  |
  v
Why it exists
  |
  v
Mental model
  |
  v
Internal architecture
  |
  v
Core concepts
  |
  v
Implementation
  |
  v
Production considerations
  |
  v
System design
  |
  v
Evaluation
  |
  v
Advanced patterns
```

Each topic should answer:

1. What problem does this solve?
2. Why was it introduced?
3. How does it work internally?
4. What are its trade-offs?
5. When should it be used?
6. When should it not be used?
7. How do we evaluate it?
8. How does it behave at production scale?

---

## Current Progress

* [x] RAG Foundation
* [ ] Ingestion
* [ ] Chunking
* [ ] Embeddings
* [ ] Search
* [ ] Query Transformation
* [ ] Retrieval
* [ ] Ranking
* [ ] Context Engineering
* [ ] Generation
* [ ] Evaluation
* [ ] Production RAG
* [ ] Advanced RAG
* [ ] Production RAG Project

---

## Long-Term Goal

The objective of this repository is to progress from understanding basic RAG pipelines to being able to independently design and build production-grade retrieval systems.

The final system should be evaluated not only by whether it produces an answer, but by whether it can:

* Retrieve relevant evidence
* Handle irrelevant or missing information
* Produce grounded answers
* Provide reliable citations
* Maintain acceptable latency
* Control operational cost
* Enforce document-level authorization
* Scale with increasing data volume
* Recover from component failures
* Be observed and debugged in production

---

## Reference Architecture

The target architecture for the production system developed through this repository is:

```text
                         DOCUMENTS
                             |
                             v
                      Document Ingestion
                             |
                    +--------+--------+
                    |                 |
                    v                 v
                 Parsing          Metadata
                    |
                    v
                 Chunking
                    |
                    v
                Embeddings
                    |
             +------+------+
             |             |
             v             v
        Vector Index    BM25 Index
             |             |
             +------+------+
                    |
                    v
              Hybrid Retrieval
                    |
                    v
               Rank Fusion
                    |
                    v
                Reranking
                    |
                    v
            Context Selection
                    |
              +-----+-----+
              |           |
              v           v
         Deduplication  Compression
              |           |
              +-----+-----+
                    |
                    v
              Context Assembly
                    |
                    v
                   LLM
                    |
             +------+------+
             |             |
             v             v
           Answer      Citations
             |
             v
          Evaluation
             |
             v
        Observability
```

This architecture is a target model, not a requirement that every RAG application must implement every component.

---

## Status

This repository is actively evolving as concepts are studied, implemented, and evaluated.

The emphasis is on depth of understanding, practical experimentation, and production-oriented system design.

````