# Lab 09 — Traversal Algorithms: BFS, DFS, Dijkstra, A*

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[08_OWL_AND_REASONING]] | Next: [[10_CENTRALITY_ALGORITHMS]]

---

## What You'll Build

An attack path analyser: given a threat actor and a target system, find the shortest attack path, all possible paths, and the minimum-cost path weighted by CVE severity. Run the same analysis in Python (NetworkX), Cypher, and the Neo4j GDS plugin.

---

## Why Traversal Algorithms Matter

Every graph query IS a traversal. When you write `MATCH (a)-[:USES*1..3]->(t)`, Neo4j internally runs a traversal algorithm. Understanding the algorithms means:
- Knowing why a query is slow (DFS on a dense graph is catastrophic)
- Choosing the right algorithm for the problem
- Understanding query plan output from `EXPLAIN` / `PROFILE`

---

## Breadth-First Search (BFS)

**Strategy**: visit all nodes at distance 1, then distance 2, then distance 3...

**Guarantees**: finds the SHORTEST path (fewest hops) in an unweighted graph.

**Complexity**: O(V + E)

```python
from collections import deque

def bfs(graph, start, target=None):
    """
    BFS: shortest path by hop count.
    graph: dict of {node: [neighbors]}
    """
    visited = {start: None}   # node → predecessor
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        
        if node == target:
            # Reconstruct path
            path = []
            while node is not None:
                path.append(node)
                node = visited[node]
            return path[::-1]
        
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited[neighbor] = node
                queue.append(neighbor)
    
    return None  # not reachable

# Build the threat graph as adjacency dict
threat_graph = {
    "APT29": ["Cobalt Strike", "Mimikatz"],
    "Cobalt Strike": ["CVE-2021-40444", "CVE-2021-44228"],
    "Mimikatz": [],
    "CVE-2021-40444": ["Microsoft Office"],
    "CVE-2021-44228": ["Apache Log4j"],
    "Apache Log4j": [],
    "Microsoft Office": [],
}

path = bfs(threat_graph, "APT29", "Apache Log4j")
print(f"Shortest path: {' → '.join(path)}")
# → APT29 → Cobalt Strike → CVE-2021-44228 → Apache Log4j
```

**When to use BFS**:
- Finding the shortest hop-count path
- Level-order traversal (all 1-hop neighbors, then 2-hop...)
- Finding if a target is reachable
- `shortestPath()` in Cypher uses BFS

---

## Depth-First Search (DFS)

**Strategy**: follow one path as deep as possible before backtracking.

**Guarantees**: finds A path, not necessarily the shortest. Finds ALL paths if you don't stop early.

**Complexity**: O(V + E)

```python
def dfs_all_paths(graph, start, target, path=None, visited=None):
    """Find ALL paths from start to target (no cycles)."""
    if path is None:
        path = [start]
    if visited is None:
        visited = {start}
    
    if start == target:
        yield list(path)
        return
    
    for neighbor in graph.get(start, []):
        if neighbor not in visited:
            visited.add(neighbor)
            path.append(neighbor)
            yield from dfs_all_paths(graph, neighbor, target, path, visited)
            path.pop()
            visited.remove(neighbor)

all_paths = list(dfs_all_paths(threat_graph, "APT29", "Microsoft Office"))
print(f"All attack paths to Microsoft Office:")
for p in all_paths:
    print(f"  {' → '.join(p)}")
```

**When to use DFS**:
- Finding ALL paths (exhaustive enumeration)
- Cycle detection
- Topological sorting (DAG ordering)
- Connected component analysis

---

## Dijkstra's Algorithm (Weighted Shortest Path)

**Strategy**: greedy — always expand the lowest-cost node next.

**Guarantees**: shortest path in a weighted graph with non-negative edge weights.

**Complexity**: O((V + E) log V) with a priority queue.

