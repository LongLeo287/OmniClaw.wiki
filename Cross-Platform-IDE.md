<div align="center">

# 💻 Cross-Platform IDE Integration

> **Document Classification: Developer Guide**
> 
> Guide on setting up and synchronizing the execution flow of AI OS with modern development environments like Cursor, VSCode, and Claude Code CLI via the MCP (Model Context Protocol).

</div>

---

## 1. The MCP Bridge Protocol

AI OS does not lock you into a single UI. It runs silently as a daemon and exposes its Tools via the standard Model Context Protocol.

*   **Front-end Agnostic:** You can chat with AI OS from the terminal, a browser, or inject it directly into your coding IDE.
*   **Local Security:** The MCP connection operates over internal STDIO or SSE streams (`localhost`) and never exposes ports to the Internet.

---

## 2. Environment Configurations

### ⚙️ Cursor IDE (Recommended)
Cursor is the optimal environment for commanding AI OS.
1. Boot AI OS via terminal: `aios --mcp-server`
2. Open Cursor, navigate to **Settings > Features > MCP**.
3. Add a new server, pointing to the AI OS path.
4. Update the `.cursorrules` file in your root directory to force Cursor's AI to strictly adhere to the Corporation's standard output formats.

### 🐍 Claude Code CLI
For Terminal enthusiasts who prefer a mouse-free workflow.
1. Global install: `npm install -g @anthropic-ai/claude-code`
2. Link to AI OS: Run `claude mcp add aios "python -m aios.mcp_server"`
3. Type `claude` to instantly start delegating tasks to AI OS Agents directly from the command line.

### 🔵 VSCode (Native)
Utilize the official AI OS extension. The `Universal Bootstrapper` typically injects this extension automatically when you run `aios`. For manual configuration, simply load the `.vsix` file located in the `/extensions` directory.

---

## 3. Memory Sync

Regardless of which IDE you use, all chat histories and modified files are recorded by the AI OS Graph RAG. You can be coding in Cursor, switch to the Terminal, and type *"Continue fixing that function from earlier"*, and the system will instantly grasp the exact context.

<br>

**[⬅️ Back to English Home](Home)**