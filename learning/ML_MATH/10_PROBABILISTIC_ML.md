# 10 — Probabilistic ML: Distributions, Uncertainty, and Generative Models

Parent: [[00_CURRICULUM]] | Prev: [[09_TRANSFORMERS_AND_ATTENTION]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Ordinary ML gives you **one answer**: "this cell is a T-cell." Probabilistic ML gives you an answer **plus how sure it is**: "80% T-cell, 15% NK-cell, 5% no idea." That honesty is priceless in biology, where a wrong-but-confident call can send a wet-lab down a month-long dead end. This module also teaches machines to **imagine new data**: a model that has learned what real single-cell profiles look like can *fill in* the thousands of genes that scRNA-seq accidentally reads as zero (dropout), or generate a plausible cell you never sequenced. Keeping a whole distribution instead of a single number is the entire idea.

### 2. The biology picture (no math symbols yet)

You measure a gene variant and ask: **is it pathogenic?** A normal classifier blurts "yes." A probabilistic model instead says: "I *started* believing there's a 10% chance it's pathogenic (that's the base rate — the **prior**). Then a functional assay flagged it as damaging. Damaging flags are common in truly pathogenic variants and rarer in benign ones, so I now believe **33%** (the updated belief — the **posterior**)." Belief went **up** because evidence arrived. That is the heartbeat of this whole module: **prior belief + evidence → updated belief.**

Two more plain-English ideas:

- **Discriminative vs generative.** A *discriminative* model only learns to draw the boundary between cell types. A *generative* model learns what the cells themselves *look like* — so completely that it can **sample brand-new fake cells** that pass for real. Generative = "I understand the data well enough to recreate it."
- **Latent variables.** A cell's 20,000 gene readings are messy, but they're really driven by a few **hidden factors** — cell type, cell-cycle phase, stress level. Those hidden knobs are **latent variables**: never measured directly, but inferred. A "latent space of cell states" is just a small map where each point is one setting of those hidden knobs.

> [!tip] The one idea
> Don't collapse to a single answer. **Carry the whole distribution** — the spread *is* the uncertainty, and uncertainty is information you can act on.

### 3. Build it from zero

**A distribution instead of a point.** Write $P(\text{pathogenic}) = 0.1$. This is not "the answer is 0.1"; it means "over all my belief, 10% of it sits on *pathogenic* and 90% on *benign*." A distribution is just how your belief is *spread* across the possibilities. The symbol $P(A)$ reads "the probability of $A$," a number between 0 and 1.

**Conditional probability = belief after you know something.** $P(A \mid B)$ reads "probability of $A$ *given* $B$" — your belief in $A$ once you know $B$ is true. Example: $P(\text{pathogenic} \mid \text{assay flagged it})$.

**Bayes' theorem = the belief-update rule** (the same one from [[03_PROBABILITY_AND_STATISTICS]]):
$$P(H \mid E) = \frac{P(E \mid H)\, P(H)}{P(E)}$$
Read it as words:
$$\text{posterior} = \frac{\text{likelihood} \times \text{prior}}{\text{evidence}}$$

- $P(H)$ = **prior** — belief in hypothesis $H$ *before* evidence.
- $P(E \mid H)$ = **likelihood** — how well $H$ explains the evidence $E$.
- $P(H \mid E)$ = **posterior** — updated belief *after* seeing $E$.
- $P(E)$ = **evidence** — a normalizer that makes everything sum to 1.

**Discriminative vs generative, in symbols.**
- Discriminative learns $P(y \mid x)$: given a data point $x$ (a cell profile), predict the label $y$ (the cell type).
- Generative learns $P(x)$: how *plausible* is the data point $x$ itself? A low $P(x)$ means "this cell looks unlike anything I trained on" → anomaly detection. And if you can score $P(x)$, you can usually **sample** from it: draw new cells that look real.

**Latent variables and the VAE, from zero.** Let $z$ be a short **latent** vector — the few hidden knobs (say 10 numbers) that summarize a cell. A **Variational Autoencoder (VAE)** is two neural networks:

1. **Encoder** $q_\phi(z \mid x)$: reads a real cell $x$ and outputs *not a single point* but a little Gaussian in latent space — a mean $\mu$ and a spread $\sigma$. "This cell sits around here, give or take this much." (There is the uncertainty again.)
2. **Sample** a point $z$ from that little Gaussian.
3. **Decoder** $p_\theta(x \mid z)$: reads $z$ and reconstructs a full cell profile $\hat{x}$.

Train it so the reconstruction $\hat{x}$ matches the input $x$ **and** the encoder's little Gaussians all pile up near a standard $N(0, I)$ (that tidiness is the **KL term**). The payoff: the latent space becomes a **smooth map of cell states** — nearby points are similar cells, and you can sample a fresh $z$ to *generate* a new cell or *impute* the genes dropout zeroed out.

**One technical knot — the reparameterization trick.** "Sample $z$" is random, and you can't push gradients back through a dice roll. The fix is to write the randomness on the *outside*:
$$z = \mu + \sigma \odot \varepsilon, \qquad \varepsilon \sim N(0, I)$$
Here $\odot$ means element-wise multiply, and $\varepsilon$ is fresh noise drawn independently. Now $z$ is a plain function of $\mu$ and $\sigma$ (which the network controls) plus outside noise — so gradient descent can flow through $\mu$ and $\sigma$ normally.

### 4. See it — Mermaid diagrams

**The belief update (prior → posterior):**

```mermaid
flowchart LR
    Pr["Prior<br/>belief before evidence<br/>P of pathogenic = 0.10"] --> U{{"Bayes update<br/>multiply by likelihood"}}
    E["Evidence<br/>assay flags variant"] --> U
    U --> Po["Posterior<br/>belief after evidence<br/>P = 0.33"]
```

**Discriminative vs generative:**

```mermaid
flowchart TD
    X["A cell profile x"] --> D["Discriminative model<br/>learns P of y given x"]
    X --> G["Generative model<br/>learns P of x"]
    D --> DO["Predict the label<br/>e.g. T-cell"]
    G --> GO["Score how real x is<br/>AND sample new cells"]
```

**The VAE loop (encode to a distribution, sample, decode):**

```mermaid
flowchart LR
    x["Real cell x<br/>20000 genes"] --> ENC["Encoder q<br/>outputs mean and spread"]
    ENC --> Z["Little Gaussian<br/>in latent space"]
    Z --> S["Sample a point z<br/>z = mu + sigma times noise"]
    S --> DEC["Decoder p<br/>rebuilds the cell"]
    DEC --> xhat["Reconstruction x-hat<br/>match to x"]
```

### 5. Worked by hand (tiny numbers)

**Is this variant pathogenic?** Set up the belief update.

- Prior: $P(\text{path}) = 0.1$, so $P(\text{benign}) = 0.9$.
- Likelihoods (how often the assay flags each kind): $P(\text{flag} \mid \text{path}) = 0.9$, $P(\text{flag} \mid \text{benign}) = 0.2$.

The evidence (total chance of a flag) is the two paths that lead to a flag, added up:
$$P(\text{flag}) = \underbrace{0.9 \times 0.1}_{\text{path}} + \underbrace{0.2 \times 0.9}_{\text{benign}} = 0.09 + 0.18 = 0.27$$

Now Bayes:
$$P(\text{path} \mid \text{flag}) = \frac{P(\text{flag} \mid \text{path})\,P(\text{path})}{P(\text{flag})} = \frac{0.09}{0.27} = 0.33$$

Belief climbed from **0.10 → 0.33**. Notice it did *not* jump to certainty — one noisy assay is not proof. Keeping the full number (0.33, not just "pathogenic") is exactly the uncertainty a wet-lab needs to decide whether to run a confirmatory test.

### 6. Run it in Python

```python
import numpy as np

# --- Bayes belief update (the worked example) ---
prior_path   = 0.10
p_flag_path  = 0.90     # sensitivity
p_flag_benign= 0.20     # false-positive rate

evidence  = p_flag_path * prior_path + p_flag_benign * (1 - prior_path)
posterior = p_flag_path * prior_path / evidence
print("prior:", prior_path, "-> posterior:", round(posterior, 3))   # 0.1 -> 0.333

# --- Keep a distribution, not a point: the reparameterization trick ---
# Encoder "says" this cell lives at mu with spread sigma in a 2D latent space.
mu    = np.array([1.0, -2.0])
sigma = np.array([0.5,  0.5])

rng = np.random.default_rng(0)
# Draw 5 plausible latent codes for the SAME cell -> that spread IS the uncertainty
for _ in range(5):
    eps = rng.standard_normal(2)      # outside noise ~ N(0, I)
    z   = mu + sigma * eps            # z = mu + sigma (*) eps
    print("sampled latent z:", z.round(2))
# Every z differs slightly: the model is honest that it isn't 100% sure where the cell sits.
```

Run it. The posterior prints `0.333`, and each sampled `z` wobbles around `[1, -2]` — the wobble is the encoder admitting uncertainty about the cell's hidden state.

### 7. 🔗 How this connects

- **← Prerequisite:** [[03_PROBABILITY_AND_STATISTICS]] — priors, likelihoods, and Bayes' theorem are the entire engine here; this module just runs that engine in high dimensions.
- **→ Used next in:** [[13_PRODUCTION_ML]] — calibrated uncertainty and generative/imputation models are what you actually ship and monitor in production.
- **⭐ Master patterns:** this note lives on pattern **(3) probability & optimization are duals** (training a VAE = *maximizing* a probability lower bound by gradient descent) and pattern **(7) uncertainty is information** (the whole point is keeping the spread) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_07_VAE]] — build a VAE, watch a smooth latent space of data emerge, and sample new points.

