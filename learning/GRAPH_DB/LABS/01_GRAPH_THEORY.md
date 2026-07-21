# Lab 01 — Graph Theory: Nodes, Edges, Paths, and What Makes a Graph

Parent: [[00_CURRICULUM_INDEX]]
Next: [[02_GRAPH_DATA_MODELS]]

---

## What You'll Build

A Python graph using `networkx` that models a small threat intelligence network:
- Threat actors connected to malware families they use
- Malware families connected to CVEs they exploit
- CVEs connected to affected software
You'll run basic queries on it to understand graph primitives before touching any database.

---

## Why Start With Theory

Graph databases are powerful because they reflect how information is actually structured in the real world — as networks of relationships, not flat tables. But "graph database" is an implementation. A **graph** is a mathematical object. Understanding the math means you can:
- Choose the right traversal strategy (BFS vs DFS vs weighted)
- Recognise when a problem IS a graph problem
- Reason about computational complexity before writing a query
- Read academic papers and vendor documentation without confusion

---

## The Formal Definition

A graph `G = (V, E)` where:
- `V` = a set of **vertices** (nodes) — the things
- `E` = a set of **edges** — the connections between things

That's it. Everything else is a specialisation of this.

---

## Graph Taxonomy

### 1. By Direction

**Undirected Graph**: edges have no direction. "Alice knows Bob" = "Bob knows Alice."
```
Alice ——— Bob ——— Carol
```

**Directed Graph (Digraph)**: edges have direction. "`APT29` uses `Cobalt Strike`" is not the same as "`Cobalt Strike` uses `APT29`."
```
APT29 ——→ Cobalt Strike ——→ CVE-2021-40444
```
Most graph databases use directed graphs. **Cypher always stores directed edges** but can query them ignoring direction.

### 2. By Weight

**Unweighted**: edges exist or they don't.

**Weighted**: each edge carries a numeric value — distance, cost, confidence score, frequency.
```
APT29 ——[confidence: 0.95]——→ Cobalt Strike
APT29 ——[confidence: 0.40]——→ Mimikatz
```
Critical for shortest-path and minimum-spanning-tree algorithms.

### 3. By Multiplicity

**Simple Graph**: at most one edge between any pair of nodes.

**Multigraph**: multiple edges between the same pair, each with a different type.
```
Company A ——[SUPPLIER_OF]——→ Company B
Company A ——[INVESTOR_IN]——→ Company B
Company A ——[COMPETES_WITH]——→ Company B
```
Property graph databases (Neo4j) support this natively. It's critical for knowledge graphs.

### 4. By Cycles

**Acyclic Graph (DAG - Directed Acyclic Graph)**: no path leads back to where you started. Used for: task dependencies, version trees, taxonomies.

**Cyclic Graph**: a path exists that returns to the start node. Used for: social networks, supply chains (where A depends on B depends on C depends on A), fraud rings.

---

## Key Graph Properties

### Degree
The number of edges connected to a node.
- **In-degree**: edges pointing INTO the node
- **Out-degree**: edges pointing OUT of the node

High in-degree → many things reference this node → important/authoritative (PageRank intuition)
High out-degree → this node references many things → broad reach / potential single point of failure

### Path
A sequence of nodes connected by edges. `[Alice → Bob → Carol → Dave]`

**Shortest Path**: the path with the fewest hops (unweighted) or lowest total weight (weighted).

**Simple Path**: no node visited twice. Critical for fraud ring detection.

### Connectivity

**Connected Graph**: every node can reach every other node (undirected sense).

**Strongly Connected Component (SCC)**: in a directed graph, a maximal set of nodes where every node can reach every other node. SCCs reveal circular dependencies, feedback loops, and fraud rings.

**Bridge**: an edge whose removal disconnects the graph. In supply chains, bridges are single-source dependencies — catastrophic risk.

### Diameter
The longest shortest path between any two nodes. Small diameter = "small world" property. Most real-world graphs (social, internet) have surprisingly small diameter.

---

## Special Graph Types You'll Encounter

| Type | Definition | Real-World Example |
|------|-----------|-------------------|
| **Tree** | Connected, acyclic undirected graph | File system, org chart |
| **DAG** | Directed, acyclic | Software dependencies, CI pipelines |
| **Bipartite** | Nodes split into 2 groups; edges only cross groups | Users ↔ Products (recommendations) |
| **Knowledge Graph** | Labeled, directed multigraph + schema | Wikidata, Google Knowledge Graph |
| **Hypergraph** | Edges can connect >2 nodes | Multi-party contracts, group memberships |
| **Planar Graph** | Can be drawn with no crossing edges | Map coloring, circuit layout |

---

## Complexity: Why It Matters

| Operation | Relational (SQL JOIN) | Graph (Adjacency List) |
|---|---|---|
| Find 1-hop neighbors | O(n) table scan or O(log n) indexed | O(k) where k = degree |
| Find 2-hop neighbors | O(n²) or 2 index lookups | O(k²) — still just traversal |
| Find k-hop neighbors | O(nᵏ) — exponential join cost | O(kᵏ) — same but k stays small in practice |
| Shortest path | Not native, recursive CTE required | Dijkstra: O((V+E) log V) |
| Community detection | Not expressible | Louvain: O(n log n) |

**The insight**: graph databases use **index-free adjacency** — each node physically stores pointers to its neighbors. There is no central index to scan. Traversal is pointer chasing, not table scanning.

---

## Practical: Python Graph with NetworkX

