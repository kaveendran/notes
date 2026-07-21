# Lab 11 — Community Detection: Louvain, Label Propagation, WCC

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[10_CENTRALITY_ALGORITHMS]] | Next: [[12_GRAPH_RAG]]

---

## What You'll Build

An automatic cluster discovery system on the threat graph: find natural groupings of threat actors, malware, and CVEs — exposing "threat clusters" that human analysts may not have manually identified.

---

## What Is Community Detection?

Community detection finds groups of nodes that are **more densely connected to each other than to the rest of the graph**.

In the threat graph:
- A "threat cluster" = actors that use the same tools, exploit the same CVEs, target the same software
- If APT29 and APT41 both use Cobalt Strike and both exploit Log4Shell, they belong to the same cluster regardless of their national origin

Real-world use cases:
- **Fraud**: rings of accounts transacting together
- **Social networks**: finding communities (friend groups, political bubbles)
- **Biology**: protein interaction modules
- **Supply chains**: supplier clusters with shared dependencies
- **Recommender systems**: user taste clusters

---

## Modularity: The Quality Metric

Community detection algorithms optimise **modularity** Q:

```
Q = Σ (edges within community / total edges) - (expected edges if random)
```

Q ranges from -0.5 to 1.0. Higher = stronger community structure.
- Q > 0.3: reasonable community structure
- Q > 0.7: strong community structure

---

## Algorithm 1: Weakly Connected Components (WCC)

The simplest algorithm: which nodes can reach each other via any path (ignoring direction)?

```cypher
// Run WCC via GDS
CALL gds.wcc.stream('threat-graph')
YIELD nodeId, componentId
WITH gds.util.asNode(nodeId) AS node, componentId
RETURN componentId,
       count(node) AS component_size,
       collect(node.name)[..5] AS sample_nodes
ORDER BY component_size DESC
```

```python
import networkx as nx

G_undirected = G.to_undirected()
components = list(nx.connected_components(G_undirected))
print(f"Number of connected components: {len(components)}")
for i, comp in enumerate(sorted(components, key=len, reverse=True)):
    print(f"Component {i+1} ({len(comp)} nodes): {list(comp)[:5]}")
```

**Use case**: finding isolated subgraphs — nodes with NO connection to the main graph are data quality issues (orphan nodes).

---

## Algorithm 2: Label Propagation

Fast, scalable. Each node starts with its own label. Iteratively: each node adopts the most common label among its neighbors.

```python
communities = nx.algorithms.community.label_propagation_communities(G_undirected)
community_list = list(communities)

print(f"\n=== LABEL PROPAGATION: {len(community_list)} communities ===")
for i, community in enumerate(sorted(community_list, key=len, reverse=True)):
    print(f"\nCommunity {i+1} ({len(community)} members):")
    for node in community:
        print(f"  - {node} [{G.nodes[node].get('type', 'Unknown')}]")
```

**Pros**: very fast O(n), good for large graphs  
**Cons**: non-deterministic (random tie-breaking), may produce different results each run

```cypher
// GDS Label Propagation
CALL gds.labelPropagation.stream('threat-graph', {maxIterations: 10})
YIELD nodeId, communityId
WITH gds.util.asNode(nodeId) AS node, communityId
RETURN communityId,
       count(node) AS size,
       collect(node.name) AS members,
       [l IN collect(labels(node)[0]) | l] AS types
ORDER BY size DESC
```

---

## Algorithm 3: Louvain (Highest Quality)

Multi-resolution hierarchical algorithm. Optimises modularity greedily.

**Phase 1**: assign each node to a separate community. For each node, move it to the neighbour's community if modularity improves.  
**Phase 2**: collapse each community into a single super-node. Repeat Phase 1.

Produces a hierarchical community structure — you can zoom in/out.

```python
# pip install python-louvain
import community as community_louvain  # python-louvain package

# Convert to undirected weighted graph
G_weighted = G_undirected.copy()
partition = community_louvain.best_partition(G_weighted, resolution=1.0)

# Compute modularity
modularity = community_louvain.modularity(partition, G_weighted)
print(f"\nLouvain Modularity: {modularity:.4f}")

# Group by community
from collections import defaultdict
communities = defaultdict(list)
for node, community_id in partition.items():
    communities[community_id].append(node)

print(f"\n=== LOUVAIN: {len(communities)} communities ===")
for comm_id, members in sorted(communities.items(), key=lambda x: len(x[1]), reverse=True):
    print(f"\nCommunity {comm_id} ({len(members)} members):")
    for m in members:
        print(f"  - {m} [{G.nodes[m].get('type', 'Unknown')}]")
```

**GDS Cypher**:
```cypher
// Louvain
CALL gds.louvain.stream('threat-graph', {
  maxLevels: 10,
  maxIterations: 10,
  tolerance: 0.0001
})
YIELD nodeId, communityId, intermediateCommunityIds
WITH gds.util.asNode(nodeId) AS node, communityId, intermediateCommunityIds
RETURN communityId,
       count(node) AS size,
       collect(node.name) AS members
ORDER BY size DESC

// Write back to nodes
CALL gds.louvain.write('threat-graph', {
  writeProperty: 'louvainCommunity'
})
YIELD communityCount, modularity, modularities
RETURN communityCount, modularity
```

---

## Algorithm 4: Triangle Count + Clustering Coefficient

Not community detection per se, but reveals tightly-knit subgroups.

**Triangle**: three mutually connected nodes. High triangle count → tight cluster.

