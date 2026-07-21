# Lab 17 — Supply Chain Knowledge Graph: Risk Propagation

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[16_RECOMMENDATION_ENGINE]] | Next: [[18_CYBER_SECURITY_GRAPH]]

---

## What You'll Build

A global supply chain knowledge graph: manufacturers, suppliers, raw materials, logistics routes, geopolitical risk zones, and disruption simulation. Answer: "If this factory in Taiwan shuts down, which products and companies are affected?"

---

## Why Supply Chains Are a Graph Problem

Supply chains are networks. The 2021 chip shortage, the Suez Canal blockage, and the COVID-era port congestion all caused ripple effects that were invisible to companies relying on spreadsheet-based supply chain management.

The core questions that only a graph can answer efficiently:

1. **Reachability**: can product X still be manufactured if supplier Y is unavailable?
2. **Single-source dependency**: which components have exactly ONE supplier?
3. **Cascade risk**: if factory F fails, which downstream manufacturers are affected?
4. **Alternative path**: what is the fastest re-routing if transport lane L is blocked?
5. **Concentration risk**: how much of our production depends on geography G?

---

## Graph Schema

```cypher
// Entity labels
// (:Company {id, name, country, sector, revenue_usd, employees})
// (:Facility {id, type: "factory|warehouse|port", country, city, capacity_units_per_day})
// (:Component {id, name, category, lead_time_days, criticality: 1-5})
// (:RawMaterial {id, name, source_country, annual_volume_tons, strategic: bool})
// (:Product {id, name, sku, margin_pct})
// (:Country {code, name, region, political_risk_score: 1-10})
// (:LogisticsRoute {id, mode: "sea|air|rail|road", avg_days, cost_per_unit})
//
// Relationships
// (:Company)-[:OPERATES]->(:Facility)
// (:Company)-[:SUPPLIES {component_id, volume_pct, contract_type, lead_time}]->(:Company)
// (:Facility)-[:MANUFACTURES]->(:Component)
// (:Facility)-[:ASSEMBLES]->(:Product)
// (:Product)-[:REQUIRES {quantity}]->(:Component)
// (:Component)-[:MADE_FROM]->(:RawMaterial)
// (:Facility)-[:LOCATED_IN]->(:Country)
// (:LogisticsRoute)-[:CONNECTS]->(:Country)
// (:Country)-[:HAS_RISK_FACTOR {factor, score}]->(:Country)
```

---

## Load Sample Supply Chain: Semiconductor Industry

```cypher
// Countries
WITH [
  {code: "TW", name: "Taiwan", region: "Asia-Pacific", risk: 7},
  {code: "KR", name: "South Korea", region: "Asia-Pacific", risk: 4},
  {code: "CN", name: "China", region: "Asia-Pacific", risk: 6},
  {code: "JP", name: "Japan", region: "Asia-Pacific", risk: 3},
  {code: "US", name: "United States", region: "North America", risk: 2},
  {code: "NL", name: "Netherlands", region: "Europe", risk: 1},
  {code: "MY", name: "Malaysia", region: "Asia-Pacific", risk: 4}
] AS countries
UNWIND countries AS c
MERGE (:Country {code: c.code, name: c.name, region: c.region, risk_score: c.risk})

// Companies
WITH [
  {id: "TSMC", name: "TSMC", country: "TW", sector: "Semiconductor Foundry"},
  {id: "ASML", name: "ASML", country: "NL", sector: "Semiconductor Equipment"},
  {id: "SAMSUNG", name: "Samsung Foundry", country: "KR", sector: "Semiconductor Foundry"},
  {id: "APPLE", name: "Apple Inc.", country: "US", sector: "Consumer Electronics"},
  {id: "QUALCOMM", name: "Qualcomm", country: "US", sector: "Fabless Chip Design"},
  {id: "FOXCONN", name: "Foxconn", country: "TW", sector: "Contract Manufacturing"},
  {id: "RENESAS", name: "Renesas", country: "JP", sector: "Automotive Chips"},
  {id: "INFINEON", name: "Infineon", country: "DE", sector: "Power Semiconductors"}
] AS companies
UNWIND companies AS c
MERGE (co:Company {id: c.id, name: c.name, sector: c.sector})
WITH co, c
MATCH (country:Country {code: c.country})
MERGE (co)-[:HEADQUARTERED_IN]->(country)

// Supply relationships
WITH [
  {supplier: "ASML", buyer: "TSMC", component: "EUV Lithography Machines", pct: 100, critical: true},
  {supplier: "TSMC", buyer: "APPLE", component: "A18 Pro Chips", pct: 100, critical: true},
  {supplier: "TSMC", buyer: "QUALCOMM", component: "Snapdragon SoC", pct: 70, critical: true},
  {supplier: "SAMSUNG", buyer: "QUALCOMM", component: "Snapdragon SoC", pct: 30, critical: false},
  {supplier: "QUALCOMM", buyer: "FOXCONN", component: "Modem Chips", pct: 85, critical: true},
  {supplier: "FOXCONN", buyer: "APPLE", component: "iPhone Assembly", pct: 75, critical: true},
  {supplier: "RENESAS", buyer: "FOXCONN", component: "MCU for Assembly Lines", pct: 60, critical: false}
] AS rels
UNWIND rels AS r
MATCH (s:Company {id: r.supplier}), (b:Company {id: r.buyer})
MERGE (s)-[:SUPPLIES {
  component: r.component,
  volume_pct: r.pct,
  is_critical: r.critical,
  single_source: r.pct = 100
}]->(b)
```

