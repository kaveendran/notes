# LAB 05 — CNN From Scratch: Convolutions, Pooling, and MNIST

Parent: [[../00_CURRICULUM]] | Theory: [[../08_DEEP_LEARNING_ARCHITECTURES]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the lab from zero. Biology framing: a CNN is the machine that reads a **microscopy image** and calls the cell type. We practise on handwritten digits (MNIST) because they are the same shape as a cropped cell image but easy to eyeball. Every symbol is defined *before* use. Read top-to-bottom; stop at the **"Advanced track begins here"** divider — the real lab is below it.

### 1. Why you should care

**What you'll build:** a convolutional neural network (CNN) by hand — the exact machinery that reads a microscopy field and says "mitotic / not mitotic" or "tumour / normal tissue." You implement the sliding-filter operation yourself, then train it on MNIST digits as a friendly stand-in for cell images.

### 2. The biology picture (no symbols)

A microscopy image is a grid of pixels. A pathologist never reads pixels one by one — they hunt for *local patterns*: an edge, a membrane, a dark round nucleus, a texture. And a nucleus looks like a nucleus whether it sits top-left or bottom-right of the slide. A CNN builds in exactly that assumption: **learn one small pattern-detector, then slide it across the whole image**. MNIST digits are $28\times28$ grayscale grids — same shape as a cropped cell, but you can instantly check whether a picture is a 3 or an 8.

### 3. The key idea from zero

A **convolution** slides a small grid of numbers — a **filter** $W$ (say $3\times3$) — over the image $X$. At each location it lays the filter on a patch, multiplies matching pixels, and sums them to one number:
$$(X * W)_{i,j} = \sum_{u}\sum_{v} X_{i+u,\;j+v}\; W_{u,v}.$$
That sum is exactly a **dot product** between the filter and the local patch — a similarity score. A large output means "the pattern this filter looks for is present here." The full grid of these outputs is a **feature map**. Different filters spot different things (a vertical edge, a blob). Then **max pooling** shrinks each feature map by keeping only the strongest response in each little window, so the detection survives a few pixels of shift. Stack these local operations and simple edge-detectors **compose** into detectors for whole shapes — nucleus, then cell, then tissue class.

### 4. See it — the lab pipeline

```mermaid
flowchart LR
    A["Input image<br/>28x28 pixels"] --> B["Convolution<br/>slide filters to feature maps"]
    B --> C["ReLU<br/>keep positive responses"]
    C --> D["Max pooling<br/>shrink, keep strongest"]
    D --> E["Deeper conv<br/>combine simple patterns"]
    E --> F["Flatten to a vector"]
    F --> G["Dense layer plus softmax<br/>class scores"]
    G --> H["Predicted digit or cell type"]
```

### 5. Warm-up by hand

Take a $3\times3$ patch straddling a dark-to-bright edge and a vertical-edge filter:
$$\text{patch}=\begin{bmatrix}0&0&9\\0&0&9\\0&0&9\end{bmatrix},\qquad W=\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix}.$$
Multiply elementwise and sum: each row gives $0(-1)+0(0)+9(1)=9$, and three rows give $27$ — a big positive number, "strong vertical edge here." Run the same filter on a flat patch (all $5$s): each row gives $5(-1)+5(0)+5(1)=0$, sum $0$ — "no edge." Computing that one number at every position produces the feature map.

**Max pooling** on a $2\times2$ window $\begin{bmatrix}1&3\\5&6\end{bmatrix}$ keeps just $6$ — the strongest response, throwing away exact position.

### 6. Setup in Python

```python
import numpy as np

# One tiny grayscale image: left half dark, right half bright (a vertical edge)
img = np.array([[0,0,0,9,9,9],
                [0,0,0,9,9,9],
                [0,0,0,9,9,9],
                [0,0,0,9,9,9]], dtype=float)   # shape (H=4, W=6)

# A 3x3 vertical-edge filter
W = np.array([[-1,0,1],
              [-1,0,1],
              [-1,0,1]], dtype=float)

def conv_one(patch, W):        # a single sliding-window dot product
    return (patch * W).sum()

# Slide over one valid position straddling the edge
patch = img[0:3, 2:5]
print("feature at (0,2):", conv_one(patch, W))   # large -> edge detected
print("image shape:", img.shape, " filter shape:", W.shape)
```

### 7. 🔗 How this connects

- **← Applies:** [[08_DEEP_LEARNING_ARCHITECTURES]] — this lab hand-builds the convolutional architecture from that module.
- **Builds on:** [[01_LINEAR_ALGEBRA]] — every filter application is a dot product between the filter and a patch.
- **⭐ Master patterns:** (4) *inductive bias* — weight sharing and locality (a nucleus is a nucleus anywhere) is the assumption baked into a CNN; (6) *local ops compose* — small local detectors stack into detectors for whole objects. See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Map:** [[00_CURRICULUM]]

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> A convolution output is one large positive number at a location. What does that mean?
> > [!success]- Answer
> > The filter's pattern (e.g. a vertical edge) is strongly present in the patch at that location — the filter–patch dot product is large.

