# Lab 03 — Role-Based Access Control in FastAPI

> **Objective:** Implement a clean, reusable RBAC system in FastAPI using Keycloak JWT claims. Build a dependency factory pattern that makes role enforcement a single decorator, covering multiple roles, composite role logic, and proper error semantics.

---

## Learning Outcomes

By the end of this lab you will be able to:
- Extract and validate Keycloak realm roles and client roles from JWT claims
- Build a `get_current_user` FastAPI dependency that validates tokens against the Keycloak JWKS
- Build a `require_role` dependency factory that is reusable across all endpoints
- Distinguish between `require_any_role` and `require_all_roles` logic
- Return semantically correct HTTP 401, 403, and 422 responses
- Write httpx-based tests with mocked JWTs for each role scenario
- Identify the classic mistake of checking roles in the frontend instead of the API

---

## Prerequisites

- Lab 01 complete (understand JWT structure and validation)
- Lab 02 complete (Keycloak running, biovault realm configured, users and roles created)
- `04_USERS_ROLES_GROUPS.md` and `02_OIDC_AND_OAUTH2.md` read

---

## Theory Recap

RBAC in Keycloak works by embedding realm roles in the JWT under `realm_access.roles` and client-specific roles under `resource_access.{client_id}.roles`. Your API's job is to validate the token's signature (using the JWKS), check standard claims (`exp`, `iss`, `aud`), then read these role arrays to authorize the request. The dependency injection pattern in FastAPI is ideal for this: you define `get_current_user` once, then build specialized dependencies like `require_role("researcher")` that compose on top of it. This ensures every protected endpoint is a single line of code while maintaining consistency — the check happens in the API, not in the frontend, where JavaScript can be bypassed.

---

## BioVault Roles

| Role | Who has it | What they can do |
|---|---|---|
| `patient` | Patients (data subjects) | View their own data |
| `researcher` | Approved researchers | Read genome data, upload analyses |
| `clinician` | Hospital clinicians | Read patient genome data, submit clinical notes |
| `institution-admin` | Hospital/institution admins | Manage users, view audit logs, export data |

---

## Project Layout

```
lab03/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   ├── auth.py          ← all auth logic lives here
│   ├── models.py        ← Pydantic models
│   └── tests/
│       └── test_rbac.py
```

---

## Docker Compose

**`lab03/docker-compose.yml`**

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
      CLIENT_SECRET: ""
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

## Keycloak Setup for Lab 03

If you completed Lab 02, the `biovault` realm and test users exist. Add the following.

### Create all four BioVault roles

In the `biovault` realm:
1. **Realm roles** → Create: `patient`
2. **Realm roles** → Create: `researcher`
3. **Realm roles** → Create: `clinician`
4. **Realm roles** → Create: `institution-admin`

### Create test users with different roles

| Username | Password | Role |
|---|---|---|
| `researcher1` | `research123` | `researcher` |
| `clinician1` | `clinic123` | `clinician` |
| `patient1` | `patient123` | `patient` |
| `admin1` | `admin123` | `institution-admin` |
| `dual1` | `dual123` | `researcher` + `clinician` |

For each user: Users → Create → set credentials → Role mapping → Assign role.

### Create a confidential API client

The resource server (the API) should be a confidential client so it can use its own service account to fetch JWKS and do introspection:

1. Clients → Create client
2. Client ID: `biovault-api`
3. Client authentication: ON (confidential)
4. Standard flow: OFF, Service accounts roles: ON (for M2M)
5. Save → go to Credentials tab → copy the client secret

Add the secret to docker-compose `CLIENT_SECRET` env var. (The API uses it for token introspection in the stretch goal.)

### Add `institution` custom claim

If not done in Lab 02, add the User Attribute protocol mapper for `institution` on the `biovault-api` client scope (see Lab 02 setup steps).

Set attributes on your users:
- `researcher1` → `institution: general-hospital`
- `clinician1`  → `institution: general-hospital`
- `admin1`      → `institution: general-hospital`
- `patient1`    → `institution: general-hospital`

---

## Models

**`lab03/api/models.py`**

```python
"""
Pydantic models for BioVault token data and API responses.
"""

from pydantic import BaseModel, Field
from typing import Optional


class RealmAccess(BaseModel):
    """Keycloak realm roles embedded in the JWT."""
    roles: list[str] = Field(default_factory=list)


class ResourceAccess(BaseModel):
    """Keycloak client roles embedded in the JWT."""
    roles: list[str] = Field(default_factory=list)


class TokenData(BaseModel):
    """
    Validated and typed representation of a Keycloak access token payload.
    
    We extract only the fields we care about. Extra fields in the JWT are ignored.
    This is intentional — don't expose raw JWT claims to your application code.
    """
    sub: str                                  # user ID (UUID in Keycloak)
    iss: str                                  # issuer — Keycloak realm URL
    aud: str | list[str]                      # audience
    exp: int                                  # expiry timestamp
    iat: int                                  # issued-at timestamp

    email: Optional[str] = None
    preferred_username: Optional[str] = None
    name: Optional[str] = None

    realm_access: RealmAccess = Field(default_factory=RealmAccess)
    resource_access: dict[str, ResourceAccess] = Field(default_factory=dict)

    # Custom BioVault claims (added via protocol mappers)
    institution: Optional[str] = None
    irb_approved: Optional[str] = None       # "true" or "false" (string from KC)

    @property
    def realm_roles(self) -> list[str]:
        """Convenience accessor for realm-level roles."""
        return self.realm_access.roles

    @property
    def has_irb_approval(self) -> bool:
        return self.irb_approved == "true"

    def has_role(self, role: str) -> bool:
        return role in self.realm_roles

    def has_any_role(self, *roles: str) -> bool:
        return any(self.has_role(r) for r in roles)

    def has_all_roles(self, *roles: str) -> bool:
        return all(self.has_role(r) for r in roles)

    def get_client_roles(self, client_id: str) -> list[str]:
        """Get roles for a specific client (resource_access.{client_id}.roles)."""
        client_access = self.resource_access.get(client_id)
        if client_access is None:
            return []
        return client_access.roles

    class Config:
        # Allow fields not in the model to be ignored (JWT has many extra claims)
        extra = "ignore"
```

