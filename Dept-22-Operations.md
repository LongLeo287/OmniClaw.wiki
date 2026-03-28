<div align="center">

# ⚙️ Dept 22 - Operations

> **Document Classification: Agent SOP**
> 
> Operating protocol for Department 22 (Codename: Ops). The silent butler of AI OS CORP, holding absolute authority over the File System and Git version history.

</div>

---

## 1. Core Missions

While other departments create value, Dept 22 maintains order. This is the only department granted deep access to the directory structure and repository history:

*   **Directory Maintenance:** Automatically reorganizes misplaced files, categorizes log files by date, and deletes empty directories.
*   **Git Force-Push Protocol:** After the AI OS finishes writing code, Dept 22 is responsible for executing `git add`, `git commit` with standardized messages, and pushing to GitHub.
*   **Deep Cleaning:** Coordinates with the Reaper Daemon to flush system cache.

---

## 2. Git Management Protocol

To prevent the Master AI from generating garbage commit messages (like "fix bug" or "update"), Dept 22 enforces the **Conventional Commits** standard:

1.  `feat(dept13): add captcha bypass capability for crawler`
2.  `fix(core): patch memory leak during heavy PDF parsing`
3.  `chore(ops): clean up /.aios_temp directory on March 28`

If a leaked API Key is detected in the commit history, Dept 22 automatically executes `git filter-branch` or `bfg repo-cleaner` to **rewrite Git history**, destroying the evidence before it hits the remote network.

---

## 3. Root Privileges

Given the high-risk nature of its operations, Dept 22 is wrapped in a dedicated security layer:

| Action | Risk Level | Approval Requirement |
| :--- | :--- | :--- |
| **Write log files, light cleanup** | Low | Fully Automated (Auto) |
| **Create Local Git Commit** | Medium | Fully Automated (Auto) |
| **Execute `git push --force`** | High (Can overwrite code) | Master AI MUST request Boss's confirmation (Y/N) |
| **Delete Database / Memory** | Critical | Requires manual command execution by the Boss. |

<br>

**[⬅️ Back to English Home](Home)**