# Maximal Marginal Relevance

Parent: [[../FULL TEXT SEARCH]] | Related: [[RRF]] | [[RSF]] | [[../HyDE]]

## What MMR Solves — and Why It's Not Really "Fusion"

MMR is filed under fusion strategies in most IR notes, but it's solving a different problem from [[RRF]] and [[RSF]]:

- RRF / RSF: *"I have N ranked lists. Combine them into one."*
- MMR: *"I have one ranked list. Re-order it to remove redundancy."*

Both address "the top results are wrong," but for different reasons. RRF/RSF fix **single-retriever blind spots** by combining retrievers. MMR fixes **single-list redundancy** — the top-5 are all near-duplicates of each other and the user can't see anything new.

The reason it lives next to fusion strategies: in RAG and hybrid-search pipelines, MMR is almost always the **post-fusion diversification step**. You fuse with RRF, then diversify the top-K with MMR before returning them to the LLM or user.

## The Core Idea

The greedy retrieval ranking is:
```
score(d) = relevance(d, query)
```

This rewards relevance, but says nothing about whether you've already returned a doc that says the same thing. So your top-5 ends up being five paraphrases of one document, all from the same source.

MMR redefines selection as:
```
score(d) = λ · relevance(d, query) − (1 − λ) · max_{d' ∈ S} similarity(d, d')
```

where `S` is the set of documents already selected. You **iteratively pick the doc that maximizes this** until you have K docs.

- `λ = 1.0` → pure relevance (back to greedy ranking, no diversity).
- `λ = 0.0` → pure diversity (results are maximally different from each other, ignoring the query).
- `λ = 0.5–0.7` → typical sweet spot for RAG and search UIs.

`similarity(d, d')` is usually **cosine similarity** of the same embeddings used for retrieval. If you have only a lexical retriever, you can use Jaccard over n-grams or BM25 between docs, but cosine on dense embeddings is by far the most common.

## The Algorithm Step by Step

```
Input:  ranked candidate set R (top 50–200 from retriever / fusion)
        query embedding q
        embeddings for all d ∈ R
        K (final result size), λ
Output: ordered selection S of size K

S ← []
while |S| < K:
    best ← null
    best_score ← −∞
    for d in R \ S:
        rel  = cosine(d, q)
        red  = max(cosine(d, d') for d' in S) if S else 0
        mmr  = λ * rel − (1 − λ) * red
        if mmr > best_score:
            best_score = mmr
            best = d
    S.append(best)
return S
```

Complexity: `O(K · |R|)` similarity computations, all of which are dot products over already-cached embeddings. Cheap.

## Worked Example

Query: *"how does TLS handshake work"*. Top candidates after retrieval, all relevant:

| Doc | Topic | rel(d, q) |
|-----|-------|-----------|
| D1  | TLS 1.3 handshake step-by-step | 0.92 |
| D2  | TLS 1.3 handshake (different blog, same content) | 0.91 |
| D3  | TLS 1.2 vs 1.3 handshake comparison | 0.88 |
| D4  | What is mutual TLS / mTLS | 0.84 |
| D5  | TLS handshake performance optimization | 0.82 |

**Greedy top-3 (no MMR):** D1, D2, D3 — two near-duplicates and a comparison of the same thing. The user/LLM gets minimal new information from D2.

**MMR with λ=0.6:**

Round 1 — `S = []`. Highest rel wins: pick **D1** (0.92).

Round 2 — for each remaining doc compute `0.6·rel − 0.4·sim(d, D1)`:
- D2: `0.6·0.91 − 0.4·0.95 = 0.546 − 0.380 = 0.166`
- D3: `0.6·0.88 − 0.4·0.70 = 0.528 − 0.280 = 0.248`
- D4: `0.6·0.84 − 0.4·0.45 = 0.504 − 0.180 = 0.324`  ← winner
- D5: `0.6·0.82 − 0.4·0.55 = 0.492 − 0.220 = 0.272`

Pick **D4** — slightly less relevant but covers a different aspect (mTLS).

Round 3 — `S = [D1, D4]`. For each remaining, take *max* sim against both:
- D2: `0.6·0.91 − 0.4·max(0.95, 0.40) = 0.546 − 0.380 = 0.166`
- D3: `0.6·0.88 − 0.4·max(0.70, 0.35) = 0.528 − 0.280 = 0.248`
- D5: `0.6·0.82 − 0.4·max(0.55, 0.50) = 0.492 − 0.220 = 0.272`  ← winner

Pick **D5**.

