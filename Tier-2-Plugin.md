<div align="center">

# 🧩 Developing Tier-2 Plugins

> **Document Classification: Level-4 Integration**
> 
> This technical guide defines the protocol for engineering external tool integrations (Tier-2 Plugins) into the **OmniClaw Syndicate** without violating the Zero-Trust memory architecture.

</div>

---

## 1. The Sandbox Mandate

Tier-2 Plugins (like headless browsers, heavy OCR engines, or local video renderers) are highly volatile. They consume massive amounts of RAM and pose a security risk if they hang. Therefore, any custom plugin you build must strictly adhere to the "Lazy Load & Kill" lifecycle.

## 2. The 3 Golden Rules of Tier-2

If you are writing a new Python script for a Department to use as a tool, you must implement these three architectural rules:

1.  **Lazy Imports:** Never put `import playwright` or `import torch` at the top of your file. Import heavy libraries *only* inside the specific execution function.
2.  **Isolated I/O:** The plugin must never read/write directly to your desktop. All file operations must be sandboxed within the `/.omniclaw_temp` directory.
3.  **Mandatory Teardown:** Your plugin class must contain a `def teardown(self):` function that explicitly flushes memory, closes ports, and terminates sub-processes.

## 3. Plugin Execution Lifecycle

```mermaid
flowchart TD
    START(["Dept calls Tool"]) --> LOAD["1. Lazy-Load Heavy Libs"]
    LOAD --> EXEC{"2. Execute Payload"}
    EXEC -- "Success" --> SAVE["3. Write to /.omniclaw_temp"]
    EXEC -- "Error / Timeout" --> FAIL["Halt & Log Error"]
    SAVE --> KILL["4. Trigger teardown()"]
    FAIL --> KILL
    KILL --> END(["Return Clean Data to Dept"])
```

<br>

**[⬅️ Back to English Home](Home)**