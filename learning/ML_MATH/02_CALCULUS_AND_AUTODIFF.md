# 02 — Calculus and Autodiff: How Change Propagates

Parent: [[00_CURRICULUM]] | Prev: [[01_LINEAR_ALGEBRA]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Every time a model trains, the computer asks one question millions of times: *"If I nudge this knob a tiny bit, does my error go up or down, and by how much?"* That question **is** a derivative. The **gradient** answers it for *all* knobs at once, and **backpropagation** is the trick that computes it automatically. This is the same math a biologist uses for **sensitivity analysis** — "which input most changes cell growth?" Master this module and the training loop behind [[04_OPTIMIZATION]] and [[07_NEURAL_NETWORKS_FROM_SCRATCH]] stops being magic and becomes mechanical.

### 2. The biology picture (no math symbols yet)

You add an enzyme-targeting drug to cells and measure growth rate at each dose. You get a **dose-response curve** — a smooth line that climbs, then flattens out (a Michaelis-Menten-style saturation curve).

A **function** is just this rule: *"give me a dose, I give you a growth rate."* Input → output.

Now the question a biologist actually cares about: *at this particular dose, if I add a tiny bit more drug, how much does growth change?*

- On the **steep** part of the curve, a tiny dose bump → a big growth change. **Sensitive.**
- On the **flat** (saturated) part, the same bump → almost no change. **Insensitive.**

That "how much does the output change per tiny change in the input" is the **slope** at that point — and that is exactly what a derivative measures. Still no symbols: a derivative is a **sensitivity**.

> [!tip] The one idea
> A **derivative** = how sensitive the output is to a tiny nudge of the input, *right here*.
> Big slope = "this knob matters a lot right now." Zero slope = "you're at a flat spot — a peak, a valley, or a plateau."

### 3. Build it from zero

**A function is an input→output rule.** Write it $f$. If dose is $x$ and growth is $y$, then $y = f(x)$ — "feed in $x$, get out $f(x)$."

**Slope over a step.** Pick a dose $x$, then nudge it by a small amount $\Delta x$ (read "delta x", meaning *a tiny change in $x$*). Growth moves from $f(x)$ to $f(x+\Delta x)$. The average slope across that step is
$$\text{slope} = \frac{f(x+\Delta x) - f(x)}{\Delta x} = \frac{\text{change in output}}{\text{change in input}}.$$

**The derivative** is that slope as the nudge shrinks to nothing (an infinitely small step):
$$\frac{df}{dx} = \lim_{\Delta x \to 0} \frac{f(x+\Delta x) - f(x)}{\Delta x}.$$
The symbol $\frac{df}{dx}$ (also written $f'(x)$) reads "the derivative of $f$ with respect to $x$" — the sensitivity of $f$ to $x$ at the point $x$. The $\lim$ just means "the value we approach as $\Delta x$ gets arbitrarily small."

The single most useful consequence is the **local linear approximation**:
$$f(x + \Delta x) \approx f(x) + \frac{df}{dx}\,\Delta x.$$
In words: near a point, the curve looks like a straight line whose slope is the derivative. "How far does the output move? Sensitivity times the nudge."

**Many knobs → partial derivatives.** Real models depend on many inputs at once — say growth depends on drug dose $x_1$ and temperature $x_2$, so $f(x_1, x_2)$. A **partial derivative** $\frac{\partial f}{\partial x_1}$ (the curly $\partial$ means "partial") is the sensitivity to *one* knob while holding the others frozen — turn drug up a hair, keep temperature fixed.

**The gradient = the vector of all partial derivatives.** Stack one sensitivity per knob:
$$\nabla f = \left[\frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \dots, \frac{\partial f}{\partial x_n}\right].$$
The symbol $\nabla f$ (read "grad f") is just a list — one number per input, exactly like the vectors from [[01_LINEAR_ALGEBRA]]. Its meaning: **it points in the direction of steepest increase** of $f$. To *decrease* $f$ (lower your error), step the opposite way, $-\nabla f$. That one fact is the whole idea of gradient descent.

**The chain rule = multiply sensitivities through a chain.** Suppose growth depends on an enzyme's activity, and enzyme activity depends on dose: dose $\to$ enzyme $\to$ growth. This is a **composition**, written $f(x) = g(h(x))$, meaning "apply $h$ first, then apply $g$." How sensitive is growth to dose? Multiply the sensitivities along the path:
$$\frac{df}{dx} = \underbrace{g'(h(x))}_{\text{enzyme}\to\text{growth}} \cdot \underbrace{h'(x)}_{\text{dose}\to\text{enzyme}}.$$
If a dose bump changes enzyme activity by 2 per unit, and enzyme changes growth by 3 per unit, then dose changes growth by $2 \times 3 = 6$ per unit. **Sensitivities along a chain multiply.**

**Backprop = the chain rule run automatically.** A program that computes an error is really a chain (a graph) of tiny steps: multiply, add, square, and so on. Each step has a known local sensitivity. **Backpropagation** walks the graph *backward* from the error, multiplying local sensitivities as it goes, and hands you $\frac{\partial \, \text{error}}{\partial \, \text{every knob}}$ — the entire gradient — in one sweep. That is all it does.

### 4. See it — Mermaid diagrams

**A function is a rule; its derivative is the local slope:**

```mermaid
flowchart LR
    X["dose x"] --> F{{"function f<br/>the dose-response rule"}}
    F --> Y["growth y = f(x)"]
    Y --> D["derivative df/dx<br/>= slope here<br/>= sensitivity"]
```

**Chain rule — sensitivities multiply along the path:**

```mermaid
flowchart LR
    x["dose x"] -->|"h'(x)"| h["enzyme h(x)"]
    h -->|"g'(h)"| g["growth g of h of x"]
    g --> tot["total sensitivity<br/>df/dx = g'(h) * h'(x)"]
```

**Backpropagation — the chain rule over a computation graph, run backward:**

```mermaid
flowchart LR
    w["knob w"] --> z1["z1 = w * x"]
    xin["input x"] --> z1
    z1 --> z2["z2 = z1 + b"]
    b["knob b"] --> z2
    z2 --> L["error L = z2 squared"]
    L -.->|"grad dL/dz2"| z2
    z2 -.->|"grad dL/dz1"| z1
    z1 -.->|"grad dL/dw"| w
```

### 5. Worked by hand (tiny numbers)

**Part A — a derivative is a slope.** Take $f(x) = x^2$, whose derivative is $f'(x) = 2x$.
At $x = 3$: slope $= 2 \cdot 3 = 6$. Check it with a tiny nudge $\Delta x = 0.001$:
$$\frac{f(3.001) - f(3)}{0.001} = \frac{9.006001 - 9}{0.001} = 6.001 \approx 6. \checkmark$$

**Part B — backprop through a loss.** Use the graph $L = (wx + b - y)^2$ with $w=3,\ x=2,\ b=-1,\ y=1$.

Forward pass (left to right):
- $z_1 = w x = 3 \cdot 2 = 6$
- $z_2 = z_1 + b = 6 + (-1) = 5$
- $z_3 = z_2 - y = 5 - 1 = 4$
- $L = z_3^2 = 16$

Backward pass (right to left, multiplying local sensitivities):
- $\dfrac{dL}{dz_3} = 2 z_3 = 8$
- $\dfrac{dL}{dz_2} = 8 \cdot 1 = 8$
- $\dfrac{dL}{dz_1} = 8 \cdot 1 = 8$
- $\dfrac{dL}{dw} = 8 \cdot x = 8 \cdot 2 = 16$
- $\dfrac{dL}{db} = 8 \cdot 1 = 8$

The error rises **16 units per unit increase in $w$**, so to shrink the error you nudge $w$ *down*. That single number is exactly what training uses to update $w$.

### 6. Run it in Python

```python
import numpy as np

# --- A dose-response function (Michaelis-Menten-style saturation) ---
def growth(dose, Vmax=10.0, K=2.0):
    return Vmax * dose / (K + dose)          # climbs, then saturates

# --- Derivative = sensitivity, estimated by a tiny symmetric nudge ---
def sensitivity(f, x, eps=1e-6):
    return (f(x + eps) - f(x - eps)) / (2 * eps)

print("slope at low dose (steep):", round(sensitivity(growth, 0.5), 4))
print("slope at high dose (flat):", round(sensitivity(growth, 20.0), 4))
# low dose is far more sensitive -> that knob matters more there

# --- Gradient: sensitivity to MANY knobs at once ---
def f(x):                                     # x = [x1, x2]
    return x[0]**2 + 3*x[0]*x[1]
def grad(f, x, eps=1e-6):
    g = np.zeros_like(x)
    for i in range(len(x)):
        xp = x.copy(); xp[i] += eps
        xm = x.copy(); xm[i] -= eps
        g[i] = (f(xp) - f(xm)) / (2*eps)
    return g
x = np.array([1.0, 2.0])
print("gradient (steepest-increase direction):", grad(f, x))  # ~ [8, 3]

# --- Chain rule: sensitivities multiply along dose -> enzyme -> growth ---
h = lambda x: 2*x + 1                          # dose -> enzyme,  h'(x) = 2
g = lambda u: u**3                             # enzyme -> growth, g'(u) = 3u^2
x0 = 1.0
chained = sensitivity(g, h(x0)) * sensitivity(h, x0)   # g'(h(x)) * h'(x)
direct  = sensitivity(lambda x: g(h(x)), x0)           # d/dx of g(h(x))
print("chain rule:", round(chained, 3), " direct:", round(direct, 3))  # match
```

Run it. The low dose is far more sensitive than the saturated one; the gradient reads `[8, 3]`; and the chain-rule product equals the direct derivative — sensitivities really do multiply.

### 7. 🔗 How this connects

- **← Prerequisite:** [[01_LINEAR_ALGEBRA]] — a gradient is a vector, a Jacobian is a matrix, and backprop is just chained matrix multiplies.
- **→ Used next in:** [[04_OPTIMIZATION]] (gradient descent = repeatedly step along $-\nabla f$), [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (training each layer *is* backprop through this graph).
- **⭐ Master pattern:** this is the home of pattern **(3) Probability & optimization are duals** — the gradient machinery is the engine that turns a loss into a parameter update (gradient descent). See [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_02_BACKPROP_FROM_SCRATCH]] — build a tiny autodiff engine and watch the chain rule flow backward through a graph.

### 8. ✅ Check yourself

> [!question] Q1
> On a dose-response curve the slope is large at low dose and near zero at saturation. In plain words, what does a *near-zero derivative* tell a biologist?
> > [!success]- Answer
> > At that dose the output (growth) barely responds to more drug — you're on the flat, saturated part. Extra drug is wasted; that knob has stopped mattering there.

> [!question] Q2
> For $f(x) = x^2$ the derivative is $f'(x) = 2x$. What is the slope at $x = 5$, and estimate $f(5.01)$ using the local linear approximation.
> > [!success]- Answer
> > Slope $= 2 \cdot 5 = 10$. Approx: $f(5.01) \approx f(5) + 10(0.01) = 25 + 0.1 = 25.1$ (the true value is $25.1001$).

> [!question] Q3
> A dose bump changes enzyme activity by 4 per unit ($h' = 4$); enzyme changes growth by 0.5 per unit ($g' = 0.5$). How sensitive is growth to dose?
> > [!success]- Answer
> > Chain rule — multiply along the path: $\frac{df}{dx} = g' \cdot h' = 0.5 \times 4 = 2$. Growth changes by 2 per unit of dose.

> [!question] Q4
> The gradient $\nabla f$ points in the direction of steepest *increase*. If you want to *minimize* an error, which way do you step, and why does that connect to [[04_OPTIMIZATION]]?
> > [!success]- Answer
> > Step in $-\nabla f$ (downhill). Taking many small steps in $-\nabla f$ is exactly **gradient descent** — the core training loop of [[04_OPTIMIZATION]].

> [!question] Q5
> In the graph $L = (wx+b-y)^2$ with $w=3, x=2, b=-1, y=1$, backprop gave $\frac{dL}{dw} = 16$. What does that number tell you to do to $w$?
> > [!success]- Answer
> > The error rises 16 units per unit increase in $w$, so nudging $w$ *down* reduces the error. That single number is precisely what gradient descent uses to update $w$.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $f'(x)$, $\frac{df}{dx}$ | the derivative = sensitivity / slope at a point |
| $\frac{\partial f}{\partial x_i}$ | partial derivative = sensitivity to one knob, others held fixed |
| $\nabla f$ | gradient = the list of all partial derivatives = steepest-increase direction |
| $J_f$ (Jacobian) | matrix of sensitivities: output $i$ vs input $j$ (a layer $y = Wx$ has $J = W$) |
| $H_f$ (Hessian) | matrix of second derivatives = curvature (bowl vs saddle) |
| $f = g \circ h$ | composition: apply $h$, then $g$; sensitivities multiply (chain rule) |
| forward / reverse mode | two directions to multiply the chain; **reverse mode = backprop** |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (Jacobians, Hessians, vanishing/exploding gradients, softmax derivatives, forward vs reverse mode). You now have the foundation to follow all of it.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: A derivative is a local linear approximation. Backpropagation is just the chain rule applied to a computation graph. Once you see this, the "magic" of deep learning training disappears — it becomes mechanical.

---

## Theory

### The Wrong Mental Model

Most people see calculus as formulas for slopes and areas. In ML, this view makes backprop look like a mysterious algorithm.

### The Right Mental Model

**Differentiation = local linearization.**

The derivative f'(x) answers: "near point x, how does f behave as a linear function?"

```
f(x + Δx) ≈ f(x) + f'(x) · Δx    (1D)
f(x + Δx) ≈ f(x) + ∇f(x)ᵀ Δx    (multi-D, gradient)
f(x + Δx) ≈ f(x) + Jf(x) · Δx   (multi-D, Jacobian)
```

**The chain rule** = composition of local linearizations.

If f = g ∘ h (f is "apply h then apply g"), then:
```
f'(x) = g'(h(x)) · h'(x)     (1D)
Jf(x) = Jg(h(x)) · Jh(x)    (multi-D, Jacobians compose by matrix multiplication)
```

**Backpropagation is the chain rule, applied from output to input through a computation graph.**

---

### Gradients, Jacobians, Hessians

**Gradient** ∇f: ℝⁿ → ℝⁿ (scalar function → vector)
```
∇f(x) = [∂f/∂x₁, ∂f/∂x₂, ..., ∂f/∂xₙ]ᵀ

Points in the direction of steepest INCREASE.
To minimize f: move in direction -∇f.
```

**Jacobian** J: ℝⁿ → ℝᵐ (vector function → matrix)
```
Jf(x)ᵢⱼ = ∂fᵢ/∂xⱼ    (how output i changes with input j)

Neural network layer: y = Wx + b
Jacobian = W    (the weight matrix IS the Jacobian)
```

**Hessian** H: ℝⁿ → ℝⁿˣⁿ (scalar function → matrix)
```
Hf(x)ᵢⱼ = ∂²f/∂xᵢ∂xⱼ    (second-order curvature)

Positive definite H → bowl shape (minimum)
Negative definite H → inverted bowl (maximum)
Indefinite H → saddle point (most common in deep learning)
```

---

### Computation Graphs and Backpropagation

Any function computed by a program can be represented as a **directed acyclic graph (DAG)** where:
- Nodes = intermediate values
- Edges = dependencies
- Forward pass = evaluate nodes from inputs to output
- Backward pass = propagate gradients from output to inputs

```
Example: L = (wx + b - y)²

Forward pass:
  z₁ = w * x      (multiply)
  z₂ = z₁ + b     (add)
  z₃ = z₂ - y     (subtract)
  L  = z₃²        (square)

Backward pass (chain rule, right to left):
  dL/dz₃ = 2z₃
  dL/dz₂ = dL/dz₃ · dz₃/dz₂ = 2z₃ · 1 = 2z₃
  dL/dz₁ = dL/dz₂ · 1 = 2z₃
  dL/dw  = dL/dz₁ · dz₁/dw = 2z₃ · x
  dL/db  = 2z₃
```

**Every layer in a neural network is a node in this graph.**

The backward pass simply applies the chain rule, accumulating gradients from outputs toward inputs. This is why it's called "backpropagation" — gradients propagate backward.

---

### Local Gradient Recipes

Every primitive operation has a simple "local gradient" formula:

```
Operation      | Forward           | Backward (gradient of output → gradient of inputs)
---------------|-------------------|--------------------------------------------------
Addition       | z = x + y         | ∂z/∂x = 1,  ∂z/∂y = 1
Multiplication | z = x * y         | ∂z/∂x = y,  ∂z/∂y = x
Max            | z = max(x, y)     | ∂z/∂x = 1{x>y}, ∂z/∂y = 1{y>x}
Exp            | z = exp(x)        | ∂z/∂x = exp(x) = z
Log            | z = log(x)        | ∂z/∂x = 1/x
Sigmoid        | z = 1/(1+e⁻ˣ)    | ∂z/∂x = z(1-z)
ReLU           | z = max(0, x)     | ∂z/∂x = 1{x>0}
Matmul         | Z = XW            | ∂L/∂X = ∂L/∂Z · Wᵀ,  ∂L/∂W = Xᵀ · ∂L/∂Z
```

**These are the only things backprop does.** A neural network is just a long chain of these primitives.

---

### Forward vs Reverse Mode Autodiff

Two ways to apply the chain rule:

```
Forward mode:   propagate ∂output/∂input_i for ONE input
                Efficient when: n inputs < m outputs (rare in ML)

Reverse mode:   propagate ∂loss/∂input from ONE output
                Efficient when: m outputs < n inputs (always true in ML)
                This IS backpropagation.
```

Why reverse mode? In ML, loss is 1 scalar. Parameters are millions. Reverse mode computes ALL gradients in one backward pass — same cost as one forward pass.

---

### Vanishing and Exploding Gradients

```
Deep network: L → hₙ → hₙ₋₁ → ... → h₁ → x

∂L/∂x = ∂L/∂hₙ · Jₙ · Jₙ₋₁ · ... · J₁

If each Jacobian has singular values < 1:
  product → 0 exponentially (vanishing gradient)
  early layers receive near-zero gradient → don't learn

If each Jacobian has singular values > 1:
  product → ∞ exponentially (exploding gradient)
  training diverges
```

**Solutions:**
- Residual connections (skip connections): add identity path, gradient can bypass layers
- Batch normalization: normalize activations → keeps Jacobian singular values near 1
- Careful initialization (Xavier, He): keep signal variance constant through layers
- Gradient clipping: cap gradient norm for exploding gradients
- LSTM/GRU gates: learned gating prevents vanishing in RNNs

---

### Important Derivatives in ML

```
Softmax:        σ(x)ᵢ = exp(xᵢ) / Σⱼ exp(xⱼ)
                ∂σᵢ/∂xⱼ = σᵢ(δᵢⱼ - σⱼ)    (Jacobian is a matrix)

Cross-entropy + Softmax:  L = -Σᵢ yᵢ log(σᵢ)
                           ∂L/∂xᵢ = σᵢ - yᵢ    (beautifully simple)

Layer norm:     The gradient through LayerNorm has a centering effect —
                removes gradient components along the mean direction

Attention:      ∂/∂Q [softmax(QKᵀ/√d) V] involves Jacobian through softmax
                handled automatically by autograd frameworks
```

---

## Lab Exercises

**Exercise 1**: Build a tiny autograd engine from scratch.
```python
class Value:
    def __init__(self, data, children=(), op=''):
        self.data = data
        self.grad = 0.0
        self._backward = lambda: None
        self._prev = set(children)
        self.op = op

    def __add__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data + other.data, (self, other), '+')
        def _backward():
            self.grad += out.grad   # chain rule: d(a+b)/da = 1
            other.grad += out.grad  # d(a+b)/db = 1
        out._backward = _backward
        return out

    def __mul__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data * other.data, (self, other), '*')
        def _backward():
            self.grad += other.data * out.grad  # d(a*b)/da = b
            other.grad += self.data * out.grad  # d(a*b)/db = a
        out._backward = _backward
        return out

    def relu(self):
        out = Value(max(0, self.data), (self,), 'ReLU')
        def _backward():
            self.grad += (out.data > 0) * out.grad
        out._backward = _backward
        return out

    def backward(self):
        topo = []
        visited = set()
        def build_topo(v):
            if v not in visited:
                visited.add(v)
                for child in v._prev:
                    build_topo(child)
                topo.append(v)
        build_topo(self)
        self.grad = 1.0
        for v in reversed(topo):
            v._backward()

# Test it
x = Value(2.0)
w = Value(3.0)
b = Value(-1.0)
y = Value(1.0)

z = x * w + b            # forward pass
L = (z - y) * (z - y)    # MSE loss
L.backward()              # backward pass

print(f"x.grad = {x.grad}")  # dL/dx
print(f"w.grad = {w.grad}")  # dL/dw = 2*(wx+b-y)*x
print(f"b.grad = {b.grad}")  # dL/db = 2*(wx+b-y)
```

**Exercise 2**: Verify gradients numerically.
```python
import numpy as np

def numerical_gradient(f, x, eps=1e-5):
    grad = np.zeros_like(x)
    for i in range(len(x)):
        x_plus = x.copy(); x_plus[i] += eps
        x_minus = x.copy(); x_minus[i] -= eps
        grad[i] = (f(x_plus) - f(x_minus)) / (2 * eps)
    return grad

# Example: f(x) = x₁² + 3x₁x₂
def f(x):
    return x[0]**2 + 3*x[0]*x[1]

def analytical_grad(x):
    return np.array([2*x[0] + 3*x[1], 3*x[0]])

x = np.array([1.0, 2.0])
num_grad = numerical_gradient(f, x)
ana_grad = analytical_grad(x)
print(f"Numerical: {num_grad}")
print(f"Analytical: {ana_grad}")
print(f"Max error: {np.max(np.abs(num_grad - ana_grad)):.1e}")
# Should be ~1e-10
```

---

## Gotchas / Traps

- **Gradient flows through operations, not variables.** `x.grad` is only meaningful if `x` is a leaf in the computation graph.
- **In-place operations break autograd.** Frameworks track the history through tensor identity — in-place modification destroys this.
- **Non-differentiable points** (ReLU at 0, max): frameworks use subgradients (typically 0 at the kink). This rarely causes practical issues.
- **Numerical gradient checking** is slow (O(n) forward passes) — only for debugging, never for training.
- **Second-order methods** (Newton's method, natural gradient) use the Hessian or Fisher information. They converge faster but each step costs O(n²) or O(n³) in parameters — infeasible for deep nets with millions of params.

## Resources

- [Andrej Karpathy — micrograd](https://github.com/karpathy/micrograd) ← the best tutorial on autograd
- [3Blue1Brown — What is backpropagation?](https://www.youtube.com/watch?v=Ilg3gGewQ5U)
- [CS231n — Backpropagation notes](https://cs231n.github.io/optimization-2/)
- Goodfellow et al. Deep Learning — Chapter 6 (backprop)

## Next

→ [[03_PROBABILITY_AND_STATISTICS]] — the probabilistic foundation behind every loss function
