# Lab 14 — Entity Resolution + Knowledge Graph Construction

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[13_GRAPH_NEURAL_NETWORKS]] | Next: [[15_FRAUD_DETECTION]]

---

## What You'll Build

A pipeline that reads threat intelligence reports (raw text), extracts entities and relationships, resolves duplicates across sources (APT29 = Cozy Bear = Nobelium), and ingests everything into Neo4j — a complete KG construction workflow.

---

## The Problem: Text Has No Structure

Most real-world knowledge lives in:
- PDF reports, Word documents, threat bulletins
- News articles, blog posts, forum posts
- Structured but varied: CVE descriptions, STIX/TAXII feeds

The KG construction pipeline transforms this into the graph structure from Labs 03–12.

---

## Pipeline Overview

```
RAW TEXT
   ↓
1. Named Entity Recognition (NER)       → extract {APT29, Cobalt Strike, CVE-2021-40444}
   ↓
2. Relation Extraction                  → extract {APT29 uses Cobalt Strike}
   ↓
3. Entity Resolution (Coreference)      → APT29 = Cozy Bear = Nobelium → merge to one node
   ↓
4. Ontology Alignment                   → classify each entity to schema class
   ↓
5. Knowledge Fusion                     → merge with existing graph, update confidences
   ↓
6. Validation                           → check domain/range constraints
   ↓
NEO4J KNOWLEDGE GRAPH
```

---

## Step 1: NER with Claude

```python
import anthropic
import json

client = anthropic.Anthropic()

def extract_entities(text: str) -> dict:
    """Extract threat intelligence entities from text using Claude."""
    
    prompt = f"""Extract all cybersecurity entities from the following threat intelligence text.
Return a JSON object with these keys:
{{
  "threat_actors": [
    {{"name": "...", "aliases": ["..."], "origin": "...or null"}}
  ],
  "malware": [
    {{"name": "...", "category": "one of: Backdoor|C2Framework|Ransomware|Wiper|Trojan|Spyware|Dropper|Other"}}
  ],
  "cves": [
    {{"id": "CVE-XXXX-XXXXX", "cvss": number or null, "description": "..."}}
  ],
  "software": [
    {{"name": "...", "vendor": "...or null"}}
  ],
  "techniques": [
    {{"id": "TXXXX or TXXXX.XXX", "name": "..."}}
  ],
  "organizations": [
    {{"name": "...", "sector": "...or null", "country": "...or null"}}
  ],
  "relationships": [
    {{"type": "USES|EXPLOITS|AFFECTS|ATTRIBUTED_TO|EMPLOYS|TARGETED", 
      "from": "entity name", 
      "to": "entity name",
      "confidence": 0.0-1.0}}
  ]
}}

Return ONLY valid JSON, no explanations.

Text:
{text}"""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )
    
    try:
        return json.loads(response.content[0].text)
    except json.JSONDecodeError:
        # Sometimes LLM wraps in markdown — strip it
        text_response = response.content[0].text
        if "```json" in text_response:
            text_response = text_response.split("```json")[1].split("```")[0]
        return json.loads(text_response)


# Example threat reports
reports = [
    """
    Midnight Blizzard (also tracked as APT29, Cozy Bear, and NOBELIUM) has been observed 
    leveraging Cobalt Strike Beacon in a recent campaign against government organizations 
    across Europe. The group exploited CVE-2023-23397, a critical zero-click vulnerability 
    in Microsoft Outlook (CVSS 9.8), to gain initial access without user interaction.
    The campaign, which began in January 2024, targeted the Ministry of Foreign Affairs 
    in Poland and several NATO member states.
    """,
    """
    Unit 61398 (APT1), a Chinese cyber espionage unit operating out of Shanghai, 
    has deployed a new variant of the PlugX malware family. The group used spearphishing 
    emails (MITRE ATT&CK T1566.001) to compromise employees at defense contractors.
    Once inside, they used Mimikatz for credential theft before lateral movement 
    to sensitive file servers.
    """,
]

all_extracted = []
for i, report in enumerate(reports):
    print(f"\n=== Extracting from Report {i+1} ===")
    extracted = extract_entities(report)
    all_extracted.append(extracted)
    print(f"Found: {len(extracted.get('threat_actors', []))} actors, "
          f"{len(extracted.get('malware', []))} malware, "
          f"{len(extracted.get('cves', []))} CVEs, "
          f"{len(extracted.get('relationships', []))} relationships")