---

## Auth Module

**`lab03/api/auth.py`**

```python
"""
BioVault authentication and authorization module.

Provides:
  - get_current_user: validates JWT, returns TokenData
  - require_role(role): dependency factory — requires exactly this role
  - require_any_role(*roles): at least one of these roles
  - require_all_roles(*roles): all of these roles
  - optional_user: returns user if authenticated, None if not

Design decisions:
  - JWKS cached at startup, refreshed on unknown kid
  - Algorithm pinned to RS256 — never accept alg:none or HS256
  - All claim validation is explicit (iss, aud, exp)
  - 401 = unauthenticated (no/invalid/expired token)
  - 403 = authenticated but not authorized (wrong roles)
  - 422 = token structurally malformed (bad JSON, wrong type in claim)
"""

import os
import time
import logging
from typing import Optional, Annotated
from functools import lru_cache

import httpx
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError
from pydantic import ValidationError

from models import TokenData


logger = logging.getLogger(__name__)

# ─── Configuration ─────────────────────────────────────────────────────────────

KEYCLOAK_URL = os.environ.get("KEYCLOAK_URL", "http://localhost:8080")
REALM        = os.environ.get("REALM", "biovault")
CLIENT_ID    = os.environ.get("CLIENT_ID", "biovault-api")

ISSUER   = f"{KEYCLOAK_URL}/realms/{REALM}"
JWKS_URL = f"{ISSUER}/protocol/openid-connect/certs"

ALLOWED_ALGORITHMS = ["RS256"]    # explicit allowlist — never changes


# ─── JWKS Cache ────────────────────────────────────────────────────────────────

class JWKSCache:
    """
    Thread-safe JWKS cache.
    
    Strategy:
    - Fetch once at startup
    - Return cached on every token validation
    - Refresh when a token presents a kid not in the cache
      (indicates key rotation happened — Keycloak rotates every ~30 days)
    - Hard refresh every 1 hour regardless
    """
    
    def __init__(self, jwks_url: str, ttl: int = 3600):
        self._url  = jwks_url
        self._ttl  = ttl
        self._data: Optional[dict] = None
        self._fetched_at: float = 0

    async def get(self) -> dict:
        if self._data is None or (time.time() - self._fetched_at) > self._ttl:
            await self._fetch()
        return self._data

    async def force_refresh(self):
        """Force a cache refresh (call when unknown kid encountered)."""
        await self._fetch()

    async def _fetch(self):
        logger.info(f"Fetching JWKS from {self._url}")
        async with httpx.AsyncClient() as client:
            try:
                response = await client.get(self._url, timeout=10.0)
                response.raise_for_status()
                self._data = response.json()
                self._fetched_at = time.time()
                kids = [k.get("kid") for k in self._data.get("keys", [])]
                logger.info(f"JWKS cached. Key IDs: {kids}")
            except httpx.HTTPError as e:
                logger.error(f"Failed to fetch JWKS: {e}")
                if self._data is None:
                    raise HTTPException(
                        status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
                        detail="Authentication service unavailable. Cannot fetch public keys.",
                    )
                # Use stale cache rather than hard-failing
                logger.warning("Using stale JWKS cache due to fetch failure")


# Module-level cache instance
_jwks_cache = JWKSCache(JWKS_URL)


# ─── Core Token Validation ─────────────────────────────────────────────────────

async def _validate_token(token: str) -> TokenData:
    """
    Validate a Keycloak JWT access token. Returns TokenData on success.
    
    Raises:
        HTTPException(401): token missing, expired, invalid signature, wrong issuer/audience
        HTTPException(422): token structurally valid JWT but wrong claim types
    """
    # Step 1: Decode header WITHOUT verification to extract kid and alg
    try:
        unverified_header = jwt.get_unverified_header(token)
    except JWTError as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=f"Malformed token: {e}",
            headers={"WWW-Authenticate": "Bearer"},
        )

    token_alg = unverified_header.get("alg", "")
    token_kid = unverified_header.get("kid", "")

    # Step 2: Reject disallowed algorithms IMMEDIATELY, before doing anything else
    # This prevents alg:none and algorithm confusion attacks
    if token_alg not in ALLOWED_ALGORITHMS:
        logger.warning(f"Token rejected: algorithm '{token_alg}' not in allowlist")
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=f"Algorithm '{token_alg}' is not accepted. Expected RS256.",
            headers={"WWW-Authenticate": "Bearer"},
        )

    # Step 3: Find the matching public key by kid
    jwks = await _jwks_cache.get()
    matching_key = _find_key_by_kid(jwks, token_kid)

    if matching_key is None:
        # Try refreshing JWKS in case of key rotation
        logger.info(f"kid '{token_kid}' not found in cache — refreshing JWKS")
        await _jwks_cache.force_refresh()
        jwks = await _jwks_cache.get()
        matching_key = _find_key_by_kid(jwks, token_kid)

    if matching_key is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=f"No public key found for kid='{token_kid}'. Token may be from a different realm.",
            headers={"WWW-Authenticate": "Bearer"},
        )

    # Step 4: Validate the token (signature + all claims)
    try:
        raw_claims = jwt.decode(
            token,
            matching_key,
            algorithms=ALLOWED_ALGORITHMS,    # explicit pin
            audience=CLIENT_ID,               # checks aud claim
            issuer=ISSUER,                    # checks iss claim
            options={
                "verify_exp": True,
                "verify_iat": True,
                "require_aud": True,
                "require_exp": True,
            },
        )
    except JWTError as e:
        error_str = str(e).lower()
        # Provide specific error messages for common failures
        if "expired" in error_str:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Token has expired. Please log in again.",
                headers={"WWW-Authenticate": "Bearer error=\"invalid_token\", error_description=\"Token expired\""},
            )
        elif "audience" in error_str:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail=f"Token audience mismatch. This token is not intended for this API.",
                headers={"WWW-Authenticate": "Bearer"},
            )
        elif "issuer" in error_str:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Token issuer mismatch. Token was not issued by the expected Keycloak realm.",
                headers={"WWW-Authenticate": "Bearer"},
            )
        else:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail=f"Invalid token: {e}",
                headers={"WWW-Authenticate": "Bearer"},
            )

    # Step 5: Parse claims into a typed model
    # ValidationError here = JWT is valid but has wrong shape (e.g., roles is a string instead of list)
    try:
        token_data = TokenData(**raw_claims)
    except ValidationError as e:
        logger.error(f"Token claim validation failed: {e}")
        raise HTTPException(
            status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
            detail=f"Token claims have unexpected structure: {e}",
        )

    return token_data


def _find_key_by_kid(jwks: dict, kid: str) -> Optional[dict]:
    """Find a JWK in a JWKS by kid (key ID)."""
    for key in jwks.get("keys", []):
        if key.get("kid") == kid:
            return key
    return None


# ─── FastAPI Dependencies ──────────────────────────────────────────────────────

# HTTPBearer extracts the Bearer token from the Authorization header.
# auto_error=False means it returns None instead of raising 403 when no header present.
# We handle the missing-token case ourselves for better error messages.
_bearer_scheme = HTTPBearer(auto_error=False)


async def get_current_user(
    credentials: Annotated[
        Optional[HTTPAuthorizationCredentials],
        Depends(_bearer_scheme)
    ],
) -> TokenData:
    """
    Core dependency: validates the Bearer token and returns typed TokenData.
    
    Use this as the base for all authentication requirements:
    
        @app.get("/data")
        async def endpoint(user: TokenData = Depends(get_current_user)):
            ...
    """
    if credentials is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="No authentication token provided. Include 'Authorization: Bearer <token>' header.",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return await _validate_token(credentials.credentials)


async def optional_user(
    credentials: Annotated[
        Optional[HTTPAuthorizationCredentials],
        Depends(_bearer_scheme)
    ],
) -> Optional[TokenData]:
    """
    Like get_current_user but returns None instead of 401 when no token present.
    
    Use for endpoints that behave differently for authenticated vs anonymous users:
    
        @app.get("/genome/{id}")
        async def endpoint(user: Optional[TokenData] = Depends(optional_user)):
            if user is None:
                return public_summary_only()
            return full_genome_data()
    """
    if credentials is None:
        return None
    try:
        return await _validate_token(credentials.credentials)
    except HTTPException:
        return None


def require_role(role: str):
    """
    Dependency factory: require the authenticated user to have a specific role.
    
    Usage:
        @app.get("/genomes")
        async def endpoint(user: TokenData = Depends(require_role("researcher"))):
            ...
    
    Returns the TokenData so the handler can access user claims.
    Raises 401 if not authenticated, 403 if authenticated but wrong role.
    """
    async def _dependency(
        user: TokenData = Depends(get_current_user)
    ) -> TokenData:
        if not user.has_role(role):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied. Required role: '{role}'. "
                       f"Your roles: {user.realm_roles}.",
            )
        return user
    return _dependency


def require_any_role(*roles: str):
    """
    Dependency factory: require the authenticated user to have AT LEAST ONE of the given roles.
    
    Usage:
        @app.get("/genomes")
        async def endpoint(user: TokenData = Depends(require_any_role("researcher", "clinician"))):
            ...
    """
    async def _dependency(
        user: TokenData = Depends(get_current_user)
    ) -> TokenData:
        if not user.has_any_role(*roles):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied. Required one of: {list(roles)}. "
                       f"Your roles: {user.realm_roles}.",
            )
        return user
    return _dependency


def require_all_roles(*roles: str):
    """
    Dependency factory: require the authenticated user to have ALL of the given roles.
    
    Usage:
        @app.get("/admin/research-data")
        async def endpoint(user: TokenData = Depends(require_all_roles("researcher", "institution-admin"))):
            ...
    """
    async def _dependency(
        user: TokenData = Depends(get_current_user)
    ) -> TokenData:
        if not user.has_all_roles(*roles):
            missing = [r for r in roles if not user.has_role(r)]
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied. Missing required roles: {missing}. "
                       f"Your roles: {user.realm_roles}.",
            )
        return user
    return _dependency


def require_institution(institution: str):
    """
    Dependency factory: require the user to belong to a specific institution.
    
    Combines authentication + RBAC + ABAC (attribute check).
    The institution comes from a custom claim added via Keycloak protocol mapper.
    """
    async def _dependency(
        user: TokenData = Depends(get_current_user)
    ) -> TokenData:
        if user.institution != institution:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access restricted to '{institution}' institution. "
                       f"Your institution: '{user.institution}'.",
            )
        return user
    return _dependency
```

