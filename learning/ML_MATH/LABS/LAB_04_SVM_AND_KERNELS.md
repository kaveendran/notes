# LAB 04 — SVMs and the Kernel Trick: Maximum Margin Classifiers

Parent: [[../00_CURRICULUM]] | Theory: [[../06_CLASSICAL_ML]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the whole lab from zero using one biology example: telling **tumour cells from normal cells** by their gene expression. Every symbol is defined *before* it is used. Read it top-to-bottom; when you reach the **"Advanced track begins here"** divider you'll be ready for the real lab code below. Don't skip ahead.

### 1. Why you should care

**What you'll build:** a classifier that draws the *safest possible* boundary between two groups of cells — **tumour vs. normal** — and then a "kernel trick" that lets the same boundary bend to separate groups no straight line can.

### 2. The biology picture (no symbols)

Picture a two-gene marker panel measured in many biopsies. Each biopsy is one dot on a plot: horizontal axis = *GeneA* expression, vertical axis = *GeneB* expression. Red dots are confirmed **tumour**, green dots are **normal**. When a *new* biopsy arrives, you want to call it tumour or normal by which side of a boundary it lands on.

Many lines separate the two clouds — which is best? The SVM answer: the line with the **widest empty street** between the classes, leaving the most breathing room so noisy new samples are least likely to be misread. The few cells sitting right on the kerb of that street are the **support vectors** — remove any other cell and the boundary doesn't move.

Sometimes the clouds are tangled — e.g. tumour cells form a ring *around* normal cells. No straight line works. The **kernel trick** quietly lifts the data into a higher-dimensional space where a flat slice *does* separate them — without ever building that space by hand.

### 3. The key idea from zero

A straight boundary is described by a weight vector $w$ and an offset $b$. For a cell $x$ you compute a score
$$f(x) = w \cdot x + b,$$
where the dot product $w \cdot x = w_1 x_1 + w_2 x_2$ measures how far $x$ reaches along the direction $w$. The call is the **sign**: $f(x) > 0 \Rightarrow$ tumour $(+1)$, $f(x) < 0 \Rightarrow$ normal $(-1)$. The boundary is the set where $f(x) = 0$.

The **margin** is the width of the empty street, and it equals $\dfrac{2}{\lVert w \rVert}$ where $\lVert w \rVert$ is the length of $w$. A wider street means a *smaller* $\lVert w \rVert$, so SVM training solves
$$\min_{w,\,b}\ \tfrac{1}{2}\lVert w \rVert^2 \quad\text{subject to every cell being on its correct side by at least the margin.}$$

The magic: the solution depends only on **dot products between cells**, $x_i \cdot x_j$. So we can replace that dot product with a **kernel** $K(x_i, x_j)$ — a similarity computed *as if* the cells had been lifted by some map $\phi$ into a richer space:
$$K(x_i, x_j) = \phi(x_i)\cdot\phi(x_j),$$
without ever computing $\phi(x)$ itself. The **RBF kernel** $K(x_i,x_j)=\exp\!\big(-\gamma\,\lVert x_i-x_j\rVert^2\big)$ simply scores two cells by how *close* they sit — distance, once again.

### 4. See it — the lab pipeline

```mermaid
flowchart LR
    A["Gene-expression samples<br/>tumour vs normal"] --> B["Plot each cell as a point"]
    B --> C{"One straight line<br/>can separate them?"}
    C -->|"yes"| D["Linear SVM<br/>widest-margin line"]
    C -->|"no"| E["Kernel trick<br/>lift to richer space"]
    E --> F["Flat slice there<br/>equals curved boundary here"]
    D --> G["Support vectors<br/>define the boundary"]
    F --> G
    G --> H["Classify new biopsy<br/>by sign of the score"]
```

### 5. Warm-up by hand

Put normal cells at $x=[0,0]$ and $[1,0]$ (label $-1$) and tumour cells at $[3,0]$ and $[4,0]$ (label $+1$); only the first coordinate matters. The widest street sits halfway between the two nearest rivals, $[1,0]$ and $[3,0]$, so the boundary is at $x_1 = 2$ and the street runs from $1$ to $3$ (width $2$). Those two border cells are the **support vectors**.

Using the canonical rule "score $=+1$ at the tumour edge, $-1$ at the normal edge":
- at $[3,0]$: $3w_1 + b = +1$
- at $[1,0]$: $1w_1 + b = -1$

Subtract: $2w_1 = 2 \Rightarrow w_1 = 1$, then $b = -2$. Margin $= 2/\lVert w\rVert = 2/1 = 2$ ✓ (matches the street width). A new cell at $x_1=2.5$ scores $2.5-2 = 0.5 > 0 \Rightarrow$ **tumour**; at $x_1=1.5$ it scores $-0.5 < 0 \Rightarrow$ **normal**.

### 6. Setup in Python

```python
import numpy as np
from sklearn.svm import SVC

# 4 biopsies, 2 marker genes each (GeneA, GeneB)
X = np.array([[0., 0.],   # normal
              [1., 0.],   # normal
              [3., 0.],   # tumour
              [4., 0.]])  # tumour
y = np.array([-1, -1, +1, +1])   # labels in {-1, +1}

clf = SVC(kernel='linear', C=1e6).fit(X, y)   # large C -> hard margin
print("w =", clf.coef_[0], " b =", clf.intercept_[0])
print("support vectors:\n", clf.support_vectors_)
print("new cell [2.5, 0] ->", clf.predict([[2.5, 0]]))   # +1 tumour

# Swap one line to bend the boundary for tangled data:
# clf = SVC(kernel='rbf', gamma=0.5).fit(X, y)
```

### 7. 🔗 How this connects

- **← Applies:** [[06_CLASSICAL_ML]] — this lab is the hands-on build of the max-margin classifier from that module.
- **Builds on:** [[01_LINEAR_ALGEBRA]] — the whole method is dot products $w\cdot x$ and $x_i\cdot x_j$.
- **⭐ Master patterns:** (1) *everything is a distance* — the RBF kernel scores cells by closeness; (2) *everything is a basis change* — a kernel is an implicit change of coordinates $\phi$; (4) *inductive bias* — "prefer the widest margin" is the assumption that makes SVMs generalise. See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Map:** [[00_CURRICULUM]]

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> Two cells score $f(x)=+3$ and $f(x)=-0.2$. Which is predicted tumour, and which one is the model less sure about?
> > [!success]- Answer
> > $+3 \Rightarrow$ tumour, $-0.2 \Rightarrow$ normal. The $-0.2$ cell sits almost on the boundary, so the model is far less confident about it.

> [!question] Q2
> If you delete a training cell that is **not** a support vector, does the boundary change?
> > [!success]- Answer
> > No. Only the support vectors (the cells on the edge of the street) determine $w$ and $b$; every other cell is irrelevant to the boundary.

> [!question] Q3
> A boundary has $\lVert w \rVert = 4$. What is the margin width?
> > [!success]- Answer
> > $2/\lVert w\rVert = 2/4 = 0.5$. Bigger $\lVert w\rVert$ means a narrower street.

> [!question] Q4
> Why can the kernel trick separate a ring-shaped class without ever building the high-dimensional features?
> > [!success]- Answer
> > Training uses only dot products between cells. A kernel $K(x_i,x_j)=\phi(x_i)\cdot\phi(x_j)$ returns the dot product *in the lifted space* directly, so the explicit coordinates $\phi(x)$ are never needed.

> [!question] Q5
> In the RBF kernel, what does a **large** $\gamma$ do to each support vector's influence?
> > [!success]- Answer
> > It makes the Gaussian narrow, so each support vector only affects points very close to it — wiggly, local boundaries that can overfit. Small $\gamma$ = wide reach = smoother boundaries.

### 9. 🌉 Bridge into the lab

You now know the four ideas the code below implements: the **score** $w\cdot x + b$, the **max-margin** objective, the **support vectors**, and the **kernel** that swaps in for the dot product. The lab first solves the *primal* (find $w,b$ directly), then the *dual* (solve for the per-cell weights $\alpha_i$ — the form where only dot products appear, which is what makes kernels possible), then visualises kernels on tangled datasets. Same story, more detail.

---
### ⏭️ Advanced track begins here
---

> **What you build**: An SVM from scratch using the dual formulation and quadratic programming, then explore how different kernels transform the feature space. You will see WHY kernels work by visualizing the implicit feature map.

---

## Objective

1. Understand the SVM optimization problem (primal and dual)
2. Implement a linear SVM using scipy quadratic programming
3. Visualize support vectors and margins
4. See the kernel trick by visualizing the implicit feature transformation
5. Compare kernel behaviors on different datasets

---

## Setup

```python
pip install numpy matplotlib scipy scikit-learn
```

---

## Part 1: The Linear SVM — Primal and Dual

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import minimize
from sklearn.svm import SVC
from sklearn.datasets import make_blobs, make_moons, make_circles
from sklearn.preprocessing import StandardScaler

def plot_svm_boundary(clf, X, y, ax, title=''):
    """Plot decision boundary, margins, and support vectors"""
    h = 0.02
    x_min, x_max = X[:, 0].min() - 0.5, X[:, 0].max() + 0.5
    y_min, y_max = X[:, 1].min() - 0.5, X[:, 1].max() + 0.5
    xx, yy = np.meshgrid(np.arange(x_min, x_max, h),
                          np.arange(y_min, y_max, h))
    
    Z = clf.decision_function(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)
    
    ax.contourf(xx, yy, Z, levels=[-100, -1, 0, 1, 100],
                colors=['#ff9999', '#ffcccc', '#ccffcc', '#99ff99'], alpha=0.4)
    ax.contour(xx, yy, Z, levels=[-1, 0, 1], linestyles=['--', '-', '--'],
               colors=['red', 'black', 'green'], linewidths=[1, 2, 1])
    
    scatter = ax.scatter(X[:, 0], X[:, 1], c=y, cmap='RdYlGn', edgecolors='k', s=50)
    
    # Mark support vectors
    sv = clf.support_vectors_
    ax.scatter(sv[:, 0], sv[:, 1], s=200, facecolors='none',
               edgecolors='black', linewidths=2, label=f'SVs ({len(sv)})')
    
    ax.set_title(f'{title}\nMargin={2/np.linalg.norm(clf.coef_):.3f}' if hasattr(clf, 'coef_') else title)
    ax.legend(fontsize=8)
    return ax

# Generate linearly separable data
X, y = make_blobs(n_samples=100, centers=2, cluster_std=0.8, random_state=42)
y = 2*y - 1  # convert to {-1, +1}

# Train SVM with sklearn (hard margin)
svm_hard = SVC(kernel='linear', C=1e6)   # large C ≈ hard margin
svm_soft = SVC(kernel='linear', C=0.1)   # small C = softer margin

svm_hard.fit(X, y)
svm_soft.fit(X, y)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))
plot_svm_boundary(svm_hard, X, y, axes[0], 'Hard Margin SVM (C=1e6)')
plot_svm_boundary(svm_soft, X, y, axes[1], 'Soft Margin SVM (C=0.1)')
plt.suptitle('SVM: Effect of C (margin width control)')
plt.tight_layout()
plt.show()

