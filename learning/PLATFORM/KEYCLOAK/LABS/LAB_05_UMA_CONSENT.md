# Lab 05 — UMA 2.0 Patient Consent with Keycloak

> **Objective:** Implement the full UMA 2.0 (User-Managed Access) patient consent flow. Patient Alice uploads her genome, owns it, and controls who can access it. Researcher Dr. Chen requests access. Alice reviews and approves via a consent dashboard. Dr. Chen retries and gets access.

---

## Learning Outcomes

By the end of this lab you will be able to:
- Describe the UMA 2.0 roles: Resource Owner, Resource Server, Authorization Server, Requesting Party, Client
- Register a resource in Keycloak's protection API when a patient uploads data
- Implement the UMA permission ticket flow (API returns 401 + ticket, client extracts ticket)
- Build a patient consent dashboard that lists pending requests and approves/denies them
- Implement the RPT (Requesting Party Token) validation in FastAPI
- Trace the full five-party UMA flow with curl commands

---

## Prerequisites

- Labs 01–04 complete
- `07_AUTHORIZATION_SERVICES.md` — the UMA section specifically
- Lab 03's `biovault` realm with patient, researcher roles and test users

---

## Theory Recap

UMA 2.0 extends OAuth2 with resource ownership. In standard OAuth2 the resource server (your API) decides access rules. In UMA the **resource owner** (the patient) decides — the patient registers their resource with the Authorization Server (Keycloak) and grants or denies access requests from other parties. The flow has five parties: the patient (Alice) is the Resource Owner; BioVault API is the Resource Server; Keycloak is the Authorization Server; Dr. Chen is the Requesting Party; the researcher portal is the Client. When Dr. Chen requests a genome, the API has no permission → issues a permission ticket → Dr. Chen presents the ticket to Keycloak → Keycloak notifies Alice → Alice approves → Dr. Chen gets an RPT that proves access.

---

## UMA Flow Diagram

```
Patient Alice                BioVault API          Keycloak AS        Dr. Chen (Client)
    |                              |                     |                     |
    |-- POST /genome (upload) -->  |                     |                     |
    |                              |-- Register resource -->                   |
    |                              |  POST /authz/protection/resource_set      |
    |                              |<-- resource_id: "genome-alice-001" --     |
    |<-- 201 Created -----------   |                     |                     |
    |                              |                     |                     |
    |                              |                     |    GET /genome/alice-001
    |                              |<----- Bearer: researcher_token -----------|
    |                              |                     |                     |
    |                              | (no permission yet) |                     |
    |                              |-- POST /authz/protection/uma-permission -->|
    |                              |<-- ticket: "UMA-TICKET-xyz" -----------   |
    |                              |                     |                     |
    |    401 + WWW-Authenticate: UMA ticket="UMA-TICKET-xyz"  ------------->   |
    |                              |                     |                     |
    |                              |   POST /token (uma-ticket grant)  ------> |
    |                              |                     |<--- token + ticket   |
    |                              |           (pending approval)              |
    |                              |                     |-- pending request -->|
    |                              |                     |  (stored in KC)      |
    |                              |                     |                     |
    | GET /consent/pending ------> |                     |                     |
    |<-- [request from Dr. Chen]   |                     |                     |
    |                              |                     |                     |
    | POST /consent/approve -----> |                     |                     |
    |                              |-- Create permission -->                   |
    |                              |  POST /authz/protection/permission/ticket |
    |                              |                                           |
    |                              |   (retry) POST /token (uma-ticket grant)->|
    |                              |                     |<--- RPT token ----   |
    |                              |                                           |
    |                              |<----- Bearer: RPT token ----------------  |
    |                              | introspect RPT → permissions include      |
    |                              | genome-alice-001#read ✓                   |
    |                              |-------- 200 Genome data ----------------> |
```

---

## Project Layout

```
lab05/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   ├── auth.py          (from Lab 03)
│   ├── models.py
│   ├── uma.py           ← UMA resource registration and ticket flow
│   ├── consent.py       ← Patient consent dashboard logic
│   └── tests/
│       └── test_uma_flow.py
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

## Keycloak Setup — UMA

### Step 1: Enable UMA on biovault-api client

1. Clients → `biovault-api` → Settings
2. Client authentication: ON
3. Authorization: ON
4. Save

5. Authorization tab → Settings:
   - **User-Managed Access:** ON
   - Policy Enforcement Mode: Enforcing
   - Save

User-Managed Access: ON is the critical setting. It enables:
- Patients can register their own resources
- Patients can see pending access requests in the Account Console
- Patients can approve/deny via API or Account Console

### Step 2: Create GenomeData resource type with scopes

Authorization → Resources → Create:
```
Name:          genome-data-template
Display Name:  Genome Data
Type:          GenomeData
URIs:          (leave empty — we set per-resource URIs when registering dynamically)
Scopes:        read, write, share, delete
```

Note: The scopes defined here become available for all resources of type `GenomeData`.

### Step 3: Get biovault-api Service Account Token

The API uses its service account to interact with the protection API. Get the client secret:

Clients → `biovault-api` → Credentials → Client secret → Copy

Set it as the `CLIENT_SECRET` environment variable.

---

## UMA Module

**`lab05/api/uma.py`**

```python
"""
UMA 2.0 Resource Server implementation for BioVault.

This module handles:
  1. Resource registration — called when a patient uploads a genome
  2. Permission ticket issuance — called when access is attempted without permission
  3. RPT validation — called to verify an RPT contains the required permission
  4. Permission management — called when patient approves/denies a consent request

UMA endpoints:
  Protection API: /realms/{realm}/authz/protection/
    resource_set              → register/list/delete resources
    permission/ticket         → issue permission tickets
    uma-permission            → get permission ticket for a resource
  
  Standard Token endpoint with UMA grant:
    /realms/{realm}/protocol/openid-connect/token
    grant_type=urn:ietf:params:oauth:grant-type:uma-ticket
"""

