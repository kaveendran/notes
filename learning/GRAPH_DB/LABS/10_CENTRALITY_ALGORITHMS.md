# Lab 10 — Centrality Algorithms: PageRank, Betweenness, Closeness, Degree

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[09_TRAVERSAL_ALGORITHMS]] | Next: [[11_COMMUNITY_DETECTION]]

---

## What You'll Build

A "critical asset" ranking system: run all four centrality algorithms on the threat intelligence graph, interpret what each one means operationally, and produce a unified risk score that a SOC team can act on.

---

## What Is Centrality?

Centrality measures how "important" a node is in a network. But "important" means different things depending on the algorithm:

| Algorithm | Measures | Real-World Meaning |
|---|---|---|
| **Degree** | How many direct connections | How exposed/active is this node? |
| **Betweenness** | How often on the shortest path between others | How much control/leverage does this node have? |
| **Closeness** | Average distance to all other nodes | How fast can this node reach the rest of the graph? |
| **PageRank** | Recursive: important nodes point to you | How credible/authoritative is this node? |
| **Eigenvector** | Connected to important nodes | Being connected to the right people matters more |

Each answers a different question. Run all of them to get a full picture.

---

## Degree Centrality

Simplest: count the connections.

```python
import networkx as nx

# Build the threat graph in networkx
G = nx.DiGraph()
edges = [
    ("APT29", "Cobalt Strike"), ("APT29", "Mimikatz"),
    ("APT41", "Cobalt Strike"), ("Lazarus", "WannaCry"),
    ("Sandworm", "NotPetya"), ("Sandworm", "Mimikatz"),
    ("Cobalt Strike", "CVE-2021-40444"), ("Cobalt Strike", "CVE-2021-44228"),
    ("WannaCry", "CVE-2017-0144"), ("NotPetya", "CVE-2017-0144"),
    ("CVE-2021-40444", "Microsoft Office"), ("CVE-2021-44228", "Apache Log4j"),
    ("CVE-2017-0144", "Windows SMBv1"),
]
G.add_edges_from(edges)

# In-degree centrality (normalized)
in_centrality = nx.in_degree_centrality(G)
out_centrality = nx.out_degree_centrality(G)

print("=== IN-DEGREE CENTRALITY (most targeted) ===")
for node, score in sorted(in_centrality.items(), key=lambda x: x[1], reverse=True)[:5]:
    print(f"  {node}: {score:.3f}")

print("\n=== OUT-DEGREE CENTRALITY (most active) ===")
for node, score in sorted(out_centrality.items(), key=lambda x: x[1], reverse=True)[:5]:
    print(f"  {node}: {score:.3f}")
```

**Operational Interpretation**:
- High IN-degree: this node is targeted by many things → high-priority asset to protect
- High OUT-degree: this node connects to many things → if compromised, has wide blast radius
- `Cobalt Strike` has high in-degree (used by many actors) + high out-degree (exploits many CVEs) → the single most dangerous tool in the graph

**Cypher**:
```cypher
// In-degree: most referenced CVEs
MATCH (c:CVE)
RETURN c.id, count{()-[:EXPLOITS]->(c)} AS in_degree
ORDER BY in_degree DESC LIMIT 10

// Out-degree: most connected malware
MATCH (m:Malware)
RETURN m.name, count{(m)-[:EXPLOITS]->()} AS out_degree
ORDER BY out_degree DESC
```

---

## Betweenness Centrality

How often does a node lie on the shortest path between all other pairs of nodes?

```
betweenness(v) = Σ (σ(s,t|v) / σ(s,t)) for all s≠v≠t
                  s,t

where σ(s,t) = total shortest paths from s to t
      σ(s,t|v) = those paths that pass through v
```

```python
# Betweenness centrality
betweenness = nx.betweenness_centrality(G, normalized=True)

print("=== BETWEENNESS CENTRALITY (chokepoints) ===")
for node, score in sorted(betweenness.items(), key=lambda x: x[1], reverse=True):
    print(f"  {node}: {score:.4f}")
```

**Operational Interpretation**:
- High betweenness = a "bridge" node — many paths flow through it
- In the threat graph: `Cobalt Strike` likely tops this — it connects actors to CVEs
- Blocking or monitoring this node has outsized impact on the overall threat network
- In supply chains: high-betweenness suppliers are your single points of failure