print(f"Hard margin support vectors: {svm_hard.n_support_}")
print(f"Soft margin support vectors: {svm_soft.n_support_}")
print(f"\nDecision: sign(w·x + b) where w = {svm_hard.coef_[0].round(3)}, b = {svm_hard.intercept_[0]:.3f}")
```

---

## Part 2: SVM Dual from Scratch

```python
from scipy.optimize import minimize as sp_minimize

def svm_dual(X, y):
    """
    Solve SVM dual:
      maximize: Σ αᵢ - (1/2) Σᵢⱼ αᵢαⱼ yᵢyⱼ xᵢᵀxⱼ
      subject to: αᵢ ≥ 0, Σ αᵢyᵢ = 0
    
    Equivalently, minimize: (1/2) αᵀ Q α - 1ᵀα
    where Qᵢⱼ = yᵢyⱼ xᵢᵀxⱼ
    """
    n = len(y)
    
    # Q matrix: Q[i,j] = y[i]*y[j]*(x[i]·x[j])
    Q = np.outer(y, y) * (X @ X.T)
    
    # Objective: minimize 0.5 αᵀQα - 1ᵀα
    def objective(alpha):
        return 0.5 * alpha @ Q @ alpha - alpha.sum()
    
    def gradient(alpha):
        return Q @ alpha - np.ones(n)
    
    # Constraints: Σ αᵢyᵢ = 0
    constraints = {'type': 'eq', 'fun': lambda a: np.dot(a, y)}
    
    # Bounds: 0 ≤ αᵢ ≤ C (using C=1e6 for hard margin)
    C = 1e6
    bounds = [(0, C)] * n
    
    alpha0 = np.zeros(n)
    result = sp_minimize(objective, alpha0, jac=gradient,
                         method='SLSQP', bounds=bounds, constraints=constraints,
                         options={'maxiter': 1000})
    
    alphas = result.x
    
    # Recover primal variables
    # w = Σ αᵢ yᵢ xᵢ (only support vectors contribute)
    w = np.sum(alphas[:, None] * y[:, None] * X, axis=0)
    
    # Support vectors: αᵢ > threshold
    sv_mask = alphas > 1e-5
    sv_idx = np.where(sv_mask)[0]
    
    # b = yᵢ - wᵀxᵢ (average over support vectors for stability)
    b = np.mean([y[i] - w @ X[i] for i in sv_idx])
    
    return w, b, alphas, sv_idx

