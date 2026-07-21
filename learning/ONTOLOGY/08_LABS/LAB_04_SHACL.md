# Lab 04 — SHACL Validation

> SHACL shapes enforce business rules on your knowledge graph data. These labs take you from basic validation to using SHACL as an API input guard.

---

## Lab 6.1 — Write Shapes and See Violations

### Data file: `hospital_data.ttl`

```turtle
@prefix med: <http://example.org/medical#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

# Valid doctor
med:alice a med:Doctor ;
    med:hasName "Alice Chen" ;
    med:hasAge 42 ;
    med:hasNHSNumber "NHS-001" ;
    med:hasSpecialty "Cardiology" .

# Valid patient
med:bob a med:Patient ;
    med:hasName "Bob Lee" ;
    med:hasAge 35 .

# BROKEN: doctor without a name, invalid age
med:broken_doctor a med:Doctor ;
    med:hasAge -5 .

# BROKEN: patient with age > 150
med:ancient_patient a med:Patient ;
    med:hasName "Very Old Person" ;
    med:hasAge 200 .
```

### Shapes file: `medical_shapes.ttl`

```turtle
@prefix sh:   <http://www.w3.org/ns/shacl#> .
@prefix med:  <http://example.org/medical#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

# Shape for Doctor
med:DoctorShape
    a sh:NodeShape ;
    sh:targetClass med:Doctor ;
    sh:property [
        sh:path med:hasName ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:message "Doctor must have exactly one name (xsd:string)" ;
    ] ;
    sh:property [
        sh:path med:hasNHSNumber ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:pattern "^NHS-[0-9]{3,}$" ;
        sh:message "Doctor must have a valid NHS number (pattern: NHS-XXX)" ;
    ] ;
    sh:property [
        sh:path med:hasAge ;
        sh:minCount 1 ;
        sh:datatype xsd:integer ;
        sh:minInclusive 18 ;
        sh:maxInclusive 100 ;
        sh:message "Doctor age must be between 18 and 100" ;
    ] ;
    sh:property [
        sh:path med:hasSpecialty ;
        sh:minCount 1 ;
        sh:datatype xsd:string ;
        sh:message "Doctor must have at least one specialty" ;
    ] .

# Shape for Patient
med:PatientShape
    a sh:NodeShape ;
    sh:targetClass med:Patient ;
    sh:property [
        sh:path med:hasName ;
        sh:minCount 1 ;
        sh:datatype xsd:string ;
    ] ;
    sh:property [
        sh:path med:hasAge ;
        sh:minCount 1 ;
        sh:datatype xsd:integer ;
        sh:minInclusive 0 ;
        sh:maxInclusive 150 ;
        sh:message "Patient age must be between 0 and 150" ;
    ] .
```

### Validate in Python

```python
from pyshacl import validate
from rdflib import Graph

data_g = Graph()
data_g.parse("hospital_data.ttl", format="turtle")

shapes_g = Graph()
shapes_g.parse("medical_shapes.ttl", format="turtle")

conforms, results_graph, results_text = validate(
    data_g,
    shacl_graph=shapes_g,
    inference="rdfs",        # run RDFS inference before validation
    abort_on_first=False,    # collect all violations
    meta_shacl=True,
)

print(f"Conforms: {conforms}")
print(results_text)
```

**Expected violations**:
```
Violation in med:broken_doctor:
  - Missing med:hasName
  - Missing med:hasNHSNumber
  - med:hasAge (-5) violates minInclusive 18

Violation in med:ancient_patient:
  - med:hasAge (200) violates maxInclusive 150
```

---

## Lab 6.2 — Advanced SHACL: Closed Shapes and Cross-Property Constraints

```turtle
@prefix sh:  <http://www.w3.org/ns/shacl#> .
@prefix med: <http://example.org/medical#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

# Closed shape: no undeclared properties allowed
med:StrictDoctorShape
    a sh:NodeShape ;
    sh:targetClass med:StrictDoctor ;
    sh:closed true ;
    sh:ignoredProperties (
        <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>
    ) ;
    sh:property [
        sh:path med:hasName ;
        sh:minCount 1 ;
        sh:datatype xsd:string ;
    ] ;
    sh:property [
        sh:path med:hasAge ;
        sh:minCount 1 ;
        sh:datatype xsd:integer ;
    ] .
    # Any other property will cause a violation

# SPARQL constraint: doctor must treat at least one patient
med:TreatingDoctorShape
    a sh:NodeShape ;
    sh:targetClass med:Doctor ;
    sh:sparql [
        sh:message "A doctor must treat at least one patient" ;
        sh:select """
            PREFIX med: <http://example.org/medical#>
            SELECT $this WHERE {
                FILTER NOT EXISTS {
                    $this med:treats ?patient .
                    ?patient a med:Patient .
                }
            }
        """ ;
    ] .

# Value constraint: if diagnosis is Diabetes, must have insulin property
med:DiabetesPatientShape
    a sh:NodeShape ;
    sh:targetClass med:Patient ;
    sh:rule [
        a sh:TripleRule ;
        sh:condition [
            sh:property [
                sh:path med:hasDiagnosis ;
                sh:hasValue med:Diabetes ;
            ] ;
        ] ;
        sh:subject sh:this ;
        sh:predicate med:requiresInsulin ;
        sh:object true ;
    ] .
```