---

## Main Application

**`lab03/api/main.py`**

```python
"""
BioVault API — Lab 03 RBAC demonstration.

Endpoints:
  GET  /health                  → public (no auth)
  GET  /genomes                 → researcher OR clinician
  POST /genomes                 → researcher only
  GET  /genomes/{id}            → researcher OR clinician
  DELETE /genomes/{id}          → researcher only (and must own it — stretch goal)
  GET  /clinical/notes          → clinician only
  POST /clinical/notes          → clinician only
  GET  /patients/me             → patient only
  GET  /admin/users             → institution-admin only
  GET  /admin/audit             → institution-admin only
  GET  /research/dashboard      → researcher AND institution-admin (both required)
  GET  /me                      → any authenticated user
"""

from fastapi import FastAPI, Depends, HTTPException, status
from pydantic import BaseModel
from typing import Optional
import uvicorn

from auth import (
    TokenData,
    get_current_user,
    optional_user,
    require_role,
    require_any_role,
    require_all_roles,
    require_institution,
)


app = FastAPI(
    title="BioVault API",
    description="Genomic data access platform — RBAC demonstration",
    version="1.0.0",
)


# ─── Request / Response Models ────────────────────────────────────────────────

class GenomeUploadRequest(BaseModel):
    sample_id: str
    reference_genome: str = "GRCh38"
    variant_file_url: str
    notes: Optional[str] = None


class GenomeRecord(BaseModel):
    genome_id: str
    sample_id: str
    owner_institution: str
    variant_count: int
    reference: str
    created_by: str


class ClinicalNote(BaseModel):
    patient_id: str
    note_text: str
    diagnosis_codes: list[str] = []


class AuditLogEntry(BaseModel):
    timestamp: str
    user: str
    action: str
    resource: str
    ip: str


# ─── Mock Data ────────────────────────────────────────────────────────────────

MOCK_GENOMES = [
    GenomeRecord(
        genome_id="GEN-001",
        sample_id="SAMPLE-A",
        owner_institution="general-hospital",
        variant_count=4_821_043,
        reference="GRCh38",
        created_by="researcher1",
    ),
    GenomeRecord(
        genome_id="GEN-002",
        sample_id="SAMPLE-B",
        owner_institution="general-hospital",
        variant_count=3_102_887,
        reference="GRCh38",
        created_by="researcher1",
    ),
]


# ─── Public Endpoints ─────────────────────────────────────────────────────────

@app.get("/health", tags=["Public"])
async def health():
    """
    Public health check. No authentication required.
    Monitoring systems, load balancers, and Kubernetes liveness probes call this.
    """
    return {"status": "healthy", "service": "biovault-api", "version": "1.0.0"}


@app.get("/public/genomes/summary", tags=["Public"])
async def public_genome_summary(user: Optional[TokenData] = Depends(optional_user)):
    """
    Demonstrates optional authentication.
    Unauthenticated users see public summary.
    Authenticated users see additional details.
    """
    base_response = {
        "total_genomes": len(MOCK_GENOMES),
        "reference_genome": "GRCh38",
        "note": "BioVault genomic data repository",
    }
    
    if user:
        # Authenticated users see more
        base_response["your_institution"] = user.institution
        base_response["your_roles"] = user.realm_roles
    else:
        base_response["auth_hint"] = "Authenticate to access detailed genome data"
    
    return base_response


# ─── Genome Endpoints ─────────────────────────────────────────────────────────

@app.get("/genomes", tags=["Genomes"])
async def list_genomes(
    user: TokenData = Depends(require_any_role("researcher", "clinician"))
):
    """
    List genome records. Accessible to researchers and clinicians.
    
    Dependency chain:
      require_any_role("researcher", "clinician")
        → get_current_user
          → validate Bearer token (signature + exp + iss + aud)
          → return TokenData
        → check user.realm_roles contains "researcher" or "clinician"
        → return TokenData if allowed, 403 if not
    """
    return {
        "genomes": [g.model_dump() for g in MOCK_GENOMES],
        "accessed_by": user.preferred_username,
        "your_institution": user.institution,
        "total": len(MOCK_GENOMES),
    }


@app.post("/genomes", status_code=status.HTTP_201_CREATED, tags=["Genomes"])
async def upload_genome(
    request: GenomeUploadRequest,
    user: TokenData = Depends(require_role("researcher")),
):
    """
    Upload a new genome sequence. Researchers only.
    
    Clinicians can READ but not WRITE — this is RBAC enforcing separation of duties.
    In a real system you'd store to a database here.
    """
    new_genome = GenomeRecord(
        genome_id=f"GEN-{len(MOCK_GENOMES) + 1:03d}",
        sample_id=request.sample_id,
        owner_institution=user.institution or "unknown",
        variant_count=0,   # would be populated after processing
        reference=request.reference_genome,
        created_by=user.preferred_username or user.sub,
    )
    MOCK_GENOMES.append(new_genome)
    
    return {
        "message": "Genome record created",
        "genome_id": new_genome.genome_id,
        "created_by": user.preferred_username,
    }


@app.get("/genomes/{genome_id}", tags=["Genomes"])
async def get_genome(
    genome_id: str,
    user: TokenData = Depends(require_any_role("researcher", "clinician")),
):
    """Get a specific genome record. Researchers or clinicians."""
    genome = next((g for g in MOCK_GENOMES if g.genome_id == genome_id), None)
    if genome is None:
        raise HTTPException(status_code=404, detail=f"Genome '{genome_id}' not found")
    
    return {
        "genome": genome.model_dump(),
        "accessed_by": user.preferred_username,
        "access_role": "researcher" if user.has_role("researcher") else "clinician",
    }


@app.delete("/genomes/{genome_id}", status_code=status.HTTP_204_NO_CONTENT, tags=["Genomes"])
async def delete_genome(
    genome_id: str,
    user: TokenData = Depends(require_role("researcher")),
):
    """Delete a genome record. Researchers only."""
    global MOCK_GENOMES
    original_count = len(MOCK_GENOMES)
    MOCK_GENOMES = [g for g in MOCK_GENOMES if g.genome_id != genome_id]
    
    if len(MOCK_GENOMES) == original_count:
        raise HTTPException(status_code=404, detail=f"Genome '{genome_id}' not found")


# ─── Clinical Endpoints ───────────────────────────────────────────────────────

@app.get("/clinical/notes", tags=["Clinical"])
async def list_clinical_notes(
    user: TokenData = Depends(require_role("clinician"))
):
    """List clinical notes. Clinicians only — researchers do not have access."""
    return {
        "notes": [
            {
                "note_id": "NOTE-001",
                "patient_id": "PATIENT-XYZ",
                "clinician": user.preferred_username,
                "content": "Patient shows BRCA1 variant of uncertain significance",
                "created_at": "2024-01-15T09:30:00Z",
            }
        ],
        "total": 1,
    }


@app.post("/clinical/notes", status_code=201, tags=["Clinical"])
async def create_clinical_note(
    note: ClinicalNote,
    user: TokenData = Depends(require_role("clinician")),
):
    """Create a clinical note. Clinicians only."""
    return {
        "message": "Clinical note created",
        "note_id": "NOTE-NEW-001",
        "author": user.preferred_username,
        "patient_id": note.patient_id,
    }


# ─── Patient Endpoints ────────────────────────────────────────────────────────

@app.get("/patients/me", tags=["Patient"])
async def get_my_patient_record(
    user: TokenData = Depends(require_role("patient"))
):
    """
    A patient accessing their own record.
    
    Key point: the patient's user ID in Keycloak IS the patient's identity.
    We don't need a separate patient_id parameter — it comes from user.sub.
    This prevents a patient from requesting another patient's data by
    changing a URL parameter.
    """
    return {
        "patient_id": user.sub,            # Keycloak user UUID IS the patient identifier
        "email": user.email,
        "institution": user.institution,
        "my_genomes": [
            {
                "genome_id": "GEN-MY-001",
                "uploaded": "2024-01-10",
                "status": "analyzed",
            }
        ],
        "consent_settings": {
            "research_use": True,
            "share_with_clinicians": True,
            "third_party_share": False,
        },
    }


# ─── Admin Endpoints ──────────────────────────────────────────────────────────

@app.get("/admin/users", tags=["Admin"])
async def list_users(
    user: TokenData = Depends(require_role("institution-admin"))
):
    """List all users in the institution. Institution admins only."""
    return {
        "users": [
            {"user_id": "user-001", "username": "researcher1", "roles": ["researcher"], "institution": user.institution},
            {"user_id": "user-002", "username": "clinician1", "roles": ["clinician"], "institution": user.institution},
            {"user_id": "user-003", "username": "patient1", "roles": ["patient"], "institution": user.institution},
        ],
        "institution": user.institution,
        "admin": user.preferred_username,
    }


@app.get("/admin/audit", tags=["Admin"])
async def get_audit_log(
    user: TokenData = Depends(require_role("institution-admin"))
):
    """Audit log. Institution admins only."""
    return {
        "entries": [
            AuditLogEntry(
                timestamp="2024-01-15T10:00:00Z",
                user="researcher1",
                action="READ",
                resource="GEN-001",
                ip="10.0.0.1",
            ).model_dump(),
        ],
        "total": 1,
    }


# ─── Composite Role Endpoints ─────────────────────────────────────────────────

@app.get("/research/dashboard", tags=["Research"])
async def research_dashboard(
    user: TokenData = Depends(require_all_roles("researcher", "institution-admin"))
):
    """
    Research management dashboard.
    Requires BOTH researcher AND institution-admin — not just one.
    
    Use case: principal investigators who manage a research program.
    They need research expertise (researcher role) AND admin privileges.
    A regular admin cannot access this. A regular researcher cannot access this.
    """
    return {
        "message": "Research dashboard — PI access",
        "accessible_to": "Users with researcher AND institution-admin",
        "pi": user.preferred_username,
        "institution": user.institution,
        "research_programs": [
            {"id": "PROG-001", "name": "BRCA Variant Analysis", "samples": 1247},
            {"id": "PROG-002", "name": "Cardiac Genomics", "samples": 892},
        ],
    }


@app.get("/genome-or-clinical", tags=["Mixed"])
async def genome_or_clinical_access(
    user: TokenData = Depends(require_any_role("researcher", "clinician", "institution-admin"))
):
    """
    Endpoint accessible to researchers, clinicians, OR admins.
    Demonstrates any-of logic.
    """
    access_reason = []
    if user.has_role("researcher"):
        access_reason.append("researcher — research data access")
    if user.has_role("clinician"):
        access_reason.append("clinician — clinical data access")
    if user.has_role("institution-admin"):
        access_reason.append("institution-admin — administrative oversight")
    
    return {
        "access_granted_because": access_reason,
        "user": user.preferred_username,
        "all_roles": user.realm_roles,
    }


# ─── Authenticated User Info ──────────────────────────────────────────────────

@app.get("/me", tags=["Auth"])
async def who_am_i(user: TokenData = Depends(get_current_user)):
    """
    Any authenticated user can call this to see their token claims.
    Useful for debugging and for frontends that need to know what roles they have.
    """
    return {
        "sub": user.sub,
        "email": user.email,
        "preferred_username": user.preferred_username,
        "institution": user.institution,
        "realm_roles": user.realm_roles,
        "irb_approved": user.has_irb_approval,
        "can_read_genomes": user.has_any_role("researcher", "clinician"),
        "can_write_genomes": user.has_role("researcher"),
        "can_administer": user.has_role("institution-admin"),
        "is_patient": user.has_role("patient"),
    }


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000, reload=True)
```

