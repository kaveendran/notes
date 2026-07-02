# 05 — Statistical Learning Theory: Why Models Generalize

Parent: [[00_CURRICULUM]] | Prev: [[04_OPTIMIZATION]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

You train a classifier that calls "tumor vs normal" from RNA-seq and it hits 100% accuracy — on your own samples. Then a collaborator sends a fresh cohort and it collapses to coin-flip. This module is the theory of *why that happens* and how to prevent it. **Generalization** — doing well on data you have never seen — is the entire goal of machine learning, and learning theory is the rulebook for getting it.

### 2. The biology picture (no math symbols yet)

Two students study for a genetics exam.

- **Student A** memorizes the exact answers to last year's paper. Perfect score on the practice paper, disaster on the real exam with new questions. That's **overfitting** — memorizing noise instead of the pattern.
- **Student B** barely studies and answers "dominant" to everything. Bad on both papers. That's **underfitting** — too simple to capture the real pattern.
- **Student C** learns the underlying rules of inheritance. Does well on both. That's **generalization**.

In bioinformatics the trap is sharp. Suppose your tumor samples were all run on **sequencing machine 1** and your normal samples on **machine 2**. A model can score perfectly by learning the *machine's* technical fingerprint — the **batch effect** — instead of the biology of cancer. It memorized the batch, not the disease. On a new cohort it is useless.

### 3. Build it from zero

**Data as samples from a population.** You never have every possible patient — you have a **sample**. We imagine a hidden data-generating distribution $D$ (the whole population of possible patients). Each patient is a pair $(x, y)$: $x$ = the features (a gene-expression vector), $y$ = the label (tumor $= 1$, normal $= 0$). Your training set is $n$ such pairs drawn from $D$.

**A model is a hypothesis $h$.** It takes features and predicts a label: $h(x) \approx y$. The set of all models we're willing to consider is the **hypothesis class** $H$ (e.g. "all straight-line boundaries").

**A loss $\ell$ measures one mistake.** $\ell(h(x), y)$ is small when the prediction is right, large when wrong (see [[04_OPTIMIZATION]] for how we minimize it).

**Two errors — this is the crux.**

*Training error* = average loss on the data you fit on:
$$L_S(h) = \frac{1}{n}\sum_{i=1}^{n} \ell(h(x_i), y_i)$$
This is the practice-paper score. You can drive it to zero by memorizing.

*True error* = average loss over the whole population $D$:
$$L_D(h) = \mathbb{E}_{(x,y)\sim D}\,[\ell(h(x), y)]$$
The symbol $\mathbb{E}$ means "expected value / average", and $(x,y)\sim D$ means "over patients drawn from the population". This is the real-exam score — what you actually care about.

**The generalization gap** is the difference between them:
$$\text{gap} = L_D(h) - L_S(h)$$
Overfitting = tiny training error but a big gap. The whole module is about keeping this gap small.

**Capacity (complexity).** How many different patterns a model *can* express. A straight line has low capacity; a wiggly degree-15 polynomial has high capacity. More capacity → can fit training data better → but can also memorize noise.

**Bias and variance — the two ways to be wrong.**
- **Bias** = error from the model being too simple to capture the truth (underfitting). A straight line trying to fit a curve is biased no matter how much data you give it.
- **Variance** = how much the model *changes* if you resample the training set. A high-capacity model trained on batch A vs batch B gives wildly different answers → high variance.

You cannot minimize both freely — pushing capacity up trades bias for variance. That is the **bias–variance tradeoff**, master pattern (5), and it recurs everywhere from [[06_CLASSICAL_ML]] to [[07_NEURAL_NETWORKS_FROM_SCRATCH]].

**Splitting your data — the discipline that saves you.**
- **Training set** — fit the model.
- **Validation set** — tune choices (which capacity, how much regularization). Looked at many times.
- **Test set** — a locked box, opened *once* at the very end to estimate true error honestly.

If you tune on the test set, its score stops predicting new-cohort performance — you've contaminated it.

**Regularization = penalizing complexity.** Instead of only minimizing training loss, add a penalty $\Omega(\theta)$ on how "big/complex" the model's parameters $\theta$ are:
$$L_{\text{reg}}(\theta) = L(\theta) + \lambda\,\Omega(\theta)$$
Here $\lambda$ (lambda) is a knob: $\lambda = 0$ means no penalty (risk overfitting), a large $\lambda$ forces a simpler model (risk underfitting). It gently pulls capacity down to shrink variance.

### 4. See it — Mermaid diagrams

**Three regimes — too simple, just right, too complex:**

```mermaid
flowchart LR
    A["Too simple<br/>high bias"] --> A2["Underfits<br/>bad on train AND new data"]
    B["Just right<br/>balanced"] --> B2["Generalizes<br/>good on new data"]
    C["Too complex<br/>high variance"] --> C2["Overfits<br/>great on train, bad on new data"]
```

**The data split (the discipline):**

```mermaid
flowchart TD
    D["All labeled samples"] --> TR["Training set<br/>fit the model"]
    D --> VA["Validation set<br/>tune capacity and lambda"]
    D --> TE["Test set<br/>locked, opened once"]
    TR --> M["Trained model h"]
    VA --> M
    M --> TE
    TE --> E["Honest estimate of true error"]
```

**Bias vs variance as complexity grows:**

```mermaid
flowchart LR
    X["Model complexity increases"] --> B["Bias falls"]
    X --> V["Variance rises"]
    B --> T["Total error = bias squared + variance + noise"]
    V --> T
    T --> U["Sweet spot = minimum total error"]
```

### 5. Worked by hand (tiny numbers)

The true rule: a cell is tumor if gene X expression $\ge 5$. Your **training set** has one noisy point — a normal cell mislabeled by a batch glitch:

| cell | gene X | label |
|---|---|---|
| 1 | 1 | 0 (normal) |
| 2 | 2 | 0 (normal) |
| 3 | 4 | 1 (noisy! actually normal) |
| 4 | 9 | 1 (tumor) |
| 5 | 10 | 1 (tumor) |

**Model S (simple, threshold at 5):** predict 1 if $x \ge 5$, else 0.
- Cell 3 ($x=4$) → predicts 0, but its label is 1 → wrong. All others right.
- Training error $L_S = 1/5 = 0.20$.

**Model M (memorizer):** draws a wiggly boundary that carves out $x=4$ as "tumor" to match the noise.
- Training error $L_S = 0/5 = 0.00$. It looks better!

Now a **new** patient arrives at $x=4$ who is genuinely normal (the glitch does not repeat):
- Model S predicts 0 → **correct**.
- Model M predicts 1 (it memorized "$x=4$ is tumor") → **wrong**.

The memorizer won on training (0.00 vs 0.20) but lost on new data. That is the generalization gap made concrete: lower training error bought worse true error.

### 6. Run it in Python

```python
import numpy as np

rng = np.random.default_rng(0)

# True biology: outcome depends smoothly on one expression value.
def true_signal(x):
    return np.sin(2 * np.pi * x)              # the real pattern

# One cohort = training data (noisy measurements ~ batch noise)
x_train = np.sort(rng.uniform(0, 1, 12))
y_train = true_signal(x_train) + rng.normal(0, 0.3, size=x_train.shape)

# A fresh cohort = test data (same biology, no noise = what we want to predict)
x_test = np.sort(rng.uniform(0, 1, 200))
y_test = true_signal(x_test)

for degree in [1, 3, 15]:                     # low, medium, high capacity
    coeffs = np.polyfit(x_train, y_train, degree)
    train_err = np.mean((np.polyval(coeffs, x_train) - y_train) ** 2)
    test_err  = np.mean((np.polyval(coeffs, x_test)  - y_test)  ** 2)
    print(f"degree {degree:2d}: train={train_err:.3f}  test={test_err:.3f}")
```

Run it. Degree 1 **underfits** (both errors mediocre). Degree 3 is **just right** (low test error). Degree 15 **overfits** — training error is tiny but test error explodes. You just watched the bias–variance tradeoff happen.

### 7. 🔗 How this connects

- **← Prerequisites:** [[03_PROBABILITY_AND_STATISTICS]] (distributions, expectation, sampling — the $\mathbb{E}$ and $D$ here), [[04_OPTIMIZATION]] (how we actually minimize the loss and its regularization penalty).
- **→ Used next in:** [[06_CLASSICAL_ML]] (every algorithm makes a bias/variance choice), [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (huge-capacity models where regularization becomes essential).
- **⭐ Master pattern:** this note is the home of **(5) the bias–variance tradeoff is universal** — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_04_SVM_AND_KERNELS]] — watch capacity and regularization control overfitting on real decision boundaries.

