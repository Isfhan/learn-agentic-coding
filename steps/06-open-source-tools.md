# Step 06 · Open-Source Coding Agents

> **⏱️ Time:** ~2 hours · **Prereq:** Step 05 · **Best for:** every track (pick one OSS tool)

Closed tools are convenient. Open-source tools give you **privacy, portability, and understanding** — you can literally read how the agent loop is implemented.

---

## 🎯 What you'll learn

- The five flagship OSS coding agents: **Aider, Cline, Continue, Qwen Code, OpenCode**.
- When to reach for OSS vs. a commercial tool.
- How to run an agent fully **local** (no cloud) with Ollama + Qwen.
- A big picture of "agent internals" you'll reuse in Step 16.

---

## The contenders at a glance

| Tool | Shape | Vibe |
|------|-------|------|
| **Aider** | CLI | Unix-philosophy. Git-native. Token-efficient. |
| **Cline** | VS Code + JetBrains (+ CLI) | Autonomous with step approval. Polished UI. |
| **Continue** | VS Code + JetBrains | Most configurable. Great autocomplete + chat. |
| **Qwen Code** | CLI | Alibaba's open-source agent. Runs massive local models. |
| **OpenCode** | CLI + web + desktop | Model-agnostic (bring-your-own-model). Shared background service, Code Mode, background subagents, skills, hooks, MCP. Fast-growing community. |

All are **free** — you pay only for LLM tokens (or zero if you self-host).

Two newer 2026 entrants are also worth knowing: **Grok Build TUI** (xAI's terminal agent, now the companion terminal to the former Cursor desktop app) and **Kimi Code** (Moonshot's open-source terminal agent, now on Kimi K3.1 Pro).

---

## 1. Aider — the terminal minimalist

```bash
pip install aider-install
aider-install
aider
```

**Why it's special:**
- Auto-commits every change with a clear message.
- "Repo map" summarizes your codebase into a few thousand tokens instead of dumping whole files — more token-efficient than naive full-file dumps for multi-file work.
- Works with many model providers (check current docs for the full list).

**Killer workflow:**
```bash
# Use Claude for the plan, a fast model for edits
aider --architect --editor-model openai/gpt-6-luna --model anthropic/claude-sonnet-5-5
```
"Architect mode" lets a strong reasoning model plan, while a faster/cheaper model does the mechanical edits.

---

## 2. Cline — the autonomous IDE agent

- Install from the VS Code or JetBrains marketplace — or run the CLI with `npm i -g cline`.
- Shows every step (read this file, run this command, edit this) and asks approval.
- Great for regulated environments needing audit trails.
- Supports many model providers; also supports **Plan vs. Act modes**.

**Killer feature:** it can control a **real browser** natively, which is gold for frontend work.

---

## 3. Continue — the customizer's dream

- VS Code + JetBrains.
- Config via a YAML file — you define exactly which models handle chat, autocomplete, edits.
- Slash commands, context providers (`@codebase`, `@docs`, `@terminal`), and custom actions.
- Best if you want a **team-shareable AI config** checked into git.

Example `config.yaml`:

```yaml
models:
  - name: Claude Sonnet
    provider: anthropic
    model: claude-sonnet-5-5
    roles: [chat, edit]
  - name: Qwen3.8
    provider: ollama
    model: qwen3.8:27b
    roles: [autocomplete]
contextProviders:
  - name: codebase
  - name: docs
```

---

## 4. Qwen Code — open, powerful, self-hostable

Alibaba's answer to Claude Code. Open source under a permissive license; v0.28.0 (Nov 2026) adds Qwen4-Max API support and a desktop app. Pair it with Qwen4-Max (hosted) or the open-weight Qwen4-35B-A3B (Apache 2.0, Dec 2026) / Qwen3.8 family for local use.

```bash
npm i -g @qwen-code/qwen-code
qwen
```

Why it's exciting:
- **Fully self-hostable** — zero cloud calls if you run Qwen locally via vLLM or Ollama.
- **Strong autonomy** — designed for agentic multi-turn planning.
- **Open license** — you can modify the agent loop itself.

---

## 4.5. OpenCode — the model-agnostic terminal agent

OpenCode (by Anomaly, `anomalyco/opencode`) is a deliberately **model-agnostic** (bring-your-own-model) agent. **OpenCode 2.x** (since Oct 2026) runs one shared background service across terminal, web, and desktop, ships **Code Mode** by default for MCP servers, runs subagents in the background (2.3.0), and adds a signed-in browser and scheduled automations (2.4.0); latest release v2.5.1 (Dec 9, 2026). It supports the same stack this roadmap teaches — **MCP**, **skills**, **hooks**, **subagents** — and has one of the largest OSS communities in the space (233k+ GitHub stars, 1.1k+ contributors as of December 2026). Anthropic blocked third-party Claude OAuth use in early 2026, so bring your own API keys for Claude models.