import os
import logging
from typing import Optional

import httpx
from fastapi import HTTPException, status

logger = logging.getLogger(__name__)

KEYCLOAK_URL  = os.environ.get("KEYCLOAK_URL", "http://localhost:8080")
REALM         = os.environ.get("REALM", "biovault")
CLIENT_ID     = os.environ.get("CLIENT_ID", "biovault-api")
CLIENT_SECRET = os.environ.get("CLIENT_SECRET", "")

PROTECTION_BASE = f"{KEYCLOAK_URL}/realms/{REALM}/authz/protection"
TOKEN_ENDPOINT  = f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/token"
INTROSPECT_URL  = f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/token/introspect"


# ─── Service Account Token ────────────────────────────────────────────────────

_sa_token_cache: Optional[str] = None
_sa_token_expires: float = 0

import time


async def get_service_account_token() -> str:
    """
    Get/refresh the service account token.
    The service account represents the biovault-api client itself.
    Used for all Protection API calls (registering resources, managing permissions).
    """
    global _sa_token_cache, _sa_token_expires
    
    if _sa_token_cache and time.time() < _sa_token_expires - 30:
        return _sa_token_cache
    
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
        token_data = resp.json()
        _sa_token_cache = token_data["access_token"]
        _sa_token_expires = time.time() + token_data.get("expires_in", 300)
        return _sa_token_cache


# ─── Resource Registration ─────────────────────────────────────────────────────

async def register_genome_resource(
    genome_id: str,
    patient_sub: str,
    patient_token: str,
) -> dict:
    """
    Register a genome as a UMA resource when a patient uploads it.
    
    The resource is registered using the PATIENT's token as the owner.
    This is critical: the owner is set based on the token's subject (sub) claim.
    Keycloak uses the owner for the UMA consent flow — the patient will see
    access requests for resources they own.
    
    Parameters:
      genome_id:     unique ID of the genome (e.g., "genome-alice-001")
      patient_sub:   Keycloak user ID of the patient (from token.sub)
      patient_token: the patient's access token (used to set ownership)
    
    Returns the registered resource dict including the Keycloak resource ID.
    """
    resource_data = {
        "name": f"genome:{genome_id}",
        "displayName": f"Genome Sequence {genome_id}",
        "type": "GenomeData",
        "uris": [f"/genomes/{genome_id}"],
        "resource_scopes": [
            {"name": "read"},
            {"name": "write"},
            {"name": "share"},
            {"name": "delete"},
        ],
        # owner_managed_access: true → patients can manage access via Account Console
        "ownerManagedAccess": True,
        # Attributes on the resource (used in policies)
        # These are set at registration time and can be updated later
    }
    
    # Register using the PATIENT's token — this sets the owner
    # If we used the service account token, the service account would be the owner
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            f"{PROTECTION_BASE}/resource_set",
            json=resource_data,
            headers={
                "Authorization": f"Bearer {patient_token}",
                "Content-Type": "application/json",
            },
            timeout=10.0,
        )
        
        if resp.status_code not in (200, 201):
            logger.error(f"Resource registration failed: {resp.status_code} {resp.text}")
            raise HTTPException(
                502,
                f"Failed to register genome resource with authorization server: {resp.text}"
            )
        
        registered = resp.json()
        logger.info(
            f"Genome resource registered: {genome_id} → KC resource_id={registered.get('_id')}"
        )
        return registered


async def get_resource_by_name(resource_name: str) -> Optional[dict]:
    """Look up a registered resource by name using the service account."""
    sa_token = await get_service_account_token()
    async with httpx.AsyncClient() as client:
        resp = await client.get(
            f"{PROTECTION_BASE}/resource_set",
            params={"name": resource_name, "exactName": "true"},
            headers={"Authorization": f"Bearer {sa_token}"},
            timeout=10.0,
        )
        resp.raise_for_status()
        resource_ids = resp.json()   # list of resource IDs
        if not resource_ids:
            return None
        
        # Fetch full resource details
        resource_resp = await client.get(
            f"{PROTECTION_BASE}/resource_set/{resource_ids[0]}",
            headers={"Authorization": f"Bearer {sa_token}"},
            timeout=10.0,
        )
        resource_resp.raise_for_status()
        return resource_resp.json()


async def list_patient_resources(patient_token: str) -> list:
    """
    List all resources owned by the patient.
    Used in the consent dashboard to show the patient what data they own.
    """
    async with httpx.AsyncClient() as client:
        resp = await client.get(
            f"{PROTECTION_BASE}/resource_set",
            params={"owner": "me"},   # "me" = the owner of the token
            headers={"Authorization": f"Bearer {patient_token}"},
            timeout=10.0,
        )
        resp.raise_for_status()
        resource_ids = resp.json()
        
        resources = []
        for rid in resource_ids:
            detail = await client.get(
                f"{PROTECTION_BASE}/resource_set/{rid}",
                headers={"Authorization": f"Bearer {patient_token}"},
                timeout=10.0,
            )
            if detail.status_code == 200:
                resources.append(detail.json())
        
        return resources


# ─── Permission Ticket Flow ────────────────────────────────────────────────────

