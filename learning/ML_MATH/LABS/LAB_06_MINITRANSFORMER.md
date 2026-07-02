# LAB 06 — miniGPT: Build a Character-Level Transformer in ~200 Lines

Parent: [[../00_CURRICULUM]] | Theory: [[../09_TRANSFORMERS_AND_ATTENTION]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the lab from zero. Biology framing: a character-level language model is the *same machine* as a **protein or DNA sequence model** — predict the next residue/base from the ones so far. We train on Shakespeare text here only because it is easy to read; swap in FASTA sequences and nothing changes. Every symbol is defined *before* use. Stop at the **"Advanced track begins here"** divider — the real lab is below.

### 1. Why you should care

**What you'll build:** a miniature GPT that reads text one character at a time and predicts the next one. Fed protein or DNA sequences instead of English, the identical machinery becomes a **sequence model** that predicts the next amino-acid residue or DNA base — the foundation under protein language models.

### 2. The biology picture (no symbols)

A protein is a string over a 20-letter alphabet (amino acids); DNA is a string over 4 letters (A, C, G, T). "Understanding" such a sequence means two things: given the residues so far, predict what tends to come next; and figure out **which earlier positions matter** for a given position — for example two residues far apart in the chain that fold together and interact. A transformer does exactly this: every position **looks back** over all earlier positions and decides how much attention to pay to each. Train it on characters of Shakespeare now; point it at sequences later and the machine is unchanged.

### 3. The key idea from zero — self-attention

Each token (a character, or a residue) becomes a vector called an **embedding**. From each token's vector we compute three smaller vectors: a **query** $q$ ("what am I looking for?"), a **key** $k$ ("what do I offer?"), and a **value** $v$ ("what I pass on"). How much token $i$ attends to token $j$ is the scaled **dot product of query and key**:
$$\text{score}(i,j) = \frac{q_i \cdot k_j}{\sqrt{d_k}},$$
where $d_k$ is the length of those vectors (the $\sqrt{d_k}$ just keeps the numbers from blowing up). A large dot product means the two are aligned — "pay attention here." A **softmax** turns each row of scores into weights that sum to $1$, and token $i$'s new representation is the weighted sum of the values $v_j$. In matrix form for all tokens at once:
$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.$$
A **causal mask** blocks each token from seeing *future* positions (you must not peek at the residue you are trying to predict). Stack several attention layers and short-range links **compose** into long-range structure — the whole point of the architecture.

### 4. See it — the lab pipeline

```mermaid
flowchart LR
    A["Character sequence<br/>e.g. protein residues"] --> B["Embed each token<br/>to a vector"]
    B --> C["Add position info"]
    C --> D["Self-attention<br/>each token looks back"]
    D --> E["Causal mask<br/>no peeking ahead"]
    E --> F["Feed-forward<br/>per token"]
    F --> G["Stack N blocks<br/>patterns compose"]
    G --> H["Predict next character"]
    H --> I["Sample, append, repeat<br/>generate a sequence"]
```

### 5. Warm-up by hand

Take three tokens with 2D query/key vectors ($d_k = 2$). Say position 3 has query $q_3=[1,0]$, and the keys are $k_1=[1,0]$, $k_2=[0,1]$, $k_3=[1,0]$. Raw dot products: $q_3\!\cdot\!k_1=1$, $q_3\!\cdot\!k_2=0$, $q_3\!\cdot\!k_3=1$. Scale by $1/\sqrt{2}\approx0.707$: $[0.707,\,0,\,0.707]$. The causal mask allows positions $1,2,3$ (all $\le 3$). Softmax:
$$e^{0.707}\approx2.03,\quad e^{0}=1,\quad e^{0.707}\approx2.03,\quad \text{sum}\approx5.06,$$
giving weights $\approx[0.40,\,0.20,\,0.40]$. So position 3 leans on positions 1 and 3 (their keys align with its query) and less on 2. Its output is $0.40\,v_1 + 0.20\,v_2 + 0.40\,v_3$ — attention is just a dot-product-weighted average of values.

### 6. Setup in Python

```python
import torch

# Turn characters into integer tokens (same idea as A,C,G,T -> 0,1,2,3)
text = "hello world"
chars = sorted(set(text))
stoi = {c: i for i, c in enumerate(chars)}   # char -> int
itos = {i: c for i, c in enumerate(chars)}   # int -> char
encode = lambda s: [stoi[c] for c in s]
decode = lambda t: ''.join(itos[i] for i in t)

data = torch.tensor(encode(text), dtype=torch.long)
BLOCK = 4                                    # context length
x = data[:BLOCK]                             # inputs:  first 4 tokens
y = data[1:BLOCK+1]                          # targets: next token at each spot
print("vocab:", chars)
print("x =", x.tolist(), " y =", y.tolist())   # y is x shifted by one
```

### 7. 🔗 How this connects

- **← Applies:** [[09_TRANSFORMERS_AND_ATTENTION]] — this lab hand-builds the attention machinery from that module.
- **Builds on:** [[01_LINEAR_ALGEBRA]] — attention scores are dot products $q_i\cdot k_j$; softmax turns them into a weighted average.
- **⭐ Master patterns:** (1) *everything is a distance* — attention scores tokens by dot-product similarity of query and key; (6) *local ops compose* — stacked attention blocks build long-range structure from simple per-layer mixing. See [[00_TRANSFORMATION_FRAMEWORK]].
- **↩ Map:** [[00_CURRICULUM]]

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> If query $q_i$ and key $k_j$ point in the **same** direction, is the attention score high or low? What does that mean?
> > [!success]- Answer
> > High — a large dot product. Token $i$ will pull strongly on token $j$'s value; it is "paying attention" to $j$.

> [!question] Q2
> What does the causal mask prevent, and why is it essential for a *next-token* predictor?
> > [!success]- Answer
> > It stops each position from attending to later positions. Otherwise the model could peek at the very token it is supposed to predict, and it would learn nothing useful.

> [!question] Q3
> After softmax, what do the attention weights for one query position sum to?
> > [!success]- Answer
> > Exactly $1$ — softmax turns scores into a probability-like distribution over the positions being attended to.

> [!question] Q4
> Why is a character-model of Shakespeare "the same machine" as a protein sequence model?
> > [!success]- Answer
> > Both are next-token predictors over a fixed alphabet (26-ish letters vs. 20 residues / 4 bases). Only the vocabulary and training data differ; the attention architecture is identical.

> [!question] Q5
> In $\dfrac{q_i\cdot k_j}{\sqrt{d_k}}$, what is the $\sqrt{d_k}$ for?
> > [!success]- Answer
> > Scaling. Longer vectors give larger dot products; dividing by $\sqrt{d_k}$ keeps the scores in a stable range so softmax gradients don't vanish.

### 9. 🌉 Bridge into the lab

You now know the core loop the code implements: embed tokens → compute **query/key/value** → score with $QK^\top/\sqrt{d_k}$ → **mask the future** → softmax → weighted sum of values → feed-forward → stack blocks → predict the next token → sample and repeat to generate. The lab wires these into a full GPT (multi-head attention, residuals, layer norm), trains it on Shakespeare, and visualises the attention maps. Same story, complete implementation.

---
### ⏭️ Advanced track begins here
---

> **What you build**: A complete GPT-style autoregressive transformer from scratch in PyTorch. It generates text character by character. Karpathy's nanoGPT distilled to its essence, with every line explained. This lab alone is worth the entire curriculum.

---

## Objective

1. Implement multi-head self-attention from scratch
2. Build a full transformer block (attention + FFN + residuals + layernorm)
3. Train on Shakespeare text
4. Generate new text and observe emergent structure

---

## Setup

```python
pip install torch numpy
```

Download Shakespeare data:
```python
import urllib.request
url = "https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt"
urllib.request.urlretrieve(url, "shakespeare.txt")
```

---

## The Complete Model

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import numpy as np

# ─────────────────────────────────────────────────────────────────────
# HYPERPARAMETERS
# ─────────────────────────────────────────────────────────────────────
torch.manual_seed(42)
DEVICE = 'cuda' if torch.cuda.is_available() else 'cpu'

BLOCK_SIZE = 128     # context length (how many chars the model sees)
BATCH_SIZE = 32      # training batch size
D_MODEL = 128        # embedding dimension
N_HEADS = 4          # number of attention heads
N_LAYERS = 4         # number of transformer blocks
D_FF = 4 * D_MODEL   # feed-forward hidden dimension (4x is standard)
DROPOUT = 0.1
LR = 3e-4
TRAIN_STEPS = 5000
EVAL_INTERVAL = 500
EVAL_STEPS = 100


# ─────────────────────────────────────────────────────────────────────
# DATA PREPARATION
# ─────────────────────────────────────────────────────────────────────
with open('shakespeare.txt', 'r') as f:
    text = f.read()

# Vocabulary: every unique character
chars = sorted(set(text))
vocab_size = len(chars)
print(f"Vocabulary size: {vocab_size} characters")
print(f"Total characters: {len(text):,}")

# Encode/decode
stoi = {c: i for i, c in enumerate(chars)}   # char → int
itos = {i: c for i, c in enumerate(chars)}   # int → char
encode = lambda s: [stoi[c] for c in s]
decode = lambda l: ''.join([itos[i] for i in l])

# Train/validation split
data = torch.tensor(encode(text), dtype=torch.long)
n = int(0.9 * len(data))
train_data = data[:n]
val_data = data[n:]

def get_batch(split):
    """Sample a random batch of training examples"""
    data = train_data if split == 'train' else val_data
    idx = torch.randint(len(data) - BLOCK_SIZE, (BATCH_SIZE,))
    x = torch.stack([data[i:i+BLOCK_SIZE] for i in idx])
    y = torch.stack([data[i+1:i+BLOCK_SIZE+1] for i in idx])   # shifted by 1
    return x.to(DEVICE), y.to(DEVICE)


# ─────────────────────────────────────────────────────────────────────
# MODEL COMPONENTS
# ─────────────────────────────────────────────────────────────────────

class MultiHeadCausalAttention(nn.Module):
    """
    Multi-head self-attention with causal mask.
    Each position can only attend to itself and previous positions.
    """
    def __init__(self, d_model, n_heads):
        super().__init__()
        assert d_model % n_heads == 0
        self.n_heads = n_heads
        self.d_k = d_model // n_heads
        
        # Project to Q, K, V in one go (efficient)
        self.qkv_proj = nn.Linear(d_model, 3 * d_model, bias=False)
        self.out_proj = nn.Linear(d_model, d_model, bias=False)
        self.dropout = nn.Dropout(DROPOUT)
        
        # Causal mask: lower triangular
        self.register_buffer('mask', torch.tril(torch.ones(BLOCK_SIZE, BLOCK_SIZE)))
    
    def forward(self, x):
        B, T, D = x.shape
        
        # Compute Q, K, V
        qkv = self.qkv_proj(x)           # (B, T, 3*D)
        q, k, v = qkv.split(D, dim=2)   # each: (B, T, D)
        
        # Reshape to multi-head: (B, n_heads, T, d_k)
        def reshape(z): return z.view(B, T, self.n_heads, self.d_k).transpose(1, 2)
        q, k, v = reshape(q), reshape(k), reshape(v)
        
        # Scaled dot-product attention
        scale = self.d_k ** -0.5
        scores = (q @ k.transpose(-2, -1)) * scale   # (B, h, T, T)
        
        # Apply causal mask: future positions get -inf → softmax → 0
        scores = scores.masked_fill(self.mask[:T, :T] == 0, float('-inf'))
        
        attn = F.softmax(scores, dim=-1)   # (B, h, T, T)
        attn = self.dropout(attn)
        
        # Weighted sum of values
        out = (attn @ v)                         # (B, h, T, d_k)
        out = out.transpose(1, 2).contiguous().view(B, T, D)  # (B, T, D)
        
        return self.out_proj(out)


class FeedForward(nn.Module):
    """
    Position-wise feed-forward network.
    This is where the model's "knowledge" is stored.
    Each position processed independently (no interaction).
    """
    def __init__(self, d_model, d_ff):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(d_model, d_ff),
            nn.GELU(),
            nn.Linear(d_ff, d_model),
            nn.Dropout(DROPOUT),
        )
    
    def forward(self, x):
        return self.net(x)