w, b, alphas, sv_idx = svm_dual(X, y)

print(f"Dual SVM results:")
print(f"  w = {w.round(4)}")
print(f"  b = {b:.4f}")
print(f"  Support vectors: {len(sv_idx)} out of {len(X)}")
print(f"  Margin width: {2/np.linalg.norm(w):.4f}")

# Compare with sklearn
print(f"\nSklearn SVM results:")
print(f"  w = {svm_hard.coef_[0].round(4)}")
print(f"  b = {svm_hard.intercept_[0]:.4f}")
```

---

## Part 3: The Kernel Trick Visualized

```python
# XOR problem: linearly inseparable in 2D

np.random.seed(42)
X_xor = np.random.randn(200, 2)
y_xor = (np.sign(X_xor[:, 0]) == np.sign(X_xor[:, 1])).astype(int) * 2 - 1
X_xor += 0.3 * np.random.randn(200, 2)  # add noise

print("XOR problem: linearly inseparable in 2D")
print("Linear SVM accuracy:", SVC(kernel='linear').fit(X_xor, y_xor).score(X_xor, y_xor))

# Polynomial kernel: K(x,z) = (xᵀz + 1)²
# Implicit feature map: [x₁, x₂] → [1, √2x₁, √2x₂, x₁², x₂², √2x₁x₂]