```python
# pip install networkx matplotlib

import networkx as nx
import matplotlib.pyplot as plt

# Build a directed threat intelligence graph
G = nx.DiGraph()

# Add threat actors
G.add_node("APT29", type="ThreatActor", origin="Russia", sophistication="high")
G.add_node("APT41", type="ThreatActor", origin="China", sophistication="high")
G.add_node("Lazarus", type="ThreatActor", origin="DPRK", sophistication="high")

# Add malware families
G.add_node("Cobalt Strike", type="Malware", category="C2 Framework")
G.add_node("Mimikatz", type="Malware", category="Credential Theft")
G.add_node("WannaCry", type="Malware", category="Ransomworm")

# Add CVEs
G.add_node("CVE-2017-0144", type="CVE", cvss=9.3, name="EternalBlue")
G.add_node("CVE-2021-40444", type="CVE", cvss=8.8, name="MSHTML RCE")

# Add software
G.add_node("Windows SMB v1", type="Software", vendor="Microsoft")
G.add_node("Microsoft Office", type="Software", vendor="Microsoft")

# Add relationships
G.add_edge("APT29", "Cobalt Strike", rel="USES", confidence=0.95)
G.add_edge("APT29", "Mimikatz", rel="USES", confidence=0.90)
G.add_edge("APT41", "Cobalt Strike", rel="USES", confidence=0.85)
G.add_edge("Lazarus", "WannaCry", rel="AUTHORED", confidence=0.99)
G.add_edge("WannaCry", "CVE-2017-0144", rel="EXPLOITS")
G.add_edge("Cobalt Strike", "CVE-2021-40444", rel="EXPLOITS")
G.add_edge("CVE-2017-0144", "Windows SMB v1", rel="AFFECTS")
G.add_edge("CVE-2021-40444", "Microsoft Office", rel="AFFECTS")

# --- Basic Graph Queries ---

# 1. What malware does APT29 use?
apt29_malware = list(G.successors("APT29"))
print(f"APT29 uses: {apt29_malware}")
# → ['Cobalt Strike', 'Mimikatz']

# 2. What CVEs does Cobalt Strike exploit?
cobalt_cves = [n for n in G.successors("Cobalt Strike") if G.nodes[n]["type"] == "CVE"]
print(f"Cobalt Strike exploits: {cobalt_cves}")

# 3. 2-hop: what software is at risk from APT29?
at_risk_software = set()
for malware in G.successors("APT29"):
    for cve in G.successors(malware):
        if G.nodes[cve]["type"] == "CVE":
            for software in G.successors(cve):
                at_risk_software.add(software)
print(f"Software at risk from APT29: {at_risk_software}")

# 4. Shortest path from APT29 to Windows SMB v1
path = nx.shortest_path(G, "APT29", "Windows SMB v1")
print(f"Attack path: {' → '.join(path)}")
# → APT29 → Cobalt Strike is wrong path; APT29 → Mimikatz... 
# Let's check: APT29 → does not directly exploit via Mimikatz to EternalBlue
# Lazarus → WannaCry → CVE-2017-0144 → Windows SMB v1
path2 = nx.shortest_path(G, "Lazarus", "Windows SMB v1")
print(f"Lazarus attack path: {' → '.join(path2)}")

# 5. Which nodes are most "reachable" — in-degree centrality
in_centrality = nx.in_degree_centrality(G)
sorted_nodes = sorted(in_centrality.items(), key=lambda x: x[1], reverse=True)
print("\nMost targeted nodes (by in-degree):")
for node, score in sorted_nodes[:5]:
    print(f"  {node}: {score:.2f}")

# 6. Are there any cycles? (would indicate a circular dependency)
print(f"\nHas cycles: {not nx.is_directed_acyclic_graph(G)}")
cycles = list(nx.simple_cycles(G))
print(f"Cycles found: {cycles}")
```

---

## Graph Representations in Memory

Before databases, graphs live in memory. Three representations:

### Adjacency Matrix
An `n×n` matrix where `M[i][j] = 1` if edge exists from `i` to `j`. 
- Fast: O(1) edge lookup
- Wasteful: O(n²) space even for sparse graphs (most real graphs are sparse)
- Used by: dense small graphs, GNN computations

### Adjacency List
Each node stores a list of its neighbors.
- Space: O(V + E) — proportional to actual data
- Traversal: O(degree) per hop
- Used by: **all graph databases** (index-free adjacency IS an adjacency list on disk)

### Edge List
Just a list of (source, target, properties) tuples.
- Simple to store, import
- Slow to query (must scan entire list)
- Used by: data exchange formats (CSV import, GraphML)

---

## The Graph Thinking Shift

The hardest part of learning graph databases is not syntax — it's **changing how you model data**.

Relational thinking:
> "I have users. I have products. I have purchases. Each purchase links a user to a product."

Graph thinking:
> "A `User` **BOUGHT** a `Product` on a specific date. That purchase relationship is itself a fact with properties. A `User` who bought the same product as another User becomes connected through that shared purchase."

The relationship is the data. The path is the answer.

---

## Exercise

Using the NetworkX graph above:

1. Add a new threat actor `Sandworm` that uses `WannaCry` and also has its own malware `NotPetya` which exploits `CVE-2017-0144`
2. Find the shortest path from `Sandworm` to `Windows SMB v1` — how many hops?
3. Find all threat actors that can reach `Microsoft Office` within 3 hops
4. Calculate which node has the highest **betweenness centrality** (most paths flow through it) — this is your most critical node to monitor

**You know you got it right when**: you can describe WHY betweenness centrality reveals the most critical node and what that means operationally for a security team.

---

## Next

→ [[02_GRAPH_DATA_MODELS]] — Three formal graph data models and when to use each: Property Graph, RDF Triple Store, and Hypergraph
