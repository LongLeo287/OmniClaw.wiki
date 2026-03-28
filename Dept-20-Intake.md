<div align="center">

# 🗄️ Dept 20: Content Intake

> **Document Classification: Level-2 Operations**
> 
> This page outlines the responsibilities of Dept 20, the heavy-duty data processing unit of the **OmniClaw Syndicate**, built to ingest, parse, and index massive local files without compromising RAM.

</div>

---

## 1. Operational Mandate

Whenever the Master Router encounters a large, unstructured local file (PDFs, Images, Audio, or massive CSVs), it calls upon Dept 20. This Department specializes in converting binary or dense data formats into clean, structured Markdown that the core AI can understand, or feeding it directly into the Cognitive Memory (Graph RAG).

## 2. Heavy-Duty Plugin Arsenal (Tier-2)

Dept 20 relies on some of the heaviest tools in the ecosystem. Therefore, strict teardown protocols are enforced.

| File Type | Preferred Plugin | Sandboxing Requirement |
| :--- | :--- | :--- |
| **PDF / Docs** | `PyMuPDF` / `Marker` | High. Flushed immediately after text extraction. |
| **Images (OCR)** | `EasyOCR` / `Tesseract` | Very High. Kills GPU memory processes post-scan. |
| **Audio** | `Whisper (Local)` | Extreme. Runs in a dedicated subprocess to prevent core UI lag. |

## 3. The Intake Pipeline

```mermaid
flowchart TD
    ROUTER{"Master Router"} -->|"Analyze file.pdf"| D20["Dept 20 (Intake)"]
    D20 -->|"Request Plugin"| PLUG["PyMuPDF (Tier-2)"]
    PLUG -->|"Read"| FILE[("Local File System")]
    FILE -->|"Binary Data"| PLUG
    PLUG -->|"Extract Text"| TEMP[("/.omniclaw_temp/parsed.md")]
    TEMP -->|"Inject into Memory"| RAG[("Cognitive Memory (Graph)")]
    RAG -->|"Confirm Extraction"| D20
    D20 -->|"Teardown Plugin & Report"| ROUTER
```

<br>

**[⬅️ Back to English Home](Home)**