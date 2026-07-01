# Design — Beginner-First, Bio-Grounded Primer Layer for ML_MATH

**Date:** 2026-07-02
**Author:** Sabeson + Claude
**Status:** Approved (proceed in-depth, no further gating)

---

## Problem

The existing `ML_MATH/` curriculum (13 modules + 10 labs) is accurate and well-structured but pitched at **post-math-degree** readers. It opens with raw notation (`M: ℝⁿ → ℝᵐ`, "positive definite Hessian", "indefinite saddle point") before defining terms. The reader is a **biologist / bioinformatics-leaning learner** who:

- knows **Python** (labs can be real code),
- is a **true beginner at math and ML**,
- learns best when new ideas are **anchored in biology / bioinformatics**,
- wants **first-principles, single-directional** explanations (every symbol defined before use, no forward references),
- wants **Mermaid diagrams, LaTeX math, dense note-linking, and graded practice with answers**,
- wants to **master the material fast** and **apply it to real problems**.

## Goal

Make every note learnable from zero **without deleting the advanced content**, and wire all 24 notes into a single connected learning web (Obsidian graph).

---

## Approach (chosen)

**Prepend a `## 🧬 START HERE (Beginner Primer)` section to each file. Original content stays 100% untouched below it.**

Rejected alternatives:
- *Full rewrite in place* — risks destroying correct advanced material; higher effort.
- *Separate FOUNDATIONS/ folder* — splits attention across two folders; weaker single-file flow.

---

## The Primer Template (locked; identical rhythm in every file)

Each primer follows these steps in order. Scale depth to the concept; never skip a step without reason.

1. **Why you care** — one or two sentences, framed in bioinformatics.
2. **The biology picture** — plain-English analogy *before any symbol*.
3. **Build from zero** — introduce every symbol the moment it first appears; strictly single-directional (no "we'll see this later").
4. **Mermaid diagram(s)** — real ```mermaid``` blocks (Obsidian renders them). Replace/augment ASCII sketches.
5. **Worked by hand** — one tiny example with real small numbers, step by step.
6. **Run it in Python** — a short runnable snippet operating on the *bio example* (reader knows Python).
7. **🔗 How this connects** — explicit links: ← prerequisites, → where used later, ⭐ master pattern in `[[00_TRANSFORMATION_FRAMEWORK]]`, 🧪 matching lab.
8. **✅ Check yourself** — 3–5 questions; answers hidden in `> [!success]- Answer` collapsible callouts.
9. **Bridge** — "You're ready for the advanced section below" + a mini symbol-decoder table mapping primer words → the notation used in the original text.

### Style rules
- LaTeX for math: inline `$...$`, display `$$...$$` (e.g. `$Mv = \lambda v$`).
- Callouts: `> [!note]`, `> [!tip]`, `> [!warning]`, `> [!success]-` (collapsible answers).
- Wikilinks `[[...]]` for every cross-reference so the graph connects.
- Keep the reader moving forward; if a concept needs a prerequisite, link it, don't inline-detour.

---

## Biology / bioinformatics anchor set (reused so examples compound)

| Anchor | Used to teach |
|---|---|
| Gene-expression matrix (cells × genes) | vectors, matrices, matrix mult, PCA, rank |
| DNA / protein sequences | one-hot encoding, embeddings, tokens, transformers |
| Dose–response / growth curves | functions, derivatives, gradient descent, optimization |
| Variant calling | probability, likelihood, Bayes, confidence |
| Phylogenetic trees | distance, hierarchy, graphs |
| Protein / gene interaction networks | graphs, message passing, GNNs |
| Population genetics | distributions, sampling, variance, bias–variance |
| Cell-type classification | classification, decision boundaries, loss, generalization |

---

## Linking layer ("wire it all together")

- Every primer links **backward** (prereqs) and **forward** (where used) → one directed learning chain.
- `00_CURRICULUM.md` gets a **Mermaid dependency map** of all 24 notes.
- Every primer links to its **master pattern** in `00_TRANSFORMATION_FRAMEWORK.md` and its **matching lab**.

---

## Build order (dependency-correct so forward links resolve cleanly)

1. `00_CURRICULUM` dependency map + `00_TRANSFORMATION_FRAMEWORK` primer
2. **01–04** Foundations (Linear Algebra → Calculus/Autodiff → Probability/Stats → Optimization)
3. **05–06** Learning theory (Statistical Learning Theory → Classical ML)
4. **07–09** Neural nets → Deep learning architectures → Transformers
5. **10–12** Probabilistic ML → RL → GNN
6. **13** Production ML
7. **LABS 01–10**

Module 01 is written first as the **exemplar** that locks the template; the rest follow that exact style.

---

## Success criteria

- A beginner can read any primer top-to-bottom with **no undefined symbol** and no forward reference.
- Every primer has: ≥1 Mermaid diagram, ≥1 bio example, ≥1 runnable Python snippet, a links block, and ≥3 practice Qs with answers.
- Obsidian graph view shows the 24 notes densely connected (no orphans).
- Original advanced content is byte-for-byte preserved below each primer.

## Out of scope

- Rewriting the advanced sections.
- New modules/labs beyond the existing 24 (may be suggested later, not built now).
- Pushing to any remote.
