# Step 03 · The AI Coding Tool Landscape (December 2026)

> **⏱️ Time:** ~1 hour · **Prereq:** Step 02 · **Best for:** every track

You do **not** need to master every tool. You need to know the *categories*, pick 1–2 daily drivers, and be comfortable switching.

---

## 🎯 What you'll learn

- The 4 categories of agentic coding tools.
- The tradeoffs between **IDE-native** and **CLI-native**.
- Which tool fits which kind of task.
- How to make a "primary + sidekick" setup.

---

## The 4 categories

```mermaid
flowchart TD
    A[Agentic Coding<br/>Tools] --> B[IDE-native<br/>in your editor]
    A --> C[CLI-native<br/>in your terminal]
    A --> D[OSS frameworks<br/>open-source tools]
    A --> E[Cloud agents<br/>remote PR builders]
```

### 1. IDE-native (the "in-editor" experience)

Built into (or deeply integrated with) your code editor.

| Tool | Strength | Weakness | Pricing |
|------|----------|----------|---------|
| **Grok Build** (formerly Cursor) | Rebranded Nov 30, 2026. Rewritten Agents Window (open beta), Marketplace plugins, async subagents, worktrees, rules/skills/hooks, voice chat, multiplayer steering, cloud agents. Runs Grok 4.7 plus third-party models (Claude Opus 5.5, GPT-6.3 Astra, Gemini 4); desktop still reads `.cursor/` config | Forks VS Code (not VS Code itself); `@Cursor` tags become `@Build` | ~$20/mo |
| **GitHub Copilot (Agent Mode + coding agent + Fusion)** | Universal, works in VS Code / JetBrains / Xcode; deep GitHub integration; MCP support; Copilot CLI; AI Credits billing since June 2026; **Copilot Fusion** (GA Dec 7, 2026) picks model + workflow per turn — Fusion Max tops the Artificial Analysis Coding Agent Index v2.1 at $4.13/task | Less bleeding-edge than Grok Build for some local agent workflows | Free; Pro $10, Pro+ $39, Max $100 (AI Credits: 1 credit = $0.01) |
| **Devin Desktop** (formerly Windsurf) | Agent Command Center; Devin Local; built-in Browser tab; **Devin Fusion** planner + executor harness; sign in with ChatGPT to bill GPT usage to a ChatGPT plan; runs Codex/Claude/OpenCode via ACP (Agent Client Protocol) | Renamed in 2026; name still settling | ~$20/mo |
| **Google Antigravity** | **Antigravity 2.0**: Gemini 4 Neon-native agent IDE + `agy` CLI + SDK; `/swarm` multi-agent orchestration, Remote Agents in cloud VMs, MCP Apps support; runs some non-Google models (Claude, GPT-OSS) | Newer; Google-ecosystem focused; **Jules shuts down Dec 31, 2026** (folded into Antigravity) | Free; Google AI Pro ~$20, Ultra $100–$200 |

### 2. CLI-native (the "agent in a terminal" experience)

Run in your shell, see your files, execute commands directly.

