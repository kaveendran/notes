# Lab 06 — Knowledge Graphs: Ontologies, Taxonomies, and Semantics

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[05_SCHEMA_DESIGN]] | Next: [[07_RDF_AND_SPARQL]]

---

## What You'll Build

A formal ontology for the threat intelligence domain using a schema layer on top of the property graph. You'll define entity types, their hierarchies, cardinality constraints, and valid relationship targets — transforming a flexible graph into a semantically precise knowledge graph.

---

## What Is a Knowledge Graph?

A knowledge graph is a graph database + a formal schema (ontology) + reasoning capability.

```
Graph Database:    nodes, edges, properties — structural
+
Ontology:          what types exist, how they relate, what is valid — semantic
+
Reasoning Engine:  infer new facts from existing facts + rules — inferential
= Knowledge Graph
```

**Examples in the wild**:
- Google Knowledge Graph: powers "knowledge panels" in search results
- Wikidata: open knowledge base underlying Wikipedia's structured data
- DBpedia: RDF extraction of Wikipedia infoboxes
- LinkedIn Economic Graph: jobs, skills, companies, people connections
- Microsoft Academic Graph (retired): papers, authors, citations
- MITRE ATT&CK: formal knowledge graph of adversary tactics and techniques

---

## Ontology Vocabulary

| Term | Meaning | Example |
|---|---|---|
| **Class** | A type/category of entity | `ThreatActor`, `Malware`, `CVE` |
| **Instance** | A specific entity of a class | `APT29` is an instance of `ThreatActor` |
| **Property** | An attribute or relationship type | `uses`, `exploits`, `origin` |
| **Subclass** | A more specific class | `StateSponsored` is a subclass of `ThreatActor` |
| **Domain** | What class a property applies to | `uses` has domain `ThreatActor` |
| **Range** | What class a property points to | `uses` has range `Malware` |
| **Cardinality** | How many values a property can have | `origin` is exactly-1; `aliases` is 0..many |
| **Taxonomy** | A hierarchy of classes | MITRE ATT&CK technique → sub-technique |
| **Ontology** | Full formal schema: classes + properties + constraints | The complete threat intelligence schema |

---

## The Four Layers of a Knowledge Graph

```
Layer 4: Knowledge (assertions)     APT29 uses CobaltStrike with confidence 0.95
Layer 3: Instances                  APT29, CobaltStrike, CVE-2021-40444 (specific entities)
Layer 2: Schema/Ontology            ThreatActor class, Malware class, uses relationship
Layer 1: Meta-schema (RDF/OWL)      The language used to define Layer 2
```

Most property graph databases operate at Layers 3-4. RDF/OWL adds Layers 1-2 formally.

---

## Building an Ontology in Neo4j (Property Graph Style)

Neo4j doesn't enforce OWL natively, but you can implement an ontology layer explicitly.

### Step 1: Define the class hierarchy

```cypher
// Meta-nodes: classes in our ontology
MERGE (c1:_Class {name: "Entity", description: "All things in the knowledge graph"})
MERGE (c2:_Class {name: "ThreatActor", description: "An entity that carries out cyberattacks"})
MERGE (c3:_Class {name: "StateSponsored", description: "Actor backed by a nation state"})
MERGE (c4:_Class {name: "CriminalGroup", description: "Financially motivated threat actor"})
MERGE (c5:_Class {name: "Malware", description: "Malicious software"})
MERGE (c6:_Class {name: "CVE", description: "A documented software vulnerability"})
MERGE (c7:_Class {name: "Software", description: "A software product"})
MERGE (c8:_Class {name: "Technique", description: "An ATT&CK technique or sub-technique"})
MERGE (c9:_Class {name: "Tactic", description: "A high-level ATT&CK tactic"})

// Subclass relationships
MERGE (c2)-[:SUBCLASS_OF]->(c1)
MERGE (c3)-[:SUBCLASS_OF]->(c2)
MERGE (c4)-[:SUBCLASS_OF]->(c2)
MERGE (c5)-[:SUBCLASS_OF]->(c1)
MERGE (c6)-[:SUBCLASS_OF]->(c1)
MERGE (c7)-[:SUBCLASS_OF]->(c1)
MERGE (c8)-[:SUBCLASS_OF]->(c1)
MERGE (c9)-[:SUBCLASS_OF]->(c1)
```

