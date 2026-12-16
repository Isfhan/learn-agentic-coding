# Threat Model for Agentic Coding Setup

## Scope

- Local coding agent with shell/file tools (Grok Build, Claude Code, Codex, OpenCode, etc.)
- MCP servers (local stdio and remote HTTP) plus the MCP Apps/Tasks extensions
- Skills, plugins, hooks, and model-written Code Mode scripts
- Git workflow and repository artifacts

## Assets

- Source code integrity
- Secrets/tokens
- Build/release pipeline trust
- Developer workstation state

## Trust boundaries

1. User intent -> agent execution
2. Agent -> shell commands
3. Agent -> MCP server -> external APIs
4. Repository -> CI/CD

## Top threats and controls

| Threat | Risk | Control |
|---|---|---|
| Secret leakage into git | High | `.env` ignore rules, redaction checks, least-privilege tokens |
| Destructive shell command | High | `beforeShellExecution` deny hook + HITL approval |
| Prompt injection via docs/web/tool output | High | trusted-source policy, explicit tool constraints, treat tool output as untrusted |
| Over-permissioned MCP server | High | expose minimal tool surface, read-only default, audit community servers (Dec 2026: 100+ flaws found across widely used MCP servers) |
| Malicious skill/plugin or MCP supply-chain package | High | pin versions, read source, prefer official/verified publishers, review before install |
| Code Mode script fans out a bad action | Medium | keep per-tool approvals, timeouts/call budgets, review generated scripts |
| Hallucinated file/tool action | Medium | require verify step + eval checks + guarded commands |
| Supply chain risk in dependencies | Medium | pin dependencies, use trusted registries |

## Abuse cases

1. Agent is tricked into `git push --force`.
2. Agent reads secret file and prints token in output.
3. MCP tool with write access modifies production data accidentally.

## Mitigations checklist

- [x] Hook blocks dangerous shell patterns (`.cursor/hooks/block-dangerous-shell.js`)
- [x] Least privilege principle documented
- [x] Evals added for reliability checks
- [x] Human approval required for irreversible actions
- [x] Threat model reviewed before capstone publish
