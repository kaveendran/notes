# 09 — Transformers and Attention: The Current Paradigm

Parent: [[00_CURRICULUM]] | Prev: [[08_DEEP_LEARNING_ARCHITECTURES]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Protein language models like **ESM** and the folding engine in **AlphaFold**, plus modern DNA models, are all **transformers**. Their superpower is letting every amino acid in a protein "look at" every other amino acid directly — so a residue can be shaped by a partner that folds next to it even if it sits 200 positions away in the chain. The sequence models from [[08_DEEP_LEARNING_ARCHITECTURES]] struggle with that long-range link; **attention** solves it, and it does so *in parallel*, which is why these models scale to billions of parameters. Understand attention and the entire modern era of protein/DNA foundation models stops being magic.

### 2. The biology picture (no math symbols yet)

Imagine each amino acid in a protein wants to ask the rest of the chain a question: *"Who here is relevant to me?"* A cysteine might be asking *"where's my disulfide-bond partner?"* Every other position answers with a name-tag describing what it is, and the asker pays most attention to the position whose tag best matches its question. It then updates itself by pulling in information from the positions it cared about most.

That's **attention**: a content-based lookup. Not "the neighbor two to my left" (that's a CNN's fixed window) but "whoever *matches* what I'm looking for, wherever they are."

> [!tip] The one idea
> Attention is a **soft, learned database lookup**. Each item builds a **query** (what it wants), every item offers a **key** (what it is) and a **value** (what it carries). Match query to keys by **similarity** (a dot product from [[01_LINEAR_ALGEBRA]]), turn the scores into weights, and return a weighted blend of the values. That's the whole mechanism.

### 3. Build it from zero

**Three roles for every position.** For each item in the sequence we compute three vectors:
- **Query** $q$ — what this position is looking for.
- **Key** $k$ — a label advertising what this position offers.
- **Value** $v$ — the actual content this position will hand over.

**Step 1 — score by similarity.** How relevant is position $j$ to position $i$? Take the **dot product** of $i$'s query with $j$'s key:
$$\text{score}_{ij} = q_i \cdot k_j$$
A big dot product means the query and key point the same way, so position $j$ is highly relevant. This is *exactly* the "dot product = similarity" idea from [[01_LINEAR_ALGEBRA]] (master pattern (1), everything is a distance).

**Step 2 — scale.** For keys of dimension $d$, raw dot products can get large and make the next step too "spiky", so we divide by $\sqrt{d}$:
$$\frac{q_i \cdot k_j}{\sqrt{d}}$$

**Step 3 — softmax into weights.** Turn the scores for query $i$ (against all keys) into positive weights that sum to 1:
$$\alpha_{ij} = \text{softmax}_j\!\left(\frac{q_i \cdot k_j}{\sqrt{d}}\right)$$
Now $\alpha_{ij}$ reads as "the fraction of attention position $i$ pays to position $j$." (Softmax turns arbitrary scores into a probability-like distribution — see [[07_NEURAL_NETWORKS_FROM_SCRATCH]].)

**Step 4 — weighted sum of values.** The new representation of position $i$ is the blend of everyone's values, weighted by how much it attended to them:
$$\text{out}_i = \sum_j \alpha_{ij}\, v_j$$

Stack all positions together and this is the famous one-liner:
$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d}}\right)V$$
where $Q,K,V$ just stack the per-position queries, keys, and values into matrices (rows = positions).

**Self-attention** means $Q$, $K$, and $V$ all come from the *same* sequence (the protein looking at itself). Because every position can attend to every other, a residue at position 5 can be directly influenced by position 205 — **long-range dependencies in one step**.

**Multi-head attention** runs several attentions in parallel, each with its own learned $q,k,v$ projections. One head might learn "hydrophobic contacts," another "backbone neighbors," another "charge pairing." Concatenate their outputs. Different heads capture different relationship types, discovered automatically.