```

---

## Step 2: Relation Extraction (beyond co-occurrence)

NER gives entities. Relation extraction gives the edges.

```python
def extract_relations_structured(text: str, entities: list) -> list:
    """Given extracted entities, find relationships between them."""
    
    entity_list = "\n".join([f"- {e}" for e in entities])
    
    prompt = f"""Given these entities extracted from a threat report, identify relationships.

Entities found:
{entity_list}

Valid relationship types:
- USES: ThreatActor uses Malware tool
- EXPLOITS: Malware exploits CVE
- AFFECTS: CVE affects Software
- TARGETED: Incident targeted Organization  
- ATTRIBUTED_TO: Incident attributed to ThreatActor
- EMPLOYS: ThreatActor employs Technique (ATT&CK ID)
- VARIANT_OF: Malware is a variant/family of other Malware

For each relationship found in this text, return:
{{"from": "entity", "type": "REL_TYPE", "to": "entity", "evidence": "quote from text", "confidence": 0-1}}

Text: {text}

Return JSON array only."""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1500,
        messages=[{"role": "user", "content": prompt}]
    )
    
    return json.loads(response.content[0].text)
```

---

## Step 3: Entity Resolution — The Hard Part

Different sources use different names for the same entity. This is the toughest step.

```python
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

class EntityResolver:
    """Resolve entity mentions to canonical graph nodes."""
    
    def __init__(self):
        # Build alias map from existing graph
        self.alias_map = self._build_alias_map()
        self.string_cache = {}
    
    def _build_alias_map(self) -> dict:
        """Load all known aliases from the graph."""
        alias_map = {}
        
        with driver.session() as session:
            # Get all actors with their aliases
            result = session.run("""
                MATCH (a:ThreatActor)
                WHERE a.aliases IS NOT NULL
                RETURN a.name AS canonical, a.aliases AS aliases
            """)
            
            for record in result:
                canonical = record["canonical"]
                alias_map[canonical.lower()] = canonical
                for alias in (record["aliases"] or []):
                    alias_map[alias.lower()] = canonical
        
        return alias_map
    
    def resolve(self, name: str, entity_type: str) -> str:
        """Return canonical name for an entity mention."""
        # Exact match
        canonical = self.alias_map.get(name.lower())
        if canonical:
            return canonical
        
        # Fuzzy match using Claude for uncertain cases
        return self._llm_resolve(name, entity_type)
    
    def _llm_resolve(self, mention: str, entity_type: str) -> str:
        """Use LLM to resolve ambiguous entity mentions."""
        known_entities = list(self.alias_map.values())
        known_str = "\n".join(known_entities[:30])  # limit context
        
        prompt = f"""Is "{mention}" ({entity_type}) the same as any entity in this list?
        
Known entities:
{known_str}

If yes, return the exact name from the list.
If no, return "{mention}" unchanged.
Return ONLY the entity name, nothing else."""
        
        response = client.messages.create(
            model="claude-haiku-4-5-20251001",  # fast model for simple resolution
            max_tokens=50,
            messages=[{"role": "user", "content": prompt}]
        )
        
        resolved = response.content[0].text.strip()
        # Cache the resolution
        self.alias_map[mention.lower()] = resolved
        return resolved

resolver = EntityResolver()

# Test resolution
test_mentions = [
    ("Midnight Blizzard", "ThreatActor"),
    ("Cozy Bear", "ThreatActor"),
    ("NOBELIUM", "ThreatActor"),
    ("EternalBlue", "CVE"),
    ("cobalt strike beacon", "Malware"),
]

for mention, etype in test_mentions:
    canonical = resolver.resolve(mention, etype)
    print(f"'{mention}' → '{canonical}'")
