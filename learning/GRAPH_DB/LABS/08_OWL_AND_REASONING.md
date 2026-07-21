# Lab 08 — OWL Ontologies + Automated Reasoning

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[07_RDF_AND_SPARQL]] | Next: [[09_TRAVERSAL_ALGORITHMS]]

---

## What You'll Build

An OWL ontology for the threat intelligence domain that can automatically infer: that Sandworm is a StateSponsored actor (from its origin property), that two entities describing "Cozy Bear" and "APT29" are the same entity, and that if a malware exploits a CVE affecting software running on a system, that system is at risk.

---

## What Is OWL?

OWL (Web Ontology Language) is a formal language for defining ontologies with **Description Logic** (DL) semantics. It sits on top of RDF and adds:

- **Class hierarchies with reasoning** — if X is a Mammal and Mammals are Animals, X is automatically an Animal
- **Property restrictions** — "a StateSponsoredActor must have origin = one of {Russia, China, Iran, DPRK, USA}"
- **Cardinality constraints** — "a Person has exactly one date of birth"
- **Equivalence** — "APT29 and CozyBear are the same entity"
- **Disjointness** — "No entity can be both Malware and SoftwareProduct"
- **Automated inference** — a reasoner derives all facts that logically follow

---

## OWL in Python with Owlready2

```python
pip install owlready2
```

```python
from owlready2 import *

# Create the ontology
onto = get_ontology("https://threatintel.example.org/ontology#")

with onto:
    
    # ===== CLASSES =====
    
    class Entity(Thing):
        pass
    
    class ThreatActor(Entity):
        pass
    
    class StateSponsored(ThreatActor):
        """Threat actor backed by a nation state"""
        pass
    
    class CriminalGroup(ThreatActor):
        """Financially motivated threat actor"""
        pass
    
    class HacktivistGroup(ThreatActor):
        """Ideologically motivated threat actor"""
        pass
    
    # Disjoint: no actor can be both StateSponsored and CriminalGroup
    AllDisjoint([StateSponsored, CriminalGroup, HacktivistGroup])
    
    class Malware(Entity):
        pass
    
    class Ransomware(Malware):
        pass
    
    class Backdoor(Malware):
        pass
    
    class C2Framework(Malware):
        pass
    
    class Wiper(Malware):
        pass
    
    class CVE(Entity):
        pass
    
    class CriticalCVE(CVE):
        """CVE with CVSS >= 9.0"""
        pass
    
    class Software(Entity):
        pass
    
    class Technique(Entity):
        pass
    
    class Tactic(Entity):
        pass
    
    class Incident(Entity):
        pass
    
    # ===== OBJECT PROPERTIES =====
    
    class uses(ThreatActor >> Malware):
        """A threat actor uses a malware tool"""
        pass
    
    class exploits(Malware >> CVE):
        """Malware exploits a vulnerability"""
        pass
    
    class affects(CVE >> Software):
        """A CVE affects a software product"""
        pass
    
    class employs(ThreatActor >> Technique):
        """A threat actor employs an ATT&CK technique"""
        pass
    
    class attributed_to(Incident >> ThreatActor):
        """An incident is attributed to a threat actor"""
        pass
    
    class sub_technique_of(Technique >> Technique):
        """Transitive: a technique is a specialisation of another"""
        transitive = True
    
    # ===== DATA PROPERTIES =====
    
    class name(DataProperty, FunctionalProperty):
        """Functional: each entity has exactly one name"""
        range = [str]
    
    class origin(DataProperty, FunctionalProperty):
        """The nation-state or region of origin"""
        domain = [ThreatActor]
        range = [str]
    
    class cvss_score(DataProperty, FunctionalProperty):
        domain = [CVE]
        range = [float]
    
    class patched(DataProperty, FunctionalProperty):
        domain = [CVE]
        range = [bool]
    
    class confidence(DataProperty):
        range = [float]
    
    # ===== RESTRICTIONS (Necessary & Sufficient Conditions) =====
    
    # A StateSponsored actor MUST originate from a state
    # (This is a sufficient condition — if origin is one of these, infer StateSponsored)
    STATE_ORIGINS = ["Russia", "China", "Iran", "DPRK", "North Korea", "USA", "Israel"]
    
    # A CriticalCVE is defined as a CVE with CVSS >= 9.0
    # (Owlready2 doesn't support numeric restrictions directly; use custom rules below)
    
    # ===== INDIVIDUALS (Instances) =====
    
    # Threat Actors
    APT29 = ThreatActor("APT29", name="APT29", origin="Russia")
    CozyBear = ThreatActor("CozyBear", name="Cozy Bear", origin="Russia")
    APT41 = ThreatActor("APT41", name="APT41", origin="China")
    Lazarus = ThreatActor("Lazarus", name="Lazarus Group", origin="DPRK")
    FIN7 = ThreatActor("FIN7", name="FIN7", origin="Unknown")
    
    # Malware
    CobaltStrike = C2Framework("CobaltStrike", name="Cobalt Strike")
    Mimikatz = Malware("Mimikatz", name="Mimikatz")
    WannaCry = Ransomware("WannaCry", name="WannaCry")
    NotPetya = Wiper("NotPetya", name="NotPetya")
    
    # CVEs
    EternalBlue = CVE("CVE_2017_0144", name="CVE-2017-0144", cvss_score=9.3, patched=True)
    Log4Shell = CVE("CVE_2021_44228", name="CVE-2021-44228", cvss_score=10.0, patched=True)
    
    # Software
    WindowsSMB = Software("WindowsSMBv1", name="Windows SMB v1")
    Log4j = Software("ApacheLog4j", name="Apache Log4j")
    
    # Add relationships
    APT29.uses = [CobaltStrike, Mimikatz]
    Lazarus.uses = [WannaCry]
    WannaCry.exploits = [EternalBlue]
    EternalBlue.affects = [WindowsSMB]
    Log4Shell.affects = [Log4j]
    
    # ===== SAME INDIVIDUAL (Entity Resolution) =====
    AllSameIndividuals([APT29, CozyBear])
    # The reasoner will now treat these as the SAME entity
```

