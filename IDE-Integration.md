<div align="center">

# 💻 Cross-Platform IDE Setup

> **Document Classification: Level-4 Integration**
> 
> This guide explains how to connect the headless **OmniClaw Syndicate** core to modern IDEs (Cursor, VS Code) and CLI interfaces using the Model Context Protocol (MCP).

</div>

---

## 1. The Headless Architecture

OmniClaw is designed as a "Headless OS". It does not have a native GUI by default. Instead, it runs as a background daemon and exposes its Master Router via a standardized Model Context Protocol (MCP) bridge. This allows you to use your favorite AI code editor as the "Frontend" to command the Syndicate.

## 2. Supported UI Clients

| Client | Integration Method | Capability Level |
| :--- | :--- | :--- |
| **Cursor IDE** | MCP Server Add-on | Full Workspace Context + File I/O |
| **Claude CLI** | Local Server Bridge | High (Terminal text-based control) |
| **VS Code (Cline)** | MCP Extension | Full Workspace Context + File I/O |

## 3. The MCP Connection Flow

```mermaid
flowchart LR
    IDE["Cursor IDE (Frontend)"] <-->|"JSON-RPC via stdio"| MCP["OmniClaw MCP Server"]
    MCP <-->|"Function Calls"| ROUTER{"Master Router"}
    ROUTER <-->|"Execute"| DEPTS["Departments (10, 13, 20, 22)"]
```

## 4. Quick Setup (Cursor IDE)

1. Open Cursor Settings -> `Features` -> `MCP Servers`.
2. Click **Add New MCP Server**.
3. Set