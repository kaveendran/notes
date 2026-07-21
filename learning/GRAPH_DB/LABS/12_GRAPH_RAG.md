# Lab 12 — GraphRAG: Grounding LLMs with Knowledge Graphs

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[11_COMMUNITY_DETECTION]] | Next: [[13_GRAPH_NEURAL_NETWORKS]]

---

## What You'll Build

A threat intelligence analyst assistant that answers questions like:
- "What software is at risk from Russian threat actors right now?"
- "If I can only patch one CVE this week, which one eliminates the most attack paths?"
- "Explain the connection between APT29 and the Apache Log4j vulnerability"

The LLM generates the Cypher query, executes it against Neo4j, and reasons over the structured results — not raw text.

---

## Why GraphRAG? The Gap Pure Vector RAG Can't Fill

| Question | Pure Vector RAG | GraphRAG |
|---|---|---|
| "Who wrote this document?" | Find similar docs → maybe | Query author node → always |
| "How are A and B connected?" | Semantic similarity, imprecise | Graph traversal, exact |
| "What are 3-hop relationships?" | Cannot do multi-hop reasoning | Native graph query |
| "Which entity is most central?" | Cannot compute PageRank on text | Run GDS centrality |
| "List all paths between A and B" | Cannot enumerate paths | `allShortestPaths()` |
| "Summarise a 50-node cluster" | → over-tokens-needed | Query cluster → LLM summarise |

**The pattern**: use the knowledge graph for structured reasoning, use the LLM for language understanding and explanation.

---

## Architecture Overview

```
User Query (natural language)
         ↓
[LLM: Classify intent → generate Cypher query]
         ↓
[Neo4j: Execute query → return structured data]
         ↓
[LLM: Synthesize structured data → natural language answer]
         ↓
Final Answer (with citations from the graph)
```

---

## Implementation

