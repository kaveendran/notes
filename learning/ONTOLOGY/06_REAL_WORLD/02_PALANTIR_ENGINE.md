# Palantir-Style Ontology Engines

> Palantir Foundry's Ontology is the most influential enterprise KG architecture.
> Understanding it will teach you how production ontology systems actually work.

---

## 1. What Palantir's Ontology Layer Actually Does

Palantir Foundry is not just a data lake. Its **Ontology Layer** sits above the data and:

1. **Maps** raw data sources → typed objects (people, vehicles, incidents)
2. **Links** objects with formal relationships
3. **Provides** a unified API regardless of underlying data format
4. **Enforces** access control at the object level
5. **Tracks** lineage — every object knows its data provenance
6. **Enables** code-free analysis via semantic queries

```
Raw Data Sources              Ontology Layer           Applications
────────────────              ──────────────           ────────────
Postgres (HR data)    →       Employee Object          Workforce Analytics
Kafka (events)        →  →    Transaction Object  →    Fraud Detection
CSV (assets)          →       Asset Object             Asset Management
API (IoT sensors)     →       SensorReading Object     Operations Dashboard
```

---

## 2. The Object-Link-Action Model

Palantir structures the ontology around three primitives:

### Objects
Typed entities with properties. Similar to OWL individuals.

```
Object Type: Employee
Properties:
  - employeeId (string, primary key)
  - name (string)
  - department (string)
  - hireDate (date)
  - salary (numeric)
Backed By: HR_DATABASE.employees table
```

### Links
Typed, directed relationships between objects.

```
Link Type: manages
From:   Employee
To:     Employee  
Cardinality: one-to-many
Backed By: HR_DATABASE.org_chart.manager_id = HR_DATABASE.employees.id
```

### Actions
Ontology-layer operations that modify objects with full audit trail.

```
Action: transfer_employee
Parameters:
  - employee: Employee (target)
  - new_department: string
  - effective_date: date
Side Effects:
  - Updates Employee.department
  - Creates AuditLog entry
  - Triggers notification workflow
Access Control: HR_ADMIN role required
```

---

## 3. Architecture Decomposition

```
┌─────────────────────────────────────────────────────┐
│                  APPLICATION LAYER                   │
│          (Dashboards, AIP, Code Workbooks)           │
└──────────────────────┬──────────────────────────────┘
                       │ Object API / GraphQL
┌──────────────────────▼──────────────────────────────┐
│               ONTOLOGY SERVICE                       │
│   Object Resolution │ Link Traversal │ Action Engine │
│   Access Control   │ Caching        │ Audit Trail   │
└──────────────────────┬──────────────────────────────┘
                       │ Dataset/Pipeline queries
┌──────────────────────▼──────────────────────────────┐
│              DATASET LAYER (Foundry)                 │
│      Spark-based transforms │ Data pipelines        │
│      Bronze/Silver/Gold data tiers                  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│               RAW DATA SOURCES                       │
│   S3, Postgres, Kafka, APIs, CSVs, REST services    │
└─────────────────────────────────────────────────────┘
```

---

## 4. Key Technical Mechanisms

### Object Resolution (Backing Logic)
Each Object Type maps to a dataset via a "backing dataset" definition.

```python
# Simplified Palantir-like object resolver

class ObjectType:
    def __init__(self, name: str, properties: dict, backing_query: str):
        self.name = name
        self.properties = properties
        self.backing_query = backing_query  # SPARQL or SQL

class Employee(ObjectType):
    def __init__(self):
        super().__init__(
            name="Employee",
            properties={
                "employeeId": "string",
                "name": "string",
                "department": "string",
                "hireDate": "date"
            },
            backing_query="""
                SELECT employee_id, full_name, dept, hire_date
                FROM hr.employees
                WHERE is_active = true
            """
        )
```

### Link Resolution
```python
class LinkType:
    def __init__(self, name, from_type, to_type, 
                 from_property, to_property):
        self.name = name
        self.from_type = from_type
        self.to_type = to_type
        # Foreign key / relationship definition
        self.from_property = from_property
        self.to_property = to_property

manages_link = LinkType(
    name="manages",
    from_type="Employee",
    to_type="Employee",
    from_property="managerId",
    to_property="employeeId"
)
```

### Access Control (Row-level on Ontology)
```python
# Each object is filtered by user's permissions
# User sees only objects they're authorized to view

class ObjectQuery:
    def resolve_objects(self, object_type: str, user: User) -> list:
        base_query = self.get_backing_query(object_type)
        
        # Apply access control at query time
        access_filter = self.get_access_filter(object_type, user)
        
        filtered_query = f"""
            WITH base AS ({base_query})
            SELECT * FROM base
            WHERE {access_filter}
        """
        
        return self.execute(filtered_query)
    
    def get_access_filter(self, object_type: str, user: User) -> str:
        # Row-level security based on user roles and object markings
        if user.has_role("ADMIN"):
            return "1=1"
        elif object_type == "Employee":
            return f"department IN ({','.join(user.allowed_departments)})"
        return "1=0"  # deny by default
```

