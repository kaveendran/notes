# RDF and RDFS — The Foundation of the Semantic Web

> RDF is the universal data model. Everything in the semantic web is triples.

---

## 1. The Triple Model

Every fact in RDF is a **triple**:

```
<Subject>  <Predicate>  <Object>
    ↓            ↓           ↓
  Thing      Relationship  Thing or Value
```

**Examples**:
```
<Alice>    <worksAt>    <Acme_Corp>
<Acme>     <type>       <Organization>
<Alice>    <age>        "32"^^xsd:integer
```

A collection of triples = a **graph** (each triple is an edge).

---

## 2. IRIs — The Identity System

Everything in RDF is identified by an **IRI** (Internationalized Resource Identifier).

```
http://example.org/people#Alice
http://www.w3.org/1999/02/22-rdf-syntax-ns#type
http://schema.org/Person
```

### Prefixes (Turtle shorthand)
```turtle
@prefix ex:   <http://example.org/> .
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
```

### Common standard prefixes
```
rdf:type          -- "is an instance of"
rdfs:subClassOf   -- "is a subclass of"
rdfs:domain       -- property domain
rdfs:range        -- property range
rdfs:label        -- human-readable name
rdfs:comment      -- description
```

---

## 3. Turtle Syntax — Write RDF Like a Human

```turtle
@prefix ex:   <http://example.org/medical#> .
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

# Class definition
ex:Doctor a rdfs:Class ;
    rdfs:label "Doctor" ;
    rdfs:comment "A licensed medical practitioner" .

# Property definition
ex:treats a rdf:Property ;
    rdfs:domain ex:Doctor ;
    rdfs:range  ex:Patient ;
    rdfs:label "treats" .

# Individual (instance)
ex:alice a ex:Doctor ;
    rdfs:label "Dr. Alice Smith" ;
    ex:licenseNumber "MD-12345" ;
    ex:specialization "Cardiology" .

ex:bob a ex:Patient ;
    rdfs:label "Bob Jones" ;
    ex:age "45"^^xsd:integer .

ex:alice ex:treats ex:bob .
```

### Turtle shorthand rules
```turtle
# Multiple predicates on same subject
ex:alice a ex:Doctor ;           # semicolon = same subject
         ex:treats ex:bob ;
         ex:treats ex:carol .

# Multiple objects for same predicate
ex:alice ex:treats ex:bob, ex:carol .  # comma = same subject+predicate

# Anonymous node (blank node)
ex:alice ex:hasAddress [
    ex:street "123 Main St" ;
    ex:city "Boston"
] .
```

---

## 4. RDFS — Schema Layer

RDFS adds **minimal schema vocabulary** on top of RDF.

### Class Hierarchy
```turtle
ex:Specialist rdfs:subClassOf ex:Doctor .
ex:Surgeon    rdfs:subClassOf ex:Specialist .

# Inference: if x a ex:Surgeon → x a ex:Specialist → x a ex:Doctor
```

### Property Constraints
```turtle
ex:prescribes rdfs:domain ex:Doctor .      # only Doctors can prescribe
ex:prescribes rdfs:range  ex:Medication .  # must prescribe Medications
```

**RDFS Entailment Rules** (what the reasoner infers):

| Rule | If | Then |
|---|---|---|
| rdfs2 | `?x ?p ?y` and `?p rdfs:domain ?C` | `?x a ?C` |
| rdfs3 | `?x ?p ?y` and `?p rdfs:range ?C` | `?y a ?C` |
| rdfs9 | `?x a ?C` and `?C rdfs:subClassOf ?D` | `?x a ?D` |
| rdfs11 | `?C rdfs:subClassOf ?D` and `?D rdfs:subClassOf ?E` | `?C rdfs:subClassOf ?E` |

---

## 5. RDF Serialization Formats

