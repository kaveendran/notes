# Lab 07 — Digital Twins with SOSA/SSN

> Model a real-world system as an ontology-driven digital twin. Sensor data flows in as RDF, OWL inference fires alerts, the state is queryable.

---

## Lab 10.1 — Model a Manufacturing Floor in SOSA/SSN

### The Domain

```
Factory floor with:
- 3 Machines (CNC_Mill_01, Lathe_01, Conveyor_01)
- Sensors: Temperature, Vibration, PowerConsumption per machine
- Observations arrive every 5 seconds
- Rules: temp > 80°C → OverheatAlert; vibration > 5g → VibrationAlert
```

### Step 1: Define the SOSA/SSN ontology extension

```turtle
# factory_ontology.ttl
@prefix sosa: <http://www.w3.org/ns/sosa/> .
@prefix ssn:  <http://www.w3.org/ns/ssn/> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix fac:  <http://example.org/factory#> .

<http://example.org/factory>
    a owl:Ontology ;
    owl:imports <http://www.w3.org/ns/sosa/> .

# Machine classes
fac:Machine a owl:Class ;
    rdfs:subClassOf sosa:FeatureOfInterest .

fac:CNCMachine rdfs:subClassOf fac:Machine .
fac:Lathe rdfs:subClassOf fac:Machine .
fac:Conveyor rdfs:subClassOf fac:Machine .

# Observable properties
fac:Temperature a owl:Class ;
    rdfs:subClassOf sosa:ObservableProperty .

fac:Vibration a owl:Class ;
    rdfs:subClassOf sosa:ObservableProperty .

fac:PowerConsumption a owl:Class ;
    rdfs:subClassOf sosa:ObservableProperty .

# Alert classes
fac:Alert a owl:Class .
fac:OverheatAlert rdfs:subClassOf fac:Alert .
fac:VibrationAlert rdfs:subClassOf fac:Alert .

# Alert properties
fac:triggeredBy a owl:ObjectProperty ;
    rdfs:domain fac:Alert ;
    rdfs:range sosa:Observation .

fac:affectsMachine a owl:ObjectProperty ;
    rdfs:domain fac:Alert ;
    rdfs:range fac:Machine .

# Machine instances
fac:cnc_mill_01 a fac:CNCMachine ;
    rdfs:label "CNC Mill 01" .

fac:lathe_01 a fac:Lathe ;
    rdfs:label "Lathe 01" .

fac:conveyor_01 a fac:Conveyor ;
    rdfs:label "Conveyor 01" .

# Observable property instances per machine
fac:cnc_temp a fac:Temperature ;
    sosa:isObservedBy fac:temp_sensor_cnc ;
    ssn:isPropertyOf fac:cnc_mill_01 .

fac:cnc_vibration a fac:Vibration ;
    ssn:isPropertyOf fac:cnc_mill_01 .
```

### Step 2: IoT Simulator