async def issue_permission_ticket(resource_id: str, scope: str) -> str:
    """
    Issue a UMA permission ticket for a resource + scope.
    
    Called by the Resource Server when a request comes in WITHOUT an RPT
    (or with an RPT that doesn't cover this resource).
    
    The ticket is a short-lived opaque token that the client presents to
    the Authorization Server to initiate the authorization process.
    
    Returns the ticket string.
    """
    sa_token = await get_service_account_token()
    
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            f"{PROTECTION_BASE}/permission",
            json=[
                {
                    "resource_id": resource_id,
                    "resource_scopes": [scope],
                }
            ],
            headers={
                "Authorization": f"Bearer {sa_token}",
                "Content-Type": "application/json",
            },
            timeout=10.0,
        )
        
        if resp.status_code not in (200, 201):
            logger.error(f"Ticket issuance failed: {resp.status_code} {resp.text}")
            raise HTTPException(502, "Could not issue permission ticket")
        
        ticket = resp.json().get("ticket")
        logger.info(f"Permission ticket issued for resource {resource_id}: {ticket[:20]}...")
        return ticket


# ─── Pending Access Requests ──────────────────────────────────────────────────

async def get_pending_requests(patient_token: str) -> list:
    """
    Get list of pending access requests for resources owned by the patient.
    
    These are requests from Requesting Parties (researchers) that have
    presented a permission ticket to Keycloak but not yet been approved.
    
    Uses the UMA permission ticket endpoint with the patient's token.
    """
    async with httpx.AsyncClient() as client:
        resp = await client.get(
            f"{PROTECTION_BASE}/permission/ticket",
            params={"returnNames": "true"},
            headers={"Authorization": f"Bearer {patient_token}"},
            timeout=10.0,
        )
        
        if resp.status_code == 200:
            return resp.json()
        elif resp.status_code == 404:
            return []   # no pending requests
        else:
            logger.warning(f"Could not fetch pending requests: {resp.status_code}")
            return []


async def approve_access_request(
    ticket_id: str,
    patient_token: str,
    scopes: list[str],
) -> dict:
    """
    Patient approves a pending access request.
    
    Creates a permission in Keycloak that grants the requesting party
    access to the resource with the specified scopes.
    
    After approval, the next time the researcher presents the ticket
    (or requests a new RPT), Keycloak will issue an RPT with the permission.
    """
    async with httpx.AsyncClient() as client:
        resp = await client.put(
            f"{PROTECTION_BASE}/permission/ticket/{ticket_id}",
            json={
                "granted": True,
                "scopeNames": scopes,
            },
            headers={
                "Authorization": f"Bearer {patient_token}",
                "Content-Type": "application/json",
            },
            timeout=10.0,
        )
        
        if resp.status_code in (200, 204):
            logger.info(f"Access request {ticket_id} approved by patient")
            return {"status": "approved", "ticket_id": ticket_id, "scopes": scopes}
        else:
            logger.error(f"Approval failed: {resp.status_code} {resp.text}")
            raise HTTPException(502, f"Could not approve request: {resp.text}")


async def deny_access_request(ticket_id: str, patient_token: str) -> dict:
    """Patient denies a pending access request."""
    async with httpx.AsyncClient() as client:
        resp = await client.put(
            f"{PROTECTION_BASE}/permission/ticket/{ticket_id}",
            json={"granted": False},
            headers={
                "Authorization": f"Bearer {patient_token}",
                "Content-Type": "application/json",
            },
            timeout=10.0,
        )
        
        if resp.status_code in (200, 204):
            logger.info(f"Access request {ticket_id} denied by patient")
            return {"status": "denied", "ticket_id": ticket_id}
        else:
            raise HTTPException(502, f"Could not deny request: {resp.text}")


# ─── RPT Validation ───────────────────────────────────────────────────────────

async def introspect_rpt(rpt: str) -> dict:
    """
    Introspect an RPT (Requesting Party Token) using Keycloak's introspection endpoint.
    
    Returns the RPT claims including:
      active: bool
      authorization.permissions: [{rsname, rsid, scopes}]
      sub: the user's sub
    
    Why introspect instead of local JWT validation?
    Because the RPT may have been revoked (patient changed their mind).
    Introspection gives you real-time validity.
    
    For performance: cache the introspection result per RPT with a short TTL (30s).
    """
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            INTROSPECT_URL,
            data={
                "token": rpt,
                "token_type_hint": "requesting_party_token",
            },
            headers={
                "Authorization": f"Bearer {(await get_service_account_token())}",
                "Content-Type": "application/x-www-form-urlencoded",
            },
            timeout=10.0,
        )
        resp.raise_for_status()
        return resp.json()


def check_rpt_has_permission(
    rpt_claims: dict,
    resource_name: str,
    scope: str,
) -> bool:
    """
    Check if an introspected RPT contains a specific permission.
    
    rpt_claims: output of introspect_rpt()
    resource_name: the 'name' field used when the resource was registered
                   e.g., "genome:genome-alice-001"
    scope: the scope to check, e.g., "read"
    """
    if not rpt_claims.get("active"):
        return False
    
    permissions = rpt_claims.get("authorization", {}).get("permissions", [])
    for perm in permissions:
        perm_name = perm.get("rsname", "")
        perm_scopes = perm.get("scopes", [])
        if perm_name == resource_name and scope in perm_scopes:
            return True
    
    return False


# ─── UMA Middleware Helper ─────────────────────────────────────────────────────

