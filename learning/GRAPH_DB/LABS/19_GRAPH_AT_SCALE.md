# Lab 19 — Graph at Scale: Sharding, Replication, Performance

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[18_CYBER_SECURITY_GRAPH]] | Next: [[20_GRAPHRAG_ARCHITECTURE]]

---

## What You'll Build

A performance-tuned graph database deployment strategy for production: understanding Neo4j cluster modes, index tuning, query optimisation, caching patterns, and when to reach for alternative databases like Amazon Neptune or TigerGraph.

---

## The Scale Wall in Graph Databases

Graph databases have a different performance profile than relational databases:

**Where graphs BEAT relational at scale**:
- Multi-hop traversals (constant time per hop regardless of dataset size)
- Pattern matching on relationships
- Real-time shortest path on large networks

**Where graphs STRUGGLE at scale**:
- Full-graph analytics (PageRank on 1B nodes = hours)
- Writes at high throughput (relationship index updates are expensive)
- Cross-partition queries (when graph is sharded)
- Aggregations on the entire graph

Understanding these limits prevents architecture mistakes.

---

## Neo4j Deployment Modes

### Standalone (Single Instance)
- Development, small production (<100GB graph, <1000 queries/sec)
- No HA, no replication

### Primary-Secondary Cluster (Read Scaling)
```
                    ┌── Secondary (read)
Client → Primary ──┤── Secondary (read)
  writes           └── Secondary (read)
```
- Primary handles all writes
- Secondaries handle reads (eventual consistency lag: typically <1 second)
- Automatic failover to Secondary if Primary dies

```yaml
# docker-compose.yml for a 3-node cluster
version: '3'
services:
  neo4j-primary:
    image: neo4j:5.15-enterprise
    environment:
      - NEO4J_AUTH=neo4j/password123
      - NEO4J_dbms_mode=CORE
      - NEO4J_ACCEPT_LICENSE_AGREEMENT=yes
      - NEO4J_causal__clustering_initial__discovery__members=neo4j-primary:5000,neo4j-secondary-1:5000,neo4j-secondary-2:5000
    ports:
      - "7474:7474"
      - "7687:7687"

  neo4j-secondary-1:
    image: neo4j:5.15-enterprise
    environment:
      - NEO4J_dbms_mode=READ_REPLICA
      - NEO4J_causal__clustering_upstream__selection__strategy=connect-to-random-core-server
      - NEO4J_ACCEPT_LICENSE_AGREEMENT=yes
```

### Neo4j Fabric (Federated Queries Across Shards)
Fabric allows querying MULTIPLE Neo4j databases as if they were one — including geographically distributed shards.

```cypher
-- Query fabric: queries span databases db1, db2, db3
USE fabric
CALL {
  USE fabric.threat-actors-emea
  MATCH (a:ThreatActor) RETURN a
  UNION ALL
  USE fabric.threat-actors-apac
  MATCH (a:ThreatActor) RETURN a
  UNION ALL
  USE fabric.threat-actors-amer
  MATCH (a:ThreatActor) RETURN a
}
RETURN a.name, a.origin
```

**Sharding strategy for the threat graph**:
```
Shard by geography (actor origin):
  db-emea: Russian, European, Middle Eastern actors + their malware/CVEs
  db-apac: Chinese, DPRK, SE Asian actors + their malware/CVEs
  db-amer: US, Latin American actors + their malware/CVEs

Problem: cross-shard queries (APT29 ↔ Chinese infrastructure sharing) → expensive
Solution: denormalize shared entities into each shard + eventual sync
```

---

## Query Optimisation

### Step 1: Always read the query plan

```cypher
PROFILE
MATCH (a:ThreatActor {name: "APT29"})-[:USES*1..3]->(target)
RETURN target.name, labels(target)
```

**Bad plan indicators**:
- `NodeByLabelScan`: full scan of all nodes with that label → missing index
- `AllNodesScan`: scanning every node in the database → query is not specific enough
- `CartesianProduct`: two disconnected MATCH clauses → will multiply results
- Large `DB Hits` number: many disk reads → cache is cold or query is wrong

**Good plan indicators**:
- `NodeUniqueIndexSeek`: index lookup, O(1)
- `NodeIndexSeek`: range index scan
- `RelationshipIndexScan`: relationship type + property index

### Step 2: Index everything you filter on

