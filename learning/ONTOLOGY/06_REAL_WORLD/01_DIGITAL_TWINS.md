# Digital Twins and Ontology

> A digital twin without an ontology is just a database.
> An ontology-backed digital twin can reason about the physical world.

---

## 1. What is a Digital Twin?

A **Digital Twin** is a continuously synchronized virtual representation of a physical entity.

```
Physical World          Digital Twin
─────────────          ────────────
Sensors → data    →    Ontology model
State changes     →    Instance updates
Events            →    Event axioms
Controls ←        ←    Inference-driven commands
```

The ontology provides:
- **Schema**: what types of entities exist (pumps, sensors, machines)
- **Relationships**: how they're connected (pump feeds pipe, pipe connects to valve)
- **Constraints**: what configurations are valid
- **Reasoning**: detect anomalies, predict failures, optimize

---

## 2. Industry Ontology Standards for Digital Twins

### SOSA/SSN (Sensors, Observations, Samplings, Actuators)
W3C standard for IoT and sensor data.

```turtle
@prefix sosa: <http://www.w3.org/ns/sosa/> .
@prefix ssn:  <http://www.w3.org/ns/ssn/> .

# Sensor
ex:TempSensor_01 a sosa:Sensor ;
    rdfs:label "Temperature Sensor 01" ;
    sosa:observes ex:Temperature ;
    ssn:hasProperty ex:OperatingRange .

# Observation
ex:Obs_001 a sosa:Observation ;
    sosa:madeBySensor ex:TempSensor_01 ;
    sosa:hasResult ex:Result_001 ;
    sosa:resultTime "2026-04-05T10:00:00Z"^^xsd:dateTime ;
    sosa:observedProperty ex:Temperature .

ex:Result_001 a sosa:Result ;
    qudt:numericValue "72.5"^^xsd:double ;
    qudt:unit qudt:DegreeFahrenheit .
```

### BRICK Schema (Buildings)
Ontology for commercial buildings.

```turtle
@prefix brick: <https://brickschema.org/schema/Brick#> .

# Building model
ex:building1 a brick:Building ;
    brick:hasLocation ex:floor1 .

ex:floor1 a brick:Floor ;
    brick:hasPart ex:hvac_zone_1 .

ex:hvac_zone_1 a brick:HVAC_Zone ;
    brick:hasPart ex:ahu_1 .

ex:ahu_1 a brick:AHU ;
    brick:feeds ex:vav_1 ;
    brick:hasPoint ex:supply_air_temp_sensor .

ex:supply_air_temp_sensor a brick:Supply_Air_Temperature_Sensor ;
    brick:isPointOf ex:ahu_1 .
```

### IFC (Industry Foundation Classes)
International standard for Building Information Modeling (BIM).
Used in architecture, construction, facilities management.

### DTDL (Digital Twins Definition Language)
Microsoft Azure Digital Twins format.

```json
{
  "@context": "dtmi:dtdl:context;3",
  "@id": "dtmi:example:CentrifugalPump;1",
  "@type": "Interface",
  "displayName": "Centrifugal Pump",
  "contents": [
    {
      "@type": "Property",
      "name": "status",
      "schema": {
        "@type": "Enum",
        "valueSchema": "string",
        "enumValues": [
          {"name": "running", "enumValue": "running"},
          {"name": "stopped", "enumValue": "stopped"},
          {"name": "fault", "enumValue": "fault"}
        ]
      }
    },
    {
      "@type": "Telemetry",
      "name": "flowRate",
      "schema": "double",
      "unit": "litrePerSecond"
    },
    {
      "@type": "Relationship",
      "name": "feedsPipe",
      "target": "dtmi:example:Pipe;1"
    }
  ]
}
```

---

## 3. Manufacturing Digital Twin — Full Ontology

