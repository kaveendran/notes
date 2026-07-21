# Lab 18 — Cyber Security Graph: MITRE ATT&CK Attack Path Analysis

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[17_SUPPLY_CHAIN_KG]] | Next: [[19_GRAPH_AT_SCALE]]

---

## What You'll Build

A full MITRE ATT&CK knowledge graph integrated with your organisation's asset inventory. Run attack path analysis, prioritise defensive controls, compute "blast radius" for each vulnerability, and map real-world campaign TTPs to your detection coverage gaps.

---

## MITRE ATT&CK: The World's Largest Public Attack Knowledge Graph

MITRE ATT&CK is a globally-accessible knowledge base of adversary tactics and techniques. It is already a knowledge graph — MITRE publishes it in STIX (Structured Threat Information eXpression) format, which is JSON-LD over a fixed schema.

```
Tactic → the "why" (14 tactics: Initial Access, Execution, Persistence, ...)
Technique → the "how" (200+ techniques, each mapped to one or more tactics)
Sub-Technique → specific variant of a technique (T1566.001 = Spearphishing Attachment)
Procedure → specific use of a technique by a specific group
Group → a threat actor
Software → a specific malware or tool
Mitigation → a defensive control that addresses a technique
Detection → a data source that can detect a technique
```

---

## Load ATT&CK from STIX Data

```python
pip install mitreattack-python stix2

from mitreattack.stix20 import MitreAttackData

# Load ATT&CK enterprise matrix
mitre_data = MitreAttackData("enterprise-attack.json")  # download from MITRE GitHub

from neo4j import GraphDatabase
driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def load_attack_into_neo4j():
    """Load full MITRE ATT&CK graph into Neo4j."""
    
    with driver.session() as session:
        
        # Load tactics
        tactics = mitre_data.get_tactics()
        for tactic in tactics:
            session.run("""
                MERGE (t:Tactic {id: $id})
                SET t.name = $name, t.description = $desc, t.shortname = $short
            """, 
            id=tactic.id,
            name=tactic.name,
            desc=tactic.description[:200] if tactic.description else "",
            short=tactic.x_mitre_shortname)
        
        # Load techniques with platform and detection info
        techniques = mitre_data.get_techniques()
        for tech in techniques:
            if tech.revoked:
                continue
            
            attack_id = mitre_data.get_attack_id(tech.id)
            session.run("""
                MERGE (t:Technique {id: $attack_id})
                SET t.stix_id = $stix_id,
                    t.name = $name,
                    t.description = $desc,
                    t.platforms = $platforms,
                    t.detection = $detection,
                    t.is_subtechnique = $is_sub
            """,
            attack_id=attack_id,
            stix_id=tech.id,
            name=tech.name,
            desc=(tech.description or "")[:300],
            platforms=getattr(tech, 'x_mitre_platforms', []),
            detection=(tech.x_mitre_detection or "")[:200] if hasattr(tech, 'x_mitre_detection') else "",
            is_sub="." in attack_id)
            
            # Link to tactics
            for phase in getattr(tech, 'kill_chain_phases', []):
                session.run("""
                    MATCH (tech:Technique {id: $tech_id})
                    MATCH (tac:Tactic {shortname: $tactic_name})
                    MERGE (tech)-[:BELONGS_TO_TACTIC]->(tac)
                """, tech_id=attack_id, tactic_name=phase.phase_name)
        
        # Sub-technique hierarchy
        for tech in techniques:
            if not tech.revoked and "." in mitre_data.get_attack_id(tech.id):
                attack_id = mitre_data.get_attack_id(tech.id)
                parent_id = attack_id.split(".")[0]
                session.run("""
                    MATCH (sub:Technique {id: $sub_id})
                    MATCH (parent:Technique {id: $parent_id})
                    MERGE (sub)-[:SUB_TECHNIQUE_OF]->(parent)
                """, sub_id=attack_id, parent_id=parent_id)
        
        # Load groups (threat actors)
        groups = mitre_data.get_groups()
        for group in groups:
            if group.revoked:
                continue
            attack_id = mitre_data.get_attack_id(group.id)
            session.run("""
                MERGE (g:ThreatActor {attack_id: $id})
                SET g.name = $name, g.description = $desc,
                    g.aliases = $aliases
            """,
            id=attack_id,
            name=group.name,
            desc=(group.description or "")[:200],
            aliases=getattr(group, 'aliases', []))
        
        # Load mitigations
        mitigations = mitre_data.get_mitigations()
        for mit in mitigations:
            if mit.revoked:
                continue
            attack_id = mitre_data.get_attack_id(mit.id)
            session.run("""
                MERGE (m:Mitigation {id: $id})
                SET m.name = $name, m.description = $desc
            """,
            id=attack_id,
            name=mit.name,
            desc=(mit.description or "")[:200])
        
        print("ATT&CK data loaded!")

load_attack_into_neo4j()
```

