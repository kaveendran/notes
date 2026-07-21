# Description Logic — The Math Behind OWL

> OWL is Description Logic with XML/Turtle syntax. If you understand DL, you own OWL.

---

## Why Description Logic?

FOL is too powerful — reasoning is undecidable.
Description Logic (DL) is a **carefully chosen fragment of FOL** where reasoning is:
- **Decidable** — the algorithm always terminates
- **Tractable** — runs in polynomial or exponential time (depending on the DL)

The tradeoff: you lose some expressivity, but gain **guarantee of completeness**.

---

## 1. DL Alphabet

| Symbol | Name | Meaning |
|---|---|---|
| `A`, `B`, `C` | Atomic concepts | Classes (sets) |
| `r`, `s` | Roles | Properties (binary relations) |
| `a`, `b`, `c` | Individuals | Named objects |
| `⊤` | Top | owl:Thing (everything) |
| `⊥` | Bottom | owl:Nothing (empty) |

---

## 2. The DL Family — From Weak to Strong

```
AL → ALC → ALCI → ALCQ → ALCQI → SHIQ → SHOIQ → SROIQ
                                               ↑
                                           This is OWL 2 DL
```

### ALC (the base)
The smallest useful DL. Supports:
- `¬C` — complement (NOT)
- `C ⊓ D` — intersection (AND)
- `C ⊔ D` — union (OR)
- `∃r.C` — existential restriction (some)
- `∀r.C` — universal restriction (all)

```
Doctor ⊓ ¬Surgeon         -- doctors who are NOT surgeons
∃treats.Patient            -- something that treats at least one Patient
∀treats.Patient            -- something that treats ONLY Patients
```

### Extensions added by each letter

| Letter | Extension | OWL Equivalent |
|---|---|---|
| `S` | Transitive roles | owl:TransitiveProperty |
| `H` | Role hierarchy | rdfs:subPropertyOf |
| `I` | Inverse roles | owl:inverseOf |
| `O` | Nominals (one-of) | owl:oneOf |
| `Q` | Qualified number restrictions | owl:qualifiedCardinality |
| `R` | Complex role inclusion | owl:propertyChainAxiom |

### SROIQ = OWL 2 Full DL
```
S = ALC + transitive roles
R = complex role inclusions
O = nominals
I = inverse roles
Q = qualified cardinality
```

---

## 3. The TBox and ABox

### TBox (Terminological Box) — The Schema
Axioms about classes and their relationships.

```
Doctor ⊑ HealthProfessional         -- Doctor is a subclass of HealthProfessional
Surgeon ⊑ Doctor ⊓ Specialist       -- Surgeon is a Doctor AND a Specialist
Patient ⊑ ∃hasTreatingDoctor.Doctor -- every Patient has at least one Doctor treating them
```

### ABox (Assertional Box) — The Data
Axioms about specific individuals.

```
Doctor(alice)                        -- alice is a Doctor
hasTreatingDoctor(bob, alice)        -- bob's treating doctor is alice
```

### RBox (Role Box) — Role Axioms
```
hasTreatingDoctor ⊑ knows           -- treating doctor implies knowing
isPartOf ∘ isPartOf ⊑ isPartOf      -- transitivity via role chain
```

---

## 4. Reasoning Services

Given a TBox + ABox + RBox, a DL reasoner can answer:

| Service | Question | Example |
|---|---|---|
| **Satisfiability** | Is class C consistent? | Can something be `Doctor ⊓ ¬HealthProfessional`? |
| **Classification** | What is C a subclass of? | Where does `Surgeon` fit in the hierarchy? |
| **Instance checking** | Is `a` an instance of `C`? | Is `alice` a `Specialist`? |
| **Retrieval** | What instances satisfy `C`? | Get all instances of `∃treats.Cancer` |
| **Realization** | What is the most specific class of `a`? | What is `alice` most specifically? |

---

## 5. Tableau Algorithm (How Reasoning Actually Works)

The reasoner builds a **completion graph** and tries to derive a contradiction (UNSAT) or show none exists (SAT).

### Example: Is `Doctor ⊓ ¬Doctor` satisfiable?

**Step 1**: Assume `x : Doctor ⊓ ¬Doctor`
**Step 2**: Apply ⊓-rule → `x : Doctor` AND `x : ¬Doctor`
**Step 3**: CLASH — x is both Doctor and NOT Doctor
**Step 4**: UNSAT — the class is empty (owl:Nothing)

### Example: Classify `Surgeon`

Given:
```
Surgeon ⊑ Doctor
Doctor ⊑ HealthProfessional
```

**Step 1**: Can `Surgeon ⊑ HealthProfessional` be derived?
**Step 2**: For any x, if `Surgeon(x)` → `Doctor(x)` (by rule 1) → `HealthProfessional(x)` (by rule 2)
**Step 3**: Yes. Classifier adds `Surgeon ⊑ HealthProfessional` to the hierarchy.

---

## 6. Complexity Reference

| DL | Reasoning Complexity | Used In |
|---|---|---|
| EL | P (polynomial) | SNOMED CT, Gene Ontology |
| ALC | EXPTIME | Most teaching ontologies |
| SHIQ | EXPTIME | OWL 1 DL |
| SROIQ | N2EXPTIME | OWL 2 DL |
| OWL Full | Undecidable | Don't use for reasoning |

**Practical rule**: If your ontology is huge (millions of concepts), use an EL reasoner (ELK). For expressiveness, use SROIQ reasoners (HermiT, Pellet).

---

## Lab 2.1 — DL Expression Writing

Write DL expressions for these natural language statements:

1. "A Cardiologist is a Doctor who specializes in heart conditions"
2. "Every ICU patient must have at least 2 assigned nurses"
3. "A Head Surgeon supervises at most 5 surgeons"
4. "Emergency patients are treated only by on-call doctors"
5. "A Hospital is an organization that has at least one Doctor and at least one Patient"

**Answers**:
```
1. Cardiologist ≡ Doctor ⊓ ∃specializes.HeartCondition

2. ICUPatient ⊑ (≥2 assignedNurse.Nurse)

3. HeadSurgeon ⊑ (≤5 supervises.Surgeon)

4. EmergencyPatient ⊑ ∀treatedBy.OnCallDoctor

5. Hospital ≡ Organization ⊓ (∃has.Doctor) ⊓ (∃has.Patient)
```

---

## Lab 2.2 — Spot the Inconsistency

```
Vegetarian ⊑ ¬MeatEater
PescatarianMeatEater ⊑ MeatEater
PescatarianVegetarian ⊑ Vegetarian ⊓ PescatarianMeatEater

alice : PescatarianVegetarian
```

Trace the tableau algorithm to show this is UNSAT.

**Trace**:
```
1. alice : PescatarianVegetarian
2. alice : Vegetarian ⊓ PescatarianMeatEater   (by PescatarianVegetarian definition)
3. alice : Vegetarian                            (by ⊓-rule)
4. alice : PescatarianMeatEater                 (by ⊓-rule)
5. alice : ¬MeatEater                           (by Vegetarian ⊑ ¬MeatEater)
6. alice : MeatEater                            (by PescatarianMeatEater ⊑ MeatEater)
7. CLASH: alice : MeatEater AND alice : ¬MeatEater
→ INCONSISTENT KB
```

---

## Key Takeaways

1. DL = decidable fragment of FOL — you get completeness guarantees
2. OWL 2 DL = SROIQ — the most expressive decidable DL
3. TBox (schema) + ABox (data) + RBox (roles) = complete KB
4. The tableau algorithm is how reasoners work
5. EL for scale, SROIQ for expressiveness — choose wisely
