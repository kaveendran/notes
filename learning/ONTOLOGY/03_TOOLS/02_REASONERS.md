# Reasoners — Running Inference Engines in Production

> A reasoner is a theorem prover over your ontology. Knowing how to configure and debug one is the difference between an ontology that works and one that silently lies.

---

## 1. What a Reasoner Does (Precisely)

Given a TBox + ABox + RBox, a reasoner computes:

```
INPUT:  Asserted axioms (what you wrote)
OUTPUT: Inferred axioms (what follows logically)

Examples of inference:
- A ⊑ B, B ⊑ C  →  infer A ⊑ C                  (subclass transitivity)
- Surgeon ≡ Doctor ⊓ Specialist, alice:Doctor, alice:Specialist
                  →  infer alice:Surgeon            (automatic classification)
- hasTreatingDoctor ⊑ knows, alice hasTreatingDoctor bob
                  →  infer alice knows bob          (property chain)
```

The reasoner also detects **inconsistency** — when the KB contradicts itself.

---

## 2. Reasoner Algorithms

### Tableau (HermiT, Pellet, FaCT++)
Builds a completion graph representing a possible model. Tries every branch until:
- A model is found (SAT) → consistent
- All branches hit contradictions (CLASH) → UNSAT

**Hypertableau** (HermiT's variant): more efficient, fewer non-deterministic splits.

### Rule-based (ELK, Whelk)
For EL profile only. Applies a set of completion rules forward until fixpoint.
No branching → polynomial time, but less expressive.

```
Rule: A ⊑ B, B ⊑ C  →  A ⊑ C
Rule: A ⊑ ∃r.B, B ⊑ C  →  propagate membership
```

---

## 3. Reasoner Configuration in Python

### HermiT via owlready2

```python
from owlready2 import *

onto = get_ontology("file:///path/to/ontology.owl").load()

# Basic classification
sync_reasoner_hermit()

# With property value inference
sync_reasoner_hermit(infer_property_values=True)

# With data property values
sync_reasoner_hermit(infer_data_property_values=True)

# Check consistency explicitly
try:
    sync_reasoner_hermit()
    print("Consistent")
except OwlReadyInconsistentOntologyError as e:
    print("INCONSISTENT:", e)
```

### Pellet via owlready2

```python
from owlready2 import *

onto = get_ontology("file:///path/to/ontology.owl").load()

# Pellet (needs Java)
sync_reasoner_pellet(infer_property_values=True)

# Get explanation for an inconsistency
# (Pellet's main advantage over HermiT)
```

### ELK (via Java subprocess or Jena)

```python
import subprocess
import json

# Use ELK via ROBOT command line tool
result = subprocess.run([
    "robot", "reason",
    "--input", "ontology.owl",
    "--reasoner", "ELK",
    "--output", "inferred.owl"
], capture_output=True, text=True)

print(result.stdout)
print(result.stderr)
```

### OWL-RL (pure Python, no Java needed)

```python
from rdflib import Graph
from owlrl import DeductiveClosure, OWLRL_Semantics, RDFS_Semantics

g = Graph()
g.parse("ontology.ttl", format="turtle")

# RDFS inference only
DeductiveClosure(RDFS_Semantics).expand(g)

# OWL-RL inference (subset of OWL 2 RL profile)
DeductiveClosure(OWLRL_Semantics).expand(g)

# Count inferred triples
print(f"Total triples after inference: {len(g)}")
```

---

## 4. Debugging Inconsistencies

### Finding the clash with Pellet EXPLAIN

```python
from owlready2 import *

onto = get_ontology("file:///broken.owl").load()

try:
    sync_reasoner_pellet()
except OwlReadyInconsistentOntologyError:
    # Pellet can provide explanation
    # Use ROBOT explain for detailed output
    pass
```

```bash
# ROBOT explanation (most useful debug tool)
robot explain \
  --input broken.owl \
  --reasoner pellet \
  --explanation explanation.ofn

cat explanation.ofn
```

### Common causes of UNSAT

| Symptom | Likely cause |
|---|---|
| Class is `owl:Nothing` after reasoning | Conflicting restrictions or disjoint violation |
| Inconsistent individual | Individual asserted to two disjoint classes |
| Property domain/range clash | Individual of wrong type used in property |
| Circular equivalent class | A ≡ B, B ≡ ¬A |
| Cardinality contradiction | `min 3 treats` and `max 1 treats` on same class |

### Debugging workflow

```python
from owlready2 import *

onto = get_ontology("file:///broken.owl").load()

# Step 1: Check which classes became Nothing
sync_reasoner_hermit()
for cls in onto.classes():
    if owl.Nothing in cls.equivalent_to:
        print(f"UNSATISFIABLE: {cls.name}")

# Step 2: Check individuals
for ind in onto.individuals():
    if not ind.is_a:
        print(f"PROBLEM individual: {ind.name}")
```

---

## 5. Benchmarking Reasoners

```python
import time
from owlready2 import *

ONTOLOGIES = [
    ("small", "file:///small.owl"),
    ("medium", "file:///medium.owl"),
    ("large", "file:///large.owl"),
]

REASONERS = {
    "hermit": sync_reasoner_hermit,
    "pellet": sync_reasoner_pellet,
}

for name, path in ONTOLOGIES:
    for r_name, r_fn in REASONERS.items():
        # Fresh load each time
        default_world.__exit__(None, None, None)
        default_world.__init__()

        onto = get_ontology(path).load()
        start = time.perf_counter()
        try:
            r_fn()
            elapsed = time.perf_counter() - start
            print(f"{name} / {r_name}: {elapsed:.2f}s — OK")
        except Exception as e:
            elapsed = time.perf_counter() - start
            print(f"{name} / {r_name}: {elapsed:.2f}s — ERROR: {e}")
```

---

## 6. Incremental Reasoning

When your ontology updates frequently, re-running the full reasoner is expensive.

```python
from owlready2 import *

onto = get_ontology("file:///medical.owl").load()
sync_reasoner_hermit()

# Add a new individual — only needs incremental update
with onto:
    new_patient = onto.Patient("new_patient_001")
    new_patient.hasAge = [28]

# Pellet supports true incremental reasoning
# HermiT always does full reasoning — use Pellet for incremental
sync_reasoner_pellet()

# Only the delta is re-reasoned (Pellet's advantage)
```

---

## 7. Choosing a Reasoner

| Scenario | Use |
|---|---|
| Dev/testing, small ontology | HermiT (most correct) |
| Need to explain why something is inconsistent | Pellet |
| Biomedical ontology (SNOMED, Gene Ontology) | ELK |
| Large-scale KG, millions of concepts | ELK or Whelk |
| Need full OWL 2 DL + speed balance | FaCT++ |
| No Java, pure Python stack | OWL-RL (limited profile) |
| Production + reasoning via SPARQL | Stardog (built-in, handles OWL 2 SL) |

---

## Lab: Compare Reasoners on the Same Ontology

```python
from owlready2 import *
import time

OWL_PATH = "file:///hospital.owl"

def run_reasoner(name, fn):
    default_world.__exit__(None, None, None)
    default_world.__init__()
    onto = get_ontology(OWL_PATH).load()

    start = time.perf_counter()
    fn()
    elapsed = time.perf_counter() - start

    classes_inferred = sum(1 for c in onto.classes()
                           if len(c.equivalent_to) > 0)
    return elapsed, classes_inferred

for name, fn in [("HermiT", sync_reasoner_hermit),
                 ("Pellet", sync_reasoner_pellet)]:
    t, ci = run_reasoner(name, fn)
    print(f"{name}: {t:.3f}s | classes with inferences: {ci}")
```

**Expected output**:
```
HermiT: 0.8s | classes with inferences: 12
Pellet: 1.2s | classes with inferences: 12
```
Both give identical results. Pellet is slower but gives explanations.

---

## Key Takeaways

1. HermiT for correctness, Pellet for debugging, ELK for scale — pick based on your need
2. OWL-RL is the escape hatch when you can't use Java
3. `robot explain` is the best tool for diagnosing UNSAT — use it first
4. Incremental reasoning matters at scale — Pellet supports it, HermiT doesn't
5. Domain/range constraints are the most common source of surprising inferences
