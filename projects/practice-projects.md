# 🛠 Practice Projects — build your portfolio

> Reading won't make you a pro. Shipping will. Pick 3–5 of these. Put each in its own repo. Tweet each one.
>
> Want to earn from your work? The **client-ready projects** section below lists real workflows businesses pay for, with buyers, deliverables, proof metrics, and a paid-pilot playbook.

---

## 🥉 Bronze — beginner (finish in an afternoon each)

### B1 · "Commit-coach" slash command
Build a Claude Code / Grok Build (formerly Cursor) slash command `/commit` that:
- Reads `git diff --staged`.
- Writes a conventional-commit message that matches your team's style.
- Copies it to clipboard (use `pbcopy` / `clip.exe`).

**You'll learn:** custom commands, reading git state.

### B2 · Your first AGENTS.md
In one of your real repos, write a high-quality `AGENTS.md`. Commit it. See if the agent follows it without prompting.

**You'll learn:** what rules actually move the needle. Skill: Step 07.

### B3 · Personal "daily" skill
A skill `/daily` that:
- Reads today's calendar-events file or notes.
- Outputs a 5-bullet plan for the day.

**You'll learn:** skill authoring, progressive disclosure.

### B4 · Hook-harden a project
Take any project. Add 3 hooks: format-after-edit, block-dangerous-shell, log-audit. PR it to your own repo with a clear README.

**You'll learn:** hook patterns.

### B5 · Eval 10 of your own prompts
Pick 3 prompts you use weekly. Write 10 promptfoo evals. Run against 2 models. Publish results as a blog post or README.

**You'll learn:** evals mindset. Skill: Step 14.

### B6 · Spec-Driven mini feature (Spec Kit or OpenSpec)
Pick any tiny feature (e.g. a `/commit` slash command or a Markdown link checker) and run the full **Spec-Driven Development** loop. **Pick one path**:

**Path A — [GitHub Spec Kit](https://github.com/github/spec-kit) (greenfield, new project)**
- `uvx --from git+https://github.com/github/spec-kit.git specify init <name>`
- `/speckit.constitution` — 3 binding rules.
- `/speckit.specify` — high-level spec (what and why).
- `/speckit.clarify` — answer the agent's questions.
- `/speckit.plan` + `/speckit.tasks` — review before coding.
- `/speckit.implement` — let the agent build it.
- Commit `spec.md`, `plan.md`, and `tasks.md` **alongside** the code.

**Path B — [OpenSpec](https://github.com/Fission-AI/OpenSpec) (brownfield, existing repo)**
- `npm install -g @fission-ai/openspec@latest && openspec init` in an existing repo (OpenSpec 2.x installs skills in `.agents/skills/`; use `--scope project` to commit them).
- `/openspec-propose <change-name>` (Codex: `$openspec-propose`) — generate proposal + spec delta + design + tasks.
- Review and edit `openspec/changes/<name>/` before implementing.
- `/openspec-apply-change` — let the agent implement.
- `/openspec-verify-change` — check code against the spec delta (if enabled in your profile).
- `/openspec-archive-change` — merge the delta into `openspec/specs/`.

Either path: map each acceptance criterion to 1 eval (Step 14).

**You'll learn:** how specs become the source of truth, reduce hallucinations, and make PRs reviewable. Skill: Step 13.5.

---

## 🥈 Silver — intermediate (1–2 days each)

### S1 · Ship an MCP server — **⭐ crowd favorite**
Build a real MCP server that exposes something *you* use daily:
- Your Obsidian vault
- A personal timer
- Your company's internal API (if safe)
- A CSV/SQLite "mini-DB"

**Requirements:**
- TypeScript or Python.
- ≥ 3 tools.
- Tested with the MCP Inspector.
- Clean README + demo GIF.
- Publishable via `npx` / `uvx`.

**You'll learn:** the most shareable thing in this roadmap. This gets upvotes on Twitter.

### S2 · Self-built mini-agent
Finish the Step 16 capstone. Extend with:
- Conversation save/load.
- `AGENTS.md` loader.
- MCP client (so your agent can use any MCP server).

**You'll learn:** agents stop being magic.

### S3 · Multi-agent swarm for a real task
Pick something embarrassingly parallel (work that splits into independent pieces, like scanning 50 files for dead code or auditing 20 repos for stale deps). Build a driver script that fans out subagent calls.

**You'll learn:** orchestration mechanics.

### S4 · Code-review bot plugin
Bundle a skill (`review-pr`) + a slash-command (`/review`) + a hook (auto-run on PR-branch) into a plugin. Publish to GitHub with installation instructions.

**You'll learn:** plugin architecture.

### S5 · Local-only coding assistant
Set up Ollama + a coding model + Aider (or Cline) running fully offline. Benchmark: what tasks it can do well, what it can't.

**You'll learn:** local-LLM realities; privacy tradeoffs.

### S6 · Eval harness for YOUR agent
A promptfoo project + GitHub Action that runs on any PR touching your rules/skills/hooks. Post a badge to your repo README.

**You'll learn:** making evals part of CI. This is what pros do.

---

## 🥇 Gold — ambitious (weekend–week projects that go viral)

### G1 · "Agent OS for my laptop"
Combine:
- A personal `AGENTS.md` across all your projects.
- 5 custom skills (commit, review, release, triage, daily).
- 3 hooks (format, block-destructive, audit-log).
- 3 MCP servers (notes, calendar, internal-API).
- 1 top-level CLI that wraps Claude Code or a custom agent.

Document the whole setup as a blog post: *"How I turned my Mac into an AI-native dev environment."*

**The viral angle:** people love "setup" posts. This is shareable for years.

### G2 · Open-source "portable agent config"
A git repo called `dotagents` (like `dotfiles`) with everyone's rules + skills + hooks, installable via one command. Make it so community members can fork and remix.

**The viral angle:** create a *convention*. If it catches, you become the author of it.

### G3 · Best-of-N agent runner
A CLI that spawns N agents in parallel on the same task (using different models or temps), then a judge agent picks the best answer. Publish to npm/PyPI.

**Reference:** a similar technique powers Devin-like systems.

### G4 · MCP server for a niche domain
Examples that have worked for others:
- Accounting → QuickBooks MCP
- Music → Spotify playlist curator MCP
- Home → Home Assistant MCP
- 3D printing → OctoPrint MCP
- Tabletop → D&D rules MCP

If your domain doesn't have one, *you* make it. Instant niche audience.

### G5 · Agent-first SaaS idea
Build an agent-centric micro-SaaS:
- A Slack bot that reviews PRs via MCP → GitHub.
- A terminal tool that writes release notes across N repos.
- A "meeting → tickets" pipeline.

Dogfood it for 2 weeks. Open-source the non-secret parts.

### G6 · Teach: publish an agentic-coding course / playlist
Take 5 steps of this roadmap and make 5 YouTube videos (5–10 min each) in your own voice. Link back here. Build an audience.

**Viral angle:** educators get hired. Full stop.

---

## 💵 Client-ready projects (real workflows people pay for)

These projects solve a measurable business problem. Build one as a portfolio piece, pitch it as a **paid pilot** to a small business or agency, or ship it inside your current employer. Each has a buyer, a deliverable, and a number that proves it worked.

| Project | Who pays | What you deliver | Proof metric | Pricing shape |
|---|---|---|---|---|
| **Inbox triage + reply drafts** | SMBs, sales teams, agencies drowning in shared inboxes | Email/helpdesk connector + classification rules + draft replies + human-approval queue + audit log | Hours saved/week; response time; % drafts approved unchanged | Fixed-fee pilot, then monthly support |
| **Document extraction → spreadsheet/ERP** | Accounting, logistics, clinics, legal ops | Invoice/PO/form parser + validation checks + human-review queue + export to Sheets/ERP | Docs processed/hour; error rate vs. manual baseline | Per-workflow pilot + maintenance |
| **Lead qualification + CRM enrichment** | B2B sales teams, lead-gen agencies | Form/email intake + enrichment + scoring rubric + CRM update + weekly report | Qualified leads/week; speed-to-first-touch; meeting-booking lift | Setup fee + monthly retainer |
| **Support knowledge agent (RAG over docs/tickets)** | SaaS support teams, local service businesses | Chunk/embed/retrieve pipeline + eval set + cited answers + escalation to a human | Deflection rate; accuracy on eval set; handle time | Pilot + usage/support plan |
| **Internal API → MCP connector** | Companies whose tools agents can't reach | Read-first MCP server with auth, tool schemas, audit logs, tests, and README | Tasks automated; adoption; time saved per task | Fixed-price connector + change requests |
| **Reporting / ops digest agent** | Agencies, finance/ops teams | Scheduled data pull + summary/digest + Slack/email delivery + approval step | Report prep time saved; data freshness; fewer missed items | Setup fee + monthly retainer |
| **Agent reliability audit** | Teams already running agents in production | Eval suite + threat model + guardrail hooks + incident runbook + fix list | Eval pass rate before/after; regressions caught; unsafe actions blocked | One-off audit + quarterly retainer |

### Turn any project into a paid pilot (one workflow, two weeks)

1. **Pick one painful, repeatable workflow.** Use a number: "3 hours/day copying invoices" or "support replies take 6 hours/day." Avoid broad "AI transformation" pitches.
2. **Interview 3 people who do the work today.** Map the current steps, tools, exception cases, and who approves risky actions.
3. **Scope a 1–2 week fixed-fee pilot.** One workflow, one success metric, one human approval gate, and a manual fallback if the agent fails.
4. **Write a short one-page agreement.** Include scope, data handling, access needed, success metric, fee, timeline, and what happens after the pilot. Get approval before touching real data or systems. (Use a contract/legal review for real clients; this is not legal advice.)
5. **Build the proof in from day one.** Record the baseline, write 10–20 eval cases ([Step 14](../steps/14-evals-testing.md)), log tool calls, and add a threat model ([Step 15](../steps/15-security-safety.md)).
6. **Deliver a handover, not a demo.** README, runbook, owner training, cost estimate, and how to disable the automation.
7. **Convert the pilot.** Offer a second workflow or a monthly maintenance/support retainer for monitoring, eval updates, and prompt/model changes.

### How to price without guessing

- **Price by outcome, not hours.** If a workflow saves 10 hours/week for a team that bills $30/hour, that's ~$15K/year of capacity — a $2K–$5K pilot is often an easy business case. Adjust for your market and the client's size.
- **Charge for the build and the risk.** You are delivering evals, security controls, and a fallback plan, not just a prompt.
- **Use milestones.** For example: 50% to start, 50% on handover; or a fixed fee per delivered workflow.
- **Do not quote before discovery.** Data access, legacy tools, and exception handling are where estimates double.
- **Retainer after launch.** Model/prompt updates, eval monitoring, and small workflow changes are ongoing work.

### Where to find first paid clients

- **Your current employer or team.** The easiest first deployment: automate one internal workflow, measure the result, and use it as a case study or promotion evidence.
- **Small businesses you already know.** Clinics, law firms, real-estate offices, agencies, ecommerce ops, local service businesses. Start with the workflow above that has a clear bottleneck.
- **Communities and local networks.** Chamber/industry groups, Slack/Discord communities, alumni groups, and LinkedIn/X posts about a specific result you shipped.
- **Open-source and agencies.** Maintainers may pay for integrations or hosting; agencies may subcontract narrow automation builds.
- **Lead with proof, not "AI".** Share a 60-second demo of one workflow with before/after numbers, then ask for one narrow task to automate.

> ⚠️ **Reality check:** sales and trust take longer than building. First income usually comes from people who already trust you (employer, client, network) and from a narrowly scoped workflow — not from a generic "AI agent" listing.

---

## 📣 How to share (get that GitHub star / Twitter follow)

When you publish, include:

1. **A 30-second demo GIF** at the top of the README (use `asciinema`, `ttygif`, or just screen-record). *Most important item.*
2. **One-line elevator pitch** in the repo description.
3. **"Why it exists" paragraph** at the top of the README.
4. **Install in one command** (`npx mything` or `uvx mything`).
5. **Screenshots** in the README of the tool in action.
6. **A tweet** announcing it with: problem → video → link → ask for feedback.
7. **Cross-post** to r/LocalLLaMA (if local), r/ClaudeAI (if Claude-adjacent), r/cursor (the Grok Build community, formerly Cursor), dev.to.
8. **A one-page case study** — problem, baseline, what you built, proof (evals/metrics), security guardrails, result, next step. Use the [capstone case-study template](../capstone/public-agent/README.md).

---

## 🎯 Ship 3 of these, and you have:

- A GitHub profile that stands out.
- Proof of agentic-coding skill for any job.
- Twitter/X content that builds your audience.
- Deep understanding that reading alone can't give.

[Commit.](https://github.com/new)

---

[⬅ Back to README](../README.md) · [Roadmap](../ROADMAP.md) · [Resources](../resources/)
