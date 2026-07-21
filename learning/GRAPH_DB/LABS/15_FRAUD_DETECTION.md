# Lab 15 — Fraud Detection: Ring Transactions + Velocity Analysis

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[14_ENTITY_RESOLUTION]] | Next: [[16_RECOMMENDATION_ENGINE]]

---

## What You'll Build

A financial fraud detection system using Neo4j: identify money laundering rings, shared device fraud, velocity anomalies, and account takeover patterns — all queries that are either impossible or catastrophically slow in relational databases.

---

## Why Graphs Are Uniquely Suited for Fraud Detection

The core insight: **fraud is relational**. Fraudsters create fake identities, but they share:
- Devices (same phone/browser used by multiple "different" accounts)
- Addresses (multiple accounts ship to the same address)
- IP addresses (all registrations come from the same IP)
- Beneficiary accounts (all transactions route to the same sink)

These shared relationships form **fraud rings** — clusters of entities that look independent but are actually controlled by the same actor. Finding them requires traversing relationships that SQL can't efficiently traverse.

---

## Graph Schema for Fraud Detection

```cypher
// Core entities
CREATE CONSTRAINT IF NOT EXISTS FOR (a:Account) REQUIRE a.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (p:Person) REQUIRE p.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (d:Device) REQUIRE d.fingerprint IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (i:IPAddress) REQUIRE i.address IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (addr:Address) REQUIRE addr.hash IS UNIQUE;

// Schema:
// (:Person)-[:OWNS]->(:Account)
// (:Account)-[:TRANSACTS {amount, timestamp, type}]->(:Account)
// (:Person)-[:USES]->(:Device)
// (:Device)-[:CONNECTS_FROM]->(:IPAddress)
// (:Account)-[:REGISTERED_AT]->(:Address)
// (:Person)-[:VERIFIED_WITH]->(:PhoneNumber)
// (:Account)-[:HAS_BENEFICIARY]->(:Account)
```

---

## Load Sample Financial Data

```python
from neo4j import GraphDatabase
from datetime import datetime, timedelta
import random

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password123"))

def load_fraud_data(session):
    # Legitimate accounts
    legit_accounts = [
        {"id": "ACC001", "name": "Alice Johnson", "balance": 50000, "risk": "low"},
        {"id": "ACC002", "name": "Bob Smith", "balance": 75000, "risk": "low"},
        {"id": "ACC003", "name": "Carol White", "balance": 25000, "risk": "low"},
        {"id": "ACC004", "name": "David Brown", "balance": 120000, "risk": "low"},
    ]
    
    # Fraud ring: 4 accounts all controlled by one person, sharing 2 devices
    fraud_ring = [
        {"id": "ACC101", "name": "John Fake1", "balance": 500, "risk": "unknown"},
        {"id": "ACC102", "name": "Jane Fake2", "balance": 800, "risk": "unknown"},
        {"id": "ACC103", "name": "James Fake3", "balance": 300, "risk": "unknown"},
        {"id": "ACC104", "name": "Julia Fake4", "balance": 1200, "risk": "unknown"},
    ]
    
    # Mule account (receives and re-sends fraudulent funds)
    mule = {"id": "ACC201", "name": "Money Mule", "balance": 0, "risk": "unknown"}
    
    # Create all accounts
    for acc in legit_accounts + fraud_ring + [mule]:
        session.run("""
            MERGE (a:Account {id: $id})
            SET a.holder_name = $name, a.balance = $balance, a.risk_flag = $risk
        """, **acc)
    
    # Shared device: fraud ring accounts all use the same 2 devices
    session.run("""
        MERGE (d1:Device {fingerprint: "DEV-FRAUD-001", browser: "Chrome", os: "Windows"})
        MERGE (d2:Device {fingerprint: "DEV-FRAUD-002", browser: "Mobile Safari", os: "iOS"})
        
        MATCH (a1:Account {id: "ACC101"}), (a2:Account {id: "ACC102"}),
              (a3:Account {id: "ACC103"}), (a4:Account {id: "ACC104"})
        MERGE (a1)-[:ACCESSED_FROM]->(d1)
        MERGE (a2)-[:ACCESSED_FROM]->(d1)  // same device!
        MERGE (a3)-[:ACCESSED_FROM]->(d2)
        MERGE (a4)-[:ACCESSED_FROM]->(d2)  // same device!
    """)
    
    # Shared IP
    session.run("""
        MERGE (ip:IPAddress {address: "192.168.99.1", isp: "VPN Provider", country: "Unknown"})
        MATCH (a1:Account {id: "ACC101"}), (a2:Account {id: "ACC102"}),
              (a3:Account {id: "ACC103"}), (a4:Account {id: "ACC104"})
        MERGE (a1)-[:REGISTERED_FROM]->(ip)
        MERGE (a2)-[:REGISTERED_FROM]->(ip)
        MERGE (a3)-[:REGISTERED_FROM]->(ip)
        MERGE (a4)-[:REGISTERED_FROM]->(ip)
    """)
    
    # Ring transactions: fraud ring accounts → mule account
    ring_txns = [
        ("ACC101", "ACC201", 490, "2024-01-15T10:00:00"),
        ("ACC102", "ACC201", 780, "2024-01-15T10:05:00"),
        ("ACC103", "ACC201", 290, "2024-01-15T10:10:00"),
        ("ACC104", "ACC201", 1180, "2024-01-15T10:15:00"),
    ]
    
    for src, dst, amt, ts in ring_txns:
        session.run("""
            MATCH (s:Account {id: $src}), (d:Account {id: $dst})
            MERGE (s)-[:TRANSACTS {
                amount: $amount,
                timestamp: datetime($ts),
                currency: "USD",
                txn_id: randomUUID()
            }]->(d)
        """, src=src, dst=dst, amount=amt, ts=ts)

with driver.session() as session:
    load_fraud_data(session)
    print("Fraud detection dataset loaded!")
```