---

## Load Your Asset Inventory

```cypher
// Network assets (your organisation's infrastructure)
WITH [
  {id: "WEB01", name: "Public Web Server", type: "Server", os: "Ubuntu 22.04", 
   exposure: "internet", criticality: 3},
  {id: "LDAP01", name: "Active Directory DC", type: "Server", os: "Windows Server 2022",
   exposure: "internal", criticality: 5},
  {id: "DB01", name: "Customer Database", type: "Database", os: "RHEL 8",
   exposure: "internal", criticality: 5},
  {id: "VPN01", name: "VPN Gateway", type: "Network", os: "Cisco IOS",
   exposure: "internet", criticality: 4},
  {id: "MAIL01", name: "Mail Server", type: "Server", os: "Exchange 2019",
   exposure: "internet", criticality: 4},
  {id: "DEV01", name: "Developer Workstation", type: "Endpoint", os: "macOS 14",
   exposure: "internal", criticality: 2},
  {id: "PROD01", name: "Production K8s Cluster", type: "Container", os: "Linux",
   exposure: "internal", criticality: 5}
] AS assets
UNWIND assets AS a
MERGE (asset:Asset {id: a.id})
SET asset.name = a.name, asset.type = a.type, asset.os = a.os,
    asset.exposure = a.exposure, asset.criticality = a.criticality

// Link techniques to platforms (auto-connect relevant techniques)
MATCH (t:Technique), (asset:Asset)
WHERE asset.os CONTAINS "Windows" AND "Windows" IN t.platforms
MERGE (t)-[:APPLICABLE_TO]->(asset)

MATCH (t:Technique), (asset:Asset)
WHERE asset.os CONTAINS "Linux" AND "Linux" IN t.platforms
MERGE (t)-[:APPLICABLE_TO]->(asset)

// Link known CVEs to techniques
MATCH (c:CVE {id: "CVE-2021-44228"})
MATCH (t:Technique {id: "T1190"})  // Exploit Public-Facing Application
MERGE (c)-[:ENABLES_TECHNIQUE]->(t)
```

---

## Attack Path Analysis Queries

### Query 1: Coverage Gap — Techniques with no detection

```cypher
// Techniques that could affect our assets but have no detection data
MATCH (t:Technique)-[:APPLICABLE_TO]->(a:Asset)
WHERE t.detection = "" OR t.detection IS NULL
RETURN t.id AS technique_id, t.name AS technique,
       collect(a.name) AS affected_assets,
       count(a) AS asset_count,
       "NO_DETECTION_CAPABILITY" AS finding
ORDER BY asset_count DESC
LIMIT 20
```

### Query 2: High-Value Attack Path Enumeration

```cypher
// Full kill chain paths: Initial Access → Impact touching critical assets
MATCH (initial:Tactic {shortname: "initial-access"})
MATCH (impact:Tactic {shortname: "impact"})

// Find techniques in each tactic that affect our assets
MATCH (t1:Technique)-[:BELONGS_TO_TACTIC]->(initial)
MATCH (t2:Technique)-[:BELONGS_TO_TACTIC]->(impact)

// Both must be applicable to at least one of our assets
MATCH (t1)-[:APPLICABLE_TO]->(asset1:Asset)
MATCH (t2)-[:APPLICABLE_TO]->(asset2:Asset {criticality: 5})

RETURN t1.id + " → ... → " + t2.id AS attack_path,
       t1.name AS entry_technique,
       t2.name AS impact_technique,
       asset1.name AS entry_point,
       asset2.name AS crown_jewel
LIMIT 20
```

### Query 3: Threat Actor TTP Alignment

```cypher
// What percentage of APT29's techniques can we detect?
MATCH (actor:ThreatActor {name: "APT29"})
MATCH (actor)-[:USES]->(tech:Technique)

// How many have detection guidance?
WITH count(tech) AS total_techniques,
     count(CASE WHEN tech.detection <> "" THEN 1 END) AS detectable

RETURN total_techniques,
       detectable,
       round(toFloat(detectable) / total_techniques * 100, 1) AS detection_coverage_pct
```

### Query 4: Blast Radius — If a technique fires, what's at risk?

