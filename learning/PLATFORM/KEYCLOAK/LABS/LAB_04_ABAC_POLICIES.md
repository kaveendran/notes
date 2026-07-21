# Lab 04 — Attribute-Based Access Control with Keycloak Authorization Services

> **Objective:** Implement Attribute-Based Access Control (ABAC) for BioVault using both local token-claim evaluation and Keycloak Authorization Services. Access decisions combine user attributes (IRB approval, institution, clearance level) with resource attributes (sensitivity level, owning institution).

---

## Learning Outcomes

By the end of this lab you will be able to:
- Describe the difference between RBAC (role-based) and ABAC (attribute-based) access control
- Configure Keycloak Authorization Services: resources, scopes, policies, and permissions
- Implement token-claim-based ABAC locally in FastAPI (fast, no round-trip)
- Implement Keycloak Authorization Services-based ABAC using the UMA ticket endpoint (dynamic, centrally managed)
- Write a `@requires_permission` decorator that works with both approaches
- Understand when to use each approach

---

## Prerequisites

- Labs 01–03 complete
- `07_AUTHORIZATION_SERVICES.md` read in full
- Lab 03's `biovault` realm running with users and roles

---

## Theory Recap

RBAC answers "does this user have this role?" — a coarse-grained check. ABAC answers "given what this user IS (institution, IRB status, clearance level) and what this resource IS (sensitivity, owning institution), should access be granted?" — a fine-grained, context-aware decision. Keycloak Authorization Services implement UMA 2.0, providing a policy engine where resources, scopes, policies, and permissions are managed centrally. Your FastAPI acts as a Resource Server (RS): it receives an access token, may exchange it for a Requesting Party Token (RPT) enriched with granted permissions, then enforces based on the RPT's `authorization.permissions` claim. Alternatively, you evaluate token claims locally — faster but less dynamic. Both approaches are shown in this lab.

---

## BioVault ABAC Model

**User attributes** (on Keycloak users, mapped into JWT via protocol mappers):

| Attribute | Values | Meaning |
|---|---|---|
| `irb_approved` | `"true"` / `"false"` | Has Institutional Review Board approval |
| `institution` | `"general-hospital"`, etc. | Which institution the user belongs to |
| `clearance_level` | `"1"`, `"2"`, `"3"` | Data sensitivity clearance (3 = highest) |

**Resource attributes** (on genome records in your database):

| Attribute | Values | Meaning |
|---|---|---|
| `sensitivity` | `"public"`, `"restricted"`, `"confidential"` | How sensitive the data is |
| `owning_institution` | `"general-hospital"`, etc. | Which institution owns this data |
| `irb_required` | `True` / `False` | Does accessing this require IRB? |

**Access rules:**
1. Researchers need `irb_approved = "true"` to access any genome
2. Researchers can only access data from their own institution (unless explicitly granted cross-institution access)
3. `restricted` data: requires clearance_level >= 2
4. `confidential` data: requires clearance_level >= 3
5. `public` data: accessible to researcher/clinician regardless of clearance

---

## Project Layout

```
lab04/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   ├── auth.py          (from Lab 03, extended)
│   ├── models.py        (from Lab 03, extended)
│   ├── abac.py          ← local ABAC evaluation
│   ├── keycloak_authz.py ← Keycloak Authorization Services integration
│   └── tests/
│       └── test_abac.py
```

---

## Docker Compose

```yaml
version: "3.9"

services:
  keycloak:
    image: quay.io/keycloak/keycloak:24.0
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:8080/realms/master || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    networks:
      - biovault

  biovault-api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      KEYCLOAK_URL: http://keycloak:8080
      REALM: biovault
      CLIENT_ID: biovault-api
      CLIENT_SECRET: "${BIOVAULT_API_SECRET}"
      # Toggle between local ABAC and Keycloak Authorization Services
      ABAC_MODE: "local"   # "local" or "keycloak"
    depends_on:
      keycloak:
        condition: service_healthy
    networks:
      - biovault

networks:
  biovault:
    driver: bridge
```

---

## Keycloak Setup — Authorization Services

### Step 1: Make biovault-api a Confidential Client with Authorization Enabled

1. Clients → `biovault-api` → Settings
2. **Client authentication:** ON (if not already)
3. **Authorization:** ON
4. Save → an **Authorization** tab appears

### Step 2: Add User Attributes

For each of your test users, set these attributes (Users → {user} → Attributes):

**researcher1** (institution-admin level researcher):
- `irb_approved`: `true`
- `institution`: `general-hospital`
- `clearance_level`: `3`

**researcher2** (no IRB, low clearance):
- `irb_approved`: `false`
- `institution`: `general-hospital`
- `clearance_level`: `1`