> [!question] Q2
> Why does one $3\times3$ filter need only 9 numbers to cover a whole $28\times28$ image, while a fully-connected layer would need hundreds of weights per pixel?
> > [!success]- Answer
> > Weight sharing: the same 9-number filter slides everywhere, so one pattern-detector serves every location. A dense layer instead learns a separate weight for every pixel-to-neuron pair.

> [!question] Q3
> Max-pool this window: $\begin{bmatrix}2&1\\4&3\end{bmatrix}$. What comes out, and what is lost?
> > [!success]- Answer
> > $4$. You keep the strongest response but lose *where* in the window it was — a small shift no longer changes the output.

> [!question] Q4
> In backprop through max pooling, which input positions receive a gradient?
> > [!success]- Answer
> > Only the position that held the maximum in each window; all other positions get zero gradient.

> [!question] Q5
> Early filters in a trained CNN detect edges and textures, not digits. Where does digit recognition come from?
> > [!success]- Answer
> > From composing feature maps in deeper layers and the final dense layers — simple local patterns combine into whole-shape detectors (pattern 6, local ops compose).

### 9. 🌉 Bridge into the lab

You now know the three moving parts the code implements: **convolution** (a filter sliding as a dot product), **max pooling** (keep the strongest, gain shift-tolerance), and **backprop** through both (send the gradient back only where it came from). The lab builds each in raw NumPy — first a slow readable loop, then a fast `im2col` version that turns convolution into one matrix multiply — then trains a real CNN on MNIST and visualises the learned filters. Same ideas, full detail.

---
### ⏭️ Advanced track begins here
---

> **What you build**: A convolutional neural network from scratch using only NumPy — implementing the conv layer, pooling, and backprop through them. Then compare against a PyTorch implementation to validate. You will see exactly why convolutions are computationally expensive and what the "feature map" really is.

---

## Objective

1. Implement forward pass for a conv layer from scratch
2. Implement backward pass through conv (gradient with respect to filters and input)
3. Implement max pooling and its backward pass
4. Train a small CNN on MNIST (both NumPy and PyTorch)
5. Visualize learned filters and feature maps

---

## Setup

```python
pip install numpy matplotlib torch torchvision
```

---

## Part 1: Convolution Forward Pass

```python
import numpy as np
import matplotlib.pyplot as plt

def conv2d_forward(X, W, b, stride=1, padding=0):
    """
    X: (N, C_in, H, W) — batch of N images with C_in channels
    W: (C_out, C_in, kH, kW) — filter bank
    b: (C_out,) — biases
    Returns: (N, C_out, H_out, W_out)
    """
    N, C_in, H, W_in = X.shape
    C_out, _, kH, kW = W.shape
    
    # Add padding
    if padding:
        X = np.pad(X, ((0,0), (0,0), (padding,padding), (padding,padding)))
    
    H_out = (H + 2*padding - kH) // stride + 1
    W_out = (W_in + 2*padding - kW) // stride + 1
    
    output = np.zeros((N, C_out, H_out, W_out))
    
    for n in range(N):               # each sample in batch
        for c_out in range(C_out):   # each output channel
            for i in range(H_out):   # each output row
                for j in range(W_out):  # each output col
                    # Extract patch
                    patch = X[n, :, i*stride:i*stride+kH, j*stride:j*stride+kW]
                    # Dot product with filter (sum over input channels AND spatial dims)
                    output[n, c_out, i, j] = (patch * W[c_out]).sum() + b[c_out]
    
    return output

# Test with a simple edge detection filter
import numpy as np

# Single 8x8 grayscale image
img = np.array([[0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1],
                [0,0,0,0,1,1,1,1]], dtype=float)

X = img[None, None, :, :]  # (1, 1, 8, 8)

# Vertical edge detection filter
sobel_x = np.array([[[-1, 0, 1],
                      [-2, 0, 2],
                      [-1, 0, 1]]])
W = sobel_x[None, :, :, :]  # (1, 1, 3, 3)
b = np.zeros(1)

result = conv2d_forward(X, W, b, stride=1, padding=0)
print(f"Input shape: {X.shape} → Output shape: {result.shape}")

fig, axes = plt.subplots(1, 3, figsize=(12, 4))
axes[0].imshow(img, cmap='gray')
axes[0].set_title('Input image')
axes[1].imshow(sobel_x[0], cmap='RdBu', vmin=-2, vmax=2)
axes[1].set_title('Sobel-X filter (3×3)')
axes[2].imshow(result[0, 0], cmap='gray')
axes[2].set_title('Feature map (vertical edges)')
for ax in axes:
    ax.axis('off')
plt.tight_layout()
plt.show()
```

