# 01 — Linear Algebra: The Geometry of Data

Parent: [[00_CURRICULUM]] | Framework: [[00_TRANSFORMATION_FRAMEWORK]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Almost every bioinformatics dataset is secretly a **matrix**, and almost every analysis you'll do — clustering cells, finding marker genes, batch correction, PCA plots, even the embeddings inside AlphaFold — is **linear algebra**. If you understand this one module, the PCA plot in every single-cell paper stops being magic and becomes something you can *derive*.

### 2. The biology picture (no math symbols yet)

Imagine you ran a **single-cell RNA-seq** experiment. For **one cell**, you measured how strongly 3 genes are expressed:

> Cell A: *GeneX = 5, GeneY = 1, GeneZ = 0*

That ordered list of numbers — `[5, 1, 0]` — is called a **vector**. It's just "a cell described by numbers."

Now stack many cells on top of each other, one row per cell:

| cell | GeneX | GeneY | GeneZ |
|------|------|------|------|
| A | 5 | 1 | 0 |
| B | 4 | 2 | 0 |
| C | 0 | 1 | 6 |

That whole table is a **matrix**. **This is the single most important sentence in the module:**

> [!tip] The one idea
> A **vector** = one sample described as a list of numbers (one cell's gene profile).
> A **matrix** = a stack of samples (your whole expression table) **and also** a *machine that transforms vectors*. Both meanings are true at once — that dual nature is the whole game.

### 3. Build it from zero

**A vector is a point (or an arrow) in space.**
`[5, 1, 0]` means: go 5 along the GeneX axis, 1 along GeneY, 0 along GeneZ. With 3 genes you live in 3-dimensional space. Real data has 20,000 genes → a point in 20,000-dimensional space. You can't picture 20,000D, but the *rules* are identical to 2D, and that's why we learn them in 2D.

We write a vector as $v$. The little numbers inside are its **components**: $v = [5, 1, 0]$. The symbol $\mathbb{R}^n$ just means "a list of $n$ real numbers" — so cell A is a point in $\mathbb{R}^3$.

**Two things you can do to vectors:**

*Scale* (stretch) — multiply every component by a number $c$:
$$2 \cdot [5, 1, 0] = [10, 2, 0]$$
Biologically: the same cell type, sequenced twice as deeply.

*Add* — line them up component by component:
$$[5,1,0] + [4,2,0] = [9,3,0]$$
Biologically: pool two cells.

**The dot product = a similarity score between two cells.**
Take two cells $a$ and $b$. Multiply matching components, then add:
$$a \cdot b = a_1 b_1 + a_2 b_2 + a_3 b_3$$
For A = [5,1,0] and B = [4,2,0]: $a\cdot b = 5{\cdot}4 + 1{\cdot}2 + 0{\cdot}0 = 22$.

Why care? The dot product is secretly an **angle**:
$$a \cdot b = \lVert a\rVert \, \lVert b\rVert \cos\theta$$
Here $\lVert a \rVert$ ("the norm") is just the length of the arrow, $\sqrt{a_1^2+a_2^2+a_3^2}$, and $\theta$ is the angle between the two cell-arrows.

- Same direction → $\cos\theta = 1$ → cells have the **same expression pattern** (same cell type).
- Perpendicular → $\cos\theta = 0$ → unrelated patterns.

This "dot product = similarity" idea is *exactly* how **attention** in transformers decides which words matter ([[09_TRANSFORMERS_AND_ATTENTION]]) and how nearest-neighbor cell clustering works. Learn to read a dot product as "how aligned are these two things."

**A matrix transforms a vector.** Write a matrix as $M$. When you compute $Mv$, you feed the vector $v$ in and get a *new* vector out — the matrix has moved the point to a new location. A matrix can only ever **stretch, rotate, reflect, shear, or flatten** space — nothing else.

```
             ┌─────────────┐
   v  ──────►│  matrix  M  │──────►  Mv   (v moved to a new place)
[point in]   └─────────────┘   [point out]
```

Concretely, to compute $Mv$ you take the **dot product of each row of $M$ with the vector $v$**. That's it — matrix-vector multiply is just "a stack of dot products."

### 4. See it — Mermaid diagrams

**From table to points in space:**

```mermaid
flowchart LR
    T["RNA-seq table<br/>(cells x genes)"] --> R1["Cell A = 5,1,0"]
    T --> R2["Cell B = 4,2,0"]
    T --> R3["Cell C = 0,1,6"]
    R1 --> S["Gene-expression space<br/>(each cell is a point)"]
    R2 --> S
    R3 --> S
    S --> P["Nearby points = similar cells<br/>= high dot product"]
```

**A matrix is a machine that moves points:**

```mermaid
flowchart LR
    v["input vector v<br/>a point"] --> M{{"matrix M<br/>stretch / rotate / project"}}
    M --> Mv["output vector Mv<br/>the point, moved"]
```

**What PCA does (the payoff of this module):**

```mermaid
flowchart TD
    A["High-dimensional cell cloud<br/>20,000 genes"] --> B["Find the directions of<br/>MOST variation (eigenvectors)"]
    B --> C["Keep the top 2-3 directions"]
    C --> D["2D PCA plot<br/>cell types separate into clusters"]
```

### 5. Worked by hand (tiny numbers)

Let's transform cell A = $[5, 1]$ (using just GeneX, GeneY) with the matrix
$$M = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$$

Row-by-row dot products:
- New GeneX = $(2)(5) + (0)(1) = 10$
- New GeneY = $(0)(5) + (3)(1) = 3$

$$Mv = [10, 3]$$

This $M$ **stretched** GeneX by 2 and GeneY by 3 — like a normalization step that reweights genes. Notice the *directions* [1,0] and [0,1] didn't rotate; they only got longer. Directions that a matrix stretches **without rotating** are called **eigenvectors**, and the stretch factor is the **eigenvalue** $\lambda$:
$$Mv = \lambda v$$
For $M$ above, $[1,0]$ is an eigenvector with $\lambda = 2$, and $[0,1]$ is an eigenvector with $\lambda = 3$. **PCA = finding the eigenvectors of your data's covariance matrix** — the natural axes along which your cells vary the most.

### 6. Run it in Python

```python
import numpy as np

# Tiny expression matrix: 3 cells (rows) x 3 genes (cols)
X = np.array([
    [5, 1, 0],   # Cell A
    [4, 2, 0],   # Cell B
    [0, 1, 6],   # Cell C
], dtype=float)

# --- Dot product as similarity ---
A, B, C = X[0], X[1], X[2]
def cosine(u, v):
    return u @ v / (np.linalg.norm(u) * np.linalg.norm(v))
print("A vs B (expect HIGH):", round(cosine(A, B), 3))   # ~0.99 same type
print("A vs C (expect LOW): ", round(cosine(A, C), 3))   # ~0.03 different

# --- Matrix transforms a vector ---
M = np.array([[2, 0], [0, 3]])
v = np.array([5, 1])
print("M @ v =", M @ v)          # [10, 3] -> stretched

# --- PCA from scratch via eigenvectors of covariance ---
Xc = X - X.mean(axis=0)          # center the data
cov = (Xc.T @ Xc) / (len(X) - 1) # gene-gene covariance matrix
eigvals, eigvecs = np.linalg.eigh(cov)
print("Top principal direction:", eigvecs[:, -1])  # axis of most variance
```

Run it. Cells A and B (same type) score ~1.0; A vs C scores ~0. You just clustered cells with a dot product.

### 7. 🔗 How this connects

- **← Prerequisite:** none — this is the foundation. First read the map in [[00_CURRICULUM]].
- **→ Used next in:** [[02_CALCULUS_AND_AUTODIFF]] (derivatives are *local* linear maps — matrices again), [[06_CLASSICAL_ML]] (decision boundaries are planes defined by vectors), [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (each layer is a matrix multiply), [[09_TRANSFORMERS_AND_ATTENTION]] (attention = dot-product similarity).
- **⭐ Master patterns:** this note is where **"Everything is a distance"** and **"Everything is a basis change"** are born — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_01_NUMPY_LINEAR_ALGEBRA]] — build PCA from scratch and compress images with eigenvectors.

### 8. ✅ Check yourself

> [!question] Q1
> A cell is `[3, 4]`. What is its length (norm) $\lVert v \rVert$?
> > [!success]- Answer
> > $\sqrt{3^2 + 4^2} = \sqrt{25} = 5$.

> [!question] Q2
> Cells `[1, 0]` and `[0, 1]`. What is their dot product, and what does it say biologically?
> > [!success]- Answer
> > $1{\cdot}0 + 0{\cdot}1 = 0$. Perpendicular ⇒ completely different expression patterns ⇒ different cell types.

> [!question] Q3
> Compute $Mv$ for $M=\begin{bmatrix}1&1\\0&1\end{bmatrix}$, $v=[2,3]$. Did any direction get *rotated*?
> > [!success]- Answer
> > Row 1: $1{\cdot}2+1{\cdot}3=5$. Row 2: $0{\cdot}2+1{\cdot}3=3$. So $Mv=[5,3]$. This is a **shear** — it does rotate most vectors (e.g. $[0,1]\to[1,1]$), so those are *not* eigenvectors.

> [!question] Q4
> Why can we learn matrix rules in 2D even though real gene data is 20,000-D?
> > [!success]- Answer
> > The operations (scale, add, dot product, transform, eigenvectors) are defined identically in every dimension. 2D is just the version we can draw.

> [!question] Q5
> In one sentence: what does PCA compute, in the language of this primer?
> > [!success]- Answer
> > The **eigenvectors of the data's covariance matrix** — the natural axes along which cells vary most — then keeps the top few.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $\mathbb{R}^n$ | a list of $n$ numbers (a point in $n$-D space) |
| $M: \mathbb{R}^n \to \mathbb{R}^m$ | a matrix that takes $n$-D points and returns $m$-D points |
| $Mv = \lambda v$ | eigenvector: a direction only stretched (by $\lambda$), not rotated |
| $M = U\Sigma V^\top$ (SVD) | rotate → stretch → rotate; the general form of eigendecomposition |
| positive definite | "bowl-shaped" — every direction curves upward (a valid minimum) |
| null space | the directions a matrix flattens to zero (information it destroys) |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It goes further (SVD, four subspaces, condition number). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Matrices are not tables of numbers. They are *transformations of space*. Once you see every matrix operation as a geometric act, every ML algorithm becomes visually obvious.

---

## Theory

### The Wrong Mental Model

Most people see a matrix as a spreadsheet — rows and columns of numbers. This is wrong and blocks intuition for every ML concept that uses matrices (which is all of them).

### The Right Mental Model

A matrix **M** is a function that takes a vector and returns a new vector. It *transforms space*.

```
M: ℝⁿ → ℝᵐ          (maps n-dimensional space to m-dimensional space)

[2  0] [x]   [2x ]   x is stretched by 2 in the x-direction
[0  3] [y] = [3y ]   y is stretched by 3 in the y-direction

This matrix STRETCHES space — it's a scaling transformation.
```

Every matrix does *exactly one thing*: it rotates, reflects, stretches, shears, or projects the space it acts on. No exceptions.

---

### Fundamental Operations as Geometry

**Matrix-vector product** = apply a transformation to a vector
```
Mv = where does v land after the transformation M?
```

**Matrix-matrix product** = compose two transformations
```
AB = "first apply B, then apply A"
(not commutative: AB ≠ BA because order of transformations matters)
```

**Transpose** = "adjoint" / reverse the transformation in a specific sense
```
Mᵀ: if M maps ℝⁿ → ℝᵐ, then Mᵀ maps ℝᵐ → ℝⁿ
(Mv)·w = v·(Mᵀw) for all v, w  — fundamental identity
```

**Dot product** = similarity / projection
```
x·y = ||x|| ||y|| cos(θ)

If x and y point the same direction: cos(θ) = 1 → maximum similarity
If perpendicular: cos(θ) = 0 → zero similarity
If opposite: cos(θ) = -1 → maximum dissimilarity
```

The dot product is how attention mechanisms compute similarity. It's how cosine similarity works. It's how SVMs measure margin. **Learn to see dot products as angles.**

---

### Four Fundamental Subspaces

For any matrix M (m×n):

```
Column Space (range):   all possible Mv as v varies → what M can produce
Null Space (kernel):    all v where Mv = 0 → what M destroys
Row Space:              column space of Mᵀ → inputs that survive M
Left Null Space:        null space of Mᵀ

Rank = dim(column space) = dim(row space)
Rank + dim(null space) = n   (rank-nullity theorem)
```

**Why this matters for ML:**
- PCA lives in the column space of the data matrix
- Underdetermined systems (more unknowns than equations) have null space solutions
- Rank of weight matrix = effective number of features the layer uses
- Low-rank approximation (LoRA in LLMs) exploits that most weight matrices are low-rank

---

### Eigendecomposition: Finding the Natural Axes

An **eigenvector** of M is a vector that only gets scaled (not rotated) by M:

```
Mv = λv

v = eigenvector (the natural axis)
λ = eigenvalue (the stretch factor along that axis)
```

For a symmetric matrix M = QΛQᵀ where:
- Q = matrix of eigenvectors (the "natural coordinate system")
- Λ = diagonal matrix of eigenvalues (stretch factors)

```
Original axes:   [x, y] (arbitrary)
                   ↓
Natural axes:    eigenvectors of M (aligned with data variance)

This IS Principal Component Analysis.
```

**Eigendecomposition reveals the intrinsic structure of a transformation** — the axes along which it acts most strongly.

---

### Singular Value Decomposition (SVD): The Most Important Factorization

Any matrix M (m×n) can be decomposed as:

```
M = U Σ Vᵀ

U (m×m) = left singular vectors  (output space axes)
Σ (m×n) = diagonal singular values (stretch amounts)
V (n×n) = right singular vectors  (input space axes)

Geometrically: SVD shows what M does as:
1. Rotate the input (Vᵀ)
2. Scale along new axes (Σ)
3. Rotate the output (U)
```

**SVD applications in ML:**

| Application | How SVD is used |
|-------------|-----------------|
| PCA | Eigenvectors of data covariance = right singular vectors |
| Recommender systems | Matrix factorization ≈ truncated SVD |
| Image compression | Keep only top-k singular values |
| Pseudo-inverse | M⁺ = V Σ⁺ Uᵀ — least-squares solution |
| Low-rank approximation (LoRA) | Approximate weight matrix as UΣVᵀ with small rank |
| Condition number | σ_max / σ_min — measures numerical stability |

---

### Positive Definite Matrices: The Shape of Loss

A symmetric matrix M is **positive definite** if xᵀMx > 0 for all x ≠ 0.

```
What this means geometrically:
- All eigenvalues are positive
- The quadratic form xᵀMx is a bowl (elliptic paraboloid)
- M defines a valid "inner product" / distance metric
```

The **Hessian** of a loss function (matrix of second derivatives) tells you:
- If positive definite → you're at a local minimum (bowl-shaped)
- If negative definite → you're at a local maximum
- If indefinite → you're at a saddle point (most common in deep learning)

---

### Norms: Measuring Vector Size

```
L1 norm:  ||x||₁ = Σ|xᵢ|          → promotes sparsity (Lasso regularization)
L2 norm:  ||x||₂ = √(Σxᵢ²)        → promotes small weights (Ridge regularization)
L∞ norm:  ||x||∞ = max|xᵢ|         → captures worst-case element
Frobenius: ||M||_F = √(Σᵢⱼ mᵢⱼ²)  → L2 norm of all matrix elements
```

**Why L1 promotes sparsity**: the L1 ball is a diamond. The loss function's level sets hit the corners of the diamond first → corners have zeros → sparse solution.

---

## Key Concepts Reference

| Concept | Geometric Meaning | ML Use |
|---------|-------------------|--------|
| Dot product | Angle/projection | Cosine similarity, attention |
| Matrix mult | Composed transformations | Layer-by-layer processing |
| Rank | Dimensionality of column space | Model expressivity |
| Eigenvector | Transformation's natural axis | PCA, graph Laplacian |
| SVD | Rotation-scale-rotation decomposition | PCA, compression, LoRA |
| Positive definite | Bowl-shaped quadratic form | Convex optimization |
| Null space | What the transformation destroys | Degenerate data, over-parameterization |

---

## Lab Exercises

**Exercise 1**: Visualize matrix transformations.
```python
import numpy as np
import matplotlib.pyplot as plt

# Create a grid of points
t = np.linspace(0, 2*np.pi, 100)
circle = np.array([np.cos(t), np.sin(t)])

# Apply different transformations
transforms = {
    "Scale": np.array([[2, 0], [0, 0.5]]),
    "Rotate 45°": np.array([[0.707, -0.707], [0.707, 0.707]]),
    "Shear": np.array([[1, 1], [0, 1]]),
    "Project": np.array([[1, 0], [0, 0]]),
}

for name, M in transforms.items():
    transformed = M @ circle
    plt.figure()
    plt.plot(circle[0], circle[1], 'b-', label='Original')
    plt.plot(transformed[0], transformed[1], 'r-', label='Transformed')
    plt.title(name)
    plt.axis('equal')
    plt.legend()
    plt.show()
# Notice: the unit circle becomes an ellipse. The axes of the ellipse = eigenvectors!
```

**Exercise 2**: PCA from scratch using SVD.
```python
import numpy as np

# Generate correlated 2D data
np.random.seed(42)
mean = [0, 0]
cov = [[3, 2], [2, 2]]
X = np.random.multivariate_normal(mean, cov, 500)

# Center
X = X - X.mean(axis=0)

# SVD of data matrix
U, S, Vt = np.linalg.svd(X, full_matrices=False)

# Principal components = rows of Vt
pc1, pc2 = Vt[0], Vt[1]
print(f"PC1: {pc1}")  # direction of most variance
print(f"Variance explained: {S**2 / (S**2).sum()}")

# Project onto principal components
X_pca = X @ Vt.T  # transformed to principal component space

# Compare: eigendecomposition of covariance gives same result
cov_matrix = (X.T @ X) / (len(X) - 1)
eigenvalues, eigenvectors = np.linalg.eigh(cov_matrix)
# eigenvectors[:, -1] should match pc1 (up to sign)
```

**Exercise 3**: Understand rank via compression.
```python
from sklearn.datasets import load_digits
import numpy as np

digits = load_digits()
image = digits.images[0]  # 8x8 image

U, S, Vt = np.linalg.svd(image)

for k in [1, 2, 4, 8]:
    reconstructed = U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]
    error = np.linalg.norm(image - reconstructed)
    print(f"Rank {k}: reconstruction error = {error:.2f}")
# Low-rank matrices capture most information with few dimensions
```

---

## Gotchas / Traps

- **Commutativity**: AB ≠ BA in general. Always think about transformation ORDER.
- **Invertibility**: most large matrices encountered in ML are NOT invertible. Pseudo-inverse is used instead.
- **Numerical stability**: when condition number is large (σ_max/σ_min >> 1), small errors amplify. This is why weight normalization matters.
- **High dimensions defy intuition**: in 1000D, two random vectors are nearly always orthogonal. Nearest-neighbor distances collapse. Gaussian probability mass is in a thin shell. These phenomena break many low-dimensional intuitions.
- **Eigendecomposition vs SVD**: eigendecomposition only works for square matrices; SVD works for any matrix. Use SVD in practice.

## Resources

- [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) ← watch before reading anything else
- [Gilbert Strang MIT 18.06](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/)
- [Immersive Linear Algebra (interactive)](http://immersivemath.com/ila/)
- Strang "Introduction to Linear Algebra" — Chapter 6 (eigenvalues) and 7 (SVD)

## Next

→ [[02_CALCULUS_AND_AUTODIFF]] — how change propagates through these transformations