```python
import heapq

def dijkstra(weighted_graph, start, target):
    """
    weighted_graph: dict of {node: [(cost, neighbor), ...]}
    Returns (total_cost, path)
    """
    # Priority queue: (cumulative_cost, current_node, path)
    heap = [(0, start, [start])]
    visited = set()
    
    while heap:
        cost, node, path = heapq.heappop(heap)
        
        if node in visited:
            continue
        visited.add(node)
        
        if node == target:
            return cost, path
        
        for edge_cost, neighbor in weighted_graph.get(node, []):
            if neighbor not in visited:
                heapq.heappush(heap, (cost + edge_cost, neighbor, path + [neighbor]))
    
    return float('inf'), []

# Weighted graph: edge weight = 10 - CVSS (lower CVSS = easier to exploit from attacker's perspective)
# Higher CVSS = higher risk = lower "cost" for attacker to traverse
weighted_threat = {
    "APT29": [(0.05, "Cobalt Strike"), (0.10, "Mimikatz")],  # confidence-based cost
    "Cobalt Strike": [(10 - 8.8, "CVE-2021-40444"), (10 - 10.0, "CVE-2021-44228")],
    "Mimikatz": [],
    "CVE-2021-40444": [(1, "Microsoft Office")],
    "CVE-2021-44228": [(1, "Apache Log4j")],
}

cost, path = dijkstra(weighted_threat, "APT29", "Apache Log4j")
print(f"Minimum cost attack path: {' → '.join(path)} (cost: {cost:.2f})")
```

**When to use Dijkstra**:
- Shortest weighted path (road networks, network routing)
- Priority-based attack path analysis
- Minimum cost traversal
- Neo4j GDS `gds.shortestPath.dijkstra`

---

## A* (A-Star) — Heuristic Shortest Path

**Strategy**: Dijkstra + a heuristic function that estimates remaining distance to target.

**Guarantees**: optimal if the heuristic is admissible (never overestimates).

**When it shines**: when you have domain knowledge that helps prune the search space. For example, in a geographic graph, use Euclidean distance as the heuristic.

```python
def a_star(graph, start, target, heuristic):
    """
    heuristic(node, target) → estimated remaining cost
    """
    heap = [(heuristic(start, target), 0, start, [start])]
    visited = {}
    
    while heap:
        f, g, node, path = heapq.heappop(heap)
        
        if node == target:
            return g, path
        
        if node in visited and visited[node] <= g:
            continue
        visited[node] = g
        
        for cost, neighbor in graph.get(node, []):
            new_g = g + cost
            new_f = new_g + heuristic(neighbor, target)
            heapq.heappush(heap, (new_f, new_g, neighbor, path + [neighbor]))
    
    return float('inf'), []

# Threat-domain heuristic: estimate based on number of known attack paths
def threat_heuristic(node, target):
    # Rough: if node is a ThreatActor, estimate 3 hops to any Software
    return 0  # 0 = same as Dijkstra (admissible, but not informative)
```

**A* is not commonly used in graph databases** — it's more relevant in spatial/navigation problems. GDS uses Dijkstra for most weighted path queries.

---

## Cypher: Traversal Algorithm Queries

```cypher
// BFS: shortest path (hop count)
MATCH (a:ThreatActor {name: "APT29"}), (s:Software {name: "Apache Log4j"})
MATCH path = shortestPath((a)-[*]-(s))
RETURN [n IN nodes(path) | n.name] AS path_names, length(path) AS hops

// All shortest paths
MATCH (a:ThreatActor {name: "APT29"}), (s:Software {name: "Microsoft Office"})
MATCH path = allShortestPaths((a)-[*]-(s))
RETURN [n IN nodes(path) | n.name] AS path_names, length(path) AS hops

// DFS variant: all paths up to 5 hops
MATCH (a:ThreatActor {name: "APT29"})
MATCH path = (a)-[*1..5]->(target:Software)
RETURN DISTINCT [n IN nodes(path) | n.name] AS path_names, length(path) AS hops
ORDER BY hops

// Weighted shortest path using GDS Dijkstra
// First project the graph
CALL gds.graph.project(
  'weighted-threat',
  ['ThreatActor', 'Malware', 'CVE', 'Software'],
  {
    USES: {
      orientation: 'NATURAL',
      properties: {confidence: {property: 'confidence', defaultValue: 0.5}}
    },
    EXPLOITS: {orientation: 'NATURAL'},
    AFFECTS: {orientation: 'NATURAL'}
  }
)

// Run Dijkstra (weighted by confidence)
MATCH (start:ThreatActor {name: "APT29"}), (end:Software {name: "Apache Log4j"})
CALL gds.shortestPath.dijkstra.stream('weighted-threat', {
  sourceNode: start,
  targetNode: end,
  relationshipWeightProperty: 'confidence'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs, path
RETURN
  [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS path_nodes,
  totalCost

// Yen's K Shortest Paths — top 3 attack paths
MATCH (start:ThreatActor {name: "APT29"}), (end:Software {name: "Apache Log4j"})
CALL gds.shortestPath.yens.stream('weighted-threat', {
  sourceNode: start,
  targetNode: end,
  k: 3,
  relationshipWeightProperty: 'confidence'
})
YIELD index, nodeIds, costs, totalCost
RETURN index,
       [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS path,
       totalCost
ORDER BY index
```

