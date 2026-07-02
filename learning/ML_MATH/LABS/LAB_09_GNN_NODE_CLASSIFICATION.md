# LAB 09 — GNN Node Classification: Karate Club + Cora Citation Network

Parent: [[../00_CURRICULUM]] | Theory: [[../12_GRAPH_NEURAL_NETWORKS]]

## 🧬 START HERE (Beginner Primer)

> [!info] How to read this note
> This green **primer** rebuilds the lab from zero through a biology lens — a gene or protein **interaction network**. Every symbol is explained *before* it is used. Work straight down; when you reach the **"Advanced track begins here"** divider you'll be ready for the original lab code below it. Don't skip ahead.

### 1. Why you should care (what you'll build + bio framing)

You will build a **Graph Convolutional Network (GCN)** that labels a node by *listening to its neighbors*. The lab uses a friendship graph (Zachary's Karate Club) and a citation graph (Cora) — but treat these as **stand-ins for a protein–protein interaction (PPI) network or a gene-regulatory network**. Given a handful of genes with known function, you'll predict the function of the rest **from who they interact with**. That is exactly how "guilt by association" annotation works in bioinformatics: an unknown protein sitting in a cluster of DNA-repair proteins is probably a DNA-repair protein too.

### 2. The biology picture (no symbols)

Picture a **PPI network**: each dot is a protein, each line means "these two proteins physically interact." You know the role of only a handful of them (say 4 are labeled *DNA-repair*). Question: what is protein X, which you never labeled?

The intuition every biologist already has: **a protein tends to share function with the proteins it interacts with.** So to guess protein X, look at its neighbors, blend their profiles, and repeat outward. That blending step is the whole idea behind a GCN — it has a name: **message passing**.

### 3. The key idea from zero (message passing)

Give each node a **feature vector** — a short list of numbers describing it (in the lab it starts as a simple identity code; in biology think of an expression profile). Stack all of them into a matrix $H$, one row per node.

Now we must record *who connects to whom*. That is the **adjacency matrix** $A$: $A_{ij}=1$ if node $i$ and node $j$ are linked, otherwise $0$. Add a **self-loop** so a node also keeps its own information: $\tilde{A} = A + I$, where $I$ is the identity matrix (1s down the diagonal).

**One layer of message passing = "replace each node's features with a weighted average of its neighborhood, then transform it":**

$$H^{(l+1)} = \sigma\!\big(\hat{A}\, H^{(l)}\, W^{(l)}\big)$$

Read it left to right:
- $\hat{A}\, H^{(l)}$ — **aggregate**: each node mixes in its neighbors' feature rows. Here $\hat{A}$ is $\tilde{A}$ after *normalization* (dividing by neighbor counts) so hubs don't blow up. This is where the graph does its work.
- $\cdots W^{(l)}$ — **transform**: a learnable weight matrix $W$ reshapes the blended features, exactly like one plain neural-network layer.
- $\sigma(\cdots)$ — **squash**: a nonlinearity (ReLU) so the model can learn non-trivial patterns.

Stack **two** layers and a node now hears its neighbors' *neighbors* — 2 hops away. That is master pattern **(6) local ops compose**: one tiny local averaging, repeated, reaches far across the graph. And because we blend and compare neighbor vectors, it also rests on pattern **(1) everything is a distance / similarity**.

### 4. See it — the lab pipeline

```mermaid
flowchart LR
    G["Interaction graph<br/>nodes and edges"] --> AH["Normalized adjacency<br/>A-hat with self-loops"]
    F["Node features H0<br/>one row per node"] --> L1
    AH --> L1["GCN layer 1<br/>blend 1-hop neighbors"]
    L1 --> L2["GCN layer 2<br/>blend 2-hop neighbors"]
    L2 --> SM["Softmax over classes"]
    SM --> Y["Predicted node label<br/>e.g. protein function"]
```

One node's-eye view of a single layer — the target node becomes a blend of its neighbors plus itself:

```mermaid
flowchart TD
    B["Neighbor B features"] --> A["Target node A<br/>new features = blend"]
    C["Neighbor C features"] --> A
    D["Neighbor D features"] --> A
    A0["A own features via self-loop"] --> A
```

### 5. Warm-up by hand (tiny numbers)

Tiny path graph, 3 nodes, edges 0–1 and 1–2. One feature per node (say an expression level): node 0 = 4, node 1 = 0, node 2 = 2. Add self-loops, then let each node take the **plain average of itself plus its neighbors**:

- Node 0 sees $\{0, 1\}$: $(4 + 0)/2 = 2$
- Node 1 sees $\{0, 1, 2\}$: $(4 + 0 + 2)/3 = 2$
- Node 2 sees $\{1, 2\}$: $(0 + 2)/2 = 1$

New features: $[2,\, 2,\, 1]$. Notice the hub (node 1) blended everyone, while the edge node (node 2) barely moved. That single sweep is **one GCN layer** with the $W$ and $\sigma$ stripped away — pure message passing.

### 6. Setup in Python

```python
import numpy as np

# Tiny "interaction network": 3 genes, path 0-1-2
edges = [(0, 1), (1, 2)]
N = 3
A = np.zeros((N, N))
for i, j in edges:
    A[i, j] = A[j, i] = 1.0        # undirected: interaction is mutual
A_tilde = A + np.eye(N)            # add self-loops (a gene informs itself)

# one feature per node (e.g. expression level), shape (N, 1)
H = np.array([[4.0], [0.0], [2.0]])

# row-normalize so each node AVERAGES its neighborhood
deg = A_tilde.sum(axis=1, keepdims=True)
A_norm = A_tilde / deg

H_next = A_norm @ H                # ONE round of message passing
print(H_next.ravel())             # -> [2. 2. 1.]  matches the hand calc

# a full GCN layer is just: relu( A_norm @ H @ W )
# stacking two layers lets node 0 "hear" node 2 (its 2-hop neighbor)
```

Run it: you get `[2. 2. 1.]`, the exact numbers you computed by hand. The lab scales this same operation up to 34 nodes (Karate Club) and 2708 nodes (Cora).

### 7. 🔗 How this connects

- **← Comes from:** [[../12_GRAPH_NEURAL_NETWORKS]] — the theory of graphs, adjacency matrices, and why message passing is a graph-aware neural layer. Also leans on [[../01_LINEAR_ALGEBRA]] (the whole layer is a matrix multiply $\hat{A} H W$).
- **⭐ Master patterns:** [[../00_TRANSFORMATION_FRAMEWORK]] — **(1) everything is a distance / similarity** (blend and compare neighbor vectors) and **(6) local ops compose** (repeat a 1-hop average → global reach).
- **↩ Map:** [[../00_CURRICULUM]] — where this lab sits in the full curriculum.

### 8. ✅ Before you start (check yourself)

> [!question] Q1
> In message passing, what does multiplying features by the (normalized) adjacency matrix actually do to each node?
> > [!success]- Answer
> > It replaces each node's feature row with a (weighted) **average of its neighbors' rows** — this is the "aggregate" step. The neighborhood's information flows into the node.

> [!question] Q2
> Path graph 0–1–2 with features $[4, 0, 2]$ and self-loops. What is node 1's value after one plain-average sweep?
> > [!success]- Answer
> > Node 1 sees $\{0,1,2\}$, so $(4 + 0 + 2)/3 = 2$.

> [!question] Q3
> After **2** GCN layers, how many hops away can information reach a node — and what does that mean biologically?
> > [!success]- Answer
> > 2 hops. A protein's new representation now reflects proteins **two interactions away**, not just its direct partners. (This is why more layers = larger receptive field.)

> [!question] Q4
> Which master pattern explains how a tiny local averaging step, repeated, gives a node global context?
> > [!success]- Answer
> > **(6) local ops compose** — stacking simple 1-hop operations composes into long-range influence.

> [!question] Q5
> The lab trains on only 4 labeled nodes yet classifies all the rest. Why does this work, in bio terms?
> > [!success]- Answer
> > It's **semi-supervised**: message passing spreads the few known labels through the graph, so unlabeled proteins inherit evidence from labeled neighbors (guilt by association).

### 9. 🌉 Bridge into the lab

You now know the one operation the whole lab repeats. Here's a decoder so the original code reads cleanly:

| In the lab you'll see | Primer words |
|---|---|
| $\tilde{A} = A + I$ | adjacency with **self-loops** added |
| $\hat{A} = \tilde{D}^{-1/2}\tilde{A}\,\tilde{D}^{-1/2}$ | symmetric-**normalized** neighbor-averaging matrix (`A_norm`) |
| $H^{(l+1)} = \sigma(\hat{A}\,H^{(l)}\,W^{(l)})$ | one layer: **aggregate → transform → squash** |
| receptive field | how many **hops** of neighbors a node can see |
| over-smoothing | too many layers → every node blurs into the **same** vector |
| GAT (attention) | learn *which* neighbors matter instead of plain averaging |

> [!note] Ready
> Everything below the divider is the original, denser lab (from-scratch GCN → PyTorch Geometric → Cora → GAT → embeddings). You have the core intuition to follow every line now.

---
### ⏭️ Advanced track begins here
---

> **What you build**: A Graph Convolutional Network from scratch for node classification, then a more powerful version with PyTorch Geometric on the Cora citation network. You will see message passing in action and observe how GNN layers expand the receptive field.

---

## Objective

1. Implement GCN message passing from scratch
2. Classify nodes in Zachary's Karate Club (34 nodes, 2 classes)
3. Scale up to Cora (2708 nodes, 7 classes) with PyTorch Geometric
4. Visualize how graph structure propagates information
5. Compare 1-layer vs. multi-layer GNN (receptive field growth)

---

## Setup

```python
pip install torch torch-geometric numpy matplotlib networkx
```

---

## Part 1: GCN from Scratch on Karate Club

```python
import numpy as np
import matplotlib.pyplot as plt
import networkx as nx
import torch
import torch.nn as nn
import torch.nn.functional as F

# ─────────────────────────────────────────────────────────────────────
# The Karate Club dataset:
# - 34 nodes (club members)
# - 78 edges (friendships)
# - 2 classes: members split into two factions after a conflict
# - Node features: one-hot position in graph
# ─────────────────────────────────────────────────────────────────────

G = nx.karate_club_graph()

# Labels: 0 = instructor's side, 1 = president's side
labels = np.array([0 if G.nodes[i]['club'] == 'Mr. Hi' else 1 for i in G.nodes])

# Adjacency matrix + self-loops
N = len(G.nodes)
A = nx.adjacency_matrix(G).toarray().astype(float)
A_tilde = A + np.eye(N)   # add self-loops

# Symmetric normalization: D̃^{-1/2} Ã D̃^{-1/2}
D = np.diag(A_tilde.sum(axis=1))
D_inv_sqrt = np.diag(1.0 / np.sqrt(np.diag(D)))
A_norm = D_inv_sqrt @ A_tilde @ D_inv_sqrt   # (N, N)

# Node features: use identity matrix (each node = one-hot)
# In practice: use actual node attributes if available
X = np.eye(N).astype(float)   # (N, N) — each node has its own feature

# Convert to torch
X_t = torch.FloatTensor(X)
A_t = torch.FloatTensor(A_norm)
y_t = torch.LongTensor(labels)

print(f"Karate Club: {N} nodes, {len(G.edges)} edges, {len(np.unique(labels))} classes")
print(f"Feature matrix: {X_t.shape}")
print(f"Adjacency matrix: {A_t.shape}")


# ─────────────────────────────────────────────────────────────────────
# GCN from scratch (dense, for small graphs)
# ─────────────────────────────────────────────────────────────────────

class GCNLayer(nn.Module):
    """
    H^{l+1} = σ(Â H^l W^l)
    
    Â = normalized adjacency with self-loops
    W = learnable weight matrix
    σ = non-linearity
    
    Each node's new representation = weighted average of its neighbors + itself
    """
    def __init__(self, in_features, out_features):
        super().__init__()
        self.W = nn.Parameter(torch.randn(in_features, out_features) * 0.01)
    
    def forward(self, H, A_norm):
        # message passing: A_norm @ H aggregates neighbor features
        # W transforms the aggregated features
        return F.relu(A_norm @ H @ self.W)


class GCN(nn.Module):
    def __init__(self, in_features, hidden, n_classes, n_layers=2, dropout=0.5):
        super().__init__()
        self.layers = nn.ModuleList()
        
        # Input layer
        self.layers.append(GCNLayer(in_features, hidden))
        
        # Hidden layers
        for _ in range(n_layers - 2):
            self.layers.append(GCNLayer(hidden, hidden))
        
        # Output layer (no activation — raw logits)
        self.out = nn.Linear(hidden, n_classes, bias=True)
        self.dropout = dropout
    
    def forward(self, X, A_norm, return_intermediate=False):
        H = X
        intermediates = [H]
        
        for layer in self.layers:
            H = layer(H, A_norm)
            H = F.dropout(H, p=self.dropout, training=self.training)
            intermediates.append(H)
        
        logits = self.out(H)
        
        if return_intermediate:
            return F.log_softmax(logits, dim=1), intermediates
        return F.log_softmax(logits, dim=1)


# ─────────────────────────────────────────────────────────────────────
# Semi-supervised training:
# Only 2 labeled nodes per class — 4 labeled, 30 unlabeled
# ─────────────────────────────────────────────────────────────────────

# Use known "influential" nodes as training examples
# Node 0 = instructor, Node 33 = president
train_mask = torch.zeros(N, dtype=torch.bool)
train_mask[[0, 1, 32, 33]] = True   # 4 labeled nodes
test_mask = ~train_mask

model = GCN(in_features=N, hidden=32, n_classes=2, n_layers=2)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01, weight_decay=5e-4)

train_losses, test_accs = [], []

for epoch in range(500):
    model.train()
    optimizer.zero_grad()
    out = model(X_t, A_t)
    loss = F.nll_loss(out[train_mask], y_t[train_mask])
    loss.backward()
    optimizer.step()
    
    model.eval()
    with torch.no_grad():
        test_pred = out[test_mask].argmax(1)
        test_acc = (test_pred == y_t[test_mask]).float().mean().item()
    
    train_losses.append(loss.item())
    test_accs.append(test_acc)

print(f"\nFinal test accuracy: {test_accs[-1]:.2%}")
print(f"(4 labeled nodes, {test_mask.sum()} test nodes)")
```

---

## Part 2: Visualize the Graph and Predictions

```python
model.eval()
with torch.no_grad():
    out, intermediates = model(X_t, A_t, return_intermediate=True)
    pred = out.argmax(1).numpy()

# Visualize predictions on the graph
pos = nx.spring_layout(G, seed=42)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

colors_true = ['red' if labels[i] == 0 else 'blue' for i in G.nodes]
colors_pred = ['red' if pred[i] == 0 else 'blue' for i in G.nodes]
shapes = []

for ax, colors, title in [
    (axes[0], colors_true, 'True labels'),
    (axes[1], colors_pred, f'GCN predictions (acc={test_accs[-1]:.2%})'),
]:
    # Draw edges
    nx.draw_networkx_edges(G, pos, ax=ax, alpha=0.3)
    
    # Draw nodes: square = training, circle = test
    train_nodes = train_mask.numpy().nonzero()[0].tolist()
    test_nodes = test_mask.numpy().nonzero()[0].tolist()
    
    train_colors = [colors[i] for i in train_nodes]
    test_colors = [colors[i] for i in test_nodes]
    
    nx.draw_networkx_nodes(G, pos, nodelist=train_nodes, node_color=train_colors,
                           node_shape='s', node_size=200, ax=ax)
    nx.draw_networkx_nodes(G, pos, nodelist=test_nodes, node_color=test_colors,
                           node_shape='o', node_size=100, ax=ax)
    nx.draw_networkx_labels(G, pos, font_size=6, ax=ax)
    ax.set_title(title)
    ax.axis('off')

plt.suptitle('Karate Club: Semi-supervised GCN\n(squares = training nodes, circles = test)')
plt.tight_layout()
plt.show()
```

---

## Part 3: Receptive Field Visualization

```python
# How many hops away can information reach after L layers?

def get_k_hop_neighborhood(G, node, k):
    """Get all nodes within k hops of node"""
    seen = {node}
    frontier = {node}
    for _ in range(k):
        new_frontier = set()
        for n in frontier:
            new_frontier.update(G.neighbors(n))
        new_frontier -= seen
        seen.update(new_frontier)
        frontier = new_frontier
    return seen

# Visualize receptive field growth from node 0
target_node = 0
fig, axes = plt.subplots(1, 4, figsize=(20, 5))

for k, ax in enumerate(axes):
    reachable = get_k_hop_neighborhood(G, target_node, k)
    reachable.add(target_node)
    
    node_colors = []
    node_sizes = []
    for i in G.nodes:
        if i == target_node:
            node_colors.append('yellow')
            node_sizes.append(300)
        elif i in reachable:
            node_colors.append('orange')
            node_sizes.append(150)
        else:
            node_colors.append('lightgray')
            node_sizes.append(50)
    
    nx.draw_networkx_edges(G, pos, ax=ax, alpha=0.2)
    nx.draw_networkx_nodes(G, pos, node_color=node_colors, node_size=node_sizes, ax=ax)
    nx.draw_networkx_labels(G, pos, font_size=6, ax=ax)
    ax.set_title(f'Layer {k}: {len(reachable)} nodes in receptive field')
    ax.axis('off')

plt.suptitle(f'Receptive field growth from node {target_node}\n(each GCN layer adds one hop)')
plt.tight_layout()
plt.show()
```

---

## Part 4: Scale Up to Cora with PyTorch Geometric

```python
from torch_geometric.datasets import Planetoid
from torch_geometric.nn import GCNConv, GATConv
import torch_geometric.transforms as T

# Cora dataset:
# - 2708 papers (nodes)
# - 5429 citation links (edges)
# - 1433 word features per node (bag-of-words)
# - 7 classes (paper topics)
dataset = Planetoid(root='/tmp/Cora', name='Cora')
data = dataset[0]

print(f"\nCora dataset:")
print(f"  Nodes: {data.num_nodes}")
print(f"  Edges: {data.num_edges}")
print(f"  Features per node: {data.num_features}")
print(f"  Classes: {dataset.num_classes}")
print(f"  Training nodes: {data.train_mask.sum()}")
print(f"  Validation nodes: {data.val_mask.sum()}")
print(f"  Test nodes: {data.test_mask.sum()}")


# ─────────────────────────────────────────────────────────────────────
# Compare GCN vs GAT
# ─────────────────────────────────────────────────────────────────────

class GCN_Cora(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = GCNConv(dataset.num_features, 64)
        self.conv2 = GCNConv(64, dataset.num_classes)
    
    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = F.relu(self.conv1(x, edge_index))
        x = F.dropout(x, p=0.5, training=self.training)
        return F.log_softmax(self.conv2(x, edge_index), dim=1)

class GAT_Cora(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = GATConv(dataset.num_features, 8, heads=8, dropout=0.6)
        self.conv2 = GATConv(8*8, dataset.num_classes, heads=1, concat=False, dropout=0.6)
    
    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = F.dropout(x, p=0.6, training=self.training)
        x = F.elu(self.conv1(x, edge_index))
        x = F.dropout(x, p=0.6, training=self.training)
        return F.log_softmax(self.conv2(x, edge_index), dim=1)


def train_and_evaluate(model, data, epochs=200):
    optimizer = torch.optim.Adam(model.parameters(), lr=0.005, weight_decay=5e-4)
    
    for epoch in range(epochs):
        model.train()
        optimizer.zero_grad()
        out = model(data)
        loss = F.nll_loss(out[data.train_mask], data.y[data.train_mask])
        loss.backward()
        optimizer.step()
    
    model.eval()
    with torch.no_grad():
        out = model(data)
        pred = out.argmax(1)
        acc = (pred[data.test_mask] == data.y[data.test_mask]).float().mean()
    return acc.item()

gcn = GCN_Cora()
gat = GAT_Cora()

print(f"\nTraining GCN on Cora...")
gcn_acc = train_and_evaluate(gcn, data)
print(f"GCN Test Accuracy: {gcn_acc:.2%}")

print(f"\nTraining GAT on Cora...")
gat_acc = train_and_evaluate(gat, data)
print(f"GAT Test Accuracy: {gat_acc:.2%}")
```

---

## Part 5: Visualize Learned Node Embeddings

```python
from sklearn.manifold import TSNE

# Extract embeddings from penultimate layer
gcn.eval()
with torch.no_grad():
    # Get intermediate representation
    x, edge_index = data.x, data.edge_index
    embeddings = F.relu(gcn.conv1(x, edge_index)).numpy()

# t-SNE visualization
tsne = TSNE(n_components=2, random_state=42, perplexity=30)
emb_2d = tsne.fit_transform(embeddings)

plt.figure(figsize=(10, 8))
scatter = plt.scatter(emb_2d[:, 0], emb_2d[:, 1],
                      c=data.y.numpy(), cmap='tab10', alpha=0.6, s=10)
plt.colorbar(scatter, label='Topic class')
plt.title('Node embeddings after GCN layer 1 (t-SNE)\nColor = paper topic')
plt.xlabel('t-SNE dim 1')
plt.ylabel('t-SNE dim 2')
plt.show()
# Papers of the same topic cluster together
# GCN has learned to group papers by their citation neighborhood
```

---

## What You Should Notice

1. **Semi-supervised learning**: GCN classifies all 30 unlabeled nodes using only 4 labeled ones. The graph structure propagates label information.
2. **Receptive field grows with layers**: layer 1 = 1-hop neighbors, layer 2 = 2-hop, etc. With 2 layers, node 0 can see 15+ nodes in karate club.
3. **Message passing aggregates evidence**: a paper's topic is predicted from its own words AND the topics of papers it cites (even without their labels).
4. **GAT vs GCN**: GAT learns which neighbors to attend to (adaptive weights), GCN uses fixed normalized weights. GAT usually performs better on heterogeneous neighborhoods.
5. **Over-smoothing**: more than 3-4 layers → all node representations become similar (the graph "diffuses" features too much).

→ Next: [[LAB_10_CAPSTONE_FULL_PIPELINE]] — putting it all together in a real ML system
