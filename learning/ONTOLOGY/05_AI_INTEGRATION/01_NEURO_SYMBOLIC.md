# Neuro-Symbolic AI — Combining Neural Networks with Ontological Reasoning

> Pure neural: pattern matching without guarantees. Pure symbolic: brittle, no uncertainty. Neuro-symbolic: the synthesis that gets you both.

---

## 1. The Core Tension

| | Neural | Symbolic |
|---|---|---|
| **Strengths** | Handles noise, generalizes from data, perception | Logical guarantees, interpretable, compositional |
| **Weaknesses** | Black box, no formal guarantees, needs lots of data | Brittle, can't handle uncertainty, manual knowledge |
| **Example** | Image classifier | OWL reasoner |

**Neuro-symbolic** systems plug these into each other so each compensates for the other's weakness.

---

## 2. The Spectrum of Integration

```
Pure Neural ←————————————————————————→ Pure Symbolic
    |         |          |          |         |
  Raw NN   NN+Rules   Hybrid     Logic+NN  Theorem
          (soft)     (tight)    embeddings  Provers
           
Examples:
  - Neural: BERT, GPT-4
  - NN+Rules: penalty terms from ontology in loss function
  - Hybrid: REBEL (ontology-guided IE), GNN + OWL
  - Logic+NN: Neural Theorem Provers, DeepProbLog
  - Symbolic: Pellet, HermiT
```

---

## 3. Approach 1 — Ontology as Training Signal

Use class hierarchy as a **regularization constraint** during training.

```python
import torch
import torch.nn as nn
from rdflib import Graph, RDFS, URIRef

# Load ontology hierarchy
g = Graph()
g.parse("medical.ttl")

def get_parent(cls_uri: str) -> str | None:
    parents = list(g.objects(URIRef(cls_uri), RDFS.subClassOf))
    return str(parents[0]) if parents else None

class OntologyRegularizedClassifier(nn.Module):
    def __init__(self, input_dim, class_to_id, ontology_graph):
        super().__init__()
        self.classifier = nn.Linear(input_dim, len(class_to_id))
        self.class_to_id = class_to_id
        self.g = ontology_graph

    def ontology_loss(self, logits):
        """Parent class score must be >= child class score."""
        loss = torch.tensor(0.0)
        for child_uri, child_id in self.class_to_id.items():
            parent_uri = get_parent(child_uri)
            if parent_uri and parent_uri in self.class_to_id:
                parent_id = self.class_to_id[parent_uri]
                # child score should not exceed parent score
                violation = torch.relu(
                    logits[:, child_id] - logits[:, parent_id]
                )
                loss += violation.mean()
        return loss

    def forward(self, x):
        logits = self.classifier(x)
        return logits

# Training loop
model = OntologyRegularizedClassifier(512, class_to_id, g)
optimizer = torch.optim.Adam(model.parameters())
ce_loss = nn.CrossEntropyLoss()

for batch_x, batch_y in dataloader:
    logits = model(batch_x)
    task_loss = ce_loss(logits, batch_y)
    reg_loss = model.ontology_loss(logits)
    total_loss = task_loss + 0.1 * reg_loss  # λ controls strength

    optimizer.zero_grad()
    total_loss.backward()
    optimizer.step()
```

---

## 4. Approach 2 — Ontology-Guided Information Extraction

Extract structured knowledge from text and validate it against an ontology.

