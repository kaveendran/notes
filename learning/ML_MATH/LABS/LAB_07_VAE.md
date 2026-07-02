# LAB 07 — Variational Autoencoder: Learning and Exploring Latent Space

Parent: [[../00_CURRICULUM]] | Theory: [[../10_PROBABILISTIC_ML]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds the whole lab from zero, using a single-cell biology story. Every symbol is explained *before* it is used, and the ideas only ever move forward — no "you'll see this later." The lab code below trains on **MNIST digit images** (they download in one line and are easy to look at), but everything you learn here transfers directly to **single-cell RNA-seq**: a digit image is just a cell, and a pixel is just a gene. When you hit the **"Advanced track begins here"** divider, you'll be ready for the original lab. Go top-to-bottom.

### 1. Why you should care (what you'll build + bio framing)

You'll build a **Variational Autoencoder (VAE)** — a neural network that learns a tiny, smooth **map of your data**. Feed it thousands of cells (or digits) and it discovers a 2-D "latent space" where similar things sit close together. Once you have that map you can do three things biologists actually want:

- **Compress**: squeeze a 20,000-gene cell down to 2 numbers that still capture its identity.
- **Generate**: pick any point on the map, hand it to the decoder, and get a brand-new *plausible* cell — useful for augmenting rare cell types.
- **Impute / denoise**: scRNA-seq is full of **dropout zeros** (a gene was expressed but the sequencer missed it). The VAE learns what a cell "should" look like, so it can fill those zeros back in.

This is the payoff of the whole probabilistic-ML module ([[10_PROBABILISTIC_ML]]) made concrete and runnable.

### 2. The biology picture (no symbols yet)

Imagine you sequenced 10,000 single cells. Each cell is a long list of gene counts — a point in a huge, messy, mostly-empty space. But biology is not random: cells come from a handful of **types** (T-cell, neuron, hepatocyte…), and within a type they vary smoothly (a cell maturing from young to old).

So the *real* structure is low-dimensional. If you could draw a 2-D map where:

- each **cell type** forms its own island,
- **maturity** changes smoothly as you walk across an island,
- and **empty water** between islands still decodes to believable in-between cells,

…you'd understand your tissue at a glance. That map is exactly what the VAE learns. The trick that makes the water "believable" (not just memorized dots) is that the VAE is forced to describe each cell not as a single point but as a **fuzzy blob** — a little cloud of uncertainty. Overlapping blobs glue the map together into a continuous surface.

### 3. The key idea from zero (single-directional)

A VAE has two networks facing each other across a narrow bottleneck.

**The encoder** looks at a cell $x$ and, instead of outputting one point, outputs a **Gaussian blob**: a center (mean) $\mu$ and a spread (standard deviation) $\sigma$. We write this "distribution of likely codes for this cell" as $q(z \mid x)$ — read it "the probability of latent code $z$ given cell $x$." Here $z$ is the cell's location on the 2-D map.

**Sampling** picks one actual point from that blob. The clean way to do it is the **reparameterization trick**:
$$z = \mu + \sigma \cdot \varepsilon, \qquad \varepsilon \sim \mathcal{N}(0, 1)$$
$\varepsilon$ is plain random noise drawn from a standard bell curve (mean 0, spread 1). Because the randomness lives in $\varepsilon$ and not in $\mu, \sigma$, gradients can still flow back through $\mu$ and $\sigma$ during training. (That is the *only* reason for this trick — it keeps the network trainable.)

**The decoder** takes the sampled code $z$ and rebuilds the cell, giving $p(x \mid z)$ — "the cell you'd expect at map location $z$."

**Training** balances two forces at once — this is the ELBO (Evidence Lower BOund), and it *is* the whole objective:
$$\mathcal{L} \;=\; \underbrace{\text{reconstruction error}}_{\text{rebuild } x \text{ from } z} \;+\; \underbrace{\text{KL}\big(q(z\mid x)\,\|\,\mathcal{N}(0,1)\big)}_{\text{keep blobs near the origin}}$$

- **Reconstruction** pulls the decoder to output the original cell — "don't lose information."
- **KL divergence** measures how far the encoder's blob has drifted from a standard bell curve at the origin, and pushes it back. This is what forces blobs to overlap and the map to stay smooth and packed around the center.

The two terms fight: reconstruction wants unique, far-apart codes; KL wants everything squeezed together. The useful map lives at the truce. Notice the shape of the whole thing — a **probability model** (blobs, distributions) trained by **optimizing** a loss. That duality is master pattern (3).

### 4. See it — the VAE pipeline

```mermaid
flowchart LR
    X["cell x<br/>(gene counts)"] --> ENC{{"encoder<br/>q(z given x)"}}
    ENC --> MU["center mu"]
    ENC --> SIG["spread sigma"]
    EPS["noise eps<br/>from N(0,1)"] --> SAMP["sample z<br/>= mu + sigma*eps"]
    MU --> SAMP
    SIG --> SAMP
    SAMP --> DEC{{"decoder<br/>p(x given z)"}}
    DEC --> XR["rebuilt cell x-hat"]
    XR --> L1["reconstruction error<br/>(x-hat vs x)"]
    MU --> L2["KL term<br/>(blob vs N(0,1))"]
    SIG --> L2
    L1 --> LOSS["ELBO loss<br/>= recon + KL"]
    L2 --> LOSS
```

### 5. Warm-up by hand (tiny numbers)

Take **one** latent dimension so we can do arithmetic. The encoder looks at a cell and outputs center $\mu = 2$ and spread $\sigma = 0.5$.

**Sample a code.** Draw one noise value $\varepsilon = 1$:
$$z = \mu + \sigma \cdot \varepsilon = 2 + 0.5 \cdot 1 = 2.5$$
Draw $\varepsilon = -1$ instead and you'd get $z = 1.5$. Same cell, slightly different codes each time — that's the fuzzy blob.

**Score the KL term.** The closed form for one Gaussian dimension vs the standard bell curve is
$$\text{KL} = -\tfrac{1}{2}\left(1 + \log \sigma^2 - \mu^2 - \sigma^2\right).$$
With $\mu = 2$, $\sigma^2 = 0.25$, and $\log 0.25 \approx -1.386$:
$$\text{KL} = -\tfrac{1}{2}\left(1 - 1.386 - 4 - 0.25\right) = -\tfrac{1}{2}(-4.636) \approx 2.32.$$
It's positive, and it's *large* mostly because $\mu = 2$ is far from the origin. Training will feel that penalty and pull the blob's center back toward 0 — unless reconstruction insists this cell really needs to live out there. That tug-of-war is the ELBO in action.

### 6. Setup in Python (data shape + skeleton)

```python
import torch, torch.nn as nn

# Bio view: X is (n_cells, n_genes). MNIST below is (n_images, 784 pixels) — same shape.
# One row = one sample described by a long list of numbers.

LATENT_DIM = 2  # the 2-D map we will learn

class TinyVAE(nn.Module):
    def __init__(self, in_dim=784, hidden=512, latent=2):
        super().__init__()
        self.enc = nn.Sequential(nn.Linear(in_dim, hidden), nn.ReLU())
        self.to_mu     = nn.Linear(hidden, latent)   # blob center  mu
        self.to_logvar = nn.Linear(hidden, latent)   # blob spread  log(sigma^2)
        self.dec = nn.Sequential(nn.Linear(latent, hidden), nn.ReLU(),
                                 nn.Linear(hidden, in_dim), nn.Sigmoid())

    def forward(self, x):
        h = self.enc(x)
        mu, logvar = self.to_mu(h), self.to_logvar(h)
        std = torch.exp(0.5 * logvar)               # sigma from log-variance
        z = mu + std * torch.randn_like(std)        # reparameterization trick
        return self.dec(z), mu, logvar              # rebuilt x, plus the blob

# Loss = reconstruction + KL, exactly the two forces from section 3.
```

Read this next to `Encoder`/`Decoder`/`VAE` in Part 1 below — it's the same object, stripped to its bones. `logvar` (log of the variance) is used instead of $\sigma$ directly because it's numerically safer; $\sigma = e^{0.5\,\text{logvar}}$.

### 7. 🔗 How this connects

- **← Module:** [[10_PROBABILISTIC_ML]] — the VAE is the flagship example of that note (latent variables, the ELBO, variational inference). Prerequisite ideas about Gaussians, likelihood, and KL divergence live in [[03_PROBABILITY_AND_STATISTICS]].
- **⭐ Master patterns:** this lab is where you *feel* pattern **(3) probability and optimization are duals** — a distribution over latent codes, trained by minimizing a loss — and pattern **(7) uncertainty is information** — the encoder's *spread* $\sigma$ is not noise to discard; it's what glues the map together and enables generation. Both are catalogued in [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Map:** [[00_CURRICULUM]] — see where this sits in the full path.

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> The encoder outputs $\mu = 0$ and $\sigma = 1$ for some cell. With noise $\varepsilon = 0.4$, what latent code $z$ do you sample?
> > [!success]- Answer
> > $z = \mu + \sigma\varepsilon = 0 + 1 \cdot 0.4 = 0.4$. When the blob already matches the standard bell curve, sampling is just reading off the noise.

> [!question] Q2
> Why must the encoder output a *blob* $(\mu, \sigma)$ instead of a single point? What would break if $\sigma = 0$ everywhere?
> > [!success]- Answer
> > Blobs overlap, which forces the latent space to be **continuous** — every point in between two cells decodes to something sensible, so you can interpolate and generate. With $\sigma = 0$ the VAE degenerates into an ordinary autoencoder that memorizes isolated dots; the space between them becomes meaningless garbage.

> [!question] Q3
> The ELBO has two terms. In one line each: what does reconstruction want, and what does the KL term want?
> > [!success]- Answer
> > Reconstruction wants codes that let the decoder rebuild the exact input (spread the cells out, keep detail). KL wants every blob pulled toward $\mathcal{N}(0,1)$ at the origin (pack everything together, stay smooth). The map lives at their compromise.

> [!question] Q4
> "Posterior collapse" is when the KL term drives to $0$. Why is that bad, biologically?
> > [!success]- Answer
> > KL $\to 0$ means every cell's blob became the standard prior — the encoder stopped using the input at all, and the decoder ignores $z$. Your "map" carries **no information** about which cell is which. (Part 6 of the lab shows β-annealing as a fix.)

> [!question] Q5
> Map the lab's MNIST setup onto scRNA-seq: what is a pixel, an image, and the 2-D scatter plot of latent codes?
> > [!success]- Answer
> > A pixel ↔ a gene; a 784-pixel image ↔ a cell's expression vector; the 2-D latent scatter colored by digit ↔ a cell-type map (a UMAP-like embedding) colored by cell type.

### 9. 🌉 Bridge into the lab

You now know the four moving parts — **encoder → blob → sample → decoder** — and the two-force **ELBO** that trains them. The lab below implements exactly this in PyTorch and then lets you *play*: Part 3 plots the latent map, Part 4 walks between two classes (your "maturity trajectory"), Part 5 samples brand-new digits from the prior (your "generate a new cell"), and Part 6 shows posterior collapse and how to prevent it. Symbol decoder for the denser notes:

| Lab notation | Primer words |
|---|---|
| $q_\phi(z\mid x)$ | encoder: the blob of codes for cell $x$ |
| $p_\theta(x\mid z)$ | decoder: the cell expected at map point $z$ |
| $z = \mu + \sigma\varepsilon$, $\varepsilon\sim\mathcal{N}(0,I)$ | reparameterization trick (keeps it trainable) |
| $\text{KL}(q\,\|\,p)$ | how far the blob drifted from the origin prior |
| ELBO, $\beta$ | reconstruction + $\beta\cdot$KL; $\beta$ dials the KL pressure |

---
### ⏭️ Advanced track begins here
---

> **What you build**: A VAE trained on MNIST digits. You will visualize the learned latent space, interpolate between digits, and generate new samples. This makes the abstract ELBO objective concrete.

---

## Objective

1. Implement the full VAE (encoder, reparameterization, decoder, ELBO loss)
2. Train on MNIST
3. Visualize the 2D latent space as a scatter plot colored by digit class
4. Interpolate between two digits in latent space
5. Generate digits by sampling from the prior

---

## Setup

```python
pip install torch torchvision matplotlib numpy
```

---

## Part 1: The VAE Model

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torchvision import datasets, transforms
from torch.utils.data import DataLoader
import numpy as np
import matplotlib.pyplot as plt

torch.manual_seed(42)
DEVICE = 'cuda' if torch.cuda.is_available() else 'cpu'
LATENT_DIM = 2   # 2D for easy visualization

class Encoder(nn.Module):
    """
    q_φ(z | x): maps input x to posterior distribution parameters
    Outputs: mean μ and log-variance log(σ²) of q(z|x)
    """
    def __init__(self, input_dim=784, hidden_dim=512, latent_dim=2):
        super().__init__()
        self.shared = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
        )
        self.mu_head = nn.Linear(hidden_dim, latent_dim)
        self.logvar_head = nn.Linear(hidden_dim, latent_dim)
    
    def forward(self, x):
        h = self.shared(x)
        return self.mu_head(h), self.logvar_head(h)


class Decoder(nn.Module):
    """
    p_θ(x | z): maps latent code z back to data space
    Outputs: Bernoulli parameters (pixel probabilities)
    """
    def __init__(self, latent_dim=2, hidden_dim=512, output_dim=784):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(latent_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, output_dim),
            nn.Sigmoid()  # pixel probabilities in [0, 1]
        )
    
    def forward(self, z):
        return self.net(z)