```cypher
// Before running any benchmarks, ensure these indexes exist:
CREATE INDEX threat_actor_name IF NOT EXISTS FOR (a:ThreatActor) ON (a.name);
CREATE INDEX threat_actor_origin IF NOT EXISTS FOR (a:ThreatActor) ON (a.origin);
CREATE INDEX cve_id IF NOT EXISTS FOR (c:CVE) ON (c.id);
CREATE INDEX cve_cvss IF NOT EXISTS FOR (c:CVE) ON (c.cvss);
CREATE INDEX malware_name IF NOT EXISTS FOR (m:Malware) ON (m.name);
CREATE INDEX malware_category IF NOT EXISTS FOR (m:Malware) ON (m.category);

// Composite index (when you always filter on both)
CREATE INDEX actor_origin_soph IF NOT EXISTS FOR (a:ThreatActor) ON (a.origin, a.sophistication);

// Relationship property index (Neo4j 5+)
CREATE INDEX uses_confidence IF NOT EXISTS FOR ()-[r:USES]-() ON (r.confidence);

// Full-text for search
CREATE FULLTEXT INDEX entity_fts IF NOT EXISTS
FOR (n:ThreatActor|Malware|CVE|Software)
ON EACH [n.name, n.id];
```

### Step 3: Rewrite expensive patterns

```cypher
// SLOW: unbounded variable-length path on a large graph
MATCH (a:ThreatActor {name: "APT29"})-[*]->(t)
RETURN t

// FAST: add relationship type constraints and depth limits
MATCH (a:ThreatActor {name: "APT29"})-[:USES|EXPLOITS|AFFECTS*1..4]->(t)
RETURN DISTINCT t

// SLOW: Cartesian product (two unconnected MATCH clauses)
MATCH (a:ThreatActor), (m:Malware)
WHERE a.origin = "Russia" AND m.category = "C2 Framework"
RETURN a, m
// This returns every Russian actor × every C2 malware = massive result

// FAST: add the relationship
MATCH (a:ThreatActor {origin: "Russia"})-[:USES]->(m:Malware {category: "C2 Framework"})
RETURN a.name, m.name

// SLOW: COUNT with full match
MATCH (a:ThreatActor)-[:USES]->(m:Malware)
WHERE a.name = "APT29"
RETURN count(m)

// FAST: count{} subquery (Neo4j 5.x)
MATCH (a:ThreatActor {name: "APT29"})
RETURN count { (a)-[:USES]->(m:Malware) } AS tool_count
```

---

## Caching Strategies

### Application-Level Cache (Redis)

```python
import redis
import json
from neo4j import GraphDatabase
from functools import wraps

cache = redis.Redis(host='localhost', port=6379, db=0)
driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def graph_cache(ttl_seconds=300):
    """Cache decorator for graph queries."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            cache_key = f"graph:{func.__name__}:{str(args)}:{str(kwargs)}"
            cached = cache.get(cache_key)
            if cached:
                return json.loads(cached)
            result = func(*args, **kwargs)
            cache.setex(cache_key, ttl_seconds, json.dumps(result, default=str))
            return result
        return wrapper
    return decorator

@graph_cache(ttl_seconds=60)  # cache for 1 minute
def get_actor_tools(actor_name: str) -> list:
    with driver.session() as session:
        result = session.run("""
            MATCH (a:ThreatActor {name: $name})-[:USES]->(m:Malware)
            RETURN m.name AS tool, m.category AS category
        """, name=actor_name)
        return [r.data() for r in result]
```

### Neo4j Query Cache (Built-in)

Neo4j caches compiled query plans automatically. Ensure queries use parameters (not string interpolation) to maximise cache hits:

```python
# BAD: unique query string per execution → no cache hit
session.run(f"MATCH (a:ThreatActor {{name: '{actor_name}'}}) RETURN a")

# GOOD: parameterized → same compiled plan for every actor name
session.run("MATCH (a:ThreatActor {name: $name}) RETURN a", name=actor_name)
```

---

## Graph Database Alternatives at Scale

### Amazon Neptune (Managed, AWS-native)

```python
from gremlin_python.driver import client, serializer

# Neptune uses Gremlin (property graph) or SPARQL (RDF)
gremlin_client = client.Client(
    'wss://your-neptune-endpoint:8182/gremlin',
    'g',
    message_serializer=serializer.GraphSONSerializersV2d0()
)

# Equivalent of: MATCH (a:ThreatActor)-[:USES]->(m:Malware) RETURN a, m
result = gremlin_client.submit(
    "g.V().hasLabel('ThreatActor').out('USES').hasLabel('Malware').path()"
).all().result()
```

**When to choose Neptune over Neo4j**:
- Already deep in AWS ecosystem
- Need both property graph AND RDF in one system
- >100GB graph, need managed scaling
- Serverless option needed (Neptune Serverless)

### TigerGraph (Analytics at Scale)

```python
import pyTigerGraph as tg

conn = tg.TigerGraphConnection(
    host="http://localhost",
    graphname="ThreatIntel"
)

# TigerGraph uses GSQL — similar to Cypher but with explicit vertex/edge types
gsql_schema = """
CREATE VERTEX ThreatActor (PRIMARY_ID name STRING, origin STRING, sophistication STRING)
CREATE VERTEX Malware (PRIMARY_ID name STRING, category STRING)
CREATE DIRECTED EDGE USES (FROM ThreatActor, TO Malware, confidence FLOAT)
CREATE GRAPH ThreatIntel (ThreatActor, Malware, USES)
"""
```

