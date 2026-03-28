<div align="center">

# FDE Self-Study Roadmap

### 6 Weeks to Forward Deployed Engineer

![Duration](https://img.shields.io/badge/Duration-6_Weeks-blue?style=for-the-badge)
![Hours](https://img.shields.io/badge/Total_Hours-50--60-green?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-brightgreen?style=for-the-badge)
![Artifacts](https://img.shields.io/badge/Portfolio_Artifacts-13-orange?style=for-the-badge)

Reverse-engineered from [FDE Academy PGP](https://fde.academy/) (32 weeks, INR 2.5L+) and [IIT Roorkee PG Certificate in Forward Deployed AI Engineering](https://futurense.com/iit-roorkee/pg-certificate-in-forward-deployed-ai-engineering).

Trimmed for experienced engineers who already have production Python, SQL, cloud, APIs, and prompt engineering down. **Only the gaps. Zero fluff. Zero cost.**

</div>

---

## Why This Exists

FDE Academy charges INR 2.5L+ for 32 weeks. Around 90% of that is implementation work that AI tools now handle. This repo extracts the **10% that actually matters** — the judgment, frameworks, and thinking patterns that AI can't replace — and maps them to free resources.

> [!IMPORTANT]
> This is not a coding bootcamp. Weeks 1-5 are pure reading, writing, and thinking. The only code you write is in Week 6 when you ship a real product. The deliverables are documents, frameworks, and decisions — the actual output of FDE work.

---

## Coverage

<details>
<summary><strong>What you will learn</strong></summary>

| Area | What It Covers |
|:-----|:---------------|
| **Architectural Decisions** | RAG vs agents vs fine-tuning vs traditional ML — when to pick what |
| **Transformer Intuition** | Why things break, not how to code them |
| **Evaluation Design** | Proving your AI system works, not just hoping |
| **Production Failures** | The 12 patterns that break at 3 AM |
| **Consulting Frameworks** | MECE, Pyramid Principle, AI Opportunity Canvas, JTBD |
| **AI Governance** | EU AI Act, NIST AI RMF, India DPDPA — enough to advise clients |

</details>

<details>
<summary><strong>What is skipped (you already know or AI handles)</strong></summary>

| Area | Why Skipped |
|:-----|:------------|
| Python, SQL, Git, Docker, cloud | Daily production use |
| API design, microservices, DB architecture | Existing experience |
| Prompt engineering fundamentals | Already advanced |
| LangChain / LangGraph / CrewAI implementation | AI writes this code |
| Vector DB setup, guardrails config, fine-tuning notebooks | AI implements, you architect |
| Any "follow along and type this code" content | Zero value for your level |

</details>

---

## Weekly Plan

| Week | Topic | Hours | Format | Key Deliverable |
|:----:|:------|:-----:|:------:|:----------------|
| **1** | [Architectural Decision Frameworks](weeks/week-1-architecture.md) | 8-10 | Reading + Writing | 3 AI Approach Recommendations |
| **2** | [Transformer Intuition + Embeddings](weeks/week-2-transformers.md) | 6-8 | Watching + Thinking | 4 Debugging Scenario Analyses |
| **3** | [Evaluation Design](weeks/week-3-evaluation.md) | 8-10 | Reading + Designing | FutureProof.ai Evaluation Plan |
| **4** | [Production Failures + Monitoring](weeks/week-4-production.md) | 8-10 | Reading + Designing | MotoGenie Monitoring Architecture |
| **5** | [Consulting Frameworks](weeks/week-5-consulting.md) | 6-8 | Videos + Practice | Manufacturing Client AI Assessment |
| **6** | [Governance + Capstone](weeks/week-6-governance-capstone.md) | 12-15 | Reading + Building | FutureProof.ai (deployed + 4 docs) |

---

## Repository Structure

```
fde-roadmap/
├── README.md                              You are here
├── progress.md                            Track your learning
├── weeks/
│   ├── week-1-architecture.md             Architectural decision frameworks
│   ├── week-2-transformers.md             Transformer intuition and embeddings
│   ├── week-3-evaluation.md               Evaluation design
│   ├── week-4-production.md               Production failures and monitoring
│   ├── week-5-consulting.md               Consulting frameworks
│   └── week-6-governance-capstone.md      Governance and capstone project
└── reference/
    ├── fde-academy-full-syllabus.md       Complete FDE Academy curriculum
    ├── capstone-ideas.md                  Portfolio project ideas
    └── tool-bookmarks.md                  Tools to look up when needed
```

---

## How to Use This

> [!TIP]
> **Go week by week.** Each file in `weeks/` is self-contained with resources, study notes, and a practice exercise. Use `reference/` only when building something. Track progress in [`progress.md`](progress.md).

1. Read the week's material and complete the required readings
2. Do the practice exercise — it produces a real portfolio artifact
3. Check off items in `progress.md`
4. Move to the next week

> [!CAUTION]
> Do not skip the exercises. The readings build understanding, but the exercises produce the portfolio artifacts that demonstrate FDE capability. A certificate proves you paid tuition. These artifacts prove you can do the work.

---

## Curriculum Coverage Map

| FDE Academy Total Topics | Count |
|:-------------------------|------:|
| Already know (skip) | ~22 (55%) |
| Covered in this 6-week plan | ~14 (35%) |
| Reference only (AI implements) | ~6 (10%) |

See [`reference/fde-academy-full-syllabus.md`](reference/fde-academy-full-syllabus.md) for the full mapping.

---

## License

Personal learning roadmap. Free to use, share, and modify. No affiliation with FDE Academy or Futurense.

---

<div align="center">

![Built](https://img.shields.io/badge/Built-March_2026-333333?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Pure_Markdown-333333?style=flat-square)

</div>
