# Step 09 · MCP — The Model Context Protocol

> **⏱️ Time:** ~2 hours · **Prereq:** Step 08 · **Best for:** AI Engineer, FDE, Automation, Data Engineer, AI PM

This is the single most important piece of plumbing in the entire AI stack. Getting MCP is like getting HTTP in 1995. Everything else starts to make sense.

---

## 🎯 What you'll learn

- Why MCP exists and what problem it solves.
- The **host / client / server** architecture.
- The difference between **tools, resources, and prompts**.
- How to install and use your first MCP servers.

---

## 1. The problem MCP solves

Before MCP, every AI app reinvented the wheel:

```
Grok Build ⇄ GitHub API (custom integration)
Grok Build ⇄ Postgres    (custom integration)
Grok Build ⇄ Slack       (custom integration)

Claude  ⇄  GitHub API (different custom integration)
Claude  ⇄  Postgres    (different custom integration)
Claude  ⇄  Slack       (different custom integration)

Copilot ⇄  GitHub API (yet another custom integration)
...
```

N agents × M tools = N×M integrations. Chaos.

## 2. The MCP solution

One protocol. Any client. Any server.

```
       Grok Build ─┐
       Claude Code ─┼── MCP (JSON-RPC) ──┬─ GitHub MCP server
       Copilot ────┘                     ├─ Postgres MCP server
                                         └─ Slack MCP server
```

N + M integrations. Sanity.

> 🧠 **The analogy everyone uses:** MCP is the **USB-C of AI**. One port (protocol), many devices (data sources). **JSON-RPC** means the client and server send JSON messages that say “call this method with these arguments.”

Anthropic open-sourced MCP in late 2024. By December 2026, it has broad support across major AI tooling, including Anthropic, OpenAI, Google, GitHub, xAI, and many developer tools.