**Local clustering coefficient**: what fraction of a node's neighbors are also connected to each other?

```cypher
// Triangle count per node
CALL gds.triangleCount.stream('threat-graph')
YIELD nodeId, triangleCount
WITH gds.util.asNode(nodeId) AS node, triangleCount
WHERE triangleCount > 0
RETURN node.name, labels(node)[0] AS type, triangleCount
ORDER BY triangleCount DESC

// Local clustering coefficient
CALL gds.localClusteringCoefficient.stream('threat-graph')
YIELD nodeId, localClusteringCoefficient
WITH gds.util.asNode(nodeId) AS node, localClusteringCoefficient
WHERE localClusteringCoefficient > 0
RETURN node.name, labels(node)[0] AS type, round(localClusteringCoefficient, 3) AS coeff
ORDER BY coeff DESC
```

---

## Interpreting Threat Clusters

After running Louvain on the threat graph, you might find:

**Cluster A — Eastern European Financial Threat Group**:
- Nodes: FIN7, Carbanak, CVE-2023-23397, Microsoft Outlook
- Interpretation: financially motivated actors using Outlook-specific exploits targeting financial sector

**Cluster B — Nation-State Destructive Campaign**:
- Nodes: APT29, Sandworm, Cobalt Strike, Mimikatz, CVE-2017-0144, Windows SMBv1
- Interpretation: Russian state actors sharing a common toolchain, targeting Windows infrastructure

**Cluster C — Asia-Pacific Espionage**:
- Nodes: APT41, Cobalt Strike, CVE-2021-44228, Apache Log4j
- Interpretation: Chinese actors heavily invested in Log4Shell exploitation for espionage

```cypher
// After writing louvainCommunity to nodes, analyse each cluster
MATCH (n)
WHERE n.louvainCommunity IS NOT NULL
RETURN n.louvainCommunity AS community,
       count(n) AS size,
       collect(DISTINCT labels(n)[0]) AS entity_types,
       collect(DISTINCT n.name)[..8] AS sample_entities
ORDER BY size DESC
```

---

## Seed-Based Community Detection

When you already know some cluster members and want to find others:

```cypher
// Seed LPA: give APT29 and Sandworm the same seed community
// (requires APOC or custom implementation)

// Alternative: manual expansion from known seeds
MATCH (seed:ThreatActor)
WHERE seed.name IN ["APT29", "Sandworm"]

// Find all nodes within 2 hops of either seed
MATCH (seed)-[*1..2]-(neighbor)
RETURN DISTINCT neighbor.name, labels(neighbor)[0] AS type,
       count(DISTINCT seed) AS seeds_connected_to
ORDER BY seeds_connected_to DESC
// Nodes connected to both seeds = likely same cluster
```

---

## Practical: Full Community Analysis Pipeline

```python
import networkx as nx
import community as community_louvain
import pandas as pd

def full_community_analysis(G):
    """Run full community detection pipeline."""
    G_un = G.to_undirected()
    
    # 1. WCC - connectivity
    components = list(nx.connected_components(G_un))
    print(f"Connected components: {len(components)}")
    
    # 2. Louvain communities
    partition = community_louvain.best_partition(G_un, resolution=1.0)
    modularity = community_louvain.modularity(partition, G_un)
    print(f"Louvain modularity: {modularity:.4f}")
    
    # 3. Annotate nodes with community
    for node, comm in partition.items():
        G.nodes[node]['community'] = comm
    
    # 4. Characterise each community
    communities = defaultdict(list)
    for node, comm in partition.items():
        communities[comm].append(node)
    
    report = []
    for comm_id, members in communities.items():
        type_counts = defaultdict(int)
        for m in members:
            ntype = G.nodes[m].get('type', 'Unknown')
            type_counts[ntype] += 1
        
        # Community name heuristic: dominant type + most connected node
        subgraph = G_un.subgraph(members)
        if len(subgraph.nodes()) > 0:
            hub = max(subgraph.degree(), key=lambda x: x[1])[0]
        else:
            hub = members[0]
        
        report.append({
            'community_id': comm_id,
            'size': len(members),
            'hub_node': hub,
            'types': dict(type_counts),
            'members': members
        })
    
    return sorted(report, key=lambda x: x['size'], reverse=True)

report = full_community_analysis(G)
for comm in report:
    print(f"\n--- Community {comm['community_id']}: Hub={comm['hub_node']} ({comm['size']} nodes) ---")
    print(f"  Types: {comm['types']}")
    print(f"  Members: {comm['members']}")
```

---

## Exercise

1. Run Louvain with different `resolution` parameters (0.5, 1.0, 2.0) — how does the number of communities change? What does this mean?
2. Add 10 more threat actors, malware, and CVEs (use MITRE ATT&CK as source). Re-run community detection — do your cluster interpretations still hold?
3. Write a Cypher query that, given a community ID, returns the "inter-community bridge" — the relationship that connects this community to another. This identifies the most fragile boundary.
4. Implement a custom "actor similarity" graph: create edges between pairs of threat actors based on how many tools they share. Run Louvain on this pure-actor graph. Compare clusters to the original threat graph clusters.

**You know you got it right when**: the actor similarity graph clusters (exercise 4) align with real-world intelligence groupings (e.g., Russian actors cluster together, Chinese actors cluster together) without explicitly providing origin as input.

---

## Next

→ [[12_GRAPH_RAG]] — Grounding LLMs with knowledge graphs: how to build a system where Claude answers threat intelligence questions by traversing the graph, not just pattern-matching on text
