# Lab 04 — Advanced Cypher: Paths, Aggregations, Subqueries, APOC

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[03_NEO4J_AND_CYPHER]] | Next: [[05_SCHEMA_DESIGN]]

---

## What You'll Build

Advanced threat intelligence queries: blast radius analysis, common attack surface detection, temporal trend analysis, and path-finding across the entire threat graph. These are the queries you cannot write in SQL without heroic effort.

---

## Variable-Length Path Queries

The single most powerful feature of graph query languages. Express "find anything reachable within N hops" in one line.

```cypher
// Exactly 2 hops: actor → malware → CVE
MATCH path = (a:ThreatActor)-[:USES*2]->(c:CVE)
RETURN a.name, c.id

// 1 to 3 hops: anything between actor and software
MATCH path = (a:ThreatActor {name: "APT29"})-[*1..3]->(s:Software)
RETURN path

// Unbounded: full reachability from APT29 (CAREFUL on large graphs)
MATCH path = (a:ThreatActor {name: "APT29"})-[*]->(target)
RETURN target.name, length(path) AS hops
ORDER BY hops

// With relationship type constraints
MATCH path = (a:ThreatActor)-[:USES|EXPLOITS*1..3]->(target)
WHERE a.origin = "Russia"
RETURN a.name, target, length(path) AS hops, labels(target) AS target_type
```

### Path Functions

```cypher
MATCH path = (a:ThreatActor {name: "APT29"})-[:USES*2]->(c:CVE)
RETURN
  nodes(path) AS all_nodes,         // list of all nodes in path
  relationships(path) AS all_rels,  // list of all relationships in path
  length(path) AS hop_count,        // number of edges
  [n IN nodes(path) | n.name] AS node_names  // extract names from each node
```

---

## Shortest Path Queries

```cypher
// Shortest path between two specific nodes
MATCH (a:ThreatActor {name: "APT29"}), (s:Software {name: "Apache Log4j"})
MATCH path = shortestPath((a)-[*]-(s))
RETURN path, length(path) AS hops

// All shortest paths (when multiple exist)
MATCH (a:ThreatActor {name: "APT41"}), (s:Software {name: "Microsoft Office"})
MATCH path = allShortestPaths((a)-[*]-(s))
RETURN path

// Shortest path avoiding certain node types
// (APOC plugin required for advanced filtering)
MATCH (start:ThreatActor {name: "APT29"}), (end:Software {name: "Microsoft Outlook"})
CALL apoc.algo.dijkstra(start, end, "USES|EXPLOITS|AFFECTS", "cvss", 1.0) 
YIELD path, weight
RETURN path, weight
```

---

## WITH: Chaining Query Stages

`WITH` is Cypher's pipe operator — it passes results from one query stage to the next, allowing complex multi-step analysis.

```cypher
// Stage 1: Find actors with many malware tools
// Stage 2: From those actors, find what software is at risk
MATCH (a:ThreatActor)-[:USES]->(m:Malware)
WITH a, count(m) AS malware_count
WHERE malware_count >= 2            // filter on aggregated result

MATCH (a)-[:USES]->(m:Malware)-[:EXPLOITS]->(c:CVE)-[:AFFECTS]->(s:Software)
WITH a, malware_count, collect(DISTINCT s.name) AS at_risk_software
RETURN a.name, malware_count, at_risk_software
ORDER BY malware_count DESC
```

```cypher
// Find the "blast radius" of each malware tool
MATCH (m:Malware)-[:EXPLOITS]->(c:CVE)-[:AFFECTS]->(s:Software)
WITH m.name AS malware_name,
     count(DISTINCT c.id) AS cves_exploited,
     count(DISTINCT s.name) AS software_affected,
     avg(c.cvss) AS avg_severity
RETURN malware_name, cves_exploited, software_affected, avg_severity
ORDER BY software_affected DESC
```

---

## UNWIND: Expand Lists into Rows

`UNWIND` turns a list into individual rows — the opposite of `collect()`.

