# Real-World Case Studies

---

## Case Study 1: SNOMED CT — Healthcare at Scale

**What**: The world's largest clinical terminology ontology.
**Scale**: 350,000+ clinical concepts, 1.4M+ descriptions, 470,000+ relationships.
**OWL Profile**: EL (not full DL — needed for tractable reasoning at this scale).

### Architecture
```
SNOMED CT Core
├── Concepts (classes)
│   ├── Clinical finding (404684003)
│   │   ├── Disease
│   │   ├── Disorder
│   │   └── Finding
│   ├── Procedure (71388002)
│   ├── Body structure (123037004)
│   └── Substance (105590001)
│
└── Relationships (properties)
    ├── |is a|                    -- class hierarchy
    ├── |finding site|            -- where in the body
    ├── |associated morphology|   -- what structural change
    ├── |causative agent|         -- what caused it
    └── |severity|                -- mild, moderate, severe
```

### Example Concept
```
Concept: Acute myocardial infarction (22298006)
|is a| → Myocardial infarction
|is a| → Acute disease
|finding site| → Heart structure
|associated morphology| → Infarction
```

### Why EL profile?
```
EL reasoning: Polynomial time → can handle 350k concepts
SROIQ reasoning: Exponential → would take hours/days at this scale
```

### Lesson for Engineers
> When your ontology needs to scale to millions of concepts, choose EL.
> Trade expressivity for tractability.

---

## Case Study 2: Google Knowledge Graph — Search Grounding

**What**: Powers knowledge panels in Google Search.
**Scale**: ~500 billion facts.
**Public schema**: Schema.org (lightweight, not OWL)
**Internal schema**: Proprietary, much richer

### How Websites Feed It
```html
<!-- Your website markup that Google reads -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Acme Corporation",
  "url": "https://acme.com",
  "sameAs": [
    "https://www.wikidata.org/wiki/Q12345",
    "https://en.wikipedia.org/wiki/Acme_Corporation"
  ],
  "employee": {
    "@type": "Person",
    "name": "John Doe",
    "jobTitle": "CEO"
  }
}
</script>
```

### The sameAs Link
`owl:sameAs` / `schema:sameAs` is how Google links your entity to canonical KG entities.
This is entity resolution at web scale.

### Lesson for Engineers
> Your ontology doesn't have to be OWL to be useful.
> Schema.org is basically RDFS — minimal schema, massive scale.
> Trade formal reasoning for adoption.

---

## Case Study 3: Palantir Foundry — Defense & Intelligence

**Context**: Used by US military, intelligence agencies, major banks, NHS.
**Core pattern**: Ontology as a **semantic integration layer** above siloed data.

### The Problem They Solve
```
Before Palantir:
  Database 1: Person table (SSN, name, address)
  Database 2: Vehicle registry (VIN, owner_id, license_plate)
  Database 3: Financial transactions (account_id, amount, timestamp)
  
  Problem: No standard way to say "Person in DB1" = "owner_id in DB2"
  Analysis requires: joining across systems manually, ETL, data copies

After Palantir Ontology:
  Object Type: Person (backed by all three, entity-resolved)
  Object Type: Vehicle (backed by DB2)
  
  Link: Person --owns--> Vehicle (resolved from DB2.owner_id = DB1.SSN)
  Link: Person --initiatedTransaction--> Transaction
  
  Analysis: query the ontology, not the databases
```

### Entity Resolution (The Hard Part)
```python
# Palantir's entity resolution pipeline (simplified)
# Across three databases, "John Smith" might appear as:
# DB1: {"name": "John Smith", "dob": "1985-03-15", "ssn": "123-45-6789"}
# DB2: {"owner": "J. Smith", "license": "ABC123"}
# DB3: {"account_holder": "JOHN SMITH", "account": "ACC-9876"}

# Entity resolution using ontology + ML:
def resolve_entity(candidates: list[dict]) -> str:
    """
    Returns a canonical entity IRI if candidates refer to same entity
    Uses: string similarity, date matching, graph neighborhood
    """
    features = extract_features(candidates)
    similarity = cosine_similarity(features)
    
    if similarity > THRESHOLD:
        return create_merged_entity(candidates)
    return None
```

### Lesson for Engineers
> The real value isn't the ontology itself — it's **entity resolution**.
> Linking the same real-world thing across multiple systems.
> This is what makes an ontology commercially valuable.

---

## Case Study 4: BMW Digital Twin — Connected Factory

**What**: BMW uses digital twins backed by ontologies for factory automation.
**Domain**: Manufacturing operations, quality control.
**Standard used**: RAMI 4.0 (Reference Architecture Model Industrie 4.0)

