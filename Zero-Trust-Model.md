<div align="center">

# 🛡️ Zero-Trust Model

> **Document Classification: Level-3 Security**
> 
> This document establishes the foundational security doctrine of the **OmniClaw Syndicate**. It mandates that no Agent, Plugin, or payload is inherently trusted within the local environment.

</div>

---

## 1. The Threat of Autonomous AI

When giving an AI the ability to run shell commands and write files on your personal computer, the risk of catastrophic failure (accidental deletions, leaking API keys to GitHub, or executing malicious scraped code) is immense. 

OmniClaw mitigates this through **Zero-Trust Architecture**: "Never trust, always verify."

## 2. The Three Pillars of Local Security

1.  **Air-Gapped Departments:** Departments cannot communicate directly. If Dept 13 scrapes a malicious script, it cannot accidentally pass it to Dept 22 to execute. All data must route through the Master AI for sanitization.
2.  **API Key Volatility:** The `.env` file is strictly read-only during boot. Keys are loaded directly into RAM, encrypted, and never written to temporary files or log outputs.
3.  **The "CEO Override" Checkpoint:** Destructive actions require explicit human confirmation (Y/N) in the terminal before Dept 22 can proceed.

## 3. The Sandbox Boundary

```mermaid
flowchart TD
    subgraph "Untrusted Zone (External)"
        WEB["Internet / URLs"]
        USER["Untrusted Files"]
    end

    subgraph "OmniClaw Sandbox (Quarantine)"
        D13["Dept 13 (Research)"]
        D20["Dept 20 (Intake)"]
        TEMP["/.omniclaw_temp"]
    end

    subgraph "Fortified Core (Trusted)"
        ROUTER{"Master Router"}
        D10["Dept 10 (Security)"]
        CORE[("Graph Memory")]
    end

    WEB -->|"Scraped"| D13
    USER -->|"Read"| D20
    D13 -->|"Sandboxed Data"| TEMP
    D20 -->|"Sandboxed Data"| TEMP
    TEMP -->|"Dept 10 Audit"| ROUTER
    ROUTER -->|"Sanitized Input"| CORE
```

<br>

**[⬅️ Back to English Home](Home)**