async def enforce_uma_access(
    genome_id: str,
    scope: str,
    bearer_token: str,
) -> dict:
    """
    Full UMA enforcement for a request.
    
    This function:
    1. Tries to introspect the bearer token as an RPT
    2. If it has the required permission → allow
    3. If no permission → issue a ticket → raise 401 with WWW-Authenticate header
    
    The caller (FastAPI endpoint) catches the HTTPException and adds the
    WWW-Authenticate header to the response.
    
    Returns the introspected RPT claims if permission is granted.
    Raises HTTPException with the UMA ticket in the WWW-Authenticate header if not.
    """
    resource_name = f"genome:{genome_id}"
    
    # Step 1: Try introspecting the bearer token as an RPT
    try:
        rpt_claims = await introspect_rpt(bearer_token)
    except Exception as e:
        logger.error(f"RPT introspection error: {e}")
        rpt_claims = {"active": False}
    
    # Step 2: Check if the RPT has the required permission
    if rpt_claims.get("active") and check_rpt_has_permission(rpt_claims, resource_name, scope):
        logger.info(f"RPT grants {scope} on {resource_name} to {rpt_claims.get('sub')}")
        return rpt_claims
    
    # Step 3: No permission — look up the resource and issue a ticket
    resource = await get_resource_by_name(resource_name)
    if resource is None:
        raise HTTPException(
            404,
            f"Genome '{genome_id}' not found or not registered as a UMA resource"
        )
    
    resource_id = resource.get("_id")
    ticket = await issue_permission_ticket(resource_id, scope)
    
    # Step 4: Return 401 with the UMA ticket
    # The client uses this ticket to request authorization from Keycloak
    as_uri = f"{KEYCLOAK_URL}/realms/{REALM}"
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail=(
            f"No permission for {scope} on genome:{genome_id}. "
            f"Use the ticket in WWW-Authenticate to request access from the resource owner."
        ),
        headers={
            "WWW-Authenticate": (
                f'UMA realm="{as_uri}",'
                f'as_uri="{as_uri}",'
                f'ticket="{ticket}"'
            )
        },
    )
```

---

## Consent Module

**`lab05/api/consent.py`**

```python
"""
Patient consent dashboard logic.

Provides functions for patients to:
  - View what data they own
  - See pending access requests
  - Approve or deny requests
  - View who currently has access
"""

import logging
from typing import Optional
from fastapi import HTTPException

from uma import (
    list_patient_resources,
    get_pending_requests,
    approve_access_request,
    deny_access_request,
    get_service_account_token,
    KEYCLOAK_URL,
    REALM,
    PROTECTION_BASE,
)
import httpx

logger = logging.getLogger(__name__)


async def get_patient_consent_dashboard(patient_token: str, patient_sub: str) -> dict:
    """
    Return everything a patient needs for their consent dashboard.
    
    - Resources they own
    - Pending access requests
    - Currently granted accesses
    """
    # Resources owned by this patient
    owned_resources = await list_patient_resources(patient_token)
    
    # Pending access requests
    pending = await get_pending_requests(patient_token)
    
    # Format for display
    formatted_resources = []
    for res in owned_resources:
        formatted_resources.append({
            "resource_id": res.get("_id"),
            "name": res.get("name"),
            "display_name": res.get("displayName"),
            "type": res.get("type"),
            "scopes": [s.get("name") for s in res.get("resource_scopes", [])],
        })
    
    formatted_pending = []
    for req in pending:
        formatted_pending.append({
            "ticket_id": req.get("id"),
            "resource_id": req.get("resourceId"),
            "resource_name": req.get("resourceName"),
            "requester": req.get("requester"),     # Keycloak user ID of requester
            "requester_name": req.get("requesterName"),
            "scopes": req.get("scopeNames", []),
            "created_at": req.get("createdAt"),
        })
    
    return {
        "patient_id": patient_sub,
        "owned_resources": formatted_resources,
        "pending_requests": formatted_pending,
        "total_owned": len(formatted_resources),
        "total_pending": len(formatted_pending),
    }


async def grant_access_to_resource(
    resource_id: str,
    requesting_party_sub: str,
    scopes: list[str],
    patient_token: str,
) -> dict:
    """
    Proactively grant access without a pending ticket.
    
    Used when a patient wants to pre-authorize someone
    (e.g., "I always want to allow Dr. Chen to read my data").
    
    This creates a Keycloak permission directly.
    """
    sa_token = await get_service_account_token()
    
    # Create a user-based permission for this specific requester on this specific resource
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            f"{PROTECTION_BASE}/permission/ticket",
            json={
                "resource": resource_id,
                "requester": requesting_party_sub,
                "scopeNames": scopes,
                "granted": True,
            },
            headers={
                "Authorization": f"Bearer {patient_token}",
                "Content-Type": "application/json",
            },
            timeout=10.0,
        )
        
        if resp.status_code in (200, 201):
            return {
                "status": "granted",
                "resource_id": resource_id,
                "requester": requesting_party_sub,
                "scopes": scopes,
            }
        else:
            raise HTTPException(502, f"Could not grant access: {resp.text}")


async def revoke_access(
    resource_id: str,
    requesting_party_sub: str,
    patient_token: str,
) -> dict:
    """
    Revoke a previously granted access.
    
    This deletes the permission from Keycloak.
    The next time the requester tries to use their RPT, it will
    be invalid (introspection returns active=false for that permission).
    """
    async with httpx.AsyncClient() as client:
        resp = await client.delete(
            f"{PROTECTION_BASE}/permission/ticket",
            params={
                "resource": resource_id,
                "requester": requesting_party_sub,
            },
            headers={"Authorization": f"Bearer {patient_token}"},
            timeout=10.0,
        )
        
        if resp.status_code in (200, 204):
            return {"status": "revoked", "resource_id": resource_id}
        else:
            raise HTTPException(502, f"Could not revoke access: {resp.text}")
