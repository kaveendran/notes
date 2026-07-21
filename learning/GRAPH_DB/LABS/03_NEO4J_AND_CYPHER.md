# Lab 03 — Neo4j Setup + Cypher Fundamentals

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[02_GRAPH_DATA_MODELS]] | Next: [[04_ADVANCED_CYPHER]]

---

## What You'll Build

A running Neo4j instance with the full threat intelligence graph loaded. By end of lab you can:
- Create, read, update, and delete nodes and relationships
- Write pattern-matching queries that would take 5 JOINs in SQL
- Understand the Cypher mental model: **you describe a picture, not a procedure**

---

## Setup: Neo4j via Docker

```bash
# Run Neo4j Community Edition
docker run \
  --name neo4j-threat \
  -p 7474:7474 \
  -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password123 \
  -e NEO4J_PLUGINS='["apoc", "graph-data-science"]' \
  -v $(pwd)/neo4j-data:/data \
  neo4j:5.15

# Wait ~30 seconds then open: http://localhost:7474
# Login: neo4j / password123
```

```python
# Python driver
pip install neo4j

from neo4j import GraphDatabase

driver = GraphDatabase.driver(
    "bolt://localhost:7687",
    auth=("neo4j", "password123")
)

def run_query(query, parameters=None):
    with driver.session() as session:
        result = session.run(query, parameters or {})
        return [record.data() for record in result]
```

---

## The Cypher Mental Model

SQL says: "Tell me HOW to join tables."  
Cypher says: "Show me WHAT pattern to find."

```
SQL:    SELECT u.name FROM users u JOIN purchases p ON u.id = p.user_id
        JOIN products pr ON p.product_id = pr.id WHERE pr.category = 'electronics'

Cypher: MATCH (u:User)-[:PURCHASED]->(p:Product {category: 'electronics'})
        RETURN u.name
```

The Cypher pattern `(u:User)-[:PURCHASED]->(p:Product)` is literally a drawing of the graph pattern you want to find. This is its superpower — the query IS the diagram.

### Cypher Pattern Syntax

```
(variable:Label {property: value})   — a node
-[:RELATIONSHIP_TYPE]->              — a directed edge
-[:RELATIONSHIP_TYPE]-               — an edge, ignoring direction
<-[:RELATIONSHIP_TYPE]-             — edge going left
-[:TYPE_A|TYPE_B]->                  — either relationship type
-[*1..3]->                           — 1 to 3 hops (variable length)
-[*]->                               — any number of hops
-[r:TYPE]->                          — bind the relationship to variable r
```

---

## Core Cypher Commands

### CREATE — Add nodes and relationships

```cypher
// Create a threat actor
CREATE (a:ThreatActor {
  name: "APT29",
  origin: "Russia",
  sophistication: "high",
  active_since: date("2008-01-01"),
  aliases: ["Cozy Bear", "The Dukes", "Nobelium"]
})

// Create two nodes and a relationship in one statement
CREATE (a:ThreatActor {name: "APT29"})
CREATE (m:Malware {name: "Cobalt Strike", category: "C2 Framework", commercial: true})
CREATE (a)-[:USES {confidence: 0.95, first_observed: date("2019-03-12")}]->(m)

// WARNING: CREATE always creates new nodes. Running twice = duplicate nodes.
// Use MERGE for idempotent writes (see below).
```

### MERGE — Create-if-not-exists (idempotent)

```cypher
// MERGE matches on the specified properties; creates only if no match
MERGE (a:ThreatActor {name: "APT29"})
ON CREATE SET
  a.origin = "Russia",
  a.sophistication = "high",
  a.created_at = datetime()
ON MATCH SET
  a.last_seen = datetime()

// MERGE a relationship — will not duplicate
MERGE (a:ThreatActor {name: "APT29"})
MERGE (m:Malware {name: "Cobalt Strike"})
MERGE (a)-[r:USES]->(m)
ON CREATE SET r.confidence = 0.95, r.first_observed = date("2019-03-12")
```

### MATCH — Query the graph

```cypher
// Find all threat actors
MATCH (a:ThreatActor)
RETURN a.name, a.origin, a.sophistication

// Find all malware used by APT29
MATCH (a:ThreatActor {name: "APT29"})-[:USES]->(m:Malware)
RETURN m.name, m.category

// Multi-hop: what CVEs can APT29 exploit?
MATCH (a:ThreatActor {name: "APT29"})-[:USES]->(m:Malware)-[:EXPLOITS]->(c:CVE)
RETURN a.name, m.name, c.id, c.cvss
ORDER BY c.cvss DESC

// What software is at risk from any Russian threat actor?
MATCH (a:ThreatActor {origin: "Russia"})
      -[:USES]->(m:Malware)
      -[:EXPLOITS]->(c:CVE)
      -[:AFFECTS]->(s:Software)
RETURN DISTINCT s.name, s.vendor, collect(a.name) AS threat_actors
ORDER BY size(collect(a.name)) DESC
```

