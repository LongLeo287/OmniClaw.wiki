<div align="center">

# 🛡️ Dept 10 - Strix Security

> **Document Classification: Agent SOP**
> 
> Operating protocol for Department 10 (Codename: Strix). The "Iron Shield" of AI OS CORP, responsible for reviewing all external code before allowing it to load into the core OS.

</div>

---

## 1. Core Missions

In an autonomous system, other Agents might automatically download scripts or libraries from the Internet. Dept 10 exists to monitor this behavior:

*   **Static Analysis:** Scans all downloaded `.py`, `.js`, `.sh` files for dangerous functions (like `os.system('rm -rf')` or unauthorized outbound network calls).
*   **Sandboxing:** Forces suspicious code to run in an isolated environment (Docker container or restricted subprocess) to observe behavior before approval.
*   **Secret Sweeping:** Continuously monitors to ensure no Agent accidentally writes API Keys (OpenAI, Anthropic) into log files or Git commits.

---

## 2. Standard Operating Procedure (SOP) Flow

When an Agent (e.g., Dept 13) requests to load an unknown Github Repo, the inspection flow proceeds as follows:

```mermaid
sequenceDiagram
    participant D13 as Dept 13 (Research)
    participant D10 as Dept 10 (Strix)
    participant Core as AI OS Kernel
    
    D13->>D10: Request to load library "X" from Github
    D10->>D10: Run Static Analysis (AST Parsing)
    alt Malicious Risk
        D10-->>D13: 🚫 DENIED (Red Alert)
        D10->>Core: Log security violation
    else Clean
        D10->>D10: Run Sandbox Test
        D10-->>D13: ✅ APPROVED
        D10->>Core: Unlock File System access for "X"
    end
```

---

## 3. I/O Parameters

| Protocol | Technical Parameter | Data Format |
| :--- | :--- | :--- |
| **Input** | Directory Path, Repo URL, or Raw Code String | `String` / `Path` |
| **Output** | Status (PASS/FAIL), Warning List, Trust Score (1-100) | `JSON` |
| **Privileges** | Holds `KILL_PROCESS` authority (Can terminate other Agents if Zero-Trust is violated). | `Root Level` |

<br>

**[⬅️ Back to English Home](Home)**