---

## Tests

**`lab03/api/tests/test_rbac.py`**

```python
"""
RBAC test suite using httpx TestClient and mocked JWTs.

We don't need a running Keycloak for these tests. Instead we:
1. Generate our own RSA key pair
2. Issue test JWTs signed with our private key
3. Patch the JWKS cache to return our public key
4. Run tests against the FastAPI TestClient

This gives fast, isolated tests that run in CI without any external services.
"""

import json
import time
import base64
import pytest
import pytest_asyncio
from unittest.mock import patch, AsyncMock

from httpx import AsyncClient, ASGITransport
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization
from jose import jwt


# ─── Test Key Setup ────────────────────────────────────────────────────────────

@pytest.fixture(scope="session")
def test_rsa_key():
    """Generate a test RSA key pair for the test session."""
    private_key = rsa.generate_private_key(
        public_exponent=65537,
        key_size=2048,
    )
    return private_key


@pytest.fixture(scope="session")
def test_public_key_pem(test_rsa_key):
    return test_rsa_key.public_key().public_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PublicFormat.SubjectPublicKeyInfo,
    ).decode()


@pytest.fixture(scope="session")
def test_private_key_pem(test_rsa_key):
    return test_rsa_key.private_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PrivateFormat.TraditionalOpenSSL,
        encryption_algorithm=serialization.NoEncryption(),
    ).decode()


@pytest.fixture(scope="session")
def test_jwks(test_rsa_key):
    """Build a JWKS from the test RSA public key."""
    pub_numbers = test_rsa_key.public_key().public_numbers()
    
    def int_to_b64url(n: int) -> str:
        byte_len = (n.bit_length() + 7) // 8
        return base64.urlsafe_b64encode(
            n.to_bytes(byte_len, "big")
        ).rstrip(b"=").decode()
    
    return {
        "keys": [{
            "kty": "RSA",
            "use": "sig",
            "alg": "RS256",
            "kid": "test-key-001",
            "n": int_to_b64url(pub_numbers.n),
            "e": int_to_b64url(pub_numbers.e),
        }]
    }


# ─── Token Factory ─────────────────────────────────────────────────────────────

def make_token(
    private_key_pem: str,
    sub: str = "user-test-id",
    roles: list = None,
    institution: str = "test-hospital",
    irb_approved: str = "false",
    expired: bool = False,
    wrong_issuer: bool = False,
    wrong_audience: bool = False,
    kid: str = "test-key-001",
) -> str:
    """
    Issue a test JWT with the given claims.
    
    This is the test equivalent of Keycloak issuing a token.
    """
    now = int(time.time())
    
    claims = {
        "iss": "WRONG_ISSUER" if wrong_issuer else "http://localhost:8080/realms/biovault",
        "sub": sub,
        "aud": "WRONG_AUDIENCE" if wrong_audience else "biovault-api",
        "exp": now - 10 if expired else now + 300,
        "iat": now - 5,
        "email": f"{sub}@test.org",
        "preferred_username": sub,
        "realm_access": {"roles": roles or []},
        "resource_access": {},
        "institution": institution,
        "irb_approved": irb_approved,
    }
    
    return jwt.encode(
        claims,
        private_key_pem,
        algorithm="RS256",
        headers={"kid": kid},
    )


# ─── Test Client Setup ─────────────────────────────────────────────────────────

@pytest.fixture
def app_with_mocked_jwks(test_jwks):
    """
    Return the FastAPI app with JWKS cache patched to use test keys.
    """
    import sys
    import os
    sys.path.insert(0, os.path.join(os.path.dirname(__file__), ".."))
    
    from main import app
    import auth
    
    # Replace the JWKS cache's get() with one that returns our test JWKS
    async def mock_get_jwks():
        return test_jwks
    
    # Patch both the cache instance and the module-level variable
    with patch.object(auth._jwks_cache, "get", side_effect=mock_get_jwks):
        with patch.object(auth._jwks_cache, "force_refresh", new_callable=AsyncMock):
            yield app


@pytest_asyncio.fixture
async def client(app_with_mocked_jwks):
    async with AsyncClient(
        transport=ASGITransport(app=app_with_mocked_jwks),
        base_url="http://test",
    ) as c:
        yield c


# ─── Helper ───────────────────────────────────────────────────────────────────

def auth_header(token: str) -> dict:
    return {"Authorization": f"Bearer {token}"}


# ─── Tests: Public Endpoints ──────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_health_no_auth(client):
    """Health endpoint is public — no token required."""
    resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json()["status"] == "healthy"


@pytest.mark.asyncio
async def test_public_summary_unauthenticated(client):
    """Public summary is available without a token."""
    resp = await client.get("/public/genomes/summary")
    assert resp.status_code == 200
    assert "auth_hint" in resp.json()


# ─── Tests: Missing / Invalid Token ──────────────────────────────────────────

@pytest.mark.asyncio
async def test_no_token_returns_401(client):
    """Calling a protected endpoint without a token returns 401."""
    resp = await client.get("/genomes")
    assert resp.status_code == 401


@pytest.mark.asyncio
async def test_expired_token_returns_401(client, test_private_key_pem):
    """Expired token returns 401 with a clear message."""
    token = make_token(test_private_key_pem, roles=["researcher"], expired=True)
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 401
    assert "expired" in resp.json()["detail"].lower()


@pytest.mark.asyncio
async def test_wrong_issuer_returns_401(client, test_private_key_pem):
    """Token from wrong issuer rejected."""
    token = make_token(test_private_key_pem, roles=["researcher"], wrong_issuer=True)
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 401


@pytest.mark.asyncio
async def test_wrong_audience_returns_401(client, test_private_key_pem):
    """Token with wrong audience rejected."""
    token = make_token(test_private_key_pem, roles=["researcher"], wrong_audience=True)
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 401


@pytest.mark.asyncio
async def test_tampered_token_returns_401(client, test_private_key_pem):
    """Tampered token signature rejected."""
    token = make_token(test_private_key_pem, roles=["researcher"])
    parts = token.split(".")
    tampered = f"{parts[0]}.{parts[1]}.XXXXXXXXXXXXXXXXXXX"
    resp = await client.get("/genomes", headers=auth_header(tampered))
    assert resp.status_code == 401


# ─── Tests: Researcher Role ───────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_researcher_can_list_genomes(client, test_private_key_pem):
    token = make_token(test_private_key_pem, roles=["researcher"])
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 200
    assert "genomes" in resp.json()


@pytest.mark.asyncio
async def test_researcher_can_upload_genome(client, test_private_key_pem):
    token = make_token(test_private_key_pem, roles=["researcher"])
    resp = await client.post(
        "/genomes",
        headers=auth_header(token),
        json={
            "sample_id": "TEST-SAMPLE-001",
            "reference_genome": "GRCh38",
            "variant_file_url": "s3://biovault/test.vcf",
        }
    )
    assert resp.status_code == 201
    assert "genome_id" in resp.json()


# ─── Tests: Clinician Role ────────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_clinician_can_list_genomes(client, test_private_key_pem):
    """Clinicians can READ genomes."""
    token = make_token(test_private_key_pem, roles=["clinician"])
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 200


@pytest.mark.asyncio
async def test_clinician_cannot_upload_genome(client, test_private_key_pem):
    """Clinicians CANNOT write genomes — researcher role required."""
    token = make_token(test_private_key_pem, roles=["clinician"])
    resp = await client.post(
        "/genomes",
        headers=auth_header(token),
        json={
            "sample_id": "TEST",
            "reference_genome": "GRCh38",
            "variant_file_url": "s3://biovault/test.vcf",
        }
    )
    assert resp.status_code == 403
    # Verify the error message explains WHY
    assert "researcher" in resp.json()["detail"].lower()


@pytest.mark.asyncio
async def test_clinician_can_create_clinical_notes(client, test_private_key_pem):
    token = make_token(test_private_key_pem, roles=["clinician"])
    resp = await client.post(
        "/clinical/notes",
        headers=auth_header(token),
        json={"patient_id": "PATIENT-001", "note_text": "Variant analysis complete"},
    )
    assert resp.status_code == 201


@pytest.mark.asyncio
async def test_researcher_cannot_create_clinical_notes(client, test_private_key_pem):
    """Researchers cannot create clinical notes."""
    token = make_token(test_private_key_pem, roles=["researcher"])
    resp = await client.post(
        "/clinical/notes",
        headers=auth_header(token),
        json={"patient_id": "PATIENT-001", "note_text": "test"},
    )
    assert resp.status_code == 403


# ─── Tests: Patient Role ──────────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_patient_can_access_own_record(client, test_private_key_pem):
    token = make_token(test_private_key_pem, sub="patient-uuid-123", roles=["patient"])
    resp = await client.get("/patients/me", headers=auth_header(token))
    assert resp.status_code == 200
    assert resp.json()["patient_id"] == "patient-uuid-123"  # from token sub


@pytest.mark.asyncio
async def test_patient_cannot_list_genomes(client, test_private_key_pem):
    """Patients cannot see the general genome list — only their own via /patients/me."""
    token = make_token(test_private_key_pem, roles=["patient"])
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 403


# ─── Tests: Institution Admin Role ───────────────────────────────────────────

@pytest.mark.asyncio
async def test_admin_can_list_users(client, test_private_key_pem):
    token = make_token(test_private_key_pem, roles=["institution-admin"])
    resp = await client.get("/admin/users", headers=auth_header(token))
    assert resp.status_code == 200
    assert "users" in resp.json()


@pytest.mark.asyncio
async def test_researcher_cannot_access_admin(client, test_private_key_pem):
    token = make_token(test_private_key_pem, roles=["researcher"])
    resp = await client.get("/admin/users", headers=auth_header(token))
    assert resp.status_code == 403


# ─── Tests: require_all_roles ─────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_require_all_roles_with_both_roles(client, test_private_key_pem):
    """User with researcher AND institution-admin can access research dashboard."""
    token = make_token(
        test_private_key_pem,
        roles=["researcher", "institution-admin"]
    )
    resp = await client.get("/research/dashboard", headers=auth_header(token))
    assert resp.status_code == 200


@pytest.mark.asyncio
async def test_require_all_roles_researcher_only_fails(client, test_private_key_pem):
    """Researcher without admin cannot access research dashboard."""
    token = make_token(test_private_key_pem, roles=["researcher"])
    resp = await client.get("/research/dashboard", headers=auth_header(token))
    assert resp.status_code == 403
    assert "institution-admin" in resp.json()["detail"]


@pytest.mark.asyncio
async def test_require_all_roles_admin_only_fails(client, test_private_key_pem):
    """Admin without researcher cannot access research dashboard."""
    token = make_token(test_private_key_pem, roles=["institution-admin"])
    resp = await client.get("/research/dashboard", headers=auth_header(token))
    assert resp.status_code == 403


# ─── Tests: Dual Role User ───────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_dual_role_user_passes_any_role_check(client, test_private_key_pem):
    """User with researcher + clinician roles passes both individual checks."""
    token = make_token(test_private_key_pem, roles=["researcher", "clinician"])
    
    # Can list genomes (researcher OR clinician)
    resp = await client.get("/genomes", headers=auth_header(token))
    assert resp.status_code == 200
    
    # Can write genomes (researcher)
    resp = await client.post(
        "/genomes",
        headers=auth_header(token),
        json={
            "sample_id": "DUAL-SAMPLE",
            "reference_genome": "GRCh38",
            "variant_file_url": "s3://biovault/dual.vcf",
        }
    )
    assert resp.status_code == 201
    
    # Can create clinical notes (clinician)
    resp = await client.post(
        "/clinical/notes",
        headers=auth_header(token),
        json={"patient_id": "P-001", "note_text": "Dual role test"},
    )
    assert resp.status_code == 201


# ─── Tests: /me endpoint ──────────────────────────────────────────────────────

@pytest.mark.asyncio
async def test_me_returns_correct_role_summary(client, test_private_key_pem):
    token = make_token(
        test_private_key_pem,
        roles=["researcher"],
        institution="general-hospital",
        irb_approved="true",
    )
    resp = await client.get("/me", headers=auth_header(token))
    assert resp.status_code == 200
    body = resp.json()
    assert body["can_read_genomes"] is True
    assert body["can_write_genomes"] is True
    assert body["can_administer"] is False
    assert body["is_patient"] is False
    assert body["irb_approved"] is True
    assert body["institution"] == "general-hospital"
```