| Tool | Strength | Weakness | Pricing |
|------|----------|----------|---------|
| **Claude Code** | Most agent-native workflow; dynamic workflows, effort control, Skills, hooks, subagents, plugins; experimental **Code Mode** (model writes JS that chains tool calls), Remote Control, `/background`, `/fork`, desktop Browser pane; Opus 5.5 default | Tied to Anthropic | Usage-based (Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Fable 5.2 $8/$40 per M tokens); Pro $20/mo ($17 annual), Max $100, Ultra $200 |
| **OpenAI Codex CLI** | GPT-6.3 Astra (Dec 11) for hard work + GPT-6.2 Sol for everyday; Code Mode; shared MCP connections + blocking hooks; `codex --cloud`; open-source Rust CLI; persistent mode up to 24h | Tied to OpenAI | Free / Go $8 / Plus $20 / Pro from $100 / Business & Enterprise |
| **Gemini CLI → Antigravity CLI** | Gemini 4 Neon / Carbon / Hydrogen access, plus some third-party models (Claude, GPT-OSS); 1M context; Google Search grounding; `agy` v1.5.x adds MCP Apps, Remote Agents, ACP editor support | Gemini CLI sunset June 18, 2026 for consumer tiers; Antigravity CLI (`agy`, Go-based) adds parallel subagents and async multi-agent workflows | Usage-based / plan-based |
| **Qwen Code** | Fully open CLI + desktop + SDK (v0.28.0, Nov 2026); Qwen4-Max (API) plus open-weight Qwen4-35B-A3B / Qwen3.8 for local or self-host | Infra required for best local perf | Free (model costs) |
| **Aider** | Token-efficient repo-map; git-native auto-commits | Terminal-only UX | Free (model costs) |
| **OpenCode** | Model-agnostic (broad provider support, bring-your-own-model); **OpenCode 2.x** shared service across terminal/web/desktop; Code Mode default for MCP; background subagents; built-in browser + scheduled automations; ~233k stars, 1.1k+ contributors (Dec 2026) | Fast release pace (v2.5.1 Dec 9, 2026); Claude OAuth blocked Jan 2026 — bring API keys for Claude | Free (model costs) |
| **Muse Code** (Meta) | Fail-closed OS sandbox by default; Muse Spark 1.3 / Muse Wonder (Oct 2026) / subscription-only Wonder Full; cheap Muse Ember ($0.10/$0.50); async background agents + audit event log | Frontier models gated behind paid plans; smaller ecosystem | Plans from $50/mo (Power) to $200/mo (Maximum) |
| **Kimi Code** (Moonshot, 2026) | Open-source terminal agent; Kimi K3.1 Pro (1M context, $2/$10, open weights under modified MIT; K3 retires Dec 18) + K2.8; parallel subagents (coder/explore/plan); ACP editor integration | Newer ecosystem; bring your own model provider | Usage-based |
| **Grok Build TUI** (xAI/SpaceXAI) | Companion terminal to the former Cursor desktop app; runs Cursor's agent harness + third-party models; workflows (`.grok/workflows/`), agent-to-agent messaging, dynamic memory, remote control from mobile; v2.0.9 (Dec 3, 2026) | New unified CLI (`grok`; legacy `agent` automations still work); subscription required | Bundled with SuperGrok ~$30/mo or X Premium+ |

### 3. OSS extensions for VS Code / JetBrains

| Tool | Strength | Weakness |
|------|----------|----------|
| **Cline** | Autonomous with step approval; many model providers | UI still evolving |
| **Continue** | Most flexible config; VS Code + JetBrains | Less "agentic" by default |
| **Roo Code** | Cline fork with deep role-based modes | Smaller community |

### 4. Cloud agents (work happens on a remote sandbox)

You assign a task, they return a PR.

| Tool | Strength | Weakness |
|------|----------|----------|
| **Devin** | Full autonomous "employee" UX; Devin Cloud / Desktop / CLI / Bots; **Devin Fusion** multi-model planner + executor harness | Expensive; mixed reviews |
| **OpenHands** (formerly OpenDevin) | Open-source autonomous coding agent | Self-hosted infra required |
| **GitHub Copilot coding agent** | Tight GitHub issue → PR loop; **Copilot Fusion** model/workflow routing; good governance fit for GitHub teams | GitHub-only |
| **Grok Build Cloud Agents** (formerly Cursor Cloud Agents) | Spawn from phone/web/voice; multiplayer steering (Nov 2026); shareable canvases; Environments API beta (up to 300 repos) | Still maturing; shared sessions do not load personal secrets |
| **OpenAI Codex (Cloud)** | Parallel multi-task execution; GPT-6.3 Astra with persistent mode (up to 24h) | Newer |
| **Gemini Enterprise Agent Platform** | Strong if your team lives in Google Cloud or Workspace | Product surface changes quickly |
| **Antigravity Remote Agents** (Google) | Cloud VMs with `/swarm` multi-agent orchestration and parallel Browser Use subagents; absorbs Jules' role | Paid consumer plans only for personal accounts; not Workspace/Cloud business accounts |

---

## How to choose: decision tree

```mermaid
flowchart TD
    Q1{Where do you<br/>spend most<br/>of your time?}
    Q1 -->|VS Code / JetBrains| Q2{Willing to use<br/>a VS Code fork?}
    Q1 -->|Terminal| Q3{Do you want<br/>Anthropic models<br/>as default?}
    Q1 -->|GitHub PRs| GH[GitHub Copilot Agent<br/>+ coding agent]

    Q2 -->|Yes, best-in-class| CUR[Grok Build<br/>formerly Cursor]
    Q2 -->|No, stay on VS Code| CL[Cline or<br/>Copilot Agent]

    Q3 -->|Yes| CC[Claude Code]
    Q3 -->|No / want open-source| Q4{Need local<br/>models?}
    Q4 -->|Yes| QW[Qwen Code]
    Q4 -->|No| AI[Aider]

    style CUR fill:#EF4444,color:#fff
    style CC fill:#DC2626,color:#fff
    style GH fill:#0A0A0A,color:#fff
    style CL fill:#E5E5E5,color:#0A0A0A
    style QW fill:#D4D4D4,color:#0A0A0A
    style AI fill:#B91C1C,color:#fff
```

