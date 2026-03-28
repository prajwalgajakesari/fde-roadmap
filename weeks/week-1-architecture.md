<div align="center">

# Week 1: Architectural Decision Frameworks

![Time](https://img.shields.io/badge/Time-8--10_hours-blue?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Reading_+_Writing-green?style=for-the-badge)
![Coding](https://img.shields.io/badge/Coding-None-lightgrey?style=for-the-badge)

**Core question:** Given a business problem, which AI pattern is the right one — and why?

</div>

---

## Why This Matters

This is the number one FDE skill. AI can build any system you ask for — RAG pipelines, agent workflows, fine-tuned models, traditional ML classifiers. But it cannot tell you **which one to build**. It will happily over-engineer a multi-agent system when a regex would have worked. Or build a RAG system when the client's data quality is too poor for retrieval to work.

Every Finarb client engagement and every MotoGenie feature decision starts here.

---

## Day 1-2: RAG vs Fine-Tuning vs Prompt Engineering

### Required Reading

> [!NOTE]
> All readings are free. Time estimates include note-taking.

| # | Resource | Time | Key Takeaway |
|:-:|:---------|:----:|:-------------|
| 1 | [Eugene Yan: Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/) | ~45 min | The 7 patterns (evals, RAG, fine-tuning, caching, guardrails, defensive UX, data collection) and when each applies |
| 2 | [Anthropic: Model Selection Guide](https://docs.anthropic.com/en/docs/about-claude/models) | ~15 min | When to use Haiku (fast/cheap) vs Sonnet (balanced) vs Opus (complex reasoning). Cost-performance tradeoffs. |
| 3 | [Chip Huyen: Building LLM Applications for Production](https://huyenchip.com/2023/04/11/llm-engineering.html) | ~30 min | The gap between LLM demos and production systems. Why prompt engineering breaks at scale. |

### Decision Framework

```
Business Problem
    |
    +-- Is the answer in existing documents/data?
    |   +-- YES --> RAG
    |   |   +-- Documents change frequently? --> RAG with live indexing
    |   |   +-- Documents are static? --> RAG with batch indexing
    |   |   +-- Need citations? --> RAG with source tracking
    |   +-- NO
    |
    +-- Does the model need domain-specific behavior/style?
    |   +-- YES, and I have labeled data --> Fine-tuning
    |   +-- YES, but limited data --> Few-shot prompting first, then fine-tune
    |   +-- NO
    |
    +-- Does it need to take actions (call APIs, query DBs)?
    |   +-- YES, single tool --> Function calling
    |   +-- YES, multi-step with decisions --> Agent / LangGraph
    |   +-- YES, multiple specialized roles --> Multi-agent (CrewAI)
    |
    +-- Is this a classification/prediction problem?
    |   +-- YES, with structured data --> Traditional ML (XGBoost, etc.)
    |   +-- YES, with text --> LLM classifier or fine-tuned model
    |
    +-- Is this simpler than you think?
        +-- Pattern matching --> Regex
        +-- Keyword lookup --> Elasticsearch
        +-- Rule-based logic --> If/else
```

---

## Day 3-4: Agents vs Workflows vs Single-Shot

### Required Reading

| # | Resource | Time | Key Takeaway |
|:-:|:---------|:----:|:-------------|
| 4 | [Anthropic: Building Effective Agents](https://docs.anthropic.com/en/docs/build-with-claude/agent-architecture) | ~40 min | The spectrum from simple prompts to workflows to autonomous agents. Most problems need workflows, not agents. |
| 5 | [Eugene Yan: What I Do After a Task is Handed to Me](https://eugeneyan.com/writing/what-i-do-after-a-task-is-handed-to-me/) | ~20 min | How to scope a problem before reaching for complex solutions |
| 6 | [Simon Willison: Agents (collection of posts)](https://simonwillison.net/tags/agents/) | ~30 min | Practical, skeptical perspective on when agents actually help vs when they are hype |

> [!WARNING]
> Most "agent" use cases are actually **workflows** — deterministic sequences of LLM calls with conditional branching. True agents (autonomous, open-ended) are appropriate for maybe 10% of enterprise use cases. Selling a client on agents when they need a workflow is an expensive mistake.

---

## Day 5: Cost Modeling and When NOT to Use AI

### Required Reading

| # | Resource | Time | Key Takeaway |
|:-:|:---------|:----:|:-------------|
| 7 | [Anthropic API Pricing](https://www.anthropic.com/pricing) | ~10 min | Current per-token costs across model tiers |
| 8 | [Eugene Yan: What I Learned Working at Amazon](https://eugeneyan.com/writing/what-i-learned-amazon/) | ~20 min | Sometimes the best ML solution is no ML at all |

### Exercise: Build a Cost Model

Open a spreadsheet and model this for MotoGenie:

| Scenario | Model | Avg tokens/request | Requests/day | Daily cost | Monthly cost |
|:---------|:------|:------------------:|:------------:|:----------:|:------------:|
| 1K users | | | | | |
| 10K users | | | | | |
| 100K users | | | | | |
| 1M users | | | | | |

Factor in:
- Input vs output token pricing
- Caching savings (what percentage of queries are repeated?)
- Model routing (use Haiku for simple queries, Opus for complex)
- Vector DB costs (Pinecone/Qdrant pricing at scale)
- Compute for any self-hosted models

> [!TIP]
> This spreadsheet is something you will build for every Finarb client proposal. Get comfortable with the math.

---

## Day 6-7: Practice Exercise

### Deliverable: Write 3 AI Approach Recommendations

Pick 3 real or realistic business problems (Finarb client scenarios work great) and write a one-page recommendation for each.

<details>
<summary><strong>Template</strong></summary>

```markdown
# AI Approach Recommendation: [Client/Problem]

## Problem Statement
[What the client said they want]

## Actual Problem (Reframed)
[What they actually need — this is where JTBD thinking comes in]

## Recommended Approach
[RAG / Fine-tuning / Agent / Workflow / Traditional ML / No AI]

## Why This Approach
[2-3 sentences on why this pattern fits]

## Why NOT Other Approaches
[What you considered and rejected, with reasoning]

## Architecture Sketch
[Simple text diagram of the system]

## Cost Envelope
[Rough monthly cost estimate at expected scale]

## Risks and Mitigations
[What could go wrong, how you would handle it]

## Timeline
[PoV --> PoC --> MVP --> Production estimate]
```

</details>

**Example problems to use:**
1. "Our customer support team is drowning in tickets" (manufacturing client)
2. "We want to automate medical claims processing" (healthcare client)
3. "We need AI to predict which retail products will sell next quarter" (retail client)

---

## Completion Checklist

- [ ] Read all 8 resources
- [ ] Can explain RAG vs fine-tuning vs agents decision in under 2 minutes
- [ ] Built MotoGenie cost model spreadsheet
- [ ] Wrote 3 AI Approach Recommendations
- [ ] Understand when NOT to use AI (this is the hardest part)

---

<details>
<summary><strong>Additional Resources (Optional Deep Dives)</strong></summary>

| Resource | Link |
|:---------|:-----|
| Chip Huyen: Designing Machine Learning Systems (book) | https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/ |
| Lilian Weng: LLM Powered Autonomous Agents | https://lilianweng.github.io/posts/2023-06-23-agent/ |
| Jason Liu (instructor): Systematically Improving AI Applications | https://jxnl.co/writing/ |

</details>