### Step 2: Define property constraints

```cypher
// Meta-nodes: properties with domain and range
MERGE (p1:_Property {name: "uses", description: "A threat actor uses a malware tool"})
MERGE (p1)-[:DOMAIN]->(:_Class {name: "ThreatActor"})
MERGE (p1)-[:RANGE]->(:_Class {name: "Malware"})

MERGE (p2:_Property {name: "exploits", description: "Malware exploits a CVE"})
MERGE (p2)-[:DOMAIN]->(:_Class {name: "Malware"})
MERGE (p2)-[:RANGE]->(:_Class {name: "CVE"})

MERGE (p3:_Property {name: "employs", description: "A threat actor employs an ATT&CK technique"})
MERGE (p3)-[:DOMAIN]->(:_Class {name: "ThreatActor"})
MERGE (p3)-[:RANGE]->(:_Class {name: "Technique"})
```

### Step 3: Instantiate the MITRE ATT&CK taxonomy

```cypher
// MITRE ATT&CK Tactics (top level)
WITH [
  {id: "TA0001", name: "Initial Access", description: "Techniques to gain initial foothold"},
  {id: "TA0002", name: "Execution", description: "Running attacker-controlled code"},
  {id: "TA0003", name: "Persistence", description: "Maintaining access across restarts"},
  {id: "TA0006", name: "Credential Access", description: "Stealing credentials"},
  {id: "TA0007", name: "Discovery", description: "Understanding the environment"},
  {id: "TA0008", name: "Lateral Movement", description: "Moving through the network"},
  {id: "TA0010", name: "Exfiltration", description: "Stealing data"},
  {id: "TA0040", name: "Impact", description: "Disrupting or destroying systems"}
] AS tactics
UNWIND tactics AS t
MERGE (:Tactic {id: t.id, name: t.name, description: t.description})

// MITRE ATT&CK Techniques
WITH [
  {id: "T1566", name: "Phishing", tactic: "TA0001"},
  {id: "T1078", name: "Valid Accounts", tactic: "TA0001"},
  {id: "T1059", name: "Command and Scripting Interpreter", tactic: "TA0002"},
  {id: "T1098", name: "Account Manipulation", tactic: "TA0003"},
  {id: "T1003", name: "OS Credential Dumping", tactic: "TA0006"},
  {id: "T1021", name: "Remote Services", tactic: "TA0008"},
  {id: "T1041", name: "Exfiltration Over C2 Channel", tactic: "TA0010"},
  {id: "T1486", name: "Data Encrypted for Impact", tactic: "TA0040"}
] AS techniques
UNWIND techniques AS t
MERGE (tech:Technique {id: t.id, name: t.name})
WITH tech, t
MATCH (tac:Tactic {id: t.tactic})
MERGE (tech)-[:BELONGS_TO]->(tac)

// Sub-techniques
WITH [
  {id: "T1566.001", name: "Spearphishing Attachment", parent: "T1566"},
  {id: "T1566.002", name: "Spearphishing Link", parent: "T1566"},
  {id: "T1059.001", name: "PowerShell", parent: "T1059"},
  {id: "T1059.003", name: "Windows Command Shell", parent: "T1059"},
  {id: "T1003.001", name: "LSASS Memory", parent: "T1003"},
  {id: "T1003.002", name: "Security Account Manager", parent: "T1003"}
] AS subs
UNWIND subs AS s
MERGE (sub:Technique {id: s.id, name: s.name})
WITH sub, s
MATCH (parent:Technique {id: s.parent})
MERGE (sub)-[:SUB_TECHNIQUE_OF]->(parent)

// Link actors to techniques they employ
MATCH (a:ThreatActor {name: "APT29"})
MATCH (t1:Technique {id: "T1566.001"})
MATCH (t2:Technique {id: "T1003.001"})
MATCH (t3:Technique {id: "T1041"})
MERGE (a)-[:EMPLOYS]->(t1)
MERGE (a)-[:EMPLOYS]->(t2)
MERGE (a)-[:EMPLOYS]->(t3)
```

---

## Ontology-Driven Queries

With the class hierarchy in place, you can write queries that respect the ontology:

```cypher
// What are all the subclasses of ThreatActor?
MATCH (c:_Class {name: "ThreatActor"})<-[:SUBCLASS_OF*]-(sub:_Class)
RETURN sub.name

// Find all instances of ThreatActor and its subclasses
MATCH (c:_Class)-[:SUBCLASS_OF*0..]->(parent:_Class {name: "ThreatActor"})
WITH collect(c.name) AS valid_labels
MATCH (n)
WHERE any(label IN labels(n) WHERE label IN valid_labels)
RETURN n.name, labels(n)

// Validate: find relationships that violate domain/range constraints
MATCH (n)-[r:USES]->(m)
WHERE NOT n:ThreatActor OR NOT m:Malware
RETURN n, r, m, "DOMAIN_RANGE_VIOLATION" AS issue

// Traverse the ATT&CK hierarchy: what tactics do APT29's techniques enable?
MATCH (a:ThreatActor {name: "APT29"})-[:EMPLOYS]->(t:Technique)-[:BELONGS_TO]->(tac:Tactic)
RETURN a.name, collect(DISTINCT tac.name) AS covered_tactics
```

---

## The Wikidata Pattern: Open-World Assumption

Wikidata is the world's largest openly editable knowledge graph (~100M items). Key design principles:

**Open-World Assumption (OWA)**: absence of a fact does NOT mean the fact is false — it just means we don't know it yet.
```
"APT29.origin not in database" → "We don't know APT29's origin" (not "APT29 has no origin")
```

Contrast with **Closed-World Assumption (CWA)** in SQL: if it's not in the database, it doesn't exist.

**Qualifiers**: Wikidata adds metadata to every statement (who claimed it, when, with what source). This is the property graph relationship property pattern at scale.

```
# Wikidata says: "Barack Obama was president of US from 2009 to 2017"
# Not just: Obama--[president_of]-->USA
# But: Obama--[president_of {start: 2009, end: 2017, source: "Wikipedia"}]-->USA
```

This is exactly what we do with `confidence` and `first_observed` on our `:USES` edges.

---

## Knowledge Graph Construction Pipeline

How large knowledge graphs like Google's are built:

```
1. ENTITY EXTRACTION
   Text → Named Entities
   "APT29 used Cobalt Strike in the SolarWinds attack"
   → {APT29: ThreatActor}, {Cobalt Strike: Malware}, {SolarWinds: Incident}

2. RELATION EXTRACTION
   Entities + Text → Relationships
   → APT29 -USED-> Cobalt Strike
   → APT29 -INVOLVED_IN-> SolarWinds attack

3. ENTITY RESOLUTION (Coreference)
   "APT29" = "Cozy Bear" = "Nobelium" → same entity, merge

4. KNOWLEDGE FUSION
   Multiple sources make same claim → increase confidence
   Contradicting sources → flag for human review

5. ONTOLOGY ALIGNMENT
   Map extracted entities to ontology classes
   "Cobalt Strike" → Malware → CommercialTool → C2Framework

6. ENRICHMENT
   Link to external KGs: Wikidata, MITRE ATT&CK, NVD
   Pull additional properties from APIs

7. VALIDATION
   Check domain/range constraints
   Flag orphan nodes, broken relationships
   Human-in-the-loop review for low-confidence assertions
```

---

## Exercise

1. Extend the ATT&CK taxonomy with 5 more techniques and link all 5 threat actors to the techniques they are known to use (use Wikipedia / MITRE ATT&CK website as source)
2. Write a query that computes "technique coverage": for each tactic, what % of its techniques does APT29 use vs APT41?
3. Design an ontology for a hospital domain: Patients, Doctors, Diagnoses, Medications, Procedures. Define the class hierarchy, 10 properties with domain/range constraints, and 3 cardinality rules.
4. Write a Python script that validates the threat graph against domain/range constraints and reports all violations as a structured list.

**You know you got it right when**: your hospital ontology query can answer "find all patients taking medications contraindicated for their diagnosis" — a question that requires traversing 3 levels of the ontology.

---

## Next

→ [[07_RDF_AND_SPARQL]] — The W3C standard for knowledge representation: triples, named graphs, linked data, and SPARQL queries that federate across multiple knowledge bases