class VAE(nn.Module):
    def __init__(self, input_dim=784, hidden_dim=512, latent_dim=2):
        super().__init__()
        self.encoder = Encoder(input_dim, hidden_dim, latent_dim)
        self.decoder = Decoder(latent_dim, hidden_dim, input_dim)
        self.latent_dim = latent_dim
    
    def reparameterize(self, mu, logvar):
        """
        Reparameterization trick: z = μ + σ·ε, ε ~ N(0, I)
        
        This makes z a DETERMINISTIC function of (μ, σ, ε).
        ε is just random noise injected from outside.
        Gradient flows through μ and σ, not through ε.
        """
        if self.training:
            std = torch.exp(0.5 * logvar)
            eps = torch.randn_like(std)         # ε ~ N(0, I)
            return mu + std * eps               # z = μ + σ·ε
        else:
            return mu   # at inference: use mean for deterministic reconstruction
    
    def forward(self, x):
        # Encode
        mu, logvar = self.encoder(x)
        
        # Sample latent code
        z = self.reparameterize(mu, logvar)
        
        # Decode
        x_recon = self.decoder(z)
        
        return x_recon, mu, logvar
    
    def elbo_loss(self, x, x_recon, mu, logvar, beta=1.0):
        """
        ELBO = -E[log p(x|z)] + KL(q(z|x) || p(z))
             = reconstruction loss + KL divergence
        
        Reconstruction loss: binary cross-entropy (Bernoulli assumption)
        KL divergence: closed form for Gaussian q vs Gaussian prior
          KL(N(μ,σ²) || N(0,1)) = -½ Σ(1 + log σ² - μ² - σ²)
        """
        # Reconstruction loss (sum over pixels, mean over batch)
        recon_loss = F.binary_cross_entropy(x_recon, x, reduction='sum') / len(x)
        
        # KL divergence: closed form for Gaussian
        kl_loss = -0.5 * (1 + logvar - mu.pow(2) - logvar.exp()).sum(1).mean()
        
        # β-VAE: β > 1 encourages more disentangled representations
        return recon_loss + beta * kl_loss, recon_loss, kl_loss
    
    @torch.no_grad()
    def sample(self, n=1):
        """Sample from prior p(z) = N(0,I) and decode"""
        z = torch.randn(n, self.latent_dim).to(DEVICE)
        return self.decoder(z)
