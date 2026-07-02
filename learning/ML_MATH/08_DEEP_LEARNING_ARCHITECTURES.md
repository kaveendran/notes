# 08 — Deep Learning Architectures: Inductive Bias by Design

Parent: [[00_CURRICULUM]] | Prev: [[07_NEURAL_NETWORKS_FROM_SCRATCH]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

In [[07_NEURAL_NETWORKS_FROM_SCRATCH]] you built a network where **every input connects to every neuron**. That's fine for a short list of features, but throw a microscopy image at it — a 1000×1000 pixel tumor slide is a million numbers — and it needs *billions* of weights and mountains of data just to notice that "an edge here looks like an edge there." An **architecture** fixes this by *baking in* an assumption about how your data is shaped: pixels near each other are related; DNA is read one base at a time. Get the assumption right and the same accuracy needs a fraction of the data. This is how histopathology classifiers, variant callers, and protein models are actually built.

### 2. The biology picture (no math symbols yet)

Picture a pathologist scanning a tissue slide for cancer. She doesn't memorize the exact pixel-position of every nucleus. She slides her eyes across the slide looking for the **same small patterns everywhere**: a dark clustered nucleus, an irregular gland edge. A cancer cell in the top-left looks identical to one in the bottom-right — position doesn't change what it is.

That is the whole idea behind a **Convolutional Neural Network (CNN)**: learn one small "pattern detector" and slide it across the entire image, reusing it at every location.

Now picture reading a DNA strand: `...ATG` **`TATAAA`** `GGC...`. A promoter motif like the TATA box means the same thing wherever it sits along the sequence — you scan left to right hunting for it. That's the same trick, in **one dimension** instead of two: a **1D-CNN** (or an **RNN**) sliding along a sequence.

> [!tip] The one idea
> An **architecture** is a built-in guess about your data's structure — its **inductive bias**. "Patterns are local and appear anywhere" gives you a CNN for images. "Order matters, read one step at a time" gives you sequence models for DNA/protein. Choosing the architecture *is* choosing the assumption.

### 3. Build it from zero

**A filter (kernel) is a tiny pattern detector.** Say we have a 1D signal — a slice of read-depth along a chromosome:
$$x = [0,\ 0,\ 5,\ 5,\ 0,\ 0]$$
and a tiny filter that detects a **rising edge**:
$$w = [-1,\ +1]$$
To use it, we **slide** it along $x$. At each position we line up the filter with a window of the signal, multiply matching entries, and add them up — that's a **dot product** (exactly the similarity score from [[01_LINEAR_ALGEBRA]]).

- Position 0: window $[0,0]$ → $(-1)(0)+(+1)(0)=0$
- Position 1: window $[0,5]$ → $(-1)(0)+(+1)(5)=5$ ← big response, an edge!
- Position 2: window $[5,5]$ → $(-1)(5)+(+1)(5)=0$

The output is a **feature map**: a new signal that lights up wherever the pattern appears. This sliding dot product is called **convolution**, written $x * w$.

**Two superpowers come for free:**
- **Locality** — the filter only ever looks at a small window, so it captures nearby structure (adjacent bases, neighboring pixels).
- **Translation invariance** — because we reuse the *same* filter $w$ at every position (**weight sharing**), a motif is detected no matter where it sits. One filter is 2 numbers here, versus a fully-connected layer that would need a separate weight for every position.

**Pooling = "did it appear anywhere near here?"** After convolving, we shrink the feature map by summarizing small windows. **Max pooling** keeps the largest value in each window:
$$\text{maxpool}([0,5,0,3]) \text{ over windows of 2} = [5,\ 3]$$
This throws away *exactly where* the pattern was but keeps *whether* it fired — making detection robust to small shifts, and shrinking the data.

**Stacking builds a hierarchy.** One convolution layer sees a tiny window. Feed its output into another convolution and the second layer sees a window-of-windows — a larger patch of the original. Stack a few and early layers detect edges, middle layers detect motifs/textures, deep layers detect whole objects (a gland, a nucleus, a cell type). Simple **local operations compose** into global understanding — that is master pattern (6).

**Two dimensions for images, one for sequences.** For a histology image the filter is a small 2D square (say 3×3) slid across height and width. For a DNA/protein sequence the filter is a 1D window slid along the sequence. Same math, different shape.

**Sequence models that carry memory (RNNs).** A 1D-CNN sees a fixed window. Sometimes a signal depends on something far back (a stop codon depends on the reading frame set long ago). A **Recurrent Neural Network (RNN)** reads one element at a time and carries a running summary called the **hidden state** $h_t$:
$$h_t = f(W_x\, x_t + W_h\, h_{t-1} + b)$$
Read this as: *the new memory $h_t$ is a blend of the current input $x_t$ and the previous memory $h_{t-1}$*. The same weights $W_x, W_h$ are reused at every step — the sequence version of weight sharing. Its weakness: over long sequences the early signal fades (the vanishing-gradient problem the advanced notes fix with **LSTMs**).

### 4. See it — Mermaid diagrams

**A filter slides across the input to make a feature map:**

```mermaid
flowchart LR
    X["Input signal or image<br/>DNA bases or pixels"] --> F["Slide one small filter<br/>same weights everywhere"]
    F --> M["Feature map<br/>lights up where the pattern appears"]
    M --> P["Pooling<br/>did it fire anywhere near here"]
```

**Stacked local operations build a hierarchy of features:**

```mermaid
flowchart TD
    A["Raw pixels or bases"] --> B["Layer 1<br/>edges and simple motifs"]
    B --> C["Layer 2<br/>textures and combined motifs"]
    C --> D["Layer 3<br/>nuclei and glands and whole structures"]
    D --> E["Prediction<br/>tumor vs healthy"]
```

**Choosing an architecture is choosing an inductive bias:**

```mermaid
flowchart TD
    Q["What is my data shaped like"] --> G["Grid where nearby pixels matter"]
    Q --> S["Sequence where order matters"]
    G --> CNN["CNN<br/>local plus translation invariant"]
    S --> C1["1D-CNN<br/>local motifs"]
    S --> R["RNN or LSTM<br/>long-range memory"]
```

### 5. Worked by hand (tiny numbers)

Scan a DNA-like signal for a rising edge, then pool. Signal and filter:
$$x = [0,\ 0,\ 8,\ 8,\ 0],\qquad w = [-1,\ +1]$$

Slide the filter (windows of length 2), taking a dot product each time:

- pos 0: $(-1)(0)+(+1)(0) = 0$
- pos 1: $(-1)(0)+(+1)(8) = 8$
- pos 2: $(-1)(8)+(+1)(8) = 0$
- pos 3: $(-1)(8)+(+1)(0) = -8$

Feature map: $[0,\ 8,\ 0,\ -8]$ — it spikes **+8** at the rising edge and **−8** at the falling edge.

Now **max-pool** over windows of 2:
$$\text{maxpool}([0,8,0,-8]) = [\max(0,8),\ \max(0,-8)] = [8,\ 0]$$

The result reports "a strong rising edge exists in the first half" without pinning the exact base — translation-robust detection, from a 2-number filter reused everywhere.

### 6. Run it in Python

```python
import numpy as np

# A 1D "read-depth" signal with one clear rising edge and falling edge
x = np.array([0, 0, 8, 8, 0], dtype=float)
w = np.array([-1, 1], dtype=float)          # rising-edge detector

# --- Convolution = slide the filter, dot product at each position ---
def conv1d(x, w):
    k = len(w)
    return np.array([x[i:i+k] @ w for i in range(len(x) - k + 1)])

feat = conv1d(x, w)
print("feature map:", feat)                  # [ 0.  8.  0. -8.]

# --- Max pooling over windows of 2 ---
def maxpool1d(a, size=2):
    return np.array([a[i:i+size].max() for i in range(0, len(a) - size + 1, size)])

print("after maxpool:", maxpool1d(feat))     # [8. 0.]

# --- The SAME filter finds the edge no matter where it sits (translation invariance) ---
x_shifted = np.array([0, 0, 0, 8, 8], dtype=float)
print("shifted signal feature map:", conv1d(x_shifted, w))  # spike just moves right
```

Run it. The edge detector fires wherever the edge is — you never retrained it for the new position. That reuse is the whole efficiency win of a CNN.

### 7. 🔗 How this connects

- **← Prerequisite:** [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (a layer is a matrix multiply plus a nonlinearity; here we just *constrain* those weights), and [[01_LINEAR_ALGEBRA]] (convolution is a sliding **dot product**).
- **→ Used next in:** [[09_TRANSFORMERS_AND_ATTENTION]] (attention replaces the fixed convolution window with a learned, content-based "look anywhere"), and [[12_GRAPH_NEURAL_NETWORKS]] (a CNN is the special case of message-passing on a grid).
- **⭐ Master patterns:** (4) **inductive bias** — the architecture *is* the assumption; and (6) **local operations compose** into global features. See [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_05_CNN_FROM_SCRATCH]] — build convolution, pooling, and a small image classifier by hand.

### 8. ✅ Check yourself

> [!question] Q1
> A CNN reuses the *same* small filter at every location in the image. What is this called, and which biological fact makes it a good assumption?
> > [!success]- Answer
> > **Weight sharing**, which gives **translation invariance**. It's a good bias because a pattern (a nucleus, a TATA box) means the same thing regardless of *where* it appears — so one detector should work everywhere.

> [!question] Q2
> Convolve $x=[1,\ 3,\ 3,\ 1]$ with the edge filter $w=[-1,\ +1]$. What is the feature map?
> > [!success]- Answer
> > pos 0: $-1+3=2$; pos 1: $-3+3=0$; pos 2: $-3+1=-2$. Feature map $=[2,\ 0,\ -2]$: a rise, then flat, then a fall.

> [!question] Q3
> What does **max pooling** keep, and what does it throw away? Why is that useful?
> > [!success]- Answer
> > It keeps *whether* a feature fired in a region (the max response) and throws away *exactly where* it fired. Useful because it makes detection robust to small shifts and shrinks the data.

> [!question] Q4
> Why does stacking several convolution layers let a deep network "see" a large object even though each filter is tiny?
> > [!success]- Answer
> > Each layer's window covers a window of the previous layer's outputs, so the **receptive field grows** with depth. Local operations **compose** — master pattern (6) — turning tiny local views into global structure.

> [!question] Q5
> You have ordered protein sequences and need to catch a dependency between two residues far apart. Would a plain 1D-CNN or an RNN be the better first guess, and why?
> > [!success]- Answer
> > An **RNN**: it carries a hidden-state memory across the whole sequence, so it can link distant positions. A plain 1D-CNN only sees a fixed local window (stacking layers or, better, transformers in the next module address long range too).

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $(f * g)[i,j]$ | convolution: slide filter $g$ over input $f$, dot-product at each spot |
| kernel / feature map | the small filter / the output signal showing where it fired |
| weight sharing | reuse the same filter everywhere, giving translation invariance |
| receptive field | how much of the original input one deep neuron effectively "sees" |
| $h_t = f(W_x x_t + W_h h_{t-1}+b)$ | RNN: new memory = blend of current input and old memory |
| residual / skip connection $F(x)+x$ | let the input bypass a block so gradients flow in deep nets |
| batch / layer norm | rescale activations so training stays stable |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It goes further (ResNets, LSTM gating math, normalization variants). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: An architecture is a set of constraints on the model — it encodes *what kind of structure to look for* in data. CNNs say "patterns are local and translation-invariant." RNNs say "sequences have temporal dependencies." Choosing the right architecture means choosing the right inductive bias.

---

## Theory

### From Fully-Connected to Structured Networks

A fully-connected network has no inductive bias about input structure. Every input feature can interact with every weight. This is maximally flexible but:
1. Needs huge amounts of data to learn structure that could be hard-coded
2. Has too many parameters for high-dimensional inputs (1000×1000 image → 10⁶ inputs → billions of parameters per layer)

The solution: **encode known structure as architectural constraints.**

---

### Convolutional Neural Networks (CNNs)

**Inductive bias**: visual patterns are local and translation-invariant.

```
Local:                       a cat ear looks the same regardless of where it is
Translation-invariant:       detecting "vertical edge" uses the same operation at every pixel
```

**The Convolution Operation:**

```
(f * g)[i,j] = ΣₖΣₗ f[k,l] · g[i-k, j-l]

In practice (cross-correlation):
output[i,j] = Σₖ Σₗ input[i+k, j+l] · kernel[k,l]

One kernel = one feature detector
K kernels = K feature maps per layer
```

```
Input:          5×5 image
Kernel:         3×3 weights (9 parameters)
Output:         3×3 feature map (= 9 dot products)

vs. fully-connected:
  Input: 25 pixels
  Output: 9 values
  Parameters: 25 × 9 = 225   (vs 9 for conv)

Weight sharing: the same 9 weights are used at every location
```

**Pooling**: builds translation invariance, reduces spatial dimensions.
```
Max pooling:      take max over 2×2 window
Average pooling:  take mean over 2×2 window
Global avg pool:  average over entire feature map → single vector

Max pooling: "does this feature exist anywhere in this region?"
```

**Receptive field growth:**
```
Layer 1 (3×3 kernel): sees 3×3 pixels
Layer 2 (3×3 kernel): sees 5×5 pixels  (3 + 2*(3-1)/2)
Layer k (3×3 kernel): sees (2k+1)×(2k+1) pixels

→ Deep networks build global understanding from local operations
```

**Architecture evolution**: LeNet → AlexNet → VGG → ResNet → EfficientNet
The key breakthrough was **Residual Connections**.

---

### Residual Networks (ResNets): Solving the Depth Problem

**The problem**: deep networks without skip connections suffer from vanishing gradients AND training degradation — adding more layers can make accuracy worse.

**The solution** (He et al., 2016):
```
Instead of learning H(x), learn F(x) = H(x) - x

Residual block:
  output = F(x) + x         (skip connection)
  F = two conv layers + batch norm + ReLU

Why it works:
  1. Gradient highway: ∂L/∂x = ∂L/∂output · (∂F/∂x + I)
     The identity term I ensures gradient always flows
  2. F only needs to learn the RESIDUAL (change), not the full transformation
     F(x) = 0 is easy → identity mapping is easily learned
```

This allowed training networks with 100+ layers (VGG-16 → ResNet-152 → ResNet-1000).

---

### Recurrent Neural Networks (RNNs)

**Inductive bias**: sequences have temporal dependencies. State summarizes relevant history.

```
hₜ = f(Wₓhxₜ + Wₕₕhₜ₋₁ + b)    (new state = function of input + old state)
yₜ = g(Wₒhₜ + bₒ)               (output from state)

h₀                h₁         h₂          h₃
 |    ↑            |    ↑      |    ↑      |
 x₁  y₁           x₂  y₂      x₃  y₃      x₄

Shared weights across time → variable-length sequences
```

**The fundamental problem**: vanilla RNNs struggle to remember information across long sequences (vanishing gradient through time — same math as depth, but in the time dimension).

---

### LSTM: Learned Gating of Memory

Long Short-Term Memory (Hochreiter & Schmidhuber, 1997):

```
The key idea: a CELL STATE cₜ flows through time with only minor modifications
Gates control what to forget, update, and output

Forget gate:  fₜ = σ(Wf [hₜ₋₁, xₜ] + bf)        (what to erase from memory)
Input gate:   iₜ = σ(Wi [hₜ₋₁, xₜ] + bi)          (what to write to memory)
Cell update:  c̃ₜ = tanh(Wc [hₜ₋₁, xₜ] + bc)       (candidate values)
Cell:         cₜ = fₜ ⊙ cₜ₋₁ + iₜ ⊙ c̃ₜ            (update cell state)
Output gate:  oₜ = σ(Wo [hₜ₋₁, xₜ] + bo)
Hidden:       hₜ = oₜ ⊙ tanh(cₜ)

σ = sigmoid ∈ (0,1): "soft gate" — allows gradient to flow when gate is open
```

The cell state `cₜ` has only additive updates → gradient can flow back through many steps.

---

### Normalization Techniques

**Batch Normalization** (Ioffe & Szegedy, 2015):
```
Normalize across the BATCH dimension for each feature
Effective for CNNs and fully-connected networks
Problem: doesn't work well with small batches or sequence models
```

**Layer Normalization** (Ba et al., 2016):
```
Normalize across the FEATURE dimension for each sample
y = γ · (x - μ_features) / σ_features + β

Independent of batch size → standard for transformers and RNNs
```

**Group Normalization**: normalize over groups of features — between batch and layer norm.

---

### Architecture Patterns Summary

| Architecture | Inductive Bias | Input Type | Weakness |
|-------------|----------------|------------|----------|
| MLP | None | Fixed-size vectors | Ignores spatial/temporal structure |
| CNN | Local + translation-invariant | Images/grids | Fixed receptive field, no long-range deps |
| ResNet | CNN + skip connections | Images | Quadratic compute with input size |
| RNN | Sequential dependency | Sequences | Slow (sequential), vanishing gradient |
| LSTM | Gated long-range memory | Sequences | Still sequential, limited context |
| Transformer | All-pairs attention | Sequences/sets | O(n²) attention computation |

---

## Lab Exercises

**Exercise 1**: Implement conv layer manually.
```python
import numpy as np

def conv2d(input, kernel, stride=1, padding=0):
    """input: (H,W), kernel: (kH,kW)"""
    if padding:
        input = np.pad(input, padding, mode='constant')
    H, W = input.shape
    kH, kW = kernel.shape
    oH = (H - kH) // stride + 1
    oW = (W - kW) // stride + 1
    output = np.zeros((oH, oW))
    for i in range(oH):
        for j in range(oW):
            patch = input[i*stride:i*stride+kH, j*stride:j*stride+kW]
            output[i, j] = (patch * kernel).sum()
    return output

# Edge detection kernel
sobel_x = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]])
from sklearn.datasets import load_digits
image = load_digits().images[0]  # 8x8
edge_map = conv2d(image, sobel_x)
print(f"Input shape: {image.shape}, Output shape: {edge_map.shape}")
```

**Exercise 2**: Build an LSTM cell manually.
```python
import numpy as np

class LSTMCell:
    def __init__(self, input_size, hidden_size):
        n = input_size + hidden_size
        # All 4 gates in one matrix (efficient)
        self.W = np.random.randn(4 * hidden_size, n) * 0.01
        self.b = np.zeros(4 * hidden_size)
    
    def forward(self, x, h_prev, c_prev):
        combined = np.concatenate([h_prev, x])
        gates = self.W @ combined + self.b
        hs = len(h_prev)
        
        f = 1 / (1 + np.exp(-gates[0*hs:1*hs]))   # forget gate
        i = 1 / (1 + np.exp(-gates[1*hs:2*hs]))   # input gate
        c_ = np.tanh(gates[2*hs:3*hs])             # cell candidate
        o = 1 / (1 + np.exp(-gates[3*hs:4*hs]))   # output gate
        
        c = f * c_prev + i * c_             # new cell state
        h = o * np.tanh(c)                  # new hidden state
        return h, c

lstm = LSTMCell(input_size=3, hidden_size=5)
x = np.random.randn(3)
h = np.zeros(5)
c = np.zeros(5)
h, c = lstm.forward(x, h, c)
print(f"h: {h.shape}, c: {c.shape}")
```

---

## Gotchas / Traps

- **Pooling discards spatial information.** This is why U-Net uses skip connections between encoder and decoder — pooling loses precise spatial location.
- **Batch norm behaves differently at train vs test time.** Train: uses batch statistics. Test: uses running estimates from training. Forgetting `.eval()` in PyTorch gives inconsistent results.
- **LSTMs are largely replaced by transformers** for most sequence tasks. Still useful for streaming/online settings where you process one token at a time.
- **Residual connections require matching dimensions.** When the channel dimension changes, use a 1×1 conv in the skip path.
- **Deeper ≠ better without skip connections.** This was counterintuitive before ResNet.

## Resources

- [CS231n — CNNs](https://cs231n.github.io/convolutional-networks/)
- [colah's blog — Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
- [Deep Residual Learning (He et al., 2016)](https://arxiv.org/abs/1512.03385)
- [An Introduction to Convolutional Neural Networks (distill)](https://distill.pub/2019/computing-receptive-fields/)

## Next

→ [[09_TRANSFORMERS_AND_ATTENTION]] — replacing all sequential architectures with attention
