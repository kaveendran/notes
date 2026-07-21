# Knowledge Graph Embeddings — Teaching Neural Nets to Reason over Triples

> KG embeddings turn symbolic knowledge (triples) into continuous vectors that ML models can use for link prediction, entity similarity, and downstream tasks.

---

## 1. The Problem KG Embeddings Solve

A KG is a set of triples `(h, r, t)` — head entity, relation, tail entity.

```
(Einstein, bornIn, Germany)
(Germany, isA, Country)
(Einstein, fieldOf, Physics)
```

Problems:
- **Incompleteness**: no KG has all facts. Wikidata has ~60% link coverage.
- **Link prediction**: given `(Einstein, educated_at, ?)`, predict the missing tail.
- **Entity alignment**: `Einstein` in Wikidata = `AlbertEinstein` in DBpedia.

Embeddings learn dense vector representations that enable all of these.

---

## 2. Translational Models

### TransE (2013) — The Baseline
**Intuition**: relation `r` is a translation from head to tail in embedding space.

```
h + r ≈ t         (valid triple)
h + r ≠ t'        (invalid triple)

Score: -‖h + r - t‖₂

Examples:
  vec(Berlin) + vec(capitalOf) ≈ vec(Germany)
  vec(Einstein) + vec(bornIn) ≈ vec(Germany)
```

**Limitation**: can't handle 1-N, N-1, N-N relations or symmetric relations.

### TransH
Projects entities onto relation-specific hyperplanes before translation.
Fixes 1-N/N-1 relations.

### TransR
Separate embedding spaces for entities and relations.
Entities are projected into the relation space before translation.

### RotatE (2019) — Modern Standard
Relations are rotations in complex space.

```
t = h ∘ r     (element-wise product in ℂ)
|r_i| = 1     (r is a rotation)

Handles: symmetry, antisymmetry, inversion, composition, hierarchy
```

RotatE is the go-to for most production use cases.

---

## 3. Semantic Matching Models

### DistMult
```
Score: h^T · diag(r) · t = Σᵢ hᵢ · rᵢ · tᵢ

Limitation: symmetric (can't distinguish (h,r,t) from (t,r,h))
Best for: simple, symmetric KGs
```

### ComplEx (2016)
Extends DistMult to complex numbers. Handles asymmetric relations.

```
Score: Re(Σᵢ hᵢ · rᵢ · t̄ᵢ)    (t̄ = conjugate of t)
```

### ERNIE / KGE-Bert
Uses BERT to encode entity descriptions alongside structural embeddings.
Best when entities have rich text descriptions.

---

## 4. Model Comparison

| Model | Sym | Antisym | Inverse | Composit | N-N | Speed |
|---|---|---|---|---|---|---|
| TransE | ✗ | ✓ | ✓ | ✓ | ✗ | Fast |
| TransH | ✗ | ✓ | ✓ | ✓ | ✓ | Medium |
| DistMult | ✓ | ✗ | ✗ | ✗ | ✓ | Fast |
| ComplEx | ✓ | ✓ | ✓ | ✗ | ✓ | Fast |
| RotatE | ✓ | ✓ | ✓ | ✓ | ✓ | Medium |
| ERNIE | ✓ | ✓ | ✓ | ✓ | ✓ | Slow |

**Default choice**: RotatE for most tasks. TransE for baselines.

---

## 5. PyKEEN — The Standard Library

```python
from pykeen.pipeline import pipeline
from pykeen.datasets import FB15k237
from pykeen.triples import TriplesFactory

# --- Quick start with built-in dataset ---
result = pipeline(
    dataset="FB15k237",
    model="RotatE",
    model_kwargs={"embedding_dim": 200},
    training_kwargs={"num_epochs": 100, "batch_size": 512},
    optimizer="Adam",
    optimizer_kwargs={"lr": 1e-3},
    loss="NSSALoss",
    evaluator_kwargs={"filtered": True},
    random_seed=42,
)

# Evaluation metrics
print(result.metric_results.to_df())
# hits@1, hits@3, hits@10, MRR, MR

# Save model
result.save_to_directory("rotateE_fb15k")
```

### Custom Dataset from Your KG

```python
import pandas as pd
from pykeen.triples import TriplesFactory

# Load your triples (head, relation, tail as strings/IRIs)
df = pd.read_csv("my_kg.tsv", sep="\t", header=None,
                 names=["head", "relation", "tail"])

triples = df.values  # numpy array of shape (N, 3)

# Split into train/val/test
tf = TriplesFactory.from_labeled_triples(triples)
train, test, valid = tf.split([0.8, 0.1, 0.1])

# Train
result = pipeline(
    training=train,
    testing=test,
    validation=valid,
    model="RotatE",
    model_kwargs={"embedding_dim": 128},
    training_kwargs={"num_epochs": 200, "batch_size": 256},
    random_seed=42,
)
```

### Link Prediction (Inference)

```python
from pykeen.models import RotatE
import torch

# Load trained model
model = torch.load("rotateE_fb15k/trained_model.pkl")
model.eval()

# Predict tail: (Einstein, educated_at, ?)
predictions = model.get_tail_prediction_df(
    head_label="Q937",        # Einstein's Wikidata ID
    relation_label="P69",     # educated at
    triples_factory=train,
)
print(predictions.head(10))  # top-10 predicted tails

# Predict relation: (Einstein, ?, Germany)
predictions = model.get_relation_prediction_df(
    head_label="Q937",
    tail_label="Q183",        # Germany
    triples_factory=train,
)
```

---

## 6. Evaluation Metrics

| Metric | Definition | Good value |
|---|---|---|
| **MR** (Mean Rank) | Average rank of correct answer | Lower is better |
| **MRR** (Mean Reciprocal Rank) | Mean of 1/rank | Closer to 1.0 |
| **Hits@1** | % of queries where correct answer is rank 1 | Higher is better |
| **Hits@3** | % of queries where correct answer is in top 3 | Higher is better |
| **Hits@10** | % of queries where correct answer is in top 10 | Higher is better |

```python
# Read metrics from pipeline result
metrics = result.metric_results.to_df()
print(metrics[metrics["Metric"].isin([
    "hits_at_1", "hits_at_10", "mean_reciprocal_rank"
])])
```

**Filtered metrics**: exclude known true triples from ranking (standard practice).

---

## 7. Using Embeddings Downstream

### Entity Similarity (for deduplication)

```python
import torch
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

# Get entity embeddings
entity_embeddings = model.entity_representations[0]().detach().numpy()
entity_ids = train.entity_to_id

# Find entities similar to Einstein
einstein_id = entity_ids["Q937"]
einstein_vec = entity_embeddings[einstein_id].reshape(1, -1)

similarities = cosine_similarity(einstein_vec, entity_embeddings)[0]
top_k = np.argsort(similarities)[::-1][:10]

id_to_entity = {v: k for k, v in entity_ids.items()}
for idx in top_k:
    print(f"{id_to_entity[idx]}: {similarities[idx]:.4f}")
```

### Cluster Entities by Type

```python
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA

# 2D visualization
pca = PCA(n_components=2)
embeddings_2d = pca.fit_transform(entity_embeddings)

# Cluster
km = KMeans(n_clusters=10, random_state=42)
labels = km.fit_predict(entity_embeddings)

plt.scatter(embeddings_2d[:, 0], embeddings_2d[:, 1],
            c=labels, cmap="tab10", alpha=0.5, s=5)
plt.title("KG Entity Embedding Clusters")
plt.savefig("kg_clusters.png")
```

---

## Lab 8.2 — Train TransE on a Wikidata Subgraph

```python
import requests
import pandas as pd
from pykeen.triples import TriplesFactory
from pykeen.pipeline import pipeline

# 1. Fetch scientists from Wikidata
SPARQL = """
SELECT ?person ?personLabel ?prop ?propLabel ?value ?valueLabel WHERE {
    ?person wdt:P106 wd:Q901 .        # occupation: scientist
    ?person ?prop ?value .
    ?prop wikibase:directClaim ?directProp .
    SERVICE wikibase:label {
        bd:serviceParam wikibase:language "en" .
    }
    FILTER(?prop IN (wdt:P27, wdt:P19, wdt:P69, wdt:P101))
}
LIMIT 2000
"""

url = "https://query.wikidata.org/sparql"
r = requests.get(url, params={"query": SPARQL, "format": "json"},
                 headers={"User-Agent": "ontology-learning/1.0"})
data = r.json()

rows = []
for b in data["results"]["bindings"]:
    rows.append({
        "head": b["personLabel"]["value"],
        "relation": b["propLabel"]["value"],
        "tail": b["valueLabel"]["value"],
    })

df = pd.DataFrame(rows).drop_duplicates()
df.to_csv("scientists_kg.tsv", sep="\t", index=False, header=False)
print(f"Triples: {len(df)}")

# 2. Train TransE
triples = df.values
tf = TriplesFactory.from_labeled_triples(triples)
train, test, valid = tf.split([0.8, 0.1, 0.1], random_state=42)

result = pipeline(
    training=train,
    testing=test,
    validation=valid,
    model="TransE",
    model_kwargs={"embedding_dim": 64},
    training_kwargs={"num_epochs": 50, "batch_size": 128},
    random_seed=42,
)

print(result.metric_results.to_df())

# 3. Link prediction: who did Darwin study at?
preds = result.model.get_tail_prediction_df(
    head_label="Charles Darwin",
    relation_label="educated at",
    triples_factory=train,
)
print(preds.head(5))
```

---

## Key Takeaways

1. TransE for baselines, RotatE for production — it handles all relation types
2. Embeddings enable link prediction, entity alignment, and clustering — not just similarity
3. PyKEEN handles the full pipeline: split, train, evaluate, infer
4. Filtered MRR and Hits@10 are the standard benchmark metrics — always use filtered
5. KG embeddings + ontology = best of both worlds: geometric reasoning + symbolic constraints