---

## Running the Reasoner

```python
from owlready2 import sync_reasoner_pellet, sync_reasoner_hermit

# Sync the reasoner (HermiT is included by default)
with onto:
    sync_reasoner_hermit(infer_property_values=True)

# After reasoning, query inferred facts
print("APT29 is an instance of:")
for cls in APT29.is_a:
    print(f"  - {cls}")

# Check inferred class membership
print(f"\nIs APT29 a StateSponsored? {isinstance(APT29, StateSponsored)}")
# → Would be True if we add sufficient conditions for origin="Russia" → StateSponsored

# Consistency check
print(f"\nOntology is consistent: {onto.world.consistency()}")

# What individuals are inferred to be CriticalCVEs?
print(f"\nCritical CVEs: {list(CriticalCVE.instances())}")
```

---

## SWRL Rules: If-Then Reasoning

SWRL (Semantic Web Rule Language) adds if-then rules that OWL class axioms can't express (like numeric comparisons):

```python
# Using owlready2 SWRL rules
with onto:
    # Rule: If a ThreatActor's origin is Russia, China, DPRK, or Iran → StateSponsored
    rule1 = Imp()
    rule1.set_as_rule(
        "ThreatActor(?a) ^ origin(?a, ?o) ^ "
        "swrlb:memberOf(?o, \"Russia\", \"China\", \"DPRK\", \"Iran\") "
        "-> StateSponsored(?a)"
    )
    
    # Rule: If a CVE has cvss_score >= 9.0 → CriticalCVE
    rule2 = Imp()
    rule2.set_as_rule(
        "CVE(?c) ^ cvss_score(?c, ?s) ^ swrlb:greaterThanOrEqual(?s, 9.0) "
        "-> CriticalCVE(?c)"
    )
    
    # Rule: Threat propagation — if actor uses malware that exploits CVE affecting software,
    # then actor threatens software (inferred relationship)
    rule3 = Imp()
    rule3.set_as_rule(
        "ThreatActor(?a) ^ uses(?a, ?m) ^ exploits(?m, ?c) ^ affects(?c, ?s) "
        "-> threatens(?a, ?s)"
    )

# Run reasoner with rules
sync_reasoner_pellet(infer_property_values=True, infer_data_property_values=True)

# Now check inferred relationships
print(f"\nAPT29 threatens: {APT29.threatens}")
print(f"\nLazarus is StateSponsored: {isinstance(Lazarus, StateSponsored)}")
print(f"\nLog4Shell is CriticalCVE: {isinstance(Log4Shell, CriticalCVE)}")
```

---

## OWL Profiles: How Much Logic You Need

OWL has profiles with different complexity/capability trade-offs:

| Profile | Expressivity | Reasoning Complexity | Use Case |
|---|---|---|---|
| OWL Lite | Low | Polynomial | Simple hierarchies only |
| OWL DL | High | ExpTime-complete | Most enterprise ontologies |
| OWL Full | Unrestricted | Undecidable | Research, no guarantee of terminaton |
| OWL EL | Subclass chains | Polynomial | Large biomedical ontologies (SNOMED) |
| OWL RL | Rules-based | Polynomial | Rule systems, query optimization |
| OWL QL | Query-based | NLogspace | Database-backed ontologies |

For most knowledge graph applications: **OWL DL** (default in Owlready2).

---

## Real-World Ontologies to Study

| Ontology | Domain | Size | URL |
|---|---|---|---|
| SNOMED CT | Clinical medicine | 350,000 concepts | snomed.org |
| Gene Ontology | Biology | 44,000 terms | geneontology.org |
| MITRE ATT&CK | Cybersecurity | ~600 techniques | attack.mitre.org |
| schema.org | General web data | 800+ types | schema.org |
| FIBO | Financial industry | 15,000 concepts | spec.edmcouncil.org/fibo |
| Good Relations | E-commerce | 40 classes | purl.org/goodrelations |
| DBpedia Ontology | Wikipedia | 685 classes | dbpedia.org |

---

## Exercise

1. Add sufficient conditions to the OWL ontology so that an entity with `origin = "Russia"` is automatically classified as `StateSponsored`
2. Add the SWRL rule for `threatens` and run the reasoner — then write a SPARQL query on the reasoned ontology to find all (actor, software) pairs
3. Test consistency: add an individual `X` that is both `StateSponsored` and `CriminalGroup` — the reasoner should report the ontology as inconsistent
4. Design a healthcare OWL ontology: Patient, Doctor, Disease, Drug, Treatment. Add rules that infer: if a patient has Disease D and takes Drug A which contradicts Drug B, and patient also takes Drug B → flag as MedicationConflict. Run the reasoner on 3 test patients.

**You know you got it right when**: the reasoner catches the medication conflict in exercise 4 WITHOUT you explicitly writing `MedicationConflict(patient3)` — the inference engine derives it.

---

## Next

→ [[09_TRAVERSAL_ALGORITHMS]] — BFS, DFS, Dijkstra, and A*: how graph traversal algorithms work and how to run them in Cypher and Python
