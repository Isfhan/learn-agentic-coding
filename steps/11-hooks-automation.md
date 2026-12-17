# Step 11 · Hooks & Automation

> **⏱️ Time:** ~2 hours · **Prereq:** Step 10 · **Best for:** Automation, AgentOps (core); FDE, ML (optional)

Hooks are tiny scripts (or prompt-based checks) that run around the agent's actions. They're how you turn "the agent mostly follows my rules" into "the agent *cannot* violate my rules."

---

## 🎯 What you'll learn

- What hooks are and which events you can hook into.
- The two flavors: **command** hooks vs. **prompt** hooks.
- Five battle-tested hook recipes to copy-paste.
- When hooks beat rules.

---

## 1. The big picture

An agent session is a timeline. Hooks run at specific points:

```
sessionStart ──► preToolUse ──► [tool runs] ──► postToolUse ──► ... ──► sessionEnd
                    │                                 │
                    ▼                                 ▼
               "validate!"                       "format! lint!"
```

Every agentic tool (Grok Build — formerly Cursor — Claude Code, Google Antigravity) fires a similar set of events. Names and schemas differ slightly — always check your tool's docs.

### Common hook events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `sessionStart` | Session begins | Inject status, set up env |
| `sessionEnd` | Session ends | Summary email, cleanup |
| `preToolUse` | Before any tool | Validate, block unsafe calls |
| `postToolUse` | After any tool | Log, format |
| `beforeShellExecution` | Before shell tool | Block `rm -rf /`, `force-push` |
| `afterFileEdit` | After an edit | `prettier`, update index |
| `beforeMCPExecution` | Before MCP call | Scan args for secrets |
| `subagentStart` / `subagentStop` | Sub-agent boundaries | Attribute cost, swap rules |

Grok Build desktop hook configs (formerly Cursor) require `"version": 1` at the top level. Claude Code and Antigravity define their hooks inside their settings/hooks JSON without a version field. The Grok Build TUI uses `.grok/hooks/*.json` with PascalCase events and still reads `.cursor/hooks.json`.

> **Production note:** hooks are how the **event-driven loop** works — an agent that starts on webhooks and schedules instead of a human typing a prompt. See [Step 19](./19-agent-engineering.md).

---

## 2. Two flavors: command vs. prompt

### a) Command hooks — deterministic

A shell command. Grok Build desktop passes hook context as **JSON on stdin**; the script reads it, then exits 0 (allow) or 2 (block). Other non-zero exit codes fail open by default unless the hook sets `failClosed: true`. Useful env vars include `$CURSOR_PROJECT_DIR` (still the variable name in Grok Build) and `$CLAUDE_PROJECT_DIR` (Claude Code); the edited file path arrives in the JSON payload.

```json
{
  "version": 1,
  "hooks": {
    "afterFileEdit": [
      { "command": "pnpm prettier --write \"$(jq -r .file_path)\"" }
    ]
  }
}
```

Fast, deterministic, zero extra LLM cost. **Prefer these when the rule is mechanical.**

### b) Prompt hooks — LLM-evaluated

