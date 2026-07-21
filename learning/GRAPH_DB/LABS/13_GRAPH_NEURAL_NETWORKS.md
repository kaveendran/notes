# Lab 13 — Graph Neural Networks: Message Passing + GCN + GraphSAGE

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[12_GRAPH_RAG]] | Next: [[14_ENTITY_RESOLUTION]]

---

## What You'll Build

A GNN-based threat actor classifier: given a new entity in the threat graph, automatically predict what type it is (ThreatActor, Malware, CVE, or Software) based on its structural position and relationships — without using any label information.

---

## What Is a Graph Neural Network?

A GNN is a neural network that operates on **graph-structured data**. Unlike CNNs (which operate on grids) or RNNs (which operate on sequences), GNNs are designed to learn from:
- The features of a node
- The features of its neighbors
- The structure of the graph around it

**Core intuition**: a node's representation should be informed by the context of its neighborhood.

---

## The Message Passing Framework

All major GNN architectures share one pattern: **iterative message passing**.

```
Layer k+1 computation for node v:

h_v^(k+1) = UPDATE( h_v^(k), AGGREGATE({ h_u^(k) : u ∈ N(v) }) )

where:
  h_v^(k) = hidden state of node v at layer k
  N(v) = neighbors of v
  AGGREGATE = some permutation-invariant function (sum, mean, max, LSTM)
  UPDATE = a learnable function (MLP)
```

After K layers: each node's embedding captures information from its K-hop neighborhood.

```
K=1: node knows about its immediate neighbors
K=2: node knows about neighbors' neighbors  
K=3: node knows about 3-hop neighborhood
```

This is exactly the same as the graph traversal intuition — but the information is learned (differentiable), not hand-coded.

---

## Graph Convolutional Network (GCN)

Simplified message passing: average neighbor features, apply a linear transform.

```
h_v^(k+1) = σ( W^(k) · MEAN({ h_u^(k) : u ∈ N(v) ∪ {v} }) )

where:
  W^(k) = learnable weight matrix at layer k
  σ = activation function (ReLU)
  Self-loop: include v in its own neighborhood
```