**When to choose TigerGraph over Neo4j**:
- Billions of edges (TigerGraph handles 10B+ natively)
- Real-time graph analytics as primary use case
- Need built-in GSQL stored procedures for complex algorithms
- Distributed by design (no Fabric needed)

### Memgraph (Real-time, In-Memory)

```python
from gqlalchemy import Memgraph

mg = Memgraph()

# Same Cypher syntax as Neo4j — drop-in for many use cases
mg.execute("""
    CREATE (a:ThreatActor {name: "APT29"})-[:USES]->(m:Malware {name: "Cobalt Strike"})
""")
```

**When to choose Memgraph over Neo4j**:
- Sub-millisecond query latency required
- Streaming ingestion (Kafka integration built-in)
- <100GB graph (everything fits in RAM)
- Real-time fraud, recommendations, network monitoring

---

## Performance Benchmarking

```python
import time
from statistics import mean, stdev

def benchmark_query(query: str, params: dict, iterations: int = 100) -> dict:
    """Benchmark a Cypher query."""
    times = []
    
    with driver.session() as session:
        # Warm up
        for _ in range(5):
            session.run(query, **params)
        
        # Measure
        for _ in range(iterations):
            start = time.perf_counter()
            result = session.run(query, **params)
            list(result)  # consume result
            elapsed = (time.perf_counter() - start) * 1000  # ms
            times.append(elapsed)
    
    return {
        "query": query[:80] + "...",
        "iterations": iterations,
        "mean_ms": round(mean(times), 2),
        "stdev_ms": round(stdev(times), 2),
        "p95_ms": round(sorted(times)[int(0.95 * iterations)], 2),
        "p99_ms": round(sorted(times)[int(0.99 * iterations)], 2),
    }

# Benchmark common queries
benchmarks = [
    ("Actor lookup by name",
     "MATCH (a:ThreatActor {name: $name}) RETURN a",
     {"name": "APT29"}),
    
    ("2-hop traversal",
     "MATCH (a:ThreatActor {name: $name})-[:USES]->(m:Malware)-[:EXPLOITS]->(c:CVE) RETURN c.id, c.cvss",
     {"name": "APT29"}),
    
    ("Shortest path",
     "MATCH (a:ThreatActor {name: 'APT29'}), (s:Software {name: 'Apache Log4j'}) "
     "MATCH p = shortestPath((a)-[*]-(s)) RETURN length(p)",
     {}),
]

for name, query, params in benchmarks:
    result = benchmark_query(query, params)
    print(f"\n{name}:")
    print(f"  Mean: {result['mean_ms']}ms | P95: {result['p95_ms']}ms | P99: {result['p99_ms']}ms")
```

---

## Production Checklist

```
BEFORE LAUNCH:
  ☐ All high-cardinality filter fields have indexes
  ☐ All foreign-key-equivalent properties have UNIQUE constraints
  ☐ Variable-length paths have depth limits [*1..N]
  ☐ All application queries are parameterized (not string-formatted)
  ☐ PROFILE run on every query > 10ms
  ☐ Memory config: dbms.memory.heap.max_size = 70% of available RAM
  ☐ Page cache: dbms.memory.pagecache.size = remaining 30% (for storing graph on heap)
  ☐ Connection pool sized correctly: pool.max_connection_pool_size = 50

MONITORING:
  ☐ Slow query log enabled: db.logs.query.threshold = 1000ms
  ☐ Transaction timeout: db.transaction.timeout = 30s
  ☐ Metrics exported to Prometheus/Grafana
  ☐ Disk space alerts (Neo4j store grows by 20-40% after DETACH DELETE due to free list)

BACKUP:
  ☐ Online backup configured: neo4j-admin database backup
  ☐ Point-in-time recovery via transaction logs
  ☐ Backup tested with restore drill
```

---

## Exercise

1. Run the benchmark script on your threat graph with and without indexes — measure the performance difference for the 2-hop traversal query. How much faster with indexes?
2. Load a larger dataset: use the GDELT event dataset (~500k rows) or the Panama Papers dataset into Neo4j. Identify the query that hits the scale wall first.
3. Implement the Redis cache decorator on the GraphRAG agent from Lab 12. Measure the response time improvement for repeated identical questions.
4. Design a sharding strategy for the threat intelligence graph at 100M node scale: how would you partition the data across 3 shards? Write the Fabric query that spans all three.

**You know you got it right when**: you can explain WHY a specific query is slow using the PROFILE output (identify the operator and its DB hits), implement a fix (index or query rewrite), and show the benchmark improvement.

---

## Next

→ [[20_GRAPHRAG_ARCHITECTURE]] — Production GraphRAG: the complete architecture integrating Neo4j, vector embeddings, and Claude for enterprise knowledge graph question answering
