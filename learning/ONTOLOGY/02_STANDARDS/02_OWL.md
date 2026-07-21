# OWL 2 — Web Ontology Language

> OWL is where ontology engineering becomes truly powerful. This is the main event.

---

## OWL 2 Profiles

| Profile | DL Fragment | Reasoning | Best For |
|---|---|---|---|
| OWL 2 EL | EL++ | Polynomial | Huge biomedical ontologies (SNOMED) |
| OWL 2 QL | DL-Lite | LogSpace | DB-backed ontologies, SPARQL rewriting |
| OWL 2 RL | Horn rules | P | Rule-based inference, production systems |
| OWL 2 DL | SROIQ | N2EXPTIME | Full expressiveness |
| OWL 2 Full | RDF-compatible | Undecidable | Don't reason over this |

---

## 1. OWL Class Constructors

### Existential and Universal Restrictions
```turtle
# Some values from — ∃hasPart.Engine
# "Has at least one part that is an Engine"
:Car rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasPart ;
    owl:someValuesFrom :Engine
] .

# All values from — ∀hasPart.SafeComponent
# "All parts are SafeComponents"
:SafeCar rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasPart ;
    owl:allValuesFrom :SafeComponent
] .
```

### Cardinality Restrictions
```turtle
# Exactly N
:Marriage rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasSpouse ;
    owl:cardinality 1
] .

# At least N (qualified)
:Hospital rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :employs ;
    owl:minQualifiedCardinality "10"^^xsd:nonNegativeInteger ;
    owl:onClass :Doctor
] .

# At most N
:SingleParent rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasParent ;
    owl:maxCardinality 1
] .
```

### Boolean Combinators
```turtle
# Intersection (AND)
:WorkingDoctor owl:equivalentClass [
    owl:intersectionOf ( :Doctor :Employee )
] .

# Union (OR)
:MedicalStaff owl:equivalentClass [
    owl:unionOf ( :Doctor :Nurse :Technician )
] .

# Complement (NOT)
:NonDoctor owl:equivalentClass [
    owl:complementOf :Doctor
] .

# OneOf (enumeration)
:BloodType owl:equivalentClass [
    owl:oneOf ( :TypeA :TypeB :TypeAB :TypeO )
] .
```

---

## 2. OWL Property Axioms

### Property Characteristics
```turtle
# Symmetric: if x knows y, then y knows x
:knows a owl:SymmetricProperty .

# Transitive: if x partOf y and y partOf z, then x partOf z
:isPartOf a owl:TransitiveProperty .

# Functional: each x has at most one y
:hasBiologicalMother a owl:FunctionalProperty .

# Inverse functional: each y is the value of at most one x
:hasSSN a owl:InverseFunctionalProperty .

# Irreflexive: nothing is related to itself
:isChildOf a owl:IrreflexiveProperty .

# Asymmetric: if x isChildOf y, then y isNotChildOf x
:isChildOf a owl:AsymmetricProperty .

# Reflexive: everything is related to itself
:isSameSpeciesAs a owl:ReflexiveProperty .
```

### Property Hierarchy
```turtle
# hasTreatingDoctor is a subproperty of knows
:hasTreatingDoctor rdfs:subPropertyOf :knows .

# Inverse
:isParentOf owl:inverseOf :isChildOf .
```

### Property Chains
```turtle
# If x isParentOf y, and y isParentOf z, then x isGrandparentOf z
:isGrandparentOf owl:propertyChainAxiom ( :isParentOf :isParentOf ) .

# If x worksAt y, and y locatedIn z, then x basedIn z
:basedIn owl:propertyChainAxiom ( :worksAt :locatedIn ) .
```

---

## 3. OWL Equality and Identity

```turtle
# Class equivalence (necessary AND sufficient conditions)
:Physician owl:equivalentClass :Doctor .

# Individual identity
:DrSmith owl:sameAs :DrJohnSmith .

# Individual difference
:Alice owl:differentFrom :Bob .

# All different
[] a owl:AllDifferent ;
    owl:distinctMembers ( :Alice :Bob :Carol :David ) .

# Class disjointness
:Doctor owl:disjointWith :Patient .

# All disjoint classes
[] a owl:AllDisjointClasses ;
    owl:members ( :TypeA :TypeB :TypeAB :TypeO ) .
```

---

## 4. Open vs Closed World in OWL

```turtle
# Open world (default OWL behavior)
:alice a :Doctor .
# Q: is alice a Nurse? → UNKNOWN (not stated, not impossible)

# Closed world workaround — use owl:hasValue or enumeration
:alice a [
    owl:intersectionOf (
        :Doctor
        [ owl:complementOf :Nurse ]
    )
] .
```

