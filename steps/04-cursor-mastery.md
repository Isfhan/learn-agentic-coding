# Step 04 · Grok Build (formerly Cursor) Mastery

> **⏱️ Time:** ~3 hours · **Prereq:** Step 03, Grok Build installed (formerly Cursor) · **Best for:** IDE-centric daily work (skim for most role tracks)

We'll go from *"I use Tab + Chat"* to *"I configure agents, rules, skills, hooks, MCP servers, and plugins in Grok Build."*

> **Heads-up (December 2026):** On Nov 30, 2026, SpaceXSI rebranded **Cursor** as **Grok Build**. The desktop app is now the **Grok Build desktop app** (rewritten Agents Window in open beta), and the two CLIs merged into the **Grok Build TUI** (`grok`). Your desktop workflow is unchanged — `.cursor/rules`, `.cursor/skills`, `.cursor/hooks.json`, and `.cursor/mcp.json` are still read. Starting Dec 7, 2026, switch `@Cursor` tags to `@Build` (legacy `agent` CLI/API automations keep working). Docs live at [docs.grok.com/build](https://docs.grok.com/build); old `cursor.com/docs` links redirect.

> **Desktop vs. terminal:** the desktop app keeps the `.cursor/rules/*.mdc` + `AGENTS.md` loader. The Grok Build TUI (`grok`) also reads `AGENTS.md` / `CLAUDE.md` and `.grok/rules/`, and can import Claude Code sessions with `/import-claude`. Put cross-surface rules in `AGENTS.md`; keep `.mdc` rules for desktop-only path rules.

---

## 🎯 What you'll learn

- Every mode Grok Build ships: **Tab**, **Cmd-K**, **Chat**, **Agent**, **Plan**, **Ask**, **Debug**.
- How to use **Rules**, **Skills**, **Hooks**, **Subagents**, **MCP**, and **Marketplace plugins** inside Grok Build.
- Which keyboard shortcuts are worth memorizing.
- How to make Grok Build 2x faster for *your* codebase specifically.

---

## 1. The modes — know the right tool for the job

| Mode | Trigger | Use for |
|------|---------|---------|
| **Tab** | Just type | Autocomplete next line / block |
| **Cmd-K** | ⌘K / Ctrl-K in file | Inline edit / generate a snippet |
| **Chat** | ⌘L | Quick Q&A about a file (no file edits) |
| **Agent** | ⌘I (mode: Agent) | The full agent loop — plans, reads, edits, runs shell |
| **Plan mode** | Mode switcher | Read-only, helps you *design* before touching files |
| **Ask mode** | Mode switcher | Read-only, for code comprehension |
| **Debug mode** | Mode switcher | Systematic bug investigation with runtime evidence |

**Practical rule:**
- Use **Tab** 80% of the time.
- Use **Cmd-K** for surgical inline edits.
- Use **Agent** for anything that spans multiple files.
- Use **Plan** when the task is fuzzy / has trade-offs.

---

## 2. Rules — the secret sauce

Rules are persistent instructions that ride along with every request. Set them once and Grok Build will stop suggesting wrong-framework code forever.

### Where rules live

| Scope | Location | Use for |
|-------|----------|---------|
| **Project** | `.cursor/rules/*.mdc` | Tech stack, code style, testing conventions (version-controlled) |
| **User** | Grok Build Settings → Rules (or `~/.cursor/rules/`) | Personal preferences (e.g., "I prefer tabs, no semicolons") |
| **Team** | Team dashboard | Shared policies |

### Rule types

```yaml
---
description: "Apply when editing React components"
globs: ["**/*.tsx", "**/*.jsx"]
alwaysApply: false
---
- Use function components with hooks (no classes).
- Prefer `useState` + `useReducer` over external state mgmt unless >3 useStates exist.
- Co-locate tests as `Component.test.tsx`.
```

The 4 types:
1. **Always** — in every session
2. **Agent decides** — included when description matches task
3. **Globs** — auto-included for matching files
4. **Manual** — @-mentioned in chat only

### 🔧 Build your first rule file

Create `.cursor/rules/project.mdc`:

```markdown
---
description: "Project-wide rules"
alwaysApply: true
---
# Project: MyApp
- Stack: TypeScript, Node 20, Fastify, Prisma/Postgres, Vitest.
- Every new endpoint lives in `src/routes/` and is registered in `src/app.ts`.
- Errors use `AppError` from `src/errors.ts`, never raw `throw`.
- Tests: Vitest, one test file per source file, `describe`-per-function.
- Do not install new dependencies without asking.
```

**Keep rules under ~500 lines.** More than that and the model starts ignoring half of them.

---

## 3. Skills (in Grok Build) — reusable capabilities

Skills are **packaged expertise** your agent can load on demand. Think of each skill as a mini-guide the model consults when relevant.

Example skills you might ship in a project:
- `create-migration` — how to author a Prisma migration safely
- `write-pr-description` — your team's PR-description template
- `run-release` — the exact steps of your release process

Skills live in `.cursor/skills/<name>/SKILL.md` (and may include scripts/files).

> We'll go deep on Skills in [Step 08 · Skills](./08-skills.md). For now: know they exist and that Grok Build supports them.

---

## 4. Hooks — automate the agent loop

Hooks run before/after agent events. Example uses:

- Run `prettier --write` after every edit → never see bad formatting again.
- Block edits to `package.json` unless explicit approval.
- Inject `git diff` at session start so the agent knows what's changed.

### Example: `.cursor/hooks.json`

```json
{
  "version": 1,
  "hooks": {
    "afterFileEdit": [
      { "command": "pnpm prettier --write \"$CURSOR_EDITED_FILE\"" }
    ],
    "sessionStart": [
      { "command": "git status --porcelain" }
    ]
  }
}
```

We'll build more in [Step 11 · Hooks & Automation](./11-hooks-automation.md).

---

## 5. Subagents — delegate for parallelism & context isolation

Grok Build ships built-in subagents (names may vary slightly by version):
- **explore** — searches and analyzes codebases (read-only, safe)
- **bash** — runs shell command sequences
- **browser** — controls a browser via MCP tools

You invoke them by asking the agent to use them, e.g., *"Use the explore subagent to find every place we call `/api/users` across frontend + backend, then summarize."*

**Async subagents (2026):** Subagents can now run in the background and spawn their own subagents. Use `/multitask` to parallelize large tasks across a fleet of async subagents. The Nov 2026 Grok Build refresh adds **multiplayer steering** (teammates can add context to a running cloud agent thread) and **voice chat** with agents across desktop, web, and iOS.

**Worktrees:** Use `/worktree` for isolated git branches per agent task, or `/best-of-n` to run the same task across multiple models and compare outcomes.

**Why this is huge:** the subagent has its *own* context window. Its messy exploration doesn't pollute your main session.

**Review:** Bugbot reviews pull requests and can push fix commits (note: `.cursor/rules` do not apply to Tab completion or Bugbot PR reviews); on Enterprise plans, **Cursor Blame** extends git blame with AI attribution so you can see which lines came from agents versus humans.

More in [Step 12 · Subagents & Orchestration](./12-subagents-orchestration.md).

---

## 6. MCP in Grok Build — plug in anything

Grok Build supports MCP servers out of the box. Add them at `.cursor/mcp.json` (still the desktop app's path; the TUI also supports `grok mcp add`):

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxx" }
    }
  }
}
```

Now the agent can query your DB and GitHub. We'll cover MCP properly in [Step 09](./09-mcp-introduction.md) and [Step 10](./10-mcp-building-servers.md).

> **Heads-up (December 2026):** MCP `2026-07-28` is still the current spec — stateless (no `initialize` handshake, no session IDs), with an extensions framework (MCP Apps, Tasks) and SDK v2 as the stable line (TS v2.5.0, Dec 2026). Existing `2025-11-25` servers keep working; the next spec release is targeted for late March 2027 (SEP-3398).

---

## 7. Marketplace plugins — install capabilities in one click

Grok Build ships a **Marketplace** at [cursor.com/marketplace](https://cursor.com/marketplace) (old links redirect into the Grok Build docs). Plugins bundle skills, subagents, MCP servers, hooks, and rules into one install.

```text
/add-plugin    # browse and install from the editor
```

Browse plugins from Amplitude, AWS, Figma, Linear, Stripe, and more. When your team's skills + hooks pile up, package them as a plugin.

---

## 8. Keyboard shortcuts worth learning

| Shortcut (Mac / Win) | Action |
|----------------------|--------|
| `⌘ K` / `Ctrl K` | Inline edit in current file |
| `⌘ L` / `Ctrl L` | Open Chat |
| `⌘ I` / `Ctrl I` | Open Agent (or quick toggle) |
| `⌘ .` / `Ctrl .` | Quick fix |
| `⌘ N` / `Ctrl N` | New chat (clean context!) |
| `@` in chat | Reference file / folder / symbol / docs |
| `⌘ ⇧ L` / `Ctrl ⇧ L` | Add selection to chat |

> 🔑 **`@` is the most powerful feature most users underuse.** `@file`, `@folder`, `@docs`, `@web`, `@git`, `@code` — explore them.

---

## 🎥 Watch

- **[Official Grok Build tutorials](https://cursor.com/learn)** — onboarding and short feature updates (formerly Cursor Learn).
- **["Cursor rules, commands, skills, and hooks: a complete guide"](https://theodoroskokosioulis.com/blog/cursor-rules-commands-skills-hooks-guide/)** — one of the best deep dives; paths carry over to Grok Build.
- **["Cursor: coding agents tutorial (2026)" — leerob](https://www.youtube.com/watch?v=kF2WQgk1LtY)** — end-to-end agent walkthrough.
- **YouTube search:** [`"Grok Build tutorial 2026"`](https://www.youtube.com/results?search_query=grok+build+tutorial+2026) · [`"Cursor AI tutorial 2026"`](https://www.youtube.com/results?search_query=cursor+ai+tutorial+2026) — this space refreshes monthly, prefer recent vids.

## 📚 Read

- 📘 [**docs.grok.com/build**](https://docs.grok.com/build) — official docs (old [cursor.com/docs](https://cursor.com/docs) links redirect). Actually good.
- 📘 [**Grok Build docs — hooks**](https://cursor.com/docs/hooks) · [third-party hooks](https://cursor.com/docs/agent/third-party-hooks) — old Cursor URLs redirect into Grok Build docs.
- 📘 [**Grok Build docs — subagents**](https://cursor.com/docs/subagents) — old Cursor URL redirects into Grok Build docs.
- 📘 [**PatrickJS/awesome-cursorrules**](https://github.com/PatrickJS/awesome-cursorrules) — community rule examples. Steal liberally.

---

## ✍️ Exercise (1 hour)

Pick a project you own (or fork any OSS repo).

1. Create `.cursor/rules/project.mdc` describing the stack, conventions, and "don'ts."
2. Create `.cursor/rules/tests.mdc` with `globs: ["**/*.test.ts"]` and test-writing rules.
3. Add a `hooks.json` that runs your formatter after edits.
4. Open the Agent and ask: *"Add a new endpoint `GET /health` that returns `{ok: true, uptime: seconds}`. Follow project conventions."*
5. Notice: did the agent follow the rules without being told?
6. Screenshot the diff. Push to GitHub. Tweet it. That's portfolio content.

---

## ✅ Self-check

1. What's the difference between a rule, a skill, and a hook in Grok Build?
2. When would you use **Plan mode** vs **Agent mode**?
3. How do you add an MCP server to Grok Build?

---

## 🧭 Next

→ [Step 05 · Claude Code Mastery](./05-claude-code-mastery.md)
