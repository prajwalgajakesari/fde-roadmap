# Week 3: Evaluation — Knowing When Your AI System Is Lying

> **Time:** 8-10 hours  
> **Format:** Reading + designing (zero coding)  
> **Core question:** How do you PROVE to a client that your AI system works reliably?

---

## Why This Matters

Every demo works. Every PoC impresses. Then it hits production and hallucinate patient data, misclassifies fraud, or gives confidently wrong career advice. The difference between an engineer who demos AI and an FDE who deploys AI is **evaluation design**.

You don't need to learn the Ragas API (Claude Code writes that). You need to understand what to measure, why, and what "good enough" means.

---

## Day 1-2: Evaluation Fundamentals

### Required Reading

1. **Hamel Husain: Your AI Product Needs Evals**
   - Link: https://hamel.dev/blog/posts/evals/
   - Time: ~45 min
   - THE definitive article on LLM evaluation. Read this first.
   - Key takeaways:
     - Evals are not optional — they're the foundation of iterating on AI products
     - Start with manual evals (human review), then automate
     - Your eval set should represent real production queries, not synthetic ones

2. **Anthropic: Evaluating AI Models**
   - Link: https://docs.anthropic.com/en/docs/build-with-claude/develop-tests
   - Time: ~20 min
   - How to design test cases for LLM-powered systems

3. **Jason Wei (Google): What Makes Good Evals**
   - Link: https://www.jasonwei.net/blog/evals
   - Time: ~20 min
   - Key insight: Bad evals are worse than no evals — they give false confidence

### The Eval Hierarchy

```
Level 1: Vibes ("it seems to work")
    ↓ ← Most people stop here. Don't.
Level 2: Manual Review (human judges sample outputs)
    ↓
Level 3: Automated Metrics (BLEU, ROUGE, exact match)
    ↓
Level 4: LLM-as-Judge (use a stronger model to evaluate a weaker one)
    ↓
Level 5: Domain-Expert Evaluation (SMEs rate on rubrics)
    ↓
Level 6: A/B Testing in Production (real user behavior as signal)
    ↓
Level 7: Continuous Monitoring (eval metrics tracked over time, regressions caught)
```

For most Finarb client deployments, you need at least Level 4 before go-live, and Level 7 after.

---

## Day 3-4: RAG Evaluation Metrics

### Required Reading

4. **Ragas Documentation: Metrics**
   - Link: https://docs.ragas.io/en/stable/concepts/metrics/
   - Time: ~30 min
   - Read for understanding the CONCEPTS, not the API calls

5. **LangChain: Evaluating RAG Pipelines**
   - Link: https://python.langchain.com/docs/tutorials/rag/#evaluation
   - Time: ~20 min

### RAG Metrics Explained (Plain English)

| Metric | What It Measures | Plain English | When It's Low |
|--------|-----------------|---------------|---------------|
| **Faithfulness** | Does the answer only use info from retrieved docs? | "Is the model making stuff up or sticking to the sources?" | Model is hallucinating — adding info not in the retrieved context |
| **Answer Relevancy** | Does the answer address the question? | "Did it actually answer what was asked?" | Model is going off-topic or giving generic responses |
| **Context Precision** | Are the retrieved docs actually relevant? | "Did the retriever find the right stuff?" | Retriever is pulling irrelevant documents — chunking/embedding problem |
| **Context Recall** | Did the retriever find ALL relevant docs? | "Did we miss any important sources?" | Relevant docs exist but weren't retrieved — need better search |
| **Answer Correctness** | Is the final answer factually correct? | "Is the answer actually right?" | End-to-end failure — could be retrieval, generation, or both |

### Key Insight

**You evaluate the retriever and the generator SEPARATELY.** If your answer is wrong, you need to know: did it retrieve the wrong docs (retriever problem) or did it have the right docs but generated a wrong answer anyway (generator problem)? These have completely different fixes.

---

## Day 5: LLM-as-Judge Patterns

### Required Reading

6. **Anthropic Cookbook: Evaluation Patterns**
   - Link: https://github.com/anthropics/anthropic-cookbook
   - Time: ~30 min (search for eval-related notebooks)