```

---

## Part 2: Training

```python
# Data
transform = transforms.Compose([transforms.ToTensor()])
train_data = datasets.MNIST('./data', train=True, download=True, transform=transform)
test_data = datasets.MNIST('./data', train=False, transform=transform)
train_loader = DataLoader(train_data, batch_size=128, shuffle=True)
test_loader = DataLoader(test_data, batch_size=1000, shuffle=False)

# Model
model = VAE(latent_dim=LATENT_DIM).to(DEVICE)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

def train_epoch(epoch, beta=1.0):
    model.train()
    total_loss = total_recon = total_kl = 0
    for x, _ in train_loader:
        x = x.view(-1, 784).to(DEVICE)
        x_recon, mu, logvar = model(x)
        loss, recon, kl = model.elbo_loss(x, x_recon, mu, logvar, beta=beta)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
        total_recon += recon.item()
        total_kl += kl.item()
    n = len(train_loader)
    return total_loss/n, total_recon/n, total_kl/n

EPOCHS = 30
print("Training VAE...\n")
for epoch in range(1, EPOCHS + 1):
    loss, recon, kl = train_epoch(epoch)
    if epoch % 5 == 0:
        print(f"Epoch {epoch:3d}: total={loss:.1f}, recon={recon:.1f}, KL={kl:.2f}")
