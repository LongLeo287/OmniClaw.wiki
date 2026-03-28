<div align="center">

# 🚀 Universal Bootstrapper

> **Document Classification: Level-1 Core**
> 
> This document explains the initialization sequence of the **OmniClaw Syndicate**, detailing how a single command safely ignites the entire local ecosystem.

</div>

---

## 1. The Single Ignition Point

You don't need to manually start individual agents or manage multiple terminal windows. The Universal Bootstrapper acts as the OS kernel loader. Typing the global command `omniclaw` triggers a highly secure, automated startup sequence.

---

## 2. The Boot Sequence

```mermaid
flowchart TD
    START(["User types: omniclaw"]) --> ENV["1. Environment Verification"]
    ENV --> SECURE{"2. API Key Check (RAM)"}
    SECURE -- Missing/Invalid --> HALT["System Halt - Dept 10 Warning"]
    SECURE -- Valid --> MEM["3. Mount Cognitive Memory"]
    MEM --> PLUG["4. Register Tier-1 Plugins"]
    PLUG --> AWAKE((("5. Master Router Online")))
    AWAKE --> READY["Awaiting Directives"]
```

---

## 3. Startup Arguments

You can modify the OS boot behavior using system flags:

| Command | Action | Security Level |
| :--- | :--- | :--- |
| `omniclaw` | Standard initialization. Enters the main router terminal. | Normal |
| `omniclaw --wipe` | Boot and immediately instruct Dept 10 to wipe all Graph Memory and `/.omniclaw_temp` files. | High (Sanitization) |
| `omniclaw --dev` | Boot in Developer Mode. Exposes detailed trace logs for building Custom Agents. | Low (Debugging) |

<br>

**[⬅️ Back to English Home](Home)**