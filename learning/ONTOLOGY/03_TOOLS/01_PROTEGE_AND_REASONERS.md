# Protégé, Reasoners, and Triple Stores

> The toolchain: Protégé to author, reasoners to infer, triple stores to persist.

---

## 1. Protégé — The Ontology IDE

Protégé is the standard tool for building and editing OWL ontologies visually.

**Download**: https://protege.stanford.edu/

### Key Tabs in Protégé

| Tab | Purpose |
|---|---|
| **Classes** | Browse/edit class hierarchy |
| **Object Properties** | Define object properties |
| **Data Properties** | Define datatype properties |
| **Individuals** | Create/edit instances |
| **OWLViz** | Visual graph of class hierarchy |
| **OntoGraf** | Full ontology graph |
| **DL Query** | Ad-hoc DL queries |
| **SPARQL** | Run SPARQL over the ontology |

### Essential Workflow
```
1. Create ontology (File → New Ontology)
2. Set IRI (e.g., http://example.org/my-ontology#)
3. Create class hierarchy in Classes tab
4. Add properties
5. Add individuals
6. Run reasoner (Reasoner → HermiT/Pellet)
7. Check inferred hierarchy (Classes tab → Inferred)
8. Save as .ttl or .owl
```

### DL Query in Protégé
```
# Find all Surgeons who treat at least one ICUPatient
Surgeon and (treats some ICUPatient)

# Find everything that is a Doctor but not a Surgeon
Doctor and not Surgeon

# Find Doctors with more than 10 patients
Doctor and (treats min 10 Patient)
```

---

## 2. Reasoners Compared

### HermiT
- **DL**: OWL 2 DL (SROIQ)
- **Algorithm**: Hypertableau
- **Strengths**: Correct, handles full OWL 2
- **Weaknesses**: Slow on large ontologies
- **Best for**: Development, testing, smaller ontologies

### Pellet
- **DL**: OWL 2 DL
- **Algorithm**: Tableau + incremental
- **Strengths**: Incremental reasoning, explanations for inconsistencies
- **Weaknesses**: Slower than ELK
- **Best for**: When you need explanation for violations

### ELK
- **DL**: OWL 2 EL
- **Algorithm**: Rule-based (not tableau)
- **Strengths**: Extremely fast — handles millions of concepts
- **Weaknesses**: Less expressive (no inverse props, no number restrictions)
- **Best for**: SNOMED CT, Gene Ontology, large biomedical ontologies

### Whelk
- **DL**: OWL 2 EL
- **Algorithm**: Concurrent rule-based
- **Strengths**: Parallel, very fast
- **Best for**: Large-scale EL ontologies needing speed

### FaCT++
- **DL**: OWL 2 DL
- **Algorithm**: Optimized tableau
- **Strengths**: Good performance on large class hierarchies
- **Best for**: Classification-heavy tasks

---

## 3. Triple Stores — The Database Layer

### Apache Jena Fuseki (Open Source)
The reference implementation. Good for development.

```bash
# Docker
docker run -p 3030:3030 stain/jena-fuseki

# Create dataset
curl -X POST http://localhost:3030/$/datasets \
     -d "dbName=medical&dbType=mem"

# Load data
curl -X POST -H "Content-Type: text/turtle" \
     --data-binary @medical.ttl \
     http://localhost:3030/medical/data

# SPARQL endpoint: http://localhost:3030/medical/sparql
# Update endpoint: http://localhost:3030/medical/update
```

### Oxigraph (Lightweight, Rust-based)
```bash
docker run -p 7878:7878 ghcr.io/oxigraph/oxigraph --location /data serve

# SPARQL: http://localhost:7878/query
```

### Neo4j (Graph DB + RDF via n10s plugin)
```bash
# With n10s (Neosemantics) plugin for RDF support
docker run -p 7474:7474 -p 7687:7687 \
    -e NEO4J_PLUGINS='["n10s"]' \
    neo4j:latest

# Initialize RDF config
CALL n10s.graphconfig.init({handleVocabUris: 'MAP'})

# Import RDF
CALL n10s.rdf.import.fetch("file:///medical.ttl", "Turtle")

# Query with Cypher
MATCH (d:Doctor)-[:treats]->(p:Patient)
RETURN d.name, p.name
```