Instead of a shell command, you write a prompt. A small model evaluates it and returns allow/block.

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      {
        "type": "prompt",
        "prompt": "Is this command safe to run in our repo? Block: rm -rf, force push to main, DROP TABLE without WHERE, secrets being echoed. Allow otherwise."
      }
    ]
  }
}
```

Slower + costs tokens, but **great for nuanced policies** no regex can catch.

---

## 3. Five must-have hook recipes

### Recipe 1: Format after every edit (command)

```json
"afterFileEdit": [
  { "command": "pnpm prettier --write \"$(jq -r .file_path)\" 2>/dev/null || true" }
]
```

You will never see badly formatted agent output again.

### Recipe 2: Block dangerous shells (prompt)

```json
"beforeShellExecution": [
  {
    "prompt": "Reject this command if it: (1) uses `rm -rf` or deletes without backup, (2) force-pushes, (3) drops/truncates a DB in production, (4) uses `curl | sh`, (5) writes outside the repo. Otherwise allow."
  }
]
```

### Recipe 3: Inject git status at session start (command)

```json
"sessionStart": [
  { "command": "bash -c 'git status --porcelain && git log -3 --oneline'" }
]
```

The agent sees what's changed and what you've been working on. Saves 3 clarifying questions.

### Recipe 4: Auto-run typecheck after bulk edits (command)

```json
"postToolUse": [
  {
    "matcher": "Write",
    "command": "pnpm typecheck --pretty false 2>&1 | head -50"
  }
]
```

The agent sees type errors immediately — self-corrects without you asking.

### Recipe 5: Block dangerous shells (command)

Use a script that reads stdin JSON and blocks known-dangerous patterns. This repo ships an example at `.cursor/hooks/block-dangerous-shell.js` (Node.js, cross-platform).

```json
"beforeShellExecution": [
  {
    "command": ".cursor/hooks/block-dangerous-shell.js",
    "failClosed": true
  }
]
```

Catches accidental secret leakage to third-party MCP servers.

---

## 4. Hook config locations

| Tool | Project | User |
|------|---------|------|
| Grok Build (formerly Cursor) | `.cursor/hooks.json` | `~/.cursor/hooks.json` |
| Claude Code | `.claude/settings.json` | `~/.claude/settings.json` |
| Antigravity | `.agents/hooks.json` | `~/.gemini/config/hooks.json` |

Project-level beats user-level. Commit project hooks to git.

---

## 5. Hooks vs. Rules — when each wins

| Scenario | Better solution |
|----------|-----------------|
| "Always use tabs" | **Rule** (informs behavior) + **Hook** that runs `prettier` (enforces) |
| "Never run `git push --force`" | **Hook** (a rule can be ignored; a hook *blocks*) |
| "Prefer named exports" | **Rule** — a hook that rejects default exports would be too rigid |
| "Never log passwords" | **Hook** that greps edited files for `password\s*:`  |

**Rule of thumb:** Rules inform. Hooks enforce.

---

## 6. Debugging hooks

When a hook misbehaves, you need visibility. Tips:

- Log to a file: `"command": "bash -c 'tee -a ~/hooks.log | jq -r .file_path | xargs -I{} prettier --write \"{}\"'"`.
- Start with `exit 0` — confirm the hook *fires* before adding real logic.
- Keep hook commands fast (<500ms). Slow hooks make the agent feel broken.
- For prompt hooks, err on the side of allowing — false blocks are worse than false allows during development.

> 💵 **What people pay for:** guardrails for unattended agents — format/lint/typecheck hooks, secret-scanning hooks, blocked destructive commands, and audit logs — plus event-driven workflows that start on a schedule or webhook. A tested hook suite is a concrete add-on to an automation pilot or retainer; deliver it with a documented kill switch and evidence that dangerous commands were blocked.

---

## 🎥 Watch

- **[Grok Build Docs: Hooks (official)](https://cursor.com/docs/hooks)** — canonical reference (formerly Cursor docs; redirects into Grok Build docs).
- **[Claude Code hooks walkthrough](https://www.youtube.com/results?search_query=claude+code+hooks+tutorial)** — search recent.
- **["Cursor rules, commands, skills, hooks: complete guide"](https://theodoroskokosioulis.com/blog/cursor-rules-commands-skills-hooks-guide/)**

## 📚 Read

- 📘 [**Grok Build Docs — Hooks**](https://cursor.com/docs/hooks) (formerly Cursor)
- 📘 [**Grok Build Docs — Third-party hooks**](https://cursor.com/docs/agent/third-party-hooks)
- 📘 [**Claude Code docs — Hooks**](https://code.claude.com/docs/en/hooks)

---

## ✍️ Exercise (45 min)

In one of your projects:

1. Create `.cursor/hooks.json` (or Claude Code's `.claude/settings.json`) with:
   - A **`sessionStart`** command that prints `git status`.
   - An **`afterFileEdit`** command that runs your formatter.
   - A **`beforeShellExecution`** prompt that blocks dangerous commands.
2. Deliberately try to get the agent to run `rm -rf .` or `git push --force main`. Does your hook catch it?
3. Log: Which hook surprised you most by firing? Which one did you need to refine?

---

## ✅ Self-check

1. When would you use a prompt-based hook vs. a command-based hook?
2. What's the difference between `preToolUse` and `beforeShellExecution`?
3. Should "format on save" be a rule or a hook? Why?

---

## 🧭 Next

→ [Step 12 · Subagents & Orchestration](./12-subagents-orchestration.md)