### 8. ✅ Check yourself

> [!question] Q1
> A model scores 99% on training data and 62% on a new cohort. Overfitting or underfitting? What one number names the problem?
> > [!success]- Answer
> > **Overfitting.** The generalization gap $\approx 99\% - 62\% = 37$ points. A large gap = memorizing the training set, not learning the pattern.

> [!question] Q2
> Your tumor samples all came from machine 1, normals from machine 2, and the model hits 100%. Why is that alarming even though accuracy is perfect?
> > [!success]- Answer
> > It may have learned the **batch effect** (which machine) rather than the biology. On a new cohort where machine no longer correlates with label, accuracy can collapse. Perfect training accuracy is a warning, not a trophy.

> [!question] Q3
> You increase model capacity (deeper tree / higher polynomial degree). What happens to bias and to variance, in general?
> > [!success]- Answer
> > **Bias falls** (the model can fit more shapes) and **variance rises** (it grows more sensitive to the particular training sample). That is the tradeoff — you can't lower both for free.

> [!question] Q4
> Why must the test set be opened only once?
> > [!success]- Answer
> > Every decision made from the test score leaks information into your model choice, biasing the estimate optimistically. After tuning on it, it no longer predicts new-data performance. Use a separate **validation set** (or cross-validation) for tuning.

