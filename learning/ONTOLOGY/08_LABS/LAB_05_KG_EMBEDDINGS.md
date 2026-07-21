# Lab 05 — Knowledge Graph Embeddings

> Train, evaluate, and use KG embedding models for link prediction and entity similarity.

---

## Lab 8.1 — Fetch Wikidata Subgraph and Store Locally

```python
import requests
import pandas as pd
from rdflib import Graph, Namespace, RDF, RDFS, Literal, URIRef
from rdflib.namespace import XSD

WIKIDATA = "https://query.wikidata.org/sparql"

def fetch_wikidata(sparql_query: str) -> list[dict]:
    resp = requests.get(
        WIKIDATA,
        params={"query": sparql_query, "format": "json"},
        headers={"User-Agent": "ontology-lab/1.0 (learning project)"},
        timeout=30
    )
    resp.raise_for_status()
    bindings = resp.json()["results"]["bindings"]
    return [{k: v["value"] for k, v in b.items()} for b in bindings]

# Fetch scientists: person, nationality, field, educated_at
QUERY = """
SELECT ?personLabel ?nationalityLabel ?fieldLabel ?universityLabel WHERE {
    ?person wdt:P106 wd:Q901 .           # occupation: scientist
    OPTIONAL { ?person wdt:P27 ?nationality }
    OPTIONAL { ?person wdt:P101 ?field }
    OPTIONAL { ?person wdt:P69 ?university }
    SERVICE wikibase:label {
        bd:serviceParam wikibase:language "en" .
    }
    FILTER(BOUND(?nationality) || BOUND(?field))
}
LIMIT 1000
"""

rows = fetch_wikidata(QUERY)
df = pd.DataFrame(rows).dropna()
print(f"Fetched {len(df)} rows")

# Build triples (head, relation, tail)
triples = []
for _, row in df.iterrows():
    person = row["personLabel"]
    if "nationalityLabel" in row:
        triples.append((person, "nationality", row["nationalityLabel"]))
    if "fieldLabel" in row:
        triples.append((person, "field_of_work", row["fieldLabel"]))
    if "universityLabel" in row:
        triples.append((person, "educated_at", row["universityLabel"]))

triples_df = pd.DataFrame(triples, columns=["head", "relation", "tail"]).drop_duplicates()
triples_df.to_csv("scientists_kg.tsv", sep="\t", index=False, header=False)
print(f"Saved {len(triples_df)} unique triples to scientists_kg.tsv")
print(triples_df.head(10).to_string())
```

---

## Lab 8.2 — Train TransE and RotatE with PyKEEN

```python
import pandas as pd
from pykeen.triples import TriplesFactory
from pykeen.pipeline import pipeline
import torch

# Load triples
df = pd.read_csv("scientists_kg.tsv", sep="\t", header=None,
                 names=["head", "relation", "tail"])
print(f"Total triples: {len(df)}")
print(f"Unique entities: {df['head'].nunique() + df['tail'].nunique()}")
print(f"Unique relations: {df['relation'].nunique()}")

# Build factory and split
tf = TriplesFactory.from_labeled_triples(df.values)
train, test, valid = tf.split([0.8, 0.1, 0.1], random_state=42)

# ---- Train TransE ----
print("\nTraining TransE...")
result_transe = pipeline(
    training=train,
    testing=test,
    validation=valid,
    model="TransE",
    model_kwargs={
        "embedding_dim": 64,
        "scoring_fct_norm": 1,
    },
    optimizer="Adam",
    optimizer_kwargs={"lr": 5e-4},
    loss="MarginRankingLoss",
    loss_kwargs={"margin": 1.0},
    training_kwargs={
        "num_epochs": 100,
        "batch_size": 256,
    },
    negative_sampler="basic",
    evaluator_kwargs={"filtered": True},
    random_seed=42,
)
print("TransE metrics:")
print(result_transe.metric_results.to_df().to_string())
result_transe.save_to_directory("models/transe_scientists")

# ---- Train RotatE ----
print("\nTraining RotatE...")
result_rotate = pipeline(
    training=train,
    testing=test,
    validation=valid,
    model="RotatE",
    model_kwargs={"embedding_dim": 64},
    optimizer="Adam",
    optimizer_kwargs={"lr": 1e-3},
    loss="NSSALoss",
    training_kwargs={
        "num_epochs": 100,
        "batch_size": 256,
    },
    evaluator_kwargs={"filtered": True},
    random_seed=42,
)
print("\nRotatE metrics:")
print(result_rotate.metric_results.to_df().to_string())
result_rotate.save_to_directory("models/rotate_scientists")

# Compare
for model_name, result in [("TransE", result_transe), ("RotatE", result_rotate)]:
    metrics = result.metric_results.to_df()
    mrr = metrics[metrics["Metric"] == "mean_reciprocal_rank"]["Value"].values[0]
    h10 = metrics[metrics["Metric"] == "hits_at_10"]["Value"].values[0]
    print(f"{model_name}: MRR={mrr:.4f}, Hits@10={h10:.4f}")
```

---

## Lab 8.3 — Link Prediction