| Format | Extension | Use Case |
|---|---|---|
| Turtle | `.ttl` | Human authoring |
| JSON-LD | `.jsonld` | Web APIs, JavaScript |
| RDF/XML | `.rdf` | Legacy systems |
| N-Triples | `.nt` | Bulk data exchange |
| N-Quads | `.nq` | Named graphs |
| TriG | `.trig` | Named graphs (Turtle-like) |

### Same fact in all formats

```turtle
# Turtle
ex:alice a ex:Doctor .
```

```json
// JSON-LD
{
  "@context": {"ex": "http://example.org/medical#"},
  "@id": "ex:alice",
  "@type": "ex:Doctor"
}
```

```xml
<!-- RDF/XML -->
<rdf:Description rdf:about="http://example.org/medical#alice">
  <rdf:type rdf:resource="http://example.org/medical#Doctor"/>
</rdf:Description>
```

```
# N-Triples
<http://example.org/medical#alice> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://example.org/medical#Doctor> .
```

---

## Lab 3.1 — Build Your First RDF Graph (Python)

```python
# pip install rdflib
from rdflib import Graph, Namespace, RDF, RDFS, XSD, Literal, URIRef

# Create graph
g = Graph()

# Define namespaces
EX = Namespace("http://example.org/hospital#")
g.bind("ex", EX)

# Add classes
g.add((EX.Doctor,   RDF.type,        RDFS.Class))
g.add((EX.Patient,  RDF.type,        RDFS.Class))
g.add((EX.Surgeon,  RDF.type,        RDFS.Class))
g.add((EX.Surgeon,  RDFS.subClassOf, EX.Doctor))

# Add property
g.add((EX.treats,   RDF.type,        RDF.Property))
g.add((EX.treats,   RDFS.domain,     EX.Doctor))
g.add((EX.treats,   RDFS.range,      EX.Patient))

# Add individuals
g.add((EX.alice,    RDF.type,        EX.Surgeon))
g.add((EX.alice,    RDFS.label,      Literal("Dr. Alice Smith")))
g.add((EX.bob,      RDF.type,        EX.Patient))
g.add((EX.bob,      RDFS.label,      Literal("Bob Jones")))
g.add((EX.bob,      EX.age,          Literal(45, datatype=XSD.integer)))

# Add fact
g.add((EX.alice,    EX.treats,       EX.bob))

# Serialize
print(g.serialize(format="turtle"))

# Query: who treats bob?
for s, p, o in g.triples((None, EX.treats, EX.bob)):
    print(f"{s} treats bob")

# Count triples
print(f"Total triples: {len(g)}")
```

---

## Lab 3.2 — RDFS Inference

```python
from rdflib import Graph, Namespace, RDF, RDFS
from rdflib.extras.infixowl import some

g = Graph()
EX = Namespace("http://example.org/medical#")

# TBox
g.add((EX.Surgeon,    RDFS.subClassOf, EX.Doctor))
g.add((EX.Doctor,     RDFS.subClassOf, EX.HealthProfessional))

# ABox
g.add((EX.alice,      RDF.type,        EX.Surgeon))

# Without inference: is alice a Doctor?
print("Without inference:")
print(list(g.triples((EX.alice, RDF.type, EX.Doctor))))  # []

# With RDFS inference (using OWL-RL reasoner)
from owlrl import DeductiveClosure, RDFS_Semantics
DeductiveClosure(RDFS_Semantics).expand(g)

print("With RDFS inference:")
for s, p, o in g.triples((EX.alice, RDF.type, None)):
    print(f"  alice is a: {o}")
# alice is a: Surgeon, Doctor, HealthProfessional, Resource, ...
```

---

## Key Takeaways

1. Everything in RDF is triples: Subject → Predicate → Object
2. IRIs are the universal ID system — use proper namespaces
3. Turtle is the best format for humans; N-Triples for machines
4. RDFS adds minimal schema: subClassOf, domain, range
5. RDFS entailment rules fire automatically in a reasoner