```bash
npm install -g opencode-ai
opencode
```

Why it's worth knowing:
- **No vendor lock-in** — switching models doesn't mean switching tools.
- **Same primitives as the rest of this roadmap** — skills/rules/hooks concepts transfer directly.
- **Great "second agent"** — keep a commercial tool as primary, use OpenCode when you want a BYO-model fallback or local models.

---

## 5. Run an agent fully local (privacy mode)

A fun exercise that'll make you popular at work:

### Setup (15 min)

```bash
# 1. Install Ollama: https://ollama.com
# 2. Pull a coding model
ollama pull qwen3.8:27b  # Apache 2.0; ~17GB at Q4. On a bigger machine try qwen4:35b-a3b (~37GB Q4, 1M context)

# 3. Point Aider at it
aider --model ollama/qwen3.8:27b --no-auto-commits
```

Now you have a coding agent running **completely offline**. No API keys, no data leaving your machine.

> ⚠️ Quality is noticeably below frontier cloud models (`claude-opus-5-5`, `gpt-6.3-astra`). Use for privacy-critical tasks or experimentation, not everything.

---

## 6. Big picture: "what's actually inside"

Every OSS agent does roughly this:

```python
def agent(goal, context, tools):
    while True:
        # 1. Assemble the prompt
        prompt = system_prompt + context + goal + tool_schemas

        # 2. Call the LLM
        response = llm.chat(prompt, tools=tools)

        # 3. If the LLM chose a tool, run it
        if response.wants_tool():
            tool_result = run_tool(response.tool_name, response.args)
            context += tool_result
            continue

        # 4. Otherwise, it's done
        return response.message
```

**That is the entire core.** Grok Build, Claude Code, Cline, and Aider all build on this — the differences are:

- Which tools are exposed (read_file, shell, browser, MCP…)
- How context gets trimmed/summarized
- UX around approvals, diffs, history

Pick an OSS agent and **read its main loop file**. Aider's is in `aider/coders/base_coder.py`; Cline's is in `src/core/`. You'll never fear agents again.

---

## 7. When to pick what

| Situation | Reach for |
|-----------|-----------|
| Terminal person, token-conscious | **Aider** |
| Need approvals / audit trail | **Cline** |
| Polyglot IDE team (VS Code + JetBrains) | **Continue** |
| Air-gapped / regulated / privacy-critical | **Qwen Code** + Ollama |
| Want any model without lock-in | **OpenCode** |
| Want one session across terminal + desktop with Code Mode and automations | **OpenCode 2.x** |
| You want to *read* the agent source | Any of the above |

---

## 🎥 Watch

- **[Aider walkthrough](https://www.youtube.com/results?search_query=aider+ai+tutorial+2026)** — search recent videos.
- **[Cline in VS Code — real workflow](https://www.youtube.com/results?search_query=cline+vs+code+tutorial+2026)**
- **[Continue.dev official channel](https://www.youtube.com/@continuedev)**
- **[Running local LLMs with Ollama](https://www.youtube.com/results?search_query=ollama+local+llm+coding+agent)**

## 📚 Read

- 📘 [**Aider** (GitHub)](https://github.com/Aider-AI/aider)
- 📘 [**Cline** (GitHub)](https://github.com/cline/cline)
- 📘 [**Continue** (GitHub)](https://github.com/continuedev/continue)
- 📘 [**Qwen Code** (GitHub)](https://github.com/QwenLM/qwen-code)
- 📘 [**OpenCode** (GitHub)](https://github.com/anomalyco/opencode) · [changelog](https://opencode.ai/changelog)
- 📄 [**"Aider vs Cline vs Continue" (vibecodemeta)**](https://vibecodemeta.com/blog/aider-vs-cline-vs-continue/)
- 📄 [**"Best Open-Source AI Coding Agents 2026"**](https://cssauthor.com/best-open-source-ai-coding-agents/)

---

## ✍️ Exercise (45 min)

1. Install **Aider** and give it a real task on one of your projects.
2. Pick one OSS agent repo (Aider, Cline, or Continue). Open its main file on GitHub. Read the agent loop. Can you map it to the pseudocode above?
3. Bonus: install **Ollama**, pull `qwen3.8:27b` (or `qwen4:35b-a3b` if you have the RAM/VRAM), and run Aider fully offline on a toy task.
4. Log:
   - What surprised you about the source code?
   - Which OSS tool would you bring to a privacy-sensitive job?

---

## ✅ Self-check

1. What's the "repo map" and why does it matter?
2. What are the 4 steps of every agent loop?
3. Which OSS tool would you pick for an air-gapped environment?

---

## 🧭 Next

→ [Step 07 · Rules & Memory](./07-rules-and-memory.md)
