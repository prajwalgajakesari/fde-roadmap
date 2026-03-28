# Week 6: AI Governance Skim + Ship Your Capstone

> **Time:** 12-15 hours  
> **Format:** Half-day reading, then BUILD  
> **Core question:** Can you ship a real AI product applying everything from Weeks 1-5?

---

## Day 1 (Half Day): AI Governance & Ethics

### Why Skim This

You don't need to be a lawyer. You need to know enough to tell a Finarb client: "This AI system would be classified as high-risk under the EU AI Act — here's what that means for your compliance." That's a competitive advantage, not a certification requirement.

### Required Reading (3 hours max)

1. **EU AI Act — Risk Categories**
   - Link: https://artificialintelligenceact.eu/
   - Time: ~45 min (skim the risk classification system)
   - Key takeaway: AI systems are classified as Unacceptable / High-Risk / Limited / Minimal risk. Healthcare, employment, financial services are typically high-risk. High-risk requires documentation, human oversight, and conformity assessments.

2. **NIST AI Risk Management Framework**
   - Link: https://www.nist.gov/artificial-intelligence
   - Time: ~30 min (read the overview, not the full 50-page doc)
   - Key takeaway: Four functions — GOVERN, MAP, MEASURE, MANAGE. It's a framework for organizations to manage AI risks systematically.

3. **India's Digital Personal Data Protection Act (DPDPA) 2023**
   - Link: https://www.meity.gov.in/digital-personal-data-protection-act-2023
   - Time: ~30 min
   - Key takeaway: Directly relevant for MotoGenie (RC verification = vehicle owner PII) and any Finarb client handling Indian user data. Consent requirements, data localization, right to erasure.

4. **Google: Responsible AI Practices**
   - Link: https://ai.google/responsibility/responsible-ai-practices/
   - Time: ~20 min
   - Key takeaway: Practical checklist-style guidance for building responsible AI systems

### Governance Cheat Sheet

| Regulation | Scope | Key Requirement | Relevant For |
|-----------|-------|-----------------|--------------|
| **EU AI Act** | Any AI sold/used in EU | Risk classification + compliance docs for high-risk | Finarb clients with EU operations |
| **NIST AI RMF** | US organizations (voluntary) | Risk management framework | Finarb US clients, MNCs |
| **India DPDPA** | Any entity processing Indian user data | Consent, purpose limitation, data erasure | MotoGenie, all Finarb Indian clients |
| **HIPAA** | US healthcare data | Encryption, audit logs, access controls, BAAs | Finarb healthcare clients |
| **SOC 2** | SaaS companies handling customer data | Security controls, availability, confidentiality | Enterprise AI SaaS deployments |

---

## Day 2-7: Ship FutureProof.ai

### The Capstone

FutureProof.ai is your FDE portfolio piece. A real product, deployed, with evaluation, monitoring, and business justification. Apply everything from Weeks 1-5:

### Pre-Build: Architecture Decision (Week 1 Thinking)

Before writing any code, answer these questions in a `DECISIONS.md` file:

```markdown
# FutureProof.ai — Architecture Decisions

## Decision 1: Which AI pattern?
- Options considered: RAG, Agent, Simple prompt + web search, Fine-tuned model
- Chosen: [X]
- Reasoning: [Why this pattern and not others]

## Decision 2: Which model?
- Options: Claude Sonnet (balanced), Claude Haiku (cheap), Claude Opus (best)
- Chosen: [X]
- Reasoning: [Cost vs quality tradeoff for career risk scoring]

## Decision 3: Data source for risk assessment?
- Options: Web search (real-time), static dataset, hybrid
- Chosen: [X]
- Reasoning: [Freshness vs cost vs reliability]

## Decision 4: Caching strategy?
- What can be cached? [Common job titles, repeated queries]
- Expected cache hit rate: [X%]
- Monthly savings: [₹X]
```

### Build Phase: Use Claude Code

The entire implementation should be AI-assisted. You're the architect, Claude Code is the builder.

**Stack (from your PRD):** Next.js + Claude API + Upstash Redis

**What to build:**
1. Landing page (use Pyramid Principle for copy)
2. Job title input → Risk score + reasoning + recommendations
3. Redis caching for repeated queries
4. Basic monitoring (log each request with latency, tokens, cost)
5. Error handling (what if API is down? what if input is gibberish?)

### Post-Build: Evaluation (Week 3 Thinking)

Create an `EVALUATION.md`:
- 20 test cases across different job categories
- Run them through the system
- Score each output manually on a rubric
- Calculate accuracy, faithfulness, and relevance
- Document what works and what doesn't

### Post-Build: Monitoring Design (Week 4 Thinking)

Create a `MONITORING.md`:
- What metrics are tracked?
- What are the alert thresholds?
- What's the monthly cost budget?
- What's the fallback if Claude API goes down?

### Post-Build: Business Justification (Week 5 Thinking)

Create a `BUSINESS_CASE.md`:
- AI Opportunity Canvas for FutureProof.ai as a Finarb brand/lead-gen tool
- Expected traffic and conversion estimates
- Monthly running cost
- Lead value calculation

---

## Final Deliverables

By end of Week 6, you should have:

| Deliverable | Source Week | What It Proves |
|-------------|-----------|----------------|
| 3 AI Approach Recommendations | Week 1 | You can assess problems and pick the right pattern |
| Debugging scenarios analysis | Week 2 | You understand transformer mechanics intuitively |
| FutureProof.ai Evaluation Plan | Week 3 | You can design rigorous eval systems |
| MotoGenie Monitoring Architecture | Week 4 | You can design production monitoring |
| Manufacturing Client AI Assessment | Week 5 | You can structure client engagements |
| FutureProof.ai (deployed + docs) | Week 6 | You can ship a real AI product end-to-end |
| DECISIONS.md | Week 6 | You document architecture decisions |
| EVALUATION.md | Week 6 | You validate your own system |
| MONITORING.md | Week 6 | You plan for production reality |
| BUSINESS_CASE.md | Week 6 | You justify AI investments to stakeholders |

**This portfolio — 10 artifacts from 6 weeks of work — demonstrates more FDE capability than any certificate.**

---

## Completion Checklist

- [ ] Skimmed EU AI Act risk categories
- [ ] Skimmed NIST AI RMF overview
- [ ] Read India DPDPA relevance for MotoGenie
- [ ] Created DECISIONS.md for FutureProof.ai
- [ ] Shipped FutureProof.ai (working, deployed)
- [ ] Created EVALUATION.md with 20 test cases
- [ ] Created MONITORING.md with metrics and alerts
- [ ] Created BUSINESS_CASE.md with AI Opportunity Canvas
- [ ] All 10 portfolio artifacts complete

---

## What's Next After 6 Weeks

1. **Keep shipping.** MotoGenie, motostudio.app, Finarb client projects — each one adds to your portfolio
2. **Read incident reports.** Subscribe to HN threads, follow Shreya Shankar, Hamel Husain, Eugene Yan
3. **Complete CCA Foundations.** You're already 65-70% ready — close the gaps
4. **Position Finarb.** Your AI Transformation Assessment template becomes a sales tool
5. **Share what you learn.** Blog posts, LinkedIn, Claude Community Ambassador content