---

## Practical: Attack Path Analysis Report

```python
import networkx as nx
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def get_all_attack_paths(start_actor, target_software, max_hops=5):
    """Return all attack paths from actor to software, ranked by risk."""
    
    query = """
    MATCH path = (a:ThreatActor {name: $actor})-[*1..$hops]->(s:Software {name: $software})
    WHERE ALL(n IN nodes(path) WHERE NOT 'Organization' IN labels(n))
    RETURN [node IN nodes(path) | {name: node.name, type: labels(node)[0]}] AS path_nodes,
           [rel IN relationships(path) | type(rel)] AS rel_types,
           length(path) AS hops
    ORDER BY hops
    """
    
    with driver.session() as session:
        results = session.run(query, actor=start_actor, software=target_software, hops=max_hops)
        paths = []
        for record in results:
            paths.append({
                "path": [n["name"] for n in record["path_nodes"]],
                "types": [n["type"] for n in record["path_nodes"]],
                "relationships": record["rel_types"],
                "hops": record["hops"]
            })
        return paths

# Generate attack path report
paths = get_all_attack_paths("APT29", "Apache Log4j")
print(f"\n=== ATTACK PATH ANALYSIS: APT29 → Apache Log4j ===")
print(f"Total distinct paths found: {len(paths)}\n")

for i, p in enumerate(paths, 1):
    path_str = " → ".join(p["path"])
    print(f"Path {i} ({p['hops']} hops): {path_str}")
```

---

## Algorithm Selection Guide

| Problem | Algorithm | Cypher/GDS |
|---|---|---|
| Shortest path (hops) | BFS | `shortestPath()` |
| All shortest paths | BFS | `allShortestPaths()` |
| All paths (up to N hops) | DFS | `(a)-[*1..N]->(b)` |
| Shortest weighted path | Dijkstra | `gds.shortestPath.dijkstra` |
| Top-K shortest paths | Yen's | `gds.shortestPath.yens` |
| Reach all nodes | BFS/DFS | Connected components |
| Check reachability | BFS | `EXISTS { MATCH (a)-[*]->(b) }` |
| Detect cycles | DFS + back-edge | `apoc.algo.cycles` |
| Random walk (GNN prep) | Random walk | `gds.randomWalk` |

---

## Exercise

1. Implement Bellman-Ford in Python (handles negative edge weights, unlike Dijkstra) — when would negative weights appear in a knowledge graph?
2. Run `gds.shortestPath.yens` to find the top-3 attack paths from each Russian threat actor to Microsoft Office — rank them by total CVE risk score
3. Identify the "critical bottleneck node" — the single node whose removal would maximally increase the shortest attack path length from APT29 to any Microsoft software
4. Write a visualisation using `networkx` and `matplotlib` that draws the full attack path tree from APT29, colour-coding nodes by type (red=CVE, orange=Malware, green=Software)

**You know you got it right when**: exercise 3 gives you a specific CVE or malware node, and you can explain why patching or blocking that node gives the most security value per unit of effort.

---

## Next

→ [[10_CENTRALITY_ALGORITHMS]] — PageRank, Betweenness, Closeness, Degree, and Eigenvector centrality: quantifying node importance in a knowledge graph