---

## Lab 6.3 — SHACL as API Input Guard (FastAPI)

```python
from fastapi import FastAPI, HTTPException, Body
from pydantic import BaseModel
from pyshacl import validate
from rdflib import Graph, Namespace, RDF, Literal, URIRef
from rdflib.namespace import XSD
import json

app = FastAPI()
MED = Namespace("http://example.org/medical#")

# Load shapes once at startup
SHAPES_G = Graph()
SHAPES_G.parse("medical_shapes.ttl", format="turtle")

class DoctorInput(BaseModel):
    id: str
    name: str
    age: int
    nhs_number: str
    specialty: str

def input_to_rdf(doctor: DoctorInput) -> Graph:
    g = Graph()
    g.bind("med", MED)
    uri = MED[doctor.id]
    g.add((uri, RDF.type, MED.Doctor))
    g.add((uri, MED.hasName, Literal(doctor.name, datatype=XSD.string)))
    g.add((uri, MED.hasAge, Literal(doctor.age, datatype=XSD.integer)))
    g.add((uri, MED.hasNHSNumber, Literal(doctor.nhs_number, datatype=XSD.string)))
    g.add((uri, MED.hasSpecialty, Literal(doctor.specialty, datatype=XSD.string)))
    return g

def parse_violations(results_text: str) -> list[str]:
    violations = []
    for line in results_text.split("\n"):
        if "Constraint Violation" in line or "Message:" in line:
            violations.append(line.strip())
    return violations

@app.post("/doctors")
def create_doctor(doctor: DoctorInput):
    # 1. Convert to RDF
    data_g = input_to_rdf(doctor)

    # 2. Validate against SHACL
    conforms, _, results_text = validate(
        data_g,
        shacl_graph=SHAPES_G,
        abort_on_first=False
    )

    if not conforms:
        violations = parse_violations(results_text)
        raise HTTPException(
            status_code=422,
            detail={"message": "SHACL validation failed", "violations": violations}
        )

    # 3. If valid, persist to triple store
    # (insert into Fuseki here)
    return {"status": "created", "id": doctor.id}


# Test
# curl -X POST http://localhost:8000/doctors \
#   -H "Content-Type: application/json" \
#   -d '{"id": "dr_test", "name": "Test Doc", "age": -5, "nhs_number": "INVALID", "specialty": "GP"}'
# → 422 with SHACL violations

# curl -X POST http://localhost:8000/doctors \
#   -H "Content-Type: application/json" \
#   -d '{"id": "dr_valid", "name": "Valid Doc", "age": 45, "nhs_number": "NHS-12345", "specialty": "Cardiology"}'
# → 200
```

---

## Lab 6.4 — SHACL for Graph Integrity After Inference

```python
from pyshacl import validate
from owlready2 import *
from rdflib import Graph

# 1. Build and reason
onto = get_ontology("http://example.org/hospital.owl")
with onto:
    class Person(Thing): pass
    class Doctor(Person): pass
    class Patient(Person): pass
    AllDisjoint([Doctor, Patient])

    class hasAge(DataProperty):
        domain = [Person]
        range = [int]

    alice = Doctor("alice")
    alice.hasAge = [42]
    bob = Patient("bob")
    bob.hasAge = [35]

sync_reasoner_hermit()

# 2. Export reasoned graph
data_g = default_world.as_rdflib_graph()

# 3. Validate with SHACL post-reasoning
SHAPES = """
@prefix sh:  <http://www.w3.org/ns/shacl#> .
@prefix med: <http://example.org/hospital.owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

med:PersonShape
    a sh:NodeShape ;
    sh:targetClass med:Person ;
    sh:property [
        sh:path med:hasAge ;
        sh:minCount 1 ;
        sh:minInclusive 0 ;
        sh:maxInclusive 150 ;
    ] .
"""

shapes_g = Graph()
shapes_g.parse(data=SHAPES, format="turtle")

conforms, _, text = validate(data_g, shacl_graph=shapes_g)
print(f"Post-inference validation: {'PASS' if conforms else 'FAIL'}")
if not conforms:
    print(text)
```