class TransformerBlock(nn.Module):
    """
    One transformer layer:
      1. Layer Norm
      2. Multi-head attention (communication)
      3. Residual connection
      4. Layer Norm
      5. Feed-forward (computation)
      6. Residual connection
    
    Note: "pre-norm" formulation (norm before sub-layer) — more stable than original.
    """
    def __init__(self, d_model, n_heads):
        super().__init__()
        self.attn = MultiHeadCausalAttention(d_model, n_heads)
        self.ffn = FeedForward(d_model, D_FF)
        self.norm1 = nn.LayerNorm(d_model)
        self.norm2 = nn.LayerNorm(d_model)
    
    def forward(self, x):
        # Attention with residual
        x = x + self.attn(self.norm1(x))
        # FFN with residual
        x = x + self.ffn(self.norm2(x))
        return x


class GPT(nn.Module):
    """
    GPT-style autoregressive language model.
    Predicts the next character given all previous characters.
    """
    def __init__(self):
        super().__init__()
        # Token embeddings: each character → d_model vector
        self.token_emb = nn.Embedding(vocab_size, D_MODEL)
        # Positional embeddings: each position → d_model vector (learned)
        self.pos_emb = nn.Embedding(BLOCK_SIZE, D_MODEL)
        self.dropout = nn.Dropout(DROPOUT)
        
        # Transformer blocks
        self.blocks = nn.Sequential(*[TransformerBlock(D_MODEL, N_HEADS) for _ in range(N_LAYERS)])
        
        # Final layer norm + language model head
        self.final_norm = nn.LayerNorm(D_MODEL)
        self.lm_head = nn.Linear(D_MODEL, vocab_size, bias=False)
        
        # Weight tying: token embedding and lm_head share weights
        # (standard in LLMs — improves performance, reduces parameters)
        self.lm_head.weight = self.token_emb.weight
        
        # Initialize weights
        self.apply(self._init_weights)
    
    def _init_weights(self, module):
        if isinstance(module, nn.Linear):
            nn.init.normal_(module.weight, std=0.02)
            if module.bias is not None:
                nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, std=0.02)
    
    def forward(self, idx, targets=None):
        B, T = idx.shape
        
        # Token + position embeddings
        token_emb = self.token_emb(idx)                                    # (B, T, D)
        pos_emb = self.pos_emb(torch.arange(T, device=DEVICE))             # (T, D)
        x = self.dropout(token_emb + pos_emb)                              # (B, T, D)
        
        # Transformer blocks
        x = self.blocks(x)
        x = self.final_norm(x)
        
        # Language model head
        logits = self.lm_head(x)   # (B, T, vocab_size)
        
        if targets is None:
            return logits, None
        
        # Cross-entropy loss: predict next token at each position
        loss = F.cross_entropy(logits.view(-1, vocab_size), targets.view(-1))
        return logits, loss
    
    @torch.no_grad()
    def generate(self, idx, max_new_tokens, temperature=1.0, top_k=None):
        """
        Autoregressive generation: predict one token at a time.
        idx: (1, T) starting context
        """
        for _ in range(max_new_tokens):
            # Crop to context length
            idx_cond = idx[:, -BLOCK_SIZE:]
            
            # Forward pass
            logits, _ = self(idx_cond)
            logits = logits[:, -1, :] / temperature   # (1, vocab_size), last position
            
            # Optional top-k sampling
            if top_k is not None:
                v, _ = torch.topk(logits, min(top_k, logits.size(-1)))
                logits[logits < v[:, [-1]]] = -float('Inf')
            
            # Sample from distribution
            probs = F.softmax(logits, dim=-1)
            next_token = torch.multinomial(probs, num_samples=1)   # (1, 1)
            
            # Append to sequence
            idx = torch.cat([idx, next_token], dim=1)
        
        return idx
