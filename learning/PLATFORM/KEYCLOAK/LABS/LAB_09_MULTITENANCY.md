# Lab 09: Multi-Tenant Architecture

**Series:** Keycloak Mastery — BioVault Platform  
**Prerequisite:** Labs 01–08  
**Time:** 105 minutes  
**Difficulty:** Advanced

---

## Objective

Design and implement a multi-tenant architecture for BioVault where each research institution has its own isolated Keycloak realm, with cross-realm federation for collaborative research studies. Build the FastAPI middleware that dynamically validates tokens from any realm.

---

## BioVault Context

BioVault has three institutional tenants:

| Institution            | Realm            | Description                               |
|------------------------|------------------|-------------------------------------------|
| Mayo Clinic            | `mayo-clinic`    | Large medical center, 500 researchers     |
| MIT Genomics Lab       | `mit-genomics`   | Academic research, 80 researchers         |
| WHO Research Centre    | `who-research`   | International health research, 200 researchers |

Each institution:
- Has its own user directory (their AD/LDAP federated into their realm)
- Has its own roles, groups, and permissions
- Owns their patients' genomic data
- Can participate in federated cross-institutional studies

A researcher at MIT should never see Mayo's patient data — unless they are explicitly granted access as part of a formal research study with IRB approval from both institutions.

---

## Part 1: Multi-Tenancy Patterns

Before building, understand the tradeoffs.

### Pattern A: Realm per Tenant (Full Isolation)

```
Keycloak Instance
├── Realm: mayo-clinic      ← complete isolation
├── Realm: mit-genomics     ← complete isolation
└── Realm: who-research     ← complete isolation
```

**What is isolated:** Users, roles, groups, clients, auth flows, IDPs, token settings, audit logs — everything.  
**What is shared:** The Keycloak server itself (single deployment), the admin console (master realm).  
**When to use:** Different security policies per tenant, regulatory requirements (HIPAA per institution), institutions distrust each other's admin.  
**This is what we implement.**

### Pattern B: Single Realm, Tenant as Attribute

```
Realm: biovault
└── Users
    ├── alice@mayo.edu        [tenant=mayo-clinic]
    ├── bob@mit.edu           [tenant=mit-genomics]
    └── carlos@who.int        [tenant=who-research]
```

**Isolation:** Application-enforced only (not Keycloak-enforced).  
**When to use:** Tenants fully trust each other, simpler operations, small user count.  
**Risk:** A misconfiguration in your app leaks cross-tenant data. No Keycloak-level enforcement.

### Pattern C: Separate Keycloak Installations

```
keycloak-mayo.internal       ← separate server
keycloak-mit.internal        ← separate server
keycloak-who.internal        ← separate server
```

**When to use:** Institutions operate completely independently, different Keycloak versions per tenant, institutional sovereignty required.  
**Cost:** Operational overhead of running N Keycloak instances.

### Decision Table

| Factor                              | Pattern A (Realm) | Pattern B (Single Realm) | Pattern C (Separate) |
|-------------------------------------|:-----------------:|:------------------------:|:--------------------:|
| Regulatory isolation (HIPAA/GDPR)   | Strong            | Weak                     | Strongest            |
| Operational simplicity              | Medium            | High                     | Low                  |
| Cross-tenant federation             | Built-in          | N/A                      | Manual               |
| Different auth flows per tenant     | Yes               | No                       | Yes                  |
| Tenant can manage their own users   | Yes (with admin)  | No                       | Yes                  |
| Token validation complexity         | Medium            | Low                      | High                 |
| Cost per additional tenant          | Low               | Very low                 | High                 |

---

## Part 2: Creating Three Institutional Realms

### 2.1 Create Realms

