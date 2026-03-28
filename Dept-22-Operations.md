<div align="center">

# ⚙️ Dept 22: Operations

> **Document Classification: Level-2 Operations**
> 
> This document defines the operational scope of Dept 22, the "hands" of the **OmniClaw Syndicate**. This department executes physical changes on your local machine, strictly under the supervision of Dept 10.

</div>

---

## 1. Operational Mandate

While Dept 13 gathers intel and Dept 20 parses data, **Dept 22 actually does the work**. When the Master Router decides a python script needs to be written, a folder structure created, or a markdown report saved, the payload is handed to Dept 22 to execute the physical File I/O operations.

## 2. The Rule of Dual-Consent

To uphold Zero-Trust architecture, Dept 22 possesses the capability to alter your file system but lacks the authority to do so independently. **Every action proposed by Dept 22 must be audited by Dept 10 (Strix Security).**

*   **Allowed Actions:** Writing code files, creating directories, moving sanctioned files within the workspace.
*   **Restricted Actions (Requires Human CEO Override):** Deleting entire directories, executing arbitrary shell scripts, modifying system-level variables.

## 3. Execution & Audit Flow

```mermaid
sequenceDiagram
    participant ROUTER as Master Router
    participant D22 as Dept 22 (Operations)
    participant D10 as Dept 10 (Strix Security)
    participant FS as File System

    ROUTER->>D22: "Generate an Express.js server in /app"
    D22-->>D22: "Drafting code & directory structure..."
    D22->>D10: "Proposing File Write: server.js"
    D10-->>D10: "Auditing... No malicious payloads detected."
    D10->>FS: "AUTHORIZATION GRANTED. Write Executed."
    FS-->>D22: "Success Confirmation"
    D22->>ROUTER: "Task Completed."
```

<br>

**[⬅️ Back to English Home](Home)**