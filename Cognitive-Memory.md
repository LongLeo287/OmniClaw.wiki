<div align="center">

# 🧠 Cognitive Memory System

> **Document Classification: Level-2 Core**
> 
> Specification of the long-term context storage and retrieval system of AI OS, utilizing Graph RAG technology to help Agents remember past sessions without violating Zero-Trust principles.

</div>

---

## 1. Graph RAG Mechanism

Instead of relying solely on standard Vector Databases (which suffer from context drift), AI OS CORP utilizes a **Graph RAG** architecture (backed by `LightRAG`).

* **Entities & Relations:** Every piece of data you input (Code, docs, chat history) is parsed into "Entities" (e.g., `Boss`, `Project X`, `API Key Y`) and connected via "Relation Arrows".
* **Non-linear Retrieval:** When you ask, *"What config did I mention for Project X last week?"*, the system doesn't just do keyword matching; it traverses the graph network to pull the exact sequence of related events.

---

## 2. Memory Tiers

To optimize speed and security, AI OS Memory is divided into 2 layers:

1.  **Working Memory (Short-term):** Stored directly on RAM during a Session. Contains current conversational context and temporary API Keys. Completely flushed when the Terminal is closed.
2.  **Cold Storage (Long-term):** Stored as `.graphml` and local SQLite files. Contains only **Knowledge Items (KIs)**. Strictly prohibits the storage of sensitive data (Passwords, Keys).

---

## 3. Read/Write Memory Flow

```mermaid
graph LR
    A[User Prompt] --> B{AI OS Router}
    B -->|Step 1: Scan Graph| C[(Graph RAG Database)]
    C -.->|Step 2: Inject Long-term Context| B
    B -->|Step 3: Send Prompt + Context| D[Master AI / LLM]
    D -.->|Step 4: Update New Memories| C
```

---

## 4. Local Privacy

* The entire Memory Graph is encrypted and hard-locked within the root directory of the Local drive.
* Agents are forbidden from passing this data block to external APIs (like OpenAI or Anthropic). They may only extract the strictly necessary Nodes to save Tokens and prevent leakage.

<br>

**[⬅️ Back to English Home](Home)**