```

---

## Main Application

**`lab05/api/main.py`**

```python
"""
BioVault API — Lab 05 UMA 2.0 Patient Consent.

Endpoints:

PATIENT (uploads and controls):
  POST /genome                   → patient uploads genome → registers UMA resource
  GET  /consent/dashboard        → patient's consent dashboard (what they own + pending)
  GET  /consent/pending          → list pending access requests for this patient
  POST /consent/approve/{ticket} → patient approves a request
  POST /consent/deny/{ticket}    → patient denies a request
  POST /consent/grant            → patient proactively grants access to someone
  DELETE /consent/revoke         → patient revokes a previously granted access

RESEARCHER (requests access):
  GET /genome/{id}               → request access (may return 401 + UMA ticket)
  POST /genome/{id}/access-token → exchange UMA ticket for RPT
  
SHARED:
  GET /health
  GET /me
"""

import os
import logging
from typing import Optional, Annotated

from fastapi import FastAPI, HTTPException, Depends, Header, status, Request
from fastapi.responses import JSONResponse
from pydantic import BaseModel

import uvicorn

from auth import get_current_user
from models import TokenData
from uma import (
    register_genome_resource,
    enforce_uma_access,
    introspect_rpt,
    check_rpt_has_permission,
    issue_permission_ticket,
    get_resource_by_name,
    KEYCLOAK_URL,
    REALM,
    CLIENT_ID,
    TOKEN_ENDPOINT,
)
from consent import (
    get_patient_consent_dashboard,
    grant_access_to_resource,
    revoke_access,
    approve_access_request,
    deny_access_request,
)

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(title="BioVault UMA Consent", description="Patient-controlled genomic data access")


# ─── In-memory genome store ───────────────────────────────────────────────────
# Maps genome_id → {data, owner_sub, keycloak_resource_id}
GENOME_STORE: dict[str, dict] = {}


# ─── Request Models ───────────────────────────────────────────────────────────

class GenomeUpload(BaseModel):
    genome_id: str
    reference: str = "GRCh38"
    variant_count: int
    notes: Optional[str] = None


class ApproveRequest(BaseModel):
    scopes: list[str] = ["read"]


class GrantAccessRequest(BaseModel):
    resource_id: str
    requesting_party_sub: str
    scopes: list[str] = ["read"]


class RevokeRequest(BaseModel):
    resource_id: str
    requesting_party_sub: str


# ─── Helper: extract raw Bearer token ────────────────────────────────────────

def extract_bearer_token(authorization: Optional[str]) -> str:
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(401, "Missing Bearer token")
    return authorization[7:]


# ─── Public ───────────────────────────────────────────────────────────────────

@app.get("/health")
async def health():
    return {
        "status": "healthy",
        "uma_enabled": True,
        "keycloak_url": KEYCLOAK_URL,
        "realm": REALM,
    }


# ─── Patient: Upload Genome ───────────────────────────────────────────────────