**Positional encoding.** Attention itself is orderless — scramble the residues and the math gives the same answer (it's a *set* operation). But `MKT` is not `TKM`. So we **add** a position signal to each item's vector before attention, tagging "I am residue 1, 2, 3…". Now order matters again.

**Why it beats RNNs.** An RNN ([[08_DEEP_LEARNING_ARCHITECTURES]]) passes information hop-by-hop along the chain, so distant positions are far apart and early signal fades; it also must process positions one after another. Attention connects any two positions **directly** (constant path length) and scores **all pairs at once** (parallel on a GPU). The cost: comparing all pairs is $O(n^2)$ work — the price of looking everywhere.

### 4. See it — Mermaid diagrams

**One query, scored against all keys, blends the values:**

```mermaid
flowchart LR
    Qi["Query from residue i<br/>what am I looking for"] --> S["Dot product with every key<br/>similarity scores"]
    K["Keys from all residues"] --> S
    S --> A["Softmax<br/>attention weights sum to 1"]
    A --> O["Weighted sum of values<br/>new representation of residue i"]
    V["Values from all residues"] --> O
```

**Self-attention lets every position look at every other:**

```mermaid
flowchart TD
    R1["Residue 1"] --> R3["Residue 3"]
    R2["Residue 2"] --> R3
    R4["Residue 4"] --> R3
    R5["Residue 200<br/>far away partner"] --> R3
    R3 --> U["Residue 3 updates itself<br/>from whoever it attended to"]
```

**Attention versus a fixed convolution window:**

```mermaid
flowchart LR
    C["CNN filter<br/>only sees a fixed nearby window"] --> L["Misses long-range partners"]
    AT["Attention<br/>content-based lookup anywhere"] --> LR2["Links distant residues directly"]
```

### 5. Worked by hand (tiny numbers)

Three residues, each already turned into a tiny 2D vector. We use the vectors themselves as $q$, $k$, and $v$ (so query = key = value here, to keep it simple), and compute what **residue 1 attends to**.

$$v_1=[1,0],\quad v_2=[1,0],\quad v_3=[0,1]$$

Query is $q_1=[1,0]$. Score against each key by dot product:
- vs $k_1=[1,0]$: $1\cdot1+0\cdot0 = 1$
- vs $k_2=[1,0]$: $1$
- vs $k_3=[0,1]$: $0$

Scores $=[1,\ 1,\ 0]$. Softmax them (using $e^1\approx2.718,\ e^0=1$):
$$\alpha = \left[\frac{2.718}{2.718+2.718+1},\ \frac{2.718}{6.436},\ \frac{1}{6.436}\right] \approx [0.42,\ 0.42,\ 0.16]$$

Weighted sum of values:
$$\text{out}_1 = 0.42\,[1,0] + 0.42\,[1,0] + 0.16\,[0,1] = [0.84,\ 0.16]$$

Residue 1 pulled mostly from residues 1 and 2 (which "look like it") and barely from residue 3. It has blended in evidence from its most similar partners — exactly what we wanted. (We skipped the $\sqrt{d}$ scaling here since $d=2$ is tiny; the Python cell puts it back.)

### 6. Run it in Python

```python
import numpy as np

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)      # numerical stability
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

# 3 residues as 2D vectors; use them as Q, K, and V (self-attention)
X = np.array([
    [1., 0.],   # residue 1
    [1., 0.],   # residue 2
    [0., 1.],   # residue 3 (different)
])
Q = K = V = X
d = Q.shape[-1]

scores  = Q @ K.T / np.sqrt(d)     # all-pairs similarity, scaled
weights = softmax(scores)          # each row sums to 1
out     = weights @ V              # weighted blend of values

print("attention weights:\n", weights.round(2))
print("row sums (should be 1):", weights.sum(axis=1))
print("output:\n", out.round(2))
# Residues 1 & 2 attend mostly to each other; residue 3 mostly to itself.
```

Run it. Similar residues attend to each other; the different one keeps to itself — you just performed a content-based lookup with a dot product and a softmax. That is a transformer's beating heart.

### 7. 🔗 How this connects

- **← Prerequisite:** [[01_LINEAR_ALGEBRA]] (attention scoring **is** the dot-product similarity), and [[08_DEEP_LEARNING_ARCHITECTURES]] (attention replaces the CNN's fixed window and the RNN's hop-by-hop memory).
- **→ Used next in:** [[12_GRAPH_NEURAL_NETWORKS]] (attention is message-passing where the "graph" is fully connected — every token linked to every token), and [[13_PRODUCTION_ML]] (serving these models: the KV-cache and $O(n^2)$ cost become real engineering concerns).
- **⭐ Master patterns:** (1) **everything is a distance** — attention ranks relevance by dot-product similarity; and (6) **local operations compose** — stacked attention layers build global understanding. See [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_06_MINITRANSFORMER]] — build scaled dot-product attention, multi-head, and a tiny working transformer.