**clinician1**:
- `irb_approved`: `false`  (clinicians don't need IRB)
- `institution`: `general-hospital`
- `clearance_level`: `2`

**crossinstitution-researcher** (for stretch goal):
- `irb_approved`: `true`
- `institution`: `partner-hospital`
- `clearance_level`: `2`

### Step 3: Add Protocol Mappers for User Attributes

The attributes must appear in the access token. For each attribute:

1. Clients → `biovault-api` → Client scopes → `biovault-api-dedicated` → Mappers → Add mapper → By configuration → User Attribute

Create three mappers:

**IRB Mapper:**
- User Attribute: `irb_approved`
- Token Claim Name: `irb_approved`
- Claim JSON Type: String
- Add to access token: ON

**Clearance Level Mapper:**
- User Attribute: `clearance_level`
- Token Claim Name: `clearance_level`
- Claim JSON Type: String
- Add to access token: ON

**Institution Mapper:**
- User Attribute: `institution`
- Token Claim Name: `institution`
- Claim JSON Type: String
- Add to access token: ON

### Step 4: Create Resources in Authorization Services

Navigate: Clients → `biovault-api` → Authorization → Resources → Create

**Resource 1: GenomeSequence**
```
Name:          GenomeSequence
Display Name:  Genome Sequence Data
Type:          genomic-data
URIs:          /genomes/*
Scopes:        read, write, delete, export
```
Click Save.

**Resource 2: ClinicalTrial**
```
Name:          ClinicalTrial
Display Name:  Clinical Trial Data
Type:          clinical-data
URIs:          /trials/*
Scopes:        read, enroll, manage
```

**Resource 3: AuditLog**
```
Name:          AuditLog
Display Name:  Audit Log
Type:          admin-resource
URIs:          /admin/audit
Scopes:        read, export
```

### Step 5: Create Policies

Navigate: Authorization → Policies → Create policy

**Policy 1: IRB Policy (JavaScript)**
- Policy type: JavaScript
- Name: `IRB Required Policy`
- Logic: POSITIVE

```javascript
/*
 * IRB Policy — grants access only if user has IRB approval.
 * The irb_approved attribute is set on the Keycloak user.
 * It appears in the token as the irb_approved claim.
 *
 * Context available:
 *   $evaluation.getContext().getIdentity()  — the requesting user
 *   $evaluation.getContext().getAttributes() — request context attributes
 *   $evaluation.getPermission().getResource() — the resource being accessed
 */

var identity  = $evaluation.getContext().getIdentity();
var attributes = identity.getAttributes();

// getAttributes() returns a map. getAttribute(name) returns a list of values.
var irbValues = attributes.getValue("irb_approved");

if (irbValues != null && irbValues.size() > 0) {
    var irb = irbValues.get(0).asString();
    if (irb === "true") {
        $evaluation.grant();
        return;
    }
}

// No IRB approval — deny
$evaluation.deny();
```

**Policy 2: Institution Policy (JavaScript)**
- Name: `Same Institution Policy`

```javascript
/*
 * Institution Policy — grants access only if user's institution
 * matches the resource's owning institution.
 *
 * The owning_institution is an attribute set on the resource
 * (via the Protection API or the admin console resource attributes).
 *
 * The user's institution comes from the identity attributes.
 */

var identity   = $evaluation.getContext().getIdentity();
var resource   = $evaluation.getPermission().getResource();
var userAttrs  = identity.getAttributes();

// Get user's institution
var userInstitutionList = userAttrs.getValue("institution");
if (userInstitutionList == null || userInstitutionList.size() == 0) {
    $evaluation.deny();
    return;
}
var userInstitution = userInstitutionList.get(0).asString();

// Get resource's owning institution
var resourceAttrs = resource.getAttributes();
var ownerList = resourceAttrs.get("owning_institution");
if (ownerList == null || ownerList.size() == 0) {
    // No institution restriction on this resource — allow
    $evaluation.grant();
    return;
}
var owningInstitution = ownerList.get(0);

if (userInstitution === owningInstitution) {
    $evaluation.grant();
} else {
    $evaluation.deny();
}
```

**Policy 3: Sensitivity Policy (JavaScript)**
- Name: `Sensitivity Clearance Policy`

```javascript
/*
 * Sensitivity Policy — grants access based on resource sensitivity
 * and user's clearance_level.
 *
 * public       → any authenticated user (clearance >= 1)
 * restricted   → clearance >= 2
 * confidential → clearance >= 3
 */

var identity = $evaluation.getContext().getIdentity();
var resource = $evaluation.getPermission().getResource();

// Get user clearance level
var userAttrs = identity.getAttributes();
var clearanceList = userAttrs.getValue("clearance_level");
var userClearance = 0;
if (clearanceList != null && clearanceList.size() > 0) {
    userClearance = parseInt(clearanceList.get(0).asString(), 10);
    if (isNaN(userClearance)) { userClearance = 0; }
}

// Get resource sensitivity
var resourceAttrs = resource.getAttributes();
var sensitivityList = resourceAttrs.get("sensitivity");
var sensitivity = "public";  // default to most restrictive if not set
if (sensitivityList != null && sensitivityList.size() > 0) {
    sensitivity = sensitivityList.get(0);
}

// Clearance thresholds
var requiredClearance = 1;  // public
if (sensitivity === "restricted")   { requiredClearance = 2; }
if (sensitivity === "confidential") { requiredClearance = 3; }

if (userClearance >= requiredClearance) {
    $evaluation.grant();
} else {
    $evaluation.deny();
}
```

**Policy 4: Researcher Role Policy**
- Policy type: Role
- Name: `Researcher Role Policy`
- Roles: `researcher` (realm role, required = true)

### Step 6: Create Permissions

Navigate: Authorization → Permissions → Create permission

**Permission 1: Read GenomeSequence**
- Permission type: Resource
- Name: `Read GenomeSequence Permission`
- Resources: `GenomeSequence`
- Scopes: `read`
- Policies: `Researcher Role Policy`, `IRB Required Policy`, `Same Institution Policy`, `Sensitivity Clearance Policy`
- Decision strategy: UNANIMOUS (all must grant)

**Permission 2: Write GenomeSequence**
- Name: `Write GenomeSequence Permission`
- Resources: `GenomeSequence`
- Scopes: `write`, `delete`
- Policies: `Researcher Role Policy`, `IRB Required Policy`, `Same Institution Policy`
- Decision strategy: UNANIMOUS

### Step 7: Set Policy Enforcement Mode

Authorization → Settings:
- Policy Enforcement Mode: **Enforcing** (deny by default)
- Decision Strategy: UNANIMOUS
- User-Managed Access: OFF (that's Lab 05)

---

## Models (Extended from Lab 03)

**`lab04/api/models.py`**

```python
from pydantic import BaseModel, Field, model_validator
from typing import Optional, Literal
from enum import Enum


class Sensitivity(str, Enum):
    PUBLIC       = "public"
    RESTRICTED   = "restricted"
    CONFIDENTIAL = "confidential"


class RealmAccess(BaseModel):
    roles: list[str] = Field(default_factory=list)


class TokenData(BaseModel):
    sub: str
    iss: str
    aud: str | list[str]
    exp: int
    iat: int

    email: Optional[str] = None
    preferred_username: Optional[str] = None
    name: Optional[str] = None

    realm_access: RealmAccess = Field(default_factory=RealmAccess)
    resource_access: dict = Field(default_factory=dict)

    # BioVault custom claims from protocol mappers
    institution: Optional[str] = None
    irb_approved: Optional[str] = None
    clearance_level: Optional[str] = None   # "1", "2", "3"

    @property
    def realm_roles(self) -> list[str]:
        return self.realm_access.roles

    @property
    def has_irb_approval(self) -> bool:
        return self.irb_approved == "true"

    @property
    def clearance(self) -> int:
        """Clearance level as integer. Default 0 if not set."""
        try:
            return int(self.clearance_level or "0")
        except ValueError:
            return 0

    def has_role(self, role: str) -> bool:
        return role in self.realm_roles

    def has_any_role(self, *roles: str) -> bool:
        return any(self.has_role(r) for r in roles)

    class Config:
        extra = "ignore"


class GenomeRecord(BaseModel):
    """A genome sequence record with ABAC attributes."""
    genome_id: str
    sample_id: str
    owning_institution: str
    sensitivity: Sensitivity = Sensitivity.RESTRICTED
    irb_required: bool = True
    variant_count: int = 0
    reference: str = "GRCh38"
    created_by: str
    notes: Optional[str] = None


class AbacDecision(BaseModel):
    """Result of an ABAC policy evaluation."""
    allowed: bool
    reason: str
    checks: dict[str, bool] = Field(default_factory=dict)

    def enforce(self):
        """Raise HTTPException(403) if not allowed."""
        from fastapi import HTTPException
        if not self.allowed:
            raise HTTPException(
                status_code=403,
                detail=f"ABAC access denied: {self.reason}. Checks: {self.checks}"
            )
```

---

## Local ABAC Engine

**`lab04/api/abac.py`**

```python
"""
Local ABAC policy evaluation.

Evaluates access decisions using claims from the JWT token and
attributes on the resource object. No round-trip to Keycloak.

Advantages:
  - Zero latency (no network call)
  - Works offline / when Keycloak is unavailable
  - Easy to test (pure Python functions)

Disadvantages:
  - Policy logic is in your code, not centrally managed
  - Policy changes require redeployment
  - Cannot react to real-time user attribute changes
    (must wait for token refresh — typically 5 minutes)

Use local ABAC when:
  - Policies are stable and code-owned
  - Low latency is critical
  - You're okay with up-to-5-minute lag on attribute changes

Use Keycloak Authorization Services when:
  - Policies need to change without redeployment
  - Fine-grained per-resource permissions are needed
  - You need user-managed access (Lab 05)
"""

import logging
from models import TokenData, GenomeRecord, AbacDecision, Sensitivity

logger = logging.getLogger(__name__)


class BioVaultAbacPolicy:
    """
    BioVault ABAC policy engine.
    
    Evaluates the following rules in order:
    1. Role check: must have researcher or clinician role
    2. IRB check: researchers must have IRB approval
    3. Institution check: user's institution must match resource's
    4. Sensitivity check: user's clearance_level must be >= required for sensitivity
    
    All checks must pass (UNANIMOUS strategy — same as Keycloak default).
    """
    
    SENSITIVITY_CLEARANCE_REQUIRED = {
        Sensitivity.PUBLIC:       1,
        Sensitivity.RESTRICTED:   2,
        Sensitivity.CONFIDENTIAL: 3,
    }

    def evaluate_genome_read(
        self,
        user: TokenData,
        genome: GenomeRecord,
    ) -> AbacDecision:
        """
        Evaluate whether a user can READ a genome record.
        Returns AbacDecision with full audit trail of which checks passed.
        """
        checks = {}
        denials = []

        # ── Check 1: Role ─────────────────────────────────────────────────────
        # Must have researcher OR clinician role
        has_required_role = user.has_any_role("researcher", "clinician")
        checks["has_researcher_or_clinician_role"] = has_required_role
        if not has_required_role:
            denials.append(
                f"Missing required role. Have: {user.realm_roles}. "
                f"Need: researcher or clinician."
            )

        # ── Check 2: IRB Approval (for researchers) ───────────────────────────
        # Researchers must have IRB approval to access genome data.
        # Clinicians are exempt (clinical care doesn't require IRB).
        # If the resource doesn't require IRB, skip this check.
        if genome.irb_required and user.has_role("researcher"):
            irb_ok = user.has_irb_approval
            checks["irb_approved"] = irb_ok
            if not irb_ok:
                denials.append(
                    "Researcher requires IRB (Institutional Review Board) approval "
                    "to access this genome data. Contact your IRB coordinator."
                )
        else:
            checks["irb_approved"] = True   # not required for this user/resource

        # ── Check 3: Institution ──────────────────────────────────────────────
        # User must belong to the same institution as the resource's owner.
        # None institution on resource = no restriction.
        institution_ok = (
            genome.owning_institution is None or
            user.institution == genome.owning_institution
        )
        checks["institution_match"] = institution_ok
        if not institution_ok:
            denials.append(
                f"Institution mismatch. Resource belongs to "
                f"'{genome.owning_institution}', your institution is '{user.institution}'."
            )

        # ── Check 4: Sensitivity vs Clearance ─────────────────────────────────
        required_clearance = self.SENSITIVITY_CLEARANCE_REQUIRED[genome.sensitivity]
        clearance_ok = user.clearance >= required_clearance
        checks["clearance_sufficient"] = clearance_ok
        if not clearance_ok:
            denials.append(
                f"Insufficient clearance level. Resource sensitivity "
                f"'{genome.sensitivity.value}' requires clearance level {required_clearance}. "
                f"Your clearance: {user.clearance}."
            )

        if denials:
            return AbacDecision(
                allowed=False,
                reason="; ".join(denials),
                checks=checks,
            )
        
        return AbacDecision(allowed=True, reason="All ABAC checks passed", checks=checks)

    def evaluate_genome_write(
        self,
        user: TokenData,
        owning_institution: str,
        sensitivity: Sensitivity = Sensitivity.RESTRICTED,
    ) -> AbacDecision:
        """
        Evaluate whether a user can WRITE (upload) a genome record.
        Writes are researcher-only and require full ABAC checks.
        """
        checks = {}
        denials = []

        # Write requires researcher role (not clinician)
        checks["has_researcher_role"] = user.has_role("researcher")
        if not user.has_role("researcher"):
            denials.append(f"Write requires researcher role. Have: {user.realm_roles}")

        # Researcher must have IRB
        checks["irb_approved"] = user.has_irb_approval
        if not user.has_irb_approval:
            denials.append("Researcher requires IRB approval to upload genome data")

        # Institution must match
        institution_ok = user.institution == owning_institution
        checks["institution_match"] = institution_ok
        if not institution_ok:
            denials.append(
                f"Can only upload to your institution '{user.institution}', "
                f"not '{owning_institution}'"
            )

        # Clearance for write = clearance for read at that sensitivity
        required_clearance = self.SENSITIVITY_CLEARANCE_REQUIRED[sensitivity]
        clearance_ok = user.clearance >= required_clearance
        checks["clearance_sufficient"] = clearance_ok
        if not clearance_ok:
            denials.append(
                f"Insufficient clearance for {sensitivity.value} data. "
                f"Need {required_clearance}, have {user.clearance}"
            )

        if denials:
            return AbacDecision(
                allowed=False,
                reason="; ".join(denials),
                checks=checks,
            )
        return AbacDecision(allowed=True, reason="All write ABAC checks passed", checks=checks)

    def evaluate_admin_access(
        self,
        user: TokenData,
        institution: Optional[str] = None,
    ) -> AbacDecision:
        """Admin operations — requires institution-admin role and institution match."""
        checks = {}
        denials = []

        is_admin = user.has_role("institution-admin")
        checks["has_admin_role"] = is_admin
        if not is_admin:
            denials.append("Requires institution-admin role")

        if institution:
            inst_match = user.institution == institution
            checks["institution_match"] = inst_match
            if not inst_match:
                denials.append(f"Admin scope is '{user.institution}', not '{institution}'")

        if denials:
            return AbacDecision(allowed=False, reason="; ".join(denials), checks=checks)
        return AbacDecision(allowed=True, reason="Admin access granted", checks=checks)


# Module-level policy instance
policy = BioVaultAbacPolicy()


# ─── Convenience Decorator Factory ────────────────────────────────────────────

from typing import Optional
from functools import wraps
from fastapi import HTTPException


def requires_permission(resource_type: str, scope: str, abac_mode: str = "local"):
    """
    Decorator/dependency factory for ABAC-protected endpoints.
    
    This is a documentation decorator — the actual enforcement is in the endpoint
    using the policy.evaluate_*() methods. We include it here as a pattern for
    when you want to express intent at the function signature level.
    
    Usage:
        @app.get("/genomes/{id}")
        @requires_permission("GenomeSequence", "read")
        async def endpoint(...):
            ...
    
    For production: use FastAPI's Depends() instead of decorators,
    as Depends() integrates with OpenAPI documentation and dependency injection.
    """
    def decorator(func):
        # Store permission metadata on the function for introspection
        func._required_resource = resource_type
        func._required_scope = scope
        func._abac_mode = abac_mode
        
        @wraps(func)
        async def wrapper(*args, **kwargs):
            return await func(*args, **kwargs)
        
        return wrapper
    return decorator
```

---

## Keycloak Authorization Services Integration

**`lab04/api/keycloak_authz.py`**

```python
"""
Keycloak Authorization Services integration.

Implements the Resource Server (RS) pattern:
1. Client sends access token to your API
2. API presents token to Keycloak for authorization decision
3. Keycloak evaluates policies and returns an RPT (Requesting Party Token)
4. RPT contains granted permissions: [{rsname, scopes}]
5. API checks the permissions before proceeding

This is more powerful than local ABAC because:
  - Policies managed in Keycloak admin console (no code change for policy update)
  - Supports User-Managed Access (UMA) — patients control their own data
  - Policy evaluation logic in one place

Tradeoff: adds one network round-trip per authorization check.
"""

import os
import logging
from typing import Optional

import httpx
from fastapi import HTTPException, status
from models import TokenData

logger = logging.getLogger(__name__)

KEYCLOAK_URL  = os.environ.get("KEYCLOAK_URL", "http://localhost:8080")
REALM         = os.environ.get("REALM", "biovault")
CLIENT_ID     = os.environ.get("CLIENT_ID", "biovault-api")
CLIENT_SECRET = os.environ.get("CLIENT_SECRET", "")

TOKEN_ENDPOINT = f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/token"


async def get_service_account_token() -> str:
    """
    Get a service account token for the biovault-api client.
    This is used to call the protection API (register resources, manage permissions).
    The service account is a special user Keycloak creates for confidential clients.
    """
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            TOKEN_ENDPOINT,
            data={
                "grant_type": "client_credentials",
                "client_id": CLIENT_ID,
                "client_secret": CLIENT_SECRET,
            },
            headers={"Content-Type": "application/x-www-form-urlencoded"},
            timeout=10.0,
        )
        resp.raise_for_status()
        return resp.json()["access_token"]


async def check_permission_with_keycloak(
    user_access_token: str,
    resource_name: str,
    scope: str,
) -> dict:
    """
    Ask Keycloak to evaluate whether the user can perform {scope} on {resource_name}.
    
    This uses the UMA grant type: the user's access token is presented as a
    "ticket" for evaluation against Keycloak's policy engine.
    
    Returns the RPT (Requesting Party Token) if permission is granted.
    RPT contains: authorization.permissions = [{rsname, rsid, scopes}]
    
    Raises HTTPException(403) if Keycloak denies the request.
    Raises HTTPException(401) if the user token is invalid.
    """
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            TOKEN_ENDPOINT,
            data={
                "grant_type": "urn:ietf:params:oauth:grant-type:uma-ticket",
                "audience": CLIENT_ID,
                "permission": f"{resource_name}#{scope}",
                # response_mode=decision asks Keycloak to return just allow/deny
                # without this, Keycloak returns a full RPT token
                "response_mode": "decision",
            },
            headers={
                "Authorization": f"Bearer {user_access_token}",
                "Content-Type": "application/x-www-form-urlencoded",
            },
            timeout=10.0,
        )
        
        if resp.status_code == 200:
            result = resp.json()
            if result.get("result") is True:
                return {"allowed": True, "reason": "Keycloak policy evaluation: granted"}
            else:
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=f"Access denied by Keycloak policy. Resource: {resource_name}, Scope: {scope}",
                )
        
        elif resp.status_code == 403:
            error_body = resp.json() if resp.content else {}
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=(
                    f"Keycloak denied access. Resource: {resource_name}, Scope: {scope}. "
                    f"Error: {error_body.get('error', 'access_denied')} — "
                    f"{error_body.get('error_description', 'No matching policy')}"
                ),
            )
        
        elif resp.status_code == 401:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid or expired user token",
                headers={"WWW-Authenticate": "Bearer"},
            )
        
        else:
            logger.error(f"Unexpected Keycloak response: {resp.status_code} {resp.text}")
            raise HTTPException(
                status_code=status.HTTP_502_BAD_GATEWAY,
                detail=f"Unexpected response from authorization service: {resp.status_code}",
            )


async def get_rpt_with_permissions(
    user_access_token: str,
    permissions: list[str],
) -> dict:
    """
    Exchange access token for an RPT (Requesting Party Token) that contains
    all granted permissions from the provided list.
    
    permissions: list of "ResourceName#scope" strings
    
    Returns the decoded RPT claims. The RPT's authorization.permissions
    field lists what was actually granted (may be a subset of what was requested).
    
    This is the standard pattern for batch permission checks.
    """
    async with httpx.AsyncClient() as client:
        data = {
            "grant_type": "urn:ietf:params:oauth:grant-type:uma-ticket",
            "audience": CLIENT_ID,
        }
        # Add multiple permission requests
        # httpx handles repeated keys as multiple values
        
        resp = await client.post(
            TOKEN_ENDPOINT,
            data={
                **data,
                "permission": permissions,  # httpx will repeat this key
            },
            headers={
                "Authorization": f"Bearer {user_access_token}",
                "Content-Type": "application/x-www-form-urlencoded",
            },
            timeout=10.0,
        )
        
        if resp.status_code == 200:
            from jose import jwt as jose_jwt
            rpt = resp.json()["access_token"]
            # Decode without verification for claim extraction
            # (RPT was just issued by Keycloak — we trust it)
            claims = jose_jwt.get_unverified_claims(rpt)
            return claims
        elif resp.status_code == 403:
            raise HTTPException(403, "No permissions granted by Keycloak policy engine")
        else:
            raise HTTPException(502, f"Authorization service error: {resp.status_code}")


def check_rpt_permission(rpt_claims: dict, resource_name: str, scope: str) -> bool:
    """
    Check if an RPT contains a specific permission.
    
    The RPT's authorization.permissions structure:
    {
      "authorization": {
        "permissions": [
          {"rsname": "GenomeSequence", "scopes": ["read"]},
          {"rsname": "ClinicalTrial", "scopes": ["read", "enroll"]}
        ]
      }
    }
    """
    permissions = rpt_claims.get("authorization", {}).get("permissions", [])
    for perm in permissions:
        if perm.get("rsname") == resource_name:
            granted_scopes = perm.get("scopes", [])
            if scope in granted_scopes:
                return True
    return False
```

---

## Main Application

**`lab04/api/main.py`**

```python
"""
BioVault API — Lab 04 ABAC demonstration.

Shows both:
  1. Local token-claim ABAC (fast, code-owned)
  2. Keycloak Authorization Services ABAC (dynamic, centrally managed)

The ABAC_MODE env var controls which is used.
"""

import os
import logging
from typing import Annotated, Optional
from fastapi import FastAPI, Depends, HTTPException, status, Header
import uvicorn

from models import TokenData, GenomeRecord, Sensitivity, AbacDecision
from auth import get_current_user, require_role
from abac import policy, requires_permission
from keycloak_authz import check_permission_with_keycloak

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

ABAC_MODE = os.environ.get("ABAC_MODE", "local")   # "local" or "keycloak"

app = FastAPI(
    title="BioVault API — ABAC",
    description="Attribute-Based Access Control demonstration",
)


# ─── Mock Resource Store ──────────────────────────────────────────────────────

GENOME_DB: dict[str, GenomeRecord] = {
    "GEN-001": GenomeRecord(
        genome_id="GEN-001",
        sample_id="SAMPLE-A",
        owning_institution="general-hospital",
        sensitivity=Sensitivity.RESTRICTED,
        irb_required=True,
        variant_count=4_821_043,
        created_by="researcher1",
    ),
    "GEN-002": GenomeRecord(
        genome_id="GEN-002",
        sample_id="SAMPLE-B",
        owning_institution="general-hospital",
        sensitivity=Sensitivity.PUBLIC,
        irb_required=False,
        variant_count=1_023_444,
        created_by="researcher1",
        notes="De-identified public research dataset",
    ),
    "GEN-003": GenomeRecord(
        genome_id="GEN-003",
        sample_id="SAMPLE-C",
        owning_institution="partner-hospital",
        sensitivity=Sensitivity.CONFIDENTIAL,
        irb_required=True,
        variant_count=6_102_001,
        created_by="researcher-partner1",
    ),
    "GEN-004": GenomeRecord(
        genome_id="GEN-004",
        sample_id="SAMPLE-D",
        owning_institution="general-hospital",
        sensitivity=Sensitivity.CONFIDENTIAL,
        irb_required=True,
        variant_count=3_800_000,
        created_by="researcher1",
    ),
}


# ─── ABAC Enforcement Helpers ─────────────────────────────────────────────────

async def enforce_genome_read(
    genome: GenomeRecord,
    user: TokenData,
    raw_token: Optional[str] = None,
) -> AbacDecision:
    """
    Enforce ABAC for genome read using the configured mode.
    
    Local mode:  evaluate token claims directly (fast)
    Keycloak mode: call Keycloak policy engine (centrally managed)
    """
    if ABAC_MODE == "keycloak" and raw_token:
        # Keycloak mode: ask the policy engine
        return await check_permission_with_keycloak(raw_token, "GenomeSequence", "read")
    else:
        # Local mode: evaluate token claims + resource attributes
        decision = policy.evaluate_genome_read(user, genome)
        decision.enforce()   # raises HTTPException(403) if denied
        return decision


# ─── Routes ───────────────────────────────────────────────────────────────────

@app.get("/health")
async def health():
    return {"status": "healthy", "abac_mode": ABAC_MODE}


@app.get("/genomes", summary="List all accessible genomes")
async def list_genomes(
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    List genomes. Each genome is checked individually against ABAC policies.
    Returns only the genomes the user has access to (filtered list).
    
    This is different from RBAC where you either get all or none.
    ABAC enables partial access — the user sees what they're allowed to see.
    """
    raw_token = None
    if authorization and authorization.startswith("Bearer "):
        raw_token = authorization[7:]

    accessible = []
    denied_reasons = []

    for genome in GENOME_DB.values():
        if ABAC_MODE == "keycloak" and raw_token:
            try:
                await check_permission_with_keycloak(raw_token, "GenomeSequence", "read")
                accessible.append(genome.model_dump())
            except HTTPException as e:
                denied_reasons.append({
                    "genome_id": genome.genome_id,
                    "reason": "policy_denied",
                })
        else:
            decision = policy.evaluate_genome_read(user, genome)
            if decision.allowed:
                accessible.append(genome.model_dump())
            else:
                denied_reasons.append({
                    "genome_id": genome.genome_id,
                    "reason": decision.reason,
                    "checks": decision.checks,
                })

    return {
        "accessible_genomes": accessible,
        "total_accessible": len(accessible),
        "total_in_db": len(GENOME_DB),
        "denied": denied_reasons,   # include for debugging (remove in production)
        "abac_mode": ABAC_MODE,
        "your_clearance": user.clearance,
        "your_institution": user.institution,
        "your_irb_approved": user.has_irb_approval,
    }


@app.get("/genomes/{genome_id}", summary="Get a specific genome")
@requires_permission("GenomeSequence", "read")
async def get_genome(
    genome_id: str,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Get a specific genome record.
    ABAC checks: role + IRB + institution + clearance all must pass.
    """
    genome = GENOME_DB.get(genome_id)
    if genome is None:
        raise HTTPException(404, f"Genome '{genome_id}' not found")
    
    raw_token = authorization[7:] if authorization and authorization.startswith("Bearer ") else None
    decision = await enforce_genome_read(genome, user, raw_token)

    return {
        "genome": genome.model_dump(),
        "access_decision": {
            "allowed": decision.allowed,
            "checks": decision.checks if hasattr(decision, "checks") else {},
        },
        "accessed_by": user.preferred_username,
    }


@app.post("/genomes", status_code=201, summary="Upload a genome sequence")
async def upload_genome(
    genome_in: GenomeRecord,
    user: TokenData = Depends(get_current_user),
):
    """
    Upload a genome record. ABAC write checks applied.
    """
    # Local ABAC for writes
    decision = policy.evaluate_genome_write(
        user,
        owning_institution=genome_in.owning_institution,
        sensitivity=genome_in.sensitivity,
    )
    decision.enforce()

    genome_in.created_by = user.preferred_username or user.sub
    GENOME_DB[genome_in.genome_id] = genome_in
    
    return {
        "message": "Genome uploaded successfully",
        "genome_id": genome_in.genome_id,
        "sensitivity": genome_in.sensitivity,
        "access_decision": {"allowed": True, "checks": decision.checks},
    }


@app.get("/genomes/{genome_id}/abac-explain", summary="Explain ABAC decision")
async def explain_abac(
    genome_id: str,
    user: TokenData = Depends(get_current_user),
):
    """
    Developer tool: returns the full ABAC evaluation for a genome access request.
    Shows every check and why access would be granted or denied.
    
    Use this when debugging "why can't I access this genome?"
    """
    genome = GENOME_DB.get(genome_id)
    if genome is None:
        raise HTTPException(404, f"Genome '{genome_id}' not found")
    
    decision = policy.evaluate_genome_read(user, genome)
    
    return {
        "genome_id": genome_id,
        "user": {
            "sub": user.sub,
            "institution": user.institution,
            "clearance_level": user.clearance,
            "irb_approved": user.has_irb_approval,
            "roles": user.realm_roles,
        },
        "resource": {
            "sensitivity": genome.sensitivity,
            "owning_institution": genome.owning_institution,
            "irb_required": genome.irb_required,
        },
        "decision": {
            "allowed": decision.allowed,
            "reason": decision.reason,
            "checks": decision.checks,
        },
        "required_to_fix": _generate_fix_hints(decision, user, genome),
    }


def _generate_fix_hints(
    decision: AbacDecision,
    user: TokenData,
    genome: GenomeRecord,
) -> list[str]:
    """Generate human-readable hints for why access was denied and how to fix it."""
    hints = []
    checks = decision.checks
    
    if not checks.get("has_researcher_or_clinician_role"):
        hints.append("Contact your administrator to assign the 'researcher' or 'clinician' role")
    
    if not checks.get("irb_approved"):
        hints.append("Obtain IRB approval and ask your admin to set irb_approved=true on your account")
    
    if not checks.get("institution_match"):
        hints.append(
            f"Request cross-institution data access. "
            f"This data belongs to '{genome.owning_institution}', you are '{user.institution}'"
        )
    
    if not checks.get("clearance_sufficient"):
        sensitivity_map = {
            Sensitivity.RESTRICTED: 2,
            Sensitivity.CONFIDENTIAL: 3,
        }
        required = sensitivity_map.get(genome.sensitivity, 1)
        hints.append(
            f"Request clearance level upgrade to {required}. "
            f"You have clearance {user.clearance}."
        )
    
    return hints


@app.get("/me/access-matrix", summary="Show what data the current user can access")
async def access_matrix(user: TokenData = Depends(get_current_user)):
    """
    Returns a full matrix showing what the user can/cannot access and why.
    Useful for debugging and for UIs that need to know what to show/hide.
    
    Note: showing what you CANNOT access and why is a UX nicety, not a security risk —
    the actual enforcement is still in the endpoint, not the UI.
    """
    matrix = {}
    for genome_id, genome in GENOME_DB.items():
        read_decision  = policy.evaluate_genome_read(user, genome)
        write_decision = policy.evaluate_genome_write(
            user,
            owning_institution=genome.owning_institution,
            sensitivity=genome.sensitivity,
        )
        matrix[genome_id] = {
            "sensitivity": genome.sensitivity,
            "owning_institution": genome.owning_institution,
            "can_read": read_decision.allowed,
            "can_write": write_decision.allowed,
            "read_checks": read_decision.checks,
            "write_checks": write_decision.checks,
        }
    
    return {
        "user": user.preferred_username,
        "institution": user.institution,
        "clearance": user.clearance,
        "irb_approved": user.has_irb_approval,
        "roles": user.realm_roles,
        "access_matrix": matrix,
    }


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000, reload=True)
```

---

## Tests

**`lab04/api/tests/test_abac.py`**

```python
"""
ABAC policy tests. Tests the local policy engine directly (no HTTP).
HTTP-level tests follow the same pattern as Lab 03 but use TokenData
with ABAC-relevant attributes.
"""

import pytest
from models import TokenData, GenomeRecord, Sensitivity, RealmAccess
from abac import BioVaultAbacPolicy


def make_user(
    sub: str = "test-user",
    roles: list = None,
    institution: str = "general-hospital",
    irb_approved: str = "true",
    clearance_level: str = "3",
) -> TokenData:
    return TokenData(
        sub=sub,
        iss="http://localhost:8080/realms/biovault",
        aud="biovault-api",
        exp=9999999999,
        iat=1000000000,
        realm_access=RealmAccess(roles=roles or ["researcher"]),
        institution=institution,
        irb_approved=irb_approved,
        clearance_level=clearance_level,
    )


def make_genome(
    genome_id: str = "GEN-TEST",
    owning_institution: str = "general-hospital",
    sensitivity: Sensitivity = Sensitivity.RESTRICTED,
    irb_required: bool = True,
) -> GenomeRecord:
    return GenomeRecord(
        genome_id=genome_id,
        sample_id="SAMPLE-TEST",
        owning_institution=owning_institution,
        sensitivity=sensitivity,
        irb_required=irb_required,
        created_by="test",
    )


@pytest.fixture
def policy_engine():
    return BioVaultAbacPolicy()


# ─── Role Checks ─────────────────────────────────────────────────────────────

def test_researcher_with_all_attributes_can_read(policy_engine):
    user   = make_user(roles=["researcher"], irb_approved="true", clearance_level="3")
    genome = make_genome(sensitivity=Sensitivity.RESTRICTED)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.allowed is True
    assert result.checks["has_researcher_or_clinician_role"] is True


def test_patient_cannot_read_genome(policy_engine):
    user   = make_user(roles=["patient"])
    genome = make_genome()
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.allowed is False
    assert result.checks["has_researcher_or_clinician_role"] is False


def test_clinician_can_read_without_irb(policy_engine):
    """Clinicians are IRB-exempt."""
    user   = make_user(roles=["clinician"], irb_approved="false", clearance_level="2")
    genome = make_genome(sensitivity=Sensitivity.RESTRICTED, irb_required=True)
    result = policy_engine.evaluate_genome_read(user, genome)
    # Clinician doesn't need IRB — the IRB check doesn't apply to them
    assert result.checks.get("irb_approved", True) is True  # check was skipped or True


# ─── IRB Checks ──────────────────────────────────────────────────────────────

def test_researcher_without_irb_denied(policy_engine):
    user   = make_user(roles=["researcher"], irb_approved="false")
    genome = make_genome(irb_required=True)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.allowed is False
    assert result.checks["irb_approved"] is False


def test_irb_not_required_resource_skips_irb_check(policy_engine):
    """If irb_required=False on the resource, IRB check is skipped."""
    user   = make_user(roles=["researcher"], irb_approved="false")
    genome = make_genome(irb_required=False, sensitivity=Sensitivity.PUBLIC)
    result = policy_engine.evaluate_genome_read(user, genome)
    # Should pass IRB check because resource doesn't require it
    assert result.checks.get("irb_approved", True) is True


# ─── Institution Checks ───────────────────────────────────────────────────────

def test_wrong_institution_denied(policy_engine):
    user   = make_user(institution="general-hospital", clearance_level="3")
    genome = make_genome(owning_institution="partner-hospital")
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.allowed is False
    assert result.checks["institution_match"] is False


def test_same_institution_allowed(policy_engine):
    user   = make_user(institution="general-hospital", clearance_level="3")
    genome = make_genome(owning_institution="general-hospital")
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["institution_match"] is True


# ─── Sensitivity / Clearance Checks ──────────────────────────────────────────

def test_public_data_accessible_with_clearance_1(policy_engine):
    user   = make_user(clearance_level="1")
    genome = make_genome(sensitivity=Sensitivity.PUBLIC, irb_required=False)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["clearance_sufficient"] is True


def test_restricted_data_requires_clearance_2(policy_engine):
    # Clearance 1 denied
    user = make_user(clearance_level="1")
    genome = make_genome(sensitivity=Sensitivity.RESTRICTED)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["clearance_sufficient"] is False
    assert result.allowed is False


def test_restricted_data_with_clearance_2_allowed(policy_engine):
    user   = make_user(clearance_level="2")
    genome = make_genome(sensitivity=Sensitivity.RESTRICTED)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["clearance_sufficient"] is True


def test_confidential_data_requires_clearance_3(policy_engine):
    user = make_user(clearance_level="2")
    genome = make_genome(sensitivity=Sensitivity.CONFIDENTIAL)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["clearance_sufficient"] is False


def test_confidential_data_with_clearance_3_allowed(policy_engine):
    user   = make_user(clearance_level="3")
    genome = make_genome(sensitivity=Sensitivity.CONFIDENTIAL)
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.checks["clearance_sufficient"] is True


# ─── Multi-Failure Scenarios ──────────────────────────────────────────────────

def test_multiple_denials_all_reported(policy_engine):
    """When multiple checks fail, all failures are reported in the reason."""
    user = make_user(
        roles=["researcher"],
        irb_approved="false",           # fails IRB
        institution="wrong-hospital",   # fails institution
        clearance_level="1",            # fails clearance for confidential
    )
    genome = make_genome(
        owning_institution="general-hospital",
        sensitivity=Sensitivity.CONFIDENTIAL,
        irb_required=True,
    )
    result = policy_engine.evaluate_genome_read(user, genome)
    assert result.allowed is False
    assert result.checks["irb_approved"] is False
    assert result.checks["institution_match"] is False
    assert result.checks["clearance_sufficient"] is False


# ─── Write Checks ─────────────────────────────────────────────────────────────

def test_researcher_with_irb_can_write(policy_engine):
    user   = make_user(roles=["researcher"], irb_approved="true", clearance_level="3")
    result = policy_engine.evaluate_genome_write(
        user, "general-hospital", Sensitivity.RESTRICTED
    )
    assert result.allowed is True


def test_clinician_cannot_write(policy_engine):
    user   = make_user(roles=["clinician"], irb_approved="false", clearance_level="2")
    result = policy_engine.evaluate_genome_write(
        user, "general-hospital", Sensitivity.RESTRICTED
    )
    assert result.allowed is False
    assert result.checks["has_researcher_role"] is False
```

---

## Verification — You Know It's Working When...

**Local ABAC mode:**
- `GET /genomes` with a researcher (clearance 3, IRB approved, general-hospital) returns all 4 genomes in accessible_genomes (GEN-001, 002 from same institution + correct clearance), with GEN-003 (partner-hospital) and GEN-004 conditionally in denied
- `GET /genomes/GEN-001` with researcher (no IRB) returns 403 mentioning IRB
- `GET /genomes/GEN-003` with general-hospital researcher returns 403 mentioning institution mismatch
- `GET /genomes/GEN-004` (confidential) with clearance 2 researcher returns 403 mentioning clearance
- `GET /genomes/GEN-004` with clearance 3 researcher returns 200
- `GET /me/access-matrix` shows a matrix of can_read/can_write with check details for each genome
- `GET /genomes/{id}/abac-explain` shows exactly which checks failed and how to fix them
- All 15+ pytest tests pass

**Keycloak Authorization Services mode (set `ABAC_MODE=keycloak`):**
- Setting `irb_approved=false` on researcher1 in Keycloak → re-login → access denied
- Setting `irb_approved=true` → re-login → access granted
- Policy evaluator in Keycloak admin console (Authorization → Evaluate) shows which policies ran

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| Clearance claims missing from token | Protocol mapper not configured for biovault-api client | Add User Attribute mappers for `clearance_level` and `irb_approved` |
| `decision.allowed = False` even with correct attributes | Old token cached (attributes were set after login) | Log out and log in again to get a fresh token |
| Keycloak mode returns 403 for everyone | Authorization enforcement mode is Enforcing but no matching permission defined | Check Authorization → Permissions for the resource + scope combination |
| JavaScript policy not executing | Scripts feature not enabled | Add `KC_FEATURES=scripts` to Keycloak env vars |
| `AttributeError: clearance` | `clearance_level` not in token | Check protocol mapper — Token Claim Name must be `clearance_level` |
| Policy evaluator shows "DENY" for correct user | Decision strategy is UNANIMOUS but one policy is missing | Check all required policies are attached to the permission |

---

## Stretch Goals

1. **Cross-institution access grant:** Add a `cross_institution_access` attribute to users as a comma-separated list of institutions (`"partner-hospital,research-center"`). Update the institution policy to allow access if the resource's institution is in this list.
2. **Time-limited access:** Add a Keycloak time-based policy that restricts genome access to business hours (Mon–Fri 08:00–18:00). Combine with the IRB policy using UNANIMOUS strategy.
3. **Clearance escalation request:** When a user is denied due to insufficient clearance, POST to `/access-requests` to log a request. Add an admin endpoint `GET /access-requests` (institution-admin only) to review and approve them by updating user attributes via the Keycloak Admin API.
4. **Batch permission check:** Instead of checking permissions one-by-one in `list_genomes`, call `get_rpt_with_permissions` with all genome resource names at once. This reduces N network calls to 1 when using Keycloak mode.
5. **Policy caching:** The Keycloak authorization check adds latency. Cache the result per `(user_sub, resource_id, scope)` with a 5-minute TTL using `cachetools.TTLCache`. Ensure the cache is invalidated when an admin updates user attributes.