```python
pip install anthropic neo4j

import anthropic
from neo4j import GraphDatabase
import json

client = anthropic.Anthropic()
driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

# --- Schema description for the LLM ---
GRAPH_SCHEMA = """
You have access to a threat intelligence knowledge graph with this schema:

NODE LABELS AND PROPERTIES:
- ThreatActor: {name, origin, sophistication, aliases[]}
- Malware: {name, category, commercial}
- CVE: {id, cvss, name, patched}
- Software: {name, vendor, end_of_life}
- Incident: {id, name, date, severity}
- Technique: {id, name}
- Tactic: {id, name}
- Organization: {name, sector, country}

RELATIONSHIP TYPES:
- (ThreatActor)-[:USES {confidence, first_observed}]->(Malware)
- (Malware)-[:EXPLOITS]->(CVE)
- (CVE)-[:AFFECTS]->(Software)
- (ThreatActor)-[:ATTRIBUTED_TO]->(Incident)
- (ThreatActor)-[:EMPLOYS]->(Technique)
- (Technique)-[:BELONGS_TO]->(Tactic)
- (Incident)-[:TARGETED]->(Organization)

QUERY GUIDELINES:
- Use MATCH for queries; avoid OPTIONAL MATCH unless explicitly needed for null handling
- Always use LIMIT for safety: LIMIT 25
- Use collect() for grouping related items
- For path queries, use shortestPath() or [*1..3] syntax
- Return human-readable names (n.name, c.id) not internal IDs
"""

# --- Tool: Execute Cypher ---
def execute_cypher(query: str) -> str:
    """Execute a Cypher query and return JSON results."""
    try:
        with driver.session() as session:
            results = session.run(query)
            records = [record.data() for record in results]
            if not records:
                return '{"result": "No data found for this query."}'
            return json.dumps(records, indent=2, default=str)
    except Exception as e:
        return json.dumps({"error": str(e), "query": query})

# --- Tool: Get graph statistics ---
def get_graph_stats() -> str:
    """Return high-level statistics about the knowledge graph."""
    queries = {
        "actors": "MATCH (a:ThreatActor) RETURN count(a) AS count",
        "malware": "MATCH (m:Malware) RETURN count(m) AS count",
        "cves": "MATCH (c:CVE) RETURN count(c) AS count",
        "software": "MATCH (s:Software) RETURN count(s) AS count",
        "incidents": "MATCH (i:Incident) RETURN count(i) AS count",
    }
    stats = {}
    with driver.session() as session:
        for label, q in queries.items():
            result = session.run(q)
            stats[label] = result.single()["count"]
    return json.dumps(stats)

# --- Tool: Validate Cypher ---
def validate_cypher(query: str) -> str:
    """Validate a Cypher query syntax without executing it."""
    with driver.session() as session:
        result = session.run(f"EXPLAIN {query}")
        return '{"valid": true}'

# Define tools for Claude
tools = [
    {
        "name": "execute_cypher",
        "description": "Execute a Cypher query against the threat intelligence knowledge graph and return the results as JSON. Use this to answer factual questions about the graph.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The Cypher query to execute. Must be valid Neo4j Cypher."
                }
            },
            "required": ["query"]
        }
    },
    {
        "name": "get_graph_stats",
        "description": "Get high-level statistics about the knowledge graph (node counts by type).",
        "input_schema": {
            "type": "object",
            "properties": {},
            "required": []
        }
    }
]

# --- GraphRAG Agent ---
def graph_rag_agent(user_question: str) -> str:
    """Answer a threat intelligence question using the knowledge graph."""
    
    system_prompt = f"""You are a threat intelligence analyst with access to a structured knowledge graph.

{GRAPH_SCHEMA}

When answering questions:
1. First understand what graph query would answer the question
2. Generate and execute a precise Cypher query using the execute_cypher tool
3. Interpret the results and provide a clear, actionable answer
4. If the initial query doesn't return enough data, run a follow-up query
5. Always cite specific data from the graph (actor names, CVE IDs, etc.)

Never make up data. If the graph doesn't have information, say so clearly."""
    
    messages = [{"role": "user", "content": user_question}]
    
    # Agentic loop
    while True:
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            system=system_prompt,
            tools=tools,
            messages=messages,
        )
        
        messages.append({"role": "assistant", "content": response.content})
        
        if response.stop_reason == "end_turn":
            # Extract final text answer
            for block in response.content:
                if hasattr(block, 'text'):
                    return block.text
            return "Unable to generate answer."
        
        if response.stop_reason == "tool_use":
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    print(f"\n[Tool: {block.name}]")
                    if block.name == "execute_cypher":
                        print(f"Query: {block.input['query']}")
                        result = execute_cypher(block.input["query"])
                    elif block.name == "get_graph_stats":
                        result = get_graph_stats()
                    else:
                        result = '{"error": "Unknown tool"}'
                    
                    print(f"Result preview: {result[:200]}...")
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })
            
            messages.append({"role": "user", "content": tool_results})

# --- Run example queries ---
questions = [
    "What software is at risk from Russian-origin threat actors? List the software and which actors threaten it.",
    "If I can only patch one CVE this week, which one eliminates the most attack paths?",
    "Explain the connection between APT29 and Apache Log4j — what is the attack chain?",
    "Which malware tools are used by more than one threat actor, and why does that matter?",
]

for q in questions:
    print(f"\n{'='*60}")
    print(f"QUESTION: {q}")
    print('='*60)
    answer = graph_rag_agent(q)
    print(f"\nANSWER:\n{answer}")
```

---

## Advanced: Entity Extraction → Graph Enrichment

GraphRAG can also work in reverse: extract entities from text and add them to the graph.

