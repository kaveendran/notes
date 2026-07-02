# 12 — Graph Neural Networks: Learning on Structured Data

Parent: [[00_CURRICULUM]] | Prev: [[11_REINFORCEMENT_LEARNING]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** builds everything from zero, using biology and bioinformatics examples. Every symbol is explained *before* it is used. When you reach the **"Advanced track begins here"** divider, you'll be ready for the original, denser notes below it. Take the primer top-to-bottom — don't skip ahead.

### 1. Why you should care (bioinformatics framing)

Biology is full of **networks**: proteins that physically bind each other, genes that switch each other on and off, atoms held together by bonds inside a drug molecule. None of these fit neatly into a flat spreadsheet — the *connections themselves* carry the signal. A **Graph Neural Network (GNN)** is the one model built to learn directly on these connection maps. With it, "will this molecule bind the target?" or "what does this uncharacterized protein do?" becomes something you can predict from the network structure itself.

### 2. The biology picture (no math symbols yet)

Picture a **protein–protein interaction (PPI) network**. Each protein is a dot. Draw a line between two proteins whenever they physically interact. That picture — dots and lines — is a **graph**. The dots are called **nodes** (or vertices) and the lines are called **edges**.

Now here's an intuition biologists already have: *you are known by the company you keep.* A mystery protein that interacts with a cluster of DNA-repair proteins is probably itself involved in DNA repair. A GNN turns that intuition into math: **each node figures out what it is by looking at its neighbors**, over and over.

> [!tip] The one idea
> A **graph** = things (**nodes**) + relationships between them (**edges**).
> A **GNN** learns by having every node repeatedly update its own description by mixing in its neighbors' descriptions. That repeated "ask your neighbors, then update yourself" step is called **message passing** — and it is the whole game.

### 3. Build it from zero

**A graph is nodes + edges.**
- A **node** is a thing (a protein, an atom, a gene). We attach a **feature vector** to each node — a list of numbers describing it. An atom-node might carry `[atomic number, charge, in-a-ring?]`. These are exactly the vectors from [[01_LINEAR_ALGEBRA]].
- An **edge** is a relationship (a chemical bond, a protein interaction, "gene A regulates gene B").
- Notation: node $v$ has a feature vector $h_v$. Its **neighbors** — every node joined to it by an edge — are written $\mathcal{N}(v)$ (read "the neighborhood of $v$").

**Grids and sequences are just special graphs.** A DNA sequence is a graph where each base connects only to the base before and after it (a straight line). An image is a graph where each pixel connects to its 4 touching pixels (a regular grid). A "general graph" simply drops the requirement that connections form a neat line or grid — a protein can interact with 2 partners or 200. This is why the same idea powers text, images, and molecules.

**Message passing: the core loop.** One *round* (one **layer**) does this for every node simultaneously:

1. **Aggregate** — collect the feature vectors of all neighbors and squash them into one summary vector, e.g. by **averaging** them:
$$m_v = \text{mean}\{\, h_u : u \in \mathcal{N}(v) \,\}$$
Here $m_v$ is the "message" node $v$ received. Averaging is the simplest choice; **sum** and **max** also work (and, as we'll see, the choice affects how powerful the GNN is).

2. **Combine / update** — mix that message with the node's own old vector to produce its new vector:
$$h_v^{\text{new}} = \text{update}\big(h_v,\; m_v\big)$$
In a real GNN the update is a small neural-net layer: multiply by a learnable weight matrix and apply a nonlinearity (this is the layer machinery from [[08_DEEP_LEARNING_ARCHITECTURES]]).

Repeat for $L$ rounds. After round 1 each node knows about its **direct** neighbors; after round 2 it knows about neighbors-of-neighbors (2 hops away); after $L$ rounds it has pooled information from its whole **$L$-hop neighborhood**. That is how a signal spreads across the network — the "company you keep" intuition applied again and again.

> [!note] Superscript notation
> The advanced notes write $h_v^{(l)}$ for node $v$'s vector after $l$ rounds. The little $(l)$ in parentheses is just a **round counter**, not a power. So $h_v^{(2)}$ = "node $v$ after 2 message-passing layers."

**Three kinds of question you can ask**, once every node holds a good vector:
- **Node-level**: label each node. *What is the function of this protein?*
- **Edge-level (link prediction)**: should this edge exist? *Do these two genes regulate each other?*
- **Graph-level**: one label for the whole graph. *Is this molecule toxic?* (Pool all node vectors into a single vector, then classify.)

**Transformers are fully-connected GNNs.** In [[09_TRANSFORMERS_AND_ATTENTION]] every token looks at every other token via attention. That is *message passing on a graph where every node connects to every node*, and the aggregation is a **learned weighted average** — the attention weights say how much each neighbor matters. So a Transformer is a GNN on a *complete* graph; a plain GNN is the efficient version that only talks to real neighbors instead of everyone.

This connects to master pattern (1) **everything is a distance/similarity** (aggregation weights are similarity scores, just like the dot products in [[01_LINEAR_ALGEBRA]]) and pattern (6) **local ops compose** (stacking simple local averages builds global understanding) — see [[00_TRANSFORMATION_FRAMEWORK]].

### 4. See it — Mermaid diagrams

**A graph = nodes + edges (a tiny molecule):**

```mermaid
graph LR
    C1["C1 atom"] --- C2["C2 atom"]
    C2 --- O3["O3 atom"]
    O3 --- H4["H4 atom"]
```

**One message-passing round for a single node $v$:**

```mermaid
flowchart LR
    N1["neighbor u1<br/>feature vector"] --> AGG{{"AGGREGATE<br/>e.g. average"}}
    N2["neighbor u2<br/>feature vector"] --> AGG
    N3["neighbor u3<br/>feature vector"] --> AGG
    SELF["node v<br/>old feature"] --> COMB["COMBINE<br/>update node v"]
    AGG --> COMB
    COMB --> NEW["node v<br/>new feature"]
```

**Grids and sequences are special graphs; a Transformer is the fully-connected case:**

```mermaid
flowchart LR
    SEQ["sequence<br/>each token links to its neighbors"] --> GEN["general graph<br/>arbitrary connections"]
    GRID["grid image<br/>each pixel links to 4 neighbors"] --> GEN
    GEN --> FULL["fully connected graph<br/>every node links to every node<br/>= a Transformer"]
```

**Three task levels come from the same node vectors:**

```mermaid
flowchart TD
    G["input graph<br/>nodes plus edges"] --> MP["message passing layers<br/>each node gathers neighbors"]
    MP --> NODE["node-level<br/>label each node"]
    MP --> EDGE["edge-level<br/>does an edge belong here"]
    MP --> GRAPH["graph-level<br/>one label per whole graph"]
```

### 5. Worked by hand (tiny numbers)

Take a 4-atom molecule as a graph. Bonds (edges): C1–C2, C2–O3, O3–H4 (a chain). Give each atom **one** feature number (say a partial charge):

$$h = [\,C1{=}0.0,\; C2{=}0.1,\; O3{=}{-}0.4,\; H4{=}0.3\,]$$

Do **one** message-passing round where each node becomes the **average of itself and its neighbors** (averaging over self + neighbors is the classic GCN choice — the self-loop keeps a node's own info):

- **C1** neighbors {C1, C2}: $(0.0 + 0.1)/2 = 0.05$
- **C2** neighbors {C2, C1, O3}: $(0.1 + 0.0 - 0.4)/3 = -0.10$
- **O3** neighbors {O3, C2, H4}: $(-0.4 + 0.1 + 0.3)/3 = 0.00$
- **H4** neighbors {H4, O3}: $(0.3 - 0.4)/2 = -0.05$

New features: $[0.05,\, -0.10,\, 0.00,\, -0.05]$. Notice C2 (the hub touching the electronegative O3) got pulled negative — information *flowed along the bonds*. Run a second round and O3's influence would reach C1, which is only connected to O3 through C2 (2 hops). That is message passing.

### 6. Run it in Python

```python
import numpy as np

# Tiny molecule as a graph: 4 atoms (nodes), a chain of bonds (edges)
# Atoms:  C1, C2, O3, H4     Bonds: C1-C2, C2-O3, O3-H4
# One feature per atom (e.g. a partial charge)
h = np.array([0.0, 0.1, -0.4, 0.3])

# Adjacency matrix: A[i, j] = 1 if atoms i and j are bonded
A = np.array([
    [0, 1, 0, 0],   # C1 - C2
    [1, 0, 1, 0],   # C2 - C1, O3
    [0, 1, 0, 1],   # O3 - C2, H4
    [0, 0, 1, 0],   # H4 - O3
], dtype=float)

# One message-passing round = average of self + neighbors
A_self = A + np.eye(4)          # add self-loops so a node keeps its own value
deg    = A_self.sum(axis=1)     # how many values each node averages over
h_new  = (A_self @ h) / deg     # mean-aggregate  (matrix multiply = the whole round!)

print("before:", h)
print("after :", np.round(h_new, 3))   # [ 0.05 -0.1   0.   -0.05]  matches the hand calc
```

Run it: the whole message-passing round is a single matrix multiply, `A_self @ h`, then divide by degree. That is why GNNs are just linear algebra ([[01_LINEAR_ALGEBRA]]) with a neural-net layer wrapped around each round.

### 7. 🔗 How this connects

- **← Prerequisites:** [[01_LINEAR_ALGEBRA]] (nodes are vectors; aggregation is a matrix multiply), [[08_DEEP_LEARNING_ARCHITECTURES]] (each GNN layer is a neural-net layer: weights + nonlinearity), [[09_TRANSFORMERS_AND_ATTENTION]] (attention = a GNN on a fully-connected graph).
- **→ Used next in:** [[13_PRODUCTION_ML]] — a trained GNN (e.g. a molecular-property predictor) still has to be deployed, versioned, and monitored like any other model.
- **⭐ Master patterns:** (1) **everything is a distance/similarity** (aggregation weights are similarities) and (6) **local ops compose** (repeated local averaging builds global structure) — see [[00_TRANSFORMATION_FRAMEWORK]].
- **🧪 Lab:** [[LABS/LAB_09_GNN_NODE_CLASSIFICATION]] — classify the nodes of a real graph with a GNN.

### 8. ✅ Check yourself

> [!question] Q1
> In a protein–protein interaction graph, what are the **nodes** and what are the **edges**?
> > [!success]- Answer
> > Nodes = proteins. Edges = "these two proteins physically interact." A GNN would then let each protein learn its role from the proteins it binds.

> [!question] Q2
> Node $v$ has feature $2$. Its two neighbors have features $4$ and $6$. What is the aggregated message using **mean over neighbors only**? And using **mean over self + neighbors**?
> > [!success]- Answer
> > Neighbors only: $(4+6)/2 = 5$. Self + neighbors: $(2+4+6)/3 = 4$. The self-loop version keeps some of the node's own information.

> [!question] Q3
> Why is a Transformer called a "fully-connected GNN"?
> > [!success]- Answer
> > Attention lets every token attend to every other token — a graph where every node connects to every node. Message passing with learned weighted averaging *is* attention. A plain GNN is the sparse version that only aggregates from real neighbors.

> [!question] Q4
> Label each as **node-level**, **edge-level**, or **graph-level**: (a) predict whether a molecule is toxic; (b) predict an uncharacterized protein's function; (c) predict whether two genes regulate each other.
> > [!success]- Answer
> > (a) graph-level (one label for the whole molecule), (b) node-level (a label per protein), (c) edge-level / link prediction (does an edge belong between the two genes?).

> [!question] Q5
> Why does stacking *too many* message-passing layers hurt (the "over-smoothing" trap)?
> > [!success]- Answer
> > After $L$ rounds each node has averaged in its whole $L$-hop neighborhood. Push $L$ too high and every node ends up averaging (nearly) the entire graph, so all node vectors converge to the same thing and become indistinguishable. Practical GNNs use only 2–4 layers.

### 9. 🌉 Bridge into the advanced notes

You now have the intuition. The original notes below use compact notation — here's your decoder so nothing looks foreign:

| Advanced notation | What it means (primer words) |
|---|---|
| $\mathcal{N}(v)$ | the set of neighbors of node $v$ |
| $h_v^{(l)}$ | node $v$'s feature vector after $l$ rounds (layers) |
| AGGREGATE / COMBINE | gather neighbor features (avg/sum/max), then update the node |
| $\tilde{A} = A + I$ | adjacency matrix with self-loops added |
| $\tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}$ | normalize so high-degree nodes don't dominate the average |
| $W^{(l)}$ | learnable weight matrix at layer $l$ |
| $\alpha_{vu}$ | attention weight: how much node $v$ listens to neighbor $u$ (GAT) |
| 1-WL test | a graph-coloring test that bounds how much any GNN can tell apart |

> [!note] Ready
> Everything from the divider down is the original, denser treatment (GCN, GAT, GraphSAGE, Weisfeiler-Leman expressivity, scalability). You have the foundation to follow it now.

---
### ⏭️ Advanced track begins here
---

> **Core Insight**: Message passing = aggregating evidence from neighbors. A GNN is just a CNN for graphs — instead of "aggregate nearby pixels," it does "aggregate connected nodes." Transformers are the special case where every node is connected to every other node (full graph = full attention).

---

## Theory

### Why Graphs?

Most real-world data has relational structure that tabular features miss:

```
Molecules:       atoms = nodes, bonds = edges
Knowledge graphs: entities = nodes, relations = edges
Social networks: people = nodes, friendships = edges
Citation networks: papers = nodes, citations = edges
Code:            functions = nodes, calls = edges
Spatial data:    locations = nodes, proximity = edges
```

A standard neural network treats each sample independently. A GNN lets nodes **share information with their neighbors** — exploiting the graph structure as an inductive bias.

---

### The Message Passing Framework (MPNN)

**General paradigm**: at each layer, each node aggregates messages from its neighbors.

```
Layer l update:
  mᵥ⁽ˡ⁾ = AGGREGATE({hᵤ⁽ˡ⁾ : u ∈ N(v)})        (messages from neighbors)
  hᵥ⁽ˡ⁺¹⁾ = COMBINE(hᵥ⁽ˡ⁾, mᵥ⁽ˡ⁾)             (update own representation)

After L layers: hᵥ encodes information from L-hop neighborhood
```

Different architectures = different choices of AGGREGATE and COMBINE.

---

### Graph Convolutional Network (GCN)

Kipf & Welling, 2017 — the foundational GNN:

```
H⁽ˡ⁺¹⁾ = σ(D̃⁻¹/² Ã D̃⁻¹/² H⁽ˡ⁾ W⁽ˡ⁾)

Ã = A + I        (adjacency + self-loops)
D̃ = degree matrix of Ã
D̃⁻¹/² Ã D̃⁻¹/²  = symmetric normalization (prevents scale explosion)
W = learnable weight matrix
σ = non-linearity

Per-node update:
  hᵥ⁽ˡ⁺¹⁾ = σ(W · mean(hᵤ⁽ˡ⁾ for u ∈ N(v) ∪ {v}) / deg(v))

= weighted average of neighbor features, then linear transform + activation
```

**Limitation of GCN**: fixed normalized mean aggregation — can't learn which neighbors matter more.

---

### Graph Attention Network (GAT)

GAT (Veličković et al., 2018) — learns neighbor weights via attention:

```
Attention coefficient:
  eᵥᵤ = LeakyReLU(aᵀ [Whᵥ || Whᵤ])    (concat features, dot with attention vector)
  αᵥᵤ = softmax_u(eᵥᵤ) = exp(eᵥᵤ) / Σ_{k∈N(v)} exp(eᵥₖ)

Update:
  hᵥ' = σ(Σ_{u∈N(v)} αᵥᵤ W hᵤ)

Multi-head: compute K attention heads, concatenate or average
```

Connection to [[09_TRANSFORMERS_AND_ATTENTION]]: GAT on a full graph (every node connected to every other) = self-attention. **Transformers are a special case of GNNs.**

---

### GraphSAGE: Inductive Learning

GCN and GAT are transductive — they need the full graph at training time. GraphSAGE (Hamilton et al., 2017) is inductive: it learns an AGGREGATION FUNCTION that works on new nodes.

```
hᵥ⁽ˡ⁾ = σ(W · CONCAT(hᵥ⁽ˡ⁻¹⁾, AGGREGATE({hᵤ⁽ˡ⁻¹⁾ : u ∈ N(v)})))

AGGREGATE options:
  Mean:   average neighbor features
  Max:    element-wise max
  LSTM:   sequential aggregation (note: not order-invariant!)

Training: sample fixed-size neighborhoods (not all neighbors — scalability)
```

---

### Expressive Power: The Weisfeiler-Leman Test

**How powerful are GNNs? When do two different graphs get the same representation?**

```
1-WL test (Weisfeiler-Leman graph isomorphism test):
  1. Assign color to each node (initial label)
  2. Update: color(v) = hash(color(v), multiset{color(u): u ∈ N(v)})
  3. Repeat; if color distributions match → graphs MAY be isomorphic

Key result (Xu et al., 2019):
  Standard GNNs are at most as powerful as 1-WL.
  If 1-WL can't distinguish two graphs, no standard GNN can either.
  
Failure cases:
  1-WL can't distinguish regular graphs (all nodes have same degree)
  → GNNs can't tell a 3-node cycle from a 4-node cycle!

GIN (Graph Isomorphism Network): achieves 1-WL expressivity with sum aggregation
  hᵥ = MLP((1+ε) hᵥ + Σ_{u∈N(v)} hᵤ)
  Sum (not mean or max) preserves multiset structure → more expressive
```

---

### Tasks on Graphs

```
Node classification:  predict label for each node (semi-supervised)
  Example: predict category of paper in citation network

Link prediction:      predict whether an edge should exist
  Example: recommend friends, knowledge graph completion

Graph classification: predict label for entire graph
  Example: molecular property prediction, toxic/non-toxic

Applications:
  Drug discovery (molecular property prediction): SchNet, MPNN
  Recommendation systems: PinSage (GraphSAGE on Pinterest)
  Fraud detection: dynamic graph anomaly detection
  Traffic prediction: spatial-temporal GNNs
  Protein structure (AlphaFold2): uses geometry-aware GNN + attention
```

---

### Scalability: The Neighborhood Explosion Problem

```
Problem: L layers → each node aggregates from L-hop neighborhood
  1-hop: k neighbors
  2-hop: k² neighbors
  L-hop: kᴸ neighbors (grows exponentially)

For large graphs (millions of nodes): this is infeasible

Solutions:
  GraphSAGE: sample fixed K neighbors per layer
  ClusterGCN: partition graph into clusters, train on subgraphs
  SIGN: pre-compute diffusion operators, avoid sampling
  Graph transformers: sparse attention (not all pairs)
```

---

## GNN vs. Other Architectures

```
Data structure         →  Best architecture
Grids (images)         →  CNN (or Vision Transformer)
Sequences (text)       →  Transformer
General graphs         →  GNN
Fully-connected graphs →  Transformer (= GNN with full adjacency)
Trees                  →  Tree-LSTM or recursive GNN
Molecular graphs       →  MPNN (message passing neural network)
```

The transformer is strictly more general than a GNN (full attention = full graph). But for sparse graphs, GNNs are more efficient because they only aggregate from actual neighbors.

---

## Lab Exercises

**Exercise 1**: Implement a GCN layer from scratch.
```python
import numpy as np

def gcn_layer(H, A, W):
    """
    H: (N, d) node features
    A: (N, N) adjacency matrix
    W: (d, d_out) weight matrix
    """
    N = A.shape[0]
    
    # Add self-loops
    A_tilde = A + np.eye(N)
    
    # Compute degree matrix and normalize
    D = np.diag(A_tilde.sum(axis=1))
    D_inv_sqrt = np.diag(1.0 / np.sqrt(np.diag(D)))
    
    # Symmetric normalization: D^{-1/2} A D^{-1/2}
    A_norm = D_inv_sqrt @ A_tilde @ D_inv_sqrt
    
    # GCN update: σ(A_norm H W)
    out = np.maximum(0, A_norm @ H @ W)  # ReLU
    return out

# Karate Club graph (34 nodes, 78 edges)
from sklearn.datasets import make_classification
import numpy as np

N = 10
A = np.random.randint(0, 2, (N, N))  # random adjacency
A = ((A + A.T) > 0).astype(float)    # symmetric, no self-loops
H = np.random.randn(N, 8)            # 8-dimensional features
W = np.random.randn(8, 4) * 0.1      # project to 4 dims

H_out = gcn_layer(H, A, W)
print(f"Output shape: {H_out.shape}")  # (10, 4)
```

**Exercise 2**: Node classification with PyTorch Geometric.
```python
import torch
import torch.nn.functional as F
from torch_geometric.nn import GCNConv
from torch_geometric.datasets import Planetoid

dataset = Planetoid(root='/tmp/Cora', name='Cora')
data = dataset[0]

class GCN(torch.nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = GCNConv(dataset.num_features, 16)
        self.conv2 = GCNConv(16, dataset.num_classes)
    
    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = F.relu(self.conv1(x, edge_index))
        x = F.dropout(x, p=0.5, training=self.training)
        return F.log_softmax(self.conv2(x, edge_index), dim=1)

model = GCN()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01, weight_decay=5e-4)

for epoch in range(200):
    model.train()
    optimizer.zero_grad()
    out = model(data)
    loss = F.nll_loss(out[data.train_mask], data.y[data.train_mask])
    loss.backward()
    optimizer.step()

model.eval()
pred = model(data).argmax(dim=1)
acc = (pred[data.test_mask] == data.y[data.test_mask]).float().mean()
print(f'Test accuracy: {acc:.2%}')   # ~81%
```

---

## Gotchas / Traps

- **Over-smoothing**: with too many GNN layers, all node representations converge to the same vector (every node's neighborhood covers the whole graph). Practical limit: 2-4 layers.
- **Directed vs undirected**: many GNN formulations assume undirected graphs. For directed graphs (citation networks, DAGs), be explicit about message direction.
- **Disconnected graphs**: nodes in different components never exchange information regardless of layers. Graph-level tasks may need a "virtual super-node" connected to all.
- **Feature normalization matters** as much as in standard ML. Node degrees can vary by 1000×.
- **Link prediction leakage**: the edges you're trying to predict cannot be in the input graph during training. Use disjoint splits for edges.

## Resources

- Hamilton — [Graph Representation Learning Book (free)](https://www.cs.mcgill.ca/~wlh/grl_book/)
- [Stanford CS224W: Graph ML](http://web.stanford.edu/class/cs224w/)
- [PyTorch Geometric documentation](https://pytorch-geometric.readthedocs.io/)
- [How Powerful are Graph Neural Networks? (Xu et al., 2019)](https://arxiv.org/abs/1810.00826)

## Next

→ [[13_PRODUCTION_ML]] — getting ML systems to actually work in the real world
