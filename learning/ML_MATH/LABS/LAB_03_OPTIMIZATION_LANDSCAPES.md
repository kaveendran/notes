# LAB 03 — Optimization Landscapes: Visualizing the Loss Terrain

Parent: [[../00_CURRICULUM]] | Theory: [[../04_OPTIMIZATION]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the one idea this lab visualizes — **the loss landscape and how optimizers descend it** — from zero, using a curve-fitting example from the lab bench. Every symbol is defined before use. Read top-to-bottom; the **"Advanced track begins here"** divider hands you off to the full landscape code below.

### 1. Why you should care

**What you'll build:** visualizations of 2-D loss "terrains" with SGD, Momentum, Adam, and RMSprop rolling downhill across them — so you can *see* why one optimizer crawls, one oscillates, and one glides. In biology this is exactly what happens under the hood every time you fit a **dose–response curve** to a drug assay: the software is quietly rolling downhill on a loss surface to find the best parameters.

### 2. The biology picture

You ran a dose–response assay: several drug doses, and at each dose you measured cell viability, with noise. You have a model (say a sigmoid) with a couple of parameters — its steepness and its midpoint (the IC50). "Fitting" means choosing parameters so the curve passes as close as possible to your noisy points. Now imagine a map whose two axes are those two parameters and whose height is the total mismatch (the loss) at that parameter setting. Good fits are deep valleys; bad fits are high ground. Fitting = starting somewhere on this terrain and walking downhill to the lowest valley. The lab swaps the assay for famous 2-D test terrains, but the mental picture is your curve fit: parameters are coordinates, loss is altitude.

### 3. The key idea from zero

Collect a model's tunable numbers into a parameter vector $w$. The **loss** $L(w)$ is one number: how badly the model fits the data at that $w$. As $w$ varies, $L(w)$ traces out a surface — the **loss landscape**. Training = find the $w$ where $L$ is lowest.

The compass is the **gradient** $\nabla L(w)$: the vector pointing in the direction of *steepest increase*. So to go *down*, step against it. That is **gradient descent**:
$$w \leftarrow w - \eta \,\nabla L(w)$$
where $\eta$ (the **learning rate**) is the step size. Too small and you crawl; too big and you overshoot the valley and bounce.

Plain gradient descent struggles when the valley is a long narrow canyon (steep one way, shallow the other) or near a **saddle point** (uphill one way, downhill another). The fancier optimizers all tweak the update rule to cope: **Momentum** builds up velocity so it doesn't stall, and **Adam / RMSprop** rescale the step per-parameter so a narrow canyon stops causing wild oscillation. This lab lets you watch each strategy trace its path across the same terrain.

### 4. See it — the lab pipeline

```mermaid
flowchart TD
    D["noisy assay data<br/>dose vs response"] --> M["model with parameters w"]
    M --> Loss["loss surface L of w<br/>mismatch as a terrain"]
    Loss --> O["pick an optimizer<br/>SGD, Momentum, Adam, RMSprop"]
    O --> S["repeat: step downhill against the gradient"]
    S --> T["trajectory across the terrain"]
    T --> C["compare who reaches the valley fastest"]
```

### 5. Warm-up by hand

Fit a single parameter $w$ whose loss is $L(w) = (w-3)^2$ — the best fit sits at $w=3$. The gradient is $L'(w) = 2(w-3)$. Start at $w=0$ with learning rate $\eta = 0.1$.

- Step 1: $g = 2(0-3) = -6$, so $w \leftarrow 0 - 0.1(-6) = 0.6$.
- Step 2: $g = 2(0.6-3) = -4.8$, so $w \leftarrow 0.6 + 0.48 = 1.08$.
- Step 3: $g = 2(1.08-3) = -3.84$, so $w \leftarrow 1.08 + 0.384 = 1.464$.

Each step moves toward $3$, and the steps shrink as the slope flattens near the bottom — you are rolling into the valley. That is every optimizer in the lab, in one dimension.

### 6. Setup in Python

```python
import numpy as np

# Loss terrain: L(w) = (w - 3)^2, lowest at w = 3
def loss(w): return (w - 3.0)**2
def grad(w): return 2.0 * (w - 3.0)

w  = 0.0        # start position
lr = 0.1        # learning rate = step size
trajectory = [w]

for step in range(20):
    g = grad(w)          # slope under our feet
    w = w - lr * g       # step downhill
    trajectory.append(w)

print("final w:", round(w, 3), "(target 3.0)")
```

The lab scales this up to **2-D terrains** — Rosenbrock's banana valley, a saddle, an ill-conditioned narrow valley — and swaps the plain update for SGD, Momentum, RMSprop, and Adam, plotting each `trajectory` on the contour map. Same loop, richer landscape.

### 7. 🔗 How this connects

- **← Applies the module:** [[04_OPTIMIZATION]] — gradients, learning rate, momentum, adaptive methods, saddle points, conditioning.
- **⭐ Master patterns:** **(3) Probability and optimization are duals** — the Part 6 logistic-regression loss is a negative log-likelihood, so descending it = maximizing label probability. **(5) Bias–variance** — the mini-batch section shows smaller batches give noisier (higher-variance) gradients, a trade-off that can actually help escape bad minima. See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Back to the map:** [[00_CURRICULUM]].

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> In the loss-landscape picture, what do the axes represent and what does height represent?
> > [!success]- Answer
> > The axes are the model's parameters ($w$); height is the loss $L(w)$ — how badly the model fits at that parameter setting. Valleys = good fits.

> [!question] Q2
> The gradient points in the direction of steepest *increase*. So why does the update **subtract** it?
> > [!success]- Answer
> > We want to go downhill (decrease the loss), which is the opposite direction — hence $w \leftarrow w - \eta\nabla L$.

> [!question] Q3
> The learning rate $\eta$ is set far too large. What goes wrong on the terrain?
> > [!success]- Answer
> > Each step overshoots the valley; the point bounces across or up the far wall and can diverge instead of settling at the bottom.

> [!question] Q4
> What is a saddle point, and why doesn't plain gradient descent simply get stuck there?
> > [!success]- Answer
> > A point that curves up in one direction and down in another (like $x^2 - y^2$). The gradient is exactly zero only *at* the saddle; nudge slightly off and there is a downhill direction to follow — noise or momentum carries the optimizer through.

> [!question] Q5
> Why do Adam and RMSprop handle a narrow valley better than plain SGD?
> > [!success]- Answer
> > They rescale the step per-parameter, so a steep direction stops causing wild oscillation while the shallow direction crawls — the path down the canyon becomes much straighter.

### 9. 🌉 Bridge into the lab

You now have the one move — evaluate the gradient, step downhill, repeat — plus the vocabulary of landscapes, learning rate, saddles, and adaptive optimizers. The lab below turns this into 2-D contour maps and animated trajectories so you can watch each optimizer's personality. Start at **Objective** and run the cells.

---
### ⏭️ Advanced track begins here
---

> **What you build**: Interactive visualizations of 2D loss landscapes and optimization trajectories. You will see WHY different optimizers behave differently, what saddle points look like, and how batch size affects the loss landscape.

---

## Objective

1. Visualize 2D loss landscapes and identify saddle points, valleys, basins
2. Animate SGD, Momentum, Adam, RMSprop trajectories on the same landscape
3. See how learning rate affects convergence
4. Visualize a real neural network's loss landscape using filter normalization

---

## Setup

```python
pip install numpy matplotlib scipy
```

---

## Part 1: Classic Test Landscapes

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# Classic optimization test functions
def rosenbrock(w):
    x, y = w
    return (1 - x)**2 + 100*(y - x**2)**2

def rosenbrock_grad(w):
    x, y = w
    return np.array([
        -2*(1-x) - 400*x*(y - x**2),
        200*(y - x**2)
    ])

def beale(w):
    x, y = w
    return (1.5 - x + x*y)**2 + (2.25 - x + x*y**2)**2 + (2.625 - x + x*y**3)**2

def beale_grad(w):
    x, y = w
    a = 1.5 - x + x*y
    b = 2.25 - x + x*y**2
    c = 2.625 - x + x*y**3
    dx = 2*a*(-1+y) + 2*b*(-1+y**2) + 2*c*(-1+y**3)
    dy = 2*a*x + 2*b*2*x*y + 2*c*3*x*y**2
    return np.array([dx, dy])

def saddle(w):
    x, y = w
    return x**2 - y**2    # pure saddle point at origin

def saddle_grad(w):
    x, y = w
    return np.array([2*x, -2*y])

def narrow_valley(w):
    x, y = w
    return 0.1*x**2 + 10*y**2    # extremely elongated ellipse (ill-conditioned)

def narrow_valley_grad(w):
    x, y = w
    return np.array([0.2*x, 20*y])

def plot_landscape(f, xlim=(-3, 3), ylim=(-3, 3), title='', resolution=200):
    x = np.linspace(*xlim, resolution)
    y = np.linspace(*ylim, resolution)
    X, Y = np.meshgrid(x, y)
    Z = np.array([[f([xi, yi]) for xi in x] for yi in y])
    return X, Y, Z

# Plot all four landscapes
fig, axes = plt.subplots(2, 2, figsize=(12, 10))
landscapes = [
    (rosenbrock, (-2, 2), (-1, 3), 'Rosenbrock (banana)'),
    (narrow_valley, (-3, 3), (-0.5, 0.5), 'Narrow Valley (ill-conditioned)'),
    (saddle, (-3, 3), (-3, 3), 'Saddle Point'),
    (beale, (-4.5, 4.5), (-4.5, 4.5), 'Beale Function'),
]

for ax, (f, xlim, ylim, title) in zip(axes.ravel(), landscapes):
    X, Y, Z = plot_landscape(f, xlim, ylim, title)
    Z_clipped = np.clip(Z, np.percentile(Z, 5), np.percentile(Z, 95))
    ct = ax.contourf(X, Y, Z_clipped, levels=30, cmap='viridis')
    ax.set_title(title)
    ax.set_xlabel('x')
    ax.set_ylabel('y')
    plt.colorbar(ct, ax=ax)

plt.tight_layout()
plt.show()
```

---

## Part 2: Implement All Optimizers

```python
def run_optimizer(grad_fn, w0, optimizer, n_steps=500, **kwargs):
    w = np.array(w0, dtype=float)
    trajectory = [w.copy()]
    state = {}
    
    for step in range(1, n_steps + 1):
        g = grad_fn(w)
        
        if optimizer == 'sgd':
            lr = kwargs.get('lr', 0.01)
            w -= lr * g
        
        elif optimizer == 'sgd_momentum':
            lr = kwargs.get('lr', 0.01)
            beta = kwargs.get('beta', 0.9)
            v = state.get('v', np.zeros_like(w))
            v = beta * v + g
            w -= lr * v
            state['v'] = v
        
        elif optimizer == 'rmsprop':
            lr = kwargs.get('lr', 0.01)
            beta = kwargs.get('beta', 0.9)
            eps = kwargs.get('eps', 1e-8)
            v = state.get('v', np.zeros_like(w))
            v = beta * v + (1-beta) * g**2
            w -= lr * g / (np.sqrt(v) + eps)
            state['v'] = v
        
        elif optimizer == 'adam':
            lr = kwargs.get('lr', 0.01)
            beta1 = kwargs.get('beta1', 0.9)
            beta2 = kwargs.get('beta2', 0.999)
            eps = kwargs.get('eps', 1e-8)
            m = state.get('m', np.zeros_like(w))
            v = state.get('v', np.zeros_like(w))
            m = beta1 * m + (1-beta1) * g
            v = beta2 * v + (1-beta2) * g**2
            m_hat = m / (1 - beta1**step)
            v_hat = v / (1 - beta2**step)
            w -= lr * m_hat / (np.sqrt(v_hat) + eps)
            state['m'], state['v'] = m, v
        
        elif optimizer == 'adagrad':
            lr = kwargs.get('lr', 0.1)
            eps = kwargs.get('eps', 1e-8)
            G = state.get('G', np.zeros_like(w))
            G += g**2
            w -= lr * g / (np.sqrt(G) + eps)
            state['G'] = G
        
        trajectory.append(w.copy())
    
    return np.array(trajectory)
```

---

## Part 3: Compare Optimizers on Narrow Valley

```python
# The narrow valley shows optimizer differences most clearly
w0 = np.array([-3.0, 0.3])
n_steps = 300

configs = [
    ('sgd',          {'lr': 0.01},  'SGD (lr=0.01)'),
    ('sgd_momentum', {'lr': 0.01, 'beta': 0.9}, 'SGD + Momentum'),
    ('rmsprop',      {'lr': 0.01},  'RMSprop'),
    ('adam',         {'lr': 0.1},   'Adam'),
]

X, Y, Z = plot_landscape(narrow_valley, (-3.5, 3.5), (-0.5, 0.5), resolution=300)

fig, axes = plt.subplots(2, 2, figsize=(14, 8))
colors = ['red', 'blue', 'green', 'orange']

for ax, (opt_name, opt_kwargs, label), color in zip(axes.ravel(), configs, colors):
    traj = run_optimizer(narrow_valley_grad, w0, opt_name, n_steps=n_steps, **opt_kwargs)
    
    Z_log = np.log(Z + 0.1)
    ax.contourf(X, Y, Z_log, levels=30, cmap='viridis', alpha=0.7)
    ax.plot(traj[:, 0], traj[:, 1], color=color, linewidth=1.5, alpha=0.8)
    ax.plot(*w0, 'k^', markersize=8, label='Start')
    ax.plot(0, 0, 'y*', markersize=10, label='Optimum')
    
    final_loss = narrow_valley(traj[-1])
    ax.set_title(f'{label}\nFinal loss: {final_loss:.4f}')
    ax.legend(fontsize=8)
    ax.set_xlim(-3.5, 3.5)
    ax.set_ylim(-0.5, 0.5)

plt.suptitle('Optimizer behavior on ill-conditioned problem', fontsize=13)
plt.tight_layout()
plt.show()

# Key observation:
# SGD oscillates wildly in the narrow dimension
# Momentum helps but still oscillates
# Adam/RMSprop normalize per-dimension → direct path to minimum
```

---

## Part 4: Learning Rate Effect

```python
lrs = [0.001, 0.01, 0.1, 0.5]
w0 = np.array([-2.0, 2.0])

fig, axes = plt.subplots(2, 2, figsize=(12, 10))
X_r, Y_r, Z_r = plot_landscape(rosenbrock, (-2, 2), (-0.5, 3), resolution=300)

for ax, lr in zip(axes.ravel(), lrs):
    traj = run_optimizer(rosenbrock_grad, w0, 'adam', n_steps=500, lr=lr)
    
    Z_log = np.log(Z_r + 1)
    ax.contourf(X_r, Y_r, Z_log, levels=30, cmap='plasma')
    ax.plot(traj[:, 0], traj[:, 1], 'w-', linewidth=1, alpha=0.7)
    ax.scatter([1], [1], c='yellow', s=100, zorder=5)
    
    final_loss = rosenbrock(traj[-1])
    ax.set_title(f'Adam lr={lr}: final loss={final_loss:.4f}')
    ax.set_xlim(-2, 2)
    ax.set_ylim(-0.5, 3)

plt.suptitle('Learning rate effect on Adam (Rosenbrock)')
plt.tight_layout()
plt.show()
```

---

## Part 5: Saddle Points — Why SGD Escapes Them

```python
# Saddle point at origin: f(x,y) = x² - y²
# Gradient: (2x, -2y) — points away from origin in x, toward it in y

w0_near_saddle = np.array([0.01, 0.01])  # very close to saddle

traj_gd = run_optimizer(saddle_grad, w0_near_saddle, 'sgd', n_steps=200, lr=0.1)
traj_adam = run_optimizer(saddle_grad, w0_near_saddle, 'adam', n_steps=200, lr=0.01)

X_s, Y_s, Z_s = plot_landscape(saddle, (-2, 2), (-2, 2))

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

for ax, traj, name in [(axes[0], traj_gd, 'SGD'), (axes[1], traj_adam, 'Adam')]:
    ax.contourf(X_s, Y_s, Z_s, levels=20, cmap='RdBu', alpha=0.8)
    ax.plot(traj[:, 0], traj[:, 1], 'k-o', markersize=3, linewidth=1)
    ax.plot(*w0_near_saddle, 'g^', markersize=10, label='Start (near saddle)')
    ax.plot(0, 0, 'rx', markersize=10, label='Saddle point')
    ax.set_title(f'{name}: saddle point escape')
    ax.legend()

plt.suptitle('f(x,y) = x² - y²: Saddle point dynamics')
plt.tight_layout()
plt.show()

# Key insight: gradient near saddle is NOT zero (it's zero only exactly at saddle)
# Real-world saddle points are often escaped by gradient noise (SGD) or momentum (Adam)
```

---

## Part 6: Loss vs Batch Size

```python
# Demonstrate: smaller batches = noisier gradient = different optimization properties
from sklearn.datasets import make_moons
from sklearn.preprocessing import StandardScaler

X_data, y_data = make_moons(n_samples=1000, noise=0.2, random_state=42)
X_data = StandardScaler().fit_transform(X_data)

def compute_loss_landscape_2d(X_data, y_data, w1_range, w2_range):
    """Plot loss as function of two weights in a simple logistic regression"""
    w1_vals = np.linspace(*w1_range, 50)
    w2_vals = np.linspace(*w2_range, 50)
    Z = np.zeros((50, 50))
    for i, w1 in enumerate(w1_vals):
        for j, w2 in enumerate(w2_vals):
            z = X_data[:, 0]*w1 + X_data[:, 1]*w2
            p = 1 / (1 + np.exp(-z))
            p = np.clip(p, 1e-7, 1-1e-7)
            loss = -np.mean(y_data*np.log(p) + (1-y_data)*np.log(1-p))
            Z[j, i] = loss
    return np.linspace(*w1_range, 50), np.linspace(*w2_range, 50), Z

# Compare full batch vs mini-batch loss landscape
w1r, w2r = (-3, 3), (-3, 3)
W1, W2, Z_full = compute_loss_landscape_2d(X_data, y_data, w1r, w2r)

# Mini-batch (random subset) has a noisier landscape
idx = np.random.choice(len(X_data), 32, replace=False)
W1_m, W2_m, Z_mini = compute_loss_landscape_2d(X_data[idx], y_data[idx], w1r, w2r)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))
for ax, Z, title in [(axes[0], Z_full, 'Full batch (n=1000, smooth)'),
                      (axes[1], Z_mini, 'Mini-batch (n=32, noisy)')]:
    ct = ax.contourf(W1, W2, Z, levels=20, cmap='viridis')
    plt.colorbar(ct, ax=ax)
    ax.set_title(title)
    ax.set_xlabel('w₁')
    ax.set_ylabel('w₂')

plt.suptitle('Loss landscape: full batch vs mini-batch')
plt.tight_layout()
plt.show()
# The noisy landscape can escape local minima that the full-batch landscape gets stuck in
```

---

## What You Should Notice

1. **SGD on a narrow valley oscillates wildly** — it overshoots the steep dimension. Adam normalizes per-dimension and goes straight.
2. **Saddle points are not traps for gradient descent** — the gradient points away from saddle points in at least one direction.
3. **Higher learning rate → larger steps, can overshoot** the minimum. Too low → very slow.
4. **Mini-batch loss landscapes are noisy** — this noise helps escape bad local minima.
5. **Adam is not always better than SGD** — on easy, well-conditioned problems, SGD with momentum converges to flatter (better generalizing) minima.

→ Next: [[LAB_04_SVM_AND_KERNELS]] — support vectors and the kernel trick
