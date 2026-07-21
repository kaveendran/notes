# Lab 05 — Graph Schema Design: Modeling Real Problems

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[04_ADVANCED_CYPHER]] | Next: [[06_KNOWLEDGE_GRAPHS]]

---

## What You'll Build

A refactored and extended version of the threat intelligence graph with proper schema — remodeling three common design mistakes and adding a new domain (incident tracking) that exercises all schema principles.

---

## Why Schema Design Matters in Graphs

Graph databases are schemaless by default. This is a feature — rapid prototyping is easy. It is also a trap — bad schemas compound over time in ways that don't in relational databases, because the schema IS the query. A bad property name means every query that uses it is wrong. A reversed relationship direction means every traversal goes the wrong way.

---

## Principle 1: Node Labels Are Nouns, Relationship Types Are Verbs

```
Good:
(:ThreatActor)-[:USES]->(:Malware)         ✓ reads like English
(:Malware)-[:EXPLOITS]->(:CVE)             ✓
(:CVE)-[:AFFECTS]->(:Software)             ✓

Bad:
(:ThreatActor)-[:MALWARE]->(:Malware)      ✗ noun as relationship type
(:ThreatActor)-[:IS_USING]->(:Malware)     ✗ tense ambiguity; use present tense
(:Actor)-[:use]->(:Tool)                   ✗ mixed case conventions
```

**Conventions**:
- Node labels: `PascalCase` — `:ThreatActor`, `:SoftwareVersion`
- Relationship types: `SCREAMING_SNAKE_CASE` — `:EXPLOITS`, `:ATTRIBUTED_TO`
- Properties: `camelCase` — `firstObserved`, `cvssScore`

---

## Principle 2: Direction Reflects Information Flow, Not Process Flow

Relationship direction should answer: "who/what is the subject?"

```
// The threat actor uses the malware (actor is subject)
(:ThreatActor)-[:USES]->(:Malware)    ✓

// Don't reverse it because "malware is used by actor" is also true —
// Cypher can query both directions: -[:USES]-  (no arrowhead = both directions)
(:Malware)-[:USED_BY]->(:ThreatActor) ✗ redundant inverse relationship

// CVE affects software (CVE is subject of effect)
(:CVE)-[:AFFECTS]->(:Software)        ✓

// Temporal/ownership — owned is the subject being owned
(:Organization)-[:OWNS]->(:Asset)     ✓
```

**Anti-pattern**: creating BOTH `[:USES]` and `[:USED_BY]` as parallel relationships. This doubles storage and requires keeping them in sync.

---

## Principle 3: Properties vs. Relationship Properties vs. Intermediate Nodes

This is the hardest design decision. Three choices for "the confidence score on the USES relationship":

### Choice A: Property on the relationship (correct here)
```cypher
(a)-[:USES {confidence: 0.95, since: date("2019-01-01")}]->(m)
```
Use when: the property describes THIS SPECIFIC connection between A and B.

### Choice B: Property on a node (wrong here)
```cypher
(a:ThreatActor {confidence: 0.95})  // whose confidence? of what?
```
Use when: the property is intrinsic to the entity itself.

### Choice C: Intermediate "relationship node" (for complex cases)
```cypher
(:ThreatActor)-[:PARTICIPATED_IN]->
  (:Attribution {confidence: 0.95, source: "FBI report", date: date("2024-01-15"), method: "TTPs"})
->[:TARGETS]->(:Malware)
```
Use when: the "relationship" has so many attributes it's becoming an entity itself, OR when the same relationship can have multiple instances over time (you can't have two [:USES] edges with different dates between the same nodes if you need them both — use an intermediate node).

---

## Principle 4: When to Reify (Create a Node for an Event)

Real-world events often connect more than two entities. Model the event as a node.

```
BAD — losing data:
(:Incident)-[:USED]->(:Malware)
(:Incident)-[:TARGETED]->(:Organization)
// What was the relationship between the malware usage and the target? Lost.

GOOD — event node:
(:Incident {name: "SolarWinds 2020", date: date("2020-12-13")})
  <-[:ATTRIBUTED_TO {confidence: 0.99}]-(:ThreatActor {name: "APT29"})
  -[:DEPLOYED_IN]->(:Malware {name: "SUNBURST"})
  -[:TARGETED]->(:Organization {name: "SolarWinds"})
```

### Incident tracking example (extending our graph)

```cypher
// Create an incident
MERGE (i:Incident {id: "INC-2020-001", name: "SolarWinds Supply Chain Attack"})
SET i.date = date("2020-12-13"),
    i.severity = "critical",
    i.type = "supply_chain",
    i.affected_count = 18000

// Link actor (with evidence quality)
MATCH (a:ThreatActor {name: "APT29"})
MERGE (a)-[:ATTRIBUTED_TO {confidence: 0.99, source: "NSA/CISA Advisory"}]->(i)

// Link malware used
MERGE (m:Malware {name: "SUNBURST", category: "Backdoor"})
MERGE (i)-[:INVOLVED]->(m)

// Link targeted org
MERGE (org:Organization {name: "SolarWinds", sector: "Technology", country: "US"})
MERGE (i)-[:TARGETED]->(org)

// Link the CVE used
MERGE (c:CVE {id: "CVE-2020-10148", cvss: 9.8, name: "SolarWinds Orion Auth Bypass"})
MERGE (m)-[:EXPLOITS]->(c)
```

---

## Principle 5: Avoid Overly Generic Nodes