Install test dependencies and run:
```bash
pip install pytest pytest-asyncio anyio
pytest api/tests/test_rbac.py -v
```

---

## Verification — You Know It's Working When...

- `pytest` passes all 25+ tests with no failures
- `GET /genomes` with a `patient` role token returns HTTP 403 with message mentioning `researcher` or `clinician`
- `POST /genomes` with a `clinician` token returns HTTP 403 (read allowed, write blocked)
- `GET /admin/users` with a `researcher` token returns HTTP 403
- `GET /research/dashboard` with `researcher` + `institution-admin` returns HTTP 200
- `GET /research/dashboard` with only `researcher` returns HTTP 403 mentioning `institution-admin`
- A manually expired token (set `exp` to the past) returns HTTP 401 with "expired" in the message
- A tampered signature returns HTTP 401 with "invalid token" message
- `GET /health` returns HTTP 200 with no Authorization header

---

## The Classic Mistake — Roles in the Frontend

This is important enough to call out explicitly:

```javascript
// WRONG — role check in JavaScript (frontend)
const roles = decodeJWT(token).realm_access.roles;
if (roles.includes("researcher")) {
    document.getElementById("upload-btn").style.display = "block";
    // Call the API...
}

// The API does NOT check roles:
// @app.post("/genomes")
// async def upload_genome(request):
//     return save_genome(request)  # ← no auth check!
```

