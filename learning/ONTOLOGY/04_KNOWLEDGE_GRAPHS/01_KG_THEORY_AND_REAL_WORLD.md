# Knowledge Graphs — Theory, Real Systems, and Embeddings

---

## 1. What Makes a Knowledge Graph

A **Knowledge Graph** = Ontology (schema) + Populated Data + Graph Storage + Query Layer

```
Ontology           →  Schema (what kinds of things exist)
Populated data     →  Instances (what actually exists)
Graph storage      →  Triple store / property graph
Query layer        →  SPARQL / Cypher / GraphQL
Reasoning          →  Infer new facts
```

**NOT just a graph database** — a KG has formal semantics. Two nodes connected by an edge have a *typed, well-defined relationship* from the ontology.

---

## 2. Real-World Knowledge Graphs

### Google Knowledge Graph
- ~500 billion facts, ~5 billion entities
- Powers search result cards ("knowledge panels")
- Uses Schema.org as the public-facing ontology
- Internal schema is proprietary
- Query: Google's internal APIs

```json
// Schema.org example — how structured data on web pages feeds the KG
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Alan Turing",
  "birthDate": "1912-06-23",
  "alumniOf": {
    "@type": "CollegeOrUniversity",
    "name": "University of Cambridge"
  },
  "knowsAbout": "Artificial Intelligence"
}
```

### Wikidata
- 100M+ statements, publicly available
- Unique IDs for every entity: `Q` for items, `P` for properties
- Alan Turing = `Q7251`
- SPARQL endpoint: https://query.wikidata.org/

```sparql
# Find all AI researchers born in the UK
SELECT ?person ?personLabel ?birthDate WHERE {
  ?person wdt:P106 wd:Q1650915 .  # occupation: researcher
  ?person wdt:P101 wd:Q11660 .    # field: AI
  ?person wdt:P19/wdt:P17 wd:Q145 . # born in UK
  ?person wdt:P569 ?birthDate .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en" . }
}
ORDER BY ?birthDate
```

### DBpedia
- RDF extraction from Wikipedia infoboxes
- Links to Wikidata, GeoNames, etc.
- Ontology: http://dbpedia.org/ontology/
- SPARQL: http://dbpedia.org/sparql

### FIBO (Financial Industry Business Ontology)
- Ontology for financial domain
- Banks, securities, derivatives, transactions
- Used by Bloomberg, major investment banks
- Built in OWL 2 DL

### SNOMED CT
- Medical ontology — 350,000+ clinical concepts
- Used in EHR systems worldwide
- EL profile (for tractable reasoning)
- Core relations: `|is a|`, `|finding site|`, `|associated morphology|`

### Knowledge Graph Examples by Domain

| Domain | KG | Notes |
|---|---|---|
| Life sciences | UniProt, Gene Ontology | 40k+ protein concepts |
| Finance | FIBO | OWL 2 DL |
| Medical | SNOMED CT, ICD | EL profile |
| Geography | GeoNames, OSM | Location data |
| Government | EU Publications KG | Legislation |
| Manufacturing | PROV-O, SSN | IoT + process data |

---

## 3. Knowledge Graph Embeddings (KGE)

KG embeddings represent entities and relations as **vectors** so ML models can reason over them.

### Why Embeddings?
- KGs are incomplete — link prediction fills gaps
- Enables ML downstream tasks
- Connects symbolic and neural worlds

### TransE — The Baseline
```
h + r ≈ t    (head + relation ≈ tail)

E.g.:
London + capitalOf⁻¹ ≈ UK
UK + hasLanguage ≈ English

Score: -‖h + r - t‖
```

### RotatE
```
t = h ∘ r    (element-wise rotation in complex space)
Better handles symmetric, antisymmetric, inversion, composition
```

### ComplEx
```
Uses complex-valued embeddings
Handles antisymmetric relations better than TransE
```

### DistMult
```
Score: h · r · t    (element-wise dot product)
Only for symmetric relations
```

### Training with PyKEEN

