# Lab 01 — Logic, Sets, and Description Logic

> These labs cover modules 01–02. By the end you can write formal DL expressions and trace reasoner steps manually.

---

## Lab 1.1 — FOL to OWL Turtle Translation

**Task**: Translate the following FOL sentences to OWL Turtle axioms.

```
1. ∀x. Doctor(x) → HealthProfessional(x)
2. ∀x. Surgeon(x) → Doctor(x) ∧ Specialist(x)
3. ∀x. ∃y. Patient(x) → hasTreatingDoctor(x,y) ∧ Doctor(y)
4. ∀x. Patient(x) → ¬Doctor(x)
5. ∀x,y. treats(x,y) → Doctor(x) ∧ Patient(y)
6. ∀x. HeadSurgeon(x) → Surgeon(x) ∧ (∃supervises.Surgeon)(x)
7. ∀x. ICUPatient(x) → Patient(x) ∧ (≥2 assignedNurse.Nurse)(x)
```

**Solution**:

```turtle
@prefix : <http://example.org/medical#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# 1. SubClassOf
:Doctor rdfs:subClassOf :HealthProfessional .

# 2. Intersection
:Surgeon rdfs:subClassOf [
    owl:intersectionOf ( :Doctor :Specialist )
] .

# 3. Existential restriction
:Patient rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasTreatingDoctor ;
    owl:someValuesFrom :Doctor
] .

# 4. Disjoint
:Patient owl:disjointWith :Doctor .

# 5. Domain and range
:treats rdfs:domain :Doctor ;
        rdfs:range  :Patient .

# 6. Subclass with existential
:HeadSurgeon rdfs:subClassOf :Surgeon ;
             rdfs:subClassOf [
                 a owl:Restriction ;
                 owl:onProperty :supervises ;
                 owl:someValuesFrom :Surgeon
             ] .

# 7. Min cardinality
:ICUPatient rdfs:subClassOf :Patient ;
            rdfs:subClassOf [
                a owl:Restriction ;
                owl:onProperty :assignedNurse ;
                owl:minQualifiedCardinality "2"^^xsd:nonNegativeInteger ;
                owl:onClass :Nurse
            ] .
```

---

## Lab 1.2 — OWA Reasoning Exercise

Given this knowledge base:

```turtle
:Bob a :Person .
:Alice a :Person .
:Alice :knows :Bob .
```

**Answer under Open World Assumption**:

| Question | Answer | Reason |
|---|---|---|
| Is Bob a Doctor? | Unknown | Not stated, not impossible |
| Does Alice know anyone besides Bob? | Unknown | OWA: absence ≠ false |
| Are Alice and Bob different people? | Unknown | No `owl:differentFrom` |
| Is there a Person who knows no one? | Unknown | Bob's relations are unstated |

Now add:
```turtle
:Person owl:disjointWith :Robot .
:Bob a :Robot .
```

| Question | Answer | Reason |
|---|---|---|
| Is the KB consistent? | **No** | Bob is both Person and Robot — CLASH |

**Trace**:
```
1. :Bob a :Person          (asserted)
2. :Bob a :Robot           (asserted)
3. :Person owl:disjointWith :Robot   (schema axiom)
4. By disjointness: no individual can be both Person and Robot
5. Bob violates this → INCONSISTENT ONTOLOGY
```

---

## Lab 2.1 — Description Logic Expression Writing

Write DL expressions for:

```
1. "A Cardiologist is a Doctor who specializes in heart conditions"
2. "Every ICU patient must have at least 2 assigned nurses"
3. "A Head Surgeon supervises at most 5 surgeons"
4. "Emergency patients are treated only by on-call doctors"
5. "A Hospital is an organization that has at least one Doctor and one Patient"
6. "An attending physician is a Doctor who works at exactly one Hospital"
7. "A specialist is a Doctor who has no general patients"
```

**Answers**:

