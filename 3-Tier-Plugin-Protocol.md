<div align="center">

# 🧩 3-Tier Plugin Protocol

> **Document Classification: Level-2 Core**
> 
> This document defines the mechanism for loading and tearing down peripheral tools in the AI OS system, ensuring RAM optimization and strict adherence to Zero-Trust security.

</div>

---

## 1. Why Implement Tiers?

AI OS possesses hundreds of tools (Web scraping, PDF parsing, Image generation, Encryption, etc.). If all were loaded into RAM simultaneously, your Local machine would crash. The 3-Tier Protocol solves this via a **Lazy-Load** mechanism.

---

## 2. The 3 Tiers Specifications

### 🟢 Tier 1: Core Infrastructure (Always-On)
* **Status:** Runs continuously in the background alongside the OS.
* **Mission:** Maintains the system's vital functions. Never shuts down during a Session.
* **Examples:** `LightRAG` (Memory Manager), `aios_router` (Flow Coordinator), MCP Bridge.

### 🟡 Tier 2: Lazy-Load & Ephemeral
* **Status:** Hibernation (Sandboxed outside active memory).
* **Execution Flow:**
    1. Master AI analyzes the prompt and requests a Tool.
    2. OS allocates RAM and creates a Sandbox environment to spin up the tool.
    3. The tool completes the task and outputs the payload (Text/Markdown).
    4. **Teardown (Suicide):** OS immediately reclaims the RAM, deletes temporary files, and forces the tool back into hibernation.
* **Examples:** AI Image generation scripts, Malware scanners for heavy PDF files.

### 🔴 Tier 3: Blacklisted Modules
* **Status:** Permanently denied from loading.
* **Reason:** Deprecated source code, memory leaks, or contains unauthorized API calls to the Internet, violating internal security principles.

---

## 3. Tier 2 Invocation Diagram

```mermaid
sequenceDiagram
    participant Agent as Worker Agent
    participant OS as AI OS Kernel
    participant Tool as Tier-2 Plugin
    
    Agent->>OS: Request extraction of a 500MB PDF
    OS->>Tool: (Spin Up) Allocate 2GB RAM & Initialize
    Tool-->>Agent: Return pure Markdown content
    OS->>Tool: (Teardown) Send KILL signal, reclaim 2GB RAM
    OS->>OS: Flush /.aios_temp debris
```

<br>

**[⬅️ Back to English Home](Home)**