# CTI High-Level Architecture v2.0 (Enterprise)

This document outlines the optimization strategy for the CTI Dashboard, transforming it into a high-scale, distributed threat intelligence platform.

## Core Pillars

### 1. Data Layer: Partitioned Polyglot Storage
To handle massive volumes of "created-once, read-often" threat data throughout time.

*   **Partitioning Strategy**: PostgreSQL Declarative Partitioning (`RANGE` by `created_at`).
    *   **Hot**: Current Month (SSD, Memory Optimized).
    *   **Warm**: Last 12 Months (Standard Storage).
    *   **Cold**: Archived (Object Storage/Foreign Tables).
*   **Polyglot Role Assignment**:
    *   **PostgreSQL**: Canonical Source of Truth (Partitioned).
    *   **Neo4j**: Relationship Graph (Vertices/Edges only, lighter metadata).
    *   **OpenSearch**: Search Indices & Vector Embeddings.

### 2. Ingestion: Distributed Asynchronous Processing
Handling "bursty" feed updates (millions of IOCs in minutes) without degrading API performance.

*   **Architecture**: `Producer -> Stream -> Consumer Group -> Worker`
*   **Ingest Layer**: **Redis Streams** acts as the high-throughput write buffer.
*   **Processing Layer**: **Celery Workers** (Process-based) consume from streams/queues to normalize, validate, and enrich data.
*   **Pattern**: Operations are idempotent to allow reliable replay of events.

### 3. Performance: Intelligent Deduplication & Caching
Preventing redundant processing (`O(1)` lookups vs `O(N)` scans).

*   **Probabilistic Deduplication**: Use **Redis Bloom Filters** to check if an IOC / STIX ID has been seen before processing (99.9% accuracy, negligible memory).
*   **Tiered Caching**:
    *   **L1 (Memory)**: Local LRU cache for high-frequency static config.
    *   **L2 (Redis)**: Shared cache for API responses and resolved relationships.
    *   **L3 (CDN/Edge)**: Static asset caching (if applicable).

### 4. API: High-Throughput Validation & Streaming
Efficiently moving large datasets (STIX Bundles).

*   **Validation**: **Rust-backed Schema Validation**.
    *   Utilize **Pydantic V2** (powered by `pydantic-core` Rust crate) for 10-50x faster validation than vanilla Python.
    *   Critical paths may utilize a custom Rust Extension via `PyO3`.
*   **Streaming**:
    *   Implement **FastAPI StreamingResponse** (Async Generator) to stream NDJSON (Newline Delimited JSON) to clients, keeping memory footprint low (`O(1)` memory usage regardless of dataset size).

### 5. Analytics: Semantic & Vector-Based Intelligence
Moving beyond rigid string matching to finding "Similar" threats.

*   **Vector Database**: **OpenSearch k-NN** (k-Nearest Neighbors).
*   **Workflow**:
    1.  Ingest Threat Report / IOC context.
    2.  Generate Embedding (e.g., using `all-MiniLM-L6-v2` or specialized Security LLM).
    3.  Store Vector in OpenSearch.
    4.  **Query**: "Find reports semantically similar to this APT description" using k-NN similarity (Cosine Similarity/L2).

---

## Architectural Diagram (Conceptual)

```mermaid
graph TD
    subgraph "Ingestion Layer"
        Feed[External Feeds] -->|Push/Pull| Collector[Rust/Python Collector]
        Collector -->|MsgPack| RStream[(Redis Streams)]
    end

    subgraph "Processing Layer"
        RStream -->|Consumer Group| Worker[Celery Worker - Normalization]
        Worker -->|Dedup Check| Bloom[(Redis Bloom)]
        Worker -->|Validation| ValEngine[Rust/Pydantic V2]
        Worker -->|Vectors| Embed[Embedding Model]
    end

    subgraph "Storage Layer"
        Worker -->|Primary| PG[(PostgreSQL Partitioned)]
        Worker -->|Graph| Neo[(Neo4j Graph)]
        Worker -->|Index+Vector| OS[(OpenSearch k-NN)]
    end

    subgraph "Access Layer"
        User -->|Query| API[FastAPI Gateway]
        API -->|Cache| RCache[(Redis Cache)]
        API -->|Read| PG
        API -->|Vector Search| OS
    end
```