---

## 5. Build Your Own Palantir-Style Engine

This is the architecture for the final project. Here's the full design:

```
┌─────────────────────────────────────────────────────┐
│                  REST API (FastAPI)                  │
│  GET /objects/{type}                                 │
│  GET /objects/{type}/{id}                            │
│  GET /objects/{type}/{id}/links/{linkType}           │
│  POST /actions/{actionType}                          │
│  GET /query (SPARQL passthrough)                     │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              ONTOLOGY ENGINE CORE                    │
│                                                      │
│  OntologyRegistry    ObjectResolver    ActionEngine  │
│  LinkTraverser       ReasoningEngine   AuditLogger   │
│  AccessController    CacheLayer        SearchIndex   │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                  STORAGE LAYER                       │
│  Triple Store (Fuseki)  │  PostgreSQL (relational)   │
│  Elasticsearch (search) │  Redis (cache)             │
└─────────────────────────────────────────────────────┘
```

---

## 6. Palantir AIP (AI Platform) Ontology Integration

Palantir AIP grounds LLMs directly in the ontology:

```python
# This is how Palantir AIP works conceptually:
# The LLM can "call" ontology functions as tools

TOOLS = [
    {
        "name": "get_object",
        "description": "Get an ontology object by type and ID",
        "input_schema": {
            "type": "object",
            "properties": {
                "object_type": {"type": "string"},
                "object_id": {"type": "string"}
            }
        }
    },
    {
        "name": "traverse_link",
        "description": "Follow a link from an object to related objects",
        "input_schema": {
            "type": "object",
            "properties": {
                "from_id": {"type": "string"},
                "link_type": {"type": "string"}
            }
        }
    },
    {
        "name": "execute_action",
        "description": "Execute an ontology action",
        "input_schema": {
            "type": "object",
            "properties": {
                "action_type": {"type": "string"},
                "parameters": {"type": "object"}
            }
        }
    }
]

# The LLM reasons about the ontology and calls these tools
# to take real actions on enterprise data — with full audit trail
```

---

## 7. Audit Trail and Lineage

This is what separates enterprise ontology engines from toy KGs.

```python
from dataclasses import dataclass
from datetime import datetime
import uuid

@dataclass
class AuditEntry:
    entry_id: str
    timestamp: datetime
    user_id: str
    action_type: str          # CREATE, UPDATE, DELETE, READ
    object_type: str
    object_id: str
    old_value: dict | None
    new_value: dict | None
    source_system: str        # Where did this change originate?
    rationale: str | None     # Why was this change made?

class AuditLogger:
    def __init__(self, db):
        self.db = db
    
    def log(self, user_id, action_type, object_type, object_id,
            old_value=None, new_value=None, rationale=None):
        entry = AuditEntry(
            entry_id=str(uuid.uuid4()),
            timestamp=datetime.utcnow(),
            user_id=user_id,
            action_type=action_type,
            object_type=object_type,
            object_id=object_id,
            old_value=old_value,
            new_value=new_value,
            source_system="ontology_engine",
            rationale=rationale
        )
        self.db.insert("audit_log", entry.__dict__)
        return entry
```

---

## 8. How Microsoft Fabric / Azure Digital Twins Does It

Azure Digital Twins uses DTDL (Digital Twins Definition Language) with:
- **Ontology layer**: DTDL models define types
- **Instance layer**: Azure DT service stores instances  
- **Query layer**: Azure DT Query Language (SQL-like)
- **Event layer**: EventGrid for state change events

```python
# Azure Digital Twins SDK
from azure.digitaltwins.core import DigitalTwinsClient
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential()
client = DigitalTwinsClient(
    "https://myinstance.api.wus2.digitaltwins.azure.net",
    credential
)

# Create a twin instance
twin = {
    "$metadata": {"$model": "dtmi:example:CentrifugalPump;1"},
    "status": "running",
    "flowRate": 45.2
}
client.upsert_digital_twin("pump_001", twin)

# Query
results = client.query_twins(
    "SELECT * FROM DIGITALTWINS T WHERE T.status = 'fault'"
)
```

---

## Key Takeaways

1. Palantir Ontology = Object types + Links + Actions over raw data
2. The key insight: the ontology is a **semantic layer**, not a storage layer
3. Access control lives in the ontology layer — not in the database
4. Audit trail is first-class — every change is logged with provenance
5. AIP pattern: LLM + ontology tools = grounded enterprise AI agent
6. Build this yourself: FastAPI + Fuseki + PostgreSQL + Redis = your own Foundry