---

## Part 2: Efficient Im2Col Implementation

The naive loop above is correct but extremely slow. The standard approach uses **im2col**:

```python
def im2col(X, kH, kW, stride=1, padding=0):
    """
    Convert input tensor to column matrix for efficient batch convolution.
    
    Instead of looping over patches, extract all patches as columns.
    Then convolution = matrix multiply.
    
    X: (N, C, H, W)
    Returns: (N, C*kH*kW, H_out*W_out)
    """
    N, C, H, W = X.shape
    
    if padding:
        X = np.pad(X, ((0,0), (0,0), (padding,padding), (padding,padding)))
    
    H_out = (H + 2*padding - kH) // stride + 1
    W_out = (W + 2*padding - kW) // stride + 1
    
    # Extract all patches
    cols = np.zeros((N, C * kH * kW, H_out * W_out))
    
    for i in range(kH):
        for j in range(kW):
            row_start = i
            row_end = i + stride * H_out
            col_start = j
            col_end = j + stride * W_out
            
            patch = X[:, :, row_start:row_end:stride, col_start:col_end:stride]
            cols[:, (i*kW+j)*C:(i*kW+j+1)*C, :] = patch.reshape(N, C, -1)
    
    # Reorder: (N, C*kH*kW, H_out*W_out)
    return cols

def conv2d_fast(X, W, b, stride=1, padding=0):
    """
    Fast convolution using im2col trick.
    Reduces to a single matrix multiplication!
    """
    N, C_in, H, W_in = X.shape
    C_out, _, kH, kW = W.shape
    
    H_out = (H + 2*padding - kH) // stride + 1
    W_out = (W_in + 2*padding - kW) // stride + 1
    
    # Convert to columns: (N, C_in*kH*kW, H_out*W_out)
    X_col = im2col(X, kH, kW, stride, padding)
    
    # Reshape filters: (C_out, C_in*kH*kW)
    W_row = W.reshape(C_out, -1)
    
    # Convolution = matrix multiply: (N, C_out, H_out*W_out)
    output = (W_row @ X_col).reshape(N, C_out, H_out, W_out)
    output += b[None, :, None, None]
    
    return output

# Time comparison
import time

np.random.seed(42)
X_test = np.random.randn(4, 1, 28, 28)  # batch of 4 MNIST images
W_test = np.random.randn(8, 1, 3, 3)    # 8 filters of size 3x3
b_test = np.zeros(8)

t0 = time.time()
out_naive = conv2d_forward(X_test[:1], W_test[:2], b_test[:2])  # just 1 image, 2 filters
t1 = time.time()
out_fast = conv2d_fast(X_test, W_test, b_test)
t2 = time.time()

print(f"Naive (1 image, 2 filters): {(t1-t0)*1000:.1f}ms")
print(f"Fast (4 images, 8 filters): {(t2-t1)*1000:.1f}ms")
print(f"Fast output shape: {out_fast.shape}")
```

---

## Part 3: Max Pooling Forward and Backward

```python
def maxpool_forward(X, pool_size=2, stride=2):
    """
    X: (N, C, H, W)
    Returns: (N, C, H//stride, W//stride) + mask of argmax positions
    """
    N, C, H, W = X.shape
    H_out = (H - pool_size) // stride + 1
    W_out = (W - pool_size) // stride + 1
    
    out = np.zeros((N, C, H_out, W_out))
    mask = np.zeros_like(X)  # 1 where max was, 0 elsewhere
    
    for i in range(H_out):
        for j in range(W_out):
            patch = X[:, :, i*stride:i*stride+pool_size, j*stride:j*stride+pool_size]
            out[:, :, i, j] = patch.max(axis=(2, 3))
            
            # Record which position had the max (for backward pass)
            patch_max = patch.max(axis=(2, 3), keepdims=True)
            mask[:, :, i*stride:i*stride+pool_size, j*stride:j*stride+pool_size] += \
                (patch == patch_max).astype(float)
    
    return out, mask

def maxpool_backward(dout, mask, pool_size=2, stride=2):
    """
    dout: gradient w.r.t. pool output (N, C, H_out, W_out)
    mask: positions of max values (N, C, H, W)
    Returns: gradient w.r.t. pool input (N, C, H, W)
    """
    N, C, H_out, W_out = dout.shape
    dX = np.zeros_like(mask)
    
    for i in range(H_out):
        for j in range(W_out):
            # Distribute gradient only to max position
            dX[:, :, i*stride:i*stride+pool_size, j*stride:j*stride+pool_size] += \
                dout[:, :, i:i+1, j:j+1] * \
                mask[:, :, i*stride:i*stride+pool_size, j*stride:j*stride+pool_size]
    
    return dX

# Test pooling
X_pool = np.array([[[[1, 3, 2, 4],
                      [5, 6, 0, 1],
                      [2, 1, 3, 2],
                      [4, 5, 6, 3]]]])  # (1, 1, 4, 4)

out_pool, mask = maxpool_forward(X_pool)
print(f"Max pool output:\n{out_pool[0, 0]}")
print(f"\nExpected: [[6, 4], [5, 6]]")
print(f"\nMax positions (mask):\n{mask[0, 0].astype(int)}")
```

