# 03 — Probability and Statistics: Quantifying Uncertainty

Parent: [[00_CURRICULUM]] | Prev: [[02_CALCULUS_AND_AUTODIFF]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

In biology, you almost never *know* the answer — you **estimate** it from noisy data. Is this base a real mutation or a sequencing error? Is this cell type A or type B given its marker genes? What fraction of the population carries this allele? Probability is the language for saying *how sure you are*, and statistics is the machinery for **going from data to a number plus its uncertainty**. Every ML loss function you'll ever use is secretly a probability statement — so this module is the hidden engine behind all the later ones.

### 2. The biology picture (no math symbols yet)

You sequence one position in a genome and 20 reads pile up there. Most say `A` (the reference), but 6 say `G`. Two questions immediately appear:

1. **Estimation:** "About what fraction of molecules carry `G`?" Your gut says ≈ 6/20 = 30%. That gut move has a name: **maximum likelihood** — pick the fraction that makes what you saw *most expected*.
2. **Belief updating:** "Is this site *really* a variant, or is `G` just sequencing error?" You start with a hunch (variants are rare), then the reads *nudge* that hunch up or down. That nudge has a name: **Bayes' theorem**.

Two more everyday ideas hide in here:

- A quantity that comes out different each time you measure (the number of `G` reads, a gene's expression across cells) is a **random variable**.
- The *shape* of how those values spread out — a big hump in the middle, thinning at the edges — is a **distribution**. The most famous hump is the **bell curve** (the Gaussian).

> [!tip] The one idea
> Probability turns **"I'm not sure"** into a number you can compute with. **Statistics** runs that number backwards: from the data you saw, to the belief you should now hold.

### 3. Build it from zero

**Probability** is a number between 0 and 1 saying how likely an outcome is. Two honest readings, both useful:
- *long-run frequency* — flip a fair coin forever, heads comes up half the time, so $P(\text{heads}) = 0.5$;
- *degree of belief* — "I'm 90% sure this site is a variant" is $P(\text{variant}) = 0.9$.

We write $P(A)$ = "probability of event $A$". A **conditional probability** $P(A \mid B)$ reads "probability of $A$ *given that* $B$ is true" — the vertical bar $\mid$ means "given". Example: $P(\text{read shows } G \mid \text{site is a real variant})$.

**A random variable** is a symbol, say $X$, standing for an outcome that isn't fixed yet — the base at a site, or a gene's expression in a random cell.

**A distribution** lists the probability of every value $X$ can take. The star of the show is the **Gaussian** (normal / bell curve), written $\mathcal{N}(\mu, \sigma^2)$, with formula:
$$p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\, \exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$
Every symbol: $x$ is a value; $\mu$ (mu) is the **mean** — the center of the hump; $\sigma^2$ (sigma-squared) is the **variance** — how wide the hump is; $\sigma$ is the **standard deviation** (the spread in the original units); $\exp$ is $e^{(\cdots)}$; the fraction out front just makes the total area equal 1. You don't memorize this — you read it as *"values near the center $\mu$ are common; values far away get exponentially rare"*.

**Expectation** $\mathbb{E}[X]$ is the long-run average value — the balance point of the distribution. For a discrete variable:
$$\mathbb{E}[X] = \sum_x x\, P(x)$$
that is, "each value times how probable it is, summed up". For a Gaussian, $\mathbb{E}[X] = \mu$.

**Variance** measures spread — the average squared distance from the mean:
$$\mathrm{Var}(X) = \mathbb{E}\big[(X - \mu)^2\big] = \sigma^2$$

**Likelihood** flips probability around. Probability asks "given a model, how likely is this data?" Likelihood fixes the *data* you saw and asks "how well does each candidate model explain it?" Write the model's unknown setting as $\theta$ (theta) — e.g. the true allele frequency. The likelihood of $n$ independent observations $D = \{x_1, \dots, x_n\}$ is:
$$\mathcal{L}(\theta) = P(D \mid \theta) = \prod_{i=1}^{n} P(x_i \mid \theta)$$
The symbol $\prod$ means "multiply all these together" (independent events → multiply their probabilities).

**Maximum Likelihood Estimation (MLE)** picks the $\theta$ that makes your data most probable:
$$\hat{\theta} = \arg\max_{\theta}\; P(D \mid \theta)$$
$\arg\max$ means "the value of $\theta$ at which this is largest" (not the largest value itself), and the hat $\hat{\theta}$ means "our estimate". In practice we maximize $\log \mathcal{L}$ (the **log-likelihood**) — turning the scary product $\prod$ into a friendly sum $\sum$, with the same peak.

**Bayes' theorem** updates a belief with evidence. Before seeing data you hold a **prior** $P(\theta)$. After seeing data $D$ you want the **posterior** $P(\theta \mid D)$:
$$P(\theta \mid D) = \frac{P(D \mid \theta)\, P(\theta)}{P(D)} \;\propto\; P(D \mid \theta)\, P(\theta)$$
Reading it left to right: **posterior ∝ likelihood × prior**. The symbol $\propto$ means "proportional to" — we can ignore the bottom $P(D)$ (a constant that just rescales everything to sum to 1). This single equation *is* how you go from "variants are rare" to "given these reads, this one is probably real".

### 4. See it — Mermaid diagrams

**How the pieces fit together:**

```mermaid
flowchart LR
    RV["Random variable X<br/>the base call at a site"] --> D["Distribution<br/>P of each outcome"]
    D --> L["Likelihood<br/>P of data given theta"]
    L --> MLE["MLE<br/>pick theta that maximizes it"]
    L --> BAYES["Bayes<br/>blend it with a prior belief"]
```

**Bayes as belief updating (the core loop of science):**

```mermaid
flowchart LR
    Prior["Prior belief<br/>P of theta"] --> Combine{{"Bayes rule"}}
    Data["Evidence: the reads D"] --> Combine
    Combine --> Post["Posterior belief<br/>P of theta given D"]
    Post --> Next["Becomes the prior<br/>for the next observation"]
```

**Variant calling as a Bayes question:**

```mermaid
flowchart TD
    A["A read shows the ALT base"] --> B{"Real mutation or error?"}
    B --> C["Prior: variants are rare"]
    B --> E["Likelihood: errors happen too"]
    C --> F["Posterior: P of true variant given the read"]
    E --> F
    F --> G["More reads agreeing<br/>push the posterior toward 1"]
```

### 5. Worked by hand (tiny numbers)

**Part A — MLE of an allele frequency.** At one site, $n = 20$ reads; $k = 6$ show the ALT allele. Model each read as ALT with unknown probability $p$. The likelihood is:
$$\mathcal{L}(p) = p^{k}(1-p)^{n-k}$$
Take the log, then the derivative, and set it to zero (the peak is flat):
$$\log \mathcal{L} = k\log p + (n-k)\log(1-p), \qquad \frac{d}{dp}\log\mathcal{L} = \frac{k}{p} - \frac{n-k}{1-p} = 0$$
Solving gives the intuitive answer:
$$\hat{p} = \frac{k}{n} = \frac{6}{20} = 0.30$$
Your gut was right — and now you know *why* 30% is the maximum-likelihood estimate.

**Part B — Bayes for variant calling.** One read shows the ALT base. Should you believe it's a real variant? Plug in realistic numbers:
- Prior (variants are rare): $P(\text{var}) = 0.01$.
- If it's a real variant, the read shows ALT with $P(\text{ALT} \mid \text{var}) = 0.99$.
- If it's *not* a variant, the read still shows ALT by sequencing error with $P(\text{ALT} \mid \text{ref}) = 0.01$.

First the **evidence** — the total chance of seeing an ALT read at all:
$$P(\text{ALT}) = (0.99)(0.01) + (0.01)(0.99) = 0.0099 + 0.0099 = 0.0198$$
Now Bayes:
$$P(\text{var} \mid \text{ALT}) = \frac{P(\text{ALT} \mid \text{var})\,P(\text{var})}{P(\text{ALT})} = \frac{0.0099}{0.0198} = 0.5$$
Striking: even after *seeing* the ALT base, it's only **50%** likely to be a real variant — because variants are rare and errors are common. This is exactly why callers demand *multiple* agreeing reads: each independent ALT read multiplies into the likelihood and drives the posterior toward 1.

### 6. Run it in Python

```python
import numpy as np
rng = np.random.default_rng(0)

# --- 1. MLE: estimate an allele frequency from reads ---
# 20 reads at one site; each is ALT (1) or REF (0). True alt frequency = 0.3
reads = rng.binomial(1, 0.3, size=20)
k, n = reads.sum(), len(reads)
p_mle = k / n                       # MLE for Bernoulli/binomial is just k/n
print("ALT reads:", k, "of", n, "-> MLE allele freq:", round(p_mle, 3))

# --- 2. Bayes: is one observed ALT read a real variant? ---
p_var          = 0.01              # prior: variants are rare (1%)
p_alt_if_var   = 0.99              # sensitivity
p_alt_if_ref   = 0.01              # sequencing error rate
p_alt = p_alt_if_var * p_var + p_alt_if_ref * (1 - p_var)   # evidence
posterior = p_alt_if_var * p_var / p_alt
print("P(true variant | one ALT read):", round(posterior, 3))   # ~0.5

# --- 3. Gaussian: fit a bell curve to replicate measurements ---
x = np.array([9.8, 10.2, 10.1, 9.9, 10.0])   # replicate expression readings
mu, sigma = x.mean(), x.std(ddof=1)           # estimated mean and spread
def gaussian(v, mu, sigma):
    return np.exp(-((v - mu)**2) / (2*sigma**2)) / np.sqrt(2*np.pi*sigma**2)
print("Fitted mean mu:", round(mu, 3), "| density at 10.0:", round(gaussian(10.0, mu, sigma), 3))
```

Run it. The MLE frequency lands near 0.3, the Bayes posterior comes out ≈ 0.5, and you've fit a Gaussian to real replicate data — the three moves this whole module is built on.

### 7. 🔗 How this connects

- **← Prerequisite:** [[01_LINEAR_ALGEBRA]] (data lives as vectors; expectations and variances are sums and dot products in disguise). Skim [[02_CALCULUS_AND_AUTODIFF]] too — maximizing a likelihood means setting a derivative to zero.
- **→ Used next in:** [[05_STATISTICAL_LEARNING_THEORY]] (generalization is a probability statement about unseen data), [[10_PROBABILISTIC_ML]] (Bayes, priors, and posteriors become full models), [[11_REINFORCEMENT_LEARNING]] (rewards and policies are expectations over uncertain futures).
- **⭐ Master patterns:** this note is where **Pattern 3 — "probability and optimization are duals"** is born (MLE = minimizing a loss), and where **Pattern 7 — "uncertainty is information"** lives (entropy, variance, and confidence are all the same idea) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** this module has no dedicated lab — cement it by working through the probabilistic models in [[10_PROBABILISTIC_ML]] and building the Gaussian latent-variable model in [[LABS/LAB_07_VAE]].

### 8. ✅ Check yourself

> [!question] Q1
> You flip a fair coin. What is $P(\text{heads})$, and which reading of probability (frequency or belief) does a *fair* coin appeal to?
> > [!success]- Answer
> > $P(\text{heads}) = 0.5$. "Fair" is a *long-run frequency* claim: over many flips, half land heads.

> [!question] Q2
> At a site you see $k = 3$ ALT reads out of $n = 12$. What is the MLE of the allele frequency $\hat{p}$?
> > [!success]- Answer
> > $\hat{p} = k/n = 3/12 = 0.25$. The MLE for a Bernoulli/binomial is always the observed proportion.

> [!question] Q3
> In one sentence, what does the bar mean in $P(\theta \mid D)$, and what do we call this quantity in Bayes' theorem?
> > [!success]- Answer
> > The bar means "given" — the probability of the parameter $\theta$ **given** the observed data $D$. It is the **posterior**.

> [!question] Q4
> Redo the variant-calling Bayes calculation but with a stronger prior $P(\text{var}) = 0.5$ (same likelihoods $0.99$ and $0.01$). What is the posterior now?
> > [!success]- Answer
> > Evidence $= (0.99)(0.5) + (0.01)(0.5) = 0.5$. Posterior $= (0.99)(0.5)/0.5 = 0.99$. With a strong prior, one ALT read is now very convincing — the prior matters as much as the data.

> [!question] Q5
> Why do we maximize the *log*-likelihood $\sum_i \log P(x_i \mid \theta)$ instead of the plain likelihood $\prod_i P(x_i \mid \theta)$?
> > [!success]- Answer
> > $\log$ turns the product $\prod$ into a sum $\sum$ (easier to differentiate) and prevents tiny probabilities from underflowing to zero — and since $\log$ is increasing, the peak (the $\arg\max$) is unchanged.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $P(X)$, $P(X \mid Y)$ | probability of $X$; probability of $X$ **given** $Y$ |
| $\theta$, $\hat{\theta}$ | a model's unknown setting; our estimate of it |
| $\theta^* = \arg\max_\theta P(D \mid \theta)$ | the MLE — the setting that best explains the data |
| $\prod_i$ vs $\sum_i$ | multiply per-sample terms vs (after $\log$) add them |
| $P(\theta \mid D) \propto P(D \mid \theta)\,P(\theta)$ | posterior ∝ likelihood × prior (Bayes) |
| $\mathcal{N}(\mu, \sigma^2)$ | a Gaussian bell curve, center $\mu$, spread $\sigma^2$ |
| $\mathbb{E}[X]$, $\mathrm{Var}(X)$ | long-run average; average squared spread |
| $H(X) = -\sum P(x)\log P(x)$ | entropy — average surprise = amount of uncertainty |
| $\mathrm{KL}(P \| Q)$ | how far distribution $Q$ is from the true $P$ |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It goes further (entropy, cross-entropy, KL divergence, MAP as regularization, hypothesis testing). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Every loss function is a probabilistic model in disguise. When you choose MSE, you are assuming Gaussian noise. When you choose cross-entropy, you are assuming a categorical distribution. Know your probabilistic model → choose the right loss.

---

## Theory

### The Wrong Mental Model

Probability is "what percentage of the time things happen." Statistics is "computing averages."

### The Right Mental Model

**Probability is a language for representing uncertainty.** There are two interpretations:

```
Frequentist:  probability = long-run frequency of an event
              Parameters are fixed (unknown) constants.
              θ* = argmax P(data | θ)   ← maximum likelihood

Bayesian:     probability = degree of belief
              Parameters are random variables with distributions.
              P(θ | data) ∝ P(data | θ) · P(θ)   ← posterior ∝ likelihood × prior
```

Both are useful. Frequentist methods are simpler; Bayesian methods maintain uncertainty.

---

### Core Probability Rules

```
Marginalization:    P(X) = Σ_Y P(X, Y)         (sum out Y)
Conditioning:       P(X | Y) = P(X, Y) / P(Y)   (divide by evidence)
Chain rule:         P(X, Y) = P(X | Y) · P(Y)   (joint = cond × marginal)

Bayes' Theorem:     P(θ | data) = P(data | θ) · P(θ) / P(data)
                                  ───────────────────────────────
                     posterior  =   likelihood  × prior / evidence
```

**Bayes' theorem = the correct way to update beliefs given evidence.** Every Bayesian model is this equation applied to different choices of likelihood and prior.

---

### Key Distributions and Their Meaning

Each distribution is a model of how data is generated. Choosing a distribution is choosing your assumptions.

**Bernoulli(p)**: single binary outcome
```
P(X=1) = p,  P(X=0) = 1-p
Use for: binary classification output
```

**Categorical(p₁,...,pₖ)**: single choice from k options
```
P(X=k) = pₖ,  Σpₖ = 1
Use for: multiclass classification output
```

**Gaussian N(μ, σ²)**: continuous values with symmetric noise
```
p(x) = (1/√(2πσ²)) exp(-(x-μ)²/(2σ²))
Use for: regression output, weight priors
Assuming Gaussian noise → MSE loss is optimal
```

**Laplace(μ, b)**: heavier tails than Gaussian
```
p(x) = (1/2b) exp(-|x-μ|/b)
Assuming Laplace noise → MAE (L1) loss is optimal
More robust to outliers than Gaussian
```

**Exponential family**: a general family including Gaussian, Bernoulli, Poisson, etc.
```
p(x | η) = h(x) exp(η·T(x) - A(η))
Key property: sufficient statistics T(x) capture all info about η
GLMs (generalized linear models) use exponential family outputs
```

---

### Information Theory: The Math of Surprise

**Entropy** H(X): average surprise / uncertainty in a distribution
```
H(X) = -Σ P(x) log P(x)        (bits if log base 2)

Maximum entropy = uniform distribution (maximum uncertainty)
Minimum entropy = deterministic distribution (no uncertainty)
```

**Cross-entropy** H(P, Q): average surprise when using Q to describe P
```
H(P, Q) = -Σ P(x) log Q(x)

Training a classifier:
  P = true distribution (one-hot labels)
  Q = model's predicted distribution (softmax output)
  minimize H(P, Q) = minimize cross-entropy loss
```

**KL Divergence** KL(P||Q): how different Q is from P
```
KL(P||Q) = Σ P(x) log(P(x)/Q(x)) = H(P, Q) - H(P)

KL = 0 iff P = Q
KL ≥ 0 always (Gibbs' inequality)
KL is NOT symmetric: KL(P||Q) ≠ KL(Q||P)
```

**The fundamental connection:**
```
Cross-entropy loss = KL divergence (when true distribution is fixed)
Minimizing cross-entropy ≡ minimizing KL divergence from data to model
```

**Mutual Information** I(X; Y): how much X tells you about Y
```
I(X; Y) = H(X) - H(X|Y) = KL(P(X,Y) || P(X)P(Y))

Used in: feature selection, contrastive learning, information bottleneck
```

---

### Maximum Likelihood Estimation (MLE)

Find parameters θ that make the observed data most probable:

```
θ_MLE = argmax_θ P(data | θ) = argmax_θ Π_i P(xᵢ | θ)

Taking log (monotone → same argmax, more numerically stable):
θ_MLE = argmax_θ Σ_i log P(xᵢ | θ)
       = argmin_θ -Σ_i log P(xᵢ | θ)   ← negative log-likelihood
```

**MLE ≡ specific loss function minimization:**

| Distribution assumed | MLE minimizes |
|---------------------|---------------|
| Gaussian p(y\|x, θ) | MSE loss |
| Bernoulli p(y\|x, θ) | Binary cross-entropy |
| Categorical | Categorical cross-entropy |
| Laplace | MAE (L1 loss) |

**This is Pattern 3 from [[00_TRANSFORMATION_FRAMEWORK]]: probability and optimization are duals.**

---

### Maximum A Posteriori (MAP) = Regularization

Add a prior on parameters:
```
θ_MAP = argmax_θ P(θ | data) = argmax_θ P(data | θ) · P(θ)
      = argmin_θ -log P(data | θ) - log P(θ)
```

**MAP = regularized MLE:**

| Prior on θ | Regularization |
|------------|----------------|
| Gaussian N(0, 1/λ) | L2 (Ridge, weight decay) |
| Laplace(0, 1/λ) | L1 (Lasso, sparsity) |

Weight decay in neural networks = Gaussian prior on weights = MAP estimation. This is not "magic" — it's Bayesian inference.

---

### Bias, Variance, and the Law of Total Expectation

For an estimator θ̂:
```
MSE(θ̂) = E[(θ̂ - θ*)²] = Bias(θ̂)² + Var(θ̂)

Bias   = E[θ̂] - θ*    (how wrong on average)
Variance = E[(θ̂ - E[θ̂])²]   (how much it varies)
```

This is the statistical foundation of the bias-variance tradeoff. There is no estimator that minimizes both simultaneously — only tradeoffs.

---

### Hypothesis Testing and p-values

```
H₀: null hypothesis (no effect)
H₁: alternative hypothesis (there is an effect)

p-value = P(seeing data this extreme | H₀ is true)
p-value < 0.05 → reject H₀ at 5% significance level

Type I error: reject H₀ when it's true (false positive)
Type II error: fail to reject H₀ when it's false (false negative)
```

**Common ML mistakes involving statistics:**
- Evaluating on the test set multiple times (p-hacking, data snooping)
- Reporting accuracy without confidence intervals
- Not accounting for multiple comparisons when comparing models

---

## Lab Exercises

**Exercise 1**: Derive MSE from Gaussian MLE.
```python
import numpy as np
import scipy.stats as stats

# Generate data: y = 2x + 1 + noise (Gaussian noise)
np.random.seed(42)
X = np.linspace(0, 10, 100)
y = 2*X + 1 + np.random.normal(0, 2, 100)

# MLE for Gaussian → minimize MSE
# This is a proof, not just code:
# p(y_i | x_i, w, b, σ) = N(y_i; wx_i + b, σ²)
# log-likelihood = Σ log N(y_i; wx_i + b, σ²)
#                = -n/2 log(2πσ²) - 1/(2σ²) Σ(y_i - wx_i - b)²
# Maximize over w, b: equivalent to minimize Σ(y_i - wx_i - b)² = MSE

# Fit using numpy (least squares = MLE for Gaussian)
A = np.column_stack([X, np.ones_like(X)])
w, b = np.linalg.lstsq(A, y, rcond=None)[0]
print(f"MLE estimate: w={w:.2f}, b={b:.2f}")
print(f"True values:  w=2.00, b=1.00")
```

**Exercise 2**: Bayesian linear regression (prior → posterior update).
```python
import numpy as np

# Prior: w ~ N(0, 1/α) (Gaussian prior = L2 regularization)
# Likelihood: y ~ N(Xw, 1/β)
# Posterior: w | data ~ N(m_N, S_N)

def bayesian_linear_regression(X, y, alpha=1.0, beta=1.0):
    """Returns posterior mean and covariance"""
    A = X.T @ X
    S_N_inv = alpha * np.eye(X.shape[1]) + beta * A  # precision matrix
    S_N = np.linalg.inv(S_N_inv)                      # covariance
    m_N = beta * S_N @ X.T @ y                         # mean
    return m_N, S_N

# As alpha → 0 (weak prior): approaches MLE solution
# As alpha → ∞ (strong prior): mean → 0 (shrinkage)
# S_N diagonal gives uncertainty per parameter
```

**Exercise 3**: Visualize information theory.
```python
import numpy as np
import matplotlib.pyplot as plt

p = np.linspace(0.01, 0.99, 100)
entropy = -(p * np.log2(p) + (1-p) * np.log2(1-p))
plt.plot(p, entropy)
plt.xlabel('p')
plt.ylabel('Entropy H(p) in bits')
plt.title('Entropy of Bernoulli distribution')
# Maximum at p=0.5 (maximum uncertainty), minimum at 0 and 1
```

---

## Gotchas / Traps

- **Cross-entropy assumes model outputs are probabilities** (sum to 1, non-negative). Passing raw logits requires log-softmax first — or use `nn.CrossEntropyLoss` which combines both.
- **KL divergence is not symmetric.** KL(P||Q) penalizes Q where P has mass but Q doesn't (mode-covering). KL(Q||P) penalizes P where Q has mass but P doesn't (mode-seeking). VAEs minimize KL(Q||P); MLE minimizes KL(P||Q).
- **p-values are not the probability the null is true.** p-value = P(data | H₀), not P(H₀ | data). This is Bayes' theorem failing silently.
- **Gaussian assumption is everywhere.** Most ML theory assumes Gaussian noise or Gaussian priors. Real data is often non-Gaussian (heavy-tailed, multimodal). This is why robust losses (Huber, MAE) sometimes win in practice.

## Resources

- [Stat 110 (Harvard) — Probability](https://projects.iq.harvard.edu/stat110) ← best probability course online
- [Blitzstein & Hwang — Introduction to Probability](https://drive.google.com/file/d/1VmkAAGOYCTORq1wxSQqy255qLJjTNvBI/view)
- [3Blue1Brown — Bayes theorem](https://www.youtube.com/watch?v=HZGCoVF3YvM)
- Murphy "Probabilistic Machine Learning" — Chapters 2–5

## Next

→ [[04_OPTIMIZATION]] — finding the minimum of the loss functions we just defined