---

## Risk Analysis 1: Single-Source Dependencies

```cypher
// Find all single-source dependencies (one supplier = catastrophic risk)
MATCH (supplier:Company)-[s:SUPPLIES]->(buyer:Company)
WHERE s.volume_pct = 100 OR s.single_source = true
RETURN supplier.name AS sole_supplier,
       buyer.name AS dependent_buyer,
       s.component AS critical_component,
       "SINGLE_SOURCE_RISK" AS risk_type
ORDER BY supplier.name
```

```cypher
// Depth: how many companies ultimately depend on ASML?
// (ASML → TSMC → APPLE → {end consumers})
MATCH path = (:Company {id: "ASML"})-[:SUPPLIES*1..5]->(downstream:Company)
RETURN downstream.name AS affected_company,
       length(path) AS supply_chain_distance,
       [n IN nodes(path) | n.name] AS chain
ORDER BY supply_chain_distance, downstream.name
```

---

## Risk Analysis 2: Cascade Failure Simulation

```cypher
// SCENARIO: Taiwan Strait Crisis — TSMC production halted
// Who is directly and indirectly affected?

MATCH (tsmc:Company {id: "TSMC"})
MATCH path = (tsmc)-[:SUPPLIES*1..4]->(affected:Company)
WITH affected.name AS company,
     min(length(path)) AS hops_from_tsmc,
     collect([n IN nodes(path) | n.name])[0] AS impact_chain
RETURN company, hops_from_tsmc, impact_chain
ORDER BY hops_from_tsmc, company
```

```python
from neo4j import GraphDatabase
import json

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def simulate_disruption(failed_company_id: str, max_hops: int = 5) -> dict:
    """Simulate the downstream impact of a company failure."""
    
    with driver.session() as session:
        
        # Find all affected companies
        result = session.run("""
            MATCH (failed:Company {id: $id})
            MATCH path = (failed)-[:SUPPLIES*1..$hops]->(affected:Company)
            WITH affected, 
                 min(length(path)) AS distance,
                 collect([n IN nodes(path) | n.name]) AS chains,
                 [r IN relationships(path) | r.is_critical] AS criticality_flags
            RETURN affected.name AS company,
                   affected.sector AS sector,
                   distance AS hops,
                   chains[0] AS shortest_chain,
                   any(f IN criticality_flags WHERE f = true) AS critical_path
            ORDER BY distance, company
        """, id=failed_company_id, hops=max_hops)
        
        affected = [r.data() for r in result]
        
        # Calculate total impact
        critical_count = sum(1 for c in affected if c["critical_path"])
        
        return {
            "failed_company": failed_company_id,
            "directly_affected": [c for c in affected if c["hops"] == 1],
            "total_affected": len(affected),
            "critical_path_companies": critical_count,
            "all_affected": affected,
            "risk_level": "CRITICAL" if critical_count >= 3 else "HIGH" if critical_count >= 1 else "MEDIUM"
        }

# Run scenarios
for company in ["TSMC", "ASML", "FOXCONN"]:
    report = simulate_disruption(company)
    print(f"\n=== DISRUPTION: {company} fails ===")
    print(f"Total companies affected: {report['total_affected']}")
    print(f"Critical path affected: {report['critical_path_companies']}")
    print(f"Risk Level: {report['risk_level']}")
    for c in report["directly_affected"]:
        print(f"  → Direct impact: {c['company']} ({c['sector']})")
```

---

## Risk Analysis 3: Geographic Concentration