```python
pip install torch torch-geometric

import torch
import torch.nn.functional as F
from torch_geometric.nn import GCNConv, SAGEConv, GATConv
from torch_geometric.data import Data

# Build the threat graph as PyG Data object
# Node features: one-hot encode node type
node_names = [
    "APT29", "APT41", "Lazarus", "Sandworm", "FIN7",       # ThreatActors
    "Cobalt Strike", "Mimikatz", "WannaCry", "NotPetya",    # Malware
    "CVE-2017-0144", "CVE-2021-40444", "CVE-2021-44228",   # CVEs
    "Windows SMBv1", "Microsoft Office", "Apache Log4j",    # Software
]
node_index = {name: i for i, name in enumerate(node_names)}

# Labels: 0=ThreatActor, 1=Malware, 2=CVE, 3=Software
labels = [0]*5 + [1]*4 + [2]*3 + [3]*3

# Edges (bidirectional for undirected GCN)
edges_raw = [
    ("APT29", "Cobalt Strike"), ("APT29", "Mimikatz"),
    ("APT41", "Cobalt Strike"), ("Lazarus", "WannaCry"),
    ("Sandworm", "NotPetya"), ("Sandworm", "Mimikatz"),
    ("FIN7", "WannaCry"),
    ("Cobalt Strike", "CVE-2021-40444"), ("Cobalt Strike", "CVE-2021-44228"),
    ("WannaCry", "CVE-2017-0144"), ("NotPetya", "CVE-2017-0144"),
    ("Mimikatz", "CVE-2017-0144"),
    ("CVE-2021-40444", "Microsoft Office"),
    ("CVE-2021-44228", "Apache Log4j"),
    ("CVE-2017-0144", "Windows SMBv1"),
]

# Build edge index (bidirectional)
src, dst = [], []
for a, b in edges_raw:
    ia, ib = node_index[a], node_index[b]
    src += [ia, ib]
    dst += [ib, ia]

edge_index = torch.tensor([src, dst], dtype=torch.long)

# Node features: degree vector (simple baseline)
num_nodes = len(node_names)
x = torch.eye(num_nodes, dtype=torch.float)  # identity matrix = node ID encoding

y = torch.tensor(labels, dtype=torch.long)

data = Data(x=x, edge_index=edge_index, y=y)
print(f"Nodes: {data.num_nodes}, Edges: {data.num_edges}, Features: {data.num_features}")

# Train/test split
train_mask = torch.zeros(num_nodes, dtype=torch.bool)
test_mask = torch.zeros(num_nodes, dtype=torch.bool)
train_mask[:10] = True   # first 10 nodes for training
test_mask[10:] = True    # last 5 for testing


# ===== GCN Model =====
class GCN(torch.nn.Module):
    def __init__(self, in_channels, hidden_channels, out_channels):
        super().__init__()
        self.conv1 = GCNConv(in_channels, hidden_channels)
        self.conv2 = GCNConv(hidden_channels, out_channels)
    
    def forward(self, x, edge_index):
        # Layer 1: message passing → activation
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.5, training=self.training)
        # Layer 2: message passing → softmax
        x = self.conv2(x, edge_index)
        return F.log_softmax(x, dim=1)

model = GCN(
    in_channels=num_nodes,   # feature dimension (identity encoding)
    hidden_channels=16,
    out_channels=4           # 4 classes: Actor, Malware, CVE, Software
)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01, weight_decay=5e-4)

def train():
    model.train()
    optimizer.zero_grad()
    out = model(data.x, data.edge_index)
    loss = F.nll_loss(out[train_mask], data.y[train_mask])
    loss.backward()
    optimizer.step()
    return loss.item()

def test():
    model.eval()
    with torch.no_grad():
        out = model(data.x, data.edge_index)
        pred = out.argmax(dim=1)
        correct = pred[test_mask] == data.y[test_mask]
        return int(correct.sum()) / int(test_mask.sum())

# Train
for epoch in range(200):
    loss = train()
    if epoch % 50 == 0:
        acc = test()
        print(f"Epoch {epoch:3d} | Loss: {loss:.4f} | Test Accuracy: {acc:.4f}")

# Get final embeddings
model.eval()
with torch.no_grad():
    embeddings = model.conv1(data.x, data.edge_index)
    print(f"\nLearned node embeddings shape: {embeddings.shape}")
```

---

## GraphSAGE (Sample and AggreGatE)

GCN limitation: must see all nodes at training time (transductive).  
GraphSAGE is **inductive** — can generalise to completely new, unseen nodes.

**Key difference**: instead of using all neighbors, GraphSAGE SAMPLES a fixed-size neighborhood.

```python
class GraphSAGE(torch.nn.Module):
    def __init__(self, in_channels, hidden_channels, out_channels):
        super().__init__()
        self.conv1 = SAGEConv(in_channels, hidden_channels, aggr='mean')
        self.conv2 = SAGEConv(hidden_channels, out_channels, aggr='mean')
    
    def forward(self, x, edge_index):
        x = self.conv1(x, edge_index).relu()
        x = F.dropout(x, p=0.5, training=self.training)
        x = self.conv2(x, edge_index)
        return F.log_softmax(x, dim=1)

sage_model = GraphSAGE(num_nodes, 32, 4)
```

**Why inductive learning matters**: in a live threat graph, new actors and malware are added continuously. With GCN you'd need to retrain the whole model. With GraphSAGE, the node's embedding is computed from its neighborhood structure — a new node can be embedded immediately using existing weights.

---

## Graph Attention Networks (GAT)

Instead of averaging all neighbors equally, learn attention weights — some neighbors matter more.

```python
class GAT(torch.nn.Module):
    def __init__(self, in_channels, hidden_channels, out_channels, heads=4):
        super().__init__()
        # Multi-head attention
        self.conv1 = GATConv(in_channels, hidden_channels, heads=heads)
        self.conv2 = GATConv(hidden_channels * heads, out_channels, heads=1, concat=False)
    
    def forward(self, x, edge_index):
        x = F.dropout(x, p=0.6, training=self.training)
        x = self.conv1(x, edge_index).relu()
        x = F.dropout(x, p=0.6, training=self.training)
        x = self.conv2(x, edge_index)
        return F.log_softmax(x, dim=1)

# GAT can tell us: which neighbor does APT29 attend to most?
# → the malware it most commonly uses appears in the attention weights
```

---