def poly_feature_map(X):
    """Explicit degree-2 polynomial features"""
    x1, x2 = X[:, 0], X[:, 1]
    return np.column_stack([
        np.ones(len(X)),       # 1
        np.sqrt(2)*x1,         # √2 x₁
        np.sqrt(2)*x2,         # √2 x₂
        x1**2,                 # x₁²
        x2**2,                 # x₂²
        np.sqrt(2)*x1*x2       # √2 x₁x₂
    ])

X_poly = poly_feature_map(X_xor)
print(f"After polynomial feature map: {X_xor.shape} → {X_poly.shape}")
print("Linear SVM in feature space:", SVC(kernel='linear').fit(X_poly, y_xor).score(X_poly, y_xor))

# Visualize: the kernel trick makes it linearly separable
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# Original space
ax = axes[0]
ax.scatter(X_xor[:, 0], X_xor[:, 1], c=y_xor, cmap='RdYlGn', alpha=0.7)
ax.set_title('XOR in original 2D space\n(not linearly separable)')
ax.set_xlabel('x₁')
ax.set_ylabel('x₂')

# 3D feature space (show x1, x2, x1*x2)
from mpl_toolkits.mplot3d import Axes3D
ax3d = fig.add_subplot(1, 3, 2, projection='3d')
ax3d.scatter(X_xor[:, 0], X_xor[:, 1], X_xor[:, 0]*X_xor[:, 1],
             c=y_xor, cmap='RdYlGn', alpha=0.5, s=20)
ax3d.set_xlabel('x₁')
ax3d.set_ylabel('x₂')
ax3d.set_zlabel('x₁x₂')
ax3d.set_title('In 3D feature space\n(linearly separable!)')

# SVM with polynomial kernel
svm_poly = SVC(kernel='poly', degree=2, coef0=1)
svm_poly.fit(X_xor, y_xor)
h = 0.05
xx, yy = np.meshgrid(np.arange(-3, 3, h), np.arange(-3, 3, h))
Z = svm_poly.predict(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)
axes[2].contourf(xx, yy, Z, alpha=0.4, cmap='RdYlGn')
axes[2].scatter(X_xor[:, 0], X_xor[:, 1], c=y_xor, cmap='RdYlGn', edgecolors='k', s=20)
axes[2].set_title(f'Polynomial SVM (degree=2)\nAccuracy: {svm_poly.score(X_xor, y_xor):.2%}')