```
BAD:
(:Node {type: "actor", name: "APT29"})    // type as property
(:Entity {kind: "malware", name: "SUNBURST"})

GOOD:
(:ThreatActor {name: "APT29"})
(:Malware {name: "SUNBURST"})
```

Generic `:Node` or `:Entity` labels mean you can't write efficient label-scoped queries. Always use specific labels. A node can have multiple labels — `:Person:Employee:Admin` — to handle IS-A relationships.

---

## Principle 6: Relationship Granularity

Too fine-grained:
```
(:APT29)-[:USED_COBALT_STRIKE_IN_Q1_2019]->(:CobaltStrike)
// Query: you can't write generic "uses" queries anymore
```

Too coarse-grained:
```
(:APT29)-[:RELATED_TO]->(:CobaltStrike)
// Meaningless — RELATED_TO could mean anything
```

Right granularity:
```
(:ThreatActor)-[:USES {since: date("2019-01-01"), campaign: "Q1-2019"}]->(:Malware)
// Generic type, specific properties
```

**Rule**: use different relationship types when the semantics meaningfully differ. Use properties to distinguish instances.

---

## Principle 7: Indexing Strategy

```cypher
// Constraints (unique + indexed) — for lookup keys
CREATE CONSTRAINT IF NOT EXISTS FOR (a:ThreatActor) REQUIRE a.name IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (c:CVE) REQUIRE c.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (i:Incident) REQUIRE i.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (o:Organization) REQUIRE (o.name, o.country) IS UNIQUE;

// Indexes — for range queries and filtering
CREATE INDEX IF NOT EXISTS FOR (c:CVE) ON (c.cvss);
CREATE INDEX IF NOT EXISTS FOR (a:ThreatActor) ON (a.origin);
CREATE INDEX IF NOT EXISTS FOR (i:Incident) ON (i.date);
CREATE INDEX IF NOT EXISTS FOR (m:Malware) ON (m.category);

// Full-text index — for search
CREATE FULLTEXT INDEX entity_search IF NOT EXISTS
FOR (n:ThreatActor|Malware|CVE|Software|Incident)
ON EACH [n.name, n.id];

// Use full-text search
CALL db.index.fulltext.queryNodes("entity_search", "cobalt*")
YIELD node, score
RETURN node.name, labels(node), score
```

---

## Anti-Patterns Reference

| Anti-Pattern | Problem | Fix |
|---|---|---|
| `[:RELATED_TO]` everywhere | Queries can't distinguish relationship semantics | Use specific verb types |
| Storing all data as node properties | Misses relationship-level data | Move connection attributes to edge properties |
| `[:USES]` + `[:USED_BY]` both existing | Dual maintenance, sync errors | One direction only; query with `-[:USES]-` |
| `(:Node {type: "actor"})` | Can't use label-based indexes | Use `:ThreatActor` label |
| No constraints on ID fields | Duplicate nodes accumulate | `REQUIRE x IS UNIQUE` constraint |
| Giant monolithic node labels | All data under one label = slow scans | Use specific labels + multi-label |
| Embedding arrays of IDs as properties | Breaks graph traversal | Create actual relationship edges |
| No indexes on high-cardinality filter fields | Full label scan on every query | Index all WHERE clause fields |

---

## Schema Documentation Pattern

Document your schema as a Cypher comment block at the top of each schema migration file:

```cypher
// === THREAT INTELLIGENCE GRAPH SCHEMA v2.0 ===
// 
// NODE LABELS:
//   :ThreatActor  {name*, origin, sophistication, aliases[], active_since}
//   :Malware      {name*, category, commercial, first_seen}
//   :CVE          {id*, cvss, name, patched, published_date}
//   :Software     {name*, vendor, version, end_of_life}
//   :Incident     {id*, name, date, severity, type}
//   :Organization {name*, country*, sector}
//
// RELATIONSHIP TYPES:
//   :USES          (ThreatActor→Malware)   {confidence, first_observed, campaign}
//   :EXPLOITS      (Malware→CVE)           {verified, first_seen_in_wild}
//   :AFFECTS       (CVE→Software)          {versions_affected}
//   :ATTRIBUTED_TO (ThreatActor→Incident)  {confidence, source}
//   :TARGETED      (Incident→Organization) {method, success}
//   :INVOLVED      (Incident→Malware)      {}
//
// CONSTRAINTS:
//   ThreatActor.name IS UNIQUE
//   CVE.id IS UNIQUE
//   Incident.id IS UNIQUE
//   (Organization.name, Organization.country) IS UNIQUE
//
// * = required / constrained property
```

---

## Exercise

1. The current graph has a flaw: two different `:USES` relationships could theoretically exist between the same ThreatActor and Malware (in different campaigns). Redesign this using a `:Campaign` intermediate node.
2. Add an `:Organization` domain: create 5 organizations, link them to incidents they were targeted in, and link them to the software they run (`:RUNS` relationship).
3. Write a query that finds organizations running software with unpatched CVEs exploited by currently active threat actors — this is a real-world vulnerability prioritisation report.
4. Identify one property in your current schema that should be moved to a relationship and one relationship that should be reified as an intermediate node.

**You know you got it right when**: your schema documentation in step 4 reads clearly enough that a new analyst could understand the domain model without seeing the code.

---

## Next

→ [[06_KNOWLEDGE_GRAPHS]] — Move from operational graphs to semantic knowledge graphs: ontologies, entity typing, Wikidata patterns, and why Google's Knowledge Graph changed search forever