In Keycloak admin (http://localhost:8080 → master realm):

1. **Create Realm** → Name: `mayo-clinic` → Create
2. **Create Realm** → Name: `mit-genomics` → Create
3. **Create Realm** → Name: `who-research` → Create

> Shortcut: use the REST API to create all three at once.

```bash
ADMIN_TOKEN=$(curl -s -X POST \
  http://localhost:8080/realms/master/protocol/openid-connect/token \
  -d "client_id=admin-cli&username=admin&password=admin&grant_type=password" \
  | jq -r '.access_token')

for REALM in mayo-clinic mit-genomics who-research; do
  curl -s -X POST http://localhost:8080/admin/realms \
    -H "Authorization: Bearer $ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{
      \"realm\": \"$REALM\",
      \"displayName\": \"$REALM\",
      \"enabled\": true,
      \"loginWithEmailAllowed\": true,
      \"registrationAllowed\": false
    }"
  echo "Created realm: $REALM"
done
```

### 2.2 Configure Each Realm Identically

Each realm needs the same client configuration (the BioVault application is the same, only the users differ).

```bash
for REALM in mayo-clinic mit-genomics who-research; do
  # Create biovault-frontend client (public, PKCE)
  curl -s -X POST "http://localhost:8080/admin/realms/$REALM/clients" \
    -H "Authorization: Bearer $ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "clientId": "biovault-frontend",
      "publicClient": true,
      "standardFlowEnabled": true,
      "redirectUris": ["http://localhost:3000/auth/callback"],
      "webOrigins": ["http://localhost:3000"],
      "attributes": {
        "pkce.code.challenge.method": "S256"
      }
    }'
  
  # Create biovault-api client (confidential)
  curl -s -X POST "http://localhost:8080/admin/realms/$REALM/clients" \
    -H "Authorization: Bearer $ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "clientId": "biovault-api",
      "publicClient": false,
      "serviceAccountsEnabled": false,
      "authorizationServicesEnabled": false,
      "standardFlowEnabled": false
    }'
  
  # Create realm roles
  for ROLE in patient researcher clinician institution-admin; do
    curl -s -X POST "http://localhost:8080/admin/realms/$REALM/roles" \
      -H "Authorization: Bearer $ADMIN_TOKEN" \
      -H "Content-Type: application/json" \
      -d "{\"name\": \"$ROLE\"}"
  done
  
  echo "Configured realm: $REALM"
done
```

### 2.3 Create Test Users

```bash
# Mayo Clinic users
REALM=mayo-clinic
curl -s -X POST "http://localhost:8080/admin/realms/$REALM/users" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "dr.smith",
    "email": "smith@mayo.edu",
    "firstName": "Alice",
    "lastName": "Smith",
    "enabled": true,
    "credentials": [{"type": "password", "value": "Password123!", "temporary": false}],
    "attributes": {
      "institution": ["mayo-clinic"],
      "irb_approved": ["true"],
      "clearance_level": ["3"]
    }
  }'

# MIT Genomics users
REALM=mit-genomics
curl -s -X POST "http://localhost:8080/admin/realms/$REALM/users" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "dr.jones",
    "email": "jones@mit.edu",
    "firstName": "Bob",
    "lastName": "Jones",
    "enabled": true,
    "credentials": [{"type": "password", "value": "Password123!", "temporary": false}],
    "attributes": {
      "institution": ["mit-genomics"],
      "irb_approved": ["true"],
      "clearance_level": ["2"]
    }
  }'
```

---

## Part 3: FastAPI Multitenancy Middleware

The challenge: a single BioVault API instance serves all three institutions. When it receives a JWT, it needs to:

1. Extract the `iss` claim (issuer) — this identifies which realm issued the token
2. Validate the token against that realm's JWKS
3. Inject `tenant_id` into the request context

### 3.1 Issuer to Realm Mapping

The `iss` claim in a Keycloak JWT looks like:
```
http://localhost:8080/realms/mayo-clinic
http://localhost:8080/realms/mit-genomics
http://localhost:8080/realms/who-research
```

The realm name is the last path segment. We extract and use it as the `tenant_id`.

### 3.2 core/auth.py — Multi-Tenant JWT Validation

```python
"""
core/auth.py (multi-tenant version)

Validates JWTs from multiple Keycloak realms.
Each realm has its own JWKS URL and signing keys.
Token validation is done against the correct realm's keys.
"""
import logging
import re
from typing import Optional, Annotated
from functools import lru_cache

import httpx
from fastapi import Depends, HTTPException, Request, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError, ExpiredSignatureError
from pydantic import BaseModel

from core.config import settings

logger = logging.getLogger(__name__)
security = HTTPBearer()


# ---------------------------------------------------------------------------
# JWKS cache — one entry per realm, lazily populated
# ---------------------------------------------------------------------------

# Format: { "http://localhost:8080/realms/mayo-clinic": { "keys": [...] } }
_jwks_cache: dict[str, dict] = {}


def _extract_realm_from_issuer(iss: str) -> Optional[str]:
    """
    Extract realm name from Keycloak issuer URL.
    
    Input:  "http://localhost:8080/realms/mayo-clinic"
    Output: "mayo-clinic"
    """
    match = re.search(r"/realms/([^/]+)$", iss)
    if match:
        return match.group(1)
    return None


def _validate_issuer(iss: str) -> bool:
    """
    Security check: only accept tokens from our known Keycloak instance.
    Prevents token confusion attacks where an attacker creates their own
    Keycloak realm and sends tokens from it.
    """
    # Must start with our Keycloak base URL
    if not iss.startswith(settings.keycloak_url):
        return False
    
    # Must match the realm pattern
    realm = _extract_realm_from_issuer(iss)
    if not realm:
        return False
    
    # Optionally: whitelist only known realms
    if settings.allowed_realms and realm not in settings.allowed_realms:
        logger.warning(f"Token from unexpected realm: {realm}")
        return False
    
    return True


async def get_jwks_for_issuer(iss: str) -> dict:
    """
    Fetch and cache JWKS for a given issuer.
    The JWKS URL is always: {iss}/protocol/openid-connect/certs
    """
    if iss not in _jwks_cache:
        jwks_url = f"{iss}/protocol/openid-connect/certs"
        logger.info(f"Fetching JWKS for realm: {iss}")
        
        async with httpx.AsyncClient() as client:
            try:
                response = await client.get(jwks_url, timeout=5.0)
                response.raise_for_status()
                _jwks_cache[iss] = response.json()
            except httpx.HTTPError as e:
                logger.error(f"Failed to fetch JWKS from {jwks_url}: {e}")
                raise HTTPException(
                    status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
                    detail="Authentication service unavailable",
                )
    
    return _jwks_cache[iss]


def invalidate_jwks_cache(issuer: Optional[str] = None):
    """
    Invalidate JWKS cache.
    Call this if a realm rotates its signing keys.
    Pass issuer to invalidate only one realm, or None to clear all.
    """
    if issuer:
        _jwks_cache.pop(issuer, None)
    else:
        _jwks_cache.clear()


# ---------------------------------------------------------------------------
# Token data model
# ---------------------------------------------------------------------------

class TokenData(BaseModel):
    sub: str
    preferred_username: str
    email: Optional[str] = None
    azp: Optional[str] = None
    tenant_id: str              # realm name, extracted from iss
    issuer: str                 # full iss claim
    realm_roles: list[str] = []
    client_roles: dict[str, list[str]] = {}
    is_service_account: bool = False
    raw_claims: dict = {}       # full decoded payload for advanced use
    
    @property
    def all_roles(self) -> set[str]:
        roles = set(self.realm_roles)
        for cr in self.client_roles.values():
            roles.update(cr)
        return roles
    
    def has_role(self, role: str, client_id: Optional[str] = None) -> bool:
        if client_id:
            return role in self.client_roles.get(client_id, [])
        return role in self.all_roles
    
    def get_institution(self) -> str:
        """The institution this user belongs to (= their home realm)."""
        return self.tenant_id


# ---------------------------------------------------------------------------
# Peek at token issuer WITHOUT validating signature
# This is safe because we only use the issuer to look up the correct JWKS.
# The actual validation happens after.
# ---------------------------------------------------------------------------

def _peek_issuer(token: str) -> str:
    """
    Decode the JWT payload without signature verification to extract `iss`.
    This is intentionally unverified — we need the issuer to know which
    public key to use for the actual verification that follows.
    """
    try:
        payload = jwt.decode(
            token,
            key="",  # no key — we're only peeking
            options={
                "verify_signature": False,
                "verify_aud": False,
                "verify_exp": False,
            },
        )
        return payload.get("iss", "")
    except Exception:
        return ""


# ---------------------------------------------------------------------------
# Main validation function
# ---------------------------------------------------------------------------

async def validate_token_multitenant(token: str) -> TokenData:
    """
    Validate a JWT from any of the known Keycloak realms.
    
    Steps:
    1. Peek at iss claim (no signature check)
    2. Validate iss is from our Keycloak instance
    3. Fetch JWKS for that realm (cached)
    4. Validate signature, expiry, and audience
    5. Extract claims and return TokenData
    """
    # Step 1: peek at issuer
    iss = _peek_issuer(token)
    if not iss:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token missing issuer claim",
        )
    
    # Step 2: validate issuer is trusted
    if not _validate_issuer(iss):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token from untrusted issuer",
        )
    
    realm = _extract_realm_from_issuer(iss)
    
    # Step 3: get JWKS for this realm
    jwks = await get_jwks_for_issuer(iss)
    
    # Step 4: full validation
    try:
        payload = jwt.decode(
            token,
            jwks,
            algorithms=["RS256"],
            # Note: audience check — the token's aud must include our API client ID
            # If different realms have different client IDs, adjust accordingly
            options={
                "verify_aud": False,  # Simplification for lab; in production, set audience
            },
        )
    except ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has expired",
            headers={"WWW-Authenticate": "Bearer"},
        )
    except JWTError as e:
        logger.warning(f"JWT validation failed for realm {realm}: {e}")
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    # Step 5: extract claims
    realm_access = payload.get("realm_access", {})
    realm_roles = realm_access.get("roles", [])
    resource_access = payload.get("resource_access", {})
    client_roles = {
        c: d.get("roles", [])
        for c, d in resource_access.items()
        if isinstance(d, dict)
    }
    preferred_username = payload.get("preferred_username", "")
    
    return TokenData(
        sub=payload["sub"],
        preferred_username=preferred_username,
        email=payload.get("email"),
        azp=payload.get("azp"),
        tenant_id=realm,
        issuer=iss,
        realm_roles=realm_roles,
        client_roles=client_roles,
        is_service_account=preferred_username.startswith("service-account-"),
        raw_claims=payload,
    )


# ---------------------------------------------------------------------------
# FastAPI dependencies
# ---------------------------------------------------------------------------

async def get_current_token(
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(security)]
) -> TokenData:
    return await validate_token_multitenant(credentials.credentials)


async def get_current_user(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    if token.is_service_account:
        raise HTTPException(403, "This endpoint requires a human user")
    return token


def require_role(role: str, client_id: Optional[str] = None):
    async def _check(
        token: Annotated[TokenData, Depends(get_current_token)]
    ) -> TokenData:
        if not token.has_role(role, client_id):
            raise HTTPException(403, f"Required role: {role}")
        return token
    return _check
```

### 3.3 middleware/tenant.py — Tenant Context

```python
"""
middleware/tenant.py

Injects tenant_id into every request's state.
Routes can access request.state.tenant_id without re-parsing the token.
"""
import logging
from typing import Optional

from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

logger = logging.getLogger(__name__)


class TenantMiddleware(BaseHTTPMiddleware):
    """
    Extracts tenant information from the JWT and injects it into request state.
    
    This is a "best-effort" middleware — it does NOT validate the token.
    Token validation happens in the route dependencies.
    This middleware only provides early access to tenant_id for logging/routing.
    """
    
    async def dispatch(self, request: Request, call_next):
        # Extract tenant from Authorization header (unvalidated peek)
        tenant_id = self._extract_tenant(request)
        request.state.tenant_id = tenant_id
        
        # Add tenant to log context
        if tenant_id:
            logger.debug(f"Request from tenant: {tenant_id} | {request.method} {request.url.path}")
        
        response = await call_next(request)
        
        # Optionally add tenant to response headers for debugging
        if tenant_id and settings.debug:
            response.headers["X-Tenant-ID"] = tenant_id
        
        return response
    
    def _extract_tenant(self, request: Request) -> Optional[str]:
        """Peek at the JWT to get the realm. No signature check."""
        auth = request.headers.get("Authorization", "")
        if not auth.startswith("Bearer "):
            return None
        
        token = auth[len("Bearer "):]
        
        try:
            from jose import jwt as jose_jwt
            payload = jose_jwt.decode(
                token, "",
                options={"verify_signature": False, "verify_aud": False, "verify_exp": False}
            )
            iss = payload.get("iss", "")
            import re
            match = re.search(r"/realms/([^/]+)$", iss)
            return match.group(1) if match else None
        except Exception:
            return None
```

### 3.4 core/config.py — Multi-Tenant Settings

```python
"""
core/config.py
"""
from typing import Optional
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")
    
    # Keycloak
    keycloak_url: str = "http://localhost:8080"
    keycloak_realm: str = "biovault"      # default realm (for single-tenant fallback)
    keycloak_client_id: str = "biovault-api"
    
    # Multi-tenancy
    # Set to None to allow any realm from our Keycloak instance.
    # Set to a comma-separated list to restrict: "mayo-clinic,mit-genomics,who-research"
    allowed_realms_str: Optional[str] = "mayo-clinic,mit-genomics,who-research"
    
    @property
    def allowed_realms(self) -> Optional[set[str]]:
        if self.allowed_realms_str:
            return set(r.strip() for r in self.allowed_realms_str.split(","))
        return None
    
    # Database
    database_url: str = "postgresql://biovault:biovault@localhost:5432/biovault"
    
    # App
    debug: bool = False
    environment: str = "development"


settings = Settings()
```

---

## Part 4: Database Partitioning

Every table that contains tenant-specific data has a `tenant_id` column.

### 4.1 Database Schema

```sql
-- All tables that hold tenant data follow this pattern:

CREATE TABLE genome_sequences (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   VARCHAR(100) NOT NULL,    -- matches realm name: "mayo-clinic"
    patient_id  VARCHAR(255) NOT NULL,    -- Keycloak sub of the patient
    sensitivity_level  INTEGER NOT NULL DEFAULT 3,
    sequence_data_encrypted BYTEA,        -- encrypted at rest
    upload_date TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    status      VARCHAR(50) DEFAULT 'pending_analysis',
    owning_institution VARCHAR(100) NOT NULL
);

-- Partition by tenant for performance at scale
CREATE TABLE genome_sequences_mayo    PARTITION OF genome_sequences FOR VALUES IN ('mayo-clinic');
CREATE TABLE genome_sequences_mit     PARTITION OF genome_sequences FOR VALUES IN ('mit-genomics');
CREATE TABLE genome_sequences_who     PARTITION OF genome_sequences FOR VALUES IN ('who-research');

-- Index on tenant_id for all cross-tenant queries
CREATE INDEX idx_genome_tenant ON genome_sequences(tenant_id);
CREATE INDEX idx_genome_patient ON genome_sequences(tenant_id, patient_id);

-- PostgreSQL Row Level Security (belt AND suspenders)
ALTER TABLE genome_sequences ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON genome_sequences
    USING (tenant_id = current_setting('app.current_tenant'));
    
-- The application sets: SET LOCAL app.current_tenant = 'mayo-clinic';
-- PostgreSQL enforces that every query only sees that tenant's rows.
```

### 4.2 SQLAlchemy Models with Tenant Enforcement

```python
# models/genome.py
from uuid import uuid4
from sqlalchemy import Column, String, Integer, DateTime, func
from sqlalchemy.dialects.postgresql import UUID, BYTEA
from core.database import Base


class GenomeSequence(Base):
    __tablename__ = "genome_sequences"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id = Column(String(100), nullable=False, index=True)
    patient_id = Column(String(255), nullable=False)
    sensitivity_level = Column(Integer, default=3)
    sequence_data_encrypted = Column(BYTEA)
    upload_date = Column(DateTime(timezone=True), server_default=func.now())
    status = Column(String(50), default="pending_analysis")
    owning_institution = Column(String(100), nullable=False)
```

```python
# core/database.py
from contextlib import contextmanager
from typing import Generator

from sqlalchemy import create_engine, event, text
from sqlalchemy.orm import sessionmaker, Session, DeclarativeBase
from sqlalchemy.pool import NullPool

from core.config import settings


class Base(DeclarativeBase):
    pass


engine = create_engine(
    settings.database_url,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
)


def _set_tenant_context(connection, tenant_id: str):
    """
    Set the PostgreSQL session variable for RLS.
    Called before every query in a tenant-scoped session.
    """
    connection.execute(
        text("SET LOCAL app.current_tenant = :tenant"),
        {"tenant": tenant_id},
    )


def get_tenant_session(tenant_id: str) -> Generator[Session, None, None]:
    """
    FastAPI dependency: get a database session scoped to a specific tenant.
    PostgreSQL RLS will enforce row-level isolation automatically.
    """
    SessionFactory = sessionmaker(bind=engine, autocommit=False, autoflush=False)
    session = SessionFactory()
    
    try:
        # Set RLS context — every query in this session is tenant-scoped
        session.execute(
            text("SET LOCAL app.current_tenant = :tenant"),
            {"tenant": tenant_id},
        )
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()


# For use in routes:
def get_db_for_tenant(token: TokenData = Depends(get_current_token)):
    yield from get_tenant_session(token.tenant_id)
```

### 4.3 Using Tenant Context in Routes

```python
# routers/genomes.py (multi-tenant version)
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session

from core.auth import TokenData, get_current_user
from core.database import get_db_for_tenant
from models.genome import GenomeSequence

router = APIRouter(prefix="/genomes", tags=["Genomes"])


@router.get("/")
async def list_genomes(
    token: TokenData = Depends(get_current_user),
    db: Session = Depends(get_db_for_tenant),  # Session is already scoped to tenant
):
    # This query ONLY returns rows where tenant_id = token.tenant_id
    # PostgreSQL RLS enforces this even if we forget to add a filter
    genomes = db.query(GenomeSequence).all()
    
    return [
        {
            "id": str(g.id),
            "patient_id": g.patient_id,
            "status": g.status,
            "sensitivity_level": g.sensitivity_level,
            "tenant_id": g.tenant_id,
        }
        for g in genomes
    ]
```

---

## Part 5: Cross-Realm Federated Research

### 5.1 The Problem

Bob Jones (MIT researcher) needs access to a specific Mayo Clinic study for a joint genome analysis project. He has IRB approval from both institutions. How does he access Mayo's data?

### 5.2 Solution A: IDP Federation (Realm-to-Realm Trust)

Mayo Clinic's Keycloak realm adds MIT's realm as an Identity Provider. When Bob tries to access BioVault with Mayo, he's redirected to his MIT Keycloak for authentication. MIT issues a token. Mayo Keycloak accepts it, maps roles, and issues a Mayo token that includes guest permissions for the study.

**Setup in Mayo's realm:**

1. **Identity Providers** → **Add provider** → **OpenID Connect v1.0**
2. Config:
   - **Alias:** `mit-genomics`
   - **Display Name:** MIT Genomics Lab
   - **Authorization URL:** `http://localhost:8080/realms/mit-genomics/protocol/openid-connect/auth`
   - **Token URL:** `http://localhost:8080/realms/mit-genomics/protocol/openid-connect/token`
   - **Client ID:** (create a dedicated OIDC client in mit-genomics realm for this purpose)
   - **Client Secret:** from the mit-genomics OIDC client

3. **Mappers** — when a MIT user logs in via federation, map their claims:
   - Map `email` → email
   - Map `preferred_username` → username
   - Add hardcoded attribute: `home_institution` = `mit-genomics`
   - Add hardcoded role: `guest-researcher` (a mayo realm role)

**The flow:**
```
Bob (browser) → BioVault login → Mayo Keycloak login page
→ "Sign in with MIT Genomics Lab" button
→ Redirect to MIT Keycloak → Bob enters MIT credentials
→ MIT issues token → Mayo Keycloak receives it
→ Mayo Keycloak creates local session for Bob (linked/broker account)
→ Mayo issues its own JWT with Bob's mapped roles
→ BioVault receives Mayo JWT — treats Bob as a guest researcher
```

### 5.3 Solution B: Central Federation Realm

Create a central `biovault-federation` realm that all institutional realms trust. Cross-institutional researchers register once in the federation realm.

```
biovault-federation (central)
├── Trusts: mayo-clinic realm
├── Trusts: mit-genomics realm  
└── Trusts: who-research realm

For cross-institutional access:
1. Joint Study application in biovault-federation
2. Users authenticate to biovault-federation using their home IDP
3. biovault-federation issues a token valid for cross-institution access
4. BioVault API validates federation realm tokens separately
```

### 5.4 Research Study Token

When a user is part of a cross-institutional study, their token should carry both home institution and study permissions:

```json
{
  "sub": "bob-jones-uuid",
  "preferred_username": "jones@mit.edu",
  "home_institution": "mit-genomics",
  "guest_institution": "mayo-clinic",
  "realm_roles": ["researcher", "guest-researcher"],
  "study_access": ["STUDY-2024-001", "STUDY-2024-042"],
  "irb_approved": true,
  "irb_number": "MIT-2024-0042",
  "azp": "biovault-frontend"
}
```

Add custom claims via a **Protocol Mapper** in Mayo's realm:
1. Clients → `biovault-frontend` → Client scopes → Mappers → Create
2. **Mapper type:** Hardcoded Claim (for static values) or User Attribute (for dynamic)
3. Map `study_access` from a user attribute

---

## Part 6: Testing Multi-Tenancy

### 6.1 Test: Tenant Isolation

```bash
# 1. Get a token from MIT realm
MIT_TOKEN=$(curl -s -X POST \
  http://localhost:8080/realms/mit-genomics/protocol/openid-connect/token \
  -d "grant_type=password" \
  -d "client_id=biovault-frontend" \
  -d "username=dr.jones" \
  -d "password=Password123!" \
  | jq -r '.access_token')

# 2. Call BioVault API with MIT token — should see MIT genomes only
curl -s http://localhost:8000/genomes/ \
  -H "Authorization: Bearer $MIT_TOKEN" | jq .

# 3. Get a Mayo token
MAYO_TOKEN=$(curl -s -X POST \
  http://localhost:8080/realms/mayo-clinic/protocol/openid-connect/token \
  -d "grant_type=password" \
  -d "client_id=biovault-frontend" \
  -d "username=dr.smith" \
  -d "password=Password123!" \
  | jq -r '.access_token')

# 4. Call BioVault API with Mayo token — should see Mayo genomes only
curl -s http://localhost:8000/genomes/ \
  -H "Authorization: Bearer $MAYO_TOKEN" | jq .

# 5. Attempt: use MIT token to access Mayo genome ID
MAYO_GENOME_ID="some-mayo-genome-uuid"
curl -s http://localhost:8000/genomes/$MAYO_GENOME_ID \
  -H "Authorization: Bearer $MIT_TOKEN" \
  -o /dev/null -w "%{http_code}"
# Expected: 403 or 404 — PostgreSQL RLS prevents this
```

### 6.2 Test: Cross-Realm Federation

```bash
# After setting up MIT as an IDP in Mayo's realm:

# 1. Navigate to Mayo login page in browser
# 2. Click "Sign in with MIT Genomics Lab"
# 3. Log in as dr.jones (MIT credentials)
# 4. Mayo issues a token for Bob as a guest researcher
# 5. Check token: should have both "researcher" and "guest-researcher" roles

# To test programmatically — extract token after browser flow and decode:
echo $FEDERATED_TOKEN | cut -d. -f2 | base64 -d | jq .
# Should show: "home_institution": "mit-genomics", "guest_institution": "mayo-clinic"
```

### 6.3 Verify JWKS Caching

```bash
# The FastAPI app should not fetch JWKS on every request.
# Check logs for "Fetching JWKS for realm:" — should appear only on first call per realm.

# Make 10 requests with MIT token — JWKS fetch should appear only once
for i in {1..10}; do
  curl -s http://localhost:8000/genomes/ -H "Authorization: Bearer $MIT_TOKEN" > /dev/null
done

# Check logs:
docker logs biovault-api 2>&1 | grep "Fetching JWKS"
# Should appear exactly once per realm
```

---

## Exercises

1. **Three-realm setup:** Following Part 2, create all three realms and test users. Verify that `dr.smith` (Mayo) and `dr.jones` (MIT) can each log in and get tokens from their respective realms.

2. **Tenant isolation verification:** Seed the database with genome records for each tenant. Use the `tenant_id` field to set them correctly. Verify that MIT's token only returns MIT genomes.

3. **Middleware inspection:** Add a log statement to the `TenantMiddleware` that prints `tenant_id` for each request. Make requests with tokens from different realms. Confirm the correct tenant is extracted each time.

4. **IDP federation:** Set up MIT as an identity provider in Mayo's realm. Walk through the federated login flow in the browser. Capture the token and confirm it includes `home_institution: mit-genomics`.

5. **RLS testing:** Try to write a SQLAlchemy query that deliberately omits the tenant filter (i.e., `db.query(GenomeSequence).all()` without any filter). Confirm that PostgreSQL RLS still prevents cross-tenant data from appearing.

6. **Token from unknown realm:** Create a fourth realm `attacker-realm` with a user. Get a token from it. Send it to BioVault. Confirm the API rejects it with 401 (due to the `allowed_realms` whitelist).

---

## Key Takeaways

- Realm-per-tenant gives Keycloak-enforced isolation — no application bugs can bridge tenants
- The `iss` claim is how a multi-tenant API knows which realm issued a token
- JWKS caching per realm is essential — don't fetch keys on every request
- Never trust the `iss` claim implicitly — validate that it comes from your Keycloak instance and a known realm
- PostgreSQL RLS is a second layer of isolation — defense in depth
- IDP federation enables cross-realm access without sharing credentials
- The `tenant_id` pattern scales cleanly: adding a fourth institution is adding a new realm and DB row

---

## References

- Keycloak Multi-Tenancy: https://www.keycloak.org/docs/latest/server_admin/#realm-vs-groups-for-multi-tenancy
- PostgreSQL Row Level Security: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- OpenID Connect Federation: https://openid.net/specs/openid-federation-1_0.html
- OAuth 2.0 Token Binding: RFC 8471
