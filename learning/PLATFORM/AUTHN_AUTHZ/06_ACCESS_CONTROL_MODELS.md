# Access Control Models — RBAC, ABAC, ReBAC

> **The fundamental question access control answers:** Given a subject, an action, and a resource — under what conditions is the action permitted? Each model answers this differently, with different expressiveness and different maintenance costs.

---

## Model Taxonomy

```
DAC (Discretionary)    → Owner decides who can access (UNIX file permissions)
MAC (Mandatory)        → System enforces, users cannot override (SELinux, classified docs)
RBAC (Role-Based)      → Access based on assigned roles
ABAC (Attribute-Based) → Access based on attributes of subject, resource, action, environment
ReBAC (Relationship)   → Access based on relationships in a graph
```

Each model is more expressive than the previous. RBAC can be expressed as a subset of ABAC. ABAC can approximate ReBAC. But expressiveness comes at a cost: complexity, query performance, policy maintenance.

**Choose the simplest model that satisfies your requirements.**

---

## RBAC — Role-Based Access Control

### Flat RBAC (RBAC0)

The simplest form. Users are assigned roles. Roles have permissions. No hierarchy.

```
Users                Roles                  Permissions
─────                ─────                  ───────────
alice ──────────────► researcher ──────────► genome:read
bob ─────────────────► clinician ───────────► genome:read
                                             clinical:write
charlie ─────────────► patient ─────────────► own-genome:read
                                              consent:manage
diana ───────────────► institution-admin ────► users:manage
                                              studies:manage
```

**NIST RBAC Core Components:**
- USERS: set of all users
- ROLES: set of all roles
- PERMISSIONS: set of (action, resource) pairs
- SESSIONS: a user establishes a session, activating a subset of their roles (user can choose to not activate all roles → principle of least privilege within a session)
- UA (User-Role Assignment): many-to-many
- PA (Permission-Role Assignment): many-to-many
- user_sessions(u): roles activated in a user's session
- session_permissions(s): all permissions available through session's roles

### Hierarchical RBAC (RBAC1) — Role Inheritance

Roles inherit from other roles. A senior researcher inherits all permissions of a researcher.

```
institution-admin
        │ inherits
        ▼
  study-manager
        │ inherits
        ▼
    researcher
        │ inherits
        ▼
     viewer
```

**In Keycloak:** Composite roles implement hierarchy.
```
researcher (composite role) contains:
  ├── viewer (realm role)
  └── genome:read (client role)

A user assigned "researcher" automatically has viewer + genome:read permissions.
```

### Constrained RBAC (RBAC2) — Separation of Duty

**Static Separation of Duty (SSD):** A user cannot hold two conflicting roles simultaneously.
- Cannot be both `data-submitter` AND `data-approver` (submitter should not approve their own submissions)
- Cannot be both `researcher` AND `auditor` for the same study

**Dynamic Separation of Duty (DSD):** A user may hold both roles but cannot activate both in the same session.
- A person is both a researcher and an institutional admin
- They can act as researcher OR admin in any given session, not both simultaneously

```python
# SSD enforcement in Keycloak: role exclusions (Enterprise feature)
# Application-level SSD:
ROLE_CONFLICTS = {
    "data-submitter": {"data-approver"},
    "researcher": {"auditor"},
}

def check_ssd(roles: list[str]) -> None:
    for role in roles:
        conflicts = ROLE_CONFLICTS.get(role, set())
        for conflict in conflicts:
            if conflict in roles:
                raise ValueError(f"Conflicting roles: {role} and {conflict}")
```

### The Role Explosion Problem

RBAC breaks down when:
- You need "researcher at MIT who has IRB approval for study 42"
- You need "clinician in cardiology department with level-2 clearance"
- You need "patient who has granted consent to researcher X for dataset Y"

You'd need a role for every combination: `researcher-mit-study42`, `researcher-mit-study43`, etc. With 100 institutions × 1000 studies × 3 approval levels = 300,000 roles. **This is the role explosion problem.**

**RBAC is best for:** coarse-grained access control where roles map cleanly to organizational structure. Use it for the outer gate, not fine-grained resource access.

---

## ABAC — Attribute-Based Access Control

ABAC replaces static role assignments with dynamic policy evaluation. Access is determined by evaluating a policy against attributes at request time.