### 8. ✅ Check yourself

> [!question] Q1
> Your prior that a variant is pathogenic is $0.10$. After a flag it becomes $0.33$. In one sentence, what are the words "prior" and "posterior" pointing at?
> > [!success]- Answer
> > **Prior** = belief *before* the evidence ($0.10$). **Posterior** = updated belief *after* folding in the evidence ($0.33$).

> [!question] Q2
> Which model learns $P(y \mid x)$ and which learns $P(x)$ — and which one can generate brand-new fake cells?
> > [!success]- Answer
> > $P(y \mid x)$ is the **discriminative** model (predict a label). $P(x)$ is the **generative** model (score/plausibility of the data itself) — and only the generative one can **sample new data**.

> [!question] Q3
> Redo the worked example but with prior $P(\text{path}) = 0.5$ (same likelihoods $0.9$ and $0.2$). What is the posterior?
> > [!success]- Answer
> > Evidence $= 0.9(0.5) + 0.2(0.5) = 0.45 + 0.10 = 0.55$. Posterior $= 0.45 / 0.55 \approx 0.82$. Same evidence, but a stronger prior lands you far more confident.

> [!question] Q4
> In a VAE, why does the encoder output a **mean and a spread** ($\mu, \sigma$) instead of a single point $z$?
> > [!success]- Answer
> > To carry **uncertainty** about where the cell sits in latent space, and to make the latent space **smooth/continuous** so you can interpolate and sample new valid data — a single point would give neither.

