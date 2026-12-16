# 🧭 Role Tracks — Learn, Then Earn

> The 21 steps in `steps/` are the shared highway: everyone drives the same road. These role pages are the **exit signs** — they tell you which steps matter most for your target job, what to add on top, and what the market pays.

> **Last verified: December 2026.** Salaries and demand numbers move fast. Treat ranges as directional, check live job boards before committing to a target.

---

## 🎯 Why role tracks?

Most roadmaps teach skills in a vacuum. The market rewards **applied** skills: companies are hiring people who can *wire existing AI into products, automate workflows, deploy into customer environments, and run agents reliably* — not just people who know buzzwords.

Pick the role that matches **how you like to work**, follow its track, and ship the portfolio project at the end. Every role reuses the same 21 steps — you never learn something twice.

---

## 📊 The 2026–2027 market dashboard

Agentic AI job postings grew **280% year-over-year** to ~90,000 US listings (Stanford 2026 AI Index). Agentic AI Engineer roles grew **13x** and Forward Deployed Engineer roles grew **42x** over two years (LinkedIn hiring data, 2026).

**Q4 2026 pulse:** AgenticCareers.co tracked **2,759 open agentic roles across 830 companies** in December 2026 (1,093 opened in the last 30 days); 40% disclosed pay at a median of **$242,500** (AI Agent Engineer ~$245K, FDE ~$242.5K). Senior/agent-specialist listings skew higher than the mid-level ranges below — location, equity, and seniority explain most of the gap.

| Role | 2026 demand signal | US salary (mid-level) | 2027 outlook | Track |
|---|---|---|---|---|
| **AI Engineer / Agent Developer** | #1 fastest-growing LinkedIn title (+143% postings) | $130K–$160K (median ~$154K) | Strongest growth continues | [Full track](./ai-engineer.md) |
| **Forward Deployed Engineer (FDE)** | +800% postings YoY; 42x role growth | $185K–$330K ($385K+ at frontier labs) | Enterprise AI bottleneck | [Full track](./fde.md) |
| **Automation Engineer** | RPA → agentic shift; 60% of new enterprise projects have agentic components | $150K–$250K | Agents automate ~30% of knowledge work by 2027 | [Full track](./automation-engineer.md) |
| **AgentOps / Reliability Engineer** | New role family (2025–26); rides the +280% agentic-postings wave | $185K–$320K | AgentOps becomes a standard enterprise function | [Full track](./agentops.md) |
| **ML Engineer (applied)** | WEF: AI/ML specialists among the fastest-growing jobs by 2030 | $140K–$170K (senior $200K+) | Strong growth through 2030 | [Adjacent](./ml-engineer.md) |
| **AI Product Manager** | Top-paying non-code path | $145K–$175K (senior $210K+) | Grows as AI goes strategic | [Adjacent](./ai-product-manager.md) |
| **Data Engineer** | #1 in recruiter search volume | $120K–$160K | Pipelines stay foundational | [Adjacent](./data-engineer.md) |
| **Prompt Engineer** | Exists but merging INTO AI Engineer | $110K–$135K | Standalone titles decline | [Adjacent](./prompt-engineer.md) |

Sources: Stanford AI Index 2026 (Lightcast labor data), WEF Future of Jobs, LinkedIn Jobs on the Rise 2026, Indeed Hiring Lab, Levels.fyi, Perspective AI FDE Compensation Report 2026, AgenticCareers.co State of Agentic Hiring (Dec 2026).

---

## 🧭 Which role for me? (decision flow)

```mermaid
flowchart TD
    Q1{Do you like<br/>building systems<br/>with code?}
    Q1 -->|Yes| Q2{Do you enjoy<br/>talking to customers<br/>and owning outcomes?}
    Q1 -->|No| PM[AI Product Manager<br/>track]
    Q2 -->|Yes| FDE[FDE track]
    Q2 -->|No| Q3{Do you prefer<br/>automation<br/>or infrastructure?}
    Q3 -->|Automating business<br/>workflows| AUTO[Automation Engineer<br/>track]
    Q3 -->|Running agents<br/>in production| OPS[AgentOps track]
    Q3 -->|Building agents<br/>and apps| AIE[AI Engineer<br/>track]

    style AIE fill:#0A0A0A,color:#fff
    style FDE fill:#EF4444,color:#fff
    style AUTO fill:#DC2626,color:#fff
    style OPS fill:#D4D4D4,color:#0A0A0A
    style PM fill:#B91C1C,color:#fff
```

---

## 📋 How to use a role track

1. **Read the role page** — understand the job, the pay, the day-to-day.
2. **Follow the step order** on the page — core steps first (●), optional later (◐), skim last (○).
3. **Do the role-specific additions** — these close the gap between "knows steps" and "hireable."
4. **Ship the role capstone** — every page ends with a portfolio project. A hiring manager trusts shipped evidence over certificates.

---

## 📈 Learn-and-earn principles

- **Proof beats pedigree.** No PhD needed for most applied roles — build, test, and publish.
- **Portfolio = 3 small shipped things** (an agent, an MCP server, an eval suite) beats 1 big unfinished project.
- **Visibility matters.** Keep a learning-log, post builds publicly (`#AgenticCoding`), and make your LinkedIn/resume list specific skills, not job titles.
- **Stay current.** The tool landscape moves weekly — [Step 18](../steps/18-staying-current.md) is your maintenance ritual, not a one-time read.