```cypher
// Create nodes from a list
WITH ["APT28", "APT32", "Turla"] AS new_actors
UNWIND new_actors AS actor_name
MERGE (:ThreatActor {name: actor_name, origin: "Unknown"})

// Process aliases — expand list property into individual search terms
MATCH (a:ThreatActor)
UNWIND a.aliases AS alias
RETURN a.name, alias
// Returns one row per alias per actor
```

---

## Subqueries with CALL {} IN TRANSACTIONS

For large dataset operations — run in batches, not all at once.

```cypher
// Update all CVEs in batches of 1000
MATCH (c:CVE)
CALL {
  WITH c
  SET c.risk_score = c.cvss * 10
} IN TRANSACTIONS OF 1000 ROWS
```

### Existential Subqueries

```cypher
// Actors that have at least one CRITICAL CVE in their attack path
MATCH (a:ThreatActor)
WHERE EXISTS {
  MATCH (a)-[:USES]->()-[:EXPLOITS]->(c:CVE)
  WHERE c.cvss >= 9.0
}
RETURN a.name

// Actors where ALL their malware is known/documented
MATCH (a:ThreatActor)
WHERE ALL(m IN [(a)-[:USES]->(m:Malware) | m] 
          WHERE m.category IS NOT NULL)
RETURN a.name
```

---

## Aggregation Functions

```cypher
MATCH (a:ThreatActor)-[r:USES]->(m:Malware)
RETURN
  a.origin,
  count(DISTINCT a) AS actor_count,
  count(DISTINCT m) AS unique_tools,
  collect(DISTINCT m.category) AS tool_categories,
  avg(r.confidence) AS avg_confidence,
  min(r.confidence) AS min_confidence,
  max(r.confidence) AS max_confidence,
  stdev(r.confidence) AS confidence_stdev

// Percentile
MATCH (c:CVE)
RETURN percentileCont(c.cvss, 0.9) AS p90_cvss  // 90th percentile CVSS score

// String aggregation
MATCH (a:ThreatActor {origin: "Russia"})
RETURN reduce(names = "", a IN collect(a.name) | names + a + ", ") AS actor_list
```

---

## CASE Expressions

```cypher
// Classify CVEs by severity band
MATCH (c:CVE)
RETURN c.id, c.cvss,
  CASE
    WHEN c.cvss >= 9.0 THEN "CRITICAL"
    WHEN c.cvss >= 7.0 THEN "HIGH"
    WHEN c.cvss >= 4.0 THEN "MEDIUM"
    ELSE "LOW"
  END AS severity_band

// Conditional property access
MATCH (a:ThreatActor)
RETURN a.name,
  CASE a.sophistication
    WHEN "high" THEN 3
    WHEN "medium" THEN 2
    WHEN "low" THEN 1
    ELSE 0
  END AS sophistication_score
```

---

## APOC Plugin Procedures

APOC (Awesome Procedures on Cypher) extends Neo4j with hundreds of utility procedures. Most essential ones:

```cypher
// Batch import from JSON
CALL apoc.load.json("file:///threat-actors.json") YIELD value
MERGE (:ThreatActor {name: value.name})
SET node += value.properties

// Run multiple queries atomically
CALL apoc.do.when(
  toInteger(datetime().hour) < 12,
  'RETURN "morning"',
  'RETURN "afternoon"',
  {}
) YIELD value
RETURN value

// Create virtual graph for visualization (no DB writes)
MATCH (a:ThreatActor)-[:USES]->(m:Malware)
WITH collect(a) + collect(m) AS nodes, collect({a: a, m: m}) AS rels
CALL apoc.graph.fromData(nodes, rels, "ThreatView", {}) YIELD graph
RETURN graph

// Export subgraph to JSON
CALL apoc.export.json.query(
  "MATCH (a:ThreatActor)-[:USES]->(m) RETURN a, m",
  "threat-export.json",
  {}
) YIELD done

// String utilities
RETURN apoc.text.camelCase("threat actor name")  // "ThreatActorName"
RETURN apoc.text.slug("Cobalt Strike 3.0")        // "cobalt-strike-3-0"

// Date utilities
RETURN apoc.date.format(timestamp(), 'ms', 'yyyy-MM-dd')
RETURN apoc.date.parse("2019-03-12", 'ms', 'yyyy-MM-dd')
```

