<div align="center">

# 🛡️ Dept 10: Strix Security

> **Document Classification: Level-2 Operations**
> 
> This page details the standard operating procedures of Dept 10, the internal police force of the **OmniClaw Syndicate** responsible for Zero-Trust enforcement and data sanitization.

</div>

---

## 1. Operational Mandate

Dept 10 does not generate content or execute user tasks. Its sole purpose is to monitor other Departments, audit outgoing code, and enforce the physical boundaries of the local sandbox. If an Agent attempts to act outside its jurisdiction, Dept 10 terminates the process.

## 2. Core Capabilities

*   **API Key Auditing:** Scans all generated code and git commits before execution to ensure no `.env` variables or API keys are leaked.
*   **Command Interception:** Evaluates any shell command requested by other Departments. Dangerous commands (e.g., `rm -rf /`, `sudo`) are instantly blocked.
*   **Deep Cleaning:** Triggers the `teardown()` protocol to wipe the `/.omniclaw_temp` directory after a task completes.

## 3. The Security Audit Workflow

```mermaid
sequenceDiagram
    participant D22 as Dept 22 (Operations)
    participant D10 as Dept 10 (Strix Security)
    participant OS as Local File System

    D22->>D10: "Requesting to write Python script to disk"
    D10-->>D10: "Scanning payload for OPENAI_API_KEY..."
    alt Contains Key
        D10--xD22: "DENIED: Sensitive Data Detected. Scrub payload."
    else Clean Code
        D10->>OS: "APPROVED: Write to disk authorized."
    end
```

<br>

**[⬅️ Back to English Home](Home)**