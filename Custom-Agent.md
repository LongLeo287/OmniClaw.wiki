<div align="center">

# 🧬 Forging a Custom Agent

> **Document Classification: Level-4 Integration**
> 
> This protocol dictates the exact steps for engineering a new, specialized Agent (Department) and registering it into the **OmniClaw Syndicate** core router.

</div>

---

## 1. The Department Anatomy

To maintain Monolithic OS stability, you cannot just drop random python scripts into the system. Every new Agent must inherit from the `BaseAgent` core class. This enforces the Zero-Trust boundaries and connects the Agent to the Graph Memory out-of-the-box.

## 2. Core Requirements

When forging a new Agent (e.g., Dept 42 for Social Media), you must define:
1.  **System Prompt:** The exact persona and strict operational boundaries of the Agent.
2.  **Allowed Tools:** An explicit whitelist of functions the Agent is authorized to call.
3.  **Handoff Protocol:** How it returns data to the Master Router.

## 3. Registration Flow

```mermaid
flowchart TD
    DEV["Developer (CEO)"] -->|"1. Create Class"| CODE["/agents/dept_42_social.py"]
    CODE -->|"2. Inherit"| BASE["BaseAgent (Core)"]
    CODE -->|"3. Register"| REG["/core/router_config.json"]
    REG -->|"4. Restart Bootstrapper"| OS{"OmniClaw OS"}
    OS -->|"Dept 42 Online"| READY["Ready for Directives"]
```

<br>

**[⬅️ Back to English Home](Home)**