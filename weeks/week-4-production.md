# Week 4: Production Failure Patterns + LLMOps Monitoring

> **Time:** 8-10 hours  
> **Format:** Reading + designing (zero coding)  
> **Core question:** Everything works in the demo. What breaks at 3 AM with real users?

---

## Why This Matters

FDE Academy's curriculum says "70% of AI pilots fail." They fail in production, not in the notebook. This week is about learning failure patterns BEFORE you hit them — from other people's pain, not your own. You're also designing monitoring systems so you catch problems before your client does.

---

## Day 1-2: LLM Production Failure Taxonomy

### Required Reading

1. **Shreya Shankar et al: "Who Validates the Validators?"**
   - Link: https://arxiv.org/abs/2312.09906
   - Time: ~45 min (read abstract, intro, sections 3-5, skip methodology details)
   - Key takeaway: Even evaluation pipelines can fail silently. Meta-evaluation is a real concern.

2. **Chip Huyen: Building a Machine Learning Platform**
   - Link: https://huyenchip.com/machine-learning-systems-design/toc.html
   - Time: ~30 min (chapters on monitoring & maintenance)
   - Key takeaway: ML systems degrade over time. Data drift, concept drift, and feedback loops are inevitable.

3. **Hacker News: Search "LLM production" threads**
   - Link: https://hn.algolia.com/?q=LLM+production+failures
   - Time: ~45 min (read 5-6 top threads)
   - Key takeaway: Real war stories from engineers who shipped LLM products

### The 12 Production Failure Patterns

Memorize these. You WILL encounter them.

| # | Pattern | Description | Detection | Fix |
|---|---------|-------------|-----------|-----|
| 1 | **Silent RAG degradation** | Retrieval quality drops but LLM still generates confident-sounding answers | Monitor retrieval relevance scores over time | Automated eval on production queries, retrieval quality dashboards |
| 2 | **Agent infinite loop** | Agent retries a failed tool call forever, burning tokens and money | Token usage spike alerts, execution time limits | Hard timeout per agent step, max iteration limits, circuit breakers |
| 3 | **Context window overflow** | Conversation gets too long, model drops earlier context silently | Track conversation token count per request | Summarize older messages, sliding window, warn user |
| 4 | **Embedding drift** | New documents don't match the distribution of your original corpus | Monitor cosine similarity distribution of new vs existing embeddings | Re-embed periodically, use domain-adapted embedding models |
| 5 | **Cost explosion** | One user sends a 50-page PDF, or a prompt injection triggers recursive calls | Daily/hourly cost tracking per user, per endpoint | Per-user rate limits, input size limits, cost caps |
| 6 | **Prompt injection** | User input manipulates the system prompt ("ignore previous instructions") | Input classification, known attack pattern detection | Input sanitization, NeMo Guardrails, system prompt isolation |
| 7 | **Model provider outage** | OpenAI/Anthropic API goes down at peak traffic | Health checks, latency monitoring | Multi-provider fallback (LiteLLM), graceful degradation |
| 8 | **Hallucination under load** | Model hallucinations increase when the system is under heavy load | Monitor hallucination rate vs traffic volume | Auto-scale, queue management, lower temperature under load |
| 9 | **PII leakage** | Model includes user A's data in response to user B | Audit log analysis, PII detection on outputs | Strict context isolation, Presidio on inputs AND outputs |
| 10 | **Stale index** | RAG knowledge base hasn't been updated but real-world info has changed | Track index freshness, compare to source update timestamps | Scheduled re-indexing, freshness metadata in retrieval |
| 11 | **Evaluation regression** | A "minor" prompt tweak tanks performance on edge cases | Regression test suite run on every prompt change | CI/CD for prompts with automated eval suites |
| 12 | **Feedback loop poisoning** | User feedback is incorporated into training/eval, but users give bad feedback | Monitor feedback quality, check for adversarial patterns | Human review of feedback samples, feedback quality scoring |

---

## Day 3-4: LLMOps Monitoring Concepts

### Required Reading

4. **LangSmith Documentation: Observability Overview**
   - Link: https://docs.smith.langchain.com/
   - Time: ~30 min (skim for CONCEPTS: tracing, spans, latency tracking, cost tracking)
   - You're learning WHAT to monitor, not how to set up LangSmith

5. **Helicone Blog: Real-World LLM Monitoring**
   - Link: https://www.helicone.ai/blog
   - Time: ~30 min (read 3-4 recent posts)
   - Practical cost and latency monitoring stories

6. **Redis Blog: Semantic Caching for LLM Applications**
   - Link: https://redis.io/blog/semantic-caching-with-redis/
   - Time: ~15 min
   - Key takeaway: If user A asks "What's a good motorcycle for beginners?" and user B asks "Best beginner motorcycle?", you don't need to call the LLM twice

### What to Monitor — The LLMOps Dashboard