Why this fails: JavaScript runs in the browser. Any user can open DevTools and call `fetch("/genomes", {method: "POST", ...})` directly, bypassing the UI entirely. The token contains the roles but the API never checked them. The attacker submits genome records with the `patient` role by directly calling the API.

```python
# RIGHT — role check in the API (FastAPI)
@app.post("/genomes")
async def upload_genome(
    request: GenomeUploadRequest,
    user: TokenData = Depends(require_role("researcher")),   # ← enforced here
):
    return save_genome(request, user.sub)
```

The API validates the token on every single request. Even if the frontend doesn't show the button, a direct API call without the correct role returns 403.

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `JWTError: Invalid audience` | The `aud` in the token doesn't match `CLIENT_ID` in config | For public clients the aud is the client_id. For confidential clients it may differ. Check with `/debug/token` from Lab 02 |
| 403 on all endpoints despite correct role | Role not assigned in Keycloak | Go to Keycloak → Users → {user} → Role mapping → verify role appears |
| Role appears in Keycloak but not in token | `roles` scope not included | Add `roles` to the scope in the authorization request, or add it to the client's default scopes |
| `institution` not in token | Protocol mapper not attached to this client | Attach `biovault-claims` scope to `biovault-api` client in Keycloak |
| Tests fail with `ModuleNotFoundError` | Test running from wrong directory | `cd lab03 && pytest api/tests/test_rbac.py` |
| Tests fail with `KeyError: '_jwks_cache'` | auth module not imported before patching | Ensure `from main import app` happens before patching in the fixture |

---

## Stretch Goals

1. **Rate limiting by role:** Use `slowapi` to apply different rate limits by role — researchers get 100 req/min, patients get 10 req/min. Implement using the `user.realm_roles` from the token.
2. **Token introspection fallback:** When local JWT validation fails (e.g., Keycloak just rotated keys and your JWKS is stale), fall back to calling Keycloak's `/token/introspect` endpoint. This guarantees you never reject a valid token during key rotation.
3. **Scope-based authorization:** Add an OAuth2 scope `genome:write` to the Keycloak client. In `POST /genomes`, check that the token has this scope in addition to the researcher role. This models the OAuth2 pattern where scopes (granted per-client per-user) layer on top of roles.
4. **Audit logging middleware:** Add a FastAPI middleware that logs every request with `{user_id, role, endpoint, method, status_code, duration_ms}` to a structured log. Use the `TokenData` extracted during auth (store it in `request.state`).
5. **Group-based access:** Create a Keycloak group `/biovault/researchers`. Add a Group Membership protocol mapper. In the API, implement `require_group("/biovault/researchers")` that checks `groups` in the token claims instead of `realm_access.roles`.
