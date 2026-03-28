<div align="center">

# 🗜️ Dept 20 - Content Intake

> **Document Classification: Agent SOP**
> 
> Operating protocol for Department 20 (Codename: CIV - Content Intake Valve). The massive data crusher of AI OS, designed to convert raw files of any format into pure Markdown for the Master AI to digest.

</div>

---

## 1. Core Missions

Master AIs (Claude, Gemini) are highly intelligent, but their optimal "diet" is plain text. Dept 20 acts as the "digestive system" of the entire Corporation:

*   **PDF Parsing:** Extracts text from scientific reports and massive manuals, isolating tables and discarding irrelevant headers/footers.
*   **Batch Conversion:** Receives a chaotic directory of `.docx`, `.xlsx`, `.csv`, `.html` files and systematically crushes them into `.md` format.
*   **Code Normalization:** Reads source code files, automatically injects language tags (e.g., \`\`\`python), and removes trailing whitespaces to drastically save your Token quota.

---

## 2. The Intake Pipeline

When you throw a batch of documents into the system, Dept 20 executes a closed 3-step pipeline:

```mermaid
graph LR
    A["Raw Data (PDF, Word, HTML)"] -->|Step 1| B("Extractor")
    B -->|Step 2| C("Noise Filter")
    C -->|Step 3| D["Pure Markdown"]
    D -.->|Storage| E[("Graph RAG Memory")]
```

*   **Step 1:** Uses specialized libraries (PyMuPDF, BeautifulSoup) to extract raw text.
*   **Step 2:** Applies Heuristic algorithms to discard navigation menus, ads, page numbers, and corrupted characters (Mojibake).
*   **Step 3:** Reformats into standard Markdown (creating `#` headings, `|---|` tables, `*` lists) and outputs the payload.

---

## 3. I/O Parameters

| Protocol | Technical Parameter | Data Format |
| :--- | :--- | :--- |
| **Input** | Single File Path or Directory Path. | Mixed Formats |
| **Output** | Ultra-clean, Token-optimized Markdown string. | `.md` / `String` |
| **Limits** | Max 500MB/file to prevent Local RAM bottlenecks. Automatically applies Chunking if exceeded. | Throws Error if bypassed. |

<br>

**[⬅️ Back to English Home](Home)**