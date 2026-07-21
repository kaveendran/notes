# Lab 16 — Recommendation Engine: Collaborative Filtering on Graphs

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[15_FRAUD_DETECTION]] | Next: [[17_SUPPLY_CHAIN_KG]]

---

## What You'll Build

A content + collaborative filtering recommendation engine for a software tool marketplace — users, tools, ratings, skills, and categories — all in a graph. Recommendations that improve as the graph grows, with no retraining required.

---

## Why Graph Beats Matrix Factorization for Recommendations

Traditional collaborative filtering builds a sparse user×item matrix and factorizes it (SVD, ALS). Problems:
- Cold start: new users and items have no history → no recommendations
- Cannot incorporate side information naturally (user skills, item categories, social connections)
- The deeper "why did they like it?" is invisible

Graph approach:
- New user → find structurally similar users by shared attributes → immediate recommendations
- Side information = just more nodes and edges
- Explanation is built-in: "Users like you who use Docker and Python also use..."

---

## Graph Schema

```cypher
// Entities
// (:User {id, name, role, company_size, experience_level})
// (:Tool {id, name, category, pricing_model, maturity})
// (:Category {name})
// (:Skill {name})
// (:Tag {name})
//
// Relationships
// (:User)-[:USES {rating: 1-5, since: date, frequency: daily|weekly|monthly}]->(:Tool)
// (:User)-[:HAS_SKILL]->(:Skill)
// (:Tool)-[:IN_CATEGORY]->(:Category)
// (:Tool)-[:TAGGED_WITH]->(:Tag)
// (:Tool)-[:INTEGRATES_WITH]->(:Tool)
// (:User)-[:FOLLOWS]->(:User)
// (:User)-[:WORKS_AT]->(:Company)
```

---

## Load Dataset

```cypher
// Users
WITH [
  {id: "U1", name: "Alice", role: "DevOps", experience: "senior"},
  {id: "U2", name: "Bob", role: "Data Engineer", experience: "mid"},
  {id: "U3", name: "Carol", role: "Backend Dev", experience: "senior"},
  {id: "U4", name: "Dave", role: "DevOps", experience: "junior"},
  {id: "U5", name: "Eve", role: "Data Scientist", experience: "senior"},
  {id: "U6", name: "Frank", role: "Backend Dev", experience: "mid"}
] AS users
UNWIND users AS u
MERGE (:User {id: u.id, name: u.name, role: u.role, experience: u.experience})

// Tools
WITH [
  {id: "T1", name: "Docker", category: "Containerization", pricing: "freemium"},
  {id: "T2", name: "Kubernetes", category: "Orchestration", pricing: "open-source"},
  {id: "T3", name: "Terraform", category: "IaC", pricing: "freemium"},
  {id: "T4", name: "dbt", category: "Data Transform", pricing: "freemium"},
  {id: "T5", name: "Airflow", category: "Orchestration", pricing: "open-source"},
  {id: "T6", name: "Spark", category: "Data Processing", pricing: "open-source"},
  {id: "T7", name: "Grafana", category: "Monitoring", pricing: "open-source"},
  {id: "T8", name: "ArgoCD", category: "GitOps", pricing: "open-source"},
  {id: "T9", name: "Snowflake", category: "Data Warehouse", pricing: "pay-per-use"},
  {id: "T10", name: "FastAPI", category: "Web Framework", pricing: "open-source"}
] AS tools
UNWIND tools AS t
MERGE (tool:Tool {id: t.id, name: t.name, pricing: t.pricing})
MERGE (cat:Category {name: t.category})
MERGE (tool)-[:IN_CATEGORY]->(cat)

// Usage ratings
WITH [
  ("U1", "T1", 5), ("U1", "T2", 4), ("U1", "T3", 5), ("U1", "T7", 3),
  ("U2", "T4", 5), ("U2", "T5", 4), ("U2", "T6", 4), ("U2", "T9", 5),
  ("U3", "T1", 4), ("U3", "T10", 5), ("U3", "T7", 4),
  ("U4", "T1", 3), ("U4", "T2", 2),
  ("U5", "T5", 5), ("U5", "T6", 5), ("U5", "T9", 4), ("U5", "T4", 3),
  ("U6", "T1", 4), ("U6", "T10", 4), ("U6", "T2", 3)
] AS ratings
UNWIND ratings AS [uid, tid, rating]
MATCH (u:User {id: uid}), (t:Tool {id: tid})
MERGE (u)-[:USES {rating: rating}]->(t)
```