### WHERE — Filters

```cypher
// High-confidence usage relationships
MATCH (a:ThreatActor)-[r:USES]->(m:Malware)
WHERE r.confidence > 0.8
RETURN a.name, m.name, r.confidence

// Multiple conditions
MATCH (c:CVE)-[:AFFECTS]->(s:Software)
WHERE c.cvss >= 9.0 AND c.patched = false AND s.vendor = "Microsoft"
RETURN c.id, c.cvss, s.name

// Range on dates
MATCH (a:ThreatActor)-[r:USES]->(m:Malware)
WHERE r.first_observed >= date("2020-01-01")
RETURN a.name, m.name, r.first_observed

// Pattern negation — actors that do NOT use Cobalt Strike
MATCH (a:ThreatActor)
WHERE NOT (a)-[:USES]->(:Malware {name: "Cobalt Strike"})
RETURN a.name
```

### SET and REMOVE — Update properties

```cypher
// Add/update a property
MATCH (a:ThreatActor {name: "APT29"})
SET a.last_active = date("2024-11-15"), a.status = "active"

// Add a label
MATCH (a:ThreatActor {name: "APT29"})
SET a:StateSponsored

// Remove a property
MATCH (a:ThreatActor {name: "APT29"})
REMOVE a.status

// Remove a label
MATCH (a:ThreatActor {name: "APT29"})
REMOVE a:StateSponsored
```

### DELETE and DETACH DELETE

```cypher
// Delete a relationship
MATCH (a:ThreatActor {name: "APT29"})-[r:USES]->(m:Malware {name: "Cobalt Strike"})
DELETE r

// Delete a node (will fail if it has relationships)
MATCH (m:Malware {name: "OldMalware"})
DELETE m

// Delete a node and all its relationships (CAREFUL)
MATCH (m:Malware {name: "OldMalware"})
DETACH DELETE m
```

---

## Loading the Full Threat Intelligence Dataset

```python
# Load the full dataset programmatically
threat_data = {
    "actors": [
        {"name": "APT29", "origin": "Russia", "sophistication": "high", "aliases": ["Cozy Bear", "Nobelium"]},
        {"name": "APT41", "origin": "China", "sophistication": "high", "aliases": ["Double Dragon", "Winnti"]},
        {"name": "Lazarus", "origin": "DPRK", "sophistication": "high", "aliases": ["Hidden Cobra"]},
        {"name": "Sandworm", "origin": "Russia", "sophistication": "high", "aliases": ["Voodoo Bear"]},
        {"name": "FIN7", "origin": "Unknown", "sophistication": "medium", "aliases": ["Carbanak"]},
    ],
    "malware": [
        {"name": "Cobalt Strike", "category": "C2 Framework", "commercial": True},
        {"name": "Mimikatz", "category": "Credential Theft", "commercial": False},
        {"name": "WannaCry", "category": "Ransomworm", "commercial": False},
        {"name": "NotPetya", "category": "Destructive Wiper", "commercial": False},
        {"name": "Carbanak", "category": "Banking Trojan", "commercial": False},
    ],
    "cves": [
        {"id": "CVE-2017-0144", "cvss": 9.3, "name": "EternalBlue", "patched": True},
        {"id": "CVE-2021-40444", "cvss": 8.8, "name": "MSHTML RCE", "patched": True},
        {"id": "CVE-2021-44228", "cvss": 10.0, "name": "Log4Shell", "patched": True},
        {"id": "CVE-2023-23397", "cvss": 9.8, "name": "Outlook Zero-Click", "patched": True},
    ],
    "software": [
        {"name": "Windows SMB v1", "vendor": "Microsoft", "end_of_life": True},
        {"name": "Microsoft Office", "vendor": "Microsoft", "end_of_life": False},
        {"name": "Apache Log4j", "vendor": "Apache", "end_of_life": False},
        {"name": "Microsoft Outlook", "vendor": "Microsoft", "end_of_life": False},
    ],
    "uses": [  # (actor, malware, confidence)
        ("APT29", "Cobalt Strike", 0.95),
        ("APT29", "Mimikatz", 0.90),
        ("APT41", "Cobalt Strike", 0.85),
        ("Lazarus", "WannaCry", 0.99),
        ("Sandworm", "NotPetya", 0.99),
        ("Sandworm", "Mimikatz", 0.75),
        ("FIN7", "Carbanak", 0.98),
    ],
    "exploits": [  # (malware, cve)
        ("WannaCry", "CVE-2017-0144"),
        ("NotPetya", "CVE-2017-0144"),
        ("Cobalt Strike", "CVE-2021-40444"),
        ("Cobalt Strike", "CVE-2021-44228"),
        ("Carbanak", "CVE-2023-23397"),
    ],
    "affects": [  # (cve, software)
        ("CVE-2017-0144", "Windows SMB v1"),
        ("CVE-2021-40444", "Microsoft Office"),
        ("CVE-2021-44228", "Apache Log4j"),
        ("CVE-2023-23397", "Microsoft Outlook"),
    ]
}

def load_dataset(tx, data):
    # Create actors
    for actor in data["actors"]:
        tx.run("""
            MERGE (a:ThreatActor {name: $name})
            SET a.origin = $origin, a.sophistication = $sophistication, a.aliases = $aliases
        """, **actor)
    
    # Create malware
    for malware in data["malware"]:
        tx.run("""
            MERGE (m:Malware {name: $name})
            SET m.category = $category, m.commercial = $commercial
        """, **malware)
    
    # Create CVEs
    for cve in data["cves"]:
        tx.run("""
            MERGE (c:CVE {id: $id})
            SET c.cvss = $cvss, c.name = $name, c.patched = $patched
        """, **cve)
    
    # Create software
    for sw in data["software"]:
        tx.run("""
            MERGE (s:Software {name: $name})
            SET s.vendor = $vendor, s.end_of_life = $end_of_life
        """, **sw)
    
    # Create relationships
    for actor, malware, confidence in data["uses"]:
        tx.run("""
            MATCH (a:ThreatActor {name: $actor})
            MATCH (m:Malware {name: $malware})
            MERGE (a)-[r:USES]->(m)
            SET r.confidence = $confidence
        """, actor=actor, malware=malware, confidence=confidence)
    
    for malware, cve in data["exploits"]:
        tx.run("""
            MATCH (m:Malware {name: $malware})
            MATCH (c:CVE {id: $cve})
            MERGE (m)-[:EXPLOITS]->(c)
        """, malware=malware, cve=cve)
    
    for cve, software in data["affects"]:
        tx.run("""
            MATCH (c:CVE {id: $cve})
            MATCH (s:Software {name: $software})
            MERGE (c)-[:AFFECTS]->(s)
        """, cve=cve, software=software)

with driver.session() as session:
    session.execute_write(load_dataset, threat_data)
    print("Dataset loaded!")
```