```python
# pip install pykeen
from pykeen.pipeline import pipeline
from pykeen.triples import TriplesFactory

# Load your KG
tf = TriplesFactory.from_path("medical_kg.tsv")
training, testing = tf.split([0.8, 0.2])

# Train TransE
result = pipeline(
    training=training,
    testing=testing,
    model='TransE',
    model_kwargs=dict(embedding_dim=128),
    optimizer='Adam',
    optimizer_kwargs=dict(lr=0.001),
    training_kwargs=dict(num_epochs=100, batch_size=256),
    evaluation_kwargs=dict(batch_size=256),
)

model = result.model

# Predict missing links
from pykeen.datasets import Nations
entity = tf.entity_to_id["Doctor_alice"]
relation = tf.relation_to_id["treats"]

# What patients might alice treat?
predictions = model.predict_t(
    torch.tensor([[entity, relation]])
)
```

---

## 4. Link Prediction — Completing Incomplete KGs

```python
# Given: alice treats bob, alice treats carol
# Predict: who else might alice treat?

from pykeen.models import TransE
import torch

# After training
model.eval()
with torch.no_grad():
    # Get all potential tail predictions for (alice, treats, ?)
    head = torch.tensor([entity_to_id["alice"]])
    rel = torch.tensor([relation_to_id["treats"]])
    
    scores = model.score_t(
        torch.stack([head, rel], dim=1)
    )
    
    # Top 5 predictions
    top_k = torch.topk(scores, k=5)
    for idx, score in zip(top_k.indices[0], top_k.values[0]):
        entity_name = id_to_entity[idx.item()]
        print(f"{entity_name}: {score:.3f}")
```

---

## 5. Combining Ontological Reasoning and Embeddings

```python
# Hybrid approach:
# 1. Use ontology to generate training constraints
# 2. Use embeddings for prediction
# 3. Filter predictions using ontology (type checking)

def constrained_link_prediction(head, relation, model, ontology):
    # Get raw predictions from embedding model
    raw_predictions = model.predict_t(head, relation)
    
    # Get allowed tail types from ontology
    allowed_types = ontology.get_range(relation)
    
    # Filter: only keep predictions of the right type
    filtered = [
        (entity, score)
        for entity, score in raw_predictions
        if ontology.isinstance(entity, allowed_types)
    ]
    
    return filtered
```

---

## Lab 8.1 — Build and Query Wikidata KG Locally

```python
import requests
import json
from rdflib import Graph

# Fetch subgraph from Wikidata
endpoint = "https://query.wikidata.org/sparql"

query = """
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

CONSTRUCT {
    ?person wdt:P31 wd:Q5 .
    ?person wdt:P106 ?occupation .
    ?person wdt:P101 ?field .
    ?person wdt:P69 ?school .
    ?person rdfs:label ?name .
}
WHERE {
    ?person wdt:P31 wd:Q5 .             # is a human
    ?person wdt:P101 wd:Q11660 .        # field: AI
    ?person wdt:P69 ?school .
    ?person rdfs:label ?name .
    FILTER(LANG(?name) = "en")
}
LIMIT 500
"""

headers = {"Accept": "application/rdf+xml"}
response = requests.get(endpoint, params={"query": query}, headers=headers)

g = Graph()
g.parse(data=response.text, format="xml")
print(f"Fetched {len(g)} triples")

# Now query locally
result = g.query("""
    SELECT ?name (COUNT(?school) AS ?schools)
    WHERE {
        ?p rdfs:label ?name ;
           wdt:P69 ?school .
    }
    GROUP BY ?name
    ORDER BY DESC(?schools)
    LIMIT 10
""")

for row in result:
    print(row)
```

---

## Key Takeaways

1. KG = Ontology + Data + Storage + Reasoning + Query
2. Wikidata is the best public KG to learn with — full SPARQL access
3. KG embeddings (TransE, RotatE) enable ML-based link prediction
4. Combine ontology (for constraints) with embeddings (for prediction)
5. Domain KGs (SNOMED, FIBO) are production-grade examples to study
