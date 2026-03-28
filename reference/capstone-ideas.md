<div align="center">

# Capstone Project Ideas

![Tier 1](https://img.shields.io/badge/Tier_1-Primary_Capstone-blue?style=flat-square)
![Tier 2](https://img.shields.io/badge/Tier_2-Additional_Pieces-purple?style=flat-square)

</div>

> [!NOTE]
> Based on FDE Academy's actual case studies and projects. Build 1-2 of these as portfolio pieces.

---

## Tier 1: Primary Capstone (Pick One)

### FutureProof.ai — AI Career Risk Assessment

| Detail | Value |
|:-------|:------|
| **What** | Job title input produces AI replacement risk score + reasoning + upskilling recommendations |
| **Stack** | Next.js + Claude API + Upstash Redis |
| **FDE Skills** | Architecture decision, evaluation design, cost modeling, business justification |
| **Status** | PRD and TRD already written. Ready for Claude Code execution. |
| **Complexity** | Medium. ~4 weeks with AI-assisted development. |

### Production RAG System — Document Q&A

| Detail | Value |
|:-------|:------|
| **What** | Upload docs, ask questions, get cited answers with hallucination checks |
| **Stack** | LangGraph + NeMo Guardrails + Qdrant + Claude API |
| **FDE Skills** | RAG architecture, evaluation (faithfulness, relevance), safety (PII, guardrails) |
| **Complexity** | Medium-High. Focus on evaluation and guardrails, not just retrieval. |

---

## Tier 2: Additional Portfolio Pieces

> Build these if time permits. Each maps to a real FDE Academy case study.

<details>
<summary><strong>Multi-Agent Support Bot</strong></summary>

| Detail | Value |
|:-------|:------|
| **What** | Route customer tickets, analyze sentiment, respond in 5+ languages |
| **Stack** | CrewAI + Claude API + Semantic Router + Qdrant |
| **FDE Skills** | Agent orchestration, multi-model routing, production monitoring |
| **Maps to** | Freshworks Ticket Intelligence (FDE Academy case) |

</details>

<details>
<summary><strong>Payment Fraud Detection Pipeline</strong></summary>

| Detail | Value |
|:-------|:------|
| **What** | Real-time ML pipeline with sub-100ms latency requirement |
| **Stack** | FastAPI + Redis + XGBoost/LightGBM |
| **FDE Skills** | Traditional ML in production, latency optimization, monitoring |
| **Maps to** | Stripe Payment Fraud Detection (FDE Academy case) |

</details>

<details>
<summary><strong>CRM Auto-Enrichment</strong></summary>

| Detail | Value |
|:-------|:------|
| **What** | Extract company data from web + meeting transcripts, auto-populate CRM |
| **Stack** | Claude API + Firecrawl + PostgreSQL |
| **FDE Skills** | Web data extraction, structured output, data pipeline reliability |
| **Maps to** | Salesforce CRM Auto-Enrichment (FDE Academy case) |

</details>

<details>
<summary><strong>Enterprise AI Governance Dashboard</strong></summary>

| Detail | Value |
|:-------|:------|
| **What** | Track model performance, bias metrics, cost, compliance status |
| **Stack** | Streamlit + PostHog + SQLite |
| **FDE Skills** | LLMOps monitoring, governance frameworks, executive reporting |
| **Unique value** | Directly usable for Finarb client deployments |

</details>

---

## What Makes a Good FDE Portfolio Project

> [!IMPORTANT]
> A project with all 5 criteria below is worth more than 10 projects that are just "I built a chatbot."

| Criterion | What It Means |
|:----------|:--------------|
| **Deployed** | It runs somewhere — Vercel, Railway, AWS free tier. Not just a notebook. |
| **Evaluated** | You have an EVALUATION.md with test cases, metrics, and results. |
| **Monitored** | You track cost, latency, and errors. Even basic logging counts. |
| **Documented** | DECISIONS.md explains WHY you made architectural choices. |
| **Business-justified** | You can explain who this is for and what value it creates. |
