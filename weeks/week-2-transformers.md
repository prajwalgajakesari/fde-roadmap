# Week 2: Transformer Intuition + Embedding Spaces

> **Time:** 6-8 hours  
> **Format:** Watching + thinking (one optional notebook)  
> **Core question:** When your AI system behaves unexpectedly, can you reason about WHY?

---

## Why This Matters

You use LLMs daily via API. But when Claude gives a weird answer, when your retrieval returns irrelevant results, when your agent hallucinates — you need the mental model to diagnose the root cause. This isn't about implementing transformers. It's about building intuition that makes you a better architect and debugger.

---

## Day 1-2: How Transformers Actually Work

### Required Watching

1. **Andrej Karpathy: Let's Build GPT from Scratch**
   - Link: https://www.youtube.com/watch?v=kCc8FmEb1nY
   - Time: ~2 hours
   - **Watch once. Do NOT code along.** You're absorbing the mental model, not learning PyTorch.
   - Key takeaways:
     - Attention is just weighted averaging — tokens "look at" other tokens to decide what's relevant
     - The model predicts the next token, always — even when it seems like it's "reasoning"
     - Context window = the model's working memory. Everything outside it doesn't exist
     - Temperature = randomness in token selection. High = creative/unpredictable. Low = deterministic

2. **3Blue1Brown: But What Is a GPT? (Visual Intro to Transformers)**
   - Link: https://www.youtube.com/watch?v=wjZofJX0v4M
   - Time: ~25 min
   - The most visually intuitive explanation of attention and transformers

### Mental Models to Build

After watching, you should be able to answer:

- **Why does the model "forget" things in long conversations?**
  → Context window limit. Old tokens get pushed out. Not a memory failure — a design constraint.

- **Why does the model sometimes confidently say wrong things?**
  → It predicts the most likely next token given the context. "Likely" ≠ "true." The training data may have conflicting information, or the pattern it learned is subtly wrong.

- **Why does lowering temperature help for factual queries?**
  → Lower temperature picks the highest-probability token. For facts, you want the most likely answer, not creative alternatives.

- **Why does the same prompt sometimes give different answers?**
  → Non-zero temperature means probabilistic sampling. The model samples from a distribution, not a lookup table.

---

## Day 3-4: Embeddings — Why Retrieval Works (and Fails)

### Required Reading

3. **Vicki Boykis: What Are Embeddings**
   - Link: https://vickiboykis.com/what_are_embeddings/
   - Time: ~2 hours (it's a free ebook, read chapters 1-4)
   - Key takeaway: Embeddings are compressed representations of meaning. Similar concepts land near each other in vector space. But "similar" is defined by the training data — which means embeddings can have blind spots.

4. **Pinecone: What Are Vector Embeddings**
   - Link: https://www.pinecone.io/learn/vector-embeddings/
   - Time: ~20 min
   - Visual, practical explanation

5. **Pinecone: Why Rerankers Are Critical for RAG**
   - Link: https://www.pinecone.io/learn/series/rag/rerankers/
   - Time: ~20 min
   - Key takeaway: Cosine similarity retrieval (the default) is fast but crude. Rerankers (cross-encoders) are slow but accurate. Production RAG needs both.

### Why Retrieval Fails — Failure Taxonomy

| Failure Mode | What Happens | Root Cause | Fix |
|-------------|-------------|------------|-----|
| Semantic gap | Query and relevant doc use different words for the same concept | Embedding model doesn't capture domain synonyms | Use domain-specific embedding model, or add keyword search (hybrid) |
| Chunking mismatch | Answer spans two chunks, neither chunk alone is sufficient | Chunks are too small or split at wrong boundaries | Overlapping chunks, semantic chunking, or larger chunk sizes |
| Embedding drift | New docs don't match the distribution of indexed docs | Different writing style, new terminology | Re-embed periodically, monitor retrieval quality |
| Needle in haystack | Relevant info exists but is buried in a large corpus | Too many similar-but-irrelevant chunks score highly | Metadata filtering, reranking, query decomposition |
| Wrong abstraction level | Query is specific, retrieved docs are general (or vice versa) | Embedding model compresses specificity | Hierarchical indexing (summary → detail) |

---

## Day 5: Model Parameters — What Every Knob Does

### Required Reading

6. **Anthropic: API Reference — Messages**
   - Link: https://docs.anthropic.com/en/api/messages
   - Time: ~15 min
   - Focus on: temperature, top_p, top_k, max_tokens, system prompt positioning

7. **OpenAI: Text Generation (Parameter Guide)**
   - Link: https://platform.openai.com/docs/guides/text-generation
   - Time: ~15 min
   - Complementary perspective on the same parameters

### Parameter Cheat Sheet

| Parameter | What It Does | When to Adjust |
|-----------|-------------|----------------|
| **temperature** | Controls randomness. 0 = deterministic, 1 = creative | Factual tasks → 0-0.3. Creative → 0.7-1.0. Default 1.0 is too high for most production use |
| **top_p** | Nucleus sampling — considers only tokens within this cumulative probability | Usually leave at 1.0. Lower (0.9) to reduce rare/weird tokens |
| **top_k** | Only consider the top K most likely tokens | Less commonly used. Lower K = more focused but less diverse |
| **max_tokens** | Hard limit on response length | Set this explicitly. Don't let the model ramble. Production APIs should always cap this |
| **system prompt** | Sets behavior, persona, constraints | The most powerful lever. This is where you define the entire system's behavior |
| **stop sequences** | Tokens that terminate generation | Useful for structured output — stop at `}` for JSON, `\n\n` for single paragraphs |

---

## Day 6: Practice — Debugging Exercise

### Exercise: Diagnose These Failures

For each scenario, write a one-paragraph diagnosis explaining the likely root cause and how you'd fix it:

**Scenario 1:** Your MotoGenie chatbot correctly answers questions about Royal Enfield bikes but gives garbage answers about KTM bikes, even though both are in your knowledge base.
> Hint: Think about embedding representation and how the training data might bias similarity scores.

**Scenario 2:** A Finarb banking client's document Q&A system works perfectly in testing but gives wrong answers in production. The production documents are identical to test documents.
> Hint: Think about what changes between test and production environments.

**Scenario 3:** Your RAG system retrieves the right documents (you verified manually) but the LLM's final answer contradicts what's in the retrieved chunks.
> Hint: Think about context window, prompt structure, and where the model's attention goes.

**Scenario 4:** A client complains that your AI assistant "forgets" what they said 10 messages ago in a conversation.
> Hint: Think about context window math — message history + system prompt + retrieved docs = how many tokens?

---

## Completion Checklist

- [ ] Watched Karpathy's GPT video (all the way through)
- [ ] Read Vicki Boykis' embeddings book (chapters 1-4)
- [ ] Can explain why cosine similarity alone isn't sufficient for production RAG
- [ ] Understand all 6 model parameters and when to adjust them
- [ ] Completed the 4 debugging scenarios
- [ ] Can reason about transformer behavior without looking at code

---

## Additional Resources (Optional)

- Jay Alammar: The Illustrated Transformer — https://jalammar.github.io/illustrated-transformer/
- Lilian Weng: Attention? Attention! — https://lilianweng.github.io/posts/2018-06-24-attention/
- Hugging Face MTEB Leaderboard (compare embedding models) — https://huggingface.co/spaces/mteb/leaderboard
- Andrej Karpathy: Intro to Large Language Models (1hr overview) — https://www.youtube.com/watch?v=zjkBMFhNj_g