### 8. ✅ Check yourself

> [!question] Q1
> In attention, what are the query, key, and value, in one line each?
> > [!success]- Answer
> > **Query** = what a position is looking for. **Key** = a label of what each position offers. **Value** = the content each position hands over if attended to.

> [!question] Q2
> Why do we use a **dot product** between query and key, and what does a large value mean?
> > [!success]- Answer
> > The dot product measures **similarity/alignment** (from [[01_LINEAR_ALGEBRA]]). A large value means the query and key point the same way, so that position is highly relevant and earns a high attention weight.

> [!question] Q3
> A query and key are $q=[2,0]$ and $k=[2,0]$, with key dimension $d=4$. What is the scaled score $q\cdot k/\sqrt{d}$?
> > [!success]- Answer
> > $q\cdot k = 2\cdot2 + 0\cdot0 = 4$. Scaled: $4/\sqrt{4} = 4/2 = 2$.

> [!question] Q4
> Give two reasons attention beats an RNN for long proteins.
> > [!success]- Answer
> > (1) It connects any two positions **directly** (constant path, so early signal doesn't fade over distance). (2) It scores **all pairs in parallel** instead of stepping through the sequence one residue at a time.

> [!question] Q5
> Self-attention alone cannot tell `MKT` from `TKM`. Why, and what fixes it?
> > [!success]- Answer
> > Self-attention is a **set operation** (permutation-equivariant), so it ignores order. **Positional encoding** — adding a position signal to each item's vector before attention — restores order information.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $\text{softmax}(QK^\top/\sqrt{d_k})V$ | score all query-key pairs, normalize to weights, blend the values |
| $Q=XW_Q,\ K=XW_K,\ V=XW_V$ | learned projections turning each token into its query, key, value |
| self-attention | $Q,K,V$ all come from the same sequence (it looks at itself) |
| multi-head | several attentions in parallel, then concatenated |
| $O(n^2)$ | the cost of comparing every position with every other |
| causal mask | hide future tokens so a position sees only the past (GPT-style) |
| positional encoding / RoPE | the added signal that tells attention the order of positions |
| KV cache | reuse past keys and values during generation to avoid recompute |

> [!note] Ready
> Everything from the divider down is the original, denser treatment. It goes further (multi-head math, encoder/decoder variants, scaling laws, efficient attention). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Attention is differentiable, content-based memory retrieval. A transformer is a stack of attention layers that allow every position to look at every other position. This single mechanism, applied deeply, has replaced CNNs, RNNs, and most specialized architectures.

---

## Theory

### The Attention Mechanism: Core Idea

**Problem with RNNs**: information from early in the sequence must pass through every hidden state. By the time it reaches the output, it may be diluted or lost.

**Attention solution**: at every step, directly retrieve any information from the entire input.

**The library analogy:**
```
Query  (Q) = what you're looking for
Keys   (K) = index labels on each "book" (input position)
Values (V) = the actual content of each "book"

Attention output = weighted sum of values
  where weights = similarity between query and each key
```

```
Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V

Steps:
1. QKᵀ = dot products between query and all keys (similarity scores)
2. /√d_k = scale to prevent softmax saturation (d_k = key dimension)
3. softmax = normalize to probabilities (attention weights α)
4. · V = weighted sum of values

Output: a context vector — a mix of all values, weighted by relevance to the query
```

---

### Self-Attention: Looking at Yourself

In a transformer, Q, K, V all come from the SAME sequence:

```
X = input sequence (n tokens × d_model)

Q = XWQ    (W are learned projections)
K = XWK
V = XWV

Self-attention output = softmax(QKᵀ/√d_k) · V

Every token computes a query, acts as a key, and contributes a value.
Every token attends to every other token.

This is O(n²) in sequence length — the key computational bottleneck.
```

**What does self-attention learn?**
- Syntactic structure (subject-verb agreement, coreference)
- Semantic relationships (word meanings in context)
- Long-range dependencies (pronoun referring to entity 100 tokens back)

---

### Multi-Head Attention: Multiple Perspectives

One attention head captures one type of relationship. Multiple heads capture multiple:

```
head_i = Attention(XWiQ, XWiK, XWiV)    (i = 1, ..., h)

MultiHead(X) = Concat(head_1, ..., head_h) · Wo

h = 8 or 16 typical heads
Each head attends to different aspects of the input
```

After training, different heads specialize:
- Head 1: attends to previous token
- Head 2: attends to beginning of sentence
- Head 3: attends to matching brackets
- Head 4: semantic similarity
(These are real patterns observed in GPT-2)

---

### Positional Encoding: Injecting Order

Self-attention has no notion of order — it's a SET operation (permutation-equivariant). We must explicitly add position information.

**Sinusoidal encoding** (original transformer):
```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))

Properties:
- Each position has a unique encoding
- Relative positions have consistent relationship
- Can extrapolate to longer sequences than seen at training
```

**Learned positional encoding**: just learn a separate embedding per position.
Used in: BERT, GPT-2

**Rotary Position Embedding (RoPE)**: encode position as a rotation in embedding space.
Used in: GPT-NeoX, LLaMA, Gemma — current state of the art.

---

### The Transformer Block

```
    Input X
       |
   ┌───▼─────────────────────┐
   │  Multi-Head Attention    │
   └───────────────┬─────────┘
       +            │   (skip connection)
   ┌───▼─────────────────────┐
   │     Layer Norm           │
   └───────────────┬─────────┘
       |
   ┌───▼─────────────────────┐
   │  Feed-Forward Network    │  (2 linear layers + GELU)
   │  FFN(x) = GELU(xW₁+b₁)W₂+b₂  │
   └───────────────┬─────────┘
       +            │   (skip connection)
   ┌───▼─────────────────────┐
   │     Layer Norm           │
   └───────────────┬─────────┘
       Output X'
```

**Why two sub-blocks?**
- Attention: mixes information *across* positions (communication)
- FFN: processes each position *independently* (computation)
The FFN is where most of the model's "knowledge" is stored (key-value memory).

---

### Encoder vs Decoder

**Encoder** (BERT-style):
```
Bidirectional: every token attends to all others
Use for: classification, feature extraction, embeddings
Pre-training: Masked Language Model (MLM) — predict masked tokens
```

**Decoder** (GPT-style):
```
Causal (autoregressive): each token attends only to previous tokens
Mask: upper triangle of attention matrix = -∞ before softmax
Use for: generation, language modeling
Pre-training: next-token prediction
```

**Encoder-Decoder** (original transformer, T5):
```
Encoder: process input sequence (bidirectional)
Decoder: generate output sequence (causal + cross-attention to encoder)
Cross-attention: decoder queries, encoder keys and values
Use for: translation, summarization, seq2seq tasks
```

---

### Scaling Laws

Empirical discovery (Kaplan et al., 2020):

```
Test loss ∝ (1/N)^αN + (1/D)^αD + (1/C)^αC

N = model parameters
D = training tokens
C = compute budget

αN ≈ 0.076, αD ≈ 0.095 (Chinchilla scaling laws)

Implication: for a fixed compute budget,
  N and D should scale EQUALLY.
  Training GPT-3 (175B params, 300B tokens) was suboptimal.
  Chinchilla (70B params, 1.4T tokens) performs better.
```

This is why models like LLaMA-2 (smaller model, more tokens) beat GPT-3.

---

### Efficient Attention

Standard attention is O(n²) in memory and compute.

```
FlashAttention (Dao et al., 2022):
  - Reorders computation to avoid materializing full n×n matrix
  - Same result, O(n) memory, 3-4× faster on hardware
  - Standard in all modern transformer implementations

Sparse attention: attend only to nearby tokens + global tokens
  - Longformer, BigBird: O(n) attention for long sequences

Linear attention: approximate softmax attention in O(n)
  - Trade accuracy for speed, less commonly used
```

---

## Lab Exercises

**Exercise 1**: Implement scaled dot-product attention from scratch.
```python
import numpy as np

def scaled_dot_product_attention(Q, K, V, mask=None):
    """
    Q, K, V: (seq_len, d_k) or (batch, heads, seq_len, d_k)
    """
    d_k = Q.shape[-1]
    
    # Step 1: similarity scores
    scores = Q @ K.swapaxes(-2, -1) / np.sqrt(d_k)   # (..., seq_len, seq_len)
    
    # Step 2: apply mask (for causal attention)
    if mask is not None:
        scores = np.where(mask, scores, -1e9)
    
    # Step 3: softmax
    scores = scores - scores.max(axis=-1, keepdims=True)  # numerical stability
    attn_weights = np.exp(scores) / np.exp(scores).sum(axis=-1, keepdims=True)
    
    # Step 4: weighted sum of values
    output = attn_weights @ V
    return output, attn_weights

# Test
np.random.seed(42)
seq_len, d_k = 5, 8
Q = np.random.randn(seq_len, d_k)
K = np.random.randn(seq_len, d_k)
V = np.random.randn(seq_len, d_k)

output, weights = scaled_dot_product_attention(Q, K, V)
print(f"Output: {output.shape}, Weights: {weights.shape}")
print(f"Attention weights (should sum to 1): {weights.sum(axis=-1)}")

# Causal mask (lower triangular)
causal_mask = np.tril(np.ones((seq_len, seq_len), dtype=bool))
output_causal, weights_causal = scaled_dot_product_attention(Q, K, V, causal_mask)
print(f"Causal attention weights (upper triangle should be ~0):\n{weights_causal.round(3)}")
```

**Exercise 2**: Build a minimal character-level transformer (see also Lab 06).
```python
import numpy as np

class MultiHeadAttention:
    def __init__(self, d_model, n_heads):
        assert d_model % n_heads == 0
        self.n_heads = n_heads
        self.d_k = d_model // n_heads
        d = d_model
        self.Wq = np.random.randn(d, d) * 0.01
        self.Wk = np.random.randn(d, d) * 0.01
        self.Wv = np.random.randn(d, d) * 0.01
        self.Wo = np.random.randn(d, d) * 0.01
    
    def forward(self, x, mask=None):
        B, T, d = x.shape
        h, dk = self.n_heads, self.d_k
        
        Q = (x @ self.Wq).reshape(B, T, h, dk).transpose(0, 2, 1, 3)
        K = (x @ self.Wk).reshape(B, T, h, dk).transpose(0, 2, 1, 3)
        V = (x @ self.Wv).reshape(B, T, h, dk).transpose(0, 2, 1, 3)
        
        scores = Q @ K.transpose(0, 1, 3, 2) / np.sqrt(dk)
        if mask is not None:
            scores = np.where(mask, scores, -1e9)
        
        attn = np.exp(scores - scores.max(-1, keepdims=True))
        attn = attn / attn.sum(-1, keepdims=True)
        
        out = (attn @ V).transpose(0, 2, 1, 3).reshape(B, T, d)
        return out @ self.Wo

mha = MultiHeadAttention(d_model=32, n_heads=4)
x = np.random.randn(2, 10, 32)  # (batch=2, seq_len=10, d_model=32)
out = mha.forward(x)
print(f"Output shape: {out.shape}")
```

---

## Gotchas / Traps

- **Attention is permutation-equivariant without positional encoding.** Removing PE makes the model treat "cat sat on mat" same as "mat on sat cat."
- **Softmax saturation at large d_k.** The 1/√d_k scaling was the key fix in the original paper. Without it, all gradient flows to a single head.
- **Post-norm vs pre-norm.** Original paper uses post-norm (LayerNorm after addition). Modern models use pre-norm (LayerNorm before attention) — more stable training, easier to scale.
- **KV cache at inference.** In autoregressive generation, keys and values for past tokens don't change — cache them to avoid recomputation. Critical for inference efficiency.
- **The FFN in transformers** has 4× expansion (d_model → 4·d_model → d_model). This creates a "key-value memory" where the first layer encodes keys and the second retrieves values.

## Resources

- [Attention Is All You Need (Vaswani et al., 2017)](https://arxiv.org/abs/1706.03762) ← read the original
- [Andrej Karpathy — Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) ← highest ROI video for this module
- [Jay Alammar — The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Anthropic — In-Context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)

## Next

→ [[10_PROBABILISTIC_ML]] — maintaining uncertainty and learning distributions, not just predictions
