# Step 01 · Foundations of LLMs

> **⏱️ Time:** ~2 hours · **Prereq:** Step 00 · **Best for:** every track

You don't need a PhD. But you need *intuition* for how LLMs think, because **every weird agent behavior ultimately traces back to these fundamentals.**

---

## 🎯 What you'll learn

- What a **token** is and why it costs you money.
- What a **context window** is and why "just make it bigger" isn't the answer.
- What **temperature, top-p, and sampling** are — and when they matter for coding.
- Why LLMs **hallucinate**, and how that manifests in agents.
- The difference between a **base model**, **instruct model**, and **reasoning model**.

---

## 1. Tokens: the atomic unit of LLMs

LLMs don't see characters or words. They see **tokens** — chunks of ~¾ of an English word.

- `"hello"` → 1 token
- `"unbelievable"` → 3 tokens (`un`, `believe`, `able`)
- `"fn calculate_total(items: &Vec<Item>) -> u64"` → ~15 tokens

### Why it matters

- **You pay per token** (input + output).
- **The context window is measured in tokens**, not lines.
- **Code is token-dense** — JSON, minified code, and stack traces eat context fast.

### 🔧 Try it now

1. Go to [tiktokenizer.vercel.app](https://tiktokenizer.vercel.app/) or [platform.openai.com/tokenizer](https://platform.openai.com/tokenizer).
2. Paste a random file from your project.
3. See how many tokens it is. Surprised?

---

## 2. The context window

The **context window** is the LLM's short-term memory. Everything the model sees for the next response goes in here:

```
┌────────────────────────────────────┐
│  SYSTEM PROMPT    ~2-10k tokens    │  ← set by the tool (Grok Build, Claude)
├────────────────────────────────────┤
│  RULES / AGENTS.md   ~1-5k tokens  │  ← your project's persistent rules
├────────────────────────────────────┤
│  FILES READ BY AGENT  0-100k       │  ← read_file tool results
├────────────────────────────────────┤
│  CONVERSATION HISTORY  0-?         │  ← your prompts + its answers so far
├────────────────────────────────────┤
│  TOOL RESULTS  0-?                 │  ← shell output, test output, etc.
├────────────────────────────────────┤
│  CURRENT USER MESSAGE              │
└────────────────────────────────────┘
                 ↓
           LLM RESPONDS
```

Examples of common limits in December 2026. Check current vendor docs before treating these as exact:

| Model family | Example models | Context window |
|--------------|----------------|----------------|
| OpenAI GPT-6.3 / GPT-6.2 | `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-luna` | ~1.05M API (Codex may cap defaults at 272K–500K) |
| Anthropic Claude | `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5` | 1M (all current tiers; 128K max output) |
| Google Gemini | `gemini-4-neon`, `gemini-4-carbon`, `gemini-4-hydrogen` | ~1M (1,048,576; 65K max output) |
| xAI Grok | `grok-4.7` | 500K (200K+ prompts bill at a higher tier) |
| Meta Muse | `muse-wonder-1.0`, `muse-ember-1.0`, `muse-spark-1.3` | 1M (Wonder · Ember · Spark Open) |
| Open weights (DeepSeek, Qwen, GLM, Kimi, MiniMax) | DeepSeek V4.1 Flash, Qwen4-35B-A3B, GLM-5.3, Kimi K3.1 Pro, MiniMax M4 | ~1M (recent releases) |

> **2026 pricing shape:** budget tiers now cost roughly $0.10/$0.50 per million input/output tokens (GPT-6 Luna, Claude Haiku 5.5, Muse Ember), while frontier tiers sit around $8/$40 (GPT-6.3 Astra, Claude Fable 5.2). Routing easy tasks to cheap models is the default cost lever.

### ⚠️ The cliff

Even if a model supports 1M tokens, bigger context is not automatically better. Many long-context tasks suffer from **lost in the middle** behavior: important details buried in the middle of a long prompt can be ignored or underweighted. You'll hear about it again in [Step 13 · Context Engineering](./13-context-engineering.md).

> **Rule of thumb:** A focused, relevant context usually beats a much larger context full of stale logs, unrelated files, and old conversation history.

---

## 3. Sampling: temperature & top-p

When an LLM generates a response, it picks the next token from a probability distribution.

- **Temperature = 0** → always picks the most likely token. Deterministic. Best for code.
- **Temperature = 0.7** → more creative, more varied.
- **Temperature = 1.0+** → gets weird.

Most coding agents set temperature low (0–0.3) by default — though some of the newest reasoning-first models (for example, GPT-6.3 Astra and Claude Opus 5.5) don't expose temperature or top-p at all. You usually don't need to touch it.

**Top-p** (nucleus sampling: limiting choices to the most likely next tokens) is a different lever. It samples only from the top X% of **probability mass** (the group of likely next-token choices). Use `top_p = 0.95` and temperature together only when you know why; tweaking both is too much for most coding tasks.

---

## 4. Why LLMs hallucinate (and what it means for agents)

An LLM is a **next-token prediction** engine trained on probabilities. It does not "know" things — it knows *what text usually follows what text*. When it's uncertain, it produces plausible-sounding nonsense. This is a **hallucination**.

In an agent loop, hallucinations compound:

1. Agent hallucinates that a file named `src/config.ts` exists.
2. Agent "edits" it (or fails, confused).
3. Failure gets written into context.
4. Next turn, agent might *still* act as if the file exists ← **context poisoning.**

**Mitigations you'll learn:**
- Force tool use for facts (*"verify by reading the file first"*). → Step 02
- Use rules to ground it in project truth. → Step 07
- Keep context clean. → Step 13

---

## 5. Base vs. Instruct vs. Reasoning models

| Type | What it is | Example | When coders use it |
|------|-----------|---------|---------------------|
| **Base model** | Raw next-token predictor, not yet tuned with RLHF (reinforcement learning from human feedback) | DeepSeek V4.1 base | Almost never directly |
| **Instruct model** | Fine-tuned to follow instructions | `gpt-6.2-sol`, `claude-sonnet-5-5`, `gemini-4-hydrogen` | Default for most agent work |
| **Reasoning model** | Generates a hidden "thinking" pass before answering | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5` | Hard debugging, architecture, multi-step planning |

**Rule of thumb for coding:**

- Fast tasks (rename variable, add types) → **fast instruct model** (cheaper, faster)
- Hard tasks (unfamiliar bug, new architecture) → **reasoning model** (more expensive, slower, but fewer loops)

---

## 🎥 Watch

- **[Andrej Karpathy — Let's build GPT (2h)](https://www.youtube.com/watch?v=kCc8FmEb1nY)** — the single best "LLM from scratch" intro. Watch at 1.5x.
- **[3Blue1Brown — But what is a GPT? (27 min)](https://www.youtube.com/watch?v=wjZofJX0v4M)** — the prettiest visual explanation.
- **[Jay Alammar — The Illustrated Transformer (read, 20 min)](https://jalammar.github.io/illustrated-transformer/)** — legendary diagrams.

## 📚 Read

- 📄 [**Anthropic: Prompt engineering overview**](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) — short + practical.
- 📄 [**Lilian Weng: Prompt Engineering**](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) — comprehensive reference.
- 📄 [**Simon Willison — Hallucinations in code are the least dangerous form**](https://simonwillison.net/2025/Mar/2/hallucinations-in-code/) — beautiful short read.

---

## ✍️ Exercise (30 min)

Open [chat.openai.com](https://chat.openai.com) or [claude.ai](https://claude.ai) in a regular browser (*not* inside an agent tool). This exercise needs internet access.

1. **Hallucination hunt:** Ask: *"What's the exact signature of `os.path.splitroot` in Python 3.9?"* (Hint: it was added in 3.12.) Observe whether the model admits ignorance or makes something up.
2. **Context limit:** Paste a **really long** file (>5000 lines). Ask for the first and last function. See what it remembers.
3. **Temperature feel:** If your tool lets you, run the same prompt at `temperature=0` and `temperature=1.0` three times each. Note the differences.

Log your observations.

---

## ✅ Self-check

1. You have a 2000-line TypeScript file. Roughly how many tokens is it?
2. Why might an agent "forget" a fact from earlier in the session?
3. When would you pick a reasoning model over an instruct model?

---

## 🧭 Next

→ [Step 02 · Prompt Engineering for Coders](./02-prompt-engineering.md)
