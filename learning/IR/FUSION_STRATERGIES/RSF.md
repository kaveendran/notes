# RSF — Relative Score Fusion

Parent: [[../FULL TEXT SEARCH]] | Related: [[RRF]] | [[MMR]]

## What RSF Is

RSF (Relative Score Fusion) merges results from multiple retrievers by **normalizing each retriever's scores to a common scale**, then summing (or weighted-summing) them.

Unlike [[RRF]], which discards scores entirely and uses only ranks, RSF says: *"the score magnitudes carry information — don't throw them away, just put them on the same scale first."*

This is the second of the two fusion modes shipped in Weaviate's hybrid search (the first being `rankedFusion` which is RRF). Other vector DBs and search engines implement variants under different names (linear combination, normalized score fusion, CombSUM after min-max).

## The Algorithm

Given retriever lists `L_1, ..., L_n` with raw scores `s_i(d)`:

**Step 1 — Normalize each list independently.** Most common: min-max into `[0, 1]`.

```
s_i_norm(d) = (s_i(d) - min(L_i)) / (max(L_i) - min(L_i))
```

For each list, the top doc gets `1.0`, the bottom doc gets `0.0`.

**Step 2 — Combine.** Weighted sum across lists:

```
RSF_score(d) = Σ_i  w_i · s_i_norm(d)
```

If `d` is missing from list `i`, treat `s_i_norm(d) = 0`.

**Step 3 — Sort descending.**

### Variants of normalization

| Method | Formula | Property |
|--------|---------|----------|
| Min-max | `(s - min) / (max - min)` | Bounded [0,1]; sensitive to outliers in min/max |
| Z-score | `(s - μ) / σ` | Distribution-aware; can be negative |
| Sum-norm | `s / Σ s` | Probability-like; assumes positive scores |
| Sigmoid | `1 / (1 + e^(-s))` | Smooth, bounded; needs scale tuning |

Min-max is the default. Z-score is better when scores are roughly Gaussian per-list (e.g., dot-product scores from a well-trained dense model).

## Worked Example

Query: *"sustainable supply chain audit"*

Raw scores:

| Doc | BM25 raw | Dense (cosine) |
|-----|----------|----------------|
| A   | 24.0     | 0.91           |
| B   | 18.0     | 0.85           |
| C   | 9.0      | 0.78           |
| D   | 0        | 0.72           |
| E   | 16.0     | 0              |

Min-max normalize each column:

| Doc | BM25 norm | Dense norm | Sum (w=1,1) |
|-----|-----------|------------|-------------|
| A   | 1.000     | 1.000      | **2.000**   |
| B   | 0.750     | 0.684      | 1.434       |
| C   | 0.375     | 0.316      | 0.691       |
| D   | 0.000     | 0.000      | 0.000       |
| E   | 0.667     | 0.000      | 0.667       |

Order: **A, B, C, E, D**.

Compare with [[RRF]] on the same data — RRF would have rewarded "appearing in both lists" more equally regardless of *how strong* either signal was. RSF gives A a clear lead because A is dominant in *both* lists, not just present.

## Why You'd Use RSF Instead of RRF

The whole question reduces to: **do you trust your retriever scores?**

### RSF wins when:

- **Dense retriever is well-calibrated** (modern sentence-transformers and OpenAI/Voyage/Cohere embeddings on cosine are reasonably calibrated).
- **Score margin matters.** If query Q1 has top-1 dense score 0.95 and top-2 dense score 0.50 (huge gap), the top-1 should dominate. RRF can't see this gap; RSF can.
- **You have re-ranker scores in the mix.** Cross-encoder reranker scores (e.g., from `bge-reranker`) are *very* informative on magnitude. Throwing them away for ranks is wasteful.
- **Per-query confidence routing.** Because RSF preserves magnitude, you can use the fused score itself as a "is the top result good enough or should we fall back?" signal. RRF scores are not comparable across queries and cannot do this.

### RRF wins when:

- Retrievers return scores on **wildly different scales** that change as you tune them.
- **One list is sparse** (few docs in common) — min-max becomes unstable.
- **Outliers exist** — a single freakishly high BM25 score warps min-max for the whole list.

## The Outlier Trap

Min-max normalization is fragile in a specific way. Imagine:

```
BM25 list scores: [42.0, 8.5, 8.4, 8.2, 8.0, 7.9, ...]
```

After min-max in this slice:
```
[1.0, 0.015, 0.012, 0.006, 0.003, 0.0, ...]
```

That `42.0` outlier crushes everything else into a useless near-zero range. The fused score becomes "did you appear in BM25 rank 1 or not?" — which defeats the point of fusion.

**Mitigations:**
- Clip the top score to a percentile (e.g., 99th) before normalizing.
- Use **z-score** instead of min-max.
- Use **rank-based normalization** as a hybrid: `1 - (rank - 1) / N`, which gives you score-like values without trusting raw scores. (At this point you're back toward RRF.)

## Weighted RSF in Practice

Weights matter much more in RSF than in RRF, because RSF respects magnitudes:

```
RSF_score(d) = α · s_dense_norm(d) + (1 - α) · s_bm25_norm(d)
```

Common starting points:

| Domain | α (dense weight) |
|--------|------------------|
| General Q&A, paraphrased queries | 0.7 |
| Technical docs, code, error messages | 0.3 |
| Customer support tickets (mix of intent + product names) | 0.5 |
| Medical / legal (terminology-heavy) | 0.3–0.4 |

Tune α by sweeping `{0.1, 0.3, 0.5, 0.7, 0.9}` against NDCG@10 on a labeled validation set. Don't bother with finer granularity until you've fixed the retrievers themselves.

## Production Notes

- **Normalize over the *fusion candidate pool*, not the full corpus.** The min/max should be computed on the top-K returned by each retriever, not on the full retriever output. This is what most implementations do.
- **Decide the missing-doc policy explicitly.** Treating absent docs as `0` after min-max is the standard, but some implementations add a small floor (e.g., `0.01`) to avoid hard-zeroing a doc that almost made the cutoff.
- **Re-normalize on every query.** Min/max are query-dependent. Do not precompute global normalizations — they will be wrong.
- **Log both raw and normalized scores** at inference time. When debugging "why did doc X rank below doc Y," you almost always need to see both.

## RSF vs. RRF Decision Cheatsheet

| Situation | Pick |
|-----------|------|
| Two dense retrievers from the same model family | RSF |
| BM25 + dense, scores you haven't tuned | RRF |
| You added a cross-encoder reranker as one of the lists | RSF (reranker scores are informative) |
| You're shipping a new retriever every few weeks | RRF (immune to calibration drift) |
| You need a confidence threshold for "I don't know" | RSF |
| You don't have eval data to tune α | RRF |

When in doubt: **start with RRF, switch to RSF if you have eval data and stable retrievers.**