```cypher
// For each technique, compute blast radius:
// - how many assets it affects
// - total criticality score of affected assets
MATCH (t:Technique)-[:APPLICABLE_TO]->(a:Asset)
WITH t, collect(a) AS affected_assets,
     sum(a.criticality) AS total_criticality,
     max(a.criticality) AS max_criticality

RETURN t.id AS technique,
       t.name AS name,
       size(affected_assets) AS asset_count,
       [a IN affected_assets | a.name] AS assets,
       total_criticality,
       max_criticality,
       total_criticality * size(affected_assets) AS blast_radius_score
ORDER BY blast_radius_score DESC
LIMIT 15
```

---

## Defensive Priority Scoring

```cypher
// Priority score for each mitigation:
// Higher score = addresses more high-blast-radius techniques
MATCH (mit:Mitigation)-[:MITIGATES]->(t:Technique)-[:APPLICABLE_TO]->(a:Asset)
WITH mit,
     count(DISTINCT t) AS techniques_mitigated,
     sum(a.criticality) AS total_criticality_covered,
     count(DISTINCT a) AS assets_protected

RETURN mit.id, mit.name,
       techniques_mitigated,
       assets_protected,
       total_criticality_covered,
       techniques_mitigated * total_criticality_covered AS priority_score
ORDER BY priority_score DESC
LIMIT 10
```

---

## Real Campaign Simulation: SolarWinds-Style Attack

```cypher
// Model the SolarWinds campaign TTPs
WITH [
  {id: "T1195.002", name: "Supply Chain: Software"},  // compromise build process
  {id: "T1566.001", name: "Spearphishing Attachment"},  // but let's say they also spearphished
  {id: "T1078.002", name: "Valid Accounts: Domain Accounts"},  // used legit credentials
  {id: "T1021.001", name: "Remote Services: RDP"},  // lateral movement
  {id: "T1098", name: "Account Manipulation"},  // persistence
  {id: "T1048", name: "Exfiltration Over Alt Protocol"}  // data out
] AS solarwinds_ttps
UNWIND solarwinds_ttps AS ttp

MERGE (campaign:Incident {id: "SOLARWINDS-2020", name: "SolarWinds Supply Chain Attack"})
SET campaign.date = date("2020-12-13"), campaign.actor = "APT29"

MATCH (t:Technique {id: ttp.id})
MERGE (campaign)-[:USED_TECHNIQUE]->(t)

// Now find what assets in OUR org are vulnerable to this campaign
MATCH (campaign)-[:USED_TECHNIQUE]->(t:Technique)-[:APPLICABLE_TO]->(a:Asset)
RETURN DISTINCT a.name AS asset_at_risk, a.criticality AS criticality,
       collect(t.name) AS solarwinds_techniques_apply
ORDER BY criticality DESC
```

---

## Security Graph Use Cases in the Real World

| Use Case | Organisation | Graph Insight |
|---|---|---|
| **Threat hunting** | SOC teams | "Show me all hosts that accessed this IOC in the last 24h and their connections" |
| **Vulnerability prioritisation** | Security engineering | "Which CVE has the most attack paths to crown jewels?" |
| **Identity threat detection** | IAM teams | "Which service accounts have permissions chains to domain admin?" |
| **Compliance mapping** | GRC teams | "Map our controls to ATT&CK techniques covered" |
| **Red team planning** | Penetration testers | "Generate all attack paths from external → crown jewels" |
| **Digital forensics** | IR teams | "Reconstruct the attack path from initial access to exfiltration" |
| **Insider threat** | HR/Legal | "Find all data access paths by this user in the last 30 days" |

---

## Exercise

1. Download the MITRE ATT&CK enterprise STIX bundle from GitHub and run the full ingestion script. How many techniques, groups, and mitigations loaded?
2. Build a "defensive investment calculator": given a budget that allows implementing 5 mitigations, which 5 give maximum coverage against APT29's known TTPs while also protecting your highest-criticality assets?
3. Map your own detection tools to ATT&CK techniques (use the ATT&CK Navigator layer format as reference). Express this as Neo4j relationships and compute coverage percentage.
4. Write a query that finds "technique clusters" — groups of techniques that are always used together by the same threat actors. These are likely part of the same kill chain phase.

**You know you got it right when**: the defensive investment calculator in exercise 2 outputs a specific list of 5 mitigations with a detailed justification of which APT29 techniques each one blocks and which crown jewel assets each one protects.

---

## Next

→ [[19_GRAPH_AT_SCALE]] — Running graph databases in production: sharding, replication, query optimization, and when to use Neo4j Fabric vs Amazon Neptune vs TigerGraph
