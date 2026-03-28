<div align="center">

# 🔭 Dept 13 - Nova Research

> **Document Classification: Agent SOP**
> 
> Operating protocol for Department 13 (Codename: Nova). The "Eye" of AI OS CORP, specializing in web scraping, deep reading, and knowledge distillation.

</div>

---

## 1. Core Missions

Dept 13 is not merely a Google search wrapper. It is a high-level semantic analysis and web scraping engine:

*   **Deep Scraping:** Accesses and extracts content from complex websites (bypassing basic Captchas, handling JavaScript-rendered pages).
*   **Cross-Referencing:** Automatically cross-checks information from multiple sources (Reddit, GitHub Issues, Documentations) to verify the accuracy of a technical issue.
*   **Knowledge Distillation:** Transforms a chaotic mess of dozens of webpages into a concise, standard Markdown report, keeping only the "meat" and discarding the "noise".

---

## 2. KIs (Knowledge Items) Output Standard

The ultimate goal of Dept 13 is not to return raw URLs, but to generate **KIs (Knowledge Items)** to inject directly into the Memory System (Graph RAG).

A standard KI file produced by Dept 13 must follow this strict structure:

1.  **Metadata:** Date scraped, Source URL, Source Reliability Score.
2.  **TL;DR:** Explains the core concept in 3 sentences.
3.  **Cleaned Payload:** Code Snippets, tables, or technical specs stripped of all HTML tags.
4.  **Relations:** Links this knowledge to your existing Local projects.

---

## 3. I/O Parameters

| Protocol | Technical Parameter | Dependencies |
| :--- | :--- | :--- |
| **Input** | Query string, Target URL list, or General Research Topic. | N/A |
| **Output** | Synthesized Markdown report, or a `.json` file containing packaged KIs. | N/A |
| **Tools** | Uses `Firecrawl` (Tier-1) for Web Scraping, `Serper API` for high-speed search. | Requires temporary Internet Access allocation. |

<br>

**[⬅️ Back to English Home](Home)**