```

---

## Step 4: Knowledge Fusion — Store in Neo4j

```python
def ingest_extracted(extracted: dict, source: str, resolver: EntityResolver):
    """Ingest extracted entities and relationships into Neo4j."""
    
    with driver.session() as session:
        
        # Create threat actors
        for actor_data in extracted.get("threat_actors", []):
            canonical_name = resolver.resolve(actor_data["name"], "ThreatActor")
            
            session.run("""
                MERGE (a:ThreatActor {name: $name})
                ON CREATE SET
                    a.origin = $origin,
                    a.aliases = $aliases,
                    a.sources = [$source],
                    a.created_at = datetime()
                ON MATCH SET
                    a.aliases = CASE 
                        WHEN $aliases IS NOT NULL 
                        THEN [x IN $aliases WHERE NOT x IN coalesce(a.aliases, [])] + coalesce(a.aliases, [])
                        ELSE a.aliases
                    END,
                    a.sources = CASE
                        WHEN NOT $source IN coalesce(a.sources, [])
                        THEN coalesce(a.sources, []) + [$source]
                        ELSE a.sources
                    END,
                    a.last_seen = datetime()
            """, 
            name=canonical_name,
            origin=actor_data.get("origin"),
            aliases=actor_data.get("aliases", []),
            source=source)
        
        # Create malware
        for mal_data in extracted.get("malware", []):
            canonical_name = resolver.resolve(mal_data["name"], "Malware")
            session.run("""
                MERGE (m:Malware {name: $name})
                ON CREATE SET m.category = $category, m.sources = [$source]
                ON MATCH SET
                    m.sources = CASE
                        WHEN NOT $source IN coalesce(m.sources, [])
                        THEN coalesce(m.sources, []) + [$source]
                        ELSE m.sources
                    END
            """, name=canonical_name, category=mal_data.get("category"), source=source)
        
        # Create CVEs
        for cve_data in extracted.get("cves", []):
            session.run("""
                MERGE (c:CVE {id: $id})
                ON CREATE SET c.cvss = $cvss, c.description = $desc
                ON MATCH SET
                    c.cvss = CASE WHEN $cvss IS NOT NULL THEN $cvss ELSE c.cvss END
            """, id=cve_data["id"], cvss=cve_data.get("cvss"), desc=cve_data.get("description"))
        
        # Create relationships with provenance
        for rel in extracted.get("relationships", []):
            from_canonical = resolver.resolve(rel["from"], "Entity")
            to_canonical = resolver.resolve(rel["to"], "Entity")
            
            if rel["type"] == "USES":
                session.run("""
                    MATCH (a:ThreatActor {name: $from}), (m:Malware {name: $to})
                    MERGE (a)-[r:USES]->(m)
                    ON CREATE SET r.confidence = $conf, r.sources = [$source]
                    ON MATCH SET
                        r.confidence = (r.confidence * size(r.sources) + $conf) / (size(r.sources) + 1.0),
                        r.sources = CASE
                            WHEN NOT $source IN r.sources THEN r.sources + [$source]
                            ELSE r.sources
                        END
                """, from_=from_canonical, to=to_canonical, 
                conf=rel.get("confidence", 0.7), source=source)

# Run the full pipeline
for i, (extracted, report) in enumerate(zip(all_extracted, reports)):
    source_name = f"report_{i+1}"
    ingest_extracted(extracted, source_name, resolver)
    print(f"Ingested report {i+1}")

print("\n✓ Knowledge graph updated from text sources")
```

---

## Step 5: Validation

```python
def validate_graph() -> list:
    """Check for data quality issues in the graph."""
    issues = []
    
    with driver.session() as session:
        # Orphan nodes (no relationships)
        result = session.run("""
            MATCH (n) WHERE NOT (n)--()
            RETURN labels(n)[0] AS type, n.name AS name
        """)
        for r in result:
            issues.append({"type": "ORPHAN_NODE", "entity": r["name"], "entity_type": r["type"]})
        
        # Missing required properties
        result = session.run("""
            MATCH (a:ThreatActor) WHERE a.name IS NULL
            RETURN "ThreatActor" AS type, id(a) AS entity_id
        """)
        for r in result:
            issues.append({"type": "MISSING_NAME", "entity_id": r["entity_id"]})
        
        # CVEs with no CVSS score
        result = session.run("""
            MATCH (c:CVE) WHERE c.cvss IS NULL
            RETURN c.id AS cve_id
        """)
        for r in result:
            issues.append({"type": "MISSING_CVSS", "cve": r["cve_id"]})
        
        # Relationships with low confidence (need human review)
        result = session.run("""
            MATCH ()-[r:USES]->() WHERE r.confidence < 0.5
            RETURN startNode(r).name AS actor, endNode(r).name AS malware, r.confidence AS conf
        """)
        for r in result:
            issues.append({
                "type": "LOW_CONFIDENCE",
                "relationship": f"{r['actor']} USES {r['malware']}",
                "confidence": r["conf"]
            })
    
    return issues

issues = validate_graph()
print(f"\n=== VALIDATION REPORT: {len(issues)} issues ===")
for issue in issues:
    print(f"  [{issue['type']}] {issue}")
```

---

## Exercise

1. Feed 5 real threat intelligence blog posts into the pipeline (use public threat intel sources like Mandiant, CrowdStrike, or Secureworks blogs). Measure how many new nodes and relationships are added to the graph.
2. The alias resolution is naive. Improve it: build a more complete alias map from MITRE ATT&CK groups JSON (downloadable from their GitHub). How many mentions resolve correctly now?
3. Write a "confidence decay" function: relationships that were only mentioned in one source and haven't appeared again in 90 days should have their confidence halved. Implement this as a scheduled Neo4j query.
4. Build a duplicate detection query: find pairs of ThreatActor nodes that have >2 malware tools in common — these might be the same actor reported under different names. Surface them for analyst review.

**You know you got it right when**: after ingesting 5 reports, your graph correctly merges "Midnight Blizzard", "APT29", "Cozy Bear", and "Nobelium" into a single canonical node with all four as aliases, and all relationships from all 5 reports are attached to that one node.

---

## Next

→ [[15_FRAUD_DETECTION]] — Building a financial fraud detection system: ring transactions, shared device analysis, velocity rules, and real-time graph queries against transaction streams