## GNN Applications in Knowledge Graphs

| Task | Description | Example |
|---|---|---|
| **Node Classification** | Predict node type or label | Is this new entity an actor or malware? |
| **Link Prediction** | Does edge A→B exist? | Will this actor use this new malware? |
| **Node Clustering** | Unsupervised grouping | Discover threat clusters without labels |
| **Anomaly Detection** | Nodes/edges inconsistent with learned patterns | Flag unusual transactions in fraud graph |
| **Graph Classification** | Classify an entire graph | Is this network traffic pattern malicious? |
| **Knowledge Graph Completion** | Fill in missing relationships | What CVEs does this malware exploit? |

---

## Link Prediction: Will This Actor Use This Malware?

```python
from torch_geometric.transforms import RandomLinkSplit

# Split edges: 80% train, 10% val, 10% test
transform = RandomLinkSplit(
    num_val=0.1, 
    num_test=0.1,
    is_undirected=True,
    add_negative_train_samples=True  # sample non-existing edges as negatives
)
train_data, val_data, test_data = transform(data)

class LinkPredGNN(torch.nn.Module):
    def __init__(self, in_channels, hidden_channels):
        super().__init__()
        self.conv1 = GCNConv(in_channels, hidden_channels)
        self.conv2 = GCNConv(hidden_channels, hidden_channels)
    
    def encode(self, x, edge_index):
        x = self.conv1(x, edge_index).relu()
        return self.conv2(x, edge_index)
    
    def decode(self, z, edge_label_index):
        # Dot product of node embeddings to score edge existence
        return (z[edge_label_index[0]] * z[edge_label_index[1]]).sum(dim=-1)
    
    def forward(self, x, edge_index, edge_label_index):
        z = self.encode(x, edge_index)
        return self.decode(z, edge_label_index).view(-1)

link_model = LinkPredGNN(num_nodes, 64)
link_optimizer = torch.optim.Adam(link_model.parameters(), lr=0.01)

def link_train():
    link_model.train()
    link_optimizer.zero_grad()
    z = link_model.encode(train_data.x, train_data.edge_index)
    out = link_model.decode(z, train_data.edge_label_index).view(-1)
    loss = F.binary_cross_entropy_with_logits(out, train_data.edge_label)
    loss.backward()
    link_optimizer.step()
    return loss.item()

# After training: predict new links
link_model.eval()
with torch.no_grad():
    z = link_model.encode(data.x, data.edge_index)
    # Score the edge (APT29, NotPetya) — does it exist?
    apt29_idx = node_index["APT29"]
    notpetya_idx = node_index["NotPetya"]
    edge_score = (z[apt29_idx] * z[notpetya_idx]).sum()
    prob = torch.sigmoid(edge_score).item()
    print(f"P(APT29 uses NotPetya) = {prob:.4f}")
```

---

## When to Use GNNs vs Graph Algorithms

| Use GNNs when... | Use Graph Algorithms when... |
|---|---|
| Patterns are complex and hard to hand-code | The metric is mathematically defined (PageRank, betweenness) |
| You have labeled training data | You need interpretable, deterministic results |
| You want to generalize to new graphs | You need exact answers (shortest path) |
| Features + structure both matter | You have no training labels |
| End task is classification/regression | End task is a traversal or aggregation |
| Graph is dynamic, new nodes arrive constantly (GraphSAGE) | Graph is mostly static |

---

## Exercise

1. Train the GCN model and visualise the learned node embeddings using t-SNE — do nodes of the same type cluster together in embedding space?
2. Implement link prediction and evaluate it: which "missing" actor → malware edges does the model predict with highest probability? Are any of these plausible based on real-world intelligence?
3. Try GAT and compare test accuracy to GCN — do the attention weights reveal which malware tool each actor "attends to" most?
4. Add node features beyond identity encoding: use CVSS score for CVE nodes, sophistication level for actor nodes, category for malware nodes. Does performance improve?

**You know you got it right when**: the link prediction model assigns high probability to real relationships from the MITRE ATT&CK database that you deliberately withheld from training — confirming the model learned generalizable structural patterns.

---

## Next

→ [[14_ENTITY_RESOLUTION]] — Building the knowledge graph from raw text: NER, coreference resolution, and the pipeline that transforms intelligence reports into graph data