---

## Fraud Pattern 1: Shared Device Detection

```cypher
// Find accounts sharing the same device
MATCH (a1:Account)-[:ACCESSED_FROM]->(d:Device)<-[:ACCESSED_FROM]-(a2:Account)
WHERE id(a1) < id(a2)  // avoid duplicate pairs
WITH d, collect(DISTINCT a1.id) + collect(DISTINCT a2.id) AS shared_accounts
WHERE size(shared_accounts) >= 2
RETURN d.fingerprint AS device,
       size(shared_accounts) AS account_count,
       shared_accounts AS accounts
ORDER BY account_count DESC
```

```cypher
// Expand: find ALL accounts connected through shared devices
// This is the "fraud ring discovery" query
MATCH path = (a:Account)-[:ACCESSED_FROM|REGISTERED_FROM*1..2]-(shared)-
             [:ACCESSED_FROM|REGISTERED_FROM*1..2]-(b:Account)
WHERE a.id <> b.id
WITH a, b, count(DISTINCT path) AS shared_resources
WHERE shared_resources >= 2
RETURN a.id, b.id, shared_resources,
       "HIGH_RISK: Multiple shared identifiers" AS flag
ORDER BY shared_resources DESC
```

---

## Fraud Pattern 2: Money Ring Detection (Circular Transactions)

```cypher
// Find circular transaction paths (money that comes back to sender)
MATCH path = (a:Account)-[:TRANSACTS*2..6]->(a)
WHERE length(path) >= 2
RETURN [n IN nodes(path) | n.id] AS ring_accounts,
       length(path) AS ring_length,
       [r IN relationships(path) | r.amount] AS amounts,
       reduce(total = 0, r IN relationships(path) | total + r.amount) AS total_volume
ORDER BY total_volume DESC
```

```cypher
// Layering detection: money through multiple hops before reaching destination
MATCH (source:Account)-[:TRANSACTS]->(layer1:Account)-[:TRANSACTS]->(layer2:Account)
      -[:TRANSACTS]->(sink:Account)
WHERE source.id <> sink.id
  AND source.risk_flag = "low"   // legitimate source being victimised
WITH source, sink,
     collect({path: [source.id, layer1.id, layer2.id, sink.id],
              amounts: [r1.amount, r2.amount, r3.amount]}) AS paths
RETURN source.id AS victim_account, sink.id AS beneficiary,
       size(paths) AS layering_paths,
       paths[0] AS sample_path
```

---

## Fraud Pattern 3: Velocity Analysis

```cypher
// High-frequency transactions from an account in a short window
MATCH (a:Account)-[r:TRANSACTS]->(:Account)
WHERE r.timestamp >= datetime("2024-01-15T00:00:00")
  AND r.timestamp <= datetime("2024-01-15T23:59:59")
WITH a, count(r) AS txn_count, sum(r.amount) AS total_amount,
     max(r.timestamp) AS last_txn, min(r.timestamp) AS first_txn
WHERE txn_count >= 3   // 3+ transactions in one day = flag
RETURN a.id, a.holder_name, txn_count, total_amount,
       duration.inSeconds(first_txn, last_txn).seconds AS time_window_seconds
ORDER BY txn_count DESC
```

```cypher
// Card testing pattern: many small transactions followed by one large one
MATCH (a:Account)-[r:TRANSACTS]->(:Account)
WITH a, collect(r) AS txns
WHERE size([t IN txns WHERE t.amount < 5]) >= 3  // 3+ micro-transactions
  AND size([t IN txns WHERE t.amount > 1000]) >= 1  // then a large one
RETURN a.id, 
       size([t IN txns WHERE t.amount < 5]) AS micro_txns,
       size([t IN txns WHERE t.amount > 1000]) AS large_txns,
       "CARD_TESTING" AS fraud_pattern
```

---

## Fraud Pattern 4: Account Takeover