---

## Part 4: Train CNN on MNIST with PyTorch

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

# Load MNIST with PyTorch
transform = transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))])
train_data = datasets.MNIST(root='./data', train=True, download=True, transform=transform)
test_data = datasets.MNIST(root='./data', train=False, transform=transform)
train_loader = DataLoader(train_data, batch_size=64, shuffle=True)
test_loader = DataLoader(test_data, batch_size=1000, shuffle=False)

class CNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = nn.Conv2d(1, 32, kernel_size=3, padding=1)    # 28×28 → 28×28
        self.conv2 = nn.Conv2d(32, 64, kernel_size=3, padding=1)   # 14×14 → 14×14
        self.pool = nn.MaxPool2d(2)                                  # halves spatial dims
        self.fc1 = nn.Linear(64 * 7 * 7, 128)
        self.fc2 = nn.Linear(128, 10)
        self.dropout = nn.Dropout(0.25)
    
    def forward(self, x):
        x = F.relu(self.conv1(x))   # (B, 32, 28, 28)
        x = self.pool(x)             # (B, 32, 14, 14)
        x = F.relu(self.conv2(x))   # (B, 64, 14, 14)
        x = self.pool(x)             # (B, 64, 7, 7)
        x = self.dropout(x)
        x = x.flatten(1)             # (B, 64*7*7)
        x = F.relu(self.fc1(x))
        return self.fc2(x)

model = CNN()
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.CrossEntropyLoss()

print(f"Model parameters: {sum(p.numel() for p in model.parameters()):,}")

for epoch in range(5):
    model.train()
    total_loss = 0
    for X_batch, y_batch in train_loader:
        optimizer.zero_grad()
        loss = criterion(model(X_batch), y_batch)
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
    
    model.eval()
    correct = 0
    with torch.no_grad():
        for X_batch, y_batch in test_loader:
            correct += (model(X_batch).argmax(1) == y_batch).sum().item()
    acc = correct / len(test_data)
    print(f"Epoch {epoch+1}: loss={total_loss/len(train_loader):.4f}, test_acc={acc:.4f}")
```

---

## Part 5: Visualize Learned Filters and Feature Maps

```python
# Visualize the first conv layer's learned filters
filters = model.conv1.weight.data.numpy()  # (32, 1, 3, 3)

fig, axes = plt.subplots(4, 8, figsize=(16, 8))
for i, ax in enumerate(axes.ravel()):
    f = filters[i, 0]
    ax.imshow(f, cmap='RdBu', vmin=-f.abs().max(), vmax=f.abs().max())
    ax.axis('off')
plt.suptitle('Learned conv1 filters (32 filters, 3×3)')
plt.tight_layout()
plt.show()

# Visualize feature maps for one image
sample_img, _ = next(iter(test_loader))
sample_img = sample_img[:1]

with torch.no_grad():
    feat_maps = F.relu(model.conv1(sample_img)).numpy()[0]  # (32, 28, 28)

fig, axes = plt.subplots(4, 8, figsize=(16, 8))
for i, ax in enumerate(axes.ravel()):
    ax.imshow(feat_maps[i], cmap='viridis')
    ax.axis('off')
plt.suptitle('Feature maps after conv1 + ReLU (each shows what one filter detects)')
plt.tight_layout()
plt.show()

# Show original image
plt.figure(figsize=(3, 3))
plt.imshow(sample_img[0, 0].numpy(), cmap='gray')
plt.title('Input image')
plt.axis('off')
plt.show()
```

---

## What You Should Notice

1. **Convolution = sliding dot products** — each filter computes how much a particular pattern appears at each location.
2. **Early filters detect edges and textures** — not digits. The digit recognition only emerges after the fully-connected layers combine many feature maps.
3. **Max pooling backward pass** only sends gradient to the max position — all other positions get zero gradient. This is why max pooling loses spatial precision.
4. **CNNs are massively more efficient than fully-connected** on images — 3×3 filter = 9 parameters serves every pixel. FC layer = 784×128 parameters for one MNIST layer.
5. **Feature maps visualize what the network sees** — each map shows one type of pattern. High activation = "this filter detected something here."

→ Next: [[LAB_06_MINITRANSFORMER]] — build GPT in 200 lines