---

## Indexes — Essential for Performance

Without indexes, every query scans every node of a given label. Always index the properties you filter on.

```cypher
// Create a uniqueness constraint (enforces uniqueness + creates index)
CREATE CONSTRAINT actor_name_unique IF NOT EXISTS
FOR (a:ThreatActor) REQUIRE a.name IS UNIQUE;

CREATE CONSTRAINT cve_id_unique IF NOT EXISTS
FOR (c:CVE) REQUIRE c.id IS UNIQUE;

// Create a regular index for frequently queried properties
CREATE INDEX actor_origin IF NOT EXISTS FOR (a:ThreatActor) ON (a.origin);
CREATE INDEX cve_cvss IF NOT EXISTS FOR (c:CVE) ON (c.cvss);

// Full-text index for string search
CREATE FULLTEXT INDEX malware_names IF NOT EXISTS
FOR (m:Malware) ON EACH [m.name, m.category];

// Use EXPLAIN / PROFILE to see query plan
EXPLAIN MATCH (a:ThreatActor {name: "APT29"}) RETURN a;
// NodeIndexSeek = good (using index)
// NodeByLabelScan = bad (full scan)
```

---

## Fundamental Cypher Patterns Reference

```cypher
// Count
MATCH (m:Malware) RETURN count(m) AS total_malware

// Group by
MATCH (a:ThreatActor)-[:USES]->(m:Malware)
RETURN m.category, count(a) AS actor_count
ORDER BY actor_count DESC

// Collect into list
MATCH (a:ThreatActor)-[:USES]->(m:Malware)
RETURN a.name, collect(m.name) AS malware_used

// Optional match (like LEFT JOIN — does not exclude if no match)
MATCH (a:ThreatActor)
OPTIONAL MATCH (a)-[:USES]->(m:Malware)
RETURN a.name, count(m) AS malware_count

// Limit and skip
MATCH (c:CVE) WHERE c.cvss >= 9.0
RETURN c.id, c.cvss
ORDER BY c.cvss DESC
LIMIT 10

// Distinct
MATCH (a:ThreatActor)-[:USES]->()-[:EXPLOITS]->(c:CVE)
RETURN DISTINCT c.id, c.cvss
```

---

## Exercise

With the dataset loaded in Neo4j:

1. Find all threat actors that share at least one malware tool (their "tool overlap")
2. Find software that is vulnerable to attacks from more than one threat actor
3. Write a query that returns the full "attack chain": actor → malware → CVE → software for all unpatched CVEs
4. Create a new node: a specific incident `(:Incident {name: "SolarWinds 2020"})` and link it to APT29 with relationship `[:ATTRIBUTED_TO {confidence: 0.99}]`
5. Use `PROFILE` on your most complex query and identify if it's using an index

**You know you got it right when**: you can explain the difference between `CREATE` and `MERGE` and know which to use in a production data pipeline.

---

## Next

→ [[04_ADVANCED_CYPHER]] — Variable-length paths, subqueries, aggregation pipelines, APOC library, and the Graph Data Science plugin