> [!question] Q5
> What problem does the reparameterization trick $z = \mu + \sigma \odot \varepsilon$ solve?
> > [!success]- Answer
> > You can't backpropagate through a random draw. Writing the randomness as outside noise $\varepsilon$ makes $z$ a *deterministic* function of $\mu, \sigma$, so gradients flow into the network.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $P(y \mid x)$ | discriminative model — given input $x$, predict label $y$ |
| $P(x)$ | generative model — how plausible is data point $x$ (and can we sample it) |
| $P(\theta \mid \text{data})$ | posterior belief over the model's parameters after seeing data |
| $z$ | latent variable — a hidden factor (e.g. cell state) |
| $q_\phi(z \mid x)$ | encoder — the little Gaussian the encoder outputs for input $x$ |
| $p_\theta(x \mid z)$ | decoder — rebuilds a data point from a latent code |
| $\text{KL}(q \,\|\, p)$ | a distance between two distributions (how far $q$ is from prior $p$) |
| ELBO | the trainable lower bound on $\log P(x)$ that we maximize |
| $z = \mu + \sigma \odot \varepsilon$ | reparameterization trick — sample without blocking backprop |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (GMMs, VAEs, GANs, diffusion, Gaussian processes). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Discriminative models (classifiers, regressors) learn P(y|x). Generative models learn P(x). Bayesian methods maintain P(θ|data). The thread connecting all of these is probability theory applied to learning — the same Bayes' theorem from [[03_PROBABILITY_AND_STATISTICS]], just in higher dimensions.

