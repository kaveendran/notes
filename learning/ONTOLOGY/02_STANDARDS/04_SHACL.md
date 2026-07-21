# SHACL — Shapes Constraint Language

> SHACL is how you enforce data quality on RDF graphs. Think JSON Schema but for knowledge graphs.

---

## Why SHACL?

OWL + OWA = "we don't know what we don't know"
SHACL = "this data MUST conform to these rules"

SHACL is **closed-world validation**. You define shapes, and every node must satisfy them.
This is how you build production-quality knowledge graphs.

---

## 1. Core Concepts

| Concept | Meaning |
|---|---|
| **Shape** | A set of constraints on a node |
| **Target** | Which nodes the shape applies to |
| **Constraint** | A rule the node must satisfy |
| **Violation** | When a constraint is not met |

---

## 2. Node Shapes

```turtle
@prefix sh:   <http://www.w3.org/ns/shacl#> .
@prefix ex:   <http://example.org/medical#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

# Shape: every Doctor must have a name and license number
ex:DoctorShape a sh:NodeShape ;
    sh:targetClass ex:Doctor ;         # applies to all ex:Doctor instances
    
    # Must have a name (string, 1..1)
    sh:property [
        sh:path rdfs:label ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:name "Doctor Name"
    ] ;
    
    # Must have a license number (string pattern)
    sh:property [
        sh:path ex:licenseNumber ;
        sh:minCount 1 ;
        sh:pattern "^MD-[0-9]{5}$" ;
        sh:name "License Number"
    ] ;
    
    # Age must be 25–80
    sh:property [
        sh:path ex:age ;
        sh:datatype xsd:integer ;
        sh:minInclusive 25 ;
        sh:maxInclusive 80
    ] .
```

---

## 3. Property Shapes

```turtle
# The treats property must link Doctor to Patient
ex:TreatsShape a sh:PropertyShape ;
    sh:path ex:treats ;
    sh:class ex:Patient ;       # object must be a Patient
    sh:nodeKind sh:IRI ;        # must be an IRI (not blank node)
    sh:minCount 0 ;             # optional
    sh:severity sh:Warning .    # just a warning, not error
```

---

## 4. Constraint Types Reference

```turtle
# Value type constraints
sh:class ex:Doctor                    # must be an instance of Doctor
sh:datatype xsd:integer               # must be integer
sh:nodeKind sh:IRI                    # sh:IRI | sh:BlankNode | sh:Literal

# Cardinality
sh:minCount 1
sh:maxCount 3

# Value range
sh:minInclusive 0
sh:maxInclusive 150
sh:minExclusive 0
sh:maxExclusive 150

# String constraints
sh:minLength 2
sh:maxLength 100
sh:pattern "^[A-Z][a-z]+"      # regex
sh:languageIn ("en" "fr")       # language tags

# In / not in
sh:in ( "active" "inactive" "suspended" )
sh:not [ sh:in ( "deleted" ) ]

# Logical combinations
sh:and ( sh:NodeShape1 sh:NodeShape2 )
sh:or  ( sh:NodeShape1 sh:NodeShape2 )
sh:not sh:NodeShape1
sh:xone ( sh:NodeShape1 sh:NodeShape2 )  # exactly one

# SPARQL-based constraint
sh:sparql [
    sh:message "Doctor cannot treat themselves" ;
    sh:select """
        SELECT $this WHERE {
            $this ex:treats $this .
        }
    """
] .
```

---

## 5. SPARQL Constraints (Advanced)

```turtle
ex:NoCyclicTreatmentShape a sh:NodeShape ;
    sh:targetClass ex:Doctor ;
    sh:sparql [
        a sh:SPARQLConstraint ;
        sh:message "A doctor cannot be their own patient" ;
        sh:prefixes ex: ;
        sh:select """
            SELECT $this WHERE {
                $this ex:treats $this .
            }
        """
    ] .

ex:MaxPatientsShape a sh:NodeShape ;
    sh:targetClass ex:Doctor ;
    sh:sparql [
        a sh:SPARQLConstraint ;
        sh:message "A doctor cannot have more than 50 active patients" ;
        sh:select """
            SELECT $this WHERE {
                {
                    SELECT $this (COUNT(?p) AS ?n) WHERE {
                        $this ex:treats ?p .
                        ?p ex:status ex:Active .
                    }
                    GROUP BY $this
                }
                FILTER(?n > 50)
            }
        """
    ] .
```

---

## Lab 6.1 — Validate with pyshacl

```python
# pip install pyshacl rdflib

from pyshacl import validate
from rdflib import Graph

# Data graph
data_graph = Graph()
data_graph.parse(data="""
    @prefix ex: <http://example.org/medical#> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
    
    ex:alice a ex:Doctor ;
        rdfs:label "Dr. Alice Smith" ;
        ex:licenseNumber "MD-12345" ;
        ex:age 35 .
    
    ex:bob a ex:Doctor ;
        ex:age 200 .              # invalid age
        # missing label and license
""", format="turtle")

# Shape graph
shapes_graph = Graph()
shapes_graph.parse("doctor_shapes.ttl", format="turtle")

# Validate
conforms, results_graph, results_text = validate(
    data_graph,
    shacl_graph=shapes_graph,
    inference='rdfs',
    abort_on_first=False
)

print(f"Conforms: {conforms}")
print(results_text)
```

**Output**:
```
Conforms: False

Constraint Violation in MinCountConstraintComponent (sh:minCount):
    Severity: sh:Violation
    Source Shape: ex:DoctorShape
    Focus Node: ex:bob
    Result Path: rdfs:label
    Message: "Less than 1 values on ex:bob->rdfs:label"

Constraint Violation in MaxInclusiveConstraintComponent (sh:maxInclusive):
    Focus Node: ex:bob
    Result Path: ex:age
    Value: 200
    Message: "Value is not <= 80"
```

---

## Lab 6.2 — SHACL for API Input Validation

```python
from fastapi import FastAPI, HTTPException
from rdflib import Graph
from pyshacl import validate

app = FastAPI()

shapes = Graph()
shapes.parse("shapes/doctor_shapes.ttl", format="turtle")

@app.post("/doctors")
async def create_doctor(doctor_ttl: str):
    """Accept Turtle-formatted doctor data and validate before storage"""
    
    data = Graph()
    try:
        data.parse(data=doctor_ttl, format="turtle")
    except Exception as e:
        raise HTTPException(400, f"Invalid Turtle: {e}")
    
    conforms, _, report = validate(data, shacl_graph=shapes)
    
    if not conforms:
        # Parse violations from report graph
        violations = extract_violations(report)
        raise HTTPException(422, {"violations": violations})
    
    # Save to triple store
    store_to_fuseki(data)
    return {"status": "created"}

def extract_violations(report_graph):
    violations = []
    SHACL = "http://www.w3.org/ns/shacl#"
    for _, _, msg in report_graph.triples((None, f"{SHACL}resultMessage", None)):
        violations.append(str(msg))
    return violations
```

---

## Key Takeaways

1. SHACL = closed-world validation for RDF (unlike OWL's open world)
2. Shapes target classes, then define property constraints
3. SPARQL-based constraints handle complex business rules
4. Use SHACL at API boundaries — validate before you store
5. Severity levels: Violation (error), Warning, Info
