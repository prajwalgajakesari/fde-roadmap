# Capstone Project Ideas

> These are based on FDE Academy's actual case studies and projects. Build 1-2 of these as portfolio pieces.

---

## Tier 1: Primary Capstone (Pick One)

### FutureProof.ai — AI Career Risk Assessment
- **What:** Job title → AI replacement risk score + reasoning + upskilling recommendations
- **Stack:** Next.js + Claude API + Upstash Redis
- **FDE Skills Demonstrated:** Architecture decision, evaluation design, cost modeling, business justification
- **Status:** PRD and TRD already written. Ready for Claude Code execution.
- **Complexity:** Medium. ~4 weeks with AI-assisted development.

### Production RAG System — Document Q&A
- **What:** Upload docs → ask questions → get cited answers with hallucination checks
- **Stack:** LangGraph + NeMo Guardrails + Qdrant + Claude API
- **FDE Skills Demonstrated:** RAG architecture, evaluation (faithfulness, relevance), safety (PII, guardrails)
- **Complexity:** Medium-High. Focus on evaluation and guardrails, not just "it retrieves and answers."

---

## Tier 2: Additional Portfolio Pieces (Build If Time Permits)

### Multi-Agent Support Bot
- **What:** Route customer tickets, analyze sentiment, respond in 5+ languages
- **Stack:** CrewAI + Claude API + Semantic Router + Qdrant
- **FDE Skills Demonstrated:** Agent orchestration, multi-model routing, production monitoring
- **Maps to FDE Academy case:** Freshworks Ticket Intelligence

### Payment Fraud Detection Pipeline
- **What:** Real-time ML pipeline with <100ms latency requirement
- **Stack:** FastAPI + Redis + XGBoost/LightGBM
- **FDE Skills Demonstrated:** Traditional ML in production, latency optimization, monitoring
- **Maps to FDE Academy case:** Stripe Payment Fraud Detection

### CRM Auto-Enrichment
- **What:** Extract company data from web + meeting transcripts, auto-populate CRM
- **Stack:** Claude API + Firecrawl + PostgreSQL
- **FDE Skills Demonstrated:** Web data extraction, structured output, data pipeline reliability
- **Maps to FDE Academy case:** Salesforce CRM Auto-Enrichment

### Enterprise AI Governance Dashboard
- **What:** Track model performance, bias metrics, cost, compliance status
- **Stack:** Streamlit + PostHog + SQLite
- **FDE Skills Demonstrated:** LLMOps monitoring, governance frameworks, executive reporting
- **Unique value:** Directly usable for Finarb client deployments

---

## What Makes a Good FDE Portfolio Project

| Criterion | What It Means |
|-----------|---------------|
| **Deployed** | It runs somewhere (Vercel, Railway, AWS free tier). Not just a notebook. |
| **Evaluated** | You have an EVALUATION.md with test cases, metrics, and results |
| **Monitored** | You track cost, latency, and errors (even basic logging counts) |
| **Documented** | DECISIONS.md explains WHY you made architectural choices |
| **Business-justified** | You can explain who this is for and what value it creates |

A project with all 5 is worth more than 10 projects that are just "I built a chatbot."