> [!question] Q5
> Regularization adds $\lambda\,\Omega(\theta)$ to the loss. In bias–variance terms, what does raising $\lambda$ do?
> > [!success]- Answer
> > It penalizes complexity, effectively **lowering capacity** → variance decreases, bias increases. Set $\lambda$ too large and you underfit; too small and you overfit.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $D$ | the population / true data-generating distribution |
| $S = \{(x_i,y_i)\}$ | your training sample of $n$ patients |
| $L_S(h)$ | training error (practice-paper score) |
| $L_D(h)$ | true error (real-exam score, over the whole population) |
| $\mathbb{E}_{(x,y)\sim D}$ | average over patients drawn from the population |
| $H$, $\lvert H\rvert$ | the hypothesis class and its size (how many candidate models) |
| $\text{VC}(H)$ | a number measuring how flexible/complex the class is |
| PAC | "probably approximately correct" — a data-size guarantee |
| $\lambda\,\Omega(\theta)$ | the complexity penalty (regularization) |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (PAC bounds, VC dimension, double descent, information-theoretic bounds). You now have the intuition to follow it.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: A model that memorizes training data is useless. Generalization — performing well on unseen data — is the actual goal. Learning theory explains *when* and *why* generalization is possible, and gives you principled tools for controlling it.

---

## Theory

### The Core Problem

```
We observe:   n training samples S = {(x₁,y₁), ..., (xₙ,yₙ)} from distribution D
We want:      a hypothesis h that performs well on NEW samples from D

Training error:  L_S(h) = (1/n) Σ ℓ(h(xᵢ), yᵢ)    (what we can minimize)
True error:      L_D(h) = E_(x,y)~D [ℓ(h(x), y)]    (what we actually care about)

Generalization gap = L_D(h) - L_S(h)    (how much worse on new data)
```

**The fundamental question**: under what conditions is the generalization gap small?

---

### The Bias-Variance Decomposition (Formal)

For squared loss:
```
E[L_D(h)] = Bias² + Variance + Irreducible Noise

Bias²    = (E[h(x)] - f*(x))²           (average error due to model assumptions)
Variance = E[(h(x) - E[h(x)])²]         (error due to randomness in training set)
Noise    = E[(y - f*(x))²]              (irreducible noise in the problem)
```

**The tradeoff is real and mathematical, not just intuitive.**

