# 06 — Classical ML: Algorithms as Geometric Assumptions

Parent: [[00_CURRICULUM]] | Prev: [[05_STATISTICAL_LEARNING_THEORY]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Before neural nets — and still today for tabular and omics data — these handful of algorithms are what you actually reach for to classify tumor vs normal from gene expression or to cluster cells into types. The secret that makes them easy: each one is just a different **shape assumption** about where the boundary between classes lives. Learn the shapes and you can pick the right tool and predict how it will fail.

### 2. The biology picture (no math symbols yet)

Picture a scatter plot of cells, positioned by two marker genes (one gene on each axis). Tumor cells cluster in one region, normal cells in another. **Classifying** means drawing a boundary that separates them; **clustering** means finding the blobs when you *don't* have labels. Each algorithm draws that boundary with a different built-in assumption:

- a **straight line** — linear / logistic regression,
- **whoever's nearest** — k-nearest-neighbors ("you are the average of your neighbors"),
- **axis-aligned boxes** — a decision tree ("if GeneA > 5 and GeneB < 2, then tumor"),
- the **widest possible empty street** between the classes — SVM,
- and for unlabeled data, **group into k blobs** — k-means.

### 3. Build it from zero

**The setup.** Each cell is a feature vector $x = [x_1, x_2, \dots]$ (the expression of each gene), a point in feature space — see [[01_LINEAR_ALGEBRA]]. A **classifier** carves this space into regions, one per class. The dividing surface is the **decision boundary**. The assumption an algorithm bakes in about that boundary's shape is its **inductive bias** (master pattern (4)).

**Linear regression** — fit a straight line/plane through points to predict a *number*:
$$\hat{y} = \theta_1 x_1 + \theta_2 x_2 + \dots + b = \theta^\top x + b$$
Here $\theta$ (theta) are the **weights**, $b$ the **intercept**. The term $\theta^\top x$ is just a dot product = a weighted sum of the genes (master pattern (1); see [[01_LINEAR_ALGEBRA]]).

**Logistic regression** — for yes/no labels. Take the same weighted sum $z = \theta^\top x + b$, then squash it into a probability between 0 and 1 with the **sigmoid**:
$$\sigma(z) = \frac{1}{1 + e^{-z}}$$
Predict tumor if $\sigma(z) > 0.5$, i.e. whenever $z > 0$. The boundary $\theta^\top x + b = 0$ is a **straight hyperplane**. Inductive bias: the classes are separable by a straight cut.

**k-Nearest Neighbors (kNN)** — no equation, no training. To label a new cell, find the $k$ closest training cells (by distance, master pattern (1)) and take the majority vote. The boundary can be wiggly. Bias: nearby points share labels. The choice of $k$ is a bias–variance knob (see [[05_STATISTICAL_LEARNING_THEORY]]): $k=1$ is high-variance, a large $k$ is high-bias.

**Decision tree** — ask yes/no threshold questions one feature at a time: "Is GeneA > 5?" then "Is GeneB < 2?" and so on. This carves feature space into **axis-aligned rectangles**. Bias: the boundary is built from horizontal and vertical steps, so a diagonal becomes a staircase.

**Support Vector Machine (SVM) — maximum margin.** Of all the straight lines that separate the classes, pick the one with the widest empty "street" on either side. The **margin** is the distance from the boundary to the nearest point, and SVM maximizes it. Only the cells touching the street's edges — the **support vectors** — define the boundary; the rest are irrelevant. A wider margin tends to generalize better. The **kernel trick** lets SVM bend the street into curves by implicitly measuring distances in a transformed space (master pattern (2), basis change).

**k-means clustering** — unlabeled. Pick a number $k$, then repeat two steps: (1) assign each cell to the nearest cluster **center**, (2) move each center to the mean of its assigned cells. Repeat until nothing moves. The result is $k$ blobs = putative cell types. Pure distance (master pattern (1)).

### 4. See it — Mermaid diagrams

**One question, five answers — each algorithm is a boundary shape:**

```mermaid
flowchart TD
    Q["How should the decision boundary look?"] --> L["Straight line<br/>logistic / linear regression"]
    Q --> N["Follow the neighbors<br/>kNN"]
    Q --> T["Axis-aligned boxes<br/>decision tree"]
    Q --> S["Widest separating street<br/>SVM"]
    Q --> K["No labels: find k blobs<br/>k-means"]
```

**Why SVM cares only about support vectors:**

```mermaid
flowchart LR
    A["Tumor points"] --> M["Boundary = middle of the widest street"]
    B["Normal points"] --> M
    M --> SV["Only support vectors touch the street edges"]
    SV --> G["Wide margin<br/>better generalization"]
```

**The k-means loop:**

```mermaid
flowchart TD
    I["Pick k initial centers"] --> AS["Assign each cell to nearest center"]
    AS --> UP["Move each center to mean of its cells"]
    UP --> CH{"Centers moved?"}
    CH -->|"yes"| AS
    CH -->|"no"| D["Done: k cell-type clusters"]
```

### 5. Worked by hand (tiny numbers)

Two marker genes. Four labeled training cells:

| cell | position [GeneA, GeneB] | label |
|---|---|---|
| 1 | [1, 1] | normal (0) |
| 2 | [2, 1] | normal (0) |
| 3 | [6, 5] | tumor (1) |
| 4 | [7, 7] | tumor (1) |

**Classify a new cell $N = [5, 5]$ with kNN, $k=3$**, using straight-line (Euclidean) distance. Compute each squared distance $ (\Delta_A)^2 + (\Delta_B)^2$:

- to cell 1: $(5-1)^2+(5-1)^2 = 16+16 = 32$
- to cell 2: $(5-2)^2+(5-1)^2 = 9+16 = 25$
- to cell 3: $(5-6)^2+(5-5)^2 = 1+0 = 1$
- to cell 4: $(5-7)^2+(5-7)^2 = 4+4 = 8$

Sort by distance: cell 3 (1), cell 4 (8), cell 2 (25), cell 1 (32). The 3 nearest are **cell 3 (tumor), cell 4 (tumor), cell 2 (normal)** → majority vote **2 tumor vs 1 normal → tumor**.

**Cross-check with logistic regression.** Suppose training gave weights $\theta = [1, 1]$, $b = -8$. For $N=[5,5]$:
$$z = (1)(5) + (1)(5) - 8 = 2, \qquad \sigma(2) = \frac{1}{1+e^{-2}} \approx 0.88 > 0.5 \Rightarrow \text{tumor}.$$
Two different geometric assumptions, same call.

### 6. Run it in Python

```python
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.neighbors import KNeighborsClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.cluster import KMeans

rng = np.random.default_rng(0)

# Two marker genes; two blobs = normal (label 0) and tumor (label 1)
normal = rng.normal([2, 2], 0.6, size=(40, 2))
tumor  = rng.normal([6, 6], 0.6, size=(40, 2))
X = np.vstack([normal, tumor])
y = np.array([0] * 40 + [1] * 40)

# Four classifiers = four different boundary shapes, same data
for name, clf in [
    ("logistic", LogisticRegression()),
    ("kNN(k=5)", KNeighborsClassifier(n_neighbors=5)),
    ("tree",     DecisionTreeClassifier(max_depth=3)),
    ("SVM-rbf",  SVC(kernel="rbf")),
]:
    clf.fit(X, y)
    print(f"{name:9s} train accuracy = {clf.score(X, y):.2f}")

# Unlabeled clustering: k-means rediscovers the two cell types without labels
km = KMeans(n_clusters=2, n_init=10, random_state=0).fit(X)
print("k-means cluster sizes:", np.bincount(km.labels_))
```

Run it. All four classifiers separate these easy blobs near-perfectly, and k-means recovers the two groups **without ever seeing the labels** — that's the difference between classification and clustering.

### 7. 🔗 How this connects

- **← Prerequisites:** [[01_LINEAR_ALGEBRA]] (dot products, hyperplanes, distances — the machinery of every boundary), [[05_STATISTICAL_LEARNING_THEORY]] (why max-margin and regularization generalize; the bias–variance knob hidden in $k$).
- **→ Used next in:** [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (when straight or boxy boundaries aren't enough, stack layers to bend space itself).
- **⭐ Master patterns:** **(1) everything is a distance** (kNN, k-means, the SVM margin), **(2) basis change** (the kernel trick), and **(4) inductive bias** (each algorithm's shape assumption) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_04_SVM_AND_KERNELS]] — build a max-margin classifier and watch kernels bend the boundary.

### 8. ✅ Check yourself

> [!question] Q1
> The true boundary between two cell types is clearly a diagonal line. Out of the box, which struggles more: a shallow decision tree or logistic regression? Why?
> > [!success]- Answer
> > The **decision tree** — its splits are axis-aligned, so it approximates a diagonal with a jagged staircase. Logistic regression draws a straight line at *any* angle, so it fits a diagonal boundary directly.

> [!question] Q2
> In kNN, what happens to the boundary as $k$ goes from 1 to $n$ (all points)? Answer in bias–variance terms.
> > [!success]- Answer
> > $k=1$ gives a jagged boundary that memorizes noise (low bias, high variance). Larger $k$ smooths it; $k=n$ predicts the overall majority everywhere (high bias, low variance). Pick $k$ to balance — see [[05_STATISTICAL_LEARNING_THEORY]].

> [!question] Q3
> What are support vectors, and why can you delete all the *other* training points without changing an SVM's boundary?
> > [!success]- Answer
> > Support vectors are the points sitting on the edges of the margin "street"; the boundary is defined entirely by them. Every other point is farther than the margin, so removing or moving it doesn't affect the widest-street solution.

> [!question] Q4
> k-means makes you choose $k$. In cell-typing, what does $k$ mean, and what's the risk of choosing it wrong?
> > [!success]- Answer
> > $k$ is the assumed number of cell types. Too small merges distinct types into one blob; too large splits one real type into artificial subclusters. With no labels to check against, $k$ must come from domain knowledge or heuristics (elbow / silhouette).

> [!question] Q5
> Why must you standardize (rescale) features before kNN or SVM, but it matters far less for a decision tree?
> > [!success]- Answer
> > kNN and SVM use **distances**, so a gene measured in large units would dominate the distance purely because of its scale. Standardizing puts genes on equal footing. A tree splits one feature at a time by a threshold, so any monotonic rescaling leaves the splits unchanged.

### 9. 🌉 Bridge into the advanced notes

You now have the geometric intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $h(x)$ | the model's prediction for input $x$ |
| $\theta^\top x + b$ | weighted sum of features plus intercept = a hyperplane |
| $\sigma(z) = 1/(1+e^{-z})$ | sigmoid: squashes a number into a 0–1 probability |
| margin $= 2/\lVert w\rVert$ | width of the SVM "street"; SVM maximizes it |
| $\alpha_i$, support vectors | weights nonzero only for the boundary-defining points |
| $K(x,z) = \varphi(x)\cdot\varphi(z)$ | kernel: a dot product in a transformed space (a bent boundary) |
| information gain, entropy $H$ | how much a tree split reduces label impurity |
| bagging / boosting | combine many trees to cut variance / cut bias |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (normal equations, the SVM dual, kernels, ensembles, gradient boosting, Naive Bayes). You now have the geometric intuition to follow it.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Every classical ML algorithm is a specific geometric assumption about decision boundaries. Once you see the geometry, you understand the algorithm, its strengths, and its failure modes.

---

## Theory

### The Fundamental Question

Given labeled data {(x₁,y₁), ..., (xₙ,yₙ)}, what function h(x) generalizes to new examples?

Every algorithm answers this differently based on its **inductive bias** (Pattern 4 from [[00_TRANSFORMATION_FRAMEWORK]]).

---

### Linear Regression: Projection onto Column Space

**Assumption**: y is a linear function of x plus Gaussian noise.

```
y = Xθ + ε,   ε ~ N(0, σ²I)

Solution (MLE = OLS):
θ* = (XᵀX)⁻¹ Xᵀy     (normal equations)

Geometric interpretation:
  ŷ = Xθ* is the PROJECTION of y onto the column space of X
  Residual (y - ŷ) is orthogonal to every column of X
```

```
         y (true output)
        /|
       / |
      /  |  ← residual (perpendicular to column space)
     /   |
ŷ ------ (projection onto column space of X)
```

**Ridge regression** (L2 regularization):
```
θ_Ridge = (XᵀX + λI)⁻¹ Xᵀy

Effect: shrinks eigenvalues of XᵀX, regularizes by adding λ to diagonal
Geometric: shrinks solution toward origin
Also fixes numerical issues when XᵀX is near-singular
```

**Lasso** (L1 regularization): solved by coordinate descent, produces sparse solutions.

---

### Logistic Regression: Linear Decision Boundary with Calibrated Probabilities

**Assumption**: class probability is a sigmoid of a linear combination of inputs.

```
P(y=1|x) = σ(θᵀx) = 1/(1 + exp(-θᵀx))

Decision boundary: θᵀx = 0   (a hyperplane in input space)
Log-odds: log(P(y=1)/P(y=0)) = θᵀx   (linear in x)

Training: maximize log-likelihood = minimize cross-entropy
No closed form → use gradient descent
```

**Why not just threshold linear regression for classification?**
Linear regression can output negative numbers or >1 — not valid probabilities. Logistic regression guarantees valid probabilities and is calibrated (if trained well).

---

### Support Vector Machines (SVMs): Maximum Margin

**Inductive bias**: among all hyperplanes that separate the classes, the one with the **largest margin** generalizes best.

```
Margin = minimum distance from any training point to the decision boundary
       = 2 / ||w||

Hard SVM:  find w, b that:
  - Correctly classifies all points: yᵢ(wᵀxᵢ + b) ≥ 1
  - Maximizes margin: minimize ||w||²

This is a convex quadratic program (provably global optimum)
```

**The Dual Form** (crucial insight):
```
Decision function: f(x) = Σᵢ αᵢ yᵢ (xᵢ · x) + b

Only SUPPORT VECTORS (training points with αᵢ > 0) contribute.
The decision boundary depends only on dot products with support vectors.

→ Replace xᵢ · x with K(xᵢ, x) = KERNEL TRICK
```

**The Kernel Trick**: implicitly map to high-dimensional feature space without computing the features explicitly.

```
K(x, z) = φ(x) · φ(z)    (kernel = implicit dot product in feature space)

Linear kernel:   K(x,z) = xᵀz
Polynomial:      K(x,z) = (xᵀz + c)ᵈ    (maps to degree-d polynomial features)
RBF (Gaussian):  K(x,z) = exp(-||x-z||²/(2σ²))  (maps to INFINITE-dimensional space)
```

SVMs with RBF kernel can separate any data that's separable — but they can overfit. Width σ controls complexity.

---

### Decision Trees: Recursive Partitioning

**Inductive bias**: the world is made of axis-aligned rectangular regions.

```
At each node, split on feature j at threshold t:
  left child:  {x : xⱼ ≤ t}
  right child: {x : xⱼ > t}

Splitting criterion: choose the (j, t) that maximizes information gain
  Information gain = H(parent) - (|left|/n H(left) + |right|/n H(right))
  H = entropy (for classification) or variance (for regression)
```

**Problems with single trees:**
- High variance (small change in data → different tree)
- Axis-aligned splits miss diagonal patterns

**Solution: ensembles.**

---

### Ensembles: The Power of Diversity

**Why ensembles work**: uncorrelated errors cancel when averaged.

```
If n models each have error ε independently:
  Average prediction error ≈ ε/n

If errors are correlated:
  Average prediction error ≈ ε (no improvement)

→ Diversity is essential
```

**Bagging (Bootstrap Aggregating)**: reduces variance
```
1. Create n bootstrap samples (sample with replacement)
2. Train n models on each sample
3. Average predictions (regression) / majority vote (classification)

Random Forest = Bagging + random feature subsets at each split
Extra randomness → lower correlation → lower variance
```

**Boosting**: reduces bias (and variance)
```
Boosting = sequentially train weak learners, each focusing on previous errors

AdaBoost:
  1. Train h₁ on data (equal weights)
  2. Increase weights for misclassified examples
  3. Train h₂ on reweighted data
  4. Repeat...
  Final: H(x) = sign(Σₜ αₜ hₜ(x))

Gradient Boosting (GBDT):
  1. Initialize f₀(x) = constant
  2. Compute residuals rᵢ = yᵢ - fₘ(xᵢ)    (negative gradient of loss)
  3. Fit tree hₘ to residuals
  4. fₘ₊₁ = fₘ + η · hₘ
  → XGBoost, LightGBM, CatBoost implement this with many tricks
```

**Gradient boosting is gradient descent in function space.** Each tree is a gradient step.

---

### k-Nearest Neighbors: Non-Parametric Baseline

**Inductive bias**: similar inputs have similar outputs.

```
h(x) = average (or majority vote) of k nearest training points

k=1: very low bias, very high variance
k=n: predict mean everywhere (maximum bias, zero variance)
k* = O(√n): optimal tradeoff
```

KNN is the theoretical foundation for understanding kernel methods and instance-based learning. It has no training phase — all computation is at inference time. Impractical for large datasets without approximate nearest-neighbor (ANN) structures (FAISS, HNSW).

---

### Naive Bayes: Probabilistic Feature Independence

```
P(y | x₁, x₂, ..., xₙ) ∝ P(y) · Π P(xᵢ | y)

"Naive" = assumes features are conditionally independent given the label
This is rarely true, but the classifier still works well in practice

Works well for: text classification (bag-of-words), spam detection
Fails when: feature correlations are important
```

---

### Algorithm Selection Guide

| Data characteristics | Recommended approach |
|---------------------|---------------------|
| Linear patterns, interpretability needed | Logistic/linear regression |
| Non-linear, tabular data, good baseline | Gradient Boosting (XGBoost/LightGBM) |
| High-dimensional inputs, max performance | Neural networks |
| Small dataset, non-linear | SVM + RBF kernel |
| Very small dataset | KNN or Naive Bayes |
| Need feature importance | Random Forest or Gradient Boosting |
| Interpretable non-linear | Decision tree (shallow) |

---

## Lab Exercises

**Exercise 1**: Implement linear regression from scratch and visualize the geometry.
```python
import numpy as np
import matplotlib.pyplot as plt

# Generate data
np.random.seed(42)
X = np.column_stack([np.random.randn(50), np.ones(50)])
true_theta = np.array([2, 1])
y = X @ true_theta + np.random.randn(50) * 0.5

# OLS: θ* = (XᵀX)⁻¹ Xᵀy
theta = np.linalg.solve(X.T @ X, X.T @ y)
print(f"Estimated: {theta}")
print(f"True:      {true_theta}")

# Residuals are orthogonal to X
y_hat = X @ theta
residuals = y - y_hat
print(f"Orthogonality check: {X.T @ residuals}")  # should be ~0
```

**Exercise 2**: Visualize SVM margins and support vectors.
```python
from sklearn.svm import SVC
from sklearn.datasets import make_classification
import numpy as np, matplotlib.pyplot as plt

X, y = make_classification(n_features=2, n_redundant=0, n_clusters_per_class=1,
                            random_state=42)

svm = SVC(kernel='rbf', C=1.0, gamma='scale')
svm.fit(X, y)

print(f"Support vectors: {svm.n_support_}")
print(f"Support vector indices: {svm.support_[:5]}")

# Visualize decision boundary
xx, yy = np.meshgrid(np.linspace(-3, 3, 200), np.linspace(-3, 3, 200))
Z = svm.decision_function(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)

plt.contourf(xx, yy, Z, levels=[-1, 0, 1], alpha=0.3)
plt.contour(xx, yy, Z, levels=[-1, 0, 1], linestyles=['--', '-', '--'], colors='k')
plt.scatter(X[:, 0], X[:, 1], c=y, cmap='bwr', alpha=0.7)
plt.scatter(svm.support_vectors_[:, 0], svm.support_vectors_[:, 1],
            s=200, facecolors='none', edgecolors='k', label='Support Vectors')
plt.title('SVM with RBF kernel')
plt.legend()
plt.show()
```

---

## Gotchas / Traps

- **Feature scaling is critical for SVMs and KNN** (both use distances). Always standardize features.
- **Logistic regression is linear** — it cannot model XOR patterns without feature engineering.
- **Gradient boosting overfits easily.** Use early stopping, tune n_estimators with cross-validation.
- **Random forests are usually better baselines than single decision trees** but rarely beat gradient boosting on tabular data.
- **Naive Bayes is surprisingly competitive on text** despite the independence assumption. The probabilities are not calibrated, but the ranking (which matters for classification) is often good.

## Resources

- Hastie, Tibshirani, Friedman — [Elements of Statistical Learning (free)](https://hastie.su.domains/ElemStatLearn/) ← definitive reference
- [Andrew Ng CS229 Notes](https://cs229.stanford.edu/lectures-spring2022/main_notes.pdf)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) ← best practical reference
- [distill.pub — Decision Trees](https://distill.pub/2021/gnn-intro/)

## Next

→ [[07_NEURAL_NETWORKS_FROM_SCRATCH]] — breaking through the linearity constraint