**MMR top-3:** D1, D4, D5 → handshake, mTLS variant, performance. The LLM now has three genuinely different angles to draw from.

## Why MMR Matters in RAG

RAG context windows are expensive and bounded. Five chunks that all say the same thing waste tokens and *reduce* answer quality because:

1. **Redundancy displaces coverage.** If chunks 1–5 are paraphrases of each other and the answer needs information that exists only in chunk 7, the LLM never sees it.
2. **LLMs over-weight repetition.** If three chunks repeat the same incorrect fact, the model treats it as "confirmed by multiple sources" and produces a confident wrong answer.
3. **User-facing search UIs have the same problem in a different shape:** ten near-duplicate hits feel like the search is broken, even if they're all relevant.

MMR is the standard cheap fix. Cost: one extra similarity matrix over the top-K. Benefit: measurable lift on retrieval recall *of distinct facts* (not raw recall@K, which actually drops slightly — that's fine and expected).

## Choosing λ

| λ | Effect | Use when |
|---|--------|----------|
| 0.9–1.0 | Almost no diversity | Single-fact lookups, code search ("find this function") |
| 0.7 | Light diversification | General RAG, default for most LangChain/LlamaIndex configs |
| 0.5 | Balanced | Multi-faceted Q&A, exploratory search |
| 0.3 | Heavy diversification | Survey-style queries ("what are the approaches to X") |
| 0.0 | Pure diversity | You only need this for clustering, not retrieval |

**Practical tip:** if your retriever is already strong (modern dense + reranker), use λ ≥ 0.7. MMR's cost is mostly avoiding embarrassment from near-duplicates, not making lukewarm results good.

## Where MMR Fits in a Hybrid Pipeline

Typical production pipeline:

```
Query
  │
  ├─► BM25 retriever  ──► top-100
  │
  └─► Dense retriever ──► top-100
                        │
                        ▼
                 RRF fusion ──► top-50
                        │
                        ▼
                Cross-encoder rerank ──► top-20
                        │
                        ▼
                       MMR ──► top-K (5–8) for LLM context
```

MMR is the **last step** because:
1. It needs the *best* relevance signal as input (so put it after the reranker).
2. Diversification destroys some signal; you want to apply it once, late, after relevance has been maximized.

## Common Mistakes

❌ **Running MMR on the full corpus.** It's `O(K · |R|)` — fine for `|R|=200`, terrible for `|R|=1M`. Always pre-filter to top-K candidates first.

❌ **Using a different embedding for MMR than for retrieval.** The doc-doc similarity must be in the same semantic space the retriever used, or "diversity" is being measured in the wrong space.

❌ **Setting λ=0.5 by default and never tuning.** Half the time this hurts because you're sacrificing relevance you didn't need to. Default to 0.7 unless you observe duplicate problems.

❌ **MMR before reranking.** This wastes compute (the reranker re-orders your already-diversified list, undoing the work) and degrades final quality.

❌ **Not deduplicating exact / near-exact matches first.** MMR is for *semantic* diversity; if doc A and doc A' are 99% character-identical (chunked from the same source), drop one before MMR. Otherwise λ has to do too much work.

## MMR vs. Other Diversification Approaches

| Method | Idea | Tradeoff |
|--------|------|----------|
| **MMR** | Greedy: pick relevant, penalize similar to already-picked | Simple, fast, no training. Greedy can miss globally-better sets. |
| **xQuAD / aspects** | Diversify over query *aspects/sub-intents* | More principled when aspects are known; needs aspect modeler |
| **DPP (Determinantal Point Processes)** | Probabilistic model that explicitly favors diverse sets | Better global solutions; heavier math, harder to tune |
| **Cluster-then-pick** | Cluster top-K, pick centroid of each cluster | Coarse but predictable; bad when clusters are imbalanced |
| **Cross-encoder reranker w/ list-aware loss** | Train a model that scores *sets* not docs | Best quality if you have data; expensive |

For 95% of RAG/search use cases, MMR is the right answer because it's parameter-light, fast, and gets most of the benefit.

## Implementation References

- LangChain: `vectorstore.max_marginal_relevance_search(query, k, fetch_k, lambda_mult)` — `fetch_k` is the candidate pool size, `lambda_mult` is λ.
- LlamaIndex: `MMRPostprocessor` / `MaximalMarginalRelevance` retriever wrapper.
- Haystack: `DiversityRanker` (uses an MMR variant; calls λ "similarity_threshold" in some versions).
- pgvector / raw vector DBs: implement yourself in ~20 lines of Python with `numpy`. The full algorithm fits in one screen.
