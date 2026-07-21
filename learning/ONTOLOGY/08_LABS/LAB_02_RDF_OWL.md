# Lab 02 — RDF, RDFS, and OWL

> These labs cover modules 03–05. By the end you can build, load, reason over, and query OWL ontologies in Python.

---

## Lab 3.1 — Build Your First RDF Graph

```python
from rdflib import Graph, Namespace, RDF, RDFS, OWL, Literal
from rdflib.namespace import XSD

# 1. Create a graph
g = Graph()

# 2. Define namespaces
MED = Namespace("http://example.org/medical#")
g.bind("med", MED)
g.bind("owl", OWL)
g.bind("rdfs", RDFS)

# 3. Declare classes
g.add((MED.Person, RDF.type, OWL.Class))
g.add((MED.Doctor, RDF.type, OWL.Class))
g.add((MED.Patient, RDF.type, OWL.Class))
g.add((MED.Doctor, RDFS.subClassOf, MED.Person))
g.add((MED.Patient, RDFS.subClassOf, MED.Person))

# 4. Add labels
g.add((MED.Doctor, RDFS.label, Literal("Doctor", lang="en")))
g.add((MED.Patient, RDFS.label, Literal("Patient", lang="en")))

# 5. Declare a property
g.add((MED.treats, RDF.type, OWL.ObjectProperty))
g.add((MED.treats, RDFS.domain, MED.Doctor))
g.add((MED.treats, RDFS.range, MED.Patient))

# 6. Add data property
g.add((MED.hasAge, RDF.type, OWL.DatatypeProperty))
g.add((MED.hasAge, RDFS.domain, MED.Person))
g.add((MED.hasAge, RDFS.range, XSD.integer))

# 7. Add individuals
g.add((MED.alice, RDF.type, MED.Doctor))
g.add((MED.alice, MED.hasAge, Literal(42, datatype=XSD.integer)))
g.add((MED.bob, RDF.type, MED.Patient))
g.add((MED.bob, MED.hasAge, Literal(35, datatype=XSD.integer)))
g.add((MED.alice, MED.treats, MED.bob))

# 8. Query
print(f"Total triples: {len(g)}")

result = g.query("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?doctor ?patient WHERE {
        ?doctor a med:Doctor ;
                med:treats ?patient .
    }
""")
for row in result:
    print(f"{row.doctor.split('#')[1]} treats {row.patient.split('#')[1]}")

# 9. Save
g.serialize("medical.ttl", format="turtle")
print("Saved to medical.ttl")
```

---

## Lab 3.2 — RDFS Inference with owlrl

```python
from rdflib import Graph, Namespace, RDF, RDFS
from owlrl import DeductiveClosure, RDFS_Semantics

MED = Namespace("http://example.org/medical#")

# Build a graph with RDFS axioms
g = Graph()
g.bind("med", MED)

# Schema
g.add((MED.Surgeon, RDFS.subClassOf, MED.Doctor))
g.add((MED.Doctor, RDFS.subClassOf, MED.HealthProfessional))
g.add((MED.HealthProfessional, RDFS.subClassOf, MED.Person))

# Data
g.add((MED.carol, RDF.type, MED.Surgeon))

before = len(g)
print(f"Triples before inference: {before}")

# Run RDFS inference
DeductiveClosure(RDFS_Semantics).expand(g)

after = len(g)
print(f"Triples after inference: {after}")
print(f"New inferred triples: {after - before}")

# Verify inferences
result = g.query("""
    PREFIX med: <http://example.org/medical#>
    SELECT ?class WHERE {
        med:carol a ?class .
    }
""")
print("\ncarol is inferred to be:")
for row in result:
    print(f"  {row['class'].split('#')[1]}")

# Expected: Surgeon, Doctor, HealthProfessional, Person (transitivity!)
```

---

## Lab 4.1 — OWL-RL Classification

```python
from owlready2 import *

onto = get_ontology("http://example.org/hospital.owl")

with onto:
    class Person(Thing): pass
    class Doctor(Person): pass
    class Specialist(Person): pass
    class Patient(Person): pass
    AllDisjoint([Doctor, Patient])

    class treats(ObjectProperty):
        domain = [Doctor]
        range = [Patient]

    # Define Surgeon by necessary AND sufficient conditions
    class Surgeon(Thing):
        equivalent_to = [Doctor & Specialist]

    # Individuals — intentionally NOT typed as Surgeon
    alice = Doctor("alice")
    alice.is_a.append(Specialist)  # make Alice both Doctor AND Specialist

    bob = Patient("bob")
    alice.treats.append(bob)

# Before reasoning
print("Before HermiT:")
print(f"  alice types: {[c.name for c in alice.is_a]}")

# Run reasoner
sync_reasoner_hermit(infer_property_values=True)

# After reasoning — alice should now be inferred as Surgeon
print("\nAfter HermiT:")
print(f"  alice types: {[c.name for c in alice.is_a]}")
# Expected: [Doctor, Specialist, Surgeon, Person, Thing]
```