```python
from anthropic import Anthropic
from pyshacl import validate
from rdflib import Graph, Namespace, RDF, Literal
from rdflib.namespace import XSD

client = Anthropic()
MED = Namespace("http://example.org/medical#")

ONTOLOGY_CONTEXT = """
You are extracting medical knowledge. Output ONLY valid JSON with this structure:
{
  "entities": [{"id": "unique_id", "type": "Doctor|Patient|Drug", "name": "..."}],
  "relations": [{"subject": "id", "predicate": "treats|prescribes|diagnoses", "object": "id"}]
}
Do not output anything else.
"""

def extract_to_rdf(text: str) -> Graph:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"{ONTOLOGY_CONTEXT}\n\nText: {text}"
        }]
    )

    import json
    extracted = json.loads(response.content[0].text)

    g = Graph()
    g.bind("med", MED)

    for ent in extracted["entities"]:
        subj = MED[ent["id"]]
        g.add((subj, RDF.type, MED[ent["type"]]))
        g.add((subj, MED.hasName, Literal(ent["name"])))

    for rel in extracted["relations"]:
        g.add((MED[rel["subject"]], MED[rel["predicate"]], MED[rel["object"]]))

    return g

def validate_against_ontology(data_g: Graph, shapes_path: str) -> tuple[bool, str]:
    shapes_g = Graph()
    shapes_g.parse(shapes_path)
    conforms, _, text = validate(data_g, shacl_graph=shapes_g)
    return conforms, text

# Pipeline
text = "Dr. Smith treated patient John for hypertension and prescribed Lisinopril."
data_graph = extract_to_rdf(text)
ok, report = validate_against_ontology(data_graph, "medical_shapes.ttl")
if ok:
    print("Extracted knowledge is valid")
else:
    print("Violations found:", report)
```

---

## 5. Approach 3 — Graph Neural Networks + Ontology

Use the ontology structure as the graph topology for a GNN.

```python
import torch
import torch.nn as nn
from torch_geometric.nn import GATConv
from torch_geometric.data import Data
from rdflib import Graph, RDFS, RDF, OWL, URIRef

def ontology_to_pyg(ontology_path: str) -> Data:
    g = Graph()
    g.parse(ontology_path)

    # Build node set from classes
    classes = list(g.subjects(RDF.type, OWL.Class))
    class_to_id = {str(c): i for i, c in enumerate(classes)}

    # Build edge set from subClassOf
    edges = []
    for s, _, o in g.triples((None, RDFS.subClassOf, None)):
        if str(s) in class_to_id and str(o) in class_to_id:
            edges.append([class_to_id[str(s)], class_to_id[str(o)]])
            edges.append([class_to_id[str(o)], class_to_id[str(s)]])  # undirected

    edge_index = torch.tensor(edges, dtype=torch.long).t().contiguous()

    # Initial features: random or from embeddings
    x = torch.randn(len(classes), 64)

    return Data(x=x, edge_index=edge_index), class_to_id

class OntologyGAT(nn.Module):
    def __init__(self, in_dim, hidden_dim, out_dim, heads=4):
        super().__init__()
        self.gat1 = GATConv(in_dim, hidden_dim, heads=heads)
        self.gat2 = GATConv(hidden_dim * heads, out_dim, heads=1)

    def forward(self, x, edge_index):
        x = torch.relu(self.gat1(x, edge_index))
        x = self.gat2(x, edge_index)
        return x

# Usage
data, class_to_id = ontology_to_pyg("medical.ttl")
model = OntologyGAT(in_dim=64, hidden_dim=32, out_dim=16)
node_embeddings = model(data.x, data.edge_index)

# node_embeddings[class_to_id["Doctor"]] = embedding for Doctor class
```

---

## 6. Approach 4 — Neural Theorem Provers (NTP)

Soft unification: instead of exact symbol matching, match via vector similarity.

```
Classic unification: Doctor = Doctor → match
NTP soft unification: sim(vec(Doctor), vec(Physician)) = 0.95 → soft match

This allows generalization: the system can prove new facts from approximate matches.
```

```python
# Simplified NTP idea
import torch
import torch.nn.functional as F

class SoftUnifier(torch.nn.Module):
    def __init__(self, vocab_size, dim):
        super().__init__()
        self.emb = torch.nn.Embedding(vocab_size, dim)

    def unify(self, a_idx: int, b_idx: int) -> torch.Tensor:
        """Returns similarity score (0 to 1) between two symbols."""
        a = self.emb(torch.tensor(a_idx))
        b = self.emb(torch.tensor(b_idx))
        return F.cosine_similarity(a.unsqueeze(0), b.unsqueeze(0))

    def prove(self, head_idx, body_idxs, threshold=0.5) -> bool:
        """Soft proof: head follows from body if all unifications are high."""
        scores = [self.unify(head_idx, b).item() for b in body_idxs]
        return all(s > threshold for s in scores)
```