---

## Recommendation Algorithm 1: Collaborative Filtering (User-Based)

"Find users similar to you, recommend what they use that you don't."

```cypher
// Find similar users: share at least 2 tools with high ratings
MATCH (target:User {id: "U4"})-[:USES {rating: rating1}]->(tool:Tool)<-[:USES {rating: rating2}]-(similar:User)
WHERE similar.id <> "U4"
WITH similar, target,
     count(DISTINCT tool) AS common_tools,
     avg(abs(rating1 - rating2)) AS rating_diff
WHERE common_tools >= 1
WITH similar, common_tools, rating_diff,
     // Jaccard similarity on tool overlap
     toFloat(common_tools) / (
       count{(target)-[:USES]->()} + count{(similar)-[:USES]->()} - common_tools
     ) AS jaccard_sim

// Get recommendations: tools the similar user uses but target doesn't
MATCH (similar)-[r:USES]->(recommended:Tool)
WHERE NOT (target)-[:USES]->(recommended)
RETURN recommended.name AS tool,
       recommended.id AS tool_id,
       similar.name AS recommended_by,
       r.rating AS their_rating,
       jaccard_sim,
       jaccard_sim * r.rating AS recommendation_score
ORDER BY recommendation_score DESC
LIMIT 10
```

---

## Recommendation Algorithm 2: Item-Based Collaborative Filtering

"Tools that are used together by similar people are likely to complement each other."

```cypher
// Tool co-usage matrix: how often are two tools used by the same user?
MATCH (u:User)-[:USES]->(t1:Tool), (u)-[:USES]->(t2:Tool)
WHERE id(t1) < id(t2)
WITH t1, t2, count(DISTINCT u) AS co_users
WHERE co_users >= 2

// For a target user, find tools similar to ones they already use
MATCH (target:User {id: "U4"})-[:USES]->(current_tool:Tool)
MATCH (current_tool) WHERE t1 = current_tool OR t2 = current_tool
WITH CASE WHEN t1 = current_tool THEN t2 ELSE t1 END AS recommended_tool,
     current_tool, co_users

WHERE NOT (target:User {id: "U4"})-[:USES]->(recommended_tool)
RETURN recommended_tool.name AS tool,
       current_tool.name AS because_you_use,
       co_users AS used_together_by,
       "ITEM_BASED" AS method
ORDER BY co_users DESC
```

---

## Recommendation Algorithm 3: Content-Based (Role + Skill Matching)

"Recommend tools popular among users with the same role and experience level."

```cypher
// Profile-based: tools used by same-role, same-experience users
MATCH (target:User {id: "U4"})
MATCH (similar:User {role: target.role})
WHERE similar.id <> target.id

MATCH (similar)-[r:USES]->(tool:Tool)
WHERE NOT (target)-[:USES]->(tool)
WITH tool, count(similar) AS popularity_in_role, avg(r.rating) AS avg_rating

RETURN tool.name,
       popularity_in_role AS peers_using,
       round(avg_rating, 2) AS avg_peer_rating,
       popularity_in_role * avg_rating AS content_score
ORDER BY content_score DESC
LIMIT 5
```

---

## Recommendation Algorithm 4: Graph Walk (Random Walk / Node2Vec)

Learn vector embeddings for users and tools, then find nearest neighbors.

```cypher
// Project bipartite graph: users and tools
CALL gds.graph.project(
  'user-tool-graph',
  ['User', 'Tool'],
  {USES: {orientation: 'UNDIRECTED', properties: {rating: {property: 'rating'}}}}
)

// Node2Vec: learn embeddings that capture structural similarity
CALL gds.node2vec.write('user-tool-graph', {
  writeProperty: 'embedding',
  embeddingDimension: 64,
  walkLength: 10,
  walksPerNode: 5,
  returnFactor: 1.0,
  inOutFactor: 1.0
})
YIELD nodeCount, nodePropertiesWritten
```

