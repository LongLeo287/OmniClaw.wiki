<div align="center">

# 🏗️ Monolithic OS Design

> **Document Classification: Level-1 Core**
> 
> This page specifies the core architecture of the **OmniClaw Syndicate**, defining how the system connects Master AIs (LLMs) with physical local resources (Local Environment).

</div>

---

## 1. Design Philosophy: Local Monolithic

Unlike the highly fragmented Microservices trend, OmniClaw strictly follows a **Local Monolithic** architecture. Why?

*   **🎯 Single Source of Truth:** The Core, Plugins, and Agents (Departments) are entirely packaged within a single repository. You don't need to clone dozens of repos to run the system.
*   **⚡ Zero-Latency:** The Master AI communicates directly with sub-agents via Function Calls on the same File System, completely eliminating Network I/O latency.
*   **🚀 Universal Bootstrapper:** The monolithic design allows the `omniclaw` command to bootstrap the entire ecosystem, inject extensions, and load models in a single execution.

---

## 2. Master AI Routing Protocol

OmniClaw is not merely an LLM. It acts as a **Middleware Operating System** bridging humans and the AI Agent network.

```mermaid
graph TD
    CEO[CEO / Director] -->|Text/Voice Command| UI(Frontend Layer: Claude CLI / Cursor / Gemini)
    UI --> KERNEL{Router Layer: OmniClaw Kernel}
    KERNEL -->|Analyze & Route| D10[Dept 10: Strix Security]
    KERNEL -->|Analyze & Route| D13[Dept 13: Nova Research]
    KERNEL -->|Analyze & Route| D20[Dept 20: Content Intake]
    D10 -.->|Return Result| KERNEL
    D13 -.->|Return Result| KERNEL
    D20 -.->|Return Result| KERNEL
    KERNEL -->|Synthesize & Report| UI
```

**Execution Flow:**

1.  **Frontend Layer:** The immediate environment where you input commands.
2.  **Router Layer:** The OS intercepts the prompt, performs Intent Analysis, and delegates tasks to specialized departments.
3.  **Worker Layer:** Sub-agents (CrewAI, Python daemons) run in the background, process local data, and return payloads to the core system.

---

## 3. Session Lifecycle Management

The system operates on an **Ephemeral (Ghost)** principle—leaving absolutely no trace behind to guarantee Zero-Trust internal security.

| Phase | Trigger Source | Core Activity |
| :--- | :--- | :--- |
| **1. Spin Up** | `omniclaw` command | Loads Graph RAG (Memory), authenticates API Keys (RAM only), establishes MCP bridge. |
| **2. Execution** | Task Processing | Master AI invokes departments. Intermediate data is generated and sandboxed in `/.omniclaw_temp`. |
| **3. Teardown** | Terminal Close | The `omniclaw_cleaner.py` daemon awakens. Wipes `/.omniclaw_temp`, flushes env vars, and sanitizes Git Commits to prevent API Key leaks. |

<br>

**[⬅️ Back to English Home](Home)**