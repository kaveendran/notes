# Lab 07 — RDF Triples + SPARQL Queries

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[06_KNOWLEDGE_GRAPHS]] | Next: [[08_OWL_AND_REASONING]]

---

## What You'll Build

A SPARQL endpoint with the threat intelligence knowledge graph in RDF format. You'll federate queries across your local graph and the publicly available MITRE ATT&CK SPARQL endpoint — pulling external knowledge into your analysis without copying it.

---

## The RDF Model: Everything Is a Triple

RDF (Resource Description Framework) reduces all knowledge to one primitive: the **triple**.

```
Subject  →  Predicate  →  Object

"APT29"  →  "uses"     →  "Cobalt Strike"
"APT29"  →  "origin"   →  "Russia"
"APT29"  →  "type"     →  "ThreatActor"
```

Every subject and predicate is a **URI** (Uniform Resource Identifier). Objects can be URIs or **literals** (strings, numbers, dates).

**Why URIs?** Because `"APT29"` is ambiguous — there could be a thousand things named APT29 across different databases. A URI is globally unique:
```
<https://threatintel.example.org/actors/APT29>
```

This is what makes RDF the foundation of the **Semantic Web** — knowledge graphs can link to each other across the internet.

---

## RDF Serialization Formats

The same triples, four ways to write them:

### Turtle (most readable)
```turtle
@prefix threat: <https://threatintel.example.org/> .
@prefix rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:   <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .

threat:APT29 a threat:ThreatActor ;
    rdfs:label "APT29" ;
    threat:origin "Russia" ;
    threat:sophistication "high" ;
    threat:alias "Cozy Bear", "The Dukes", "Nobelium" ;
    threat:activeSince "2008-01-01"^^xsd:date .

threat:CobaltStrike a threat:Malware ;
    rdfs:label "Cobalt Strike" ;
    threat:category "C2 Framework" ;
    threat:commercial "true"^^xsd:boolean .

threat:APT29 threat:uses threat:CobaltStrike .
```

### JSON-LD (most web-friendly)
```json
{
  "@context": {
    "threat": "https://threatintel.example.org/",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#"
  },
  "@id": "threat:APT29",
  "@type": "threat:ThreatActor",
  "rdfs:label": "APT29",
  "threat:origin": "Russia",
  "threat:uses": {"@id": "threat:CobaltStrike"}
}
```

### N-Triples (simplest, one triple per line)
```
<https://threatintel.example.org/APT29> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://threatintel.example.org/ThreatActor> .
<https://threatintel.example.org/APT29> <https://threatintel.example.org/origin> "Russia" .
<https://threatintel.example.org/APT29> <https://threatintel.example.org/uses> <https://threatintel.example.org/CobaltStrike> .
```

---

## Setting Up a SPARQL Endpoint (Apache Jena Fuseki)

```bash
# Run Fuseki via Docker
docker run -p 3030:3030 \
  -e ADMIN_PASSWORD=admin \
  stain/jena-fuseki

# Open http://localhost:3030
# Create a dataset named "threat"
```

### Python: Load RDF and Query with SPARQLWrapper

