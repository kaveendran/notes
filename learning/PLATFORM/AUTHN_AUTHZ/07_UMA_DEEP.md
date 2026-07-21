# UMA 2.0 — User-Managed Access

> **The problem UMA solves:** In traditional OAuth2, the resource server's administrators control all access policies. But in a genomic data platform, the patient (resource owner) should control who sees their genome — not just system administrators. UMA enables resource owners to make their own access decisions through the authorization server.

---

## The 5 UMA Roles

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  Resource Owner (Alice — patient)                                          │
│  │ Owns genome_seq_001                                                     │
│  │ Configures access permissions via Keycloak's Account Console           │
│  │ Approves/denies access requests from researchers                        │
│  └─ delegates access policy to Keycloak                                    │
│                                                                            │
│  Authorization Server (Keycloak)                                           │
│  │ Stores resource registrations                                           │
│  │ Stores permissions (granted by resource owner)                         │
│  │ Issues permission tickets and Requesting Party Tokens (RPT)            │
│  │ Evaluates policies when RPT is requested                               │
│  └─ the central authority for Alice's access decisions                     │
│                                                                            │
│  Resource Server (BioVault API)                                            │
│  │ Hosts Alice's genome data                                               │
│  │ Registers resources with Keycloak when Alice uploads                   │
│  │ Issues permission tickets on unauthorized requests                      │
│  │ Validates RPTs on authorized requests                                   │
│  └─ enforces Keycloak's decisions                                          │
│                                                                            │
│  Requesting Party (Dr. Chen — researcher)                                  │
│  │ Wants to read Alice's genome                                            │
│  │ Obtains RPT from Keycloak (after Alice consents)                       │
│  └─ presents RPT to Resource Server                                        │
│                                                                            │
│  Client (Research Portal App)                                              │
│  │ The app Dr. Chen uses                                                   │
│  │ Drives the UMA token request flow on behalf of Dr. Chen                │
│  └─ handles 401 responses with WWW-Authenticate UMA headers               │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## The Complete UMA 2.0 Flow

### Phase 1: Resource Registration (When Patient Uploads)

When Alice uploads genome_seq_001, BioVault registers it as a UMA resource with Keycloak.

```python
async def register_genome_resource(genome_id: str, patient_token: str) -> str:
    """
    Register a genome as a UMA resource.
    Returns the Keycloak resource_id.
    """
    # Get a Protection API Token (PAT) — client_credentials for the API
    pat = await get_pat()  # biovault-api service account token

    response = await httpx.post(
        f"{KEYCLOAK_URL}/authz/protection/resource_set",
        json={
            "name": f"Genome Sequence {genome_id}",
            "type": "urn:biovault:genome-sequence",
            "resource_scopes": ["read", "write", "share", "delete"],
            "owner": {
                "id": get_user_sub(patient_token)  # Alice's Keycloak sub
            },
            "ownerManagedAccess": True,  # critical: Alice controls access
            "attributes": {
                "sensitivity": ["confidential"],
                "genome_id": [genome_id],
            }
        },
        headers={"Authorization": f"Bearer {pat}"}
    )
    response.raise_for_status()
    return response.json()["_id"]  # Keycloak's resource ID
```

**Protection API Token (PAT):** The resource server (BioVault API) uses `client_credentials` to get its own token. This token authorizes it to manage resources on behalf of users.

**`ownerManagedAccess: true`:** This is the critical flag. Without it, only admins can manage permissions. With it, Alice can manage permissions herself through Keycloak's Account Console.

### Phase 2: Unauthorized Access Attempt

Dr. Chen (researcher) tries to read Alice's genome without prior consent:

```python
# Client sends request with Dr. Chen's access token (not an RPT)
GET /genomes/seq-abc-001
Authorization: Bearer <dr-chen-access-token>
```

BioVault API receives this. It has two options:
1. Check if the access token IS an RPT with permissions for this resource
2. Request a permission ticket from Keycloak

```python
async def get_genome_uma(genome_id: str, request: Request,
                         user: TokenData = Depends(get_current_user)):
    genome = await db.get_genome(genome_id)
    if not genome:
        raise HTTPException(404)

    # Check if token is an RPT with this genome's permission
    if await check_rpt_permission(request, genome_id, "read"):
        return genome

    # No permission — issue a permission ticket
    ticket = await issue_permission_ticket(genome.keycloak_resource_id, ["read"])

    raise HTTPException(
        status_code=401,
        headers={
            "WWW-Authenticate": (
                f'UMA realm="{KEYCLOAK_URL}",'
                f' as_uri="{KEYCLOAK_URL}",'
                f' ticket="{ticket}"'
            )
        }
    )
```

### Phase 3: Permission Ticket Issuance

BioVault API requests a permission ticket from Keycloak. The ticket is a short-lived reference to the access request.

