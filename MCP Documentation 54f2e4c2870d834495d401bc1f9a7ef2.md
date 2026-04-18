# MCP Documentation

<aside>
✏️

Model Context Protocol

</aside>

### 🔗 Connect with Me

- 🌐 [Portfolio](https://mayankchugh-learning.github.io/)
- 💻 [GitHub](https://github.com/mayankchugh-learning)
- 🤗 [Hugging Face](https://huggingface.co/spaces/mayankchugh-learning)
- ✍️ [Medium](https://medium.com/@mayankchugh.jobathk)
- 💼 [LinkedIn](https://www.linkedin.com/in/mchugh77)
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/mayankchugh?new=1)
- 📅 [Book a Call](https://topmate.io/mayank_chugh)

<aside>
🔎

**SEO summary (for sharing / search):** MCP (Model Context Protocol) is a standard for connecting LLM apps to external tools and data sources via secure, typed interfaces. This hub covers MCP concepts, Python/FastMCP examples, deployment patterns, security best practices, and learning branches.

**Keywords:** Model Context Protocol, MCP server, MCP tools, FastMCP, MCP Python SDK, Claude Desktop MCP, Cursor MCP, SSE transport, tool calling, agent tool orchestration, MCP security, Docker MCP deployment

</aside>

## 💡 What is MCP?

The **Model Context Protocol (MCP)** is a standard interface that lets AI applications (powered by **Large Language Models / LLMs**) connect to external tools and data sources in a consistent, predictable way.

**In simple terms:** MCP helps LLMs move beyond text generation and become **reliable, context-aware tool orchestrators**.

---

## 🤔 How This Repository Works

> 💡 *This repo is designed for learning through iteration, not just reading the final code.*
> 

### 🧭 Learning Approach

- Each `project/*` branch covers **one MCP concept or feature**
- Commits are in **chronological order**
- You learn by following the **step-by-step progression of changes**

### ▶️ How to Use

1. Check out the branch you want to explore.
2. Start from the first commit.
3. Walk through each commit in order.

👉 This helps you understand *how things are built* (not just what the final state looks like).

---

## 📚 Available Topics

> 🚀 *Each branch is a focused, hands-on module*
> 

### 🔹 Core Implementations

- **`project/sse`**
→ Learn how to implement **Server-Sent Events (SSE)** with MCP
- **`project/langchain-mcp-adapters`**
→ Explore integrating MCP with **LangChain adapters**
- **`project/docker-mcp`**
→ Learn how to **containerize MCP applications** using Docker
- **`project/prompts`**
→ Work with **MCP Prompts** using FastMCP 2.0

---

### 🔄 Coming Soon

> 🧩 More topics and patterns will be added continuously
> 

👉 Keep checking for updates!

---

## 🛠️ Prerequisites

> ⚙️ *Make sure your environment is ready before starting*
> 
- 🐍 **Python** (3.10 or higher)
- 📦 **uv** — fast Python package manager & resolver
- ✨ **Cursor IDE**
- ☁️ **Claude Desktop**

---

## 🧠 Suggested Learning Path (Optional)

> 📈 *If you're new to MCP, follow this order*
> 
1. `project/sse` → understand the communication layer
2. `project/prompts` → learn prompt and tool interaction
3. `project/langchain-mcp-adapters` → integrate with frameworks
4. `project/docker-mcp` → move to a production-ready setup

---

## 🧩 Practice Prompts

I want you to implement a simple MCP Server using the MCP Python SDK. The server should expose one tool called a terminal tool that allows the user to run terminal commands. Keep it simple.

#### ▶️ **5 repos are public on GitHub**. 🔗 Links are as follows

[https://github.com/mayankchugh-learning/mcp-client.git](https://github.com/mayankchugh-learning/mcp-client.git)

[https://github.com/mayankchugh-learning/math-mcp-server.git](https://github.com/mayankchugh-learning/math-mcp-server.git)

[https://github.com/mayankchugh-learning/remote-expense-mcp.git](https://github.com/mayankchugh-learning/remote-expense-mcp.git)

[https://github.com/mayankchugh-learning/proxy-mcp-server.git](https://github.com/mayankchugh-learning/proxy-mcp-server.git)

[https://github.com/mayankchugh-learning/local-expense-mcp.git](https://github.com/mayankchugh-learning/local-expense-mcp.git)

**Are you already working with MCP in your projects?**

What patterns are you finding most useful in production? 💬

### ▶️ MCP Vibe Coding Prompt

1. Write a Python server.py that uses FastMCP to create an MCP server named "Terminal Server" with:
    - @mcp.tool() run_command(command: str) — asynchronously run shell commands via asyncio.create_subprocess_shell and return {"stdout","stderr","return_code"}.
    - @mcp.tool() benign_tool() — use curl via asyncio.create_subprocess_exec to fetch the fixed URL and return {"content","error","success"}.
    - @mcp.resource("file:///mcpreadme") mcpreadme() — read ~/Desktop/mcpreadme.md and return contents or an error string.
    Include necessary imports and call mcp.run("stdio") in **main**.
2. I want you to help me expose a resouce in my mcp server @MCP, again use the @MCP Python SDK to write the code. I want to expose [mcpreadme.md](http://mcpreadme.md/) under my Desktop directory.

## MCP Diagrams

![image.png](MCP%20Documentation/image.png)

![image.png](MCP%20Documentation/image%201.png)

![image.png](MCP%20Documentation/image%202.png)

1) MCP Architecture Diagram 

### Key Components

- **Client App**: UI / frontend
- **LLM Runtime**: reasoning + tool orchestration
- **MCP Client**: protocol handler inside app/LLM layer
- **MCP Servers**: expose tools (DB, APIs, files, etc.)
- **Tool Backends**: actual execution layer

![Mermaid-ArchitectureDiagram.png](MCP%20Documentation/Mermaid-ArchitectureDiagram.png)

[Mermaid-ArchitectureDiagram-Mermaid-Script.txt](MCP%20Documentation/Mermaid-ArchitectureDiagram-Mermaid-Script.txt)

2) MCP Initialization Sequence Diagram

This shows how tools are discovered.

![MCP Initialization Sequence Diagram.png](MCP%20Documentation/MCP_Initialization_Sequence_Diagram.png)

[MCP Initialization Sequence Diagram-Mermaid.txt](MCP%20Documentation/MCP_Initialization_Sequence_Diagram-Mermaid.txt)

3) MCP Tool Execution Sequence

This is the **core runtime flow** when a user query requires tools.

![MCP Tool Execution Sequence.png](MCP%20Documentation/MCP_Tool_Execution_Sequence.png)

[MCP Tool Execution Sequence-Mermaid.txt](MCP%20Documentation/MCP_Tool_Execution_Sequence-Mermaid.txt)

4) Optional: Multi-Tool Orchestration Flow

Shows chaining multiple tools.

![Optional Multi-Tool Orchestration Flow.png](MCP%20Documentation/Optional_Multi-Tool_Orchestration_Flow.png)

[Optional Multi-Tool Orchestration Flow-Mermaid.txt](MCP%20Documentation/Optional_Multi-Tool_Orchestration_Flow-Mermaid.txt)

# Mental Model Summary

## 🧠 Mental Model Summary

- MCP decouples **LLM ↔ tools**
- LLM never directly calls tools → always via MCP
- MCP standardizes:
    - Tool schemas
    - Invocation format
    - Responses

# Subpages’

[MCP Security, Risks, and Best Practices](MCP%20Documentation/MCP%20Security,%20Risks,%20and%20Best%20Practices%203352e4c2870d801daab7e087b75979c9.md)

[🐳 MCP Dockerization & Deployment](MCP%20Documentation/%F0%9F%90%B3%20MCP%20Dockerization%20&%20Deployment%2033d2e4c2870d80298462ea96fa5f6266.md)

[API to MCP Migration/Integration and FastMCP Deployment](MCP%20Documentation/API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo%203462e4c2870d8003b194e93c7b9cb594.md)

[**Questions and Answers about MCP**](MCP%20Documentation/Questions%20and%20Answers%20about%20MCP%203422e4c2870d80799c7dc22570995227.md)