### The XACML Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                                                                    │
│  Client Request                                                    │
│       │                                                            │
│       ▼                                                            │
│  ┌──────────────────────────────┐                                  │
│  │ PEP — Policy Enforcement     │  (your FastAPI middleware)       │
│  │ Point                        │  Intercepts every request        │
│  │ • Constructs access request  │  Enforces the PDP decision       │
│  │ • Calls PDP                  │                                  │
│  │ • Enforces permit/deny       │                                  │
│  └──────────────┬───────────────┘                                  │
│                 │ Access Request                                    │
│                 ▼                                                  │
│  ┌──────────────────────────────┐                                  │
│  │ PDP — Policy Decision Point  │  (Keycloak Authz or OPA)        │
│  │ • Evaluates policies         │  Makes the permit/deny decision  │
│  │ • Queries PIP for attributes │                                  │
│  │ Returns: Permit / Deny /     │                                  │
│  │          Indeterminate       │                                  │
│  └────────────┬────┬────────────┘                                  │
│               │    │                                               │
│    Policies   │    │  Attribute queries                           │
│               ▼    ▼                                               │
│  ┌──────────┐  ┌──────────────────────────────┐                   │
│  │ PAP      │  │ PIP — Policy Information Point│                  │
│  │ Policy   │  │ • User attributes (Keycloak)  │                  │
│  │ Admin    │  │ • Resource attributes (DB)    │                  │
│  │ Point    │  │ • Environment data (time, IP) │                  │
│  └──────────┘  └──────────────────────────────┘                   │
└────────────────────────────────────────────────────────────────────┘
```

**PEP (Policy Enforcement Point):** Your API middleware. It intercepts requests, constructs the access request (subject + action + resource + environment), calls the PDP, and either allows or blocks the request.

**PDP (Policy Decision Point):** The brain. Evaluates policies using attributes from the PIP. Returns Permit, Deny, or Indeterminate.

**PAP (Policy Administration Point):** Where policies are written and managed. Keycloak's Authorization Services UI, or OPA policy files.

**PIP (Policy Information Point):** Attribute provider. Queries user attributes from Keycloak, resource attributes from DB, environment data (current time, IP geolocation).

### Attribute Types

```python
# Subject attributes (about the user/caller)
subject_attrs = {
    "user.sub":           "uuid-alice-123",
    "user.roles":         ["researcher"],
    "user.institution":   "mit",
    "user.irb_approved":  True,
    "user.irb_number":    "IRB-2024-0042",
    "user.irb_expiry":    "2025-12-31",
    "user.clearance":     2,
}

# Resource attributes (about the data being accessed)
resource_attrs = {
    "genome.id":              "seq-abc-001",
    "genome.patient_id":      "uuid-patient-456",
    "genome.owning_institution": "mit",
    "genome.sensitivity":     "confidential",
    "genome.embargo_until":   "2025-06-01",
    "genome.study_id":        "study-789",
}

# Action attributes
action_attrs = {
    "method": "GET",
    "operation": "read",
}

# Environment attributes
env_attrs = {
    "current_time":    datetime.utcnow().isoformat(),
    "request_ip":      "192.168.1.1",
    "ip_is_internal":  True,
}
```

### Policies in Keycloak Authorization Services

```
Resource: GenomeSequence
  Scopes: read, write, delete, share

Policies:
  1. IRB Policy (JavaScript policy):
     var irb_approved = $evaluation.getContext().getIdentity().getAttribute("irb_approved").asString(0);
     var irb_expiry = $evaluation.getContext().getIdentity().getAttribute("irb_expiry").asString(0);
     if (irb_approved !== "true") { $evaluation.deny(); return; }
     if (new Date(irb_expiry) < new Date()) { $evaluation.deny(); return; }
     $evaluation.grant();

  2. Institution Policy (JavaScript policy):
     var user_institution = $evaluation.getContext().getIdentity().getAttribute("institution").asString(0);
     var genome_institution = $evaluation.getContext().getPermission().getResource().getAttribute("owning_institution").get(0);
     if (user_institution !== genome_institution) { $evaluation.deny(); return; }
     $evaluation.grant();

  3. Sensitivity Policy:
     var sensitivity = $evaluation.getContext().getPermission().getResource().getAttribute("sensitivity").get(0);
     var clearance = parseInt($evaluation.getContext().getIdentity().getAttribute("clearance").asString(0) || "0");
     if (sensitivity === "public") { $evaluation.grant(); return; }
     if (sensitivity === "restricted" && clearance >= 1) { $evaluation.grant(); return; }
     if (sensitivity === "confidential" && clearance >= 2) { $evaluation.grant(); return; }
     $evaluation.deny();

