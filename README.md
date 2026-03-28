# FDE Self-Study Roadmap — 6 Weeks to Forward Deployed Engineer

> Reverse-engineered from [FDE Academy PGP](https://fde.academy/) (32-week, ₹2.5L+) and [IIT Roorkee PG Certificate in Forward Deployed AI Engineering](https://futurense.com/iit-roorkee/pg-certificate-in-forward-deployed-ai-engineering).
>
> Trimmed for experienced engineers who already have production Python, SQL, cloud, APIs, and prompt engineering down. Only the gaps. Zero fluff. Zero cost.

---

## Why This Exists

FDE Academy charges ₹2.5L+ for 32 weeks. ~90% of that is implementation work that AI tools now handle. This repo extracts the **10% that actually matters** — the judgment, frameworks, and thinking patterns that AI can't replace — and maps them to free resources.

**Total time:** ~50-60 hours over 6 weeks  
**Total cost:** ₹0

---

## What's Covered (and What's Skipped)

### ✅ You'll Learn
- Architectural decision-making (RAG vs agents vs fine-tuning vs traditional ML)
- Transformer & embedding intuition (why things break, not how to code them)
- Evaluation design (proving your AI system works, not just hoping)
- Production failure patterns (what breaks at 3 AM)
- Consulting frameworks (MECE, Pyramid Principle, AI Opportunity Canvas)
- AI governance awareness (EU AI Act, NIST, DPDPA)

### ⏭️ Skipped (You Already Know or AI Handles)
- Python, SQL, Git, Docker, cloud basics
- API design, microservices, database architecture
- Prompt engineering fundamentals
- LangChain/LangGraph/CrewAI implementation (AI writes this)
- Vector DB setup, guardrails config, fine-tuning notebooks
- Any "follow along and type this code" content

---

## Repository Structure

```
fde-roadmap/
├── README.md                          ← You are here
├── weeks/
│   ├── week-1-architecture.md         ← Architectural decision frameworks
│   ├── week-2-transformers.md         ← Transformer intuition & embeddings
│   ├── week-3-evaluation.md           ← Evaluation design
│   ├── week-4-production.md           ← Production failures & monitoring
│   ├── week-5-consulting.md           ← Consulting frameworks
│   └── week-6-governance-capstone.md  ← Governance + ship your capstone
├── reference/
│   ├── tool-bookmarks.md              ← Tools to look up when needed (not study)
│   ├── capstone-ideas.md              ← Portfolio project ideas
│   └── fde-academy-full-syllabus.md   ← Complete FDE Academy curriculum (for reference)
└── progress.md                        ← Track your learning
```

---

## Weekly Plan

| Week | Topic | Hours | Folder |
|------|-------|-------|--------|
| 1 | [Architectural Decision Frameworks](weeks/week-1-architecture.md) | 8-10 | Reading + writing |
| 2 | [Transformer Intuition + Embeddings](weeks/week-2-transformers.md) | 6-8 | Watching + thinking |
| 3 | [Evaluation Design](weeks/week-3-evaluation.md) | 8-10 | Reading + designing |
| 4 | [Production Failures + Monitoring](weeks/week-4-production.md) | 8-10 | Reading + designing |
| 5 | [Consulting Frameworks](weeks/week-5-consulting.md) | 6-8 | Videos + practice |
| 6 | [Governance + Ship Capstone](weeks/week-6-governance-capstone.md) | 12-15 | Reading + building |

---

## How to Use This Repo

1. **Go week by week.** Each file in `weeks/` is self-contained with resources, study notes, and a practice exercise.
2. **Don't code.** Weeks 1-5 are about building mental models. The only coding happens in Week 6 (capstone).
3. **Do the exercises.** Each week has a practice exercise that produces a real artifact — an architecture doc, eval plan, or client assessment. These ARE your portfolio.
4. **Use `reference/`** only when you're building something and need to look up a specific tool or pattern.
5. **Track progress** in `progress.md`.

---

## License

This is a personal learning roadmap. Free to use, share, and modify. No affiliation with FDE Academy or Futurense.

---

*Built March 2026 using Claude*