```python
def extract_and_store(text: str) -> str:
    """Extract threat intel entities from text and store in the graph."""
    
    extraction_prompt = f"""Extract all threat intelligence entities from the following text.
Return a JSON object with:
{{
  "actors": [{{"name": "...", "origin": "...", "aliases": []}}],
  "malware": [{{"name": "...", "category": "..."}}],
  "cves": [{{"id": "CVE-XXXX-XXXX", "cvss": 0.0}}],
  "software": [{{"name": "...", "vendor": "..."}}],
  "relationships": [
    {{"type": "USES", "from": "actor name", "to": "malware name"}},
    {{"type": "EXPLOITS", "from": "malware name", "to": "CVE-ID"}}
  ]
}}

Text: {text}"""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2000,
        messages=[{"role": "user", "content": extraction_prompt}]
    )
    
    try:
        data = json.loads(response.content[0].text)
        
        # Store extracted entities in Neo4j
        cypher_queries = []
        
        for actor in data.get("actors", []):
            cypher_queries.append(
                f"MERGE (a:ThreatActor {{name: '{actor['name']}'}}) "
                f"SET a.origin = '{actor.get('origin', 'Unknown')}'"
            )
        
        for rel in data.get("relationships", []):
            if rel["type"] == "USES":
                cypher_queries.append(
                    f"MATCH (a:ThreatActor {{name: '{rel['from']}'}}), "
                    f"(m:Malware {{name: '{rel['to']}'}}) "
                    f"MERGE (a)-[:USES]->(m)"
                )
        
        with driver.session() as session:
            for q in cypher_queries:
                session.run(q)
        
        return f"Extracted and stored: {len(data.get('actors', []))} actors, {len(data.get('relationships', []))} relationships"
    
    except Exception as e:
        return f"Extraction failed: {e}"

# Example: extract from a threat report snippet
report_text = """
The Midnight Blizzard group (also known as APT29 or Cozy Bear) has been observed 
using a new phishing toolkit called 'MagicWeb' to target government agencies. 
The group exploited CVE-2022-40684, a critical authentication bypass vulnerability 
in Fortinet products with a CVSS score of 9.8, to gain initial access before 
deploying Cobalt Strike beacons for command and control.
"""

result = extract_and_store(report_text)
print(result)
```

---

## Microsoft GraphRAG Pattern

Microsoft's open-source GraphRAG (released 2024) extends this with:

1. **Community reports**: LLM-generated summaries of each Louvain community
2. **Global search**: queries over community summaries (not the graph directly)
3. **Local search**: queries against the graph + relevant community context

```python
# Microsoft GraphRAG local search pattern
def graphrag_local_search(query: str, entity_name: str) -> str:
    """
    1. Find the entity's community
    2. Get the community report (LLM-generated summary)
    3. Pull the entity's direct relationships
    4. Combine context and generate answer
    """
    
    # Step 1: Get community context
    community_query = f"""
    MATCH (n {{name: '{entity_name}'}})
    RETURN n.louvainCommunity AS community_id, n.community_report AS report
    """
    
    # Step 2: Get entity neighborhood
    neighborhood_query = f"""
    MATCH (n {{name: '{entity_name}'}})-[r]-(neighbor)
    RETURN type(r) AS rel_type, neighbor.name AS neighbor, 
           labels(neighbor)[0] AS neighbor_type
    LIMIT 20
    """
    
    with driver.session() as session:
        community_result = session.run(community_query).single()
        neighborhood = session.run(neighborhood_query).data()
    
    # Step 3: Synthesise with LLM
    context = f"""
Entity: {entity_name}
Community Report: {community_result['report'] if community_result else 'Not available'}
Direct Relationships: {json.dumps(neighborhood, indent=2)}
"""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1000,
        system="You are a threat intelligence analyst. Answer questions based only on the provided graph context.",
        messages=[{"role": "user", "content": f"Context:\n{context}\n\nQuestion: {query}"}]
    )
    
    return response.content[0].text
```

---

## Exercise

1. Run all four example questions through the `graph_rag_agent` and evaluate answer quality — do the generated Cypher queries correctly answer the question?
2. Add error handling: if the LLM generates invalid Cypher, catch the error, send it back to Claude with the error message, and ask it to fix the query
3. Implement `extract_and_store` for a real threat report (use any public threat intelligence blog post). Verify the extracted entities appear in the graph.
4. Build a "what-if" mode: "What if CVE-2021-44228 was exploited by ALL actors — which additional software would be at risk?" (modify the graph temporarily, run the query, rollback)

**You know you got it right when**: the agent correctly answers question 2 ("which CVE to patch") with a Cypher query that counts distinct attack paths through each CVE and ranks by count — not just by CVSS score alone.

---

## Next

→ [[13_GRAPH_NEURAL_NETWORKS]] — Graph Neural Networks: how message passing works, what GCN and GraphSAGE learn, and how GNNs are used for node classification and link prediction on knowledge graphs
