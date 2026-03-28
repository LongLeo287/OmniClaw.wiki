<div align="center">

# 🌐 Dept 13: Nova Research

> **Document Classification: Level-2 Operations**
> 
> This page defines the parameters of Dept 13, the primary intelligence-gathering unit of the **OmniClaw Syndicate**, responsible for interfacing with the external internet.

</div>

---

## 1. Operational Mandate

Dept 13 is the Syndicate's only authorized bridge to the outside world. When the Master Router requires real-time information, market data, or documentation from a URL, it deploys Dept 13. To maintain Zero-Trust, Dept 13 is heavily sandboxed and isolated from the core graph memory.

## 2. Tier-2 Plugin Arsenal

Dept 13 relies on specialized Tier-2 plugins that are strictly lazy-loaded:

| Plugin Name | Purpose | Teardown Requirement |
| :--- | :--- | :--- |
| `Playwright_Headless` | Bypassing basic captchas, rendering JavaScript-heavy pages. | Mandatory RAM Flush |
| `BeautifulSoup_Extract` | Rapid scraping of static HTML into pure Markdown. | None (Lightweight) |
| `Firecrawl_API` | Complex, multi-page deep scraping and site mapping. | Strict Rate Limit |

## 3. The Extraction Workflow

```mermaid
flowchart LR
    ROUTER{"Master Router"} -->|"Target URL"| D13["Dept 13 (Research)"]
    D13 -->|"Spin Up"| PLUG["Playwright (Tier-2)"]
    PLUG -->|"Scrape"| WEB(("External Web"))
    WEB -->|"Raw HTML"| PLUG
    PLUG -->|"Sanitize to Markdown"| TEMP[("/.omniclaw_temp/scrape.md")]
    TEMP -->|"Read & Compress"| D13
    D13 -->|"Return Context"| ROUTER
```

<br>

**[⬅️ Back to English Home](Home)**