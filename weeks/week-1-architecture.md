# Week 1: Architectural Decision Frameworks

> **Time:** 8-10 hours  
> **Format:** Reading + writing (zero coding)  
> **Core question:** Given a business problem, which AI pattern is the right one — and why?

---

## Why This Matters

This is the #1 FDE skill. AI can build any system you ask for — RAG pipelines, agent workflows, fine-tuned models, traditional ML classifiers. But it can't tell you **which one to build**. It'll happily over-engineer a multi-agent system when a regex would've worked. Or build a RAG system when the client's data quality is too poor for retrieval to work.

Every Finarb client engagement and every MotoGenie feature decision starts here.

---

## Day 1-2: RAG vs Fine-Tuning vs Prompt Engineering

### Required Reading

1. **Eugene Yan: Patterns for Building LLM-based Systems & Products**
   - Link: https://eugeneyan.com/writing/llm-patterns/
   - Time: ~45 min read
   - Key takeaway: The 7 patterns (evals, RAG, fine-tuning, caching, guardrails, defensive UX, data collection) and when each applies

2. **Anthropic: Model Selection Guide**
   - Link: https://docs.anthropic.com/en/docs/about-claude/models
   - Time: ~15 min
   - Key takeaway: When to use Haiku (fast/cheap) vs Sonnet (balanced) vs Opus (complex reasoning). Cost-performance tradeoffs.

3. **Chip Huyen: Building LLM Applications for Production**
   - Link: https://huyenchip.com/2023/04/11/llm-engineering.html
   - Time: ~30 min read
   - Key takeaway: The gap between LLM demos and production systems. Why prompt engineering breaks at scale.

### Decision Framework to Internalize

```
Business Problem
    │
    ├── Is the answer in existing documents/data?
    │   ├── YES → RAG
    │   │   ├── Documents change frequently? → RAG with live indexing
    │   │   ├── Documents are static? → RAG with batch indexing
    │   │   └── Need citations? → RAG with source tracking
    │   └── NO ↓
    │
    ├── Does the model need domain-specific behavior/style?
    │   ├── YES, and I have labeled data → Fine-tuning
    │   ├── YES, but limited data → Few-shot prompting first, then fine-tune
    │   └── NO ↓
    │
    ├── Does it need to take actions (call APIs, query DBs)?
    │   ├── YES, single tool → Function calling
    │   ├── YES, multi-step with decisions → Agent / LangGraph
    │   └── YES, multiple specialized roles → Multi-agent (CrewAI)
    │
    ├── Is this a classification/prediction problem?
    │   ├── YES, with structured data → Traditional ML (XGBoost, etc.)
    │   └── YES, with text → LLM classifier or fine-tuned model
    │
    └── Is this simpler than you think?
        ├── Pattern matching → Regex
        ├── Keyword lookup → Elasticsearch
        └── Rule-based logic → If/else
```

---

## Day 3-4: Agents vs Workflows vs Single-Shot

### Required Reading

4. **Anthropic: Building Effective Agents**
   - Link: https://docs.anthropic.com/en/docs/build-with-claude/agent-architecture
   - Time: ~40 min read
   - Key takeaway: The spectrum from simple prompts → workflows → autonomous agents. Most problems need workflows, not agents.

5. **Eugene Yan: What I Do After a Task is Handed to Me**
   - Link: https://eugeneyan.com/writing/what-i-do-after-a-task-is-handed-to-me/
   - Time: ~20 min
   - Key takeaway: How to scope a problem before reaching for complex solutions

6. **Simon Willison: Agents (collection of posts)**
   - Link: https://simonwillison.net/tags/agents/
   - Time: ~30 min (read 3-4 recent posts)
   - Key takeaway: Practical, skeptical perspective on when agents actually help vs when they're hype

### Key Insight

Most "agent" use cases are actually **workflows** — deterministic sequences of LLM calls with conditional branching. True agents (autonomous, open-ended) are appropriate for maybe 10% of enterprise use cases. Selling a client on agents when they need a workflow is an expensive mistake.

---

## Day 5: Cost Modeling & When NOT to Use AI

### Required Reading

7. **Anthropic API Pricing**
   - Link: https://www.anthropic.com/pricing
   - Time: ~10 min

8. **Eugene Yan: What I Learned Working at Amazon**
   - Link: https://eugeneyan.com/writing/what-i-learned-amazon/
   - Time: ~20 min
   - Key takeaway: Sometimes the best ML solution is no ML at all

### Exercise: Build a Cost Model

Open a spreadsheet and model this for MotoGenie:

| Scenario | Model | Avg tokens/request | Requests/day | Daily cost | Monthly cost |
|----------|-------|-------------------|--------------|------------|--------------|
| 1K users | | | | | |
| 10K users | | | | | |
| 100K users | | | | | |
| 1M users | | | | | |

Factor in:
- Input vs output token pricing
- Caching savings (what % of queries are repeated?)
- Model routing (use Haiku for simple queries, Opus for complex)
- Vector DB costs (Pinecone/Qdrant pricing at scale)
- Compute for any self-hosted models

This spreadsheet is something you'll build for every Finarb client proposal.

---

## Day 6-7: Practice Exercise

### Deliverable: Write 3 "AI Approach Recommendations"

Pick 3 real or realistic business problems (Finarb client scenarios work great) and write a one-page recommendation for each:

**Template:**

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

## Risks & Mitigations
[What could go wrong, how you'd handle it]

## Timeline
[PoV → PoC → MVP → Production estimate]
```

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

## Additional Resources (Optional Deep Dives)

- Chip Huyen: Designing Machine Learning Systems (book) — https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/
- Lilian Weng: LLM Powered Autonomous Agents — https://lilianweng.github.io/posts/2023-06-23-agent/
- Jason Liu (instructor): Systematically Improving AI Applications — https://jxnl.co/writing/