```

---

## Part 3: Visualize the 2D Latent Space

```python
# Encode all test data and plot in 2D latent space
model.eval()
all_z, all_labels = [], []

with torch.no_grad():
    for x, y in test_loader:
        x = x.view(-1, 784).to(DEVICE)
        mu, _ = model.encoder(x)
        all_z.append(mu.cpu().numpy())
        all_labels.append(y.numpy())

all_z = np.concatenate(all_z)
all_labels = np.concatenate(all_labels)

plt.figure(figsize=(10, 8))
scatter = plt.scatter(all_z[:, 0], all_z[:, 1],
                      c=all_labels, cmap='tab10', alpha=0.5, s=5)
plt.colorbar(scatter, label='Digit class', ticks=range(10))
plt.xlabel('z₁')
plt.ylabel('z₂')
plt.title('VAE Latent Space (2D)\nColor = digit class')
plt.show()

# Notice: the classes form distinct clusters, connected by smooth transitions
# The prior N(0,I) is the white region — well-covered latent space
```

---

## Part 4: Interpolation in Latent Space

```python
def get_latent(model, digit_class, n=1):
    """Get latent code for a specific digit"""
    for x, y in test_loader:
        idx = (y == digit_class).nonzero(as_tuple=True)[0]
        if len(idx) >= n:
            sample = x[idx[:n]].view(-1, 784).to(DEVICE)
            with torch.no_grad():
                mu, _ = model.encoder(sample)
            return mu
    return None

