# Ontology Anatomy — Every Part Named

> Before you build one, you need to know what every piece is called and why it's there.

---

## The 5 Core Building Blocks

```
ONTOLOGY
├── Classes          (the concepts — sets of things)
├── Object Properties (relations between individuals)
├── Data Properties   (relations from individuals to literal values)
├── Individuals       (named instances — the ABox)
└── Axioms            (logical statements constraining all the above)
```

---

## 1. IRIs and Namespaces

Every resource in an ontology has an **IRI** (Internationalized Resource Identifier).

```turtle
# Full IRI
<http://example.org/medical#Doctor>

# Prefixed form (shorthand)
@prefix med: <http://example.org/medical#> .
med:Doctor   # expands to the full IRI above
```

### Standard prefixes you always need

```turtle
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
```

### IRI Design Rules
- Use `#` for small ontologies (all terms in one document)
- Use `/` for large ontologies (terms can be separate documents)
- Keep IRIs stable — they're the identity of your concept forever
- Use English, camelCase for classes (`HeartFailure`), camelCase for properties (`hasDiagnosis`)

---

## 2. The Ontology Header

Every OWL file starts with a declaration block.

```turtle
@prefix : <http://example.org/medical#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<http://example.org/medical>
    a owl:Ontology ;
    owl:versionIRI <http://example.org/medical/1.0.0> ;
    owl:imports <http://www.w3.org/ns/sosa/> ;
    rdfs:label "Medical Domain Ontology" ;
    rdfs:comment "A teaching ontology for healthcare scenarios." ;
    owl:versionInfo "1.0.0" .
```

| Header field | Purpose |
|---|---|
| `owl:Ontology` | Declares this is an ontology document |
| `owl:versionIRI` | Immutable IRI for this exact version |
| `owl:imports` | Pull in another ontology (merges their axioms) |
| `owl:versionInfo` | Human-readable version string |

---

## 3. Classes

Classes are **sets of individuals**. The reasoner computes the class hierarchy.

```turtle
# Declaration
:Doctor a owl:Class .

# SubClassOf (TBox axiom)
:Doctor rdfs:subClassOf :HealthProfessional .

# Equivalent class (defines Doctor completely)
:Surgeon owl:equivalentClass [
    owl:intersectionOf ( :Doctor :Specialist )
] .

# Disjoint (Doctor and Patient can't overlap)
:Doctor owl:disjointWith :Patient .

# Disjoint union (exhaustive + exclusive)
:BloodType owl:disjointUnionOf ( :TypeA :TypeB :TypeAB :TypeO ) .

# Deprecated class
:OldDoctor a owl:Class ;
    owl:deprecated "true"^^xsd:boolean ;
    rdfs:comment "Use :Doctor instead." .
```

---

## 4. Object Properties

Object properties are **binary relations between individuals**.

```turtle
# Declaration
:treats a owl:ObjectProperty .

# Domain and range (soft constraints — OWA applies)
:treats rdfs:domain :Doctor ;
        rdfs:range  :Patient .

# Inverse
:treatedBy owl:inverseOf :treats .

# Characteristics
:knows a owl:SymmetricProperty .          # if A knows B, B knows A
:isPartOf a owl:TransitiveProperty .      # if A partOf B, B partOf C → A partOf C
:hasBirthMother a owl:AsymmetricProperty .
:hasId a owl:FunctionalProperty .         # each individual has at most one value
:isSpouseOf a owl:InverseFunctionalProperty .

# Property chain (role composition)
:hasGrandparent owl:propertyChainAxiom ( :hasParent :hasParent ) .

# SubPropertyOf
:hasAttendingPhysician rdfs:subPropertyOf :treats .
```

---

## 5. Data Properties

Data properties link individuals to **literal values** (strings, numbers, dates).

```turtle
# Declaration
:hasAge a owl:DatatypeProperty ;
    rdfs:domain :Person ;
    rdfs:range xsd:integer .

:hasBirthDate a owl:DatatypeProperty ;
    rdfs:domain :Person ;
    rdfs:range xsd:date .

:hasNHSNumber a owl:DatatypeProperty, owl:FunctionalProperty ;
    rdfs:domain :Patient ;
    rdfs:range xsd:string .

# Datatype restriction (age must be 0–150)
:hasAge rdfs:range [
    a rdfs:Datatype ;
    owl:onDatatype xsd:integer ;
    owl:withRestrictions (
        [ xsd:minInclusive 0 ]
        [ xsd:maxInclusive 150 ]
    )
] .
```

---

## 6. Individuals (ABox)

Individuals are **named instances** of classes.

```turtle
# Type assertion
:alice a :Doctor .
:bob   a :Patient .

# Property assertion
:alice :treats :bob .
:alice :hasAge 42 .
:alice :hasBirthDate "1982-06-15"^^xsd:date .

# Identity axioms
:alice owl:sameAs :dr_alice_chen .      # same real-world entity
:alice owl:differentFrom :bob .          # definitely different individuals

# Closed set of individuals
[] a owl:AllDifferent ;
   owl:distinctMembers ( :alice :bob :carol ) .
```

---

## 7. Axiom Types Reference

