<div align="center">

# 🔌 3-Tier Plugin Protocol

> **Document Classification: Level-1 Core**
> 
> This page specifies the plugin architecture of the **OmniClaw Syndicate**, defining how tools and dependencies are loaded into the local environment to maintain Zero-Trust security and optimal RAM efficiency.

</div>

---

## 1. Design Philosophy: Lazy Loading & Sandboxing

To maintain a lightning-fast boot time, OmniClaw cannot load every heavy library (like Puppeteer, Torch, or OpenCV) at startup. The system employs a strict **3-Tier Protocol**:

*   **⚡ Speed & Efficiency:** Only core systems run continuously. Heavy plugins are "lazy-loaded" strictly on-demand.
*   **🛡️ Isolation:** External tools run in strict sandboxes. They cannot access the Master AI's core memory or your root file system.
*   **🧹 Auto-Flushing:** Once a tool finishes its task, it is instantly terminated and flushed from RAM.

---

## 2. The 3-Tier Classification

All tools, python packages, and custom scripts must be classified into one of the following tiers:

| Tier | Classification | Execution Level | Description & Examples |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Core Infrastructure** | Global (Always On) | Essential OS engines loaded at `omniclaw` startup. *Ex: Master Router, BaseAgent abstract classes, Graph RAG core.* |
| **Tier 2** | **Lazy-Load Plugins** | Sandboxed | Heavy, specialized tools invoked ONLY when requested by a Department. *Ex: Playwright for Dept 13, PDF parsers for Dept 20.* |
| **Tier 3** | **Blacklisted** | Blocked | Deprecated or unauthorized packages violating Zero-Trust. *Ex: Scripts making unverified outbound API calls.* |

---

## 3. Tier-2 Execution Lifecycle

When a Department (e.g., Dept 13) needs to utilize a heavy tool, the OS orchestrates an isolated, ephemeral lifecycle:

```mermaid
sequenceDiagram
    participant Dept as Dept 13 (Research)
    participant Router as OmniClaw Router
    participant Sandbox as Tier-2 Sandbox (Playwright)

    Dept->>Router: Request Web Scrape (URL)
    Router->>Sandbox: Spin up Container & Load Lib
    Sandbox-->>Sandbox: Execute Scrape (to /.omniclaw_temp)
    Sandbox-->>Router: Return Raw Data (Markdown)
    Router->>Sandbox: Execute teardown() - Flush RAM!
    Router-->>Dept: Provide Cleaned Data
```

<br>

**[⬅️ Back to English Home](Home)**