```turtle
@prefix mfg: <http://example.org/manufacturing#> .
@prefix sosa: <http://www.w3.org/ns/sosa/> .
@prefix time: <http://www.w3.org/2006/time#> .

### Classes
mfg:PhysicalAsset a owl:Class .

mfg:Machine a owl:Class ;
    rdfs:subClassOf mfg:PhysicalAsset .

mfg:Pump a owl:Class ;
    rdfs:subClassOf mfg:Machine ;
    rdfs:subClassOf [
        a owl:Restriction ;
        owl:onProperty mfg:hasFlowRate ;
        owl:someValuesFrom xsd:double
    ] .

mfg:Sensor a owl:Class ;
    rdfs:subClassOf mfg:PhysicalAsset .

mfg:PressureSensor a owl:Class ;
    rdfs:subClassOf mfg:Sensor .

mfg:TemperatureSensor a owl:Class ;
    rdfs:subClassOf mfg:Sensor .

### Operational States
mfg:OperationalState a owl:Class .
mfg:Running a owl:Class ; rdfs:subClassOf mfg:OperationalState .
mfg:Stopped a owl:Class ; rdfs:subClassOf mfg:OperationalState .
mfg:Faulted a owl:Class ; rdfs:subClassOf mfg:OperationalState .

[] a owl:AllDisjointClasses ;
    owl:members ( mfg:Running mfg:Stopped mfg:Faulted ) .

### Properties
mfg:feeds a owl:ObjectProperty ;
    a owl:TransitiveProperty ;    # if A feeds B, B feeds C → A feeds C
    rdfs:domain mfg:Machine ;
    rdfs:range mfg:Machine .

mfg:monitors a owl:ObjectProperty ;
    rdfs:domain mfg:Sensor ;
    rdfs:range mfg:Machine .

mfg:hasState a owl:ObjectProperty ;
    a owl:FunctionalProperty ;    # only one state at a time
    rdfs:domain mfg:Machine ;
    rdfs:range mfg:OperationalState .

mfg:hasFlowRate a owl:DatatypeProperty ;
    rdfs:domain mfg:Pump ;
    rdfs:range xsd:double .

mfg:hasTemperature a owl:DatatypeProperty ;
    rdfs:domain mfg:PhysicalAsset ;
    rdfs:range xsd:double .

mfg:lastMaintenanceDate a owl:DatatypeProperty ;
    rdfs:domain mfg:Machine ;
    rdfs:range xsd:dateTime .

### Fault Detection Rule (using SWRL)
# If a machine has temperature > 95°C, it is Overheating
# SWRL: Machine(?m) ∧ hasTemperature(?m, ?t) ∧ swrlb:greaterThan(?t, 95.0) → Faulted(?m)
```

---

## 4. Real-Time IoT + Ontology Pipeline