| Axiom | DL Notation | OWL/Turtle | Purpose |
|---|---|---|---|
| SubClassOf | `A ⊑ B` | `A rdfs:subClassOf B` | A is more specific than B |
| EquivalentClass | `A ≡ B` | `A owl:equivalentClass B` | A and B have same members |
| DisjointWith | `A ⊓ B ≡ ⊥` | `A owl:disjointWith B` | A and B can't overlap |
| ObjectSomeValuesFrom | `∃r.C` | `owl:someValuesFrom` | at least one r to a C |
| ObjectAllValuesFrom | `∀r.C` | `owl:allValuesFrom` | all r-fillers are C |
| ObjectMinCardinality | `≥n r.C` | `owl:minQualifiedCardinality` | at least n r-fillers of type C |
| ObjectMaxCardinality | `≤n r.C` | `owl:maxQualifiedCardinality` | at most n r-fillers of type C |
| ObjectHasValue | `∃r.{a}` | `owl:hasValue` | r must point to this individual |

---

## 8. Annotation Properties

Annotations carry **human-readable metadata**. Reasoners ignore them.

```turtle
# Built-in annotation properties
:Doctor rdfs:label "Doctor"@en ,
               "Doktor"@de ;
        rdfs:comment "A licensed medical practitioner." ;
        rdfs:seeAlso <https://schema.org/Physician> .

# Custom annotation
:hasDefinition a owl:AnnotationProperty ;
    rdfs:subPropertyOf rdfs:comment .

:Doctor :hasDefinition "A person qualified to practice medicine." .

# skos annotations (common in real ontologies)
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

:Doctor skos:prefLabel "Doctor"@en ;
        skos:altLabel "Physician"@en , "Medical Doctor"@en ;
        skos:definition "A licensed practitioner of medicine." .
```

---

## 9. Reading a Full Ontology File

```turtle
## == HEADER ==
<http://example.org/medical>
    a owl:Ontology ;
    owl:versionIRI <http://example.org/medical/1.0.0> .

## == CLASSES ==
:Person a owl:Class .
:Doctor a owl:Class ;
    rdfs:subClassOf :Person ;
    rdfs:label "Doctor"@en .
:Patient a owl:Class ;
    rdfs:subClassOf :Person ;
    owl:disjointWith :Doctor .

## == OBJECT PROPERTIES ==
:treats a owl:ObjectProperty ;
    rdfs:domain :Doctor ;
    rdfs:range :Patient .

## == DATA PROPERTIES ==
:hasAge a owl:DatatypeProperty ;
    rdfs:range xsd:integer .

## == INDIVIDUALS ==
:alice a :Doctor ;
    :hasAge 42 ;
    :treats :bob .
:bob a :Patient ;
    :hasAge 35 .
:alice owl:differentFrom :bob .
```

---

## Lab 3.1 — Dissect an Ontology

Download schema.org's Turtle file:
```bash
curl -o schema.ttl https://schema.org/version/latest/schemaorg-current-https.ttl
```

Then answer with rdflib:
```python
from rdflib import Graph, RDF, RDFS, OWL

g = Graph()
g.parse("schema.ttl")

# 1. How many classes?
classes = list(g.subjects(RDF.type, OWL.Class))
print(f"Classes: {len(classes)}")

# 2. How many object properties?
ops = list(g.subjects(RDF.type, OWL.ObjectProperty))
print(f"Object properties: {len(ops)}")

# 3. Find all subclasses of schema:Person
from rdflib import URIRef
Person = URIRef("https://schema.org/Person")
subclasses = list(g.subjects(RDFS.subClassOf, Person))
print(f"Subclasses of Person: {[str(s) for s in subclasses]}")

# 4. Find properties with domain schema:Person
props_of_person = list(g.subjects(RDFS.domain, Person))
print(f"Properties of Person: {len(props_of_person)}")
```

---

## Lab 3.2 — Build Your First Ontology from Scratch

Write a complete Turtle file for a University domain:

Requirements:
- Classes: `Person`, `Student`, `GraduateStudent`, `Professor`, `Course`, `Department`
- `Student` and `Professor` are subclasses of `Person`, disjoint with each other
- `GraduateStudent` is a Student who is also a `TeachingAssistant`
- Object properties: `enrolledIn`, `teaches`, `worksIn`, `hasDepartment`
- Data properties: `hasStudentID` (functional), `hasGPA` (0.0–4.0), `hasName`
- 3 individuals demonstrating the above
- Use `owl:AllDifferent` for the individuals

Validate your ontology:
```python
from owlready2 import *

onto = get_ontology("file:///path/to/university.ttl").load()
sync_reasoner_hermit()
print("Ontology is consistent!" if True else "")
for cls in onto.classes():
    print(f"  {cls.name}: {[p.name for p in cls.is_a]}")
```

---

## Key Takeaways

1. Every resource has a stable IRI — that IRI is its identity across systems
2. 5 building blocks: Classes, ObjectProperties, DataProperties, Individuals, Axioms
3. Annotations are for humans; axioms are for reasoners
4. The header declares imports, version, and metadata — always include it
5. Domain/range are TBox constraints — the reasoner uses them to infer types
6. `owl:AllDifferent` + `owl:differentFrom` are the UNA substitute in OWL