> **Current status (December 2026):** MCP `2026-07-28` is the current specification. It made the protocol stateless — no `initialize` handshake, no `Mcp-Session-Id` header — and added a formal **extensions** framework, **MCP Apps** (server-rendered UI), the **Tasks** extension for long-running work, cacheable `tools/list` results, and stronger OAuth/OIDC authorization. The next spec release was moved to **late March 2027** (SEP-3398) under a twice-a-year cadence. Existing `2025-11-25` servers keep working; migrate once your clients support `2026-07-28`. SDK v2 is the stable line (TS v2.5.0, Dec 2026; Python `mcp` 2.x). See [modelcontextprotocol.io](https://modelcontextprotocol.io/).

---

## 3. The architecture (3 parts)

```mermaid
flowchart LR
    subgraph Host["🏠 Host (your IDE / CLI)"]
        direction TB
        LLM[LLM]
        MC[MCP Client<br/>1 per server]
    end

    subgraph Servers["🔌 MCP Servers (processes)"]
        direction TB
        S1[github server]
        S2[postgres server]
        S3[filesystem server]
        S4[your-company server]
    end

    LLM <--> MC
    MC <-->|JSON-RPC| S1
    MC <-->|JSON-RPC| S2
    MC <-->|JSON-RPC| S3
    MC <-->|JSON-RPC| S4

    style Host fill:#FAFAFA,stroke:#0A0A0A
    style Servers fill:#F5F5F5,stroke:#EF4444
```

| Component | What it is |
|-----------|-----------|
| **Host** | The application the user interacts with (Grok Build, Claude Code, Copilot, Codex). |
| **Client** | The piece of the host that speaks MCP. One per connected server. |
| **Server** | A separate process exposing tools/resources/prompts over MCP. |

### Transports

An MCP server talks to its client over:
- **stdio** (standard input/output) — server is a local subprocess that reads and writes text streams. Most common for local MCP servers.
- **Streamable HTTP** (HTTP requests with optional server-sent event streaming) — current remote transport in the MCP spec. It replaced the older **HTTP+SSE** transport, which you may still see in older clients, servers, and tutorials for backward compatibility.

---

## 4. The 3 primitives (what servers expose)

| Primitive | Who invokes it | Think of it as |
|-----------|----------------|----------------|
| **Tools** | The **model** (agent decides to call) | API endpoints, functions |
| **Resources** | The **user/client** (explicit attach) | Files, rows, documents |
| **Prompts** | The **user** (explicit insert) | Pre-built prompt templates |

### Tools example
A `github` server might expose tools:
- `create_issue(repo, title, body)`
- `list_prs(repo, state)`
- `merge_pr(repo, number)`

The agent decides *when* to call them.

### Resources example
A `filesystem` server exposes:
- `file:///home/me/project/src/` — your project dir, readable as resources.

You (or the agent) attach a resource to the conversation explicitly.

### Prompts example
A `sql-helper` server exposes a prompt called `optimize-query` that takes a SQL string and expands into a full "analyze-this-query" prompt.

> Most people think "MCP" == "tools". Tools are the most common and useful primitive, but don't forget resources and prompts.

### Extensions (new in 2026-07-28)

The 2026-07-28 revision moved optional capabilities out of the core protocol into independently versioned **extensions**:

- **MCP Apps** — servers can expose UI resources (forms, pickers, dashboards) that compatible clients render inside the conversation. Antigravity v2.34+ and the v2 TS SDK support them.
- **Tasks** — long-running work is modeled as a task handle a client can track and reconnect to, instead of holding one request open.

Clients opt into extensions, so keep a server's core tools working even when no extension is negotiated.

---

## 5. Using MCP servers today (no coding yet)

### In Grok Build (formerly Cursor) — `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxx" }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres",
               "postgresql://user:pass@localhost/db"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem",
               "./"]
    }
  }
}
```

Restart Grok Build. Ask your agent: *"Find every open PR on the `myorg/myrepo` repo and summarize them."* — it now has a `github` tool available.

**Security note:** Do not commit real tokens in `.cursor/mcp.json`. Put secrets in environment variables, use read-only tokens when possible, and give every MCP server the smallest permission set it needs.

### In Claude Code

```bash
claude mcp add github npx -y @modelcontextprotocol/server-github
claude mcp list
```

Or edit `.mcp.json` (project scope) or `~/.claude.json` (user scope) directly. Same `mcpServers` format as Grok Build's file. Claude Code can also add a remote MCP server as a claude.ai connector with `claude mcp add --web` (Dec 2026).

---

## 6. Battle-tested MCP servers (2026)

Official reference servers from [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers):

- **filesystem** — read/write local files
- **fetch** — web fetch
- **git** — read, search, and manipulate Git repositories
- **memory** — long-term memory server
- **sequential-thinking** — structured reasoning helper
- **everything** — reference/test server with prompts, resources, and tools
- **time** — timezone conversion

Popular servers like **github**, **postgres**, **sqlite**, **slack**, and **brave-search** are now archived at [servers-archived](https://github.com/modelcontextprotocol/servers-archived) or maintained by their communities — browse the official [MCP Registry](https://registry.modelcontextprotocol.io/) for the full list.

Community-maintained registry: **[mcp.so](https://mcp.so/)** — hundreds of servers, many niche.

---

## 7. When to add an MCP server

✅ **Add when:**
- You repeatedly ask the agent to do something it can't (query prod DB, check Jira).
- You have an internal API the agent keeps hallucinating about.
- You want the agent to take actions in an external system (create a ticket, post a Slack message).

🚫 **Don't add when:**
- You just need to *read* local files (the agent can already do that).
- A skill + shell access can do the job (skills are cheaper and simpler).
- You can solve it with `curl` in a shell command.

---

## 🎥 Watch

- **[Anthropic — Intro to Model Context Protocol (official)](https://www.youtube.com/results?search_query=anthropic+model+context+protocol+intro)**
- **[Matt Pocock — "What is MCP?"](https://www.youtube.com/results?search_query=matt+pocock+mcp)** — clear dev-focused explanation.
- **[AI Engineer conference — MCP talks](https://www.youtube.com/results?search_query=model+context+protocol+AI+engineer+conference)** — go deeper.

## 📚 Read

- 📘 [**modelcontextprotocol.io**](https://modelcontextprotocol.io/) — official spec + docs. Start here.
- 📄 [**MCP 2026-07-28 specification release**](https://blog.modelcontextprotocol.io/posts/2026-07-28/) — stateless core, extensions, authorization changes.
- 📘 [**MCP transports**](https://modelcontextprotocol.io/specification/latest) — current stdio and Streamable HTTP details.
- 📘 [**modelcontextprotocol/servers** (GitHub)](https://github.com/modelcontextprotocol/servers) — official servers to learn from.
- 📘 [**mcp.so**](https://mcp.so/) — community registry of 100s of servers.
- 📄 [**SynapseWire — MCP Practical Guide 2026**](https://synapsewire.com/en/posts/mcp-agentic-ai-practical-guide-2026/) — excellent overview.
- 📄 [**GitHub Docs — Enhancing Copilot agent with MCP**](https://docs.github.com/copilot/tutorials/enhancing-copilot-agent-mode-with-mcp)

---

## ✍️ Exercise (45 min)

1. Add the **filesystem**, **github**, and **fetch** servers to your Grok Build (or Claude Code) config.
2. Restart. Verify they show up (`claude mcp list` or Grok Build Settings → MCP).
3. Give the agent these tasks, one per new chat:
   - *"Summarize the top 5 open issues in `modelcontextprotocol/servers`."* (tests `github`)
   - *"Fetch https://modelcontextprotocol.io and tell me the headline."* (tests `fetch`)
   - *"What's the largest file in this repo by size?"* (tests `filesystem`)
4. In your log, note: for each task, which tool(s) did it use? How many calls? Any surprises?

---

## ✅ Self-check

1. What are the 3 primitives an MCP server can expose?
2. What's the difference between a **host** and a **client** in MCP?
3. Why doesn't MCP replace REST APIs or gRPC?

---

## 🧭 Next

→ [Step 10 · Building MCP Servers](./10-mcp-building-servers.md) — *ship your own.*
