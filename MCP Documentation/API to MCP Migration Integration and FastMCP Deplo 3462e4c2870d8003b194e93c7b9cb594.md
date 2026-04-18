# API to MCP Migration/Integration and FastMCP Deployment

<aside>
💡

This page documents a reference MCP server and the practical steps to migrate FastAPI endpoints to FastMCP tools, then deploy the server using [fastmcp.cloud](http://fastmcp.cloud).

</aside>

### 🔗 Connect with Me

- 🌐 [Portfolio](https://mayankchugh-learning.github.io/)
- 💻 [GitHub](https://github.com/mayankchugh-learning)
- 🤗 [Hugging Face](https://huggingface.co/spaces/mayankchugh-learning)
- ✍️ [Medium](https://medium.com/@mayankchugh.jobathk)
- 💼 [LinkedIn](https://www.linkedin.com/in/mchugh77)
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/mayankchugh?new=1)
- 📅 [Book a Call](https://topmate.io/mayank_chugh)

## Overview

**Repo example:** `mayankchugh-learning/remote-expense-mcp` 🔗

The example implements a **FastMCP-based MCP server** that tracks expenses in a **local SQLite** database and exposes both:

- **Tools** (actions)
- **Resources** (readable data)

## What the MCP server exposes 🧰

### Tools 🛠️

- `add_expense(date, amount, category, subcategory?, note?)`
- `list_expenses(start_date, end_date)`
- `summarize(start_date, end_date, category?)`

### Resource 📦

- `expense:///categories` → returns a JSON list of categories (from `categories.json` or embedded defaults)

---

## 1) FastAPI → FastMCP migration (endpoint logic → tool logic) 🔄

### Conceptual mapping

- **FastAPI route handler** → **Python function** → **FastMCP tool**

The key idea: keep the same validation and business logic, but replace HTTP route wiring with an MCP tool decorator.

### FastAPI (illustrative)

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/expenses")
def add_expense(payload: dict):
    # validate payload
    # write to SQLite
    return {"ok": True}
```

### FastMCP (tool form)

```python
from fastmcp import FastMCP

mcp = FastMCP("Remote Expense MCP")

@mcp.tool()
def add_expense(
    date: str,
    amount: float,
    category: str,
    subcategory: str | None = None,
    note: str | None = None,
) -> dict:
    # reuse the same validation/business logic
    # write to SQLite
    return {"ok": True}
```

### Why this migration is usually straightforward

- Your **core business logic** (SQLite insert/query/aggregation) stays the same.
- Your contract stays clear:
    - FastAPI: request body / query params → JSON response
    - FastMCP: tool parameters → JSON-serializable output
- Using ISO date strings (e.g., `YYYY-MM-DD`) keeps range queries stable in SQLite.

---

## 2) Deploying to [fastmcp.cloud](http://fastmcp.cloud) (GitHub repo → hosted MCP server) 🚀

Below is a deployment checklist you can follow and refine after a first successful deploy.

### Deployment workflow

1. Push the MCP server to GitHub (the example repo is already structured for this).
2. Open `fastmcp.cloud`.
3. Connect your GitHub account and select the repository:
    - `mayankchugh-learning/remote-expense-mcp`
4. Configure the deployment entry command (example):
    - `uv run python main.py`
5. Deploy.
6. Validate:
    - Tools: `add_expense`, `list_expenses`, `summarize`
    - Resource: `expense:///categories`

### Screenshot placeholders

#### Screenshot 1 — Connect GitHub ([fastmcp.cloud](http://fastmcp.cloud))

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%201.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%202.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%203.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%204.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%205.png)

#### Screenshot 2 — Repo selection

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%206.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%207.png)

#### Screenshot 3 — Deployment config (entry command / transport)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%208.png)

#### Screenshot 4 — Deploy confirmation + logs

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%209.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2010.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2011.png)

#### Screenshot 5 — Tool discovery

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2012.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2013.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2014.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2015.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2016.png)

#### Screenshot 6 — Resource view

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2017.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2018.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2019.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2020.png)

![image.png](API%20to%20MCP%20Migration%20Integration%20and%20FastMCP%20Deplo/image%2021.png)

### Caption text (paste under screenshots)

> After deployment, the hosted MCP server exposes the same tools and resources defined in the repo. MCP clients can discover schemas and invoke tools to read/write expense data.
> 

---

## 3) Notes on implementation choices (why this repo is a good reference) 🧠

### A) Tools vs. resources (actions vs. data)

In this repo:

- **Tools** perform operations (write/query/aggregate)
- The **resource** provides retrievable reference data (`expense:///categories`)

This separation clarifies *what an agent can do* vs. *what it can fetch*.

### B) SQLite persistence (self-contained)

- Uses a local SQLite database (e.g., `expenses.db`).
- Keeping storage embedded makes the server easy to run and test without external infrastructure.

### C) Date-range correctness via ISO strings

- Tools expect ISO date strings (`YYYY-MM-DD`).
- This makes sorting and range filtering reliable in SQLite.

---

## What this repo demonstrates (summary) ✅

- MCP server over HTTP
- Tool-based expense create/query/summarize operations
- A resource for category metadata
- SQLite-backed persistence
- A clean baseline for **FastAPI → FastMCP** migration + hosted deployment