```
1. Cardiologist ≡ Doctor ⊓ ∃specializes.HeartCondition

2. ICUPatient ⊑ (≥2 assignedNurse.Nurse)

3. HeadSurgeon ⊑ (≤5 supervises.Surgeon)

4. EmergencyPatient ⊑ ∀treatedBy.OnCallDoctor

5. Hospital ≡ Organization ⊓ (∃has.Doctor) ⊓ (∃has.Patient)

6. AttendingPhysician ≡ Doctor ⊓ (=1 worksAt.Hospital)

7. Specialist ≡ Doctor ⊓ ∀treats.SpecialistPatient
```

---

## Lab 2.2 — Spot the Inconsistency (Full Trace)

```
KB:
  Vegetarian ⊑ ¬MeatEater
  PescatarianMeatEater ⊑ MeatEater
  PescatarianVegetarian ≡ Vegetarian ⊓ PescatarianMeatEater
  alice : PescatarianVegetarian
```

**Tableau trace**:

```
Step 1:  alice : PescatarianVegetarian               (ABox assertion)
Step 2:  alice : Vegetarian ⊓ PescatarianMeatEater   (by equiv class definition)
Step 3a: alice : Vegetarian                           (⊓-decomposition)
Step 3b: alice : PescatarianMeatEater                 (⊓-decomposition)
Step 4:  alice : ¬MeatEater                           (Vegetarian ⊑ ¬MeatEater)
Step 5:  alice : MeatEater                            (PescatarianMeatEater ⊑ MeatEater)
Step 6:  CLASH: alice : MeatEater ∧ alice : ¬MeatEater
→ All branches closed → UNSAT → Inconsistent KB
```

---

## Lab 2.3 — Code: Verify with owlready2

```python
from owlready2 import *

onto = get_ontology("http://example.org/food.owl")

with onto:
    class MeatEater(Thing): pass
    class Vegetarian(Thing):
        equivalent_to = [Thing & Not(MeatEater)]

    class PescatarianMeatEater(MeatEater): pass

    class PescatarianVegetarian(Thing):
        equivalent_to = [Vegetarian & PescatarianMeatEater]

    alice = PescatarianVegetarian("alice")

try:
    sync_reasoner_hermit()
    print("Consistent")
except OwlReadyInconsistentOntologyError:
    print("INCONSISTENT — HermiT confirmed the clash!")

# Expected: INCONSISTENT
```

---

## Lab 2.4 — Build a Consistent Hierarchy

Build a medical class hierarchy with these constraints and verify it's consistent:

```
Requirements:
- Doctor, Nurse, Patient are all Person
- Doctor and Patient are disjoint
- Nurse and Patient are disjoint
- Surgeon is a Doctor AND Specialist
- ICUNurse is a Nurse who works only in ICU units
- ResidentDoctor is a Doctor with exactly 1 supervisor (another Doctor)
- Create 3 individuals that satisfy all constraints
```

```python
from owlready2 import *

onto = get_ontology("http://example.org/hospital.owl")

with onto:
    class Person(Thing): pass
    class Doctor(Person): pass
    class Nurse(Person): pass
    class Patient(Person): pass
    class Specialist(Person): pass
    class Surgeon(Doctor, Specialist): pass

    AllDisjoint([Doctor, Patient])
    AllDisjoint([Nurse, Patient])

    class worksIn(ObjectProperty):
        domain = [Nurse]

    class ICUUnit(Thing): pass

    class ICUNurse(Nurse):
        equivalent_to = [Nurse & (worksIn.only(ICUUnit))]

    class supervises(ObjectProperty):
        domain = [Doctor]
        range = [Doctor]

    class ResidentDoctor(Doctor):
        equivalent_to = [Doctor & (supervises.exactly(1, Doctor))]

    # Individuals
    alice = Doctor("alice")
    bob = Patient("bob")
    carol = Surgeon("carol")
    icu_ward = ICUUnit("icu_ward_1")
    diana = ICUNurse("diana")
    diana.worksIn.append(icu_ward)

    AllDifferent([alice, bob, carol, diana])

sync_reasoner_hermit(infer_property_values=True)
print("Consistent!")
for cls in onto.classes():
    print(f"  {cls.name} ⊑ {[p.name for p in cls.is_a if p != owl.Thing]}")
```
