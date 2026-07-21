# RRF — Reciprocal Rank Fusion

Parent: [[../FULL TEXT SEARCH]] | Related: [[RSF]] | [[MMR]] | [[../HyDE]]

## The Problem RRF Solves

You have **two or more retrievers** that each return a ranked list for the same query:

- BM25 (lexical) → good at exact terms, codes, names
- Dense embeddings (semantic) → good at paraphrase, intent
- (optionally) ColBERT, SPLADE, a re-ranker, a graph retriever…

Each retriever returns *scores on incompatible scales*:

```
BM25 score range:    [0, ~30]   unbounded, depends on doc length / IDF
Cosine similarity:   [-1, 1]    bounded
Dot product:         [-∞, ∞]    unbounded, model-dependent
```

You **cannot just add them**. A BM25 score of 18 is not "twice as confident" as a cosine of 0.9. So how do you merge the lists into a single final ranking?

**RRF's answer:** *throw away the scores entirely and only use the ranks*.

## The Algorithm

For a document `d` that appears in retriever lists `L_1, L_2, ..., L_n`:

```
RRF_score(d) = Σ_i  1 / (k + rank_i(d))
```

- `rank_i(d)` is the 1-indexed rank of `d` in list `i` (rank 1 = top)
- `k` is a constant (paper's recommended value: **60**)
- If `d` does not appear in list `i`, that term is `0` (not added)

Then sort all candidate docs by `RRF_score` descending.

### Why divide by `(k + rank)` instead of just `rank`?

Without `k`, the top result dominates absurdly:
```
1/1 = 1.000
1/2 = 0.500   ← rank 1 is 2x rank 2
1/3 = 0.333
```

With `k=60`:
```
1/61 = 0.01639
1/62 = 0.01613   ← rank 1 is only 1.6% better than rank 2
1/63 = 0.01587
```

`k` **flattens the head of the curve** so that "appears in two lists at rank ~5" beats "appears in one list at rank 1." This is exactly the behavior you want from a fusion algorithm — agreement across retrievers should outweigh extreme confidence from one retriever.

## Worked Example

Query: *"ssl handshake failed eofexception"*

| Doc | BM25 rank | Dense rank | RRF computation | RRF score |
|-----|-----------|------------|-----------------|-----------|
| A   | 1         | 8          | 1/61 + 1/68     | 0.03110   |
| B   | 2         | 1          | 1/62 + 1/61     | 0.03252   |
| C   | 5         | 3          | 1/65 + 1/63     | 0.03126   |
| D   | 1000      | 2          | 0 + 1/62        | 0.01613   |
| E   | 3         | 1000       | 1/63 + 0        | 0.01587   |

Final order: **B, C, A, D, E**.

Notice:
- **B wins** because it's strong in both lists, even though A is rank 1 in BM25.
- **D and E are penalized hard** for being a "one-list wonder" — only one retriever liked them.
- Documents past the cutoff in a list contribute `0`, not a small value. This is critical: it means RRF naturally handles missing docs without imputation.

## Why It Works (Empirically and Theoretically)

1. **Scale-free.** No score normalization, no min-max, no sigmoid. Works the day you swap a retriever model.
2. **Robust to outliers.** A wildly miscalibrated retriever cannot dominate because all it contributes is `1/(k+rank)`, bounded above by `1/(k+1)`.
3. **Rewards consensus.** The mathematical structure naturally upweights documents that appear in multiple lists.
4. **No training data required.** Unlike learning-to-rank fusion, RRF is fully unsupervised.

The original paper (Cormack, Clarke, Büttcher 2009) showed RRF outperforms Condorcet, CombMNZ, and learned methods on TREC, *despite being parameter-free except for k*.

## Hyperparameter `k` — What Actually Changes

| `k` value | Behavior | Use when |
|-----------|----------|----------|
| `k → 0`   | Top-1 dominates; near-greedy | You trust one retriever's top hit strongly |
| `k = 60`  | Balanced (paper default) | General use — start here |
| `k = 10–30` | Top of list weighted more | Re-ranking with a strong reranker upstream |
| `k = 100+` | Very flat; deep-list docs matter | Many retrievers, want consensus to dominate |

In practice `k=60` is rarely the bottleneck. Tune the retrievers, not `k`.

## When RRF Is the Right Choice

✅ **Hybrid lexical + dense search** — the canonical use case. Used by Elasticsearch (`rrf` query), Weaviate (`rankedFusion`), Vespa, OpenSearch, pgvector hybrid examples.

✅ **Multiple dense models** ensemble (e.g., a domain-tuned + a general embedder).

✅ **You don't have labeled data** to train a learned fusion.

✅ **Retrievers return different cardinalities** (BM25 returns 1000, dense returns 100) — RRF handles this gracefully via the "rank = ∞ → contribution = 0" rule.

## When RRF Is the *Wrong* Choice

❌ **You need calibrated probabilities for downstream use** (e.g., feeding into a Bayesian decision rule). RRF scores are not probabilities and not even commensurate across queries.

❌ **One retriever is dramatically better than the others on every query.** RRF gives all retrievers equal weight; you'd want weighted RRF or just use the better retriever alone.

❌ **You care about absolute confidence**, not just relative ranking. RRF score for a query with one good doc looks identical to a query with five — there's no "I'm not sure" signal.

## Weighted RRF

The natural extension when retrievers are not equally trustworthy:

```
RRF_score(d) = Σ_i  w_i / (k + rank_i(d))
```

Typical weights: BM25 = 1.0, dense = 1.0–1.5 in semantic-heavy corpora; flip the ratio for highly technical/code corpora where lexical match matters more.

Weights can be learned with a tiny logistic regression on click/relevance data, but in practice grid-searching over `{(0.5, 1), (1, 1), (1, 1.5), (1, 2)}` with NDCG@10 on a held-out set is enough.

## Production Notes

- **Compute candidate union first**, then score. Do not attempt to fuse only the intersection — that throws away the strongest signal RRF provides (penalizing one-list wonders).
- **Cap each list at top-K (typically 100–1000)** before fusion. Anything past that contributes essentially `0` and just costs compute.
- **Cache rank, not score.** Ranks are stable under monotonic score transformations; if you re-tune a retriever's temperature/normalization, ranks often don't change and your RRF index stays valid.
- **Tie-breaking:** when two docs have identical RRF scores (common with very small fused sets), break ties by the higher-ranked retriever's rank. Don't leave it to insertion order.

## RRF vs. RSF (one-line summary)

- **RRF** uses *ranks* — ignores score magnitude.
- **RSF** uses *normalized scores* — preserves score magnitude.

If your retrievers return well-calibrated scores and the magnitudes carry information, RSF can outperform RRF. If they don't (the common case), RRF wins by being immune to calibration drift. See [[RSF]].