---

## 5. Complete OWL Medical Ontology Example

```turtle
@prefix : <http://example.org/medical#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<http://example.org/medical> a owl:Ontology ;
    rdfs:label "Medical Domain Ontology" ;
    owl:versionInfo "1.0" .

### Classes
:Person a owl:Class .

:HealthProfessional a owl:Class ;
    rdfs:subClassOf :Person .

:Doctor a owl:Class ;
    rdfs:subClassOf :HealthProfessional ;
    rdfs:comment "A licensed medical doctor" .

:Specialist a owl:Class ;
    rdfs:subClassOf :Doctor .

:Surgeon a owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf ( :Doctor :Specialist )
    ] ;
    rdfs:subClassOf [
        a owl:Restriction ;
        owl:onProperty :hasLicense ;
        owl:someValuesFrom :SurgicalLicense
    ] .

:Patient a owl:Class ;
    rdfs:subClassOf :Person ;
    owl:disjointWith :Doctor .

:ICUPatient a owl:Class ;
    rdfs:subClassOf :Patient ;
    rdfs:subClassOf [
        a owl:Restriction ;
        owl:onProperty :assignedTo ;
        owl:minQualifiedCardinality "2"^^xsd:nonNegativeInteger ;
        owl:onClass :Nurse
    ] .

### Properties
:treats a owl:ObjectProperty ;
    rdfs:domain :Doctor ;
    rdfs:range :Patient .

:isPatientOf a owl:ObjectProperty ;
    owl:inverseOf :treats .

:hasLicense a owl:ObjectProperty ;
    a owl:FunctionalProperty .

:assignedTo a owl:ObjectProperty .

:age a owl:DatatypeProperty ;
    rdfs:domain :Person ;
    rdfs:range xsd:integer .

### Individuals
:alice a owl:NamedIndividual, :Surgeon ;
    rdfs:label "Dr. Alice Smith" ;
    :hasLicense :SurgicalLicense_12345 .

:bob a owl:NamedIndividual, :ICUPatient ;
    rdfs:label "Bob Jones" ;
    :age "45"^^xsd:integer .

:alice :treats :bob .

:alice owl:differentFrom :bob .
```

---

## Lab 4.1 — Classify Using Owl-RL

```python
# pip install rdflib owlrl
from rdflib import Graph
from owlrl import DeductiveClosure, OWLRL_Semantics

g = Graph()
g.parse("medical.ttl", format="turtle")

# Expand with OWL-RL reasoning
DeductiveClosure(OWLRL_Semantics).expand(g)

# What classes does alice belong to?
from rdflib import URIRef, RDF
EX = "http://example.org/medical#"

alice = URIRef(EX + "alice")
for _, _, cls in g.triples((alice, RDF.type, None)):
    print(cls)
# Outputs: Surgeon, Doctor, Specialist, HealthProfessional, Person, ...
```

---

## Lab 4.2 — Detect Inconsistency with HermiT

```python
# pip install owlready2
from owlready2 import *

onto = get_ontology("http://example.org/medical#")

with onto:
    class Person(Thing): pass
    class Doctor(Person): pass
    class Patient(Person): pass
    
    # Make them disjoint
    AllDisjoint([Doctor, Patient])
    
    # Create an individual that is both
    class alice(Doctor, Patient): pass  # This is INCONSISTENT

# Run HermiT
sync_reasoner_pellet(infer_property_values=True, infer_data_property_values=True)
# Throws OwlReadyInconsistentOntologyError
```

---

## Lab 4.3 — Equivalent Class Inference

```python
from owlready2 import *

onto = get_ontology("http://example.org/medical#")

with onto:
    class Doctor(Thing): pass
    class Specialist(Thing): pass
    
    class Surgeon(Thing):
        equivalent_to = [Doctor & Specialist]  # necessary & sufficient
    
    class alice(Doctor, Specialist): pass  # she's both

sync_reasoner_hermit()

# alice should now be classified as Surgeon automatically!
print(alice.is_a)  # [Surgeon, Doctor, Specialist, Thing]
```

---

## Key Takeaways

1. OWL 2 DL = SROIQ — the most expressive decidable ontology language
2. Use `owl:equivalentClass` for necessary AND sufficient conditions
3. `rdfs:subClassOf` = necessary conditions only
4. Property characteristics (transitive, symmetric, etc.) enable powerful inference
5. Property chains let you compose relationships
6. Disjointness is crucial — without it, the OWA lets everything overlap