---

## Theory

### Discriminative vs Generative Models

```
Discriminative: learn P(y | x)
  → Given input x, what is the output y?
  → Examples: logistic regression, neural classifiers, transformers

Generative: learn P(x) or P(x, y)
  → What does data look like? Can sample new examples
  → Examples: GMMs, VAEs, GANs, diffusion models, GPT (which is P(text))

Generative advantage:
  - Sample new data (data augmentation, synthesis)
  - Understand data structure
  - Anomaly detection: low P(x) → unusual example
  - Conditional generation: P(x | y) = P(y|x)P(x) / P(y) (Bayes)
```

---

### Gaussian Mixture Models (GMMs)

**The simplest generative model for continuous data:**

```
Data is generated by:
1. Choose cluster k with probability πₖ  (mixing coefficient)
2. Sample x from N(μₖ, Σₖ)              (Gaussian component)

P(x) = Σₖ πₖ N(x; μₖ, Σₖ)
```

**Training by Expectation-Maximization (EM):**
```
E-step: compute "soft assignments" rₙₖ = P(cluster k | xₙ)
        rₙₖ ∝ πₖ N(xₙ; μₖ, Σₖ)

M-step: update parameters using soft assignments
        μₖ = (Σₙ rₙₖ xₙ) / (Σₙ rₙₖ)      (weighted mean)
        Σₖ = weighted covariance
        πₖ = (Σₙ rₙₖ) / N

Repeat until convergence

EM = coordinate ascent on the log-likelihood
Each step is guaranteed to not decrease the likelihood
```

---

### Variational Autoencoders (VAEs)

**The problem**: we want to learn P(x) using a neural network, but the integral ∫ P(x|z)P(z)dz is intractable.

**The key insight**: instead of computing P(z|x) directly (intractable), approximate it with a learned Gaussian qφ(z|x).

```
Generative model:
  z ~ N(0, I)                    (prior on latent code)
  x ~ pθ(x | z)                  (decoder: z → x)

Encoder (inference): qφ(z | x) ≈ N(μφ(x), σφ(x)²)
  μφ, σφ are outputs of an encoder neural network

ELBO (Evidence Lower BOund):
  log P(x) ≥ E_q[log pθ(x|z)] - KL(qφ(z|x) || p(z))
                ─────────────────   ──────────────────
                 reconstruction       regularization
                    loss              (push posterior toward prior)

Minimize: -ELBO = reconstruction loss + KL divergence
```

**The Reparameterization Trick:**
```
Problem: can't backprop through random sampling z ~ q(z|x)
Solution: z = μφ(x) + σφ(x) ⊙ ε,    ε ~ N(0, I)

Now z is a DETERMINISTIC function of μ, σ, ε
ε is just noise injected from outside → backprop flows through μ and σ
```

**What VAEs learn:**
- Encoder compresses x into latent z (with uncertainty)
- Decoder reconstructs x from z
- KL term forces latent space to be smooth and continuous
- Smooth latent space: interpolate between two z's → smooth interpolation in data space