@app.post("/genome", status_code=201, summary="Patient uploads genome (registers UMA resource)")
async def upload_genome(
    upload: GenomeUpload,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Patient uploads a genome sequence.
    
    On upload:
    1. Store the genome data
    2. Register a UMA resource in Keycloak with the patient as owner
    3. The patient's Keycloak user ID becomes the resource owner
    
    After this, the patient can see the resource in their Account Console
    and manage who has access.
    
    Only patients can upload (require patient role).
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can upload their own genome data")
    
    raw_token = extract_bearer_token(authorization)
    
    # Register the resource in Keycloak using the patient's token
    # This sets the patient as the owner
    registered = await register_genome_resource(
        genome_id=upload.genome_id,
        patient_sub=user.sub,
        patient_token=raw_token,
    )
    
    # Store genome data locally
    GENOME_STORE[upload.genome_id] = {
        "genome_id": upload.genome_id,
        "owner_sub": user.sub,
        "owner_username": user.preferred_username,
        "keycloak_resource_id": registered.get("_id"),
        "reference": upload.reference,
        "variant_count": upload.variant_count,
        "notes": upload.notes,
    }
    
    logger.info(f"Patient {user.sub} uploaded genome {upload.genome_id}")
    
    return {
        "message": "Genome uploaded successfully",
        "genome_id": upload.genome_id,
        "owner": user.preferred_username,
        "keycloak_resource_id": registered.get("_id"),
        "uma_resource_name": f"genome:{upload.genome_id}",
        "access_control": (
            "You own this resource. Other users must request access. "
            "View and approve requests at GET /consent/dashboard"
        ),
    }


# ─── Researcher: Request Genome Access ───────────────────────────────────────

@app.get("/genome/{genome_id}", summary="Request access to a genome (UMA flow)")
async def get_genome(
    genome_id: str,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Researcher requests a genome.
    
    Flow:
    1. Researcher presents their Bearer access token
    2. API tries to introspect it as an RPT
    3. If RPT has genome:{id}#read permission → return data
    4. If no permission → issue permission ticket → return 401 + WWW-Authenticate
    5. Researcher's client presents ticket to Keycloak token endpoint
    6. Keycloak notifies patient → patient approves
    7. Researcher gets RPT → retries this endpoint → step 3 succeeds
    
    The WWW-Authenticate header tells the client:
      - Which Authorization Server to use (as_uri)
      - The ticket to present (ticket)
    """
    if genome_id not in GENOME_STORE:
        raise HTTPException(404, f"Genome '{genome_id}' not found")
    
    raw_token = extract_bearer_token(authorization)
    
    # This either returns RPT claims (success) or raises 401 with UMA ticket
    rpt_claims = await enforce_uma_access(
        genome_id=genome_id,
        scope="read",
        bearer_token=raw_token,
    )
    
    # Permission granted — return the data
    genome = GENOME_STORE[genome_id]
    return {
        "genome_id": genome["genome_id"],
        "reference": genome["reference"],
        "variant_count": genome["variant_count"],
        "notes": genome["notes"],
        "owner": genome["owner_username"],
        "access_granted_to": rpt_claims.get("sub"),
        "permission_source": "UMA RPT",
    }


@app.get("/genome/{genome_id}/status", summary="Check access status for a genome")
async def check_genome_access_status(
    genome_id: str,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Check whether the current user has RPT access to a genome.
    Returns status without initiating the UMA ticket flow.
    
    Useful for researchers to poll "has my request been approved yet?"
    """
    if genome_id not in GENOME_STORE:
        raise HTTPException(404, f"Genome '{genome_id}' not found")
    
    raw_token = extract_bearer_token(authorization)
    
    try:
        rpt_claims = await introspect_rpt(raw_token)
        resource_name = f"genome:{genome_id}"
        has_permission = check_rpt_has_permission(rpt_claims, resource_name, "read")
        
        return {
            "genome_id": genome_id,
            "access_status": "granted" if has_permission else "pending",
            "has_read_permission": has_permission,
            "token_active": rpt_claims.get("active", False),
            "hint": (
                "Access granted. Call GET /genome/{id} with this RPT."
                if has_permission
                else "Request is pending patient approval. Retry after the patient approves."
            ),
        }
    except Exception as e:
        return {
            "genome_id": genome_id,
            "access_status": "unknown",
            "has_read_permission": False,
            "error": str(e),
        }


# ─── Patient: Consent Dashboard ───────────────────────────────────────────────

@app.get("/consent/dashboard", summary="Patient consent dashboard")
async def consent_dashboard(
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Patient's consent dashboard.
    Shows owned resources and pending access requests.
    
    Only patients can access this.
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can access the consent dashboard")
    
    raw_token = extract_bearer_token(authorization)
    dashboard = await get_patient_consent_dashboard(raw_token, user.sub)
    return dashboard


@app.get("/consent/pending", summary="List pending access requests")
async def list_pending_requests(
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    List access requests pending patient approval.
    These are researchers who have presented a ticket to Keycloak
    but whose request hasn't been approved or denied yet.
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can view consent requests")
    
    raw_token = extract_bearer_token(authorization)
    from uma import get_pending_requests
    pending = await get_pending_requests(raw_token)
    
    return {
        "pending_requests": pending,
        "total": len(pending),
        "how_to_approve": "POST /consent/approve/{ticket_id} with body {\"scopes\": [\"read\"]}",
        "how_to_deny": "POST /consent/deny/{ticket_id}",
    }


@app.post("/consent/approve/{ticket_id}", summary="Patient approves a consent request")
async def approve_request(
    ticket_id: str,
    body: ApproveRequest,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Patient approves an access request identified by ticket_id.
    
    After approval:
    - The requesting party can get an RPT from Keycloak
    - The RPT will contain the permission: [{rsname: "genome:...", scopes: ["read"]}]
    - The researcher can then call GET /genome/{id} with the RPT
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can approve consent requests")
    
    raw_token = extract_bearer_token(authorization)
    result = await approve_access_request(ticket_id, raw_token, body.scopes)
    
    return {
        "message": "Access request approved",
        "ticket_id": ticket_id,
        "granted_scopes": body.scopes,
        "next_step": (
            "The researcher can now call Keycloak's token endpoint with "
            "grant_type=urn:ietf:params:oauth:grant-type:uma-ticket "
            "to get an RPT, then retry GET /genome/{id}"
        ),
    }


@app.post("/consent/deny/{ticket_id}", summary="Patient denies a consent request")
async def deny_request(
    ticket_id: str,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """Patient denies an access request."""
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can deny consent requests")
    
    raw_token = extract_bearer_token(authorization)
    result = await deny_access_request(ticket_id, raw_token)
    
    return {
        "message": "Access request denied",
        "ticket_id": ticket_id,
    }


@app.post("/consent/grant", summary="Patient proactively grants access")
async def proactive_grant(
    grant: GrantAccessRequest,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Patient proactively grants access to a specific researcher
    without waiting for them to request it first.
    
    Use when patient wants to share data pre-emptively
    (e.g., with their treating physician).
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can grant access")
    
    raw_token = extract_bearer_token(authorization)
    result = await grant_access_to_resource(
        resource_id=grant.resource_id,
        requesting_party_sub=grant.requesting_party_sub,
        scopes=grant.scopes,
        patient_token=raw_token,
    )
    return result


@app.delete("/consent/revoke", summary="Patient revokes previously granted access")
async def revoke_granted_access(
    revoke: RevokeRequest,
    user: TokenData = Depends(get_current_user),
    authorization: Annotated[Optional[str], Header()] = None,
):
    """
    Patient revokes access they previously granted.
    
    After revocation:
    - The researcher's existing RPT becomes invalid for this resource
    - Introspection returns active=false for that permission
    - The researcher must re-request access
    
    This is the patient's right to withdraw consent — a GDPR requirement.
    """
    if not user.has_role("patient"):
        raise HTTPException(403, "Only patients can revoke consent")
    
    raw_token = extract_bearer_token(authorization)
    result = await revoke_access(
        resource_id=revoke.resource_id,
        requesting_party_sub=revoke.requesting_party_sub,
        patient_token=raw_token,
    )
    return {
        "message": "Access revoked successfully",
        "resource_id": revoke.resource_id,
        "note": "Existing RPTs for this resource are immediately invalidated",
    }


@app.get("/me")
async def who_am_i(user: TokenData = Depends(get_current_user)):
    return {
        "sub": user.sub,
        "email": user.email,
        "preferred_username": user.preferred_username,
        "roles": user.realm_roles,
        "institution": user.institution,
    }


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000, reload=True)
```

---

## Testing the Complete Flow with curl

These curl commands walk through the entire UMA flow. Run them in order.

### Prerequisites: Get Tokens

```bash
KEYCLOAK="http://localhost:8080"
REALM="biovault"
API="http://localhost:8000"
CLIENT_ID="biovault-api"
CLIENT_SECRET="your-secret-here"

# Get patient Alice's token (direct grant — for testing only)
ALICE_TOKEN=$(curl -s -X POST \
  "${KEYCLOAK}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" \
  -d "client_id=${CLIENT_ID}" \
  -d "client_secret=${CLIENT_SECRET}" \
  -d "username=patient1" \
  -d "password=patient123" \
  -d "scope=openid" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

echo "Alice token: ${ALICE_TOKEN:0:40}..."

# Get researcher Dr. Chen's token
CHEN_TOKEN=$(curl -s -X POST \
  "${KEYCLOAK}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" \
  -d "client_id=${CLIENT_ID}" \
  -d "client_secret=${CLIENT_SECRET}" \
  -d "username=researcher1" \
  -d "password=research123" \
  -d "scope=openid" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

echo "Dr. Chen token: ${CHEN_TOKEN:0:40}..."
```

### Step 1: Alice uploads her genome

```bash
echo "=== Step 1: Alice uploads genome ==="

curl -s -X POST "${API}/genome" \
  -H "Authorization: Bearer ${ALICE_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "genome_id": "genome-alice-001",
    "reference": "GRCh38",
    "variant_count": 4821043,
    "notes": "Alice primary genome sequence"
  }' | python3 -m json.tool

# Expected: 201 Created with keycloak_resource_id
```

### Step 2: Dr. Chen tries to access — gets 401 + ticket

```bash
echo "=== Step 2: Dr. Chen requests genome (will get 401 + UMA ticket) ==="

RESPONSE=$(curl -s -w "\nHTTP_STATUS:%{http_code}" \
  "${API}/genome/genome-alice-001" \
  -H "Authorization: Bearer ${CHEN_TOKEN}")

HTTP_STATUS=$(echo "$RESPONSE" | grep "HTTP_STATUS" | cut -d: -f2)
BODY=$(echo "$RESPONSE" | grep -v "HTTP_STATUS")

echo "HTTP Status: $HTTP_STATUS"
echo "Body: $BODY"

# Extract the UMA ticket from the WWW-Authenticate header
TICKET=$(curl -s -o /dev/null -D - \
  "${API}/genome/genome-alice-001" \
  -H "Authorization: Bearer ${CHEN_TOKEN}" \
  | grep -i "www-authenticate" \
  | grep -o 'ticket="[^"]*"' \
  | cut -d'"' -f2)

echo "UMA Ticket: $TICKET"
```

### Step 3: Dr. Chen presents ticket to Keycloak

```bash
echo "=== Step 3: Dr. Chen exchanges ticket for RPT ==="

# Note: This may return "request_submitted" if patient hasn't approved yet
RPT_RESPONSE=$(curl -s -X POST \
  "${KEYCLOAK}/realms/${REALM}/protocol/openid-connect/token" \
  -H "Authorization: Bearer ${CHEN_TOKEN}" \
  -d "grant_type=urn:ietf:params:oauth:grant-type:uma-ticket" \
  -d "ticket=${TICKET}" \
  -d "client_id=${CLIENT_ID}" \
  -d "client_secret=${CLIENT_SECRET}")

echo "Keycloak response: $RPT_RESPONSE" | python3 -m json.tool 2>/dev/null || echo "$RPT_RESPONSE"
# Likely: { "error": "request_submitted" } — Alice hasn't approved yet
```

### Step 4: Alice views and approves the request

```bash
echo "=== Step 4: Alice checks her consent dashboard ==="

curl -s "${API}/consent/dashboard" \
  -H "Authorization: Bearer ${ALICE_TOKEN}" \
  | python3 -m json.tool

echo ""
echo "=== Step 4b: Alice views pending requests ==="
PENDING=$(curl -s "${API}/consent/pending" \
  -H "Authorization: Bearer ${ALICE_TOKEN}")
echo $PENDING | python3 -m json.tool

# Extract the ticket ID from the first pending request
TICKET_ID=$(echo $PENDING | python3 -c "
import sys, json
data = json.load(sys.stdin)
reqs = data.get('pending_requests', [])
if reqs:
    print(reqs[0].get('id', 'no-id'))
else:
    print('no-pending-requests')
")

echo "Ticket ID to approve: $TICKET_ID"

echo ""
echo "=== Step 4c: Alice approves the request ==="
curl -s -X POST "${API}/consent/approve/${TICKET_ID}" \
  -H "Authorization: Bearer ${ALICE_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"scopes": ["read"]}' \
  | python3 -m json.tool
```

### Step 5: Dr. Chen retries and gets access

```bash
echo "=== Step 5: Dr. Chen gets RPT after approval ==="

RPT=$(curl -s -X POST \
  "${KEYCLOAK}/realms/${REALM}/protocol/openid-connect/token" \
  -H "Authorization: Bearer ${CHEN_TOKEN}" \
  -d "grant_type=urn:ietf:params:oauth:grant-type:uma-ticket" \
  -d "ticket=${TICKET}" \
  -d "client_id=${CLIENT_ID}" \
  -d "client_secret=${CLIENT_SECRET}" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('access_token','ERROR:'+str(d)))")

echo "RPT: ${RPT:0:60}..."

echo ""
echo "=== Step 5b: Dr. Chen accesses genome with RPT ==="
curl -s "${API}/genome/genome-alice-001" \
  -H "Authorization: Bearer ${RPT}" \
  | python3 -m json.tool

# Expected: 200 with genome data!
```

### Step 6: Alice revokes access

```bash
echo "=== Step 6: Alice revokes Dr. Chen's access ==="

# First, get the Keycloak resource ID
RESOURCE_ID=$(curl -s "${API}/consent/dashboard" \
  -H "Authorization: Bearer ${ALICE_TOKEN}" \
  | python3 -c "
import sys, json
data = json.load(sys.stdin)
resources = data.get('owned_resources', [])
if resources:
    print(resources[0].get('resource_id', ''))
")

# Get Dr. Chen's user ID from his token claims
CHEN_SUB=$(echo $CHEN_TOKEN | python3 -c "
import sys, json, base64
token = input()
payload = token.split('.')[1]
pad = len(payload) % 4
if pad: payload += '=' * (4 - pad)
claims = json.loads(base64.urlsafe_b64decode(payload))
print(claims.get('sub', ''))
")

echo "Revoking resource $RESOURCE_ID for user $CHEN_SUB"

curl -s -X DELETE "${API}/consent/revoke" \
  -H "Authorization: Bearer ${ALICE_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"resource_id\": \"${RESOURCE_ID}\", \"requesting_party_sub\": \"${CHEN_SUB}\"}" \
  | python3 -m json.tool

echo ""
echo "=== Step 6b: Dr. Chen tries the RPT again after revocation ==="
curl -s "${API}/genome/genome-alice-001" \
  -H "Authorization: Bearer ${RPT}" \
  | python3 -m json.tool

# Expected: 401 — RPT is still valid but permission was revoked
```

---

## Verification — You Know It's Working When...

- `POST /genome` by Alice (patient role) returns 201 with a `keycloak_resource_id`
- `GET /genome/genome-alice-001` by Dr. Chen (researcher token, no RPT) returns HTTP 401 with `WWW-Authenticate: UMA realm="...",ticket="..."` header
- The 401 header contains a valid `ticket=` value (a long random-looking string)
- Presenting the ticket to Keycloak's token endpoint returns `{"error": "request_submitted"}` before approval
- `GET /consent/pending` by Alice returns the pending request with Dr. Chen's user info
- After `POST /consent/approve/{ticket_id}`, Keycloak's token endpoint returns an `access_token` (the RPT)
- The RPT decoded at jwt.io contains `"authorization": {"permissions": [{"rsname": "genome:genome-alice-001", "scopes": ["read"]}]}`
- `GET /genome/genome-alice-001` with the RPT returns 200 with genome data
- After Alice calls `DELETE /consent/revoke`, Dr. Chen's next request with the old RPT returns 401

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| 502 on POST /genome ("Failed to register resource") | Service account missing UMA manage permission | Enable "User-Managed Access: ON" on the client and grant `uma_protection` scope to service account |
| `{"error": "invalid_resource"}` from Keycloak | Resource not found by name | Verify the resource was registered; check `get_resource_by_name` returns the right ID |
| `{"error": "request_submitted"}` never changes | Patient not approving via the API | Call `/consent/approve/{ticket_id}` or approve in Keycloak Account Console |
| RPT has empty `authorization.permissions` | Permission ticket expired before patient approved | Re-initiate the flow — tickets have short TTLs (typically 5 minutes) |
| `{"active": false}` on RPT introspection | RPT expired (default 5 min) or permission revoked | Dr. Chen must re-request: present a new ticket to Keycloak |
| 403 on consent endpoints | User doesn't have patient role | Assign `patient` role in Keycloak to the user |
| Client secret wrong | CLIENT_SECRET env var not set | Copy client secret from Keycloak → Clients → biovault-api → Credentials |

---

## Stretch Goals

1. **Keycloak Account Console:** Log in to `http://localhost:8080/realms/biovault/account` as patient1. Navigate to "My Resources" — you should see the genome registered in this lab. Approve the pending request through the UI instead of the API. Verify Dr. Chen can now access the data.
2. **Time-limited access:** When Alice approves a request, add an expiry. Use a Keycloak time-based policy: create a policy with `notOnOrAfter = now + 30 days` and attach it to the UMA permission. When the time expires, introspection returns `active=false`.
3. **Email notification:** When a new access request is pending, trigger an email to Alice. Use Keycloak's email settings and a custom event listener (SPI) or implement it in your API by polling `/consent/pending` on a background task.
4. **Multi-resource RPT:** When Dr. Chen needs access to multiple genomes, batch the permission requests: present multiple `permission=resource1#read&permission=resource2#read` to the token endpoint. This gets an RPT covering all approved resources in one call.
5. **Consent audit log:** Add a consent_events table (or in-memory log) that records every `approve`, `deny`, `revoke` with timestamp, patient, requester, and resource. Expose it at `GET /consent/audit` (patient role only).