Permissions:
  Read GenomeSequence:
    Resources: [GenomeSequence]
    Scopes: [read]
    Policies: [IRB Policy, Institution Policy, Sensitivity Policy]
    Decision Strategy: UNANIMOUS (all policies must permit)
```

### Local ABAC in FastAPI (without Keycloak roundtrip)

For performance, extract attributes from the JWT and evaluate policies locally:

```python
from dataclasses import dataclass
from datetime import datetime, date
from typing import Any

@dataclass
class AccessRequest:
    subject: dict    # from JWT claims
    resource: dict   # from DB lookup
    action: str
    environment: dict

def evaluate_genome_read_policy(req: AccessRequest) -> bool:
    """Local ABAC evaluation — no Keycloak roundtrip."""
    subject = req.subject
    resource = req.resource

    # Rule 1: Must have researcher or clinician role
    allowed_roles = {"researcher", "clinician"}
    if not any(r in allowed_roles for r in subject.get("roles", [])):
        return False

    # Rule 2: Researcher must have valid IRB approval
    if "researcher" in subject.get("roles", []):
        irb_approved = subject.get("irb_approved", "false").lower() == "true"
        irb_expiry_str = subject.get("irb_expiry", "")
        if not irb_approved:
            return False
        if irb_expiry_str:
            try:
                irb_expiry = date.fromisoformat(irb_expiry_str)
                if irb_expiry < date.today():
                    return False
            except ValueError:
                return False

    # Rule 3: Institution must match (unless cross-institution grant exists)
    user_institution = subject.get("institution", "")
    genome_institution = resource.get("owning_institution", "")
    has_cross_access = subject.get("cross_institution_grants", [])
    if user_institution != genome_institution and genome_institution not in has_cross_access:
        return False

    # Rule 4: Embargo check
    embargo_until = resource.get("embargo_until")
    if embargo_until:
        try:
            embargo_date = date.fromisoformat(embargo_until)
            if embargo_date > date.today():
                return False  # Data is under embargo
        except ValueError:
            pass

    return True

# Usage in FastAPI endpoint:
@app.get("/genomes/{genome_id}")
async def get_genome(genome_id: str, user: TokenData = Depends(get_current_user)):
    genome = await db.get_genome(genome_id)
    if not genome:
        raise HTTPException(404)

    req = AccessRequest(
        subject=user.model_dump(),
        resource={"owning_institution": genome.institution,
                  "sensitivity": genome.sensitivity,
                  "embargo_until": str(genome.embargo_until) if genome.embargo_until else None},
        action="read",
        environment={"time": datetime.utcnow().isoformat()}
    )

    if not evaluate_genome_read_policy(req):
        raise HTTPException(403, "Access denied: policy evaluation failed")

    return genome
```

### OPA — Modern ABAC Engine

Open Policy Agent decouples policy from your application code. Policies are written in Rego and evaluated by the OPA engine (runs as a sidecar or library).

```rego
# biovault/genome_policy.rego
package biovault.genome

default allow = false

allow {
    input.action == "read"
    input.subject.roles[_] == "researcher"
    input.subject.irb_approved == true
    valid_irb_expiry
    institution_match
    not under_embargo
}

valid_irb_expiry {
    irb_expiry := time.parse_rfc3339_ns(input.subject.irb_expiry)
    time.now_ns() < irb_expiry
}

institution_match {
    input.subject.institution == input.resource.owning_institution
}

institution_match {
    input.resource.owning_institution in input.subject.cross_institution_grants
}

under_embargo {
    embargo := time.parse_rfc3339_ns(input.resource.embargo_until)
    time.now_ns() < embargo
}
```

```python
# Calling OPA from FastAPI
import httpx

async def opa_check(subject: dict, resource: dict, action: str) -> bool:
    response = await httpx.post(
        "http://opa:8181/v1/data/biovault/genome/allow",
        json={"input": {"subject": subject, "resource": resource, "action": action}}
    )
    response.raise_for_status()
    return response.json().get("result", False)
```

---

## ReBAC — Relationship-Based Access Control (Zanzibar)

Google's Zanzibar paper (2019) described their global authorization system, handling trillions of ACL checks per second across Drive, Docs, Calendar, and YouTube.

### Core Concept: Tuples

Access is defined by tuples: `(object, relation, user)`

```
# Alice owns genome_seq_001
genome:genome_seq_001#owner@user:alice