### Stardog (Enterprise, best reasoning)
```bash
docker run -p 5820:5820 stardog/stardog

# Create DB with reasoning enabled
stardog-admin db create -o reasoning.type=SL -n medical

# Load
stardog data add medical medical.ttl

# Query with inference
stardog query --reasoning medical \
  "SELECT * WHERE { ?s a :Doctor }"
```

### GraphDB (Good UI, enterprise)
```bash
docker run -p 7200:7200 ontotext/graphdb:latest
# Access at http://localhost:7200
```

### Comparison

| Store | Scale | Reasoning | License | Best For |
|---|---|---|---|---|
| Fuseki | Medium | Basic (RDFS/OWL-RL) | Apache | Dev/research |
| Oxigraph | Small-Medium | Basic | Apache | Lightweight use |
| Neo4j + n10s | Large | None native | GPL/Commercial | Graph algorithms |
| Stardog | Enterprise | Full OWL 2 DL | Commercial | Production KGs |
| GraphDB | Enterprise | OWL 2 | Commercial | Enterprise |
| Amazon Neptune | Cloud | Basic | AWS | Cloud-native |

---

## 4. Python Ecosystem

```python
# RDFLib — the foundation
from rdflib import Graph, Namespace, RDF, OWL, RDFS

# owlready2 — OWL with Python-native API
from owlready2 import get_ontology, sync_reasoner_hermit

# pyshacl — SHACL validation
from pyshacl import validate

# SPARQLWrapper — query any endpoint
from SPARQLWrapper import SPARQLWrapper, JSON

# PyKEEN — knowledge graph embeddings
from pykeen.pipeline import pipeline

# LangChain + KG
from langchain.graphs import RdfGraph
from langchain.chains import GraphSparqlQAChain
```

---

## Lab 7.1 — Full Workflow: Build → Reason → Query

```python
from owlready2 import *

# 1. Create ontology
onto = get_ontology("http://example.org/hospital.owl")

with onto:
    # Classes
    class Person(Thing): pass
    class Doctor(Person): pass
    class Specialist(Person): pass
    class Surgeon(Doctor, Specialist): pass
    class Patient(Person): pass
    AllDisjoint([Doctor, Patient])
    
    # Properties
    class treats(ObjectProperty):
        domain = [Doctor]
        range = [Patient]
    
    class hasSpecialty(DataProperty):
        domain = [Doctor]
        range = [str]
    
    # Individuals
    alice = Doctor("alice", hasSpecialty=["Cardiology"])
    bob = Patient("bob")
    carol = Surgeon("carol", hasSpecialty=["Neurosurgery"])
    
    alice.treats.append(bob)
    carol.treats.append(bob)

# 2. Run reasoner
sync_reasoner_hermit(infer_property_values=True)

# 3. Check inferred types
print("carol's types:", [c.name for c in carol.is_a])
# [Surgeon, Doctor, Specialist, Person, Thing]

# 4. Query with SPARQL
from rdflib import Graph
g = default_world.as_rdflib_graph()

result = g.query("""
    PREFIX ex: <http://example.org/hospital.owl#>
    SELECT ?doctor ?specialty WHERE {
        ?doctor a ex:Doctor ;
                ex:hasSpecialty ?specialty .
    }
""")
for row in result:
    print(row)

# 5. Save
onto.save(file="hospital.owl", format="rdfxml")
```

---

## Key Takeaways

1. Protégé = your IDE for ontologies — use it to prototype before coding
2. Reasoner choice: ELK for scale, HermiT for correctness, Pellet for explanations
3. Triple store choice: Fuseki for dev, Stardog/GraphDB for production
4. owlready2 = Pythonic OWL authoring + reasoning (HermiT/Pellet built in)
5. The stack: owlready2 → rdflib → SPARQLWrapper → Fuseki/Stardog