```cypher
// Detect device change followed by immediate large transaction
MATCH (a:Account)
MATCH (a)-[r1:ACCESSED_FROM]->(old_device:Device)
MATCH (a)-[r2:ACCESSED_FROM]->(new_device:Device)
WHERE old_device <> new_device
  AND r2.timestamp > r1.timestamp  // device changed
MATCH (a)-[txn:TRANSACTS]->(:Account)
WHERE txn.timestamp > r2.timestamp  // transaction after device change
  AND txn.timestamp < r2.timestamp + duration({hours: 2})  // within 2 hours
RETURN a.id, old_device.fingerprint AS old_device,
       new_device.fingerprint AS new_device,
       txn.amount AS suspicious_amount,
       txn.timestamp AS txn_time,
       "ACCOUNT_TAKEOVER" AS flag
```

---

## Fraud Pattern 5: Network-Level Ring Score

For each account, compute a composite risk score from network position:

```cypher
// Fraud Ring Score: how connected is this account to known-flagged accounts?
MATCH (known_fraud:Account {risk_flag: "fraud"})
MATCH (a:Account)
WHERE a.risk_flag <> "fraud"

OPTIONAL MATCH path = (a)-[:ACCESSED_FROM|REGISTERED_FROM|TRANSACTS*1..3]-(known_fraud)
WITH a, count(DISTINCT path) AS fraud_connections,
     min(length(path)) AS closest_fraud_hop

RETURN a.id, a.holder_name,
       fraud_connections,
       closest_fraud_hop,
       CASE
         WHEN fraud_connections >= 5 AND closest_fraud_hop = 1 THEN "CRITICAL"
         WHEN fraud_connections >= 3 THEN "HIGH"
         WHEN fraud_connections >= 1 AND closest_fraud_hop <= 2 THEN "MEDIUM"
         ELSE "LOW"
       END AS network_risk
ORDER BY fraud_connections DESC
```

---

## Real-Time Fraud Detection Hook

```python
def check_transaction_fraud(from_account: str, to_account: str, amount: float) -> dict:
    """Real-time fraud check before processing a transaction."""
    
    checks = {}
    
    with driver.session() as session:
        
        # Check 1: Is receiving account in a known fraud ring?
        result = session.run("""
            MATCH (target:Account {id: $to})
            OPTIONAL MATCH (target)-[:ACCESSED_FROM]->(d:Device)<-[:ACCESSED_FROM]-(other:Account)
            WHERE other.id <> $to AND other.id <> $from
            RETURN count(DISTINCT other) AS shared_device_accounts
        """, to=to_account, from_=from_account)
        record = result.single()
        checks["shared_device_accounts"] = record["shared_device_accounts"]
        
        # Check 2: Velocity on sender account (last 1 hour)
        result = session.run("""
            MATCH (a:Account {id: $from})-[r:TRANSACTS]->(:Account)
            WHERE r.timestamp >= datetime() - duration({hours: 1})
            RETURN count(r) AS recent_txns, sum(r.amount) AS recent_total
        """, from_=from_account)
        record = result.single()
        checks["recent_txn_count"] = record["recent_txns"]
        checks["recent_txn_total"] = record["recent_total"]
        
        # Check 3: Is this a circular path (layering)?
        result = session.run("""
            MATCH path = (src:Account {id: $from})-[:TRANSACTS*1..4]->(src)
            RETURN count(path) AS circular_paths
            LIMIT 1
        """, from_=from_account)
        record = result.single()
        checks["circular_paths"] = record["circular_paths"] if record else 0
    
    # Risk scoring
    risk_score = 0
    if checks["shared_device_accounts"] >= 3:
        risk_score += 50
    if checks["recent_txn_count"] >= 5:
        risk_score += 30
    if checks["recent_txn_total"] > 10000:
        risk_score += 20
    if amount > 5000 and checks["recent_txn_count"] > 3:
        risk_score += 25
    if checks["circular_paths"] > 0:
        risk_score += 100  # Immediate block
    
    decision = "BLOCK" if risk_score >= 80 else "REVIEW" if risk_score >= 40 else "ALLOW"
    
    return {
        "decision": decision,
        "risk_score": risk_score,
        "checks": checks,
        "transaction": {"from": from_account, "to": to_account, "amount": amount}
    }

# Test
result = check_transaction_fraud("ACC001", "ACC201", 4999.00)
print(f"\nFraud check result: {result}")
```

---

## Exercise

1. Load 1000 fake transactions (mix of 80% legitimate, 20% fraud) using Python + Faker library. Run all 5 fraud patterns — what is the false positive rate?
2. Implement a "first party fraud" detector: accounts that applied with different names but the same address/phone/device combination within 30 days
3. Build a Neo4j periodic query that runs every hour and auto-flags accounts scoring >80 on the network risk score — write the result to a `:FraudAlert` node with timestamp
4. Implement graph-based anomaly detection: for each account, compute the average transaction amount for its "cluster" (same community from Lab 11). Flag accounts transacting 3× above their cluster average.

**You know you got it right when**: the real-time checker correctly identifies ACC201 (the mule) as "BLOCK" when any fraud ring account tries to send it money, based purely on network topology — without any of those accounts being pre-labeled as fraudulent.

---

## Next

→ [[16_RECOMMENDATION_ENGINE]] — Collaborative filtering, content-based filtering, and hybrid recommendation using graph traversal