```

---

## Training

```python
# Initialize model
model = GPT().to(DEVICE)
n_params = sum(p.numel() for p in model.parameters())
print(f"Model parameters: {n_params:,}")
print(f"  d_model={D_MODEL}, n_heads={N_HEADS}, n_layers={N_LAYERS}")

optimizer = torch.optim.AdamW(model.parameters(), lr=LR, weight_decay=0.01)

@torch.no_grad()
def estimate_loss():
    model.eval()
    losses = {}
    for split in ['train', 'val']:
        L = torch.zeros(EVAL_STEPS)
        for k in range(EVAL_STEPS):
            xb, yb = get_batch(split)
            _, loss = model(xb, yb)
            L[k] = loss
        losses[split] = L.mean().item()
    model.train()
    return losses

# Training loop
print("\nTraining GPT...\n")
for step in range(TRAIN_STEPS):
    if step % EVAL_INTERVAL == 0:
        losses = estimate_loss()
        print(f"Step {step:5d}: train loss = {losses['train']:.4f}, val loss = {losses['val']:.4f}")
        
        # Generate sample text
        context = torch.zeros((1, 1), dtype=torch.long, device=DEVICE)
        sample = decode(model.generate(context, max_new_tokens=100, temperature=0.8)[0].tolist())
        print(f"Sample: {repr(sample[:80])}\n")
    
    xb, yb = get_batch('train')
    _, loss = model(xb, yb)
    optimizer.zero_grad()
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)   # gradient clipping
    optimizer.step()