# Interpolate between digit 0 and digit 1
z_start = get_latent(model, 0, 1)
z_end = get_latent(model, 1, 1)

n_interp = 10
alphas = np.linspace(0, 1, n_interp)

fig, axes = plt.subplots(1, n_interp, figsize=(20, 2))
for i, alpha in enumerate(alphas):
    z = (1 - alpha) * z_start + alpha * z_end  # linear interpolation in latent space
    with torch.no_grad():
        x_recon = model.decoder(z)
    axes[i].imshow(x_recon[0].cpu().reshape(28, 28), cmap='gray')
    axes[i].axis('off')
    axes[i].set_title(f'α={alpha:.1f}', fontsize=7)

plt.suptitle('Linear interpolation in latent space: 0 → 1')
plt.tight_layout()
plt.show()

# Interpolate 3 → 8 → 4 (a digit journey)
pairs = [(3, 8), (8, 4)]
fig, axes = plt.subplots(1, 20, figsize=(20, 2))

idx = 0
for d1, d2 in pairs:
    z1, z2 = get_latent(model, d1, 1), get_latent(model, d2, 1)
    for alpha in np.linspace(0, 1, 10, endpoint=(d2 != 4)):
        z = (1-alpha)*z1 + alpha*z2
        with torch.no_grad():
            x_recon = model.decoder(z)
        axes[idx].imshow(x_recon[0].cpu().reshape(28, 28), cmap='gray')
        axes[idx].axis('off')
        idx += 1

plt.suptitle('Digit journey: 3 → 8 → 4')
plt.tight_layout()
plt.show()
```

---

## Part 5: Sampling from Prior + Latent Manifold

```python
# Sample from prior p(z) = N(0, I)
samples = model.sample(n=64).cpu()