---

### Generative Adversarial Networks (GANs)

**Completely different approach**: train a generator G to produce data that fools a discriminator D.

```
Generator G: z → x̂    (maps noise to fake data)
Discriminator D: x → [0,1]  (real vs. fake)

Game:
  D maximizes: E[log D(x)] + E[log(1 - D(G(z)))]    (distinguish real from fake)
  G minimizes: E[log(1 - D(G(z)))]                   (fool discriminator)

At Nash equilibrium: G produces samples indistinguishable from real data
```

**Problems with GANs:**
- Mode collapse: G learns to produce only a few realistic samples
- Training instability: the balance between G and D is delicate
- No likelihood: can't measure how probable a new sample is

**Modern GANs**: StyleGAN2, BigGAN — produce photorealistic images but mostly replaced by diffusion models.

---

### Diffusion Models: Learning to Denoise

**Idea**: learn to reverse a gradual noising process.

```
Forward (noising) process (fixed, no learning):
  q(xₜ | xₜ₋₁) = N(xₜ; √(1-βₜ) xₜ₋₁, βₜI)
  
  x₀ (clean) → x₁ (slight noise) → x₂ → ... → xT ≈ N(0, I)

Reverse (denoising) process (learned):
  pθ(xₜ₋₁ | xₜ) = N(xₜ₋₁; μθ(xₜ, t), Σθ)
  
  Learn a neural network εθ to predict the noise at each step

Training objective (simplified):
  L = E[||ε - εθ(xₜ, t)||²]
  
  → Train neural network to predict the noise added at each step
  → This is just MSE loss! (simplest objective)
```

**Sampling** (inference):
```
1. Sample xT ~ N(0, I)
2. For t = T, T-1, ..., 1:
   - Predict noise: ε̂ = εθ(xₜ, t)
   - Compute xₜ₋₁ = (1/√αₜ)(xₜ - (1-αₜ)/√(1-ᾱₜ) · ε̂) + σₜz
3. Return x₀

T = 1000 steps (DDPM), or 20-50 (DDIM, fast sampler)
```

**Why diffusion works so well:**
1. Simple MSE objective → stable training (vs GAN adversarial game)
2. Iterative refinement → high detail at each step
3. Easy conditioning: just add text embedding to noise predictor

**Stable Diffusion / DALL-E 3 / Sora** all use diffusion models (in latent space for efficiency).

---

### Gaussian Processes: Distributions Over Functions

A Gaussian Process defines a **prior over functions** — not just parameters.

```
f ~ GP(m, k)

m(x) = mean function    (usually 0)
k(x, x') = kernel (covariance function)

For any finite set of inputs {x₁, ..., xₙ}:
  f(x₁), ..., f(xₙ) ~ N(m(X), K)
  
  K_{ij} = k(xᵢ, xⱼ)   (Gram matrix)
```

**Prediction (posterior):**
```
Observed: y = f(X) + ε,  ε ~ N(0, σ²I)

Posterior f* | X, y, X*:
  μ* = k(X*, X) [K + σ²I]⁻¹ y           (predicted mean)
  Σ* = k(X*, X*) - k(X*, X)[K + σ²I]⁻¹k(X, X*)  (uncertainty)
```

GPs give calibrated uncertainty estimates — the model knows where it doesn't know. But they scale as O(n³) in training data → impractical for large datasets.

---

## Key Concepts Reference

| Model | What it learns | Strength | Weakness |
|-------|----------------|----------|----------|
| GMM | P(x) as mixture | Interpretable | Limited capacity |
| VAE | P(x) via latent space | Smooth latent, likelihood | Blurry samples |
| GAN | G to fool D | Sharp samples | Unstable, no likelihood |
| Diffusion | Reverse noising | State-of-the-art quality | Slow sampling |
| GP | P(function) | Uncertainty, data-efficient | O(n³), limited scalability |