```python
async def issue_permission_ticket(resource_id: str, scopes: list[str]) -> str:
    """Issue a UMA permission ticket for the given resource and scopes."""
    pat = await get_pat()

    response = await httpx.post(
        f"{KEYCLOAK_URL}/authz/protection/uma-permission",
        json=[{
            "resource_id": resource_id,
            "resource_scopes": scopes
        }],
        headers={"Authorization": f"Bearer {pat}"}
    )
    response.raise_for_status()
    return response.json()["ticket"]
```

The permission ticket:
- Is short-lived (Keycloak default: 5 minutes)
- Identifies which resource + scopes are being requested
- Is NOT a grant — it's a request reference that the client takes to Keycloak

### Phase 4: Requesting Party Token (RPT) Request

Dr. Chen's client receives the 401 with the permission ticket. It now requests an RPT from Keycloak:

```python
# Client code (researcher's app)
async def get_rpt(ticket: str, claiming_token: str) -> dict:
    """Request an RPT from Keycloak using a UMA permission ticket."""
    response = await httpx.post(
        f"{KEYCLOAK_URL}/protocol/openid-connect/token",
        data={
            "grant_type": "urn:ietf:params:oauth:grant-type:uma-ticket",
            "ticket": ticket,
            # Optional: push claims to help Keycloak evaluate policy
            "claim_token": base64.b64encode(json.dumps({
                "irb_number": ["IRB-2024-0042"],
                "institution": ["mit"]
            }).encode()).decode(),
            "claim_token_format": "urn:ietf:params:oauth:token-type:jwt",
        },
        headers={"Authorization": f"Bearer {claiming_token}"}  # Dr. Chen's access token
    )

    if response.status_code == 200:
        return response.json()  # RPT issued
    elif response.status_code == 403:
        error = response.json()
        if error.get("error") == "request_submitted":
            # Alice hasn't approved yet — async flow
            return {"status": "pending", "ticket": ticket}
        elif error.get("error") == "need_info":
            # Keycloak needs more claims to decide
            redirect_user_to_claim_gathering(error)
        else:
            raise PermissionError("Access denied")
    else:
        response.raise_for_status()
```

**Keycloak's possible responses:**
- `200 OK`: RPT issued — Alice has pre-approved or policy permits
- `403 request_submitted`: Alice hasn't approved yet, request is queued
- `403 need_info`: Keycloak needs more claim information (e.g., IRB number)
- `403 access_denied`: Policy denies, no appeal possible

### Phase 5: Async Consent — Alice's Dashboard

When Keycloak returns `request_submitted`, Alice receives a notification. She reviews and approves/denies.

```python
# Patient consent dashboard API

@app.get("/consent/pending")
async def get_pending_consent_requests(user: TokenData = Depends(require_role("patient"))):
    """List all pending access requests for this patient's resources."""
    pat = await get_pat()

    # Get all permissions in "awaiting approval" state for this user's resources
    response = await httpx.get(
        f"{KEYCLOAK_URL}/authz/protection/uma-permission",
        params={
            "owner": user.sub,
            "returnNames": True
        },
        headers={"Authorization": f"Bearer {pat}"}
    )
    # Filter for pending approvals
    all_requests = response.json()
    pending = [r for r in all_requests if r.get("status") == "AWAITING_APPROVAL"]
    return pending

@app.post("/consent/{request_id}/approve")
async def approve_consent(
    request_id: str,
    scopes: list[str],
    user: TokenData = Depends(require_role("patient"))
):
    """Patient approves a pending access request."""
    pat = await get_pat()

    # Grant the permission in Keycloak
    response = await httpx.put(
        f"{KEYCLOAK_URL}/authz/protection/uma-permission/{request_id}",
        json={
            "status": "APPROVED",
            "scopes": scopes
        },
        headers={"Authorization": f"Bearer {pat}"}
    )
    response.raise_for_status()

    # Log the consent decision
    await audit_log.record(
        actor=user.sub,
        action="consent_approved",
        resource_id=request_id,
        granted_scopes=scopes
    )

    return {"status": "approved"}

@app.post("/consent/{request_id}/deny")
async def deny_consent(
    request_id: str,
    user: TokenData = Depends(require_role("patient"))
):
    """Patient denies a pending access request."""
    pat = await get_pat()

    response = await httpx.put(
        f"{KEYCLOAK_URL}/authz/protection/uma-permission/{request_id}",
        json={"status": "DENIED"},
        headers={"Authorization": f"Bearer {pat}"}
    )
    response.raise_for_status()
    return {"status": "denied"}
```

### Phase 6: RPT Validation at Resource Server

After Alice approves, Dr. Chen retries with the RPT:

```python
async def check_rpt_permission(request: Request, resource_id: str,
                               scope: str) -> bool:
    """Validate that the bearer token is an RPT with the required permission."""
    token = extract_bearer_token(request)
    if not token:
        return False

    # Introspect the RPT — always introspect RPTs (they're opaque or need permission check)
    pat = await get_pat()
    response = await httpx.post(
        f"{KEYCLOAK_URL}/authz/protection/uma-permission",
        data={
            "token": token,
        },
        headers={"Authorization": f"Bearer {pat}"}
    )

    if response.status_code != 200:
        return False

    introspection = response.json()
    if not introspection.get("active", False):
        return False

    # Check permissions in the RPT
    permissions = introspection.get("permissions", [])
    for perm in permissions:
        if perm.get("rsid") == resource_id:
            if scope in perm.get("scopes", []):
                return True

    return False
```

---

## RPT Structure

An RPT is a JWT with an additional `authorization` claim containing the granted permissions:

```json
{
  "sub":   "dr-chen-uuid-456",
  "iss":   "http://keycloak/realms/biovault",
  "aud":   "biovault-api",
  "exp":   1735700000,
  "iat":   1735696400,
  "authorization": {
    "permissions": [
      {
        "rsid":    "keycloak-resource-id-of-genome-seq-001",
        "rsname":  "Genome Sequence seq-abc-001",
        "scopes":  ["read"]
      }
    ]
  }
}
```

The permissions list can contain multiple resources — if Alice granted Dr. Chen access to three of her sequences, all three appear in one RPT.

---

## UMA Policies in Keycloak

Beyond simple approval, Keycloak evaluates policies automatically for predefined cases:

**Role-based policy:** "Clinicians can always read patient data without asking"
```json
{
  "name": "Clinician Auto-Access",
  "type": "role",
  "roles": [{"id": "clinician"}],
  "decision": "permit"
}
```

**Time-based policy:** "Public data is accessible Monday–Friday, 9am–5pm"
```json
{
  "name": "Business Hours Policy",
  "type": "time",
  "noa": "09", "nob": "17",
  "dayMonth": "MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY",
  "decision": "permit"
}
```

**Scope-based permission:** "Read genome requires IRB policy AND institution policy"
```json
{
  "name": "Read Genome Permission",
  "type": "scope",
  "scopes": ["read"],
  "policies": ["IRB Policy", "Institution Policy"],
  "decisionStrategy": "UNANIMOUS"
}
```

---

## Claim Tokens — Push Context to Keycloak

When requesting an RPT, the client can push additional claims that Keycloak's policies evaluate:

```python
# Client pushes Dr. Chen's IRB credentials when requesting RPT
claim_payload = {
    "irb_number": "IRB-MIT-2024-0042",
    "institution": "mit",
    "study_id": "STUDY-789"
}
claim_token = base64.b64encode(json.dumps(claim_payload).encode()).decode()

response = httpx.post(
    f"{KEYCLOAK_URL}/protocol/openid-connect/token",
    data={
        "grant_type": "urn:ietf:params:oauth:grant-type:uma-ticket",
        "ticket": ticket,
        "claim_token": claim_token,
        "claim_token_format": "urn:ietf:params:oauth:token-type:jwt",
    }
)
```

Keycloak JavaScript policy can evaluate these pushed claims:
```javascript
var irb = $evaluation.getContext().getAttributes().getValue("irb_number");
if (!irb || irb.length === 0) { $evaluation.deny(); return; }
// Validate IRB number against a list of approved IRBs
var approved_irbs = ["IRB-MIT-2024-0042", "IRB-MIT-2024-0043"];
if (approved_irbs.indexOf(irb[0]) === -1) { $evaluation.deny(); return; }
$evaluation.grant();
```

---

## UMA vs Standard OAuth2 — Key Distinction

| | Standard OAuth2 + RBAC | UMA 2.0 |
|---|---|---|
| Who sets access policy? | System administrators | Resource owners (patients) |
| Granularity | Role-level (all researchers can read) | Per-resource, per-requester |
| Patient control | None | Full — patient approves/denies each request |
| Admin can override? | Yes | Depends on policy configuration |
| Complexity | Low | High |
| Required for consent? | No | Yes — UMA is the right tool |

**UMA is not always the answer.** For simple role-based access ("all researchers can see public genomes"), use RBAC. UMA overhead is justified only when individual resource owners need granular control.

---

## Check Your Understanding

1. Alice registers genome_seq_001 with Keycloak. Dr. Chen requests access. Keycloak returns `request_submitted`. What does this mean exactly? What must happen before Dr. Chen can get an RPT?
2. What is the difference between a permission ticket and an RPT? When does each get created?
3. Why does the Resource Server (BioVault API) need its own `client_credentials` token (PAT) separate from the user's access token?
4. Alice grants Dr. Chen read access to genome_seq_001. She then changes her mind and wants to revoke it. What API calls does your system need to make?
5. A policy in Keycloak evaluates pushed claim tokens. A malicious researcher pushes fake IRB credentials. What defense does the system need? (Hint: claim token format matters.)
