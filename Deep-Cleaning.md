<div align="center">

# 🧹 Deep Cleaning Protocol

> **Document Classification: Security Standard**
> 
> Execution flow of the `aios_deep_cleaner.py` Reaper Daemon. The ultimate cleanup engine that leaves absolutely no trace after every session.

</div>

---

## 1. Ephemeral Principle

The AI OS generates dozens of temporary files, caches, and environment variables during runtime. If your machine shuts down abruptly, these remnants become security vulnerabilities. 
The Deep Cleaning Protocol ensures that: **When the session ends, everything returns to the void.**

---

## 2. Annihilation Targets

The `aios_deep_cleaner.py` Daemon automatically triggers upon Terminal closure or via the `aios --clean` command:

*   **Temporary Sandbox (`/.aios_temp`):** Recursively deletes (`rm -rf`) all half-rendered images, partially scraped PDFs, or experimental code executions.
*   **Working Memory:** Wipes the `working_memory.db` file (retaining only the long-term Graph RAG data).
*   **RAM Teardown:** Forces the OS to reclaim all RAM occupied by hibernating Tier-2 Plugins.

---

## 3. Sanitize Git Commits

This is the most ruthless feature executed by Dept 22 in coordination with the Cleaner:
If the system detects that an AI accidentally committed a file containing sensitive credentials during the session, the Cleaner executes this script:

```bash
git filter-repo --path-match <leaked_file> --invert-paths --force
```
The local Git history is entirely rewritten and shredded, destroying the evidence before you can Push it to GitHub.

<br>

**[⬅️ Back to English Home](Home)**