```
┌─────────────────────────────────────────────────────┐
│                 LLMOps Dashboard                      │
├─────────────────┬───────────────────────────────────┤
│ LATENCY         │ • P50, P95, P99 response times     │
│                 │ • Time-to-first-token               │
│                 │ • Breakdown: retrieval vs generation │
├─────────────────┼───────────────────────────────────┤
│ COST            │ • Total daily/weekly/monthly spend   │
│                 │ • Cost per query (avg, P95)          │
│                 │ • Cost by model tier                 │
│                 │ • Cache hit rate (savings)            │
├─────────────────┼───────────────────────────────────┤
│ QUALITY         │ • Hallucination rate (sampled)       │
│                 │ • Retrieval relevance scores          │
│                 │ • User feedback (thumbs up/down)      │
│                 │ • Automated eval scores (weekly)      │
├─────────────────┼───────────────────────────────────┤
│ SAFETY          │ • PII detection triggers              │
│                 │ • Guardrail blocks                    │
│                 │ • Prompt injection attempts            │
├─────────────────┼───────────────────────────────────┤
│ OPERATIONAL     │ • Error rates by endpoint             │
│                 │ • Provider uptime                     │
│                 │ • Token usage trends                  │
│                 │ • Queue depth (if async)              │
└─────────────────┴───────────────────────────────────┘
```

### Alert Thresholds (Starting Points)

| Metric | Yellow Alert | Red Alert |
|--------|-------------|-----------|
| P95 latency | >5s | >15s |
| Error rate | >2% | >5% |
| Daily cost | >120% of budget | >200% of budget |
| Hallucination rate | >10% (sampled) | >20% |
| Cache hit rate | <30% | <10% |
| PII detection | Any trigger | — |

---

## Day 5: Cost Optimization Patterns

### Required Reading

7. **LiteLLM Documentation: Model Routing**
   - Link: https://docs.litellm.ai/
   - Time: ~20 min
   - Key pattern: Route simple queries to cheap models, complex queries to expensive models

8. **Portkey: AI Gateway Concepts**
   - Link: https://portkey.ai/docs
   - Time: ~15 min
   - Key pattern: Unified API gateway with fallbacks, caching, cost tracking

### Cost Optimization Strategies

| Strategy | Savings | Effort | When to Use |
|----------|---------|--------|-------------|
| **Semantic caching** | 20-40% | Medium | Repetitive queries (FAQ-like patterns) |
| **Model routing** | 30-60% | Medium | Mix of simple and complex queries |
| **Prompt optimization** | 10-30% | Low | Verbose prompts that can be trimmed |
| **Batch processing** | 40-50% | Low | Non-real-time workloads (reports, analysis) |
| **Input truncation** | 10-20% | Low | Users submit unnecessarily long inputs |
| **Output capping** | 5-15% | Low | Responses longer than needed |
| **Provider arbitrage** | 10-30% | Medium | Using cheaper equivalent models when possible |

---

## Day 6-7: Practice Exercise

### Deliverable: MotoGenie Monitoring Architecture

Design MotoGenie's monitoring architecture on paper. Write a 2-page doc covering:

```markdown
# MotoGenie AI Monitoring Architecture

## 1. System Overview
- Which AI features exist? (chatbot, RC verification, jetting calculator, etc.)
- Which ones need monitoring?

## 2. Metrics per Feature
- For each AI feature, what metrics do you track?
- What are the alert thresholds?

## 3. Cost Budget
- What's your monthly AI API budget?
- What's the per-user daily cost ceiling?
- What happens when you hit the ceiling? (degrade, queue, block?)

## 4. Failure Scenarios
- List 5 specific failure scenarios for MotoGenie
- For each: detection method, automated response, manual escalation

## 5. Caching Strategy
- Which MotoGenie queries can be cached?
- What's your expected cache hit rate?
- How much does caching save monthly?

## 6. Fallback Plan
- What if Anthropic API goes down?
- What if Firebase goes down?
- What's the user experience during degradation?

## 7. On-Call Runbook
- Who gets alerted?
- What's the triage process?
- What are the immediate mitigation steps?
```

---

## Completion Checklist

- [ ] Can name all 12 production failure patterns from memory
- [ ] Understand what an LLMOps dashboard should track
- [ ] Can set alert thresholds for a production LLM system
- [ ] Know 7 cost optimization strategies and when to apply each
- [ ] Wrote MotoGenie monitoring architecture doc
- [ ] Understand semantic caching and model routing concepts

---

## Additional Resources (Optional)

- Incident.io Blog (general incident response) — https://incident.io/blog
- Shreya Shankar: Observability for LLM Applications — https://shreya-shankar.com/
- Weights & Biases: LLMOps Guide — https://wandb.ai/site/llmops
- Inngest: Background Jobs for AI (async patterns) — https://www.inngest.com/blog
