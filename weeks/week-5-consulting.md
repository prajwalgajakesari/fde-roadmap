# Week 5: Consulting Frameworks Sprint

> **Time:** 6-8 hours  
> **Format:** Videos + practice writing  
> **Core question:** How do you structure messy client problems and communicate solutions clearly?

---

## Why This Matters

FDE Academy's dual-track structure (Technical + Consulting) exists because the best engineer who can't communicate with clients is useless in an FDE role. You already do this at Finarb instinctively — you've scoped projects, managed stakeholders across healthcare and banking clients, written proposals. This week adds the **formal vocabulary** that enterprise clients and hiring managers recognize.

---

## Day 1-2: Problem Structuring

### Required Watching + Reading

1. **Victor Cheng: Case Interview Frameworks (MECE + Issue Trees)**
   - Link: https://www.youtube.com/watch?v=09S0OFfBBYg
   - Time: ~30 min
   - Key takeaway: MECE (Mutually Exclusive, Collectively Exhaustive) is how consultants decompose any problem into non-overlapping, complete buckets

2. **McKinsey: Problem Solving 101**
   - Link: https://www.youtube.com/watch?v=JHw6bZCIkms
   - Time: ~15 min
   - Key takeaway: Hypothesis-driven problem solving — start with an answer, then test it

3. **The Mom Test (Rob Fitzpatrick) — Summary**
   - Link: https://www.youtube.com/watch?v=Rl-rcjPq1Hc
   - Time: ~20 min
   - Key takeaway: Clients (like users) lie about what they want. Ask about their BEHAVIOR, not their OPINIONS. "Do you use AI?" is a bad question. "Walk me through how you processed the last 10 claims" is a good one.

### MECE Applied to AI Projects

When a client says "we want AI for our business," decompose it:

```
Client's AI Opportunity
├── Data Readiness
│   ├── Data exists and is clean
│   ├── Data exists but needs cleaning
│   ├── Data needs to be collected
│   └── Data doesn't exist
├── Problem Type
│   ├── Search/retrieval (→ RAG)
│   ├── Classification (→ ML/LLM)
│   ├── Generation (→ LLM)
│   ├── Automation (→ Agents/Workflows)
│   └── Prediction (→ Traditional ML)
├── Constraints
│   ├── Regulatory (HIPAA, GDPR, DPDPA)
│   ├── Budget (one-time vs recurring)
│   ├── Timeline (weeks vs months)
│   └── Team capability (can they maintain it?)
└── Impact
    ├── Revenue impact (quantifiable?)
    ├── Cost reduction (quantifiable?)
    ├── Risk reduction (compliance, errors)
    └── Strategic positioning (competitive advantage)
```

---

## Day 3: Communication Structures

### Required Watching + Reading

4. **Pyramid Principle (Barbara Minto) — Summary**
   - Link: https://www.youtube.com/results?search_query=pyramid+principle+barbara+minto+summary
   - Time: ~20 min (pick the best summary video)
   - Key takeaway: Lead with the answer, then support with evidence. Never make someone read 3 pages to find your recommendation.

5. **Google: Technical Writing Course (Parts 1 and 2)**
   - Link: https://developers.google.com/tech-writing/one
   - Link: https://developers.google.com/tech-writing/two
   - Time: ~2 hours total
   - Key takeaway: Active voice, short sentences, one idea per paragraph. "The system processes 10K queries/day" not "Queries are being processed by the system at a volume of approximately 10K per day."

### Pyramid Principle in Practice

**Bad email to a client:**
> "We looked into several approaches for your document processing challenge. First, we explored using traditional OCR, but the accuracy was only 73%. Then we tried a RAG-based approach using LangChain and Qdrant, which improved accuracy to 91%. We also considered fine-tuning a smaller model, but your data volume was insufficient. Based on our analysis, we recommend the RAG approach."

**Good email (Pyramid Principle):**
> "We recommend a RAG-based approach for document processing — it achieves 91% accuracy vs 73% with traditional OCR. Here's why: [3 supporting points]. Next steps: [2 action items]."

---

## Day 4: AI-Specific Frameworks

### Required Reading