---

## 7. Approach 5 — Ontology Constraints as Post-Processing

Force model output to respect ontology constraints after inference.

```python
from owlready2 import *
from rdflib import Graph
from owlrl import DeductiveClosure, OWLRL_Semantics

class OntologyConstrained:
    def __init__(self, model, ontology_path):
        self.model = model
        self.onto = get_ontology(ontology_path).load()

    def predict(self, x):
        raw_predictions = self.model(x)

        # Convert predictions to RDF triples
        g = self.predictions_to_rdf(raw_predictions)

        # Run OWL-RL inference
        DeductiveClosure(OWLRL_Semantics).expand(g)

        # Check consistency
        try:
            with self.onto:
                sync_reasoner_hermit()
            return raw_predictions  # consistent
        except OwlReadyInconsistentOntologyError:
            # Fall back to most confident consistent subset
            return self.find_consistent_subset(raw_predictions)

    def predictions_to_rdf(self, preds):
        g = Graph()
        # ... convert model output to triples
        return g

    def find_consistent_subset(self, preds):
        # Greedy: sort by confidence, add triples until inconsistency
        # ... implementation
        return preds
```

---

## Lab 9 (Neuro-Symbolic) — Ontology-Constrained NER

Build a Named Entity Recognizer that uses the medical ontology to:
1. Extract entities from clinical text
2. Validate them against SHACL shapes
3. Infer additional facts via OWL reasoning

```python
from anthropic import Anthropic
from rdflib import Graph, Namespace, RDF, Literal, URIRef
from pyshacl import validate
from owlready2 import *
import json

MED = Namespace("http://example.org/medical#")
client = Anthropic()

PROMPT = """Extract medical entities from this clinical note.
Return JSON: {"entities": [{"type": "Doctor|Patient|Drug|Diagnosis", "name": "..."}],
              "relations": [{"subject": "name", "pred": "treats|prescribes|diagnoses", "object": "name"}]}
Only output JSON.
"""

def run_pipeline(clinical_note: str):
    # Step 1: LLM extraction
    resp = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{"role": "user", "content": f"{PROMPT}\n\n{clinical_note}"}]
    )
    extracted = json.loads(resp.content[0].text)

    # Step 2: Build RDF
    g = Graph()
    g.bind("med", MED)
    entity_map = {}

    for ent in extracted["entities"]:
        safe_id = ent["name"].replace(" ", "_").lower()
        uri = MED[safe_id]
        entity_map[ent["name"]] = uri
        g.add((uri, RDF.type, MED[ent["type"]]))
        g.add((uri, MED.hasName, Literal(ent["name"])))

    for rel in extracted["relations"]:
        subj = entity_map.get(rel["subject"])
        obj  = entity_map.get(rel["object"])
        if subj and obj:
            g.add((subj, MED[rel["pred"]], obj))

    # Step 3: SHACL validation
    shapes_g = Graph()
    shapes_g.parse("medical_shapes.ttl")
    conforms, _, report = validate(g, shacl_graph=shapes_g)
    print(f"SHACL: {'OK' if conforms else 'VIOLATIONS'}")
    if not conforms:
        print(report)

    # Step 4: OWL-RL inference
    from owlrl import DeductiveClosure, OWLRL_Semantics
    schema_g = Graph()
    schema_g.parse("medical_ontology.ttl")
    combined = g + schema_g
    DeductiveClosure(OWLRL_Semantics).expand(combined)
    print(f"Triples after inference: {len(combined)}")

    return g

note = "Dr. Martinez treated patient Sarah Chen for Type 2 Diabetes and prescribed Metformin 500mg."
result = run_pipeline(note)
```

---

## Key Takeaways

1. Neuro-symbolic = neural for perception/generalization + symbolic for guarantees/interpretability
2. Ontology regularization: add parent ≥ child score constraint to the training loss
3. LLM extraction + SHACL validation is the most practical neuro-symbolic pipeline today
4. GNNs over OWL class hierarchies capture structural knowledge that embeddings miss
5. Post-processing with a reasoner enforces hard constraints without retraining
