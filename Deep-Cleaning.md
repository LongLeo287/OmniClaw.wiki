<div align="center">

# 🧹 Deep Cleaning Protocol

> **Document Classification: Level-3 Security**
> 
> This page defines the "Teardown" mechanics of the **OmniClaw Syndicate**, ensuring the system leaves absolutely zero footprint (ghosting) after executing a directive.

</div>

---

## 1. The "Ghost" Principle

OmniClaw is designed to be ephemeral. Running heavy local AI tools usually leaves behind gigabytes of cache, temporary images, and zombie background processes. OmniClaw operates as a "Ghost": it materializes to do the work, and completely vanishes when finished.

## 2. The Teardown Mandates

The `omniclaw_cleaner.py` daemon enforces three strict mandates at the end of every workflow or terminal exit:

1.  **RAM Flushing:** Locates and forcefully terminates any orphaned Tier-2 background processes (e.g., lingering Headless Chrome instances from Dept 13).
2.  **Directory Wiping:** Permanently deletes the `/.omniclaw_temp` directory, destroying all raw scraped data, parsed PDFs, and intermediate code drafts.
3.  **Variable Purge:** Unsets all exported environment variables from the current shell session.

## 3. The Teardown Execution Flow

```mermaid
sequenceDiagram
    participant DIR as Directive
    participant OS as OmniClaw OS
    participant CLEAN as omniclaw_cleaner.py
    participant SYS as Local System

    DIR->>OS: "Task Completed. Closing Session."
    OS->>CLEAN: "Trigger Global Teardown"
    CLEAN->>SYS: "SIGKILL all orphaned sub-processes"
    CLEAN->>SYS: "rm -rf /.omniclaw_temp"
    CLEAN->>SYS: "Flush System ENV variables"
    SYS-->>CLEAN: "System Purged."
    CLEAN-->>OS: "Zero Footprint Confirmed."
    OS->>DIR: "Shutdown Successful."
```

<br>

**[⬅️ Back to English Home](Home)**