print("\nFinal generation:")
context = torch.zeros((1, 1), dtype=torch.long, device=DEVICE)
generated = model.generate(context, max_new_tokens=500, temperature=0.8, top_k=40)
print(decode(generated[0].tolist()))
```

---

## Part 2: Visualize Attention Patterns

```python
# Hook to capture attention weights during forward pass
attention_maps = []

def hook_fn(module, input, output):
    B, T, D = input[0].shape
    qkv = module.qkv_proj(input[0])
    q, k, v = qkv.split(D, dim=2)
    n_heads = module.n_heads
    d_k = D // n_heads
    def reshape(z): return z.view(B, T, n_heads, d_k).transpose(1, 2)
    q, k, v = reshape(q), reshape(k), reshape(v)
    scores = (q @ k.transpose(-2, -1)) * (d_k ** -0.5)
    mask = torch.tril(torch.ones(T, T, device=DEVICE))
    scores = scores.masked_fill(mask == 0, float('-inf'))
    attn = F.softmax(scores, dim=-1)
    attention_maps.append(attn.detach().cpu())

# Attach hooks to first block's attention
hook = model.blocks[0].attn.register_forward_hook(hook_fn)

# Run a forward pass on a sample
sample_text = "HAMLET:\nTo be, or not to be, that is the question"
sample_encoded = torch.tensor([encode(sample_text)], dtype=torch.long, device=DEVICE)
with torch.no_grad():
    model(sample_encoded)