```python
import random
import time
from datetime import datetime, timezone
from rdflib import Graph, Namespace, RDF, Literal, URIRef, BNode
from rdflib.namespace import XSD

SOSA = Namespace("http://www.w3.org/ns/sosa/")
SSN  = Namespace("http://www.w3.org/ns/ssn/")
FAC  = Namespace("http://example.org/factory#")

MACHINES = ["cnc_mill_01", "lathe_01", "conveyor_01"]

def simulate_sensor_reading(machine_id: str, timestamp: str) -> dict:
    """Simulate realistic sensor readings with occasional anomalies."""
    base_temp = {"cnc_mill_01": 65, "lathe_01": 55, "conveyor_01": 40}
    spike = random.random() < 0.05  # 5% chance of anomaly

    return {
        "machine": machine_id,
        "timestamp": timestamp,
        "temperature": base_temp[machine_id] + random.uniform(-5, 5) + (25 if spike else 0),
        "vibration": random.uniform(0.5, 2.0) + (4.5 if spike else 0),
        "power_kw": random.uniform(5, 15),
    }

def reading_to_rdf(reading: dict, obs_counter: int) -> Graph:
    g = Graph()
    g.bind("sosa", SOSA)
    g.bind("fac", FAC)

    ts = Literal(reading["timestamp"], datatype=XSD.dateTime)
    machine_uri = FAC[reading["machine"]]

    for sensor_type, value, unit in [
        ("temperature", reading["temperature"], "Celsius"),
        ("vibration",   reading["vibration"],   "g"),
        ("power",       reading["power_kw"],    "kW"),
    ]:
        obs_uri = FAC[f"obs_{obs_counter}_{sensor_type}"]
        result_uri = FAC[f"result_{obs_counter}_{sensor_type}"]

        g.add((obs_uri, RDF.type, SOSA.Observation))
        g.add((obs_uri, SOSA.hasFeatureOfInterest, machine_uri))
        g.add((obs_uri, SOSA.resultTime, ts))
        g.add((obs_uri, SOSA.hasSimpleResult,
               Literal(round(value, 2), datatype=XSD.decimal)))
        g.add((obs_uri, SOSA.observedProperty,
               FAC[f"{reading['machine']}_{sensor_type}"]))

    return g

# Run simulation (10 readings)
full_graph = Graph()
full_graph.bind("sosa", SOSA)
full_graph.bind("fac", FAC)
full_graph.parse("factory_ontology.ttl", format="turtle")

for i in range(10):
    machine = random.choice(MACHINES)
    ts = datetime.now(timezone.utc).isoformat()
    reading = simulate_sensor_reading(machine, ts)
    obs_graph = reading_to_rdf(reading, i)
    full_graph += obs_graph
    print(f"[{ts}] {machine}: temp={reading['temperature']:.1f}°C, "
          f"vib={reading['vibration']:.2f}g, power={reading['power_kw']:.1f}kW")
    time.sleep(0.5)

full_graph.serialize("factory_state.ttl", format="turtle")
print(f"\nTotal triples: {len(full_graph)}")
```

---

## Lab 10.2 — OWL Inference for Alerts

```python
from rdflib import Graph, Namespace, RDF, Literal, URIRef
from rdflib.namespace import XSD
from owlrl import DeductiveClosure, OWLRL_Semantics
from SPARQLWrapper import SPARQLWrapper, JSON, POST

FAC = Namespace("http://example.org/factory#")
SOSA = Namespace("http://www.w3.org/ns/sosa/")

def check_and_create_alerts(graph: Graph) -> list[dict]:
    """Query graph for threshold violations and create Alert triples."""
    alerts = []

    # SPARQL to find overheat observations
    result = graph.query("""
        PREFIX sosa: <http://www.w3.org/ns/sosa/>
        PREFIX fac: <http://example.org/factory#>
        PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

        SELECT ?obs ?machine ?value ?ts WHERE {
            ?obs a sosa:Observation ;
                 sosa:hasFeatureOfInterest ?machine ;
                 sosa:resultTime ?ts ;
                 sosa:hasSimpleResult ?value ;
                 sosa:observedProperty ?prop .
            FILTER(CONTAINS(STR(?prop), "temperature"))
            FILTER(xsd:decimal(?value) > 80)
        }
    """)

    for row in result:
        alert_uri = FAC[f"alert_overheat_{hash(str(row.obs)) % 10000}"]
        graph.add((alert_uri, RDF.type, FAC.OverheatAlert))
        graph.add((alert_uri, FAC.triggeredBy, row.obs))
        graph.add((alert_uri, FAC.affectsMachine, row.machine))
        graph.add((alert_uri, FAC.observedValue,
                   Literal(row.value, datatype=XSD.decimal)))
        alerts.append({
            "type": "OverheatAlert",
            "machine": str(row.machine).split("#")[-1],
            "value": float(str(row.value)),
            "timestamp": str(row.ts),
        })

    # Check vibration threshold
    result = graph.query("""
        PREFIX sosa: <http://www.w3.org/ns/sosa/>
        PREFIX fac: <http://example.org/factory#>

        SELECT ?obs ?machine ?value WHERE {
            ?obs a sosa:Observation ;
                 sosa:hasFeatureOfInterest ?machine ;
                 sosa:hasSimpleResult ?value ;
                 sosa:observedProperty ?prop .
            FILTER(CONTAINS(STR(?prop), "vibration"))
            FILTER(xsd:decimal(?value) > 5.0)
        }
    """)

    for row in result:
        alert_uri = FAC[f"alert_vibration_{hash(str(row.obs)) % 10000}"]
        graph.add((alert_uri, RDF.type, FAC.VibrationAlert))
        graph.add((alert_uri, FAC.triggeredBy, row.obs))
        graph.add((alert_uri, FAC.affectsMachine, row.machine))
        alerts.append({
            "type": "VibrationAlert",
            "machine": str(row.machine).split("#")[-1],
            "value": float(str(row.value)),
        })

    return alerts

# Load state and check
g = Graph()
g.parse("factory_state.ttl", format="turtle")

alerts = check_and_create_alerts(g)
if alerts:
    print(f"\n🚨 {len(alerts)} alerts generated:")
    for a in alerts:
        print(f"  [{a['type']}] machine={a['machine']}, value={a.get('value', 'N/A'):.2f}")
else:
    print("\nNo alerts — all systems nominal")

# Save updated state with alerts
g.serialize("factory_state_with_alerts.ttl", format="turtle")
```