plt.tight_layout()
plt.show()
```

---

## Part 4: Kernel Comparison on Different Datasets

```python
datasets = [
    ('Linear blobs', *make_blobs(n_samples=150, centers=2, random_state=42)),
    ('Moons', *make_moons(n_samples=150, noise=0.1, random_state=42)),
    ('Circles', *make_circles(n_samples=150, noise=0.05, factor=0.5, random_state=42)),
]

kernels = ['linear', 'poly', 'rbf']
Cs = [1, 1, 1]

fig, axes = plt.subplots(3, 3, figsize=(12, 12))

for row, (dataset_name, X_d, y_d) in enumerate(datasets):
    X_d = StandardScaler().fit_transform(X_d)
    
    for col, kernel in enumerate(kernels):
        svm = SVC(kernel=kernel, degree=3, gamma='scale', C=1.0)
        svm.fit(X_d, y_d)
        
        ax = axes[row, col]
        h = 0.05
        x_min, x_max = X_d[:, 0].min() - 0.5, X_d[:, 0].max() + 0.5
        y_min, y_max = X_d[:, 1].min() - 0.5, X_d[:, 1].max() + 0.5
        xx, yy = np.meshgrid(np.arange(x_min, x_max, h), np.arange(y_min, y_max, h))
        
        Z = svm.predict(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)
        ax.contourf(xx, yy, Z, alpha=0.3, cmap='RdYlGn')
        ax.scatter(X_d[:, 0], X_d[:, 1], c=y_d, cmap='RdYlGn', edgecolors='k', s=30)
        ax.scatter(svm.support_vectors_[:, 0], svm.support_vectors_[:, 1],
                   s=100, facecolors='none', edgecolors='black', linewidths=1.5)
        ax.set_title(f'{dataset_name}\n{kernel} kernel ({svm.score(X_d, y_d):.2%})', fontsize=9)

plt.suptitle('SVM with different kernels on different datasets', fontsize=13)
plt.tight_layout()
plt.show()
```

---

## Part 5: RBF Kernel Gamma Effect

```python
# Gamma controls the "reach" of each support vector
# High gamma → narrow Gaussians → support vectors have local influence → overfitting
# Low gamma → wide Gaussians → global influence → underfitting

X_m, y_m = make_moons(n_samples=200, noise=0.15, random_state=42)
X_m = StandardScaler().fit_transform(X_m)

gammas = [0.01, 0.1, 1, 10, 100]

fig, axes = plt.subplots(1, len(gammas), figsize=(20, 4))

for ax, gamma in zip(axes, gammas):
    svm = SVC(kernel='rbf', gamma=gamma, C=1)
    svm.fit(X_m, y_m)
    
    xx, yy = np.meshgrid(np.linspace(-3, 3, 200), np.linspace(-2.5, 2.5, 200))
    Z = svm.predict(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)
    ax.contourf(xx, yy, Z, alpha=0.4, cmap='RdYlGn')
    ax.scatter(X_m[:, 0], X_m[:, 1], c=y_m, cmap='RdYlGn', edgecolors='k', s=20)
    ax.set_title(f'γ={gamma}\nSVs={svm.n_support_.sum()}\nacc={svm.score(X_m,y_m):.2%}', fontsize=9)
    ax.axis('equal')

plt.suptitle('RBF kernel: effect of gamma (width of Gaussian)')
plt.tight_layout()
plt.show()
```

---

## What You Should Notice

1. **Support vectors are the only training points that determine the boundary** — all others could be removed without changing the model.
2. **The kernel trick works by mapping to a feature space** where the data is linearly separable. You never compute the features explicitly — just the dot products (kernel evaluations).
3. **RBF kernel with high gamma → complex, wiggly boundaries** (overfitting). Low gamma → smooth, global boundaries.
4. **Margin is maximized** — this is what makes SVMs work well. The maximum-margin classifier is the one that most confidently separates the classes.
5. **The dual formulation** shows that the solution depends only on dot products between training points — this is why the kernel trick is possible.

→ Next: [[LAB_05_CNN_FROM_SCRATCH]] — convolutional layers built by hand