fig, axes = plt.subplots(8, 8, figsize=(8, 8))
for i, ax in enumerate(axes.ravel()):
    ax.imshow(samples[i].reshape(28, 28), cmap='gray')
    ax.axis('off')
plt.suptitle('Samples from prior p(z) = N(0,I)')
plt.tight_layout()
plt.show()

# Visualize the latent manifold: decode a grid of z values
n_grid = 20
z_range = 3  # covers ±3 standard deviations of prior

z1 = np.linspace(-z_range, z_range, n_grid)
z2 = np.linspace(-z_range, z_range, n_grid)

canvas = np.zeros((n_grid * 28, n_grid * 28))

with torch.no_grad():
    for i, zi1 in enumerate(z1):
        for j, zi2 in enumerate(z2):
            z = torch.tensor([[zi1, zi2]], dtype=torch.float).to(DEVICE)
            x_recon = model.decoder(z).cpu().numpy().reshape(28, 28)
            canvas[i*28:(i+1)*28, j*28:(j+1)*28] = x_recon

plt.figure(figsize=(12, 12))
plt.imshow(canvas, cmap='gray')
plt.xlabel('z₁')
plt.ylabel('z₂')
plt.title('The Latent Manifold: decoded z values on a grid')
# Axis ticks: map pixel positions to z values
ticks = np.linspace(0, n_grid*28, 5)
labels = np.linspace(-z_range, z_range, 5)
plt.xticks(ticks, [f'{l:.1f}' for l in labels])
plt.yticks(ticks, [f'{l:.1f}' for l in labels])
plt.show()
```

---

## Part 6: KL Annealing Effect

```python
# Train two VAEs: one normal, one with β-annealing to prevent posterior collapse

class VAE_Experiment:
    def __init__(self, name):
        self.model = VAE(latent_dim=2).to(DEVICE)
        self.optimizer = torch.optim.Adam(self.model.parameters(), lr=1e-3)
        self.name = name
        self.kl_history = []
    
    def train_epoch(self, beta):
        self.model.train()
        total_kl = 0
        for x, _ in train_loader:
            x = x.view(-1, 784).to(DEVICE)
            x_recon, mu, logvar = self.model(x)
            loss, _, kl = self.model.elbo_loss(x, x_recon, mu, logvar, beta=beta)
            self.optimizer.zero_grad()
            loss.backward()
            self.optimizer.step()
            total_kl += kl.item()
        avg_kl = total_kl / len(train_loader)
        self.kl_history.append(avg_kl)
        return avg_kl

vae_fixed = VAE_Experiment("Fixed β=1")
vae_anneal = VAE_Experiment("β Annealing 0→1")

for epoch in range(20):
    kl_fixed = vae_fixed.train_epoch(beta=1.0)
    beta_annealed = min(1.0, epoch / 10)  # linear warmup
    kl_anneal = vae_anneal.train_epoch(beta=beta_annealed)

plt.figure(figsize=(8, 4))
plt.plot(vae_fixed.kl_history, label='Fixed β=1')
plt.plot(vae_anneal.kl_history, label='β annealing (0→1)')
plt.xlabel('Epoch')
plt.ylabel('KL divergence')
plt.title('KL divergence during training\nAnnealing prevents posterior collapse')
plt.legend()
plt.show()
# If KL → 0: posterior collapse — encoder ignores input, outputs prior
# Annealing keeps KL > 0 — latent code carries information
```

---

## What You Should Notice

1. **The latent space is organized** — digits of the same class cluster together, and neighboring classes are nearby (7 is near 1, 4 is near 9).
2. **Interpolation is smooth** — because the KL term forces the latent space to be continuous. This is what differentiates VAEs from regular autoencoders.
3. **Samples from prior look like real digits** — if the VAE is well-trained, the prior and posterior are aligned.
4. **The latent manifold** shows how digits transition continuously across the 2D space.
5. **Posterior collapse** (KL → 0) means the encoder ignored the input — the decoder learned to ignore z. β-annealing prevents this.

→ Next: [[LAB_08_POLICY_GRADIENT]] — reinforcement learning from rewards
