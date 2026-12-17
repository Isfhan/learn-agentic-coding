# Public Agent Capstone

This capstone packages a complete agentic engineering artifact in plain English: a small AI-assisted system that a reviewer can run, inspect, test, and trust.

## Problem statement

Build and publish a minimal public agent that proves you understand the full agentic coding loop: context, tools, evals, security, and human review.

It should be small enough to audit, but complete enough to show production-minded habits.

## What's included

- custom supervised agent stub (`agents/roadmap_agent.py` — deterministic planner, no LLM; see Step 16 for the LLM capstone)
- MCP server with real API integration (`mcp/hn-context-server/server.js`)
- eval suite (`evals/promptfooconfig.yaml`)
- safety model (`security/threat-model.md`)
- persistent project context (`AGENTS.md`, `.cursor/rules/`, `.cursor/skills/`, hooks)

## Architecture

```mermaid
flowchart LR
    user[User] --> agent[Roadmap agent]
    agent --> context[Repo context and rules]
    agent --> mcp[HN MCP server]
    agent --> evals[Promptfoo evals]
    agent --> threat[Threat model]
    mcp --> hn[Hacker News public API]
    evals --> report[Pass/fail report]
```

## Agent flow

- **Context strategy:** The agent reads repo guidance from `AGENTS.md`, selected roadmap files, and task-specific inputs instead of loading the whole repo by default.
- **Tool boundaries:** The sample MCP server is read-only and public-data only. Shell and file edits remain supervised by the human operator.
- **Eval criteria:** The eval suite checks whether explanations include correct industry terms, plain-English meanings, safety controls, and capstone proof.
- **HITL (human-in-the-loop):** A person must approve commits, publishing, destructive shell commands, and any future write-capable MCP tool.

## Capstone goals

1. Demonstrate end-to-end agent loop design.
2. Demonstrate MCP interoperability with a live API.
3. Demonstrate quality gates using evals.
4. Demonstrate security controls (least privilege + blocked dangerous shell patterns).
5. Produce evidence a hiring manager or client can verify: demo, eval results, threat model, and a one-page case study.

## Paid-pilot variant (same pattern, real workflow)

The sample uses Hacker News so it is safe to run publicly. To turn the capstone into paid work or a promotion case, keep the same architecture and swap the domain:

1. **Pick one workflow with a baseline number:** "invoice processing takes 4 minutes per document" or "support triage takes 6 hours/day."
2. **Replace the read-only HN tool with one scoped workflow tool** (inbox triage, document extraction, CRM enrichment, report digest, internal API connector). Keep it read-first, with HITL approval for any write action.
3. **Write 10–20 evals from real examples** and record the pass rate before and after your change ([Step 14](../../steps/14-evals-testing.md)).
4. **Add production guardrails:** least-privilege credentials, audit logs, approval gates, timeout/fallback behavior, and a documented way to disable the agent ([Step 15](../../steps/15-security-safety.md)).
5. **Deliver a handover, not just a demo:** README, runbook, owner training, cost estimate, and the case study below.

**Deliverables clients pay for:**

- Working workflow + connector/server (small, tested, documented)
- Eval report: pass rate, failure cases, and regression command
- Threat model + working guardrails (hooks/approvals/audit logging)
- Handover runbook: who owns it, how to run it, how to roll back/disable it
- One-page case study + 60–90 second demo video

## 📄 Case study template (portfolio + client)

```markdown
# [Workflow] automation for [team/company]

**Problem:** One sentence on the manual workflow and who feels the pain.
**Baseline:** Volume, time per task, error rate, or cost before the change.
**What I built:** Agent + tools/MCP server + human approval step (keep it concrete).
**Proof:** Eval pass rate (N cases), hours saved/week, error-rate change, demo link.
**Security & guardrails:** Least-privilege access, HITL checkpoints, audit log, rollback/disable path.
**Result & next step:** Measured outcome + the next workflow worth automating.
```

## ✅ Review rubric (would a hiring manager or client pay for this?)

- [ ] Problem, user, and measurable outcome are obvious from the README.
- [ ] A reviewer can run the demo from a clean checkout by following the README.
- [ ] Eval suite exists (10+ cases), runs on two models, and results are recorded.
- [ ] Threat model names assets, trust boundaries, threats, and controls.
- [ ] HITL approval is required for destructive, irreversible, or external write actions.
- [ ] Secrets are loaded from env vars; no tokens in tracked files.
- [ ] Trade-offs are explained: model choice, context strategy, cost, failure modes.
- [ ] Case study shows baseline → build → proof → result.

## 📨 Three-line pitch (recruiter or client)

> Hi [name] — I build [workflow] agents with evals and security guardrails. I recently shipped [case study link] that [measurable result, e.g., cut invoice processing from 4 min to 45 sec]. If [company/team] is dealing with [specific bottleneck], I'd be happy to walk through a one-workflow pilot in 15 minutes.

## Runbook

### 1) Run custom agent

```bash
python agents/roadmap_agent.py --task "Summarize roadmap" --max-steps 4
```

### 2) Check deterministic code gates

```bash
python -m py_compile agents/roadmap_agent.py scripts/check_docs.py
node --check mcp/hn-context-server/server.js
python scripts/check_docs.py
```

### 3) Run MCP server

```bash
node mcp/hn-context-server/server.js
```

The server is read-only, uses the public Hacker News API, and times out failed network calls instead of hanging forever.

### 4) Execute evals

```bash
promptfoo eval -c evals/promptfooconfig.yaml
```

If provider API keys are unavailable, record that eval execution was skipped and include the reason in your evidence section.

## Test plan

- [ ] Agent report file is generated.
- [ ] MCP server responds to `tools/list` and `tools/call` (stateless per MCP `2026-07-28`; no `initialize` handshake).
- [ ] `python scripts/check_docs.py` passes.
- [ ] `python -m py_compile agents/roadmap_agent.py scripts/check_docs.py` passes.
- [ ] `node --check mcp/hn-context-server/server.js` passes.
- [ ] Eval suite runs with 10+ tests and reports pass/fail.
- [ ] Threat model reviewed and controls mapped to implementation.
- [ ] Human approval is required before publishing, committing, or enabling write-capable tools.

## Deliverable checklist

- [x] README with usage + test plan
- [x] Evals config
- [x] MCP server
- [x] Security/threat model
- [x] Learning log
- [ ] Evidence section with command output summaries or screenshots
- [ ] One-page case study (paid-pilot variant template above)
- [ ] Short reflection: what worked, what failed, and what you would improve next

## Evidence template

Paste short summaries, not secrets or huge logs.

```text
Docs check: passed
Python compile: passed
Node syntax check: passed
MCP tools/list + tools/call (stateless 2026-07-28): passed
Promptfoo evals: passed/failed/skipped because ...
Threat model review: completed by ...
```

## Security proof

- Secrets are not stored in tracked files.
- MCP server uses least privilege: public read-only API access only.
- Destructive actions require HITL approval.
- The threat model documents assets, trust boundaries, threats, controls, and abuse cases.
- CI uses least-privilege permissions and skips provider-backed evals when secrets are unavailable.

## What to improve next

After the capstone works, choose one small improvement:

- Add a contract test for the MCP tool response shape.
- Add trace logging for every agent step.
- Add a second read-only MCP tool.
- Add a scheduled eval run.
- Translate one step into your native language.

## Share template (X / Twitter)

Use the draft in `capstone/public-agent/x-post-draft.md`.