```python
from neo4j import GraphDatabase
import numpy as np

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

def embedding_recommendations(user_id: str, top_k: int = 5) -> list:
    """Find tools most similar to user embedding."""
    
    with driver.session() as session:
        # Get user embedding
        result = session.run("""
            MATCH (u:User {id: $uid}) RETURN u.embedding AS emb
        """, uid=user_id)
        user_emb = np.array(result.single()["emb"])
        
        # Get all tool embeddings
        result = session.run("""
            MATCH (t:Tool) WHERE t.embedding IS NOT NULL
            RETURN t.id AS id, t.name AS name, t.embedding AS emb
        """)
        tools = [(r["id"], r["name"], np.array(r["emb"])) for r in result]
        
        # Get tools user already uses
        result = session.run("""
            MATCH (u:User {id: $uid})-[:USES]->(t:Tool) RETURN collect(t.id) AS used
        """, uid=user_id)
        already_used = set(result.single()["used"])
        
        # Rank tools by embedding similarity
        scores = []
        for tool_id, tool_name, tool_emb in tools:
            if tool_id not in already_used:
                sim = cosine_similarity(user_emb, tool_emb)
                scores.append((tool_name, sim))
        
        return sorted(scores, key=lambda x: x[1], reverse=True)[:top_k]

# Get recommendations
recs = embedding_recommendations("U4")
print("Node2Vec recommendations for Dave (U4):")
for tool, score in recs:
    print(f"  {tool}: {score:.4f}")
```

---

## Hybrid Recommendations: Combining All Signals

```cypher
// Hybrid recommendation: combine all signals with weights
MATCH (target:User {id: "U4"})

// Signal 1: Collaborative (user similarity)
OPTIONAL MATCH (target)-[:USES]->(shared:Tool)<-[:USES]-(similar:User)
WHERE similar.id <> target.id
OPTIONAL MATCH (similar)-[r1:USES]->(cf_tool:Tool)
WHERE NOT (target)-[:USES]->(cf_tool)
WITH target, cf_tool, count(DISTINCT similar) AS cf_score

// Signal 2: Content-based (role match)
OPTIONAL MATCH (role_peer:User {role: target.role})-[r2:USES]->(role_tool:Tool)
WHERE role_peer.id <> target.id AND NOT (target)-[:USES]->(role_tool)
WITH target, cf_tool, cf_score, role_tool, count(DISTINCT role_peer) AS content_score

// Merge signals
WITH target,
     collect(DISTINCT {tool: cf_tool.name, score: cf_score * 2.0, source: "CF"}) +
     collect(DISTINCT {tool: role_tool.name, score: content_score * 1.5, source: "Content"}) AS all_signals

UNWIND all_signals AS signal
WITH signal.tool AS tool_name, sum(signal.score) AS hybrid_score
WHERE tool_name IS NOT NULL
RETURN tool_name, hybrid_score
ORDER BY hybrid_score DESC
LIMIT 10
```

---

## The Explanation Problem (Why This Recommendation?)

Unlike black-box ML recommendations, graph recommendations are inherently explainable:

```cypher
// Explain WHY Docker is recommended to Dave (U4)
MATCH (target:User {id: "U4"})
MATCH (target)-[:USES]->(shared:Tool)<-[:USES]-(similar:User)
      -[:USES]->(recommended:Tool {name: "Docker"})
WHERE NOT (target)-[:USES]->(recommended)
RETURN "Because you both use " + shared.name + ", " + similar.name + 
       " (who has a similar role) also uses Docker" AS explanation,
       similar.role AS similar_role,
       shared.name AS shared_tool
```

Output: "Because you both use Kubernetes, Alice (DevOps, senior) also uses Docker."

This explainability is a major graph recommendation advantage — critical for enterprise software and healthcare where "why" matters legally and ethically.

---

## Exercise

1. Add 50 more users and 30 more tools (use realistic DevOps/data stack tools). Run all 4 recommendation algorithms — evaluate their coverage (% of users with recommendations) and diversity (are recommendations varied?)
2. Implement "serendipity scoring": downrank recommendations of very popular tools (everyone already knows Docker) and uprank niche tools that are unexpectedly relevant
3. Build the "tools frequently bought together" query (like Amazon): pairs of tools with the highest co-purchase rate among users with >$100k ARR companies
4. Add a `:COMPETES_WITH` edge between competing tools (e.g., Airflow ↔ Prefect). Modify the recommendation engine to never recommend a tool that competes with something the user already highly rates

**You know you got it right when**: the recommendation for Dave (U4, Junior DevOps) returns Terraform and Grafana — tools he doesn't use yet but that all senior DevOps users in the graph use — not just Kubernetes again.

---

## Next

→ [[17_SUPPLY_CHAIN_KG]] — Knowledge graph for supply chain resilience: supplier dependency mapping, single-source identification, risk propagation, and disruption simulation