```python
pip install rdflib SPARQLWrapper

from rdflib import Graph, Namespace, RDF, RDFS, Literal, URIRef, XSD
from rdflib.namespace import OWL

# Namespace definitions
THREAT = Namespace("https://threatintel.example.org/")

# Create the graph
g = Graph()
g.bind("threat", THREAT)
g.bind("rdfs", RDFS)

# Add triples
APT29 = THREAT.APT29
CobaltStrike = THREAT.CobaltStrike
CVE_2021_40444 = THREAT["CVE-2021-40444"]
MicrosoftOffice = THREAT.MicrosoftOffice

# Entity types
g.add((APT29, RDF.type, THREAT.ThreatActor))
g.add((CobaltStrike, RDF.type, THREAT.Malware))
g.add((CVE_2021_40444, RDF.type, THREAT.CVE))
g.add((MicrosoftOffice, RDF.type, THREAT.Software))

# Labels
g.add((APT29, RDFS.label, Literal("APT29")))
g.add((CobaltStrike, RDFS.label, Literal("Cobalt Strike")))

# Properties
g.add((APT29, THREAT.origin, Literal("Russia")))
g.add((APT29, THREAT.sophistication, Literal("high")))
g.add((CVE_2021_40444, THREAT.cvss, Literal(8.8, datatype=XSD.decimal)))
g.add((CVE_2021_40444, THREAT.patched, Literal(True, datatype=XSD.boolean)))

# Relationships
g.add((APT29, THREAT.uses, CobaltStrike))
g.add((CobaltStrike, THREAT.exploits, CVE_2021_40444))
g.add((CVE_2021_40444, THREAT.affects, MicrosoftOffice))

# Serialize to Turtle
print(g.serialize(format="turtle"))

# Save to file
g.serialize("threat-intel.ttl", format="turtle")
```

---

## SPARQL Query Language

SPARQL (SPARQL Protocol and RDF Query Language) is to RDF what Cypher is to property graphs. Four query forms:

### SELECT — Return table of values (like SQL SELECT)

```sparql
PREFIX threat: <https://threatintel.example.org/>
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>

# All threat actors and their origins
SELECT ?actor ?label ?origin
WHERE {
  ?actor a threat:ThreatActor .
  ?actor rdfs:label ?label .
  OPTIONAL { ?actor threat:origin ?origin }
}
ORDER BY ?origin
```

```sparql
# Malware used by Russian actors
SELECT ?actorLabel ?malwareLabel
WHERE {
  ?actor a threat:ThreatActor ;
         threat:origin "Russia" ;
         rdfs:label ?actorLabel ;
         threat:uses ?malware .
  ?malware rdfs:label ?malwareLabel .
}
```

```sparql
# CVEs with CVSS >= 9.0 and the software they affect
SELECT ?cveId ?cvss ?softwareName
WHERE {
  ?cve a threat:CVE ;
       threat:cvss ?cvss ;
       threat:affects ?software .
  ?software rdfs:label ?softwareName .
  BIND(STRAFTER(STR(?cve), STR(threat:)) AS ?cveId)
  FILTER (?cvss >= 9.0)
}
ORDER BY DESC(?cvss)
```

### ASK — Boolean: does this pattern exist?

```sparql
# Does APT29 use Cobalt Strike?
ASK {
  threat:APT29 threat:uses threat:CobaltStrike .
}
# → true / false
```

### CONSTRUCT — Build a new RDF graph from results

```sparql
# Build a "simplified" graph with only actor→software relationships
CONSTRUCT {
  ?actor threat:threatens ?software .
  ?actor rdfs:label ?actorLabel .
  ?software rdfs:label ?softLabel .
}
WHERE {
  ?actor a threat:ThreatActor ;
         rdfs:label ?actorLabel ;
         threat:uses/threat:exploits/threat:affects ?software .
  ?software rdfs:label ?softLabel .
}
```

### DESCRIBE — Dump all facts about a resource

```sparql
DESCRIBE threat:APT29
# Returns all triples where APT29 is subject or object
```

---

## SPARQL Advanced Features

### OPTIONAL (LEFT JOIN equivalent)

```sparql
SELECT ?actor ?origin ?firstSeen
WHERE {
  ?actor a threat:ThreatActor .
  OPTIONAL { ?actor threat:origin ?origin }
  OPTIONAL { ?actor threat:activeSince ?firstSeen }
}
```

### FILTER with functions

```sparql
SELECT ?actor ?label
WHERE {
  ?actor a threat:ThreatActor ;
         rdfs:label ?label .
  FILTER(CONTAINS(LCASE(STR(?label)), "apt"))
  FILTER(NOT EXISTS { ?actor threat:origin "Unknown" })
}
```

### GROUP BY and aggregates

