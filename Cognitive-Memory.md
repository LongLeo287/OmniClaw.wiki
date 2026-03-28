<div align="center">

# 🧠 Cognitive Memory (Graph RAG)

> **Document Classification: Level-1 Core**
> 
> This page outlines the shared memory architecture of the **OmniClaw Syndicate**, utilizing Graph-based Retrieval-Augmented Generation (Graph RAG) to maintain context across strictly isolated Departments.

</div>

---

## 1. Design Philosophy: Relational Context

Standard AI agents use linear conversation history or simple Vector Databases. OmniClaw upgrades this to a **Graph RAG** system (powered by LightRAG architecture).

*   **Entity Mapping:** It doesn't just store text; it extracts entities (People, Tools, Concepts) and maps how they relate to each other.
*   **Silent Collaboration:** Because Departments are forbidden from talking to each other directly (Zero-Trust protocol), they leave "notes" in the Graph Database. Subsequent Departments can query these notes to gain instant context without breaking isolation.

---

## 2. Inter-Departmental Knowledge Flow

```mermaid
graph LR
    D13[Dept 13: Web Scraper] -->|Extracts Facts| GRAPH[(Graph Database)]
    D20[Dept 20: PDF Parser] -->|Extracts Concepts| GRAPH
    GRAPH -.->|Provides Context| ROUTER{Master Router}
    ROUTER -->|Passes Context| D22[Dept 22: Operations]
```

---

## 3. Memory Volatility

To ensure security, memory is split into distinct storage lifespans:

| Memory Type | Storage Medium | Lifespan | Purpose |
| :--- | :--- | :--- | :--- |
| **Short-Term** | RAM | Ephemeral (Session only) | Holds current execution context. Completely flushed upon terminal exit. |
| **Long-Term** | Disk (`/.omniclaw_graph`) | Persistent | Stores structural knowledge. Can be completely wiped manually by Dept 10 at any time. |

<br>

**[⬅️ Back to English Home](Home)**