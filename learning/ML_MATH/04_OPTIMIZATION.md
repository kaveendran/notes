# 04 — Optimization: Finding Minima in Loss Landscapes

Parent: [[00_CURRICULUM]] | Prev: [[03_PROBABILITY_AND_STATISTICS]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Every time you **fit a curve to data** — a dose–response curve to a noisy drug assay, a growth curve to OD readings, a logistic model to cell-type labels — you are doing **optimization**. You have some knobs (the model's parameters), and you turn them until the model best explains your measurements. "Best" means one number, the **loss**, is as small as possible. Training a neural network is the *exact same act*, just with millions of knobs instead of two. Master this module and "the model learned" stops being magic: it's a ball rolling downhill on an error surface.

### 2. The biology picture (no math symbols yet)

You ran a dose–response experiment: you gave cells increasing doses of a drug and measured survival. Your points are noisy (assays always are). You believe the true relationship is a smooth S-shaped curve, and that curve has a couple of **knobs** — say its midpoint (the dose at half-effect) and its steepness.

You want to choose the knob settings so the curve passes as close as possible to your dots. Here's the loop you'd do by instinct:

1. Guess some knob settings and draw the curve.
2. Measure **how wrong** it is — add up how far each dot sits from the curve. Call that total the **error** (one number).
3. Nudge each knob a little in the direction that makes the error *smaller*.
4. Repeat until nudging doesn't help anymore.

That's it. That instinctive loop *is* gradient descent.

> [!tip] The one idea
> Picture the error as a **landscape**: every possible knob setting is a spot on the ground, and the height at that spot is how wrong the model is there. Fitting = **rolling downhill** until you reach the bottom of a valley. The whole module is about doing that roll well.

### 3. Build it from zero

**The loss (a.k.a. cost) is a number that measures how wrong the model is.** Call the knobs $\theta$ (theta) — just a name for "all the parameters." The loss is a function $L(\theta)$: feed in knob settings, get back one number. Big number = bad fit; small number = good fit. Our whole goal is:

$$\theta^* = \arg\min_\theta \, L(\theta)$$

Read that as: "$\theta^*$ is the knob setting $\theta$ that makes $L$ as **small** as possible." $\arg\min$ just means "the argument (input) that minimizes."

**The loss landscape.** If there is one knob, $L(\theta)$ is a curve you could draw (height = loss). With two knobs it's a hilly surface. With a million knobs it's a surface in a million-dimensional space you can't picture — but the *rules are identical* to the 2D hill, which is why we learn them there.

**The gradient tells you which way is uphill.** The gradient, written $\nabla L$ (say "grad L"), is the slope of the landscape at your current spot. It points in the direction where the loss *increases* fastest. It comes straight from calculus — from [[02_CALCULUS_AND_AUTODIFF]], where a derivative *is* a slope. So to go **downhill**, step in the *opposite* direction: $-\nabla L$.

**Gradient descent = repeatedly step downhill.** One step is:

$$\theta \leftarrow \theta - \eta \, \nabla L(\theta)$$

The arrow $\leftarrow$ means "update $\theta$ to this new value." Piece by piece:
- $\nabla L(\theta)$ — the uphill direction at where you stand.
- the minus sign — flips it to point *downhill*.
- $\eta$ (eta) — the **learning rate**, i.e. how big a step you take.

**The learning rate $\eta$ is the step size, and it's the knob you'll fuss over most:**
- Too **big** → you leap clear over the valley and land higher up the far wall; the loss bounces around or blows up.
- Too **small** → you inch downhill so slowly training takes forever.
- Just right → steady, quick descent into the valley.

**Local vs global minima.** The lowest point of the whole landscape is the **global minimum** (the best possible fit). A valley that's low *nearby* but not the deepest overall is a **local minimum** — a dip you can get stuck in.

**Convex vs non-convex.** A **convex** landscape is a single smooth bowl: wherever you start, rolling downhill always reaches *the* bottom. (Line fitting and logistic regression are convex — nice.) A **non-convex** landscape is lumpy, with many valleys and ridges. (Neural networks are non-convex — you can land in a local dip.)

**Stochastic / mini-batch gradient descent (SGD).** Computing the loss over *all* your data every step is expensive. Instead, each step use a small random **mini-batch** (say 32 samples), compute the gradient on just those, and step. It's like estimating the downhill direction from a random handful of your assay wells instead of every well. The estimate is noisy — but that noise is a *feature*: the little random jiggles can kick you out of a shallow local dip.

### 4. See it — Mermaid diagrams

**The descent loop (rolling downhill):**

```mermaid
flowchart LR
    S["Start with a random guess<br/>for the parameters theta"] --> L["Compute the loss L<br/>how wrong are we now"]
    L --> G["Compute the gradient<br/>which way is uphill"]
    G --> U["Step downhill<br/>theta = theta - eta times grad"]
    U --> C{"Is the loss<br/>still dropping"}
    C -->|yes| L
    C -->|no| D["Done<br/>parameters minimize the loss"]
```

**Learning rate: too small vs just right vs too big:**

```mermaid
flowchart TD
    A["The loss landscape<br/>a hilly error surface"] --> B["Too small eta<br/>tiny steps, crawls forever"]
    A --> C["Just right eta<br/>steady descent to the valley"]
    A --> D["Too large eta<br/>overshoots and bounces out"]
```

**Convex vs non-convex (why the landscape's shape matters):**

```mermaid
flowchart LR
    X["Convex loss<br/>one smooth bowl"] --> Y["Any downhill path<br/>reaches THE global minimum"]
    Z["Non-convex loss<br/>many hills and valleys"] --> W["Downhill can stop<br/>in a shallow local dip"]
```

### 5. Worked by hand (tiny numbers)

Say our model has **one** knob $\theta$, and the best possible value happens to be $3$. A simple loss measuring "how far off are we" is:

$$L(\theta) = (\theta - 3)^2$$

This is a bowl (convex), lowest at $\theta = 3$ where $L = 0$. Its slope (gradient) from calculus is:

$$\nabla L(\theta) = 2(\theta - 3)$$

Start at a bad guess $\theta = 0$ with learning rate $\eta = 0.1$. Apply $\theta \leftarrow \theta - \eta\,\nabla L(\theta)$:

- **Step 1:** gradient $= 2(0 - 3) = -6$. Update: $\theta = 0 - 0.1(-6) = 0.6$.
- **Step 2:** gradient $= 2(0.6 - 3) = -4.8$. Update: $\theta = 0.6 - 0.1(-4.8) = 1.08$.
- **Step 3:** gradient $= 2(1.08 - 3) = -3.84$. Update: $\theta = 1.08 + 0.384 = 1.464$.

See it? $0 \to 0.6 \to 1.08 \to 1.464 \to \dots$ marching steadily toward $3$. The steps *shrink* as we approach, because the slope flattens near the bottom — the ball naturally eases into the valley. That is gradient descent, by hand.

> [!warning] Watch the step size
> Redo Step 1 with $\eta = 1$ instead: $\theta = 0 - 1(-6) = 6$. We shot *past* $3$ all the way to $6$ — now we're as wrong as when we started, on the other side. Bump it higher and each step gets worse: the loss diverges. That's an overshoot from too big a learning rate.

### 6. Run it in Python

```python
import numpy as np

# Loss for a one-knob model whose best value is 3 (like fitting one curve parameter).
def loss(theta):      return (theta - 3.0)**2
def grad(theta):      return 2.0 * (theta - 3.0)

def gradient_descent(theta, eta, steps=20):
    for t in range(steps):
        theta = theta - eta * grad(theta)   # theta <- theta - eta * grad
    return theta

# Good learning rate: converges toward 3
print("eta=0.1 ->", round(gradient_descent(0.0, 0.1), 4))   # ~2.99  (found the minimum)

# Too small: barely moves in 20 steps
print("eta=0.001 ->", round(gradient_descent(0.0, 0.001), 4))  # ~0.12 (crawling)

# Too large: overshoots and blows up
print("eta=1.1 ->", gradient_descent(0.0, 1.1))             # explodes to a huge number

# --- Mini-batch SGD flavor: noisy gradient still descends ---
rng = np.random.default_rng(0)
theta = 0.0
for t in range(200):
    noisy_grad = grad(theta) + rng.normal(0, 0.5)  # gradient from a random mini-batch is noisy
    theta -= 0.05 * noisy_grad
print("SGD ->", round(theta, 3))   # hovers near 3, jiggling from the noise
```

Run it. `eta=0.1` glides to ~3; `eta=0.001` barely budges; `eta=1.1` explodes; SGD lands near 3 but jiggles. You just felt every core idea of this module in ten lines.

### 7. 🔗 How this connects

- **← Prerequisites:** [[02_CALCULUS_AND_AUTODIFF]] (the gradient $\nabla L$ *is* a derivative — it comes from here) and [[01_LINEAR_ALGEBRA]] (parameters and gradients are vectors; the landscape's curvature is a matrix).
- **→ Used next in:** [[05_STATISTICAL_LEARNING_THEORY]] (minimizing training loss well is not the same as generalizing — this is where that gap is explained) and [[07_NEURAL_NETWORKS_FROM_SCRATCH]] (training a net = gradient descent on a huge non-convex loss).
- **⭐ Master patterns:** this note is where **(3) Probability & optimization are duals** lives — "find the most likely parameters" and "minimize a loss" are the same act (minimizing negative log-likelihood *is* gradient descent). It also feeds **(5) Bias–variance**, since *how* you optimize (step size, batch size, early stopping) quietly controls overfitting. See [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_03_OPTIMIZATION_LANDSCAPES]] — watch SGD, momentum, and Adam roll across real landscapes and see where each gets stuck.

### 8. ✅ Check yourself

> [!question] Q1
> In the update $\theta \leftarrow \theta - \eta\,\nabla L(\theta)$, why is there a **minus** sign?
> > [!success]- Answer
> > The gradient $\nabla L$ points *uphill* (direction of steepest **increase** in loss). We want to go **downhill** to reduce the loss, so we step in the opposite direction — hence the minus.

> [!question] Q2
> Loss $L(\theta) = (\theta - 3)^2$, so $\nabla L(\theta) = 2(\theta-3)$. Starting at $\theta = 0$ with $\eta = 0.1$, compute one gradient-descent step.
> > [!success]- Answer
> > Gradient at $0$ is $2(0-3) = -6$. Update: $\theta = 0 - 0.1(-6) = 0.6$. We moved from $0$ toward the minimum at $3$.

> [!question] Q3
> What goes wrong if the learning rate $\eta$ is **too large**? What if it's **too small**?
> > [!success]- Answer
> > Too large → steps overshoot the valley; the loss oscillates or diverges (blows up). Too small → steps are tiny; training is painfully slow and may stall before reaching the bottom.

> [!question] Q4
> A **convex** (bowl-shaped) loss vs a **non-convex** (lumpy) loss — why does the difference matter for whether you find the best answer?
> > [!success]- Answer
> > On a convex bowl, every downhill path reaches *the* single global minimum, so gradient descent is guaranteed to find the best fit. On a non-convex landscape there are many valleys, so you can get stuck in a **local** minimum that isn't the deepest. Neural nets are non-convex.

> [!question] Q5
> In mini-batch SGD, each step uses only a small random batch of data, making the gradient **noisy**. Give one reason that noise is actually helpful.
> > [!success]- Answer
> > The random jiggle can kick you out of a shallow local dip (or off a saddle/flat region) that a perfectly smooth descent would settle into — often leading to a better, flatter minimum. (Bonus: it's also far cheaper than using all the data each step.)

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $\theta^* = \arg\min_\theta L(\theta)$ | the knob setting $\theta$ that makes the loss smallest |
| $L(\theta) = \frac{1}{n}\sum_i \ell(f(x_i;\theta), y_i)$ (empirical risk) | average per-sample error over your dataset |
| $\nabla L(\theta_t)$ | the gradient — the uphill slope at your current spot |
| $\eta$ (learning rate) | step size — how far you move each update |
| SGD / mini-batch | estimate the downhill direction from a small random sample each step |
| momentum ($v_t = \beta v_{t-1} + \nabla L$) | a "rolling ball" that keeps some speed so it doesn't stall or zig-zag |
| Adam / AdamW | give each knob its own auto-tuned step size (the default optimizer today) |
| Hessian $H$ / second-order | the *curvature* of the landscape (how the slope itself changes) |
| convex | one smooth bowl — every local minimum is the global minimum |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It goes further (momentum, Adam/AdamW, learning-rate schedules, second-order methods, the geometry of high-dimensional landscapes). You now have the foundation to follow it.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Training a neural network is navigating a high-dimensional landscape. The landscape's geometry — not the algorithm's luck — determines whether you find a good solution. Understanding the landscape is more important than tuning the optimizer.

---

## Theory

### The Optimization Problem

```
θ* = argmin_θ L(θ)

L(θ) = (1/n) Σᵢ ℓ(f(xᵢ; θ), yᵢ)    (empirical risk)

θ = parameters (millions to billions)
f = model (neural network)
ℓ = per-sample loss (cross-entropy, MSE, etc.)
```

We can't solve this analytically for neural networks — the landscape is too complex. We use iterative descent.

---

### Gradient Descent: The Fundamental Algorithm

```
θ_{t+1} = θ_t - η · ∇L(θ_t)

η = learning rate (step size)
∇L = gradient (direction of steepest increase → step opposite)
```

**Variants:**

| Method | Gradient computed over | Update frequency |
|--------|------------------------|-----------------|
| Batch GD | Entire dataset | Once per epoch |
| SGD | Single sample | Each sample |
| Mini-batch SGD | Small batch (32-256) | Each batch |

Mini-batch SGD is universal in practice: noisy enough to escape local minima, efficient enough to train quickly.

---

### The Loss Landscape

For deep networks, the landscape is a function from ℝᴺ (parameters) → ℝ (loss).

```
N = 10⁸ parameters → 10⁸-dimensional landscape

In low dimensions:           In high dimensions:
  - Local minima are traps     - Local minima are rare (need N bad directions simultaneously)
  - Only one saddle point      - Saddle points are EVERYWHERE
  - Landscape is intuitive     - Geometry is counterintuitive
```

**Key empirical findings (from loss landscape research):**
- Most local minima for deep networks have similar loss values
- Bad minima have small basins; good minima have large, flat basins
- SGD's noise helps escape sharp minima → finds flatter minima
- Flat minima generalize better (less sensitive to parameter perturbation)

```
Sharp minimum:        Flat minimum:
     \/                  ───────────
   /    \               /           \
  /      \             /             \
 
Overfits specific     Generalizes better
training data         (small perturbation → small change in loss)
```

---

### Momentum: Accumulating Velocity

Standard SGD oscillates in narrow valleys (high curvature in some directions, low in others).

**Momentum** accumulates a velocity vector:
```
vₜ = β · vₜ₋₁ + ∇L(θₜ)        (momentum term)
θₜ₊₁ = θₜ - η · vₜ

β = 0.9 (typical) — exponential moving average of gradients
```

Effect: dampens oscillation across the valley, accelerates along it.

---

### Adam: Adaptive Learning Rates

**The key insight**: different parameters have very different gradient scales. A single learning rate is suboptimal.

Adam maintains per-parameter first and second moment estimates:
```
mₜ = β₁ · mₜ₋₁ + (1 - β₁) · gₜ          (mean of gradient)
vₜ = β₂ · vₜ₋₁ + (1 - β₂) · gₜ²          (mean of squared gradient)

m̂ₜ = mₜ / (1 - β₁ᵗ)                      (bias correction)
v̂ₜ = vₜ / (1 - β₂ᵗ)

θₜ₊₁ = θₜ - η · m̂ₜ / (√v̂ₜ + ε)

β₁ = 0.9, β₂ = 0.999, ε = 1e-8 (defaults)
```

**Geometric interpretation:**
- `m̂ₜ` = gradient direction (EMA)
- `√v̂ₜ` = gradient magnitude history
- Division normalizes: **big gradient history → small step; small history → big step**

This is per-parameter step normalization — each parameter gets its own effective learning rate.

**AdamW**: Adam + decoupled weight decay (L2 regularization applied directly, not through gradients). This is the current default optimizer for transformers.

---

### Learning Rate: The Most Important Hyperparameter

```
Too large:  loss diverges / oscillates
Too small:  training is extremely slow, may get stuck

Optimal:    largest η that still allows stable training
```

**Learning rate schedules:**

```
Step decay:       reduce by factor γ every k steps
Cosine annealing: η follows cosine from η_max to η_min
Warmup:           start small, ramp up, then decay
                  prevents early instability when gradients are large

One-cycle policy: ramp up then anneal → "super-convergence"
```

The learning rate is so important that the **learning rate finder** (Leslie Smith, 2017) is standard practice: sweep η from small to large, plot loss, pick the value just before the loss starts increasing.

---

### Convex vs Non-Convex Optimization

**Convex** (linear regression, logistic regression, SVMs):
```
L(αθ₁ + (1-α)θ₂) ≤ αL(θ₁) + (1-α)L(θ₂)    for α ∈ [0,1]

Property: every local minimum is a global minimum
Gradient descent guaranteed to converge to global optimum
```

**Non-convex** (neural networks):
```
Many local minima, saddle points, flat regions
Gradient descent not guaranteed to find global optimum
BUT: empirically, good local minima are found reliably
Reason: overparameterization makes optimization easier
```

---

### Second-Order Methods

Gradient descent uses only first-order information (gradient). Second-order methods use the Hessian:

**Newton's method:**
```
θₜ₊₁ = θₜ - H⁻¹ ∇L(θₜ)

H = Hessian (curvature information)
H⁻¹ ∇L = Newton step (naturally scaled by curvature)

Problem: H is n×n. For n=10⁸, storing H costs 10¹⁶ elements. Infeasible.
```

**L-BFGS**: approximates Hessian using gradient history. Used for smaller models (classical ML, language model fine-tuning in some cases).

**Natural gradient**: replaces Hessian with Fisher information matrix. Theoretically optimal but computationally expensive. Used in TRPO/PPO for RL.

---

### Regularization Through Optimization

Optimization choices implicitly regularize:

```
Early stopping:    stop before overfitting → implicit L2 regularization
SGD vs Adam:       SGD finds flatter minima → better generalization on some tasks
Batch size:        small batches → more noise → flatter minima
Learning rate:     higher η → larger implicit regularization
Dropout during SGD: adds noise to activations
```

---

## Key Comparison

| Optimizer | Pros | Cons |
|-----------|------|------|
| SGD | Simple, finds flat minima, good generalization | Sensitive to LR, slow on ill-conditioned problems |
| SGD + Momentum | Faster than SGD | Still sensitive to LR |
| Adam | Fast convergence, robust to LR | May generalize slightly worse than SGD on some tasks |
| AdamW | Adam + correct weight decay | Standard choice for transformers |
| L-BFGS | Second-order convergence | Only feasible for small models |

---

## Lab Exercises

**Exercise 1**: Implement and compare optimizers.
```python
import numpy as np
import matplotlib.pyplot as plt

# Rosenbrock function (classic optimization benchmark)
def rosenbrock(w):
    x, y = w
    return (1 - x)**2 + 100*(y - x**2)**2

def rosenbrock_grad(w):
    x, y = w
    dx = -2*(1 - x) - 400*x*(y - x**2)
    dy = 200*(y - x**2)
    return np.array([dx, dy])

def sgd(grad_fn, w0, lr=0.001, n_steps=5000):
    w = w0.copy()
    trajectory = [w.copy()]
    for _ in range(n_steps):
        g = grad_fn(w)
        w -= lr * g
        trajectory.append(w.copy())
    return np.array(trajectory)

def adam(grad_fn, w0, lr=0.01, beta1=0.9, beta2=0.999, eps=1e-8, n_steps=5000):
    w = w0.copy()
    m, v = np.zeros_like(w), np.zeros_like(w)
    trajectory = [w.copy()]
    for t in range(1, n_steps + 1):
        g = grad_fn(w)
        m = beta1 * m + (1 - beta1) * g
        v = beta2 * v + (1 - beta2) * g**2
        m_hat = m / (1 - beta1**t)
        v_hat = v / (1 - beta2**t)
        w -= lr * m_hat / (np.sqrt(v_hat) + eps)
        trajectory.append(w.copy())
    return np.array(trajectory)

w0 = np.array([-1.0, 1.0])
traj_sgd = sgd(rosenbrock_grad, w0)
traj_adam = adam(rosenbrock_grad, w0)

print(f"SGD final: {traj_sgd[-1]}, loss: {rosenbrock(traj_sgd[-1]):.4f}")
print(f"Adam final: {traj_adam[-1]}, loss: {rosenbrock(traj_adam[-1]):.4f}")
# True minimum: [1, 1] with loss 0
```

**Exercise 2**: Visualize the loss landscape.
```python
import numpy as np
import matplotlib.pyplot as plt

w1 = np.linspace(-2, 2, 100)
w2 = np.linspace(-1, 3, 100)
W1, W2 = np.meshgrid(w1, w2)
Z = (1 - W1)**2 + 100*(W2 - W1**2)**2

plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.contourf(W1, W2, np.log(Z + 1), levels=30, cmap='viridis')
plt.colorbar()
plt.title('Loss landscape (log scale)')

plt.subplot(1, 2, 2)
plt.contourf(W1, W2, np.log(Z + 1), levels=30, cmap='viridis')
plt.plot(traj_adam[:, 0], traj_adam[:, 1], 'r-', label='Adam')
plt.plot(traj_sgd[:, 0], traj_sgd[:, 1], 'b-', label='SGD')
plt.scatter([1], [1], c='yellow', s=100, zorder=5, label='Optimum')
plt.legend()
plt.title('Optimization trajectories')
plt.tight_layout()
plt.show()
```

---

## Gotchas / Traps

- **Learning rate is the first thing to tune.** Most training failures are bad learning rates.
- **Adam's β₂ matters more than people think.** Increasing β₂ from 0.999 to 0.9999 can improve stability on some tasks.
- **Gradient clipping is standard for RNNs and transformers.** Without it, single large gradients blow up training.
- **Batch normalization changes the optimization landscape** by making it more scale-invariant. This is why larger learning rates work with BN.
- **Adam does not use true weight decay** unless you use AdamW. L2 regularization on gradients ≠ weight decay when adaptive learning rates are involved.

## Resources

- [Sebastian Ruder — Optimization for DL overview](https://ruder.io/optimizing-gradient-descent/)
- [distill.pub — Why Momentum Really Works](https://distill.pub/2017/momentum/)
- [Visualizing Loss Landscapes](https://losslandscape.com/)
- Boyd & Vandenberghe — [Convex Optimization (free)](https://web.stanford.edu/~boyd/cvxbook/)

## Next

→ [[05_STATISTICAL_LEARNING_THEORY]] — why optimization on training data produces models that generalize
