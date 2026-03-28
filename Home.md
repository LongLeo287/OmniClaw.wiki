<div align="center">

# 🌌 AI OS CORP: Technical Knowledge Base

> **Document Classification: Wiki Home**
> 
> Welcome to the official technical documentation of **AI OS CORP**. 
> This wiki stores all architecture specifications, execution flows, security standards, and integration guides for developers and sysadmins of the Autonomous Multi-Agent OS platform.

</div>

---

## 🏛️ 1. Core Architecture

Documentation analyzing the core system and multi-agent operating principles.

*   **[Monolithic OS Design](Monolithic-OS-Design)**: Overview of how AI OS connects Master AIs (Claude, Gemini, OpenAI) with Local resources.
*   **[3-Tier Plugin Protocol](3-Tier-Plugin-Protocol)**: Standards for tool decomposition and the Lazy-Load RAM optimization mechanism.
*   **[Cognitive Memory System](Cognitive-Memory)**: Storage and retrieval structure for long-term context data using Graph RAG.
*   **[Universal Bootstrapper](Universal-Bootstrapper)**: Multi-environment boot mechanism via the `aios` command and automatic extension injection.

---

## 🏢 2. Department SOPs

Functional specifications and input/output (I/O) parameters of the Agent system.

*   **[Dept 10 - Strix Security](Dept-10-Strix-Security)**: Source code censorship and vulnerability scanning procedures before execution.
*   **[Dept 13 - Nova Research](Dept-13-Nova-Research)**: Deep Web scraping algorithms and Knowledge Items (KIs) distillation.
*   **[Dept 20 - Content Intake (CIV)](Dept-20-Content-Intake)**: Massive pipeline converting files (PDFs, URLs) to pure Markdown formats.
*   **[Dept 22 - Operations](Dept-22-Operations)**: Git Force-Push management protocol, directory maintenance, and memory cleanup.

---

## 🛡️ 3. Security & Privacy

Crucial rules to maintain the integrity and privacy of AI OS.

*   **[Zero-Trust Model](Zero-Trust-Model)**: Internal regulations on isolating Local Data from the Internet environment.
*   **[Deep Cleaning Protocol](Deep-Cleaning)**: Execution flow of the `aios_deep_cleaner.py` Daemon (Clearing cache, wiping temp files, sanitizing Git commits).

---

## 🛠️ 4. Developer Integration

Documentation for engineers looking to expand the AI OS ecosystem.

*   **[Cross-Platform IDE Integration](Cross-Platform-IDE)**: Synchronizing execution flows across Claude Code CLI, Cursor, and OpenCode.
*   **[Custom Agent Framework](Custom-Agent-Framework)**: Standard framework to create a new Agent and connect it to the Master AI routing network.
*   **[Tier-2 Plugin Development](Tier-2-Plugin-Dev)**: Packaging Python/Node scripts into Lazy-Load plugins with automatic RAM teardown.