```python
import torch
from pykeen.pipeline import PipelineResult

# Load saved model
result = PipelineResult.from_directory("models/rotate_scientists")
model = result.model
train_tf = result.training

# Predict: who is Darwin educated at?
print("Link prediction: Darwin educated_at ?")
try:
    preds = model.get_tail_prediction_df(
        head_label="Charles Darwin",
        relation_label="educated_at",
        triples_factory=train_tf,
    )
    print(preds.head(10).to_string())
except KeyError as e:
    print(f"Entity not in vocabulary: {e}")
    print("Available Darwin-like entities:")
    vocab = train_tf.entity_to_id
    darwin_entities = [e for e in vocab if "darwin" in e.lower()]
    print(darwin_entities[:5])

# Predict: what field does Einstein work in?
print("\nLink prediction: Einstein field_of_work ?")
try:
    preds = model.get_tail_prediction_df(
        head_label="Albert Einstein",
        relation_label="field_of_work",
        triples_factory=train_tf,
    )
    print(preds.head(5).to_string())
except KeyError as e:
    print(f"Entity not found: {e}")

# Score a specific triple: (Curie, nationality, France)
print("\nScore triple: (Marie Curie, nationality, France)")
try:
    scores = model.score_hrt(torch.tensor([[
        train_tf.entity_to_id["Marie Curie"],
        train_tf.relation_to_id["nationality"],
        train_tf.entity_to_id["France"]
    ]]))
    print(f"Score: {scores.item():.4f}")
except KeyError as e:
    print(f"Not in vocab: {e}")
```

---

## Lab 8.4 — Entity Similarity and Clustering

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt
from pykeen.pipeline import PipelineResult

result = PipelineResult.from_directory("models/rotate_scientists")
model = result.model
train_tf = result.training

# Get embeddings (real part for RotatE which uses complex numbers)
with torch.no_grad():
    entity_embs = model.entity_representations[0]().numpy()

id_to_entity = {v: k for k, v in train_tf.entity_to_id.items()}

# Find most similar entities to a seed
def most_similar(entity_name: str, top_k: int = 10) -> list[tuple[str, float]]:
    if entity_name not in train_tf.entity_to_id:
        return []
    idx = train_tf.entity_to_id[entity_name]
    query_vec = entity_embs[idx].reshape(1, -1)
    sims = cosine_similarity(query_vec, entity_embs)[0]
    top_idxs = np.argsort(sims)[::-1][1:top_k+1]
    return [(id_to_entity[i], float(sims[i])) for i in top_idxs]

# Test
for seed in ["Albert Einstein", "Isaac Newton", "Marie Curie"]:
    print(f"\nMost similar to {seed}:")
    for name, score in most_similar(seed)[:5]:
        print(f"  {name}: {score:.4f}")

# Cluster scientists by embedding
pca = PCA(n_components=2)
embs_2d = pca.fit_transform(entity_embs)

n_clusters = 8
km = KMeans(n_clusters=n_clusters, random_state=42, n_init=10)
labels = km.fit_predict(entity_embs)

plt.figure(figsize=(12, 8))
scatter = plt.scatter(embs_2d[:, 0], embs_2d[:, 1],
                      c=labels, cmap="tab10", alpha=0.6, s=8)
plt.colorbar(scatter, label="Cluster")
plt.title("KG Entity Embeddings — PCA 2D")
plt.xlabel("PC1")
plt.ylabel("PC2")
plt.savefig("entity_clusters.png", dpi=150, bbox_inches="tight")
print("\nCluster plot saved to entity_clusters.png")

# Print top 3 entities per cluster
for cluster_id in range(n_clusters):
    cluster_idxs = np.where(labels == cluster_id)[0][:3]
    names = [id_to_entity[i] for i in cluster_idxs]
    print(f"Cluster {cluster_id}: {names}")
```

---

## Lab 8.5 — KGE for Ontology Alignment

Match entities across two KGs (e.g., Wikidata + DBpedia representing same scientists).

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from pykeen.triples import TriplesFactory
from pykeen.pipeline import pipeline

# Simulate two KGs with overlapping entities but different surface forms
kg1_triples = [
    ("Albert_Einstein", "bornIn", "Germany"),
    ("Albert_Einstein", "fieldOf", "Physics"),
    ("Marie_Curie", "bornIn", "Poland"),
    ("Isaac_Newton", "fieldOf", "Mathematics"),
]

kg2_triples = [
    ("A.Einstein", "nationality", "German"),
    ("A.Einstein", "subject", "Theoretical_Physics"),
    ("M.Curie", "nationality", "Polish"),
    ("I.Newton", "subject", "Calculus"),
]

# Train both
def train_model(triples):
    import pandas as pd
    df = pd.DataFrame(triples, columns=["h", "r", "t"])
    tf = TriplesFactory.from_labeled_triples(df.values)
    result = pipeline(
        training=tf,
        model="TransE",
        model_kwargs={"embedding_dim": 32},
        training_kwargs={"num_epochs": 200, "batch_size": 16},
        random_seed=42,
    )
    return result

result1 = train_model(kg1_triples)
result2 = train_model(kg2_triples)

# Get embeddings
with torch.no_grad():
    embs1 = result1.model.entity_representations[0]().numpy()
    embs2 = result2.model.entity_representations[0]().numpy()

# Find aligned entities: for each entity in KG1, find closest in KG2
e2id1 = result1.training.entity_to_id
e2id2 = result2.training.entity_to_id
id2e2 = {v: k for k, v in e2id2.items()}

sims = cosine_similarity(embs1, embs2)
print("Entity alignment (KG1 → KG2):")
for e1, i1 in e2id1.items():
    best_idx = np.argmax(sims[i1])
    best_sim = sims[i1][best_idx]
    best_e2 = id2e2[best_idx]
    print(f"  {e1} → {best_e2} (sim={best_sim:.4f})")
```