```cypher
// How much of the supply chain is concentrated in high-risk countries?
MATCH (s:Company)-[:SUPPLIES]->(b:Company)
MATCH (s)-[:HEADQUARTERED_IN]->(c:Country)
WITH c.name AS country, c.risk_score AS risk_score,
     count(DISTINCT s) AS supplier_count,
     sum(1) AS supply_relationships
RETURN country, risk_score, supplier_count, supply_relationships,
       CASE
         WHEN risk_score >= 7 THEN "HIGH GEOPOLITICAL RISK"
         WHEN risk_score >= 4 THEN "MEDIUM RISK"
         ELSE "LOW RISK"
       END AS risk_band
ORDER BY risk_score DESC, supplier_count DESC
```

```cypher
// Tariff/sanction impact: what if we exclude all Chinese suppliers?
MATCH (s:Company)-[:HEADQUARTERED_IN]->(:Country {code: "CN"})
MATCH (s)-[:SUPPLIES]->(affected:Company)
RETURN s.name AS excluded_supplier,
       collect(DISTINCT affected.name) AS buyers_affected,
       count(DISTINCT affected) AS buyer_count
```

---

## Risk Analysis 4: Shortest Alternative Route

```cypher
// Find alternative suppliers (multi-source options)
MATCH (component_buyer:Company {id: "APPLE"})
MATCH (current_supplier:Company)-[:SUPPLIES {single_source: true}]->(component_buyer)

// Find other companies that could theoretically supply the same component
MATCH (alternative:Company)-[:SUPPLIES]->(other:Company)
WHERE alternative <> current_supplier
  AND other.sector = component_buyer.sector  // same industry context

RETURN current_supplier.name AS current,
       current_supplier.sector AS current_sector,
       collect(DISTINCT alternative.name) AS potential_alternatives
```

---

## Risk Analysis 5: Graph-Based Resilience Score

```cypher
// For each company, compute supply chain resilience:
// - How many upstream suppliers exist?
// - What's the average supplier diversity per component?
// - Is the company a bridge (betweenness centrality)?

CALL gds.betweenness.stream('supply-graph')
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS node, score
WHERE labels(node)[0] = 'Company'

MATCH (node)<-[s:SUPPLIES]-(upstream:Company)
WITH node, score, count(DISTINCT upstream) AS upstream_count,
     avg(s.volume_pct) AS avg_concentration

RETURN node.name AS company,
       node.sector AS sector,
       upstream_count AS supplier_count,
       round(avg_concentration, 1) AS avg_supplier_concentration_pct,
       round(score, 4) AS betweenness,
       CASE
         WHEN upstream_count >= 3 AND avg_concentration < 50 THEN "RESILIENT"
         WHEN upstream_count >= 2 THEN "MODERATE"
         ELSE "VULNERABLE"
       END AS resilience_rating
ORDER BY betweenness DESC
```

---

## Real-World Applications of Supply Chain Graphs

| Industry | Problem | Graph Solution |
|---|---|---|
| **Automotive** | Chip shortage identification | Which car models affected by one chip? |
| **Pharma** | API source concentration | How much production depends on China APIs? |
| **Aerospace** | Sub-tier supplier risk | Who supplies the supplier who supplies us? |
| **Retail** | Port congestion impact | Which SKUs can't ship if LA ports close? |
| **Defense** | FOCI risk detection | Does any supplier have foreign ownership? |
| **Financial** | Counterparty exposure | How much credit risk is in one region? |
| **Food** | Crop failure cascade | Which food products fail if Ukraine wheat halts? |

---

## Exercise

1. Add 20 more companies across 10 countries covering automotive supply chain (Tier-1: Bosch, Continental; Tier-2: specialty component makers). Run the disruption simulation for a Renesas factory fire (this actually happened in 2021).
2. Implement "supply chain diversification recommendations": for each single-source relationship, use the graph to identify potential alternative suppliers based on their other customers' overlap.
3. Build a "risk propagation score" that weights disruption by revenue: if Company X has $50B revenue and is 3 hops downstream from the failed factory, its at-risk revenue = $50B × (1/3). Sum these to get total at-risk revenue.
4. Create a periodic query that monitors when a new `:SUPPLIES` relationship is created that would make a dependency 100% (single source). Alert immediately.

**You know you got it right when**: your disruption simulation for TSMC correctly shows Apple as affected at hop 2 and correctly identifies the ASML → TSMC → Apple chain as the critical path requiring 100% mitigation.

---

## Next

→ [[18_CYBER_SECURITY_GRAPH]] — MITRE ATT&CK attack graph analysis: mapping real attack campaigns, blast radius analysis, and defensive priority scoring