hook.remove()

# Visualize
attn = attention_maps[0][0]  # (n_heads, T, T)
T = len(sample_text)

fig, axes = plt.subplots(1, N_HEADS, figsize=(20, 5))
for h, ax in enumerate(axes):
    im = ax.imshow(attn[h, :T, :T], cmap='Blues', vmin=0, vmax=0.5)
    ax.set_title(f'Head {h+1}')
    ax.set_xlabel('Key position (attending to)')
    ax.set_ylabel('Query position')
    if h == 0:
        ticks = range(0, T, 5)
        ax.set_xticks(ticks)
        ax.set_xticklabels([sample_text[i] for i in ticks], fontsize=6)
    
plt.suptitle('Attention patterns: each row = what one position attends to')
plt.tight_layout()
plt.show()
```

---

## What You Should Notice

1. **The model generates Shakespeare-like text after ~2000 steps.** It learns word-level patterns from character inputs — emerging from self-attention composition.
2. **Attention patterns show specialization:** some heads attend to nearby characters (local), others to specific character types (semantic), others to the beginning of sequences.
3. **The causal mask** is the only thing making this a language model vs. a bidirectional encoder. Remove it → BERT-style encoder.
4. **Weight tying** (sharing token embedding and output weights) is a regularization trick — the model must represent tokens consistently as inputs and outputs.
5. **Training stabilizes quickly** (val loss drops within first 500 steps) then slowly improves — characteristic of transformer training dynamics.

→ Next: [[LAB_07_VAE]] — learning to generate and interpolate in latent space
