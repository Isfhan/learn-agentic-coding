# Agentic Coding Glossary

Use this glossary when a lesson uses a new AI or software term. The roadmap keeps the real industry vocabulary, then explains it in plain English.

## Core AI Terms

- **LLM (large language model):** The AI model that predicts and writes text, code, and structured output.
- **Token:** A small chunk of text. AI models count input and output in tokens, not words or lines.
- **Context window:** Everything the model can see right now: your prompt, files, rules, tool results, and conversation history.
- **Prompt:** The instruction or question you give to the AI.
- **System prompt:** Hidden or tool-provided instructions that shape how the AI behaves.
- **Hallucination:** A confident answer that is wrong or invented.
- **Reasoning model:** A model tuned for harder multi-step thinking, debugging, and planning.
- **Instruct model:** A model tuned to follow direct instructions.

## Agent Terms

- **Agent:** An LLM plus tools plus a loop. It reads context, chooses a tool, observes the result, and keeps going until done.
- **Tool calling:** The model asks to run an external action, such as reading a file, searching the web, or calling an API.
- **Rule:** Persistent, always-on instructions for an agent in a project or for a user.
- **Skill:** A reusable, version-controlled package of instructions (usually a folder with `SKILL.md` plus optional scripts) that an agent loads on demand.
- **Hook:** A script or prompt-based check that runs before or after agent events (for example, formatting after every edit or blocking dangerous shell commands).
- **Subagent:** A smaller agent started by a parent agent for a focused task, such as code review or repo exploration.
- **Code Mode:** A pattern where the model writes one short program that calls several tools in a sandbox and returns only the distilled result, instead of one raw tool result per turn.
- **HITL (human-in-the-loop):** A person must approve risky actions before the agent continues.
- **Orchestration:** Coordinating several tools or agents so each one handles a clear part of the work.
- **Loop engineering:** Designing the cycles (repeated rounds) an agent runs in — and the stop rules (limits on iterations, cost, or time) that keep those cycles from running forever.
- **Loopcraft:** Another word for loop engineering, popularized by swyx: the craft of stacking loops (e.g., agent loop → verification loop → event loop) so each outer loop improves the inner one.
- **Verification loop:** A checker (tests, or an LLM-as-judge) scores the agent's output against a rubric; failures go back to the agent with feedback for a retry.
- **Event-driven loop:** The agent starts when an event fires (webhook, GitHub issue, cron timer) instead of when a human types a prompt.
- **Hill-climbing loop:** An analysis agent reads traces (run records) from many runs and improves the prompt, tool, or grader config — the agent improves itself over time.
- **Graph engineering:** Drawing an agent workflow as a graph (diagram) of nodes and edges so the builder controls the paths the agent can take.
- **Node:** One unit of work in a graph: fixed code, a single LLM call, or a whole agent with its own internal loop.
- **Edge:** A connection in a graph that says "what happens next" — fixed, or conditional (a router decides at runtime).
- **Harness engineering:** Building the whole shell around the model: context, tools, memory, and permissions.
- **Spec-driven development (SDD):** Writing and versioning a precise specification before code, then having the agent implement and verify against that spec.
- **Cognitive architecture:** The fixed structure of an agent system (the graph, memory, and loops) — the "brain wiring" you design, as opposed to the model inside it.
- **LLM-as-judge:** Using one LLM to grade another LLM's output; a common checker in the verification loop.
- **Compaction:** Squeezing conversation history into a shorter summary so a long agent run fits the context window.
- **FDE (forward deployed engineer):** A software engineer who works at a customer's company for weeks or months, building and deploying the vendor's product inside the customer's systems. Popularized by Palantir; a hot AI role at OpenAI, Anthropic, AWS, and Google.

## Context And Knowledge

- **Context engineering:** Choosing, shaping, and limiting what information the AI sees so it can do the task well.
- **RAG (retrieval-augmented generation):** Fetching relevant documents or data before the AI answers.
- **Embedding:** A numeric representation of text used for similarity search.
- **Vector store:** A database for embeddings, often used to find related documents.
- **Context poisoning:** Wrong or malicious information enters the context and later gets treated as truth.

## Tools And Protocols

- **MCP (Model Context Protocol):** A standard way for AI tools to connect to external tools, data, and prompts.
- **MCP host:** The app you use, such as Grok Build (formerly Cursor), Claude Code, or Copilot.
- **MCP client:** The part of the host that speaks to one MCP server.
- **MCP server:** A separate process that exposes tools, resources, or prompts to an AI host.
- **Stateless MCP (2026-07-28):** The current MCP revision: no `initialize` handshake or session ID; each request carries its protocol version, client info, and capabilities in `_meta`.
- **MCP Apps:** An MCP extension that lets a server render UI (forms, pickers, dashboards) inside a compatible client.
- **Tasks (MCP extension):** An MCP extension for long-running work that returns a task handle the client can track and reconnect to.
- **JSON-RPC:** A simple message format where one program calls a method on another program using JSON.
- **stdio (standard input/output):** A local process talks through text streams instead of a network port.
- **SSE (server-sent events):** A way for a server to push updates to a client over HTTP.

## Quality And Production

- **Eval:** A test for AI behavior. It checks whether an AI output is useful, accurate, or safe enough.
- **Deterministic test:** A normal software test that should return the same pass/fail result every run.
- **CI (continuous integration):** Automatic checks that run before code is merged.
- **Observability:** Logs, traces, and metrics that help you understand what happened in a running system.
- **Trace:** A step-by-step record of a request or agent run.
- **Rollback:** Returning to a previous safe version after a bad change.
- **Least privilege:** Give a tool only the permissions it needs, and no more.

## Common Buzzwords

- **Agentic coding:** Building software by giving goals to an AI agent that can inspect, edit, run, and iterate while you supervise.
- **Vibes:** A subjective feeling. In this roadmap, “evals beat vibes” means tests beat guessing.
- **Production-grade:** Ready for real users because it has tests, security controls, monitoring, rollback plans, and human review where needed.
- **Cloud agent:** An AI agent that works in a remote environment and usually returns a pull request.
- **Greenfield:** A new project with little or no existing code.
- **Brownfield:** An existing project with real users, history, constraints, and old decisions.