6. **Google People + AI Guidebook (AI Opportunity Canvas)**
   - Link: https://pair.withgoogle.com/
   - Time: ~30 min
   - Key takeaway: A structured canvas for evaluating whether AI is the right solution for a given problem

7. **Clayton Christensen: Jobs-to-be-Done Framework**
   - Link: https://www.youtube.com/watch?v=sfGtw2C95Ms
   - Time: ~20 min
   - Key takeaway: Clients don't want "AI" — they want a job done. "Help me process claims faster" is the job. AI might be the tool, or it might not.

### The FDE Delivery Lifecycle

```
PoV (Point of View)     →  "Here's the problem and here's why AI can solve it"
    ↓                        Deliverable: 1-page AI Opportunity Assessment
PoC (Proof of Concept)  →  "Here's a working prototype that proves it"
    ↓                        Deliverable: Working demo + results
MVP (Minimum Viable)    →  "Here's the smallest production-ready version"
    ↓                        Deliverable: Deployed system with monitoring
Production              →  "Here's the full system, hardened and scaled"
    ↓                        Deliverable: Production system + runbook
Iteration               →  "Here's how we improve based on real usage"
                             Deliverable: Eval reports + improvement roadmap
```

Each stage has a **go/no-go gate**. The FDE's job is to be honest at each gate: "This PoC shows the approach won't work at your scale" is a valid and valuable output.

---

## Day 5: The AI Opportunity Canvas

### Template

Use this for every new client engagement or product feature:

```markdown
# AI Opportunity Canvas

## 1. Business Problem
What specific problem are we solving? (Not "use AI" — the actual pain)

## 2. Current Process
How is this done today? What are the costs/errors/delays?

## 3. Proposed AI Solution
Which AI pattern? (RAG / Agent / ML / LLM classification / etc.)

## 4. Data Assessment
- What data exists?
- Quality? Volume? Freshness?
- Gaps?

## 5. Success Metrics
- How will we measure success? (concrete numbers)
- What's the baseline?
- What's the target?

## 6. Feasibility Assessment
- Technical complexity: Low / Medium / High
- Data readiness: Ready / Needs work / Doesn't exist
- Regulatory risk: Low / Medium / High

## 7. Cost-Benefit
- Implementation cost (one-time)
- Running cost (monthly)
- Expected savings/revenue (monthly)
- Break-even timeline

## 8. Risks
- Technical risks
- Adoption risks (will users actually use it?)
- Ethical/regulatory risks

## 9. Recommendation
Go / No-go / Need more discovery

## 10. Next Steps
If go: PoC scope and timeline
If no-go: Alternative approaches
```

---

## Day 6-7: Practice Exercise

### Deliverable: AI Transformation Assessment

Write a 2-page "AI Transformation Assessment" for this scenario:

**Client:** A mid-size Indian manufacturing company (500 employees, ₹200 Cr revenue) that makes auto parts. They supply to Hero MotoCorp and Bajaj.

**Client's Request:** "We want AI for quality control. Our rejection rate is 4.2% and we're losing ₹8 Cr annually to defects."

**Your job:** Use the frameworks from this week to:

1. **Decompose the problem** using MECE (is it a detection problem? prediction? process optimization?)
2. **Assess the AI opportunity** using the Canvas template
3. **Propose a delivery roadmap** using PoV → PoC → MVP → Production
4. **Structure the recommendation** using Pyramid Principle (lead with the answer)

This document — not a certificate — is what demonstrates FDE capability.

---

## Completion Checklist

- [ ] Can explain MECE and apply it to an AI project decomposition
- [ ] Understand Pyramid Principle and can restructure a bad email into a good one
- [ ] Filled out an AI Opportunity Canvas for a real scenario
- [ ] Know the FDE delivery lifecycle (PoV → PoC → MVP → Production)
- [ ] Wrote the manufacturing client AI Transformation Assessment
- [ ] Can explain Jobs-to-be-Done in the context of enterprise AI sales

---

## Additional Resources (Optional)

- Strategyzer: Business Model Canvas — https://www.strategyzer.com/library
- First Round Review: Discovery articles — https://review.firstround.com/
- Architecture Decision Records (ADRs) — https://adr.github.io/
- Diátaxis Documentation Framework — https://diataxis.fr/
