# Logic and Set Theory for Ontology Engineers

> You can't understand OWL without understanding what it sits on top of.

---

## Why Logic Matters

An ontology is not a dictionary. It's a **formal logical theory**.
Every statement you write is a logical axiom. The reasoner is a theorem prover.

If you don't understand the logic, you'll write ontologies that:
- Are inconsistent (the reasoner says UNSAT)
- Infer things you didn't intend
- Miss inferences you expected

---

## 1. Propositional Logic (Warmup)

Variables: `P`, `Q`, `R` — each is true or false.

| Connective | Symbol | Meaning |
|---|---|---|
| AND | `P ∧ Q` | both true |
| OR | `P ∨ Q` | at least one true |
| NOT | `¬P` | negation |
| IMPLIES | `P → Q` | if P then Q |
| IFF | `P ↔ Q` | P exactly when Q |

**Key rule**: Modus Ponens
```
P → Q
P
------
∴ Q
```

---

## 2. First-Order Logic (FOL)

FOL adds **variables, quantifiers, predicates**.

```
∀x. Human(x) → Mortal(x)     -- all humans are mortal
∃x. Human(x) ∧ Programmer(x) -- some human is a programmer

Human(Socrates)               -- Socrates is human
∴ Mortal(Socrates)            -- inference: Socrates is mortal
```

### Predicates used in ontologies
- **Unary**: `Human(x)` — x is a Human (class membership)
- **Binary**: `worksAt(x, y)` — x works at y (properties)

### The Problem with Full FOL
FOL is **semi-decidable** — you can't guarantee a reasoner terminates.
This is why OWL uses **Description Logic** (a decidable fragment of FOL).

---

## 3. Set Theory — The Other Face of Ontology

Every ontology class is a **set of individuals**.

```
Human = { Socrates, Einstein, Turing, ... }
Mortal = { Socrates, Einstein, every dog, every fish, ... }
```

### Operations that map to ontology constructs

| Set Op | OWL Construct | Meaning |
|---|---|---|
| `A ⊆ B` | SubClassOf | A is a subclass of B |
| `A ∩ B` | ObjectIntersectionOf | things that are both A and B |
| `A ∪ B` | ObjectUnionOf | things that are A or B |
| `¬A` | ObjectComplementOf | things that are NOT A |
| `A = ∅` | Nothing | empty class |
| `A = U` | Thing | universal class |

### Practical example
```
Employee ⊆ Person           -- every Employee is a Person
Manager ⊆ Employee          -- every Manager is an Employee
∴ Manager ⊆ Person          -- inferred: Managers are Persons
```

---

## 4. Open World Assumption (OWA)

**This is the most important mindset shift for ontology engineers.**

### Closed World (databases)
> "If it's not in the database, it's false."

```sql
SELECT * FROM employees WHERE dept = 'AI'
-- returns nothing → assumes no AI employees exist
```

### Open World (ontologies)
> "If it's not stated, it's unknown — not false."

```turtle
:Alice a :Employee .
# Is Alice in the AI department? → UNKNOWN, not false
# The reasoner will NOT conclude she's not in AI
```

**Why this matters**: Ontologies represent **incomplete knowledge**.
You never have all the facts. The OWA respects that.

### Unique Name Assumption (UNA)
Databases: two different IDs = two different things.
OWL: `:Alice` and `:Dr_Smith` might be the **same person** unless you state `owl:differentFrom`.

---

## Lab 1.1 — FOL to Ontology Translation

**Task**: Translate these FOL sentences into OWL class axioms (Turtle syntax).

```
1. ∀x. Doctor(x) → HealthProfessional(x)
2. ∀x. Surgeon(x) → Doctor(x) ∧ Specialist(x)
3. ∀x. ∃y. Patient(x) → hasTreatingDoctor(x,y) ∧ Doctor(y)
4. ∀x. Patient(x) → ¬Doctor(x)
5. ∀x,y. treats(x,y) → Doctor(x) ∧ Patient(y)
```

**Expected Turtle output**:
```turtle
@prefix : <http://example.org/medical#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# 1
:Doctor rdfs:subClassOf :HealthProfessional .

# 2
:Surgeon rdfs:subClassOf [
    owl:intersectionOf ( :Doctor :Specialist )
] .

# 3
:Patient rdfs:subClassOf [
    owl:onProperty :hasTreatingDoctor ;
    owl:someValuesFrom :Doctor
] .

# 4
:Patient owl:disjointWith :Doctor .

# 5
:treats rdfs:domain :Doctor ;
        rdfs:range  :Patient .
```

---

## Lab 1.2 — OWA Reasoning Exercise

Given this knowledge base:
```
:Bob a :Person .
:Alice a :Person .
:Alice :knows :Bob .
```

Answer (under OWA):
1. Is Bob a Doctor? → **Unknown** (not stated, not impossible)
2. Does Alice know anyone other than Bob? → **Unknown**
3. Are Alice and Bob different people? → **Unknown** (no `owl:differentFrom`)
4. Is there a Person who doesn't know anyone? → **Unknown**

Now add these axioms and answer again:
```
:Person owl:disjointWith :Robot .
:Bob a :Robot .
```
5. Now what can be inferred about Bob? → **Inconsistency** (Bob is both Person and Robot which are disjoint)

---

## Key Takeaways

1. Ontology = formal logical theory, not just a schema
2. FOL is the foundation; OWL is a decidable subset
3. Classes = sets of individuals
4. Open World Assumption — absence of knowledge ≠ false
5. The reasoner is a theorem prover, not a query executor
