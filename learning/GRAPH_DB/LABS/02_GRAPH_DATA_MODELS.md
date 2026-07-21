# Lab 02 — Graph Data Models: Property Graph vs RDF vs Hypergraph

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[01_GRAPH_THEORY]] | Next: [[03_NEO4J_AND_CYPHER]]

---

## What You'll Build

The same threat intelligence data represented in all three models side-by-side, so you can see exactly how the same fact is expressed differently and understand the trade-offs before choosing a database.

---

## Why This Matters

"Graph database" is a category, not a product. Under the hood, three distinct formal models exist:

| Model | Standard | Databases | Query Language |
|---|---|---|---|
| Property Graph | Vendor-defined (evolving to GQL) | Neo4j, Neptune, Memgraph, ArangoDB | Cypher, Gremlin, AQL |
| RDF (Resource Description Framework) | W3C Standard | Amazon Neptune, Stardog, GraphDB | SPARQL |
| Hypergraph | Research/experimental | HypergraphDB, custom | Varies |

Picking the wrong model causes months of pain. This lab gives you the decision framework.

---

## Model 1: Property Graph

The dominant model in commercial graph databases. Defined by four elements:

```
Nodes        → entities with a label and a property map
Relationships → directed edges with a type and a property map
Labels       → string tags on nodes (e.g., :Person, :Company, :CVE)
Properties   → key-value attributes on nodes OR relationships
```

### What it looks like

```
(:ThreatActor {name: "APT29", origin: "Russia", sophistication: "high"})
    -[:USES {confidence: 0.95, first_seen: "2019-03-12"}]->
(:Malware {name: "Cobalt Strike", category: "C2 Framework", is_commercial: true})
    -[:EXPLOITS {verified: true}]->
(:CVE {id: "CVE-2021-40444", cvss: 8.8, patched: false})
    -[:AFFECTS]->
(:Software {name: "Microsoft Office", vendor: "Microsoft", version: "2019"})
```

### Key strengths
- **Properties on relationships** — the `confidence: 0.95` lives on the USES edge, not a separate table
- **Multiple labels per node** — `(:Person:Employee:Admin)` is valid
- **Intuitive for developers** — reads like natural language patterns
- **Fast traversal** — index-free adjacency, pointer chasing on disk

### Key limitations
- No formal semantic standard (until GQL is finalised)
- Interoperability across vendors requires ETL
- No built-in reasoning/inference engine
- Schema is implicit (flexible but can drift)

---

## Model 2: RDF — Resource Description Framework

W3C standard built for the **Semantic Web**. Everything is expressed as **triples**:

```
Subject → Predicate → Object
```

Every subject and predicate is a URI. Objects can be URIs or literal values.

```turtle
# Turtle notation (most readable RDF serialization)

@prefix threat: <http://threatintel.example.org/> .
@prefix rdfs:   <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .

# Entity declarations
threat:APT29 a threat:ThreatActor ;
    rdfs:label "APT29" ;
    threat:origin "Russia" ;
    threat:sophistication "high" .

threat:CobaltStrike a threat:Malware ;
    rdfs:label "Cobalt Strike" ;
    threat:category "C2 Framework" .

threat:CVE_2021_40444 a threat:CVE ;
    threat:cvssScore "8.8"^^xsd:decimal ;
    threat:patched "false"^^xsd:boolean .

# Relationships as triples
threat:APT29 threat:uses threat:CobaltStrike .
threat:CobaltStrike threat:exploits threat:CVE_2021_40444 .
```

### The problem: properties on relationships don't exist in RDF

In RDF, a triple has no properties. You cannot write:
```
APT29 --[uses, confidence=0.95]--> CobaltStrike
```

**Solution 1: Reification** — create a new node representing the statement:
```turtle
# "The fact that APT29 uses CobaltStrike has confidence 0.95"
threat:stmt1 a rdf:Statement ;
    rdf:subject   threat:APT29 ;
    rdf:predicate threat:uses ;
    rdf:object    threat:CobaltStrike ;
    threat:confidence "0.95"^^xsd:decimal .
```
Ugly and verbose. This is why RDF databases are less popular for operational graphs.

**Solution 2: Named Graphs** — attach metadata to entire graph contexts, not individual triples.

### Key strengths
- **W3C standard** — interoperability across any RDF-compliant system
- **Linked Data** — URIs can resolve to actual web resources (link to DBpedia, Wikidata)
- **SPARQL** — powerful federated queries across multiple endpoints
- **OWL reasoning** — automatic inference of new facts from existing ones
- **Formal ontologies** — schema with logic (subclass, disjoint, equivalence)