```python
import asyncio
import json
from datetime import datetime
from rdflib import Graph, Namespace, RDF, XSD, Literal, URIRef
from owlrl import DeductiveClosure, OWLRL_Semantics
import paho.mqtt.client as mqtt

MFG = Namespace("http://example.org/manufacturing#")
SOSA = Namespace("http://www.w3.org/ns/sosa/")

class DigitalTwinOntologyEngine:
    def __init__(self, ontology_path: str, fuseki_endpoint: str):
        # Load base ontology
        self.base_graph = Graph()
        self.base_graph.parse(ontology_path, format="turtle")
        
        # Live state graph
        self.state_graph = Graph()
        self.fuseki = fuseki_endpoint
        
    def ingest_sensor_reading(self, sensor_id: str, value: float, 
                               timestamp: datetime, property_type: str):
        """Convert raw sensor reading to RDF observation"""
        
        obs_uri = URIRef(f"{MFG}obs_{sensor_id}_{int(timestamp.timestamp())}")
        sensor_uri = URIRef(f"{MFG}{sensor_id}")
        result_uri = URIRef(f"{obs_uri}_result")
        
        # Create SOSA observation
        self.state_graph.add((obs_uri, RDF.type, SOSA.Observation))
        self.state_graph.add((obs_uri, SOSA.madeBySensor, sensor_uri))
        self.state_graph.add((obs_uri, SOSA.resultTime, 
                               Literal(timestamp.isoformat(), datatype=XSD.dateTime)))
        self.state_graph.add((obs_uri, SOSA.hasResult, result_uri))
        self.state_graph.add((result_uri, MFG.value, 
                               Literal(value, datatype=XSD.double)))
        
        # Update machine state
        machine_uri = self._get_monitored_machine(sensor_uri)
        if machine_uri and property_type == "temperature":
            self._update_machine_temperature(machine_uri, value)
        
        # Run inference
        return self.run_inference()
    
    def run_inference(self) -> list[str]:
        """Merge base + state graphs, run OWL-RL, detect anomalies"""
        
        combined = Graph()
        combined += self.base_graph
        combined += self.state_graph
        
        # Add fault detection rules as OWL axioms
        self._add_fault_rules(combined)
        
        # Expand with OWL-RL
        DeductiveClosure(OWLRL_Semantics).expand(combined)
        
        # Detect newly faulted machines
        faulted = list(combined.subjects(RDF.type, MFG.Faulted))
        alerts = []
        
        for machine in faulted:
            alert = {
                "machine": str(machine),
                "state": "FAULTED",
                "timestamp": datetime.now().isoformat()
            }
            alerts.append(alert)
        
        return alerts
    
    def _add_fault_rules(self, graph: Graph):
        """Add OWL class expressions for fault detection"""
        # OverheatedMachine = Machine that hasTemperature > 95.0
        # In practice, you'd generate these as OWL restrictions
        # or use SWRL rules
        pass
    
    def _get_monitored_machine(self, sensor_uri: URIRef):
        for _, _, machine in self.state_graph.triples((sensor_uri, MFG.monitors, None)):
            return machine
        return None
    
    def _update_machine_temperature(self, machine_uri: URIRef, temp: float):
        # Remove old temperature
        self.state_graph.remove((machine_uri, MFG.hasTemperature, None))
        # Add new
        self.state_graph.add((machine_uri, MFG.hasTemperature, 
                               Literal(temp, datatype=XSD.double)))
        
        # Rule: if temp > 95, machine is Faulted
        if temp > 95.0:
            self.state_graph.remove((machine_uri, MFG.hasState, None))
            self.state_graph.add((machine_uri, MFG.hasState, MFG.Faulted))


# MQTT integration for real-time IoT data
engine = DigitalTwinOntologyEngine("manufacturing.ttl", "http://localhost:3030")

def on_message(client, userdata, msg):
    data = json.loads(msg.payload)
    alerts = engine.ingest_sensor_reading(
        sensor_id=data["sensor_id"],
        value=data["value"],
        timestamp=datetime.fromisoformat(data["timestamp"]),
        property_type=data["type"]
    )
    if alerts:
        print(f"ALERTS: {alerts}")

mqtt_client = mqtt.Client()
mqtt_client.on_message = on_message
mqtt_client.connect("localhost", 1883)
mqtt_client.subscribe("factory/sensors/#")
mqtt_client.loop_forever()
```

---

## 5. Digital Twin Query Examples

```sparql
# Which machines are currently faulted?
SELECT ?machine ?temp
WHERE {
    ?machine a mfg:Machine ;
             mfg:hasState mfg:Faulted ;
             mfg:hasTemperature ?temp .
}

# What downstream machines will be affected by pump_01 fault?
SELECT ?affected
WHERE {
    mfg:pump_01 mfg:feeds+ ?affected .  # transitive feeds
}

# Machines overdue for maintenance (> 180 days ago)
SELECT ?machine ?lastMaint
WHERE {
    ?machine a mfg:Machine ;
             mfg:lastMaintenanceDate ?lastMaint .
    FILTER(
        NOW() - ?lastMaint > "P180D"^^xsd:duration
    )
}
```

---

## Key Takeaways

1. Digital twins need ontologies for formal semantics — otherwise it's just a dashboard
2. SOSA/SSN is the standard for sensor observations
3. BRICK is the standard for building systems
4. OWL transitivity on `feeds` automatically handles downstream impact analysis
5. Real-time IoT → RDF conversion → OWL-RL inference → alerts is the production pattern