7. **Shreya Shankar: Rethinking LLM Evaluation**
   - Link: https://shreya-shankar.com/
   - Time: ~30 min (read 2-3 relevant blog posts)
   - Key insight: LLM-as-judge is powerful but has systematic biases (verbosity bias, position bias, self-preference bias)

8. **Braintrust AI Blog**
   - Link: https://www.braintrustdata.com/blog
   - Time: ~20 min (read 2-3 recent posts)
   - Practical eval patterns from a company built around this problem

### LLM-as-Judge Design Pattern

```
System Prompt for Judge:
"You are an expert evaluator. Given a question, retrieved context, 
and generated answer, rate the answer on:
1. Faithfulness (1-5): Does it only use info from the context?
2. Completeness (1-5): Does it fully answer the question?
3. Clarity (1-5): Is it clearly written and well-structured?

For each criterion, provide a score and a one-sentence justification.
Output as JSON."

Key design decisions:
- Use a STRONGER model as judge (Opus judging Sonnet outputs)
- Provide clear rubrics (not "is this good?" but "does it cite sources?")
- Include negative examples in the rubric
- Run judge on a sample (100-500 examples), not the entire dataset
- Track inter-rater reliability if using multiple judges
```

### Pitfalls of LLM-as-Judge

| Bias | What Happens | Mitigation |
|------|-------------|------------|
| Verbosity bias | Longer answers get higher scores | Include "conciseness" as a criterion |
| Position bias | First option in a comparison is favored | Randomize option order |
| Self-preference | Model prefers outputs from the same model family | Use a different model family as judge |
| Sycophancy | Judge agrees with the answer being evaluated | Give the judge explicit permission to be critical |

---

## Day 6-7: Practice Exercise

### Deliverable: Evaluation Plan for FutureProof.ai

Write a 2-page evaluation plan for FutureProof.ai (AI career risk assessment tool). Use this template:

```markdown
# Evaluation Plan: FutureProof.ai

## 1. What We're Evaluating
- Input: Job title + optional context
- Output: AI replacement risk score (0-100) + reasoning + upskilling recommendations

## 2. Ground Truth Strategy
- How do you define "correct" for a career risk score?
- What's your source of truth? (BLS data? Expert panel? Historical automation data?)
- How do you handle subjectivity? (reasonable people might disagree on risk scores)

## 3. Eval Dataset
- Size: How many test cases?
- Coverage: Which job categories? Which edge cases?
- Source: How are test cases generated?

## 4. Metrics
- Primary: [What metric matters most?]
- Secondary: [Supporting metrics]
- Guardrails: [What must NEVER happen? e.g., offensive output, PII leakage]

## 5. Automated Evaluation
- Which metrics can be automated?
- LLM-as-judge setup (which model, what rubric?)

## 6. Human Evaluation
- Who reviews? (career counselors? HR professionals?)
- How many examples per reviewer?
- What rubric do they use?

## 7. Regression Testing
- How do you catch regressions when you update prompts?
- What's your test suite?
- CI/CD integration plan?

## 8. Production Monitoring
- What metrics are tracked live?
- What triggers an alert?
- How often do you re-run evals on production traffic?
```

---

## Completion Checklist

- [ ] Read Hamel Husain's eval article (the most important reading this week)
- [ ] Can explain all 5 RAG metrics in plain English
- [ ] Understand LLM-as-judge pattern including its biases
- [ ] Can distinguish retriever failures from generator failures
- [ ] Wrote FutureProof.ai evaluation plan
- [ ] Understand the eval hierarchy (vibes → continuous monitoring)

---

## Additional Resources (Optional)

- Confident AI: DeepEval documentation — https://docs.confident-ai.com/
- EleutherAI: LM Evaluation Harness — https://github.com/EleutherAI/lm-evaluation-harness
- LMSYS Chatbot Arena (how models are compared) — https://chat.lmsys.org/
- Hamel Husain: Creating a LLM-as-Judge That Drives Real Improvement — https://hamel.dev/blog/posts/llm-judge/
