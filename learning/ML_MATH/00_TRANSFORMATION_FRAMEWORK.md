# 00 — The Transformation Framework: 7 Patterns That Explain All of ML

Parent: [[00_CURRICULUM]]

> This is not a module. It is a lens. After reading this, every algorithm you encounter will feel like a variation on these 7 themes. Read first, re-read after every module.

## 🧬 START HERE (Beginner Primer)

> [!info] Read this first, lightly
> Don't try to *master* the 7 patterns yet — you can't, because you haven't met the algorithms they describe. Instead, read this once so the words feel familiar, then **come back after every module** and the patterns will get deeper each time. Think of it as the table of contents for how an expert *thinks*.

### 1. Why you should care

A beginner learns ML as ~50 disconnected algorithms and drowns. An expert sees **7 recurring ideas** wearing different costumes. If you hold these 7 in your head, every new method becomes "oh, that's just *distance* again" or "that's just a *basis change*." This is the difference between memorizing and understanding.

### 2. The biology picture

You already think this way in biology. "Structure determines function" explains proteins, enzymes, membranes, and DNA — one principle, many instances. These 7 patterns are the "structure determines function" of machine learning: a few deep principles that keep reappearing.

### 3. The 7 patterns, one plain sentence each (with a bio example)

1. **Everything is a distance** — learning is mostly *measuring how similar two things are*. → *How close are these two cells' gene profiles?* Builds on [[01_LINEAR_ALGEBRA]].
2. **Everything is a basis change** — find a better coordinate system where the data's structure becomes obvious. → *PCA turns 20,000 genes into 2 axes where cell types separate.*
3. **Probability and optimization are duals** — "find the most likely explanation" and "minimize an error" are the same coin. → *Picking a loss function secretly picks a noise model for your assay.* See [[03_PROBABILITY_AND_STATISTICS]], [[04_OPTIMIZATION]].
4. **Inductive bias is everything** — every model bakes in an assumption about what patterns to expect. → *A CNN assumes "nearby matters" — great for microscopy images, wrong for shuffled gene lists.* See [[08_DEEP_LEARNING_ARCHITECTURES]].
5. **The bias–variance tradeoff is universal** — too simple = misses the signal; too complex = memorizes noise. → *Fit a straight line to a dose–response curve (too simple) vs. wiggle through every noisy point (too complex).* See [[05_STATISTICAL_LEARNING_THEORY]].
6. **Local operations compose into global understanding** — stack simple local steps to build big-picture understanding. → *Neighboring amino acids → motifs → domains → fold.* See [[09_TRANSFORMERS_AND_ATTENTION]], [[12_GRAPH_NEURAL_NETWORKS]].
7. **Uncertainty is information** — a good model knows *how sure it is*. → *A variant caller that says "60% confident" is more useful than one that just says "variant."* See [[10_PROBABILISTIC_ML]].

### 4. See it — the whole curriculum as one pipeline

```mermaid
flowchart LR
    D["DATA<br/>(e.g. RNA-seq)"] --> R["REPRESENTATION<br/>basis change (P2)<br/>inductive bias (P4)"]
    R --> O["OPTIMIZATION<br/>prob = optim (P3)<br/>bias-variance (P5)"]
    O --> P["PREDICTION<br/>distance to target (P1)<br/>uncertainty (P7)"]
    P -.->|"local ops compose (P6)"| R
```

Every module in this curriculum zooms into one box of this picture.

### 5. 🔗 How this connects

- **→ Start the real work at:** [[01_LINEAR_ALGEBRA]] — the language all 7 patterns are written in.
- **⭐ This note is the hub:** every module's primer links back here to name which pattern it deepens.
- **Map of everything:** [[00_CURRICULUM]].

### 6. ✅ Check yourself

> [!question] Q1
> You cluster cells by how similar their gene profiles are. Which pattern is that?
> > [!success]- Answer
> > Pattern 1 — Everything is a distance.

> [!question] Q2
> PCA compresses 20,000 genes into 2 informative axes. Which pattern?
> > [!success]- Answer
> > Pattern 2 — Everything is a basis change.

> [!question] Q3
> You must choose between a simple model and a flexible one for a small, noisy dataset. Which pattern governs this?
> > [!success]- Answer
> > Pattern 5 — the bias–variance tradeoff. Small + noisy usually favors the simpler model (lower variance).

### 7. 🌉 Bridge

Below is the full treatment of each pattern with the exact formulas (KL divergence, ELBO, MLE/MAP). Skim it now; it will click harder after you've done a few modules. Keep this note open in a side pane as you study.

---

## The Central Claim

Most people learn ML as a list of algorithms. This produces practitioners who can apply tools but cannot reason about them.

**ML is the study of how to extract structure from data, using mathematical priors about what structure looks like.**

Every algorithm embodies an assumption about structure. See the assumption → understand the algorithm. Understand the algorithm → know when it will fail and how to fix it.

---

## Pattern 1: Everything Is a Distance

The most fundamental operation in ML is measuring how different two things are.

```
Euclidean:     d(x,y) = ||x - y||₂              — raw geometric distance
Cosine:        d(x,y) = 1 - (x·y)/(||x|| ||y||) — angle between vectors
KL Divergence: KL(P||Q) = Σ P(x) log(P(x)/Q(x)) — information difference
Mahalanobis:   d(x,y) = √((x-y)ᵀ Σ⁻¹ (x-y))    — distance normalized by variance
```