```
Model complexity ↑ → Bias ↓,  Variance ↑
Training data   ↑ → Variance ↓ (bias unchanged)
Regularization  ↑ → Variance ↓, Bias ↑
```

---

### PAC Learning: How Much Data Do You Need?

**PAC = Probably Approximately Correct** (Valiant, 1984)

A learning algorithm is PAC-learnable if:
```
With probability ≥ 1-δ (probably), the learned hypothesis achieves
L_D(h) ≤ ε (approximately correct)

For a hypothesis class H of finite size |H|:
n ≥ (1/ε) (log|H| + log(1/δ))   samples suffice

Interpretation:
- More hypotheses to choose from (larger |H|) → need more data
- Want higher accuracy (smaller ε) → need more data
- Want higher confidence (smaller δ) → need log-more data
```

**The key insight**: the complexity of the hypothesis class determines how much data you need, not just model size.

---

### VC Dimension: Measuring Hypothesis Class Complexity

The **VC dimension** (Vapnik-Chervonenkis) measures how complex a hypothesis class is:

```
VC(H) = largest set of points that H can "shatter"
("shatter" = classify in all 2ⁿ possible ways)

Linear classifier in ℝ²: VC = 3
  (3 points can be shattered; 4 points cannot always be shattered)

Linear classifier in ℝᵈ: VC = d+1

Neural network (rough): VC grows with number of parameters
```

**VC dimension bound:**
```
With probability 1-δ:

L_D(h) ≤ L_S(h) + O(√(VC(H)/n + log(1/δ)/n))
                    ─────────────────────────
                        generalization gap

For generalization gap to be small: n >> VC(H)
```

This says: **model complexity relative to dataset size controls generalization.**

Modern deep learning violates this — billions of parameters, millions of samples — yet generalization occurs. This is the "double descent" mystery.

---

### Regularization: Controlling Complexity

Regularization reduces effective model complexity → lowers variance:

```
L_reg(θ) = L(θ) + λ · Ω(θ)

L2 (Ridge):   Ω(θ) = ||θ||² → shrinks all weights toward 0
L1 (Lasso):   Ω(θ) = ||θ||₁ → drives some weights to exactly 0 (sparsity)
Elastic Net:  Ω(θ) = α||θ||₁ + (1-α)||θ||² → both effects

λ controls strength:
  λ too small → overfitting (high variance)
  λ too large → underfitting (high bias)
```

**Implicit regularization**: Even without explicit Ω:
- Early stopping ≈ L2 regularization
- Mini-batch SGD → implicit regularization (sharpness)
- Dropout → approximate Bayesian model averaging
- Data augmentation → reduced effective variance

---

### Cross-Validation: Unbiased Error Estimation

**The problem with train/test split**: if you use the test set to make decisions (tuning hyperparameters), your test set estimate becomes biased.

```
k-fold cross-validation:
1. Split data into k folds
2. For each fold i:
   - Train on all folds except i
   - Evaluate on fold i
3. Average k estimates → unbiased estimate of generalization error

k=5 or k=10 is standard
k=n is Leave-One-Out (LOO) — unbiased but expensive
```

**Nested cross-validation** for hyperparameter selection + generalization estimation:
```
Outer loop: k₁-fold CV → unbiased generalization estimate
Inner loop: k₂-fold CV → hyperparameter selection (for each outer fold)

This prevents "peeking" at test data during model selection
```

---

### Double Descent: The Modern Wrinkle

Classical theory predicts a U-shaped test error curve vs model complexity. Modern deep learning shows **double descent**:

```
Test error:
         ↑                         
  high   |    *                    
         |   * *                   
         |  *   *         *        
  low    | *      *______*  → more params
         |_________________________→ model complexity
              classical   interpolation  overparameterized
              regime      threshold      regime

Classical U: underfitting → overfitting
Modern: after interpolation threshold, test error DECREASES again!
```

Why? At the interpolation threshold, the model barely fits training data — it uses a "bad" solution. With more parameters, gradient descent finds a better (minimum-norm) interpolating solution that generalizes.

**The lesson**: for very large models, classical regularization intuitions may not apply. Scale matters.

---