---

## Graph Data Science (GDS) Plugin

GDS enables running graph algorithms directly in Cypher. Full algorithms covered in Labs 09–11. Here's the essential pattern:

```cypher
// Step 1: Project a subgraph into memory (the "graph catalog")
CALL gds.graph.project(
  'threat-graph',              // name for this projection
  ['ThreatActor', 'Malware', 'CVE', 'Software'],  // node labels
  {
    USES: { orientation: 'NATURAL' },
    EXPLOITS: { orientation: 'NATURAL' },
    AFFECTS: { orientation: 'NATURAL' }
  }
)

// Step 2: Run an algorithm on the projection
CALL gds.pageRank.stream('threat-graph')
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
RETURN node.name, labels(node), score
ORDER BY score DESC LIMIT 10

// Step 3: Clean up projection
CALL gds.graph.drop('threat-graph')
```

---

## Practical: Threat Analysis Queries

```cypher
// 1. BLAST RADIUS ANALYSIS: if CVE-2017-0144 is exploited, who can exploit it
//    and what actors are behind them?
MATCH (c:CVE {id: "CVE-2017-0144"})
MATCH (a:ThreatActor)-[:USES]->(m:Malware)-[:EXPLOITS]->(c)
RETURN c.id, c.cvss,
       collect(DISTINCT a.name) AS threat_actors,
       collect(DISTINCT m.name) AS attack_tools

// 2. COMMON ATTACK SURFACE: software reachable from BOTH APT29 and APT41
MATCH (apt29:ThreatActor {name: "APT29"})-[:USES*1..2]->(s:Software)
WITH collect(DISTINCT s) AS apt29_targets

MATCH (apt41:ThreatActor {name: "APT41"})-[:USES*1..2]->(s:Software)
WHERE s IN apt29_targets
RETURN s.name AS shared_target, s.vendor

// 3. PRIORITY PATCHING LIST: unpatched CVEs with highest actor coverage
MATCH (a:ThreatActor)-[:USES]->(m:Malware)-[:EXPLOITS]->(c:CVE {patched: false})
WITH c, count(DISTINCT a) AS actor_count, collect(DISTINCT a.name) AS actors
RETURN c.id, c.cvss, actor_count, actors
ORDER BY actor_count DESC, c.cvss DESC

// 4. TOOL OVERLAP between Russian and Chinese actors
MATCH (ru:ThreatActor {origin: "Russia"})-[:USES]->(m:Malware)<-[:USES]-(cn:ThreatActor {origin: "China"})
RETURN m.name AS shared_tool, ru.name AS russian_actor, cn.name AS chinese_actor

// 5. TEMPORAL ANALYSIS: malware adoption over time
MATCH (a:ThreatActor)-[r:USES]->(m:Malware)
WHERE r.first_observed IS NOT NULL
RETURN m.name, a.name, r.first_observed
ORDER BY r.first_observed
```

---

## Exercise

1. Write a query that finds all pairs of threat actors that share at least 2 malware tools (hint: match each actor to malware, then find intersections using `WITH`)
2. Build a "pivot table" in Cypher: rows are threat actor origins, columns are malware categories, values are count of uses
3. Find the most "central" CVE — the one that if patched would eliminate the most attack paths (hint: count how many unique actor→software paths pass through each CVE)
4. Use APOC to export the full graph as JSON, then write Python to read that JSON and reconstruct a NetworkX graph

**You know you got it right when**: query #3 gives you a ranked patch priority list that a real security team would act on.

---

## Next

→ [[05_SCHEMA_DESIGN]] — How to design a graph schema for production systems: node naming conventions, relationship granularity, property placement, and anti-patterns that kill performance