---

## Lab 4.2 — Detect and Diagnose Inconsistency

```python
from owlready2 import *

onto = get_ontology("http://example.org/broken.owl")

with onto:
    class Animal(Thing): pass
    class Vegetarian(Animal):
        equivalent_to = [Animal & Not(MeatEater)]
    class MeatEater(Animal): pass

    class PescatarianVegetarian(Vegetarian, MeatEater):
        pass  # This is broken — inherits from both

    # Create an individual
    fluffy = PescatarianVegetarian("fluffy")

try:
    sync_reasoner_hermit()
    print("OK (unexpected)")
except OwlReadyInconsistentOntologyError as e:
    print(f"INCONSISTENT: {e}")
    print("\nFix: PescatarianVegetarian cannot inherit from both Vegetarian and MeatEater")
    print("because Vegetarian ≡ Animal ⊓ ¬MeatEater")
```

---

## Lab 4.3 — Equivalent Class Auto-Classification

Build an ontology where the reasoner automatically classifies individuals based on equivalent class definitions.

```python
from owlready2 import *

onto = get_ontology("http://example.org/classify.owl")

with onto:
    class Vehicle(Thing): pass
    class Engine(Thing): pass
    class Wheel(Thing): pass

    class hasEngine(ObjectProperty):
        domain = [Vehicle]
        range = [Engine]

    class hasWheels(DataProperty):
        domain = [Vehicle]
        range = [int]

    class hasFuelType(DataProperty):
        domain = [Vehicle]
        range = [str]

    # Defined classes (necessary AND sufficient)
    class Car(Vehicle):
        equivalent_to = [Vehicle & hasEngine.some(Engine) & hasWheels.value(4)]

    class ElectricCar(Car):
        equivalent_to = [Car & hasFuelType.value("electric")]

    class Motorcycle(Vehicle):
        equivalent_to = [Vehicle & hasEngine.some(Engine) & hasWheels.value(2)]

    # Individuals — let the reasoner classify them
    engine1 = Engine("engine1")
    engine2 = Engine("engine2")

    v1 = Vehicle("tesla_model3")
    v1.hasEngine = [engine1]
    v1.hasWheels = [4]
    v1.hasFuelType = ["electric"]

    v2 = Vehicle("honda_cbr")
    v2.hasEngine = [engine2]
    v2.hasWheels = [2]

sync_reasoner_hermit(infer_property_values=True)

print("After reasoning:")
for ind in onto.individuals():
    classes = [c.name for c in ind.is_a if c != owl.Thing]
    print(f"  {ind.name}: {classes}")

# Expected:
# tesla_model3: [Vehicle, Car, ElectricCar]
# honda_cbr: [Vehicle, Motorcycle]
```

---

## Lab 4.4 — Full Ontology: Build, Reason, Query, Save

```python
from owlready2 import *
from rdflib import Graph

# 1. Build
onto = get_ontology("http://example.org/university.owl")

with onto:
    class Person(Thing): pass
    class Student(Person): pass
    class GraduateStudent(Student): pass
    class Professor(Person): pass
    class Course(Thing): pass
    class Department(Thing): pass
    AllDisjoint([Student, Professor])

    class enrolledIn(ObjectProperty):
        domain = [Student]
        range = [Course]

    class teaches(ObjectProperty):
        domain = [Professor]
        range = [Course]

    class worksIn(ObjectProperty):
        domain = [Professor]
        range = [Department]

    class hasGPA(DataProperty):
        domain = [Student]
        range = [float]

    class hasName(DataProperty):
        domain = [Person]
        range = [str]

    # Teaching assistant: grad student who also teaches
    class TeachingAssistant(GraduateStudent, Professor):
        pass

    # Individuals
    alice = Professor("alice", hasName=["Alice Chen"])
    bob = GraduateStudent("bob", hasName=["Bob Lee"], hasGPA=[3.8])
    cs101 = Course("CS101")
    dept_cs = Department("dept_cs")

    alice.teaches.append(cs101)
    alice.worksIn.append(dept_cs)
    bob.enrolledIn.append(cs101)

    AllDifferent([alice, bob])

# 2. Reason
sync_reasoner_hermit(infer_property_values=True)
print("Consistent!")

# 3. Query via rdflib
g = default_world.as_rdflib_graph()
result = g.query("""
    PREFIX u: <http://example.org/university.owl#>
    SELECT ?prof ?course WHERE {
        ?prof a u:Professor ;
              u:teaches ?course .
    }
""")
print("\nProfessors and their courses:")
for row in result:
    print(f"  {str(row[0]).split('#')[1]} → {str(row[1]).split('#')[1]}")

# 4. Save
onto.save(file="university.owl", format="rdfxml")
onto.save(file="university.ttl", format="ntriples")
print("\nSaved to university.owl and university.ttl")
```