```sparql
# Count malware per actor
SELECT ?actorLabel (COUNT(?malware) AS ?toolCount)
WHERE {
  ?actor a threat:ThreatActor ;
         rdfs:label ?actorLabel ;
         threat:uses ?malware .
}
GROUP BY ?actorLabel
HAVING (COUNT(?malware) > 1)
ORDER BY DESC(?toolCount)
```

### Property paths (equivalent to Cypher's `*`)

```sparql
# Actor can reach software through any chain
SELECT ?actor ?software
WHERE {
  ?actor a threat:ThreatActor .
  ?actor (threat:uses/threat:exploits/threat:affects)+ ?software .
  ?software a threat:Software .
}

# Transitive subclass lookup
SELECT ?subclass
WHERE {
  ?subclass rdfs:subClassOf* threat:ThreatActor .
}
```

---

## Federated Queries: Querying Multiple SPARQL Endpoints

This is RDF's killer feature — query across databases without moving data.

```sparql
# Query your local graph AND the DBpedia public endpoint simultaneously
PREFIX threat: <https://threatintel.example.org/>
PREFIX dbo:    <http://dbpedia.org/ontology/>
PREFIX dbr:    <http://dbpedia.org/resource/>

SELECT ?actorLabel ?countryCapital
WHERE {
  # From our local graph
  ?actor a threat:ThreatActor ;
         rdfs:label ?actorLabel ;
         threat:origin ?originCountry .
  
  # From DBpedia (federated)
  SERVICE <http://dbpedia.org/sparql> {
    ?country a dbo:Country ;
             rdfs:label ?originCountry@en ;
             dbo:capital/rdfs:label ?countryCapital .
  }
}
```

---

## Python: Running SPARQL Queries

```python
from rdflib import Graph

# Load the graph
g = Graph()
g.parse("threat-intel.ttl", format="turtle")

# Run SPARQL
q = """
PREFIX threat: <https://threatintel.example.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?actorLabel ?malwareLabel
WHERE {
  ?actor a threat:ThreatActor ;
         rdfs:label ?actorLabel ;
         threat:uses ?malware .
  ?malware rdfs:label ?malwareLabel .
}
"""

results = g.query(q)
for row in results:
    print(f"{row.actorLabel} uses {row.malwareLabel}")

# CONSTRUCT — returns a new Graph
construct_q = """
PREFIX threat: <https://threatintel.example.org/>
CONSTRUCT { ?a threat:threatens ?s }
WHERE {
  ?a threat:uses/threat:exploits/threat:affects ?s .
}
"""
new_graph = g.query(construct_q).graph
print(new_graph.serialize(format="turtle"))
```

---

## Linked Data Principles (Tim Berners-Lee's 4 Rules)

1. Use URIs as names for things
2. Use HTTP URIs so people can look up those names
3. When someone looks up a URI, provide useful information using standards (RDF, SPARQL)
4. Include links to other URIs so they can discover more things

Applied to our graph: our `threat:APT29` URI should resolve to data about APT29, and should link to `https://attack.mitre.org/groups/G0016/` (the official MITRE ATT&CK URI for APT29).

---

## Exercise

1. Load the full threat intelligence dataset into RDFlib (convert all 5 actors, malware, CVEs, software, and relationships from Lab 03 to RDF triples)
2. Write SPARQL equivalents for all 5 queries from Lab 03
3. Use CONSTRUCT to generate a "risk summary graph": only actors and the software they threaten, flattening the malware/CVE intermediaries
4. Write an ASK query that checks "Is Microsoft Office reachable from any DPRK-origin actor?" — what would a security analyst use this for?
5. Research: find a public SPARQL endpoint (DBpedia, Wikidata, or MITRE ATT&CK) and write one federated query that combines it with your local graph

**You know you got it right when**: your CONSTRUCT query produces a graph that a policy-maker (not a security analyst) could read — high-level actor → software risk without needing to know about CVEs.

---

## Next

→ [[08_OWL_AND_REASONING]] — Web Ontology Language: class hierarchies, property restrictions, and automated reasoning engines that infer new facts from existing ones