### Information-Theoretic Generalization Bounds

**Mutual information bound** (recent work):
```
|L_D(h) - L_S(h)| ≤ √(I(S; θ) / n)

I(S; θ) = mutual information between training set S and learned parameters θ

Interpretation: models that compress information about training data generalize better
Connection: Information Bottleneck principle in deep learning
```

---

## Key Concepts Reference

| Concept | What It Measures | Control Knob |
|---------|-----------------|--------------|
| Bias | Average error from wrong assumptions | Model complexity, architecture |
| Variance | Error from sensitivity to training set | Dataset size, regularization |
| VC dimension | Hypothesis class complexity | Architecture choice |
| Generalization gap | Train error vs test error | Data, regularization, complexity |
| Validation set | Unbiased model selection | Must be kept held-out |

---

## Lab Exercises

**Exercise 1**: Visualize bias-variance tradeoff with polynomial regression.
```python
import numpy as np
import matplotlib.pyplot as plt

def true_fn(x): return np.sin(2*np.pi*x)

np.random.seed(42)
n_experiments = 100
x_test = np.linspace(0, 1, 100)
degrees = [1, 4, 9, 15]

for degree in degrees:
    preds = []
    for _ in range(n_experiments):
        x_train = np.random.uniform(0, 1, 20)
        y_train = true_fn(x_train) + np.random.normal(0, 0.3, 20)
        
        coeffs = np.polyfit(x_train, y_train, degree)
        y_pred = np.polyval(coeffs, x_test)
        preds.append(y_pred)
    
    preds = np.array(preds)
    bias_sq = (preds.mean(axis=0) - true_fn(x_test))**2
    variance = preds.var(axis=0)
    
    print(f"Degree {degree:2d}: Bias²={bias_sq.mean():.3f}, Variance={variance.mean():.3f}, Sum={bias_sq.mean()+variance.mean():.3f}")
```

**Exercise 2**: Cross-validation in practice.
```python
from sklearn.model_selection import cross_val_score, GridSearchCV
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import Ridge
from sklearn.pipeline import Pipeline
import numpy as np

# Generate data
np.random.seed(42)
X = np.random.uniform(0, 1, (100, 1))
y = np.sin(2*np.pi*X.ravel()) + np.random.normal(0, 0.3, 100)

# Model with different complexities
param_grid = {'poly__degree': [1, 3, 5, 7, 9, 12], 'ridge__alpha': [0.01, 0.1, 1.0]}

pipeline = Pipeline([
    ('poly', PolynomialFeatures()),
    ('ridge', Ridge())
])

# Nested CV: inner loop for hyperparameter selection, outer for evaluation
from sklearn.model_selection import KFold

outer_cv = KFold(n_splits=5, shuffle=True, random_state=42)
inner_cv = KFold(n_splits=5, shuffle=True, random_state=42)

grid_search = GridSearchCV(pipeline, param_grid, cv=inner_cv, scoring='neg_mse')
scores = cross_val_score(grid_search, X, y, cv=outer_cv, scoring='neg_mean_squared_error')
print(f"Nested CV MSE: {-scores.mean():.3f} ± {scores.std():.3f}")
```

---

## Gotchas / Traps

- **Don't evaluate on test set more than once.** Every evaluation leaks information. Use cross-validation for development.
- **Train accuracy ≈ 100% does not mean overfitting** for modern overparameterized models (double descent regime).
- **Small validation set → high variance in generalization estimate.** Use k-fold CV when data is limited.
- **Generalization requires IID assumption** — training and test must come from the same distribution. Distribution shift invalidates all theoretical bounds.
- **VC bounds are loose for deep networks** — they are vacuous in practice. Better bounds exist (PAC-Bayes, stability-based) but remain an active research area.

## Resources

- Shalev-Shwartz & Ben-David — [Understanding Machine Learning (free)](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/)
- [Caltech ML Course — Learning Theory lectures](http://work.caltech.edu/lectures.html)
- Percy Liang — [CS229T Statistical Learning Theory](https://cs229t.stanford.edu/)

## Next

→ [[06_CLASSICAL_ML]] — specific algorithms built on this theoretical foundation
