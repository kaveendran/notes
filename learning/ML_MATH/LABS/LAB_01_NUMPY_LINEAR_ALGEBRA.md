# LAB 01 — PCA From Scratch: Eigenfaces and Image Compression

Parent: [[../00_CURRICULUM]] | Theory: [[../01_LINEAR_ALGEBRA]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** is your on-ramp into the lab. It rebuilds the one idea this lab implements — **PCA** — from zero, using a gene-expression example, so every symbol makes sense before you touch the code. Read it top-to-bottom; when you hit the **"Advanced track begins here"** divider, the original lab steps below will feel like a natural next move, not a wall of NumPy.

### 1. Why you should care

**What you'll build:** PCA from scratch in NumPy that squashes a high-dimensional table of samples down to a 2-D picture where groups separate on their own. In biology this is the plot at the top of nearly every single-cell RNA-seq paper: thousands of genes per cell collapsed into a 2-D scatter where cell types fall into visible clusters. You're not calling a library — **you are the lab**, implementing every step.

### 2. The biology picture

Keep this dataset in your head the whole lab. You measured the expression of many genes across many cells. That is a big table: one row per cell, one column per gene. You cannot eyeball a 20,000-column table, and you certainly cannot plot it. What you *want* is a map where **similar cells sit close together and different cell types form separate islands**. PCA finds the two or three "super-directions" in the data that carry the most variation and uses them as the x- and y-axes of that map. The lab uses 8×8 digit images (64 "genes" per image) instead of cells, but it is the exact same move: 64 numbers per sample → a handful of meaningful axes. Think "eigen-cells."

### 3. The key idea from zero

One sample is a **vector** — an ordered list of numbers. A cell measured on 3 genes is $x = [5, 1, 0]$, a point in 3-D space. Stack all samples as rows and you get the **data matrix** $X$.

Directions in that space are not equally interesting. Along some the cells barely differ; along others they spread out a lot. **Variance** = how spread out the data is along a direction. PCA asks: *which direction has the maximum variance?* That is principal component 1 (PC1). The next-most-spread direction perpendicular to it is PC2, and so on.

Those special directions are the **eigenvectors** of the data's **covariance matrix** $C$. An eigenvector $v$ is a direction the matrix only *stretches*, never rotates:
$$C v = \lambda v$$
The stretch factor $\lambda$ (the **eigenvalue**) is exactly the variance along that direction. So "find the directions of most variation" literally means "find the eigenvectors with the biggest eigenvalues." Rewriting your data in these new axes is a **change of basis** — same cells, smarter coordinate system. Keep the top 2 axes and you have your 2-D map; that is the whole lab.

(The lab computes these axes with the **SVD**, $X = U\Sigma V^\top$, a more numerically stable route to the same eigenvectors — the rows of $V^\top$ are your principal components.)

### 4. See it — the lab pipeline

```mermaid
flowchart TD
    A["Data matrix X<br/>samples x features"] --> B["Center<br/>subtract the mean"]
    B --> C["Covariance or SVD<br/>find directions of most variance"]
    C --> D["Eigenvectors sorted<br/>by eigenvalue lambda"]
    D --> E["Keep top k directions<br/>the principal components"]
    E --> F["Project data onto them"]
    F --> G["2D map<br/>cell types or digits separate"]
    F --> H["Reconstruct with k axes<br/>equals image compression"]
```

### 5. Warm-up by hand

Take two "genes" and three tiny samples:
$$X = \begin{bmatrix} 2 & 0 \\ 0 & 0 \\ -2 & 0 \end{bmatrix}$$

The column means are both $0$, so the data is already centered. Look at it: everything moves along the **GeneX axis**; GeneY is always $0$. So the direction of maximum variance is obviously $[1, 0]$ — that is PC1, no calculation needed.

Confirm with variance. Along GeneX the values are $\{2, 0, -2\}$; variance $= \frac{2^2 + 0^2 + (-2)^2}{3-1} = \frac{8}{2} = 4$. Along GeneY the values are all $0$; variance $= 0$. PCA keeps the $\lambda = 4$ direction and discards the $\lambda = 0$ one. You just compressed 2-D data to 1-D while losing **nothing** — because the second direction carried no information.

### 6. Setup in Python

```python
import numpy as np

# Tiny "expression" matrix: 3 samples (rows) x 2 genes (cols)
X = np.array([
    [ 2.0, 0.0],
    [ 0.0, 0.0],
    [-2.0, 0.0],
])

# The core PCA move, in 4 lines:
Xc = X - X.mean(axis=0)                             # 1. center
U, S, Vt = np.linalg.svd(Xc, full_matrices=False)  # 2. SVD
pc1 = Vt[0]                                         # 3. top principal direction
X_1d = Xc @ Vt[:1].T                               # 4. project -> 1 number per sample

print("PC1 direction:", pc1)                       # ~[1, 0] : the GeneX axis
print("variance per axis:", S**2 / (len(X) - 1))   # [4, 0]
```

The lab expands exactly this skeleton into a reusable `pca_from_scratch(X, n_components)` and points it at 1797 digit images shaped `(1797, 64)`. Same four steps, bigger matrix.

### 7. 🔗 How this connects

- **← Applies the module:** [[01_LINEAR_ALGEBRA]] — vectors, dot products, eigenvectors, and change of basis are the entire machinery here.
- **⭐ Master patterns:** this lab is pattern **(2) Everything is a basis change** (PCA = rotate into the data's natural axes) resting on pattern **(1) Everything is a distance** (variance and similarity are measured with dot products). See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Back to the map:** [[00_CURRICULUM]].

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> Your data is a table of 500 cells and 2000 genes. Before any code, what is the shape of $X$, and what is one row?
> > [!success]- Answer
> > $X$ is $500 \times 2000$ (samples as rows, features as columns). One row is a single cell's 2000-gene expression vector — one point in 2000-D space.

> [!question] Q2
> Why does PCA **center** the data (subtract the mean) as step 1?
> > [!success]- Answer
> > Variance and the covariance matrix are measured *around the mean*. Skip centering and PC1 tends to just point at the data's offset from the origin instead of the direction the samples actually spread.

> [!question] Q3
> An eigenvector of the covariance matrix has eigenvalue $\lambda = 0$. What does that direction mean, and can you drop it safely?
> > [!success]- Answer
> > Zero variance along it — every sample has the same value there, so it carries no information. Dropping it loses nothing. That is exactly why PCA can compress.

> [!question] Q4
> You keep only the top 2 of 64 principal components. In one phrase, what have you produced?
> > [!success]- Answer
> > A 2-D map (a scatter plot) of your samples along their two highest-variance directions — the picture where clusters become visible.

> [!question] Q5
> Reconstructing a digit from its top-$k$ components and comparing to the original measures what, and which master pattern is that?
> > [!success]- Answer
> > Reconstruction error — a **distance** between the original and its approximation (pattern (1)). Small $k$ = more compression = larger error; $k=64$ = lossless.

### 9. 🌉 Bridge into the lab

You now know the four moves — center, find eigen-directions (via SVD), keep the top $k$, project — and why each one matters. The lab below turns that skeleton into real code on digit images and faces: you will watch principal components appear as ghostly "eigendigits," compress images, and use PCA to speed up a classifier. Start at **Objective** and code along.

---
### ⏭️ Advanced track begins here
---

> **What you build**: Principal Component Analysis from scratch using only NumPy — applied to compress handwritten digit images. You will see eigendecomposition reveal the "natural axes" of the data.

---

## Objective

1. Implement PCA from scratch (SVD method)
2. Visualize the principal components as images ("eigendigits")
3. Compress images using top-k components and measure reconstruction quality
4. Understand the geometry: data lives near a low-dimensional subspace

---

## Setup

```python
pip install numpy matplotlib scikit-learn
```

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_digits, fetch_olivetti_faces

np.random.seed(42)
```

---

## Part 1: PCA from Scratch

```python
def pca_from_scratch(X, n_components):
    """
    X: (n_samples, n_features) - each row is a data point
    Returns: components, explained_variance, X_projected
    """
    # Step 1: center the data
    mean = X.mean(axis=0)
    X_centered = X - mean
    
    # Step 2: compute covariance matrix
    # cov = X_centered.T @ X_centered / (n-1)
    # But for PCA, we use SVD directly on the data matrix (more numerically stable)
    
    # Step 3: SVD of centered data matrix
    U, S, Vt = np.linalg.svd(X_centered, full_matrices=False)
    
    # Principal components = rows of Vt (right singular vectors)
    components = Vt[:n_components]  # (n_components, n_features)
    
    # Explained variance = singular values squared / (n-1)
    explained_variance = S[:n_components]**2 / (len(X) - 1)
    total_variance = (S**2 / (len(X) - 1)).sum()
    explained_ratio = explained_variance / total_variance
    
    # Project data onto principal components
    X_projected = X_centered @ components.T  # (n_samples, n_components)
    
    # Reconstruction from n_components
    X_reconstructed = X_projected @ components + mean
    
    return components, explained_ratio, X_projected, X_reconstructed, mean

# Load digits dataset (1797 images, 8x8 = 64 features)
digits = load_digits()
X = digits.data.astype(float)    # (1797, 64)
y = digits.target

print(f"Data shape: {X.shape}")
print(f"Image resolution: 8×8 = {X.shape[1]} pixels")
print(f"Number of classes: {len(np.unique(y))}")
```

---

## Part 2: Analyze Explained Variance

```python
# Run PCA with all components
_, explained_ratio, _, _, _ = pca_from_scratch(X, n_components=min(X.shape))

# Plot cumulative explained variance
cumulative = np.cumsum(explained_ratio)

plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.plot(explained_ratio[:30], 'bo-', markersize=4)
plt.xlabel('Principal Component')
plt.ylabel('Explained Variance Ratio')
plt.title('Individual explained variance')

plt.subplot(1, 2, 2)
plt.plot(cumulative[:64], 'ro-', markersize=4)
plt.axhline(y=0.95, color='g', linestyle='--', label='95%')
plt.xlabel('Number of Components')
plt.ylabel('Cumulative Explained Variance')
plt.title('Cumulative explained variance')
plt.legend()
plt.tight_layout()
plt.show()

# Find k for 95% variance
k_95 = np.argmax(cumulative >= 0.95) + 1
print(f"\n{k_95} components explain 95% of variance (out of 64 features)")
print(f"Compression ratio: {64/k_95:.1f}x")
```

---

## Part 3: Visualize Principal Components ("Eigendigits")

```python
components, explained_ratio, X_proj, X_recon, mean = pca_from_scratch(X, n_components=16)

# The mean face / digit
plt.figure(figsize=(12, 4))
plt.subplot(2, 9, 1)
plt.imshow(mean.reshape(8, 8), cmap='gray')
plt.title('Mean', fontsize=8)
plt.axis('off')

# The first 16 principal components
for i in range(16):
    plt.subplot(2, 9, i + 2)
    plt.imshow(components[i].reshape(8, 8), cmap='seismic', vmin=-0.4, vmax=0.4)
    plt.title(f'PC{i+1}\n{explained_ratio[i]:.1%}', fontsize=7)
    plt.axis('off')

plt.suptitle('Mean digit + First 16 Principal Components', fontsize=12)
plt.tight_layout()
plt.show()

# Key insight: PC1 captures the most variance — it distinguishes the most common
# pattern variation across all digits. Each PC is a "direction of variation."
```

---

## Part 4: Reconstruction Quality vs. Number of Components

```python
n_components_list = [1, 2, 4, 8, 16, 32, 64]
sample_digit = X[0]  # first digit

fig, axes = plt.subplots(1, len(n_components_list) + 1, figsize=(14, 2))

axes[0].imshow(sample_digit.reshape(8, 8), cmap='gray')
axes[0].set_title('Original', fontsize=8)
axes[0].axis('off')

for idx, k in enumerate(n_components_list):
    components, _, X_proj, X_recon, mean = pca_from_scratch(X, n_components=k)
    
    # Reconstruct the sample digit
    recon = X_proj[0] @ components + mean
    
    # Compute reconstruction error
    error = np.linalg.norm(sample_digit - recon)
    
    axes[idx + 1].imshow(recon.reshape(8, 8), cmap='gray')
    axes[idx + 1].set_title(f'k={k}\nerr={error:.1f}', fontsize=7)
    axes[idx + 1].axis('off')

plt.suptitle('Reconstruction quality vs. number of components', fontsize=11)
plt.tight_layout()
plt.show()
```

---

## Part 5: PCA as a Classifier Preprocessor

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score

# Compare accuracy with different numbers of components
n_components_range = [2, 4, 8, 16, 32, 64]
accuracies = []

for k in n_components_range:
    components, _, X_proj, _, _ = pca_from_scratch(X, n_components=k)
    
    clf = LogisticRegression(max_iter=1000, random_state=42)
    scores = cross_val_score(clf, X_proj, y, cv=5)
    accuracies.append(scores.mean())
    print(f"k={k:3d} components: accuracy = {scores.mean():.3f}")

plt.figure(figsize=(8, 4))
plt.plot(n_components_range, accuracies, 'bo-')
plt.xlabel('Number of PCA components')
plt.ylabel('5-fold CV Accuracy')
plt.title('Classification accuracy vs. PCA dimensionality')
plt.axvline(x=k_95, color='r', linestyle='--', label=f'95% variance (k={k_95})')
plt.legend()
plt.show()

# Observation: accuracy plateaus well before k=64
# Most discriminative information is in a few components
```

---

## Part 6 (Bonus): Face Compression with Eigenfaces

```python
# Load Olivetti faces (400 faces, 64×64 = 4096 features)
faces = fetch_olivetti_faces()
X_faces = faces.data  # (400, 4096)

components_f, explained_f, _, X_recon_faces, mean_f = pca_from_scratch(X_faces, n_components=50)

# Show first 16 eigenfaces
fig, axes = plt.subplots(2, 8, figsize=(16, 5))
for i, ax in enumerate(axes.ravel()):
    ax.imshow(components_f[i].reshape(64, 64), cmap='gray')
    ax.set_title(f'EF{i+1}\n{explained_f[i]:.1%}', fontsize=7)
    ax.axis('off')
plt.suptitle('First 16 Eigenfaces')
plt.tight_layout()
plt.show()

print(f"\n50 eigenfaces explain {explained_f.sum():.1%} of face variance")
print(f"Compression: 4096 → 50 features ({4096/50:.0f}x compression)")
```

---

## What You Should Notice

1. **The first principal component** is the direction of maximum variance. For digits, it might capture "overall darkness."
2. **Eigendigits/eigenfaces look like blurry combinations** of the original images — they are the axes along which data varies most.
3. **Most variance is in a few components.** 95% of variance from 64 features fits in ~20 components.
4. **Reconstruction improves with more components.** With k=64, you get perfect reconstruction (lossless).
5. **Classification accuracy plateaus early.** Most discriminative information is in the first 20-30 components — the rest is noise.

---

## The Geometry

```
64D data lives near a ~20D subspace.
PCA finds that subspace by finding the directions of maximum variance.

This is why deep networks work: high-dimensional data (images, text)
lies near low-dimensional manifolds. PCA is the linear version of finding that manifold.
Neural networks find the non-linear version.
```

→ Next: [[LAB_02_BACKPROP_FROM_SCRATCH]] — build the training algorithm from scratch
