<div align="center">

# Week 2: Transformer Intuition + Embedding Spaces

![Time](https://img.shields.io/badge/Time-6--8_hours-blue?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Watching_+_Thinking-green?style=for-the-badge)
![Coding](https://img.shields.io/badge/Coding-None-lightgrey?style=for-the-badge)

**Core question:** When your AI system behaves unexpectedly, can you reason about WHY?

</div>

---

## Why This Matters

You use LLMs daily via API. But when Claude gives a weird answer, when your retrieval returns irrelevant results, when your agent hallucinates — you need the mental model to diagnose the root cause. This is not about implementing transformers. It is about building intuition that makes you a better architect and debugger.

---

## Day 1-2: How Transformers Actually Work

### Required Watching

| # | Resource | Time | Notes |
|:-:|:---------|:----:|:------|
| 1 | [Andrej Karpathy: Let's Build GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY) | ~2 hours | **Watch once. Do NOT code along.** You are absorbing the mental model, not learning PyTorch. |
| 2 | [3Blue1Brown: But What Is a GPT?](https://www.youtube.com/watch?v=wjZofJX0v4M) | ~25 min | The most visually intuitive explanation of attention and transformers |

### Mental Models to Build

After watching, you should be able to answer these:

> **Why does the model "forget" things in long conversations?**
>
> Context window limit. Old tokens get pushed out. Not a memory failure — a design constraint.

> **Why does the model sometimes confidently say wrong things?**
>
> It predicts the most likely next token given the context. "Likely" does not mean "true." The training data may have conflicting information, or the pattern it learned is subtly wrong.

> **Why does lowering temperature help for factual queries?**
>
> Lower temperature picks the highest-probability token. For facts, you want the most likely answer, not creative alternatives.

> **Why does the same prompt sometimes give different answers?**
>
> Non-zero temperature means probabilistic sampling. The model samples from a distribution, not a lookup table.

---

## Day 3-4: Embeddings — Why Retrieval Works (and Fails)

### Required Reading

| # | Resource | Time | Key Takeaway |
|:-:|:---------|:----:|:-------------|
| 3 | [Vicki Boykis: What Are Embeddings](https://vickiboykis.com/what_are_embeddings/) | ~2 hours | Embeddings are compressed representations of meaning. Similar concepts land near each other in vector space. But "similar" is defined by the training data — which means embeddings can have blind spots. |
| 4 | [Pinecone: What Are Vector Embeddings](https://www.pinecone.io/learn/vector-embeddings/) | ~20 min | Visual, practical explanation |
| 5 | [Pinecone: Why Rerankers Are Critical for RAG](https://www.pinecone.io/learn/series/rag/rerankers/) | ~20 min | Cosine similarity retrieval is fast but crude. Rerankers (cross-encoders) are slow but accurate. Production RAG needs both. |

### Retrieval Failure Taxonomy

> [!WARNING]
> These are the failure modes you will encounter in every RAG system. Know them cold.

| Failure Mode | What Happens | Root Cause | Fix |
|:-------------|:-------------|:-----------|:----|
| **Semantic gap** | Query and relevant doc use different words for the same concept | Embedding model does not capture domain synonyms | Domain-specific embedding model, or hybrid search (vector + keyword) |
| **Chunking mismatch** | Answer spans two chunks, neither alone is sufficient | Chunks too small or split at wrong boundaries | Overlapping chunks, semantic chunking, larger chunk sizes |
| **Embedding drift** | New docs do not match the distribution of indexed docs | Different writing style, new terminology | Re-embed periodically, monitor retrieval quality |
| **Needle in haystack** | Relevant info exists but is buried in a large corpus | Too many similar-but-irrelevant chunks score highly | Metadata filtering, reranking, query decomposition |
| **Wrong abstraction level** | Query is specific, retrieved docs are general (or vice versa) | Embedding model compresses specificity | Hierarchical indexing (summary to detail) |

---

## Day 5: Model Parameters — What Every Knob Does

### Required Reading

| # | Resource | Time | Focus |
|:-:|:---------|:----:|:------|
| 6 | [Anthropic: API Reference — Messages](https://docs.anthropic.com/en/api/messages) | ~15 min | temperature, top_p, top_k, max_tokens, system prompt positioning |
| 7 | [OpenAI: Text Generation Guide](https://platform.openai.com/docs/guides/text-generation) | ~15 min | Complementary perspective on the same parameters |

### Parameter Cheat Sheet

| Parameter | What It Does | When to Adjust |
|:----------|:-------------|:---------------|
| **temperature** | Controls randomness. 0 = deterministic, 1 = creative | Factual tasks: 0-0.3. Creative: 0.7-1.0. Default 1.0 is too high for most production use. |
| **top_p** | Nucleus sampling — considers only tokens within this cumulative probability | Usually leave at 1.0. Lower (0.9) to reduce rare/weird tokens. |
| **top_k** | Only consider the top K most likely tokens | Less commonly used. Lower K = more focused but less diverse. |
| **max_tokens** | Hard limit on response length | Set this explicitly. Do not let the model ramble. Production APIs should always cap this. |
| **system prompt** | Sets behavior, persona, constraints | The most powerful lever. This is where you define the entire system's behavior. |
| **stop sequences** | Tokens that terminate generation | Useful for structured output — stop at `}` for JSON, `\n\n` for single paragraphs. |

---

## Day 6: Practice — Debugging Exercise

### Deliverable: Diagnose These Failures

For each scenario, write a one-paragraph diagnosis explaining the likely root cause and how you would fix it.

<details>
<summary><strong>Scenario 1</strong></summary>

Your MotoGenie chatbot correctly answers questions about Royal Enfield bikes but gives garbage answers about KTM bikes, even though both are in your knowledge base.

> **Hint:** Think about embedding representation and how the training data might bias similarity scores.

</details>

<details>
<summary><strong>Scenario 2</strong></summary>

A Finarb banking client's document Q&A system works perfectly in testing but gives wrong answers in production. The production documents are identical to test documents.

> **Hint:** Think about what changes between test and production environments.

</details>

<details>
<summary><strong>Scenario 3</strong></summary>

Your RAG system retrieves the right documents (you verified manually) but the LLM's final answer contradicts what is in the retrieved chunks.

> **Hint:** Think about context window, prompt structure, and where the model's attention goes.

</details>

<details>
<summary><strong>Scenario 4</strong></summary>

A client complains that your AI assistant "forgets" what they said 10 messages ago in a conversation.

> **Hint:** Think about context window math — message history + system prompt + retrieved docs = how many tokens?

</details>

---

## Completion Checklist

- [ ] Watched Karpathy's GPT video (all the way through)
- [ ] Read Vicki Boykis' embeddings book (chapters 1-4)
- [ ] Can explain why cosine similarity alone is not sufficient for production RAG
- [ ] Understand all 6 model parameters and when to adjust them
- [ ] Completed the 4 debugging scenarios
- [ ] Can reason about transformer behavior without looking at code

---

<details>
<summary><strong>Additional Resources (Optional)</strong></summary>

| Resource | Link |
|:---------|:-----|
| Jay Alammar: The Illustrated Transformer | https://jalammar.github.io/illustrated-transformer/ |
| Lilian Weng: Attention? Attention! | https://lilianweng.github.io/posts/2018-06-24-attention/ |
| Hugging Face MTEB Leaderboard | https://huggingface.co/spaces/mteb/leaderboard |
| Andrej Karpathy: Intro to Large Language Models (1hr) | https://www.youtube.com/watch?v=zjkBMFhNj_g |

</details>