### The Ontology-Twin Loop
```
Physical World → Sensors → MQTT/OPC-UA → 
→ Ontology Population (RDF assertions) → 
→ OWL Reasoning (anomaly detection) →
→ Alert / Action → Physical World
```

### Key Ontology Patterns Used
```turtle
# Asset Administration Shell — the AAS/RAMI 4.0 standard
aas:Submodel rdfs:subClassOf aas:Identifiable .
aas:SubmodelElement rdfs:subClassOf aas:Referable .

# Component ontology
rami:ManufacturingUnit a owl:Class ;
    rdfs:subClassOf [
        owl:onProperty rami:hasCapability ;
        owl:someValuesFrom rami:Capability
    ] .

# Quality control — defect classification
qc:DefectType a owl:Class .
qc:SurfaceDefect rdfs:subClassOf qc:DefectType .
qc:DimensionalDefect rdfs:subClassOf qc:DefectType .

# Rule: part with dimensional defect → reject
qc:Part rdfs:subClassOf [
    owl:onProperty qc:hasDefect ;
    owl:allValuesFrom [
        owl:complementOf qc:DimensionalDefect
    ]
] .  # Parts can't have dimensional defects (they'd be invalid)
```

### Lesson for Engineers
> In manufacturing, the value is **downstream impact analysis**.
> OWL transitivity on `feeds`/`isPartOf` gives you this for free.
> When machine A fails, what downstream stations are affected? — One SPARQL query.

---

## Case Study 5: NHS — Medical Knowledge Graph

**What**: UK's National Health Service uses linked data for clinical decision support.
**Challenge**: 50+ different EHR systems, all using different codes.
**Solution**: Ontology-driven data integration with SNOMED CT as the semantic backbone.

### Cross-System Linking
```
System A: EMIS (uses Read codes)
System B: SystmOne (uses CTV3 codes)  
System C: Cerner (uses ICD-10 codes)

Mapping:
Read:H23 → SNOMED:22298006 (Acute MI)
CTV3:G30 → SNOMED:22298006
ICD:I21   → SNOMED:22298006

Now all systems speak the same semantic language.
```

### SPARQL for Clinical Decision Support
```sparql
# Find patients on Drug X who also have Condition Y
# (potential dangerous interaction)
SELECT ?patient ?drug ?condition
WHERE {
    ?patient a :Patient ;
             :prescribedMedication ?drug ;
             :hasCondition ?condition .
    
    ?drug :snomedCode ?drugCode .
    ?condition :snomedCode ?condCode .
    
    # Is this drug contraindicated for this condition?
    ?interaction a :DrugConditionInteraction ;
                 :drug ?drugCode ;
                 :condition ?condCode ;
                 :severity :High .
}
```

### Lesson for Engineers
> Ontologies are **interoperability infrastructure**.
> The same entity (MI) has 3 different codes in 3 different systems.
> The ontology is the Rosetta Stone.

---

## Case Study 6: Financial Ontology (FIBO)

**What**: Financial Industry Business Ontology — used by Bloomberg, Goldman Sachs, SEC.
**Scope**: Banks, securities, derivatives, regulatory reporting.
**OWL Profile**: OWL 2 DL (needs full expressivity for complex financial instruments)

### Key Ontology Structures
```turtle
# A Bond is a debt instrument
fibo-fnd:Bond a owl:Class ;
    owl:equivalentClass [
        owl:intersectionOf (
            fibo-fnd:DebtInstrument
            [ owl:onProperty fibo-fnd:hasFaceValue ;
              owl:someValuesFrom fibo-fnd:MonetaryAmount ]
            [ owl:onProperty fibo-fnd:hasMaturityDate ;
              owl:someValuesFrom xsd:date ]
        )
    ] .

# RegRep: every trade must have a counterparty
fibo-fnd:Trade rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty fibo-fnd:hasCounterparty ;
    owl:minCardinality 1
] .
```

### Lesson for Engineers
> Financial regulation requires **formal provability**.
> "This trade was legal because of axiom X, which was satisfied by data Y."
> Only a formal ontology gives you this — not just documentation.

---

## Summary: When to Use What

| Scenario | Recommendation |
|---|---|
| 350k+ concepts, clinical | OWL EL + ELK reasoner |
| Web-scale, millions of domains | Schema.org (RDFS-like) |
| Enterprise data integration | OWL 2 DL + entity resolution |
| Real-time IoT + reasoning | OWL-RL + SOSA/SSN |
| Financial/regulatory | OWL 2 DL + FIBO |
| Cross-system medical data | SNOMED CT as backbone |
| AI grounding | OWL 2 DL + Claude API |