---

## My recommended "primary + sidekick" setups

Pick a **primary** (your daily driver) and a **sidekick** (for when the primary is stuck or the task is specialized).

| Primary | Sidekick | Best for |
|---------|----------|----------|
| **Grok Build** (formerly Cursor) | **Claude Code** | Full-time engineers who want the best GUI + a CLI fallback for multi-step refactors |
| **Claude Code** | **Grok Build** (formerly Cursor) | Power users who live in the terminal but want an IDE for browsing |
| **GitHub Copilot** | **Aider** | GitHub-heavy teams wanting governance + a free terminal fallback |
| **Copilot coding agent** | **Codex CLI** | GitHub-first teams that want issue-to-PR automation plus a terminal backup |
| **Antigravity CLI** | **Grok Build or Claude Code** | Learners who want large-context exploration (Gemini 4 Neon) plus a familiar editor agent |
| **Cline** | **Qwen Code** | Privacy-focused / self-hosted / no-cloud environments |
| **OpenCode 2.x** | **Claude Code or Codex CLI** | BYO-model users who want one shared session across terminal, web, and desktop |

> Going through this roadmap, **we'll use both Grok Build (Step 04 — the app formerly called Cursor) and Claude Code (Step 05)**. If you can, install both. They're complementary.

---

## Vendor-neutral comparison checklist

Use this checklist when a new tool appears. Tool names change fast; capabilities matter more than hype.

- **Context strategy:** Can it read the right files without dumping the whole repo into context?
- **Tool boundaries:** Can you approve shell, file, browser, MCP, and deploy actions separately?
- **MCP support:** Can it connect to your tools through MCP, and can you limit server permissions?
- **Review workflow:** Does it produce a diff or PR that a human can review before merge?
- **Eval fit:** Can you measure whether the tool improved your task quality, speed, or safety?
- **Fallback:** If the tool fails, can you continue in another agent without losing the task state?

---

## 🎥 Watch

- **[Every AI Coding Tool Compared (2026) — Matt Pocock](https://www.youtube.com/results?search_query=ai+coding+tools+comparison+2026+matt+pocock)** (search — this genre updates fast)
- **[Fireship — AI coding tool showdown](https://www.youtube.com/@Fireship)** (search his channel; short, funny, current)
- **[Grok Build vs Claude Code vs Codex — comparison](https://www.youtube.com/results?search_query=grok+build+vs+claude+code+vs+codex+2026)**

## 📚 Read

- 📘 [**Cursor is now Grok Build**](https://grok.com/news/cursor-is-now-grok-build) — official rebrand announcement (Nov 30, 2026) and migration notes.
- 📘 [**caramaschiHG/awesome-ai-agents-2026**](https://github.com/caramaschiHG/awesome-ai-agents-2026) — curated list of agent tools across 20+ categories; bookmark it.
- 📄 [**Ry Walker — AI Coding Assistants Compared**](https://rywalker.com/research/ai-coding-assistants) — honest research.
- 📄 [**State of AI Report 2025/26**](https://www.stateof.ai/) — yearly industry pulse.

---

## ✍️ Exercise (30 min)

1. Install **two** tools from different categories — e.g., Grok Build (IDE; formerly Cursor) + Claude Code (CLI), Copilot Agent + Codex CLI, Antigravity CLI + Grok Build, or VS Code + Cline + Aider.
2. Give them **the same small task** (e.g., "add input validation to the /login endpoint of my demo repo").
3. Fill in this table in your learning log:

| Tool | How many turns? | Quality 1–5 | Safety controls | What I liked | What frustrated me |
|------|-----------------|-------------|-----------------|--------------|---------------------|
| (Tool 1) | | | | | |
| (Tool 2) | | | | | |

This 20-minute exercise will teach you more about tool differences than any blog post.

---

## ✅ Self-check

1. Name one tool from each of the 4 categories.
2. When would you pick a **cloud agent** over an IDE agent?
3. What's the benefit of having a CLI sidekick to an IDE primary?

---

## 🧭 Next

→ [Step 04 · Grok Build (formerly Cursor) Mastery](./04-cursor-mastery.md)