### Key limitations
- Verbosity — simple facts require many triples
- No native relationship properties (reification is clunky)
- Steeper learning curve
- Performance often slower than property graph for deep traversal

---

## Model 3: Hypergraph

In a standard graph, an edge connects exactly **2** nodes. In a hypergraph, a **hyperedge** can connect **any number** of nodes simultaneously.

### When standard graphs are insufficient

Consider: "The contract between Company A, Law Firm B, and Regulator C was signed on 2024-01-15."

With standard edges:
```
Company A ——signed_contract——→ Law Firm B
Company A ——signed_contract——→ Regulator C
Law Firm B ——signed_contract——→ Regulator C
```
Three edges, all disconnected — you've lost the fact that these three entities were in the SAME contract.

With a hyperedge:
```
Contract_2024_01_15 connects {Company A, Law Firm B, Regulator C}
    with properties: date="2024-01-15", type="regulatory_consent"
```

### Real-world hypergraph use cases
- **Multi-party contracts** (legal, financial)
- **Group memberships** (a person belongs to a team which belongs to a project)
- **Biological pathways** (a reaction involves multiple enzymes simultaneously)
- **Chemical compounds** (atoms in a molecule form a hyperedge)

### Practical implementation
Most "hypergraph" problems are solved with Property Graph by introducing an intermediate node:

```
# Instead of hyperedge: {Company A, Law Firm B, Regulator C}
# Create a reified Contract node:
(:Contract {id: "C-2024-001", date: "2024-01-15"})
    ←[:PARTY_TO]—(:Company {name: "Company A"})
    ←[:PARTY_TO]—(:LawFirm {name: "Law Firm B"})
    ←[:PARTY_TO]—(:Regulator {name: "Regulator C"})
```

---

## Decision Framework: Which Model to Use?

```
Does your domain have a W3C/Linked Data requirement?
    Yes → RDF (Stardog, GraphDB, Neptune)
    No  ↓

Do relationships need their own properties?
(e.g., "this friendship has weight 0.8 and started in 2020")
    Yes → Property Graph (Neo4j, Neptune PG, Memgraph)
    No  ↓

Do you need formal ontological reasoning?
(e.g., "infer that X is a subclass of Y automatically")
    Yes → RDF + OWL (Stardog, GraphDB)
    No  ↓

Does your data model have edges connecting >2 nodes?
(e.g., multi-party transactions, group events)
    Yes → Property Graph with intermediate nodes, or HypergraphDB
    No  ↓

Default: Property Graph (Neo4j)
```

---

## Side-by-Side: The Same Fact in Each Model

**Fact**: "APT29 uses Cobalt Strike with high confidence since 2019."

### Property Graph (Cypher)
```cypher
CREATE (a:ThreatActor {name: "APT29"})
CREATE (m:Malware {name: "Cobalt Strike"})
CREATE (a)-[:USES {confidence: 0.95, since: date("2019-01-01")}]->(m)
```

### RDF (Turtle + Reification)
```turtle
threat:APT29 threat:uses threat:CobaltStrike .

threat:stmt1 a rdf:Statement ;
    rdf:subject   threat:APT29 ;
    rdf:predicate threat:uses ;
    rdf:object    threat:CobaltStrike ;
    threat:confidence "0.95"^^xsd:decimal ;
    threat:since "2019-01-01"^^xsd:date .
```

### Hypergraph (via intermediate node)
```
Event_APT29_Uses_CS → {APT29, CobaltStrike}
    with properties: confidence=0.95, since=2019-01-01
```

---

## The Emerging Standard: ISO GQL

In 2024, the International Organization for Standardization ratified **GQL (Graph Query Language)** — the first international standard query language for property graphs. Neo4j's Cypher was the primary input.

All major property graph databases are converging on GQL. It looks very similar to Cypher but is vendor-neutral. If you learn Cypher now, GQL will feel like a slight dialect shift.

---

## Exercise

1. Take this real-world scenario: "A bank transaction of $50,000 moved from Account A to Account B via an intermediary at Bank X, flagged by compliance rule R-42 with a risk score of 8.5."
2. Model it as a Property Graph (draw the nodes and edges with properties)
3. Model it as RDF triples (use Turtle notation)
4. Identify which model you'd choose for a fraud detection system and why
5. Identify one case where the hypergraph model would be more natural than the property graph

**You know you got it right when**: you can explain why relationship properties are the decisive factor between Property Graph and RDF for most operational systems.

---

## Next

→ [[03_NEO4J_AND_CYPHER]] — Stand up Neo4j, load your first graph, and write real Cypher queries against the threat intelligence dataset
