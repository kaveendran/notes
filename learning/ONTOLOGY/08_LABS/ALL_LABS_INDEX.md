# Labs Quick Reference

## Individual Lab Files

| Lab | File | Covers |
|-----|------|--------|
| Foundations | [[LAB_01_FOUNDATIONS]] | FOL translation, OWA, DL expressions, inconsistency tracing |
| RDF & OWL | [[LAB_02_RDF_OWL]] | rdflib, owlrl, owlready2, classification, inconsistency |
| SPARQL | [[LAB_03_SPARQL]] | Wikidata queries, Fuseki CRUD, introspection, REST API |
| SHACL | [[LAB_04_SHACL]] | Shapes, violations, API input guard, post-inference validation |
| KG Embeddings | [[LAB_05_KG_EMBEDDINGS]] | TransE, RotatE, PyKEEN, link prediction, clustering |
| AI Integration | [[LAB_06_AI_INTEGRATION]] | SPARQL chatbot, text→RDF pipeline, GraphRAG, constrained LLM |
| Digital Twins | [[LAB_07_DIGITAL_TWINS]] | SOSA/SSN, IoT simulator, OWL alerts, streaming twin |
| Final Project | [[LAB_08_FINAL_PROJECT]] | Full stack: OWL + SHACL + FastAPI + Claude + Docker |

---

## Setup First

```bash
# Create virtual environment
python -m venv ontology-env
source ontology-env/bin/activate  # or: ontology-env\Scripts\activate

# Core packages
pip install rdflib owlready2 owlrl pyshacl SPARQLWrapper

# AI packages
pip install anthropic langchain pykeen

# API packages
pip install fastapi uvicorn redis

# UI
pip install streamlit
```

---

## Lab Checklist

### Phase 1 — Logic and Foundations
- [ ] **Lab 1.1** — Translate FOL sentences to OWL Turtle axioms
- [ ] **Lab 1.2** — OWA reasoning exercise (what can/cannot be inferred)
- [ ] **Lab 2.1** — Write DL class expressions for 5 domain statements
- [ ] **Lab 2.2** — Trace tableau algorithm to find inconsistency

### Phase 2 — RDF and OWL
- [ ] **Lab 3.1** — Build first RDF graph with rdflib, query it
- [ ] **Lab 3.2** — Apply RDFS inference with owlrl
- [ ] **Lab 4.1** — OWL-RL classification with owlready2
- [ ] **Lab 4.2** — Detect inconsistency with HermiT
- [ ] **Lab 4.3** — Equivalent class inference (Surgeon auto-classification)

### Phase 3 — SPARQL
- [ ] **Lab 5.1** — SPARQL query against live Wikidata endpoint
- [ ] **Lab 5.2** — Run local Fuseki, load data, query via HTTP
- [ ] **Lab 5.3** — SPARQL for ontology introspection

### Phase 4 — SHACL
- [ ] **Lab 6.1** — Validate with pyshacl, see violations
- [ ] **Lab 6.2** — SHACL for API input validation (FastAPI)

### Phase 5 — Tools
- [ ] **Lab 7.1** — Full workflow: build → reason → query (owlready2)
- [ ] **Lab 7.2** — Load ontology in Protégé, run HermiT, explore inferred hierarchy

### Phase 6 — Knowledge Graphs
- [ ] **Lab 8.1** — Fetch Wikidata subgraph, store locally, query
- [ ] **Lab 8.2** — Train TransE with PyKEEN on your KG

### Phase 7 — AI Integration
- [ ] **Lab 9.1** — Build SPARQL-grounded chatbot with Claude
- [ ] **Lab 9.2** — Text → RDF extraction pipeline
- [ ] **Lab 9.3** — GraphRAG: community detection + LLM answering

### Phase 8 — Digital Twins
- [ ] **Lab 10.1** — Model a manufacturing floor in SOSA/SSN
- [ ] **Lab 10.2** — Simulate IoT sensor data → RDF → OWL inference → alerts

### Final Project
- [ ] Build complete healthcare ontology (OWL 2 DL)
- [ ] SHACL shapes for all classes
- [ ] FastAPI object layer with SPARQL backend
- [ ] HermiT reasoning integration
- [ ] Claude agent with ontology tools
- [ ] Audit trail
- [ ] Streamlit UI
- [ ] Docker Compose deployment

---

## Quick Code Snippets

### Parse and query RDF
```python
from rdflib import Graph
g = Graph()
g.parse("data.ttl", format="turtle")
results = g.query("SELECT ?s ?p ?o WHERE { ?s ?p ?o } LIMIT 10")
for row in results: print(row)
```

### Run OWL-RL reasoning
```python
from rdflib import Graph
from owlrl import DeductiveClosure, OWLRL_Semantics
g = Graph()
g.parse("ontology.ttl")
DeductiveClosure(OWLRL_Semantics).expand(g)
```

### owlready2 with HermiT
```python
from owlready2 import *
onto = get_ontology("file:///path/to/ontology.owl").load()
sync_reasoner_hermit()
```

### SHACL validation
```python
from pyshacl import validate
conforms, graph, text = validate(data_g, shacl_graph=shapes_g)
```

### SPARQL to Wikidata
```python
from SPARQLWrapper import SPARQLWrapper, JSON
sp = SPARQLWrapper("https://query.wikidata.org/sparql")
sp.setReturnFormat(JSON)
sp.setQuery("SELECT * WHERE { ?s ?p ?o } LIMIT 5")
print(sp.query().convert())
```

### Claude with tools
```python
from anthropic import Anthropic
client = Anthropic()
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=[...],
    messages=[{"role": "user", "content": "..."}]
)
```