**GDS Cypher**:
```cypher
CALL gds.betweenness.stream('threat-graph')
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
RETURN node.name, labels(node)[0] AS type, score
ORDER BY score DESC
LIMIT 10
```

---

## Closeness Centrality

How quickly can a node reach all others?

```
closeness(v) = (n-1) / Σ d(v,u) for all u≠v
```

```python
# Closeness centrality (undirected version for reachability analysis)
G_undirected = G.to_undirected()
closeness = nx.closeness_centrality(G_undirected)

print("=== CLOSENESS CENTRALITY (most reachable) ===")
for node, score in sorted(closeness.items(), key=lambda x: x[1], reverse=True)[:5]:
    print(f"  {node}: {score:.4f}")
```

**Operational Interpretation**:
- High closeness = can reach everything quickly = high "spread potential"
- Threat actors with high closeness can pivot quickly to many targets
- Malware with high closeness reaches many CVEs efficiently
- In social networks: high-closeness individuals spread information fastest

**GDS Cypher**:
```cypher
CALL gds.closeness.stream('threat-graph')
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
RETURN node.name, labels(node)[0] AS type, score
ORDER BY score DESC
LIMIT 10
```

---

## PageRank

Google's original algorithm. A node is important if important nodes point to it. Iterative computation — runs until convergence.

```
PR(v) = (1-d)/N + d × Σ (PR(u) / L(u)) for all u pointing to v
                       u

where d = damping factor (usually 0.85)
      L(u) = out-degree of u
      N = total nodes
```

```python
# PageRank
pagerank = nx.pagerank(G, alpha=0.85, max_iter=100)

print("=== PAGERANK (authoritative nodes) ===")
for node, score in sorted(pagerank.items(), key=lambda x: x[1], reverse=True)[:5]:
    print(f"  {node}: {score:.5f}")
```

**Operational Interpretation in Threat Intelligence**:
- A CVE that many malware families exploit gets a high PageRank
- That CVE is "authoritative" — the threat community considers it valuable
- High PageRank CVEs are the ones adversaries most want to exploit
- In citation networks: high-PageRank papers are the most influential
- In fraud: high-PageRank accounts are the destinations of most money flows

**GDS Cypher**:
```cypher
// Run PageRank
CALL gds.pageRank.stream('threat-graph', {
  maxIterations: 20,
  dampingFactor: 0.85
})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
RETURN node.name, labels(node)[0] AS type, score
ORDER BY score DESC LIMIT 10
```

```cypher
// Write PageRank scores back to nodes
CALL gds.pageRank.write('threat-graph', {
  writeProperty: 'pagerank'
})
YIELD nodePropertiesWritten, ranIterations

// Now use pagerank in queries
MATCH (m:Malware)
RETURN m.name, m.pagerank
ORDER BY m.pagerank DESC
```

---

## Eigenvector Centrality

Like degree centrality, but being connected to high-centrality nodes matters more than being connected to low-centrality nodes.

```python
try:
    eigenvector = nx.eigenvector_centrality(G, max_iter=1000)
    print("=== EIGENVECTOR CENTRALITY (connected to important nodes) ===")
    for node, score in sorted(eigenvector.items(), key=lambda x: x[1], reverse=True)[:5]:
        print(f"  {node}: {score:.5f}")
except nx.PowerIterationFailedConvergence:
    # Fails on DAGs with no cycles — use numpy variant
    eigenvector = nx.eigenvector_centrality_numpy(G)
```

**Operational Interpretation**:
- Being used by APT29 (high-centrality actor) increases a malware's eigenvector centrality more than being used by an unknown script-kiddie group
- Good for identifying which tools/vulnerabilities the "elite" adversaries favour

---

## Unified Risk Score

Combine multiple centrality measures into a single operational priority:

```python
import pandas as pd

def compute_risk_scores(G):
    """Combine centrality metrics into a unified risk score."""
    
    # Compute all centralities
    in_deg = nx.in_degree_centrality(G)
    out_deg = nx.out_degree_centrality(G)
    between = nx.betweenness_centrality(G)
    G_un = G.to_undirected()
    close = nx.closeness_centrality(G_un)
    pr = nx.pagerank(G)
    
    # Build DataFrame
    rows = []
    for node in G.nodes():
        node_data = G.nodes[node]
        rows.append({
            "name": node,
            "type": node_data.get("type", "Unknown"),
            "in_degree": in_deg[node],
            "out_degree": out_deg[node],
            "betweenness": between[node],
            "closeness": close[node],
            "pagerank": pr[node],
        })
    
    df = pd.DataFrame(rows)
    
    # Normalize all scores to [0, 1]
    for col in ["in_degree", "out_degree", "betweenness", "closeness", "pagerank"]:
        df[f"{col}_norm"] = (df[col] - df[col].min()) / (df[col].max() - df[col].min() + 1e-9)
    
    # Weighted composite score
    # For security: betweenness and pagerank most important
    df["risk_score"] = (
        0.15 * df["in_degree_norm"] +
        0.15 * df["out_degree_norm"] +
        0.30 * df["betweenness_norm"] +  # chokepoint value
        0.10 * df["closeness_norm"] +
        0.30 * df["pagerank_norm"]        # adversary preference
    )
    
    return df.sort_values("risk_score", ascending=False)

# Add node type attributes to G
node_types = {
    "APT29": "ThreatActor", "APT41": "ThreatActor", "Lazarus": "ThreatActor",
    "Sandworm": "ThreatActor", "Cobalt Strike": "Malware", "Mimikatz": "Malware",
    "WannaCry": "Malware", "NotPetya": "Malware",
    "CVE-2021-40444": "CVE", "CVE-2021-44228": "CVE", "CVE-2017-0144": "CVE",
    "Microsoft Office": "Software", "Apache Log4j": "Software", "Windows SMBv1": "Software",
}
for node, ntype in node_types.items():
    if node in G.nodes():
        G.nodes[node]["type"] = ntype

risk_df = compute_risk_scores(G)
print("\n=== UNIFIED RISK PRIORITY RANKING ===")
print(risk_df[["name", "type", "risk_score", "betweenness", "pagerank"]].to_string())
```

---

## Cypher: Full GDS Centrality Pipeline

```cypher
// Project graph
CALL gds.graph.project('threat-graph',
  ['ThreatActor', 'Malware', 'CVE', 'Software'],
  ['USES', 'EXPLOITS', 'AFFECTS']
)

// Run all centralities and write back
CALL gds.degree.write('threat-graph', {writeProperty: 'degree'})
CALL gds.betweenness.write('threat-graph', {writeProperty: 'betweenness'})
CALL gds.pageRank.write('threat-graph', {writeProperty: 'pagerank', maxIterations: 20})
CALL gds.closeness.write('threat-graph', {writeProperty: 'closeness'})

// Unified risk query
MATCH (n) WHERE n.pagerank IS NOT NULL
RETURN n.name, labels(n)[0] AS type,
       round(n.pagerank * 100, 2) AS pagerank_score,
       round(n.betweenness * 100, 2) AS betweenness_score,
       round(n.degree, 0) AS degree,
       round((0.3*n.pagerank + 0.3*n.betweenness + 0.2*n.degree) * 100, 2) AS composite_risk
ORDER BY composite_risk DESC
LIMIT 15
```

---

## Exercise

1. Run all five centrality algorithms on the full threat graph — produce a report identifying the top node by each metric and explaining what it means operationally
2. Add CVE CVSS scores as weights to the PageRank calculation (use `relationshipWeightProperty`) — does the ranking change? Why?
3. Find the "weakest link": the node with lowest betweenness centrality that is still on at least one attack path — this is the easiest to ignore but safe to patch
4. Implement a custom centrality: "threat actor reach centrality" = number of distinct software products reachable from each actor. Compare this to PageRank — when do they disagree?

**You know you got it right when**: you can present the unified risk score table to a fictional CISO and answer "why is X ranked higher than Y?" with a specific, algorithm-grounded explanation.

---

## Next

→ [[11_COMMUNITY_DETECTION]] — Louvain, Label Propagation, and Weakly Connected Components: discovering clusters and groups in the threat intelligence graph
