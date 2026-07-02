# 07 — Neural Networks From Scratch: Mechanics Made Explicit

Parent: [[00_CURRICULUM]] | Prev: [[06_CLASSICAL_ML]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds a neural network from a single "neuron" up to a trained network, using biology examples. Every symbol is explained *before* it is used, and each idea reuses the previous one — read it strictly top-to-bottom. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. This module leans hard on two earlier ones: a layer is a **matrix multiply** ([[01_LINEAR_ALGEBRA]]) and training is the **chain rule** ([[02_CALCULUS_AND_AUTODIFF]]) plus **gradient descent** ([[04_OPTIMIZATION]]).

### 1. Why you should care (bioinformatics framing)

You have a **feature vector** for a cell — say its expression of a handful of genes — and you want to predict a **label**: *is this a T-cell or a B-cell?* or *does this protein bind DNA or not?* A neural network is just a flexible function that takes that vector in and outputs a prediction. Unlike the linear models in [[06_CLASSICAL_ML]], it can learn **curved, non-linear** decision boundaries — which is exactly what messy biological data needs. If you understand this one module from scratch, every deep-learning tool you'll ever use (from a cell-type classifier to AlphaFold) stops being a black box.

> [!warning] The "neuron" name is a very loose analogy
> An artificial "neuron" is just *a weighted sum followed by a simple curve*. Real biological neurons — with dendrites, ion channels, spike timing, and neurotransmitters — are vastly more complex. We borrow the word only as a naming intuition. Do **not** read biological realism into it.

### 2. The biology picture (no math symbols yet)

Imagine one **decision unit** that must vote on "how T-cell-like is this cell?"

- It looks at each input gene and gives each one an **importance weight** (some genes matter, some don't; a weight can be negative = "this gene argues *against* T-cell").
- It multiplies each gene's value by its weight and **adds them all up** — one running score.
- It adds a **bias**, a baseline nudge that shifts the whole score up or down (the unit's default leaning before it sees any gene).
- Finally it passes that score through a **squashing curve** that turns any number into a clean answer between 0 ("definitely not") and 1 ("definitely yes").

That whole thing — weighted sum, plus bias, then a curve — is **one neuron**. On its own it can only draw a straight dividing line. The magic is that you **stack many neurons into a layer**, then **stack layers**, and feed each layer's output into the next. Each layer bends the space a little; stacked together they can carve out any shape. Training just means **nudging every weight and bias** until the network's guesses match the known labels.

### 3. Build it from zero

**One neuron.** Let the input be a vector $x = [x_1, x_2, \dots, x_n]$ (the $n$ gene values for one cell — this is a point in $\mathbb{R}^n$, exactly the vectors from [[01_LINEAR_ALGEBRA]]). The neuron has a **weight vector** $w = [w_1, \dots, w_n]$ (one weight per gene) and a single **bias** number $b$. It computes:

$$z = w \cdot x + b = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$

That $w \cdot x$ is the **dot product** from linear algebra — "how aligned is this cell with the pattern the weights are looking for." Then it applies an **activation function** $\sigma$ (a curve):

$$a = \sigma(z) = \sigma(w \cdot x + b)$$

$a$ is the neuron's **output** (its "activation"). $\sigma$ is the Greek letter *sigma*.

**Why the curve matters (non-linearity).** The activation is the *only* non-straight-line part. Two common choices:

- **Sigmoid:** $\sigma(z) = \dfrac{1}{1 + e^{-z}}$. Squashes any $z$ into $(0,1)$ — perfect for a "probability of T-cell" output.
- **ReLU** (rectified linear unit): $\text{ReLU}(z) = \max(0, z)$. "Pass positives through, clamp negatives to 0." Cheap and the default for hidden layers.

> [!tip] The one idea: without the curve, depth is useless
> If you removed the activation, every layer would just be a matrix multiply, and stacking matrix multiplies collapses to **one** matrix multiply ($A(Bx) = (AB)x$) — still just a straight line. The non-linear curve between layers is what lets a deep network bend space into complex shapes. **No non-linearity ⇒ no benefit from depth.**

**A layer = many neurons = one matrix multiply.** Put $m$ neurons side by side, each with its own weight row. Stack those rows into a **weight matrix** $W$ (size $m \times n$: $m$ neurons, each reading $n$ inputs) and stack the biases into a vector $b$. The whole layer is:

$$h = \sigma(Wx + b)$$

$Wx$ is exactly "a stack of dot products" — the matrix-vector multiply from [[01_LINEAR_ALGEBRA]]. So **a layer is: transform the space with $W$, shift by $b$, then bend with $\sigma$.** The output $h$ (the "hidden state") becomes the input to the next layer.

**A network = stacked layers = function composition.** Feed the output of one layer into the next:

$$x \;\to\; h^1 = \sigma(W^1 x + b^1) \;\to\; h^2 = \sigma(W^2 h^1 + b^2) \;\to\; \dots \;\to\; \hat{y}$$

The final output $\hat{y}$ is the prediction. Running data left-to-right through the layers to get $\hat{y}$ is called the **forward pass**.

**A loss measures how wrong we are.** Compare the prediction $\hat{y}$ to the true label $y$ with a **loss function** $L$. A simple one is squared error $L = (\hat{y} - y)^2$: zero when perfect, bigger when wrong. Training = make $L$ small.

**Backpropagation = the chain rule, run backward.** To shrink $L$ we need to know how each weight affects it — the **gradient** $\partial L / \partial w$ for every weight. The trick: the loss depends on $\hat{y}$, which depends on the last layer's weights, which depend on the previous layer's output, and so on. The **chain rule** ([[02_CALCULUS_AND_AUTODIFF]]) multiplies these local sensitivities together. Backprop computes them efficiently by sweeping **right-to-left**: start with the error at the output, then hand each layer its share of the blame, reusing the layer *behind* it. It is nothing but the chain rule applied layer by layer.

**Gradient descent updates the weights.** Once you have each gradient, nudge every weight a small step **downhill** (opposite the gradient), scaled by a **learning rate** $\eta$ (Greek *eta*):

$$w \leftarrow w - \eta \, \frac{\partial L}{\partial w}, \qquad b \leftarrow b - \eta \, \frac{\partial L}{\partial b}$$

Repeat forward → loss → backprop → update for many rounds (**epochs**), and the network's guesses steadily improve. That's the entire training loop.

### 4. See it — Mermaid diagrams

**One neuron: weighted sum, bias, then curve.**

```mermaid
flowchart LR
    X1["gene x1"] --> S["weighted sum<br/>z = w·x + b"]
    X2["gene x2"] --> S
    X3["gene x3"] --> S
    B["bias b"] --> S
    S --> A["activation<br/>a = sigma of z"]
    A --> O["output<br/>0 to 1"]
```

**A network = stacked layers (each = matrix multiply then curve):**

```mermaid
flowchart LR
    IN["cell feature vector x"] --> L1["layer 1<br/>h1 = sigma of W1 x + b1"]
    L1 --> L2["layer 2<br/>h2 = sigma of W2 h1 + b2"]
    L2 --> OUT["prediction y-hat<br/>e.g. P of T-cell"]
```

**The training loop (forward makes a guess, backprop assigns blame, update fixes weights):**

```mermaid
flowchart TD
    F["Forward pass<br/>compute y-hat from x"] --> LOSS["Loss L<br/>how wrong is y-hat vs y"]
    LOSS --> B["Backprop<br/>chain rule right-to-left<br/>get gradient for every weight"]
    B --> U["Update<br/>w = w - eta times gradient"]
    U --> F
```

### 5. Worked by hand (tiny numbers)

One sigmoid neuron with two genes. Weights $w = [0.5,\,-0.3]$, bias $b = 0.1$, input cell $x = [2,\,1]$, true label $y = 1$ (it really is a T-cell).

**Forward pass.**
$$z = (0.5)(2) + (-0.3)(1) + 0.1 = 1.0 - 0.3 + 0.1 = 0.8$$
$$a = \sigma(0.8) = \frac{1}{1 + e^{-0.8}} \approx 0.690$$

**Loss** (squared error), with $y = 1$:
$$L = (a - y)^2 = (0.690 - 1)^2 = (-0.310)^2 \approx 0.096$$

**Backprop — chain the local derivatives.** We want $\partial L / \partial w_1$. Three links:
- $\dfrac{\partial L}{\partial a} = 2(a - y) = 2(-0.310) = -0.620$
- $\dfrac{\partial a}{\partial z} = \sigma'(z) = a(1-a) = (0.690)(0.310) \approx 0.214$  *(the sigmoid's slope is $a(1-a)$)*
- $\dfrac{\partial z}{\partial w_1} = x_1 = 2$

Multiply them (the chain rule):
$$\frac{\partial L}{\partial w_1} = (-0.620)(0.214)(2) \approx -0.265$$

**Update** with learning rate $\eta = 0.1$:
$$w_1 \leftarrow 0.5 - (0.1)(-0.265) = 0.5 + 0.0265 = 0.5265$$

The weight on gene 1 went **up** — sensible, because raising it pushes the output toward 1, which is what we wanted. Do this for $w_2$ and $b$ too, repeat over many cells, and the neuron learns. Stacking layers just means the "$\partial z / \partial w$" link becomes "the output of the layer behind me," which is why backprop reuses each layer's result.

### 6. Run it in Python

```python
import numpy as np

rng = np.random.default_rng(0)

# --- Tiny bio dataset: 2 gene features -> is it a T-cell? (0/1) ---
# T-cells (label 1) tend to have BOTH genes high; others (label 0) do not.
X = np.array([
    [2.0, 2.1],  # T-cell
    [1.8, 2.4],  # T-cell
    [0.2, 0.1],  # not
    [0.4, 0.3],  # not
    [2.2, 1.9],  # T-cell
    [0.1, 0.5],  # not
])
y = np.array([1, 1, 0, 0, 1, 0], dtype=float)

def sigmoid(z): return 1 / (1 + np.exp(-z))

# One neuron: weight per gene + bias
w = rng.normal(size=2) * 0.1
b = 0.0
eta = 0.5

for epoch in range(2000):
    z = X @ w + b            # weighted sum for every cell (matrix-vector = stack of dot products)
    a = sigmoid(z)           # activation -> predicted P(T-cell)
    # squared-error loss and its gradients (chain rule, done for all cells at once)
    dL_da = 2 * (a - y)
    da_dz = a * (1 - a)      # sigmoid slope = a(1-a)
    dz = dL_da * da_dz       # gradient wrt z
    grad_w = X.T @ dz / len(X)
    grad_b = dz.mean()
    w -= eta * grad_w        # gradient-descent update
    b -= eta * grad_b

print("learned weights:", np.round(w, 3), " bias:", round(b, 3))
print("predictions:", np.round(sigmoid(X @ w + b), 2))
print("truth:      ", y)
```

Run it. The predictions snap toward the true labels (near 1 for T-cells, near 0 otherwise). You just trained a neuron by hand-coding the forward pass, the chain rule, and gradient descent — the exact three pieces the advanced `NeuralNetwork` class below generalizes to many layers.

### 7. 🔗 How this connects

- **← Prerequisites:** [[01_LINEAR_ALGEBRA]] (a layer is a matrix multiply $Wx$ = a stack of dot products), [[02_CALCULUS_AND_AUTODIFF]] (backprop *is* the chain rule for gradients), [[04_OPTIMIZATION]] (the weight update is gradient descent), [[06_CLASSICAL_ML]] (a single sigmoid neuron *is* logistic regression — a network is many of them, stacked and bent).
- **→ Used next in:** [[08_DEEP_LEARNING_ARCHITECTURES]] — the same forward/backprop machinery, wired into convolutions, residual connections, and attention.
- **⭐ Master patterns** (see [[00_TRANSFORMATION_FRAMEWORK]]): **(2) everything is a basis change** — each layer re-represents the data in new coordinates where the classes become separable; **(3) probability & optimization are duals** — we turn "make good predictions" into "minimize a loss"; **(6) local ops compose** — backprop works because a global gradient is just many tiny local derivatives multiplied along the chain.
- **🧪 Lab:** [[LABS/LAB_02_BACKPROP_FROM_SCRATCH]] — build the full forward and backward pass yourself and verify the gradients numerically.

### 8. ✅ Check yourself

> [!question] Q1
> A neuron has weights $w = [1, -2]$, bias $b = 0.5$, and input $x = [3, 1]$. What is the pre-activation $z = w\cdot x + b$?
> > [!success]- Answer
> > $z = (1)(3) + (-2)(1) + 0.5 = 3 - 2 + 0.5 = 1.5$.

> [!question] Q2
> Why can't a network built with *no* activation functions (pure $Wx + b$ layers) learn a curved decision boundary, no matter how many layers you stack?
> > [!success]- Answer
> > Composing linear maps gives another linear map: $W^2(W^1 x) = (W^2 W^1)x$. Without a non-linear curve between them, the whole stack collapses to a single linear transformation — only straight-line boundaries are possible.

> [!question] Q3
> For the sigmoid, $\sigma'(z) = a(1-a)$ where $a = \sigma(z)$. If a neuron's output is $a = 0.5$, what is its slope? What about $a = 0.99$? What does the second case mean for learning?
> > [!success]- Answer
> > At $a=0.5$: slope $= 0.5 \times 0.5 = 0.25$ (maximum). At $a=0.99$: slope $= 0.99 \times 0.01 \approx 0.0099$ (tiny). A saturated neuron has a near-zero gradient, so it barely updates — this is the **vanishing gradient** problem, and why ReLU is preferred in deep hidden layers.

> [!question] Q4
> In backprop we compute $\dfrac{\partial L}{\partial w_1} = \dfrac{\partial L}{\partial a}\cdot\dfrac{\partial a}{\partial z}\cdot\dfrac{\partial z}{\partial w_1}$. Which calculus rule is this, and which earlier module introduced it?
> > [!success]- Answer
> > The **chain rule**, from [[02_CALCULUS_AND_AUTODIFF]]. Backpropagation is just the chain rule applied backward through the composed layers.

> [!question] Q5
> After computing a gradient $\partial L/\partial w = -0.265$ with learning rate $\eta = 0.1$, what is the update to a weight currently at $w = 0.5$? Why does the minus sign in $w \leftarrow w - \eta\,\partial L/\partial w$ move us the right way?
> > [!success]- Answer
> > $w \leftarrow 0.5 - (0.1)(-0.265) = 0.5265$. The gradient points **uphill** (toward larger loss); subtracting it steps **downhill**, reducing the loss. That is gradient descent from [[04_OPTIMIZATION]].

### 9. 🌉 Bridge into the advanced notes

You now have the whole machine: neuron → layer (matrix multiply + curve) → network (composition) → forward pass → loss → backprop (chain rule) → gradient-descent update. The original notes below use compact index notation for the same ideas — here's your decoder:

| Advanced notation | What it means (primer words) |
|---|---|
| $h = f(Wx + b)$ | one layer: matrix multiply, add bias, apply activation $f$ (our $\sigma$) |
| $W \in \mathbb{R}^{m \times n}$ | weight matrix: $m$ neurons, each reading $n$ inputs |
| $h^l = f_l(W^l h^{l-1} + b^l)$ | layer $l$ takes the previous layer's output $h^{l-1}$ as its input |
| $\hat{y} = h^L$ | the final layer's output is the prediction |
| $\delta^l$ | the error signal at layer $l$ — the "blame" backprop passes leftward |
| $\delta^l = (W^{l+1})^\top \delta^{l+1} \odot f'(z^l)$ | send blame back through the transposed weights, then scale by the local activation slope |
| $\odot$ | elementwise multiply (multiply matching entries) |
| $f'(z)$ | the activation's slope — e.g. $a(1-a)$ for sigmoid |
| $\eta$ | the learning rate: how big a downhill step to take |
| $\partial L / \partial W^l$ | the gradient telling how each weight in layer $l$ affects the loss |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It adds the universal approximation theorem, weight initialization (Xavier/He), batch normalization, dropout, and a full multi-layer implementation. You now have the foundation to follow all of it.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: A neural network is a parameterized, differentiable function composition. Training is gradient descent on that composition via the chain rule. Once you've implemented it from scratch, the mystery disappears permanently.

---

## Theory

### The Wrong Mental Model

Neural networks are brain-inspired, mysterious black boxes that somehow learn.

### The Right Mental Model

A neural network is:
1. A composition of linear transformations and non-linearities
2. Parameterized by weights W and biases b
3. Trained by gradient descent using backpropagation (= chain rule)

Nothing more. Everything else is engineering detail.

---

### The Forward Pass

One layer:
```
h = f(Wx + b)

W ∈ ℝᵐˣⁿ    (weight matrix)
b ∈ ℝᵐ       (bias vector)
f            (non-linearity applied elementwise)
x ∈ ℝⁿ      (input)
h ∈ ℝᵐ      (output / "hidden state")
```

L-layer network:
```
h⁰ = x                              (input)
h¹ = f₁(W¹h⁰ + b¹)
h² = f₂(W²h¹ + b²)
...
hᴸ = fₗ(Wᴸhᴸ⁻¹ + bᴸ)             (output)
ŷ = hᴸ
```

**Without non-linearities f, this is just one linear transformation.** Composing linear maps gives a linear map. Non-linearities are what make deep networks more powerful than shallow ones.

---

### Universal Approximation Theorem

Any continuous function f: ℝⁿ → ℝᵐ can be approximated arbitrarily well by a 2-layer neural network with enough neurons — **given a non-linear activation**.

```
Formal: for any ε > 0 and continuous f on a compact domain,
∃ neural network N such that ||N(x) - f(x)|| < ε for all x

Width required may be exponential in input dimension.
Depth reduces the required width exponentially.
```

This tells you what's *possible*, not what's *practical*. It says nothing about how to train the network to achieve this approximation.

---

### Activation Functions

| Activation | Formula | Properties | Use case |
|------------|---------|------------|----------|
| Sigmoid | 1/(1+e⁻ˣ) | Output in (0,1), saturates | Binary output |
| Tanh | (eˣ-e⁻ˣ)/(eˣ+e⁻ˣ) | Output in (-1,1), centered, saturates | RNN hidden states |
| ReLU | max(0, x) | Simple, fast, dying neuron problem | Default hidden layers |
| Leaky ReLU | max(0.01x, x) | Fixes dying neuron | When ReLU dies |
| GELU | x·Φ(x) | Smooth, non-monotone | Transformers |
| Swish | x·σ(x) | Non-monotone, smooth | MobileNet, etc. |

**The dying ReLU problem**: if a ReLU neuron always receives negative inputs, its gradient is always 0 → it never updates. Fix: Leaky ReLU, better initialization, batch normalization.

---

### Weight Initialization: Critical for Training

Naive random initialization fails. Why?

```
If each weight has variance σ²:
  - Output variance after n inputs = n·σ² per neuron (signal GROWS)
  - Gradient variance also scales with n (gradients GROW)

If σ is too small: activations and gradients → 0 (vanishing)
If σ is too large: activations and gradients → ∞ (exploding)
```

**Xavier initialization** (for sigmoid/tanh):
```
W ~ N(0, 2/(n_in + n_out))    or  Uniform(-√(6/(n_in+n_out)), +√)

Keeps variance constant through layers (forward signal preserved)
```

**He initialization** (for ReLU):
```
W ~ N(0, 2/n_in)

ReLU kills half the inputs (sets them to 0) → need 2× variance to compensate
```

---

### Backpropagation: The Algorithm

```
Forward pass:
  Compute hˡ = fˡ(Wˡ hˡ⁻¹ + bˡ) for l = 1, ..., L
  Compute loss L(ŷ, y)

Backward pass (chain rule, right to left):
  δᴸ = ∂L/∂hᴸ                           (gradient at output)
  
  For l = L, L-1, ..., 1:
    δˡ = (Wˡ⁺¹)ᵀ δˡ⁺¹ ⊙ f'ˡ(zˡ)         (δˡ = upstream gradient × local gradient)
    
    ∂L/∂Wˡ = δˡ (hˡ⁻¹)ᵀ                 (gradient wrt weights)
    ∂L/∂bˡ = δˡ                           (gradient wrt biases)

Update:
  Wˡ ← Wˡ - η · ∂L/∂Wˡ
  bˡ ← bˡ - η · ∂L/∂bˡ
```

The key operation: **δˡ = (Wˡ⁺¹)ᵀ δˡ⁺¹** passes the error signal backward through the transposed weight matrix. This is why weight transpose appears in the backward pass.

---

### Batch Normalization

Normalizes layer inputs to have zero mean and unit variance:

```
μ_B = (1/m) Σ xᵢ                      (batch mean)
σ²_B = (1/m) Σ (xᵢ - μ_B)²           (batch variance)
x̂ᵢ = (xᵢ - μ_B) / √(σ²_B + ε)      (normalize)
yᵢ = γ x̂ᵢ + β                        (scale + shift, learned)
```

**Why it works:**
1. Reduces internal covariate shift (distribution of inputs to each layer stabilizes)
2. Allows much higher learning rates
3. Acts as mild regularization (gradient noise from batch statistics)
4. Makes loss landscape smoother (Santurkar et al., 2018)

---

### Dropout: Stochastic Regularization

During training, randomly zero out units with probability p:
```
At each training step: mask each neuron with prob (1-p)
Scale active neurons by 1/(1-p) to preserve expected values

Interpretation 1: ensemble of 2ⁿ networks (one per dropout mask)
Interpretation 2: Bayesian approximation (MC Dropout)
Interpretation 3: forces each neuron to work independently
```

**Standard values**: p=0.5 for hidden layers, p=0.1-0.2 after embeddings in transformers.

---

## Full Implementation from Scratch

```python
import numpy as np

class NeuralNetwork:
    def __init__(self, layer_dims):
        self.params = {}
        self.L = len(layer_dims) - 1
        
        for l in range(1, self.L + 1):
            n_in, n_out = layer_dims[l-1], layer_dims[l]
            # He initialization for ReLU
            self.params[f'W{l}'] = np.random.randn(n_out, n_in) * np.sqrt(2/n_in)
            self.params[f'b{l}'] = np.zeros((n_out, 1))
    
    def relu(self, z):       return np.maximum(0, z)
    def relu_grad(self, z):  return (z > 0).astype(float)
    def sigmoid(self, z):    return 1 / (1 + np.exp(-np.clip(z, -500, 500)))
    
    def forward(self, X):
        self.cache = {'A0': X}
        A = X
        for l in range(1, self.L + 1):
            W, b = self.params[f'W{l}'], self.params[f'b{l}']
            Z = W @ A + b
            A = self.relu(Z) if l < self.L else self.sigmoid(Z)
            self.cache[f'Z{l}'], self.cache[f'A{l}'] = Z, A
        return A
    
    def loss(self, AL, Y):
        m = Y.shape[1]
        eps = 1e-15
        AL = np.clip(AL, eps, 1-eps)
        return -np.mean(Y * np.log(AL) + (1-Y) * np.log(1-AL))
    
    def backward(self, Y):
        grads = {}
        m = Y.shape[1]
        AL = self.cache[f'A{self.L}']
        
        # Gradient at output (binary cross-entropy + sigmoid)
        dA = -(Y / (AL + 1e-15)) + (1-Y) / (1-AL + 1e-15)
        
        for l in reversed(range(1, self.L + 1)):
            Z = self.cache[f'Z{l}']
            A_prev = self.cache[f'A{l-1}']
            W = self.params[f'W{l}']
            
            if l == self.L:  # sigmoid layer: dA * sigmoid'(Z)
                dZ = dA * self.sigmoid(Z) * (1 - self.sigmoid(Z))
            else:  # relu layer
                dZ = dA * self.relu_grad(Z)
            
            grads[f'dW{l}'] = (dZ @ A_prev.T) / m
            grads[f'db{l}'] = dZ.mean(axis=1, keepdims=True)
            dA = W.T @ dZ  # pass gradient backward
        
        return grads
    
    def update(self, grads, lr=0.01):
        for l in range(1, self.L + 1):
            self.params[f'W{l}'] -= lr * grads[f'dW{l}']
            self.params[f'b{l}'] -= lr * grads[f'db{l}']
    
    def train(self, X, Y, epochs=1000, lr=0.01):
        losses = []
        for epoch in range(epochs):
            AL = self.forward(X)
            loss = self.loss(AL, Y)
            grads = self.backward(Y)
            self.update(grads, lr)
            if epoch % 100 == 0:
                print(f"Epoch {epoch}: loss={loss:.4f}")
            losses.append(loss)
        return losses

# Test on XOR (non-linearly separable)
X = np.array([[0,0],[0,1],[1,0],[1,1]]).T  # (2, 4)
Y = np.array([[0,1,1,0]])                   # (1, 4)

nn = NeuralNetwork([2, 4, 1])
losses = nn.train(X, Y, epochs=5000, lr=0.1)
preds = (nn.forward(X) > 0.5).astype(int)
print(f"\nXOR predictions: {preds.ravel()}")
print(f"XOR targets:     {Y.ravel()}")
```

---

## Gotchas / Traps

- **Always check gradient magnitudes.** If gradients are < 1e-6 or > 1e3, something is wrong.
- **Transpose in backward pass is not optional.** δˡ = (Wˡ⁺¹)ᵀ δˡ⁺¹ — the transpose is the chain rule for matrix multiplication.
- **Batch norm should be BEFORE the activation** (the original paper), though there is debate.
- **Don't use sigmoid/tanh in hidden layers of deep networks** unless you have skip connections. Saturation causes vanishing gradients.
- **Learning rate too high for early training.** Warmup (slow start) prevents gradient explosions in the first few steps.

## Resources

- [Andrej Karpathy — micrograd (build backprop from scratch)](https://github.com/karpathy/micrograd)
- [3Blue1Brown — Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Michael Nielsen — Neural Networks and Deep Learning (free book)](http://neuralnetworksanddeeplearning.com/)
- [CS231n Module 1 — Neural Networks](https://cs231n.github.io/neural-networks-1/)

## Next

→ [[08_DEEP_LEARNING_ARCHITECTURES]] — designing networks that exploit structure in data