---

## Lab Exercises

**Exercise 1**: Train a GMM with EM on 2D data.
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import multivariate_normal

def em_gmm(X, K=3, n_iter=100):
    n, d = X.shape
    
    # Initialize
    pi = np.ones(K) / K
    mu = X[np.random.choice(n, K, replace=False)]
    sigma = [np.eye(d)] * K
    
    for _ in range(n_iter):
        # E-step: compute responsibilities
        r = np.zeros((n, K))
        for k in range(K):
            r[:, k] = pi[k] * multivariate_normal.pdf(X, mu[k], sigma[k])
        r /= r.sum(axis=1, keepdims=True)
        
        # M-step: update parameters
        Nk = r.sum(axis=0)
        pi = Nk / n
        mu = (r.T @ X) / Nk[:, None]
        sigma = []
        for k in range(K):
            diff = X - mu[k]
            sigma.append((r[:, k:k+1] * diff).T @ diff / Nk[k])
    
    return pi, mu, sigma

# Test
from sklearn.datasets import make_blobs
X, _ = make_blobs(n_samples=300, centers=3, cluster_std=0.5, random_state=42)
pi, mu, sigma = em_gmm(X)
print(f"Learned means:\n{mu.round(2)}")
```

**Exercise 2**: Implement VAE reparameterization trick.
```python
import torch, torch.nn as nn, torch.nn.functional as F

class VAE(nn.Module):
    def __init__(self, input_dim=784, hidden_dim=256, latent_dim=16):
        super().__init__()
        self.enc = nn.Sequential(nn.Linear(input_dim, hidden_dim), nn.ReLU())
        self.mu = nn.Linear(hidden_dim, latent_dim)
        self.logvar = nn.Linear(hidden_dim, latent_dim)
        self.dec = nn.Sequential(
            nn.Linear(latent_dim, hidden_dim), nn.ReLU(),
            nn.Linear(hidden_dim, input_dim), nn.Sigmoid()
        )
    
    def encode(self, x):
        h = self.enc(x)
        return self.mu(h), self.logvar(h)
    
    def reparameterize(self, mu, logvar):
        eps = torch.randn_like(mu)
        return mu + torch.exp(0.5 * logvar) * eps  # reparameterization trick
    
    def forward(self, x):
        mu, logvar = self.encode(x)
        z = self.reparameterize(mu, logvar)
        recon = self.dec(z)
        
        # ELBO loss
        recon_loss = F.binary_cross_entropy(recon, x, reduction='sum')
        kl_loss = -0.5 * (1 + logvar - mu**2 - logvar.exp()).sum()
        return recon, recon_loss + kl_loss

vae = VAE()
x = torch.rand(32, 784)
recon, loss = vae(x)
print(f"Loss: {loss.item():.2f}")
```

---

## Gotchas / Traps

- **VAE posterior collapse**: KL term → 0, encoder outputs prior, decoder ignores z. Fix: KL annealing (start with β=0, increase to 1).
- **GAN mode collapse**: generator finds a few convincing samples and stops exploring. Fix: Wasserstein GAN, spectral normalization.
- **Diffusion model conditioning**: classifier-free guidance (CFG) is standard — train with and without conditioning, interpolate at inference. CFG scale controls how strongly the model follows the condition.
- **GP scaling**: exact GPs are O(n³). For n > 10,000, use sparse GPs (inducing points) or deep kernel learning.

## Resources

- Murphy "Probabilistic Machine Learning" Vol 2 — Chapters 20-26
- [Lilian Weng — What are Diffusion Models?](https://lilianweng.github.io/posts/2021-07-11-diffusion-models/)
- [Tutorial on VAEs (Kingma & Welling)](https://arxiv.org/abs/1906.02691)
- [DDPM Paper (Ho et al., 2020)](https://arxiv.org/abs/2006.11239)

## Next

→ [[11_REINFORCEMENT_LEARNING]] — learning from reward signals, not labeled data