---

## Lab 10.3 — Streaming Digital Twin (Continuous Loop)

```python
import time
import random
from datetime import datetime, timezone
from rdflib import Graph, Namespace, RDF, Literal
from rdflib.namespace import XSD
from SPARQLWrapper import SPARQLWrapper, JSON, POST
import requests

FAC = Namespace("http://example.org/factory#")
SOSA = Namespace("http://www.w3.org/ns/sosa/")
FUSEKI = "http://localhost:3030"
DB = "factory_twin"

# Init dataset
requests.post(f"{FUSEKI}/$/datasets", auth=("admin", "admin"),
              data={"dbName": DB, "dbType": "tdb2"})

# Load base ontology
with open("factory_ontology.ttl") as f:
    requests.post(f"{FUSEKI}/{DB}/data",
                  data=f.read().encode(),
                  headers={"Content-Type": "text/turtle"})

def push_reading_to_store(reading: dict, counter: int):
    g = reading_to_rdf(reading, counter)
    ttl = g.serialize(format="turtle")
    requests.post(f"{FUSEKI}/{DB}/data",
                  data=ttl.encode(),
                  headers={"Content-Type": "text/turtle"})

def query_current_state() -> dict:
    sparql = SPARQLWrapper(f"{FUSEKI}/{DB}/sparql")
    sparql.setReturnFormat(JSON)

    # Latest readings per machine
    sparql.setQuery("""
        PREFIX sosa: <http://www.w3.org/ns/sosa/>
        PREFIX fac: <http://example.org/factory#>

        SELECT ?machine (MAX(?ts) AS ?latest) (AVG(xsd:decimal(?val)) AS ?avgTemp) WHERE {
            ?obs a sosa:Observation ;
                 sosa:hasFeatureOfInterest ?machine ;
                 sosa:resultTime ?ts ;
                 sosa:hasSimpleResult ?val ;
                 sosa:observedProperty ?prop .
            FILTER(CONTAINS(STR(?prop), "temperature"))
        }
        GROUP BY ?machine
        ORDER BY ?machine
    """)
    return sparql.query().convert()["results"]["bindings"]

# Run for 30 iterations
print("Starting digital twin simulation...")
MACHINES = ["cnc_mill_01", "lathe_01", "conveyor_01"]

for i in range(30):
    machine = MACHINES[i % 3]
    ts = datetime.now(timezone.utc).isoformat()
    reading = simulate_sensor_reading(machine, ts)

    push_reading_to_store(reading, i)

    if reading["temperature"] > 80:
        print(f"[{i:3d}] 🔥 OVERHEAT: {machine} temp={reading['temperature']:.1f}°C")
    elif reading["vibration"] > 5.0:
        print(f"[{i:3d}] ⚠️  VIBRATION: {machine} vib={reading['vibration']:.2f}g")
    else:
        print(f"[{i:3d}] ✓  {machine}: temp={reading['temperature']:.1f}°C")

    time.sleep(0.3)

# Final state query
print("\nFinal state (avg temperatures per machine):")
state = query_current_state()
for row in state:
    machine = row["machine"]["value"].split("#")[-1]
    avg_temp = float(row.get("avgTemp", {}).get("value", 0))
    latest = row["latest"]["value"]
    print(f"  {machine}: avg_temp={avg_temp:.1f}°C (last: {latest[:19]})")
```