K-means clusters by Euclidean distance. Cosine similarity compares text embeddings. Cross-entropy loss IS (approximately) KL divergence. Gaussian processes interpolate based on input distance. SVMs maximize the margin (a distance). Nearest-neighbor classification is literally just distance.

**When a model fails, ask: is the distance measure appropriate for this data?**

---

## Pattern 2: Everything Is a Basis Change

Learning a representation = finding a better coordinate system for the data.

```
Original space (messy)  →  [Learned Transform]  →  New space (structured)

Raw pixels              →       CNN             →  Semantic feature vectors
Word tokens             →    Embedding layer    →  Semantic geometry
High-variance data      →       PCA             →  Principal components
Non-linearly separable  →    Kernel trick       →  Linearly separable
Noisy, high-dim         →    Autoencoder        →  Compressed latent code
```

PCA, Fourier transforms, wavelets, neural embeddings — all ask the same question: **"What axes best reveal the structure in this data?"**

The magic of deep learning: it learns a stack of basis changes, each one making the next discrimination problem easier.

---

## Pattern 3: Probability and Optimization Are Duals

Every probabilistic formulation has an equivalent optimization problem.

```
MLE  (maximize P(data|θ))    ≡  minimize negative log-likelihood
MAP  (maximize P(θ|data))    ≡  minimize regularized negative log-likelihood
KL minimization              ≡  cross-entropy minimization
Variational inference        ≡  maximize ELBO
Contrastive learning         ≡  maximize mutual information
```

This means: **when you choose a loss function, you are implicitly choosing a probabilistic model.**

| Loss | Implicit model |
|------|----------------|
| MSE | Gaussian noise on outputs |
| Cross-entropy | Categorical distribution |
| MAE | Laplace noise (heavy-tailed) |
| Hinge loss | Maximum-margin SVM |
| KL divergence | Variational inference with factored posterior |

Know this → choose losses that match your actual data distribution.

---

## Pattern 4: Inductive Bias Is Everything

Every model embeds assumptions about what structure to look for. This is called **inductive bias**.

```
Linear model:    data is linearly separable in input space
CNN:             important patterns are local and translation-invariant
RNN:             sequence has temporal dependencies
Transformer:     any position can be relevant to any other position
GNN:             connected nodes share information
Gaussian Process: function is smooth in a kernel-defined metric
```

**Model selection = choosing the right inductive bias for your data structure.**

When a model fails, diagnose: does the inductive bias match the data? No amount of more data fixes a wrong inductive bias.

---

## Pattern 5: The Bias-Variance Tradeoff Is Universal

```
Expected Error = Bias² + Variance + Irreducible Noise

Bias     = how wrong the model is in expectation  → underfitting
Variance = how much predictions change with data   → overfitting
```

This appears in every ML decision:

| Decision | High Bias | High Variance |
|----------|-----------|---------------|
| Model complexity | Too simple | Too complex |
| Regularization | Too strong | Too weak |
| Learning rate | Too low (slow) | Too high (unstable) |
| Ensemble size | Few trees | (doesn't happen) |
| Dataset size | N/A | Too small |

The tradeoff cannot be eliminated — it can only be shifted. More data lowers variance. Better features lower bias.

---

## Pattern 6: Local Operations Compose into Global Understanding

The most powerful deep learning operations aggregate local information hierarchically:

```
Convolution:      output[i] = f(neighborhood of input[i])
Attention:        output[i] = weighted sum of all values (learned weights)
Message passing:  output[v] = f(features of v's neighbors)
Recurrence:       output[t] = f(output[t-1], input[t])
```

These work because:
1. **Locality**: real-world structure is often local (nearby pixels are related)
2. **Weight sharing**: same operation everywhere → massively fewer parameters
3. **Composition**: stacking creates increasingly global receptive fields

Stack 3 conv layers with 3×3 kernels → effective receptive field is 7×7. Stack 10 → 21×21. Global understanding from local operations.

---

## Pattern 7: Uncertainty Is Information

The difference between a prediction and a good prediction is calibration — knowing *how confident to be*.

```
Frequentist:    uncertainty from data noise (aleatoric)
Bayesian:       uncertainty from parameter uncertainty (epistemic)
Deep Ensembles: variance across independently trained models
MC Dropout:     variance across stochastic forward passes
Conformal:      coverage-guaranteed prediction intervals
```

**Calibrated uncertainty enables:**
- Safe ML: don't be confidently wrong
- Active learning: query where uncertainty is highest
- Decision-making under uncertainty: expected utility requires probabilities
- Out-of-distribution detection: high uncertainty → model is extrapolating

---

## How to Use These Patterns

For every algorithm you study, answer:

1. What **distance/similarity** measure does this algorithm use?
2. What **basis change / representation** is learned or assumed?
3. What **probabilistic model** is implicit in the objective function?
4. What **inductive bias** is baked into the architecture?
5. Where is the **bias-variance tradeoff** controlled?
6. What **local operations** are composed to build understanding?
7. How does this method represent and propagate **uncertainty**?

When you can answer all 7 for any algorithm without looking it up, you understand it deeply.

---

## The Master Pattern

All of ML is this:

```
DATA  →  [Representation]  →  [Optimization]  →  [Prediction]
            (Pattern 2)         (Pattern 3)        (Pattern 1)
            Inductive bias      Loss landscape     Distance to target
            (Pattern 4)         (Pattern 5)        (Pattern 7)
```

Every module in this curriculum is a deep dive into one part of this diagram.

→ [[01_LINEAR_ALGEBRA]] — the language all of this is written in