# Alice is a member of MIT institution
institution:mit#member@user:alice

# The researcher group has read access to genome_seq_001
genome:genome_seq_001#reader@group:researchers

# Alice is a member of the researchers group
group:researchers#member@user:alice
```

### Userset Rewrites

```
# "An owner can do everything a reader can do"
genome#reader@<genome#owner>

# Meaning: for genome object X, the set of readers INCLUDES the set of owners
# If alice is in genome:seq001#owner, she's automatically in genome:seq001#reader
```

### Check Function

```
check(user:alice, genome:seq001, reader)?

Evaluation:
  Is alice in genome:seq001#reader directly? No.
  Is alice in genome:seq001#owner? Yes → via userset rewrite, she's also a reader.
  → Allow
```

### Real-world Implementations

| System | Description |
|---|---|
| Google Zanzibar | Internal — trillion ops/second, globally consistent |
| OpenFGA | Open source, CNCF project, Zanzibar semantics |
| SpiceDB | Zanzibar-inspired, strong consistency |
| Ory Keto | Open source, Zanzibar-based |

```go
// OpenFGA check (Go SDK — not Python, but shows the concept)
response, err := fgaClient.Check(context.Background()).Body(
    fgaClient.ClientCheckRequest{
        User:     "user:alice",
        Relation: "reader",
        Object:   "genome:seq001",
    }
).Execute()
// response.Allowed = true/false
```

### When ReBAC is the Right Model

| Scenario | RBAC | ABAC | ReBAC |
|---|---|---|---|
| "Researchers can read all public genomes" | ✓ | ✓ | ✓ |
| "IRB-approved MIT researchers can read MIT genomes" | ✗ (role explosion) | ✓ | ✓ |
| "Alice shared her genome with Dr. Chen specifically" | ✗ | ✓ (complex) | ✓ (natural) |
| "Alice shared with Dr. Chen, who shared with Dr. Lee" | ✗ | ✗ | ✓ (graph traversal) |
| "Members of Study 42's research team can read enrolled patients' data" | ✗ | ✓ (complex) | ✓ |

**ReBAC is the right model when:** access permissions naturally form a graph where relationships propagate (shared documents, organizational hierarchies, social networks).

---

## Comparison Table

| Model | Expressiveness | Performance | Maintenance | Best For |
|---|---|---|---|---|
| RBAC | Low | Very fast (JWT claim check) | Low (roles = code change) | Coarse-grained: user types |
| ABAC | High | Medium (policy eval per request) | Medium (policy files) | Attribute-conditioned access |
| ReBAC | Very high | Slow (graph traversal) | High (relationship data) | Sharing, social graphs, hierarchies |

---

## BioVault Decision: Why We Combine All Three

```
Layer 1 — RBAC (coarse-grained, fast):
  "Is this user a researcher, clinician, patient, or admin?"
  Checked from JWT claims — no DB roundtrip.
  Filters out obviously unauthorized users.

Layer 2 — ABAC (attribute-conditioned, local evaluation):
  "Does this researcher have valid IRB approval for this institution's data?"
  Claims in JWT + resource attributes from DB — one DB lookup.
  Handles the bulk of fine-grained genomic access rules.

Layer 3 — UMA (user-controlled consent):
  "Has this patient explicitly granted access to this researcher for this dataset?"
  Keycloak UMA + consent DB — per-resource permission check.
  Handles patient consent — the most granular, most important layer.
```

---

## Check Your Understanding

1. You have 500 users, 10 departments, 3 clearance levels, and 1000 research studies. A researcher can access a study's data if they're in the right department AND have sufficient clearance AND are enrolled in the study. Model this in RBAC. How many roles do you need? Why is this the role explosion problem?
2. Design an ABAC policy (in pseudocode) for: "Clinicians can read a patient's genome if the patient is under their care (i.e., patient.assigned_clinician == clinician.id)." What attributes are needed? What type is each attribute?
3. Explain the difference between a PEP and a PDP. In a FastAPI application using Keycloak, what code plays the PEP role and what plays the PDP role?
4. Alice shares genome_seq_001 with Dr. Chen. Dr. Chen then shares read access with Dr. Lee (delegation). Which model handles this naturally, and why do RBAC and ABAC struggle with it?
5. You're building a new feature: "Research team leads can grant any member of their team access to their study's data." Which access control model do you use for this feature? How would you represent it?
