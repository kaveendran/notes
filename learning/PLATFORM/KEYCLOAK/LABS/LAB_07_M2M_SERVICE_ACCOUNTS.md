# Lab 07: Machine-to-Machine Authentication with Service Accounts

**Series:** Keycloak Mastery — BioVault Platform  
**Prerequisite:** Labs 01–06  
**Time:** 90 minutes  
**Difficulty:** Intermediate

---

## Objective

Implement machine-to-machine (M2M) authentication for BioVault's automated genome analysis pipelines using the OAuth 2.0 Client Credentials flow. No human interaction. No browser redirect. A Python service fetches a token directly from Keycloak and calls the BioVault API as an authenticated service identity.

---

## BioVault Context

Genome analysis is a multi-stage automated process:

```
Raw Sequence Upload
        │
        ▼
[genomics-ingestion-service]   ← writes genome records to BioVault API
        │
        ▼
[genomics-analysis-service]    ← reads sequences, writes analysis results
        │
        ▼
[report-generator-service]     ← reads results, assembles patient reports
```

None of these services has a user logged in. They run on a schedule or triggered by events. They authenticate to Keycloak with their own client credentials — a client ID and secret — and receive a token that the BioVault API validates just like a user token.

This is the OAuth 2.0 Client Credentials Grant (RFC 6749 §4.4).

---

## Theory: Client Credentials Flow

```
Pipeline Service                   Keycloak                      BioVault API
       │                               │                               │
       │  POST /token                  │                               │
       │  client_id=pipeline-service   │                               │
       │  client_secret=<secret>       │                               │
       │  grant_type=client_credentials│                               │
       │──────────────────────────────>│                               │
       │                               │  validate credentials         │
       │  { access_token, expires_in } │                               │
       │<──────────────────────────────│                               │
       │                               │                               │
       │  GET /genomes/                │                               │
       │  Authorization: Bearer <token>│                               │
       │──────────────────────────────────────────────────────────────>│
       │                               │  GET /realms/.../certs        │
       │                               │<──────────────────────────────│
       │                               │  { JWKS }                     │
       │                               │──────────────────────────────>│
       │                               │  validate token signature     │
       │                               │  check roles/claims           │
       │  200 OK { genomes: [...] }    │                               │
       │<──────────────────────────────────────────────────────────────│
```

Key difference from authorization code flow:
- No user, no browser, no redirect
- Token is issued directly to the service
- Token contains no `sub` for a human user — the `sub` is the service account user ID
- `azp` (authorized party) claim identifies which client sent the request
- No refresh token — when the token expires, the service simply re-fetches

---

## Part 1: Keycloak Setup

### 1.1 Create the pipeline-service Client

In the Keycloak Admin Console (http://localhost:8080):

1. Navigate to **Clients** → **Create client**
2. Fill in:
   - **Client type:** OpenID Connect
   - **Client ID:** `pipeline-service`
   - **Name:** BioVault Pipeline Service
3. Click **Next**
4. On the Capability config screen:
   - **Client authentication:** ON (this makes it confidential)
   - **Authorization:** OFF (M2M doesn't need UMA)
   - **Authentication flow:** uncheck everything EXCEPT **Service accounts roles**
   - The "Service accounts roles" checkbox is what enables the Client Credentials grant
5. Click **Next**, then **Save**

After saving:
- Go to the **Credentials** tab — copy the **Client secret**. You'll need this.
- Go to the **Service accounts roles** tab — this is the Keycloak user that represents this service

### 1.2 Create Client Roles

A service account should have the least privilege necessary. We define client-scoped roles rather than realm roles to keep pipeline permissions isolated.

In the `pipeline-service` client:

1. Go to **Roles** tab → **Create role**
2. Create these roles one by one:

| Role Name         | Description                                      |
|-------------------|--------------------------------------------------|
| `pipeline.read`   | Read genome sequences and metadata               |
| `pipeline.write`  | Create and update analysis results               |
| `pipeline.trigger`| Trigger downstream pipeline stages              |

### 1.3 Assign Roles to the Service Account

The service account is a Keycloak user auto-created when you enabled "Service accounts roles". Assigning roles to the service account is what makes the access token contain those roles.

1. In the `pipeline-service` client, go to **Service accounts roles** tab
2. Click **Assign role**
3. Filter by client: select `pipeline-service` from the dropdown
4. Assign: `pipeline.read`, `pipeline.write`, `pipeline.trigger`

To verify: after assigning, the listed roles should show all three.

### 1.4 REST API Equivalent (for automation/CI)

```bash
# Get admin token
ADMIN_TOKEN=$(curl -s -X POST http://localhost:8080/realms/master/protocol/openid-connect/token \
  -d "client_id=admin-cli&username=admin&password=admin&grant_type=password" \
  | jq -r '.access_token')

REALM=biovault

# Create client
curl -s -X POST http://localhost:8080/admin/realms/$REALM/clients \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "pipeline-service",
    "name": "BioVault Pipeline Service",
    "enabled": true,
    "publicClient": false,
    "serviceAccountsEnabled": true,
    "authorizationServicesEnabled": false,
    "standardFlowEnabled": false,
    "implicitFlowEnabled": false,
    "directAccessGrantsEnabled": false,
    "protocol": "openid-connect"
  }'

# Get client UUID
CLIENT_UUID=$(curl -s http://localhost:8080/admin/realms/$REALM/clients?clientId=pipeline-service \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.[0].id')

# Create client roles
for ROLE in pipeline.read pipeline.write pipeline.trigger; do
  curl -s -X POST http://localhost:8080/admin/realms/$REALM/clients/$CLIENT_UUID/roles \
    -H "Authorization: Bearer $ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"name\": \"$ROLE\"}"
done

# Get service account user ID
SA_USER_ID=$(curl -s \
  "http://localhost:8080/admin/realms/$REALM/clients/$CLIENT_UUID/service-account-user" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.id')

# Get role objects
ROLE_OBJECTS=$(curl -s \
  "http://localhost:8080/admin/realms/$REALM/clients/$CLIENT_UUID/roles" \
  -H "Authorization: Bearer $ADMIN_TOKEN")

# Assign all roles to service account
curl -s -X POST \
  "http://localhost:8080/admin/realms/$REALM/users/$SA_USER_ID/role-mappings/clients/$CLIENT_UUID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d "$ROLE_OBJECTS"
```

### 1.5 Test Token Fetch Manually

```bash
curl -s -X POST \
  http://localhost:8080/realms/biovault/protocol/openid-connect/token \
  -d "grant_type=client_credentials" \
  -d "client_id=pipeline-service" \
  -d "client_secret=YOUR_SECRET_HERE" \
  | jq .
```

Expected response:
```json
{
  "access_token": "eyJhbGci...",
  "expires_in": 300,
  "token_type": "Bearer",
  "not-before-policy": 0,
  "scope": "email profile"
}
```

Decode the token at jwt.io. Look for:
- `azp`: `pipeline-service`
- `sub`: the service account user ID (a UUID)
- `resource_access.pipeline-service.roles`: `["pipeline.read", "pipeline.write", "pipeline.trigger"]`

---

## Part 2: Python M2M Client

### 2.1 Project Structure

```
pipeline-client/
  keycloak_client.py     # Token management
  biovault_client.py     # BioVault API calls
  pipeline_runner.py     # Example pipeline that uses both
  requirements.txt
```

### 2.2 keycloak_client.py — Token Lifecycle Management

The core pattern: cache the token, re-fetch when it's within 60 seconds of expiry.

```python
"""
keycloak_client.py

Manages OAuth 2.0 Client Credentials tokens for service-to-service auth.

Design decisions:
  - Token is cached in memory (acceptable for a long-running service)
  - Re-fetch 60 seconds before expiry to avoid clock skew issues
  - No refresh token in client_credentials — just re-fetch
  - httpx.AsyncClient is injected with auth so callers don't handle tokens
"""
import time
import logging
from dataclasses import dataclass, field
from typing import Optional

import httpx

logger = logging.getLogger(__name__)


@dataclass
class TokenCache:
    access_token: str
    expires_at: float  # unix timestamp
    
    def is_valid(self, buffer_seconds: int = 60) -> bool:
        """Returns True if token has more than buffer_seconds of life left."""
        return time.time() < (self.expires_at - buffer_seconds)


class KeycloakServiceClient:
    """
    OAuth 2.0 Client Credentials client for Keycloak.
    
    Usage:
        client = KeycloakServiceClient(
            keycloak_url="http://localhost:8080",
            realm="biovault",
            client_id="pipeline-service",
            client_secret="your-secret"
        )
        
        # Use the authenticated httpx client:
        async with client.get_http_client() as http:
            resp = await http.get("http://biovault-api/genomes/")
    """
    
    def __init__(
        self,
        keycloak_url: str,
        realm: str,
        client_id: str,
        client_secret: str,
        token_buffer_seconds: int = 60,
    ):
        self.token_url = f"{keycloak_url}/realms/{realm}/protocol/openid-connect/token"
        self.client_id = client_id
        self.client_secret = client_secret
        self.token_buffer_seconds = token_buffer_seconds
        self._cache: Optional[TokenCache] = None
        
    async def _fetch_token(self) -> TokenCache:
        """
        Fetch a new token from Keycloak using client credentials grant.
        This is a direct POST — no browser, no redirect.
        """
        logger.info(f"Fetching new token for client_id={self.client_id}")
        
        async with httpx.AsyncClient() as http:
            response = await http.post(
                self.token_url,
                data={
                    "grant_type": "client_credentials",
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                },
                headers={"Content-Type": "application/x-www-form-urlencoded"},
                timeout=10.0,
            )
            response.raise_for_status()
            
        token_data = response.json()
        access_token = token_data["access_token"]
        expires_in = token_data["expires_in"]  # seconds
        
        # Calculate absolute expiry time
        expires_at = time.time() + expires_in
        
        logger.info(
            f"Token fetched for {self.client_id}, "
            f"expires_in={expires_in}s, "
            f"expires_at={expires_at:.0f}"
        )
        
        return TokenCache(
            access_token=access_token,
            expires_at=expires_at,
        )
    
    async def get_token(self) -> str:
        """
        Return a valid access token. Fetches a new one if the cache is empty
        or the cached token is within buffer_seconds of expiry.
        """
        if self._cache is None or not self._cache.is_valid(self.token_buffer_seconds):
            self._cache = await self._fetch_token()
        return self._cache.access_token
    
    async def get_http_client(self) -> httpx.AsyncClient:
        """
        Return an httpx.AsyncClient with the Bearer token pre-injected.
        
        This is the recommended way to make API calls — the client handles
        token injection transparently.
        
        NOTE: The returned client should be used as an async context manager
        or closed explicitly. However, note this is a fresh client per call.
        For high-throughput services, consider connection pooling — see the
        PooledServiceClient pattern in the extended notes.
        """
        token = await self.get_token()
        return httpx.AsyncClient(
            headers={"Authorization": f"Bearer {token}"},
            timeout=30.0,
        )


class PooledServiceClient(KeycloakServiceClient):
    """
    Extended version with a persistent connection pool.
    For services making many frequent calls to the same API.
    
    The token refresh is handled via an httpx auth class that
    checks token validity before each request.
    """
    
    def __init__(self, base_url: str, **kwargs):
        super().__init__(**kwargs)
        self.base_url = base_url
        self._http_client: Optional[httpx.AsyncClient] = None
    
    class _BearerTokenAuth(httpx.Auth):
        def __init__(self, token_getter):
            self._token_getter = token_getter
            
        def auth_flow(self, request):
            # Note: httpx.Auth.auth_flow is synchronous in 0.24.x
            # For async, use AsyncAuth — see httpx docs
            raise NotImplementedError("Use AsyncBearerTokenAuth for async flows")
    
    class _AsyncBearerTokenAuth(httpx.AsyncAuth):
        def __init__(self, token_getter):
            self._token_getter = token_getter
        
        async def async_auth_flow(self, request):
            token = await self._token_getter()
            request.headers["Authorization"] = f"Bearer {token}"
            yield request
    
    async def __aenter__(self):
        auth = self._AsyncBearerTokenAuth(self.get_token)
        self._http_client = httpx.AsyncClient(
            base_url=self.base_url,
            auth=auth,
            timeout=30.0,
        )
        return self
    
    async def __aexit__(self, *args):
        if self._http_client:
            await self._http_client.aclose()
    
    @property
    def http(self) -> httpx.AsyncClient:
        if not self._http_client:
            raise RuntimeError("Use 'async with PooledServiceClient(...) as client:'")
        return self._http_client
```

### 2.3 biovault_client.py — API Calls

```python
"""
biovault_client.py

High-level client for the BioVault API.
Wraps HTTP calls with typed methods.
"""
import logging
from typing import Optional
from uuid import UUID

from keycloak_client import KeycloakServiceClient

logger = logging.getLogger(__name__)


class BioVaultClient:
    """
    Client for the BioVault REST API.
    Uses KeycloakServiceClient to automatically inject Bearer tokens.
    """
    
    def __init__(
        self,
        biovault_url: str,
        keycloak_client: KeycloakServiceClient,
    ):
        self.biovault_url = biovault_url.rstrip("/")
        self.kc = keycloak_client
    
    async def get_genome(self, genome_id: UUID) -> dict:
        """Fetch a genome sequence record. Requires pipeline.read role."""
        async with await self.kc.get_http_client() as http:
            response = await http.get(
                f"{self.biovault_url}/pipelines/genomes/{genome_id}"
            )
            response.raise_for_status()
            return response.json()
    
    async def list_pending_genomes(self) -> list[dict]:
        """List genome records awaiting analysis. Requires pipeline.read."""
        async with await self.kc.get_http_client() as http:
            response = await http.get(
                f"{self.biovault_url}/pipelines/genomes/",
                params={"status": "pending_analysis"},
            )
            response.raise_for_status()
            return response.json()
    
    async def write_analysis_result(
        self,
        genome_id: UUID,
        result_data: dict,
        pipeline_id: str,
    ) -> dict:
        """Write analysis results. Requires pipeline.write role."""
        async with await self.kc.get_http_client() as http:
            response = await http.post(
                f"{self.biovault_url}/pipelines/results/",
                json={
                    "genome_id": str(genome_id),
                    "pipeline_id": pipeline_id,
                    "result_data": result_data,
                },
            )
            response.raise_for_status()
            return response.json()
    
    async def trigger_downstream(
        self,
        genome_id: UUID,
        next_stage: str,
    ) -> dict:
        """Signal a downstream pipeline stage. Requires pipeline.trigger."""
        async with await self.kc.get_http_client() as http:
            response = await http.post(
                f"{self.biovault_url}/pipelines/trigger/",
                json={
                    "genome_id": str(genome_id),
                    "next_stage": next_stage,
                },
            )
            response.raise_for_status()
            return response.json()
```

### 2.4 pipeline_runner.py — Putting It Together

```python
"""
pipeline_runner.py

Example: genomics-analysis-service reads pending genomes,
runs analysis (simulated), writes results, triggers reporting.
"""
import asyncio
import logging
import os
from uuid import UUID

from keycloak_client import KeycloakServiceClient
from biovault_client import BioVaultClient

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(name)s %(levelname)s %(message)s"
)
logger = logging.getLogger("genomics-analysis-service")


async def analyse_genome(genome: dict) -> dict:
    """
    Simulated analysis. In real code this calls GATK, DeepVariant, etc.
    Returns a dict of variant calls.
    """
    await asyncio.sleep(0.5)  # simulate processing time
    return {
        "variant_count": 42,
        "pathogenic_variants": ["BRCA1:c.5266dupC"],
        "quality_score": 0.98,
        "pipeline_version": "2.3.1",
    }


async def run_analysis_pipeline():
    # --- Service identity ---
    kc = KeycloakServiceClient(
        keycloak_url=os.environ["KEYCLOAK_URL"],
        realm=os.environ.get("KEYCLOAK_REALM", "biovault"),
        client_id=os.environ["PIPELINE_CLIENT_ID"],
        client_secret=os.environ["PIPELINE_CLIENT_SECRET"],
    )
    
    biovault = BioVaultClient(
        biovault_url=os.environ["BIOVAULT_API_URL"],
        keycloak_client=kc,
    )
    
    logger.info("genomics-analysis-service starting")
    
    # --- Fetch work ---
    pending = await biovault.list_pending_genomes()
    logger.info(f"Found {len(pending)} genomes awaiting analysis")
    
    for genome in pending:
        genome_id = UUID(genome["id"])
        logger.info(f"Processing genome {genome_id}")
        
        try:
            # Fetch full sequence
            full_genome = await biovault.get_genome(genome_id)
            
            # Run analysis
            results = await analyse_genome(full_genome)
            
            # Write results back
            await biovault.write_analysis_result(
                genome_id=genome_id,
                result_data=results,
                pipeline_id="genomics-analysis-service@2.3.1",
            )
            logger.info(f"Analysis complete for genome {genome_id}")
            
            # Trigger report generation
            await biovault.trigger_downstream(
                genome_id=genome_id,
                next_stage="report-generation",
            )
            logger.info(f"Triggered report generation for genome {genome_id}")
            
        except Exception as e:
            logger.error(f"Failed to process genome {genome_id}: {e}")
            # In production: dead-letter queue, alert, retry with backoff


if __name__ == "__main__":
    asyncio.run(run_analysis_pipeline())
```

### 2.5 requirements.txt

```
httpx==0.27.0
python-jose[cryptography]==3.3.0
pydantic==2.7.1
pydantic-settings==2.3.1
```

---

## Part 3: FastAPI — Receiving End

The BioVault API receives requests from pipeline services. The token it receives is a regular JWT signed by Keycloak — the validation logic is the same as for user tokens. The difference is in the claims.

### 3.1 Understanding the M2M Token Claims

A client credentials token looks like:

```json
{
  "iss": "http://localhost:8080/realms/biovault",
  "sub": "a3f91b2c-...",         ← service account user ID
  "azp": "pipeline-service",     ← authorized party = the client that got this token
  "preferred_username": "service-account-pipeline-service",
  "resource_access": {
    "pipeline-service": {
      "roles": ["pipeline.read", "pipeline.write", "pipeline.trigger"]
    }
  },
  "exp": 1716000000,
  "iat": 1715999700
}
```

Key differences from a user token:
- `preferred_username` starts with `service-account-`
- `azp` identifies the calling service (use this for audit logs)
- Roles are under `resource_access.<client_id>.roles`, not realm roles

### 3.2 core/auth.py — Extended for M2M

```python
"""
core/auth.py

JWT validation for both user tokens (authorization code flow)
and service account tokens (client credentials flow).
"""
import logging
from functools import lru_cache
from typing import Optional, Annotated

import httpx
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError, ExpiredSignatureError
from pydantic import BaseModel

from core.config import settings

logger = logging.getLogger(__name__)
security = HTTPBearer()


# ---------------------------------------------------------------------------
# JWKS cache — fetch public keys from Keycloak once, reuse
# ---------------------------------------------------------------------------

_jwks_cache: dict = {}


async def get_jwks(realm_url: str) -> dict:
    """
    Fetch and cache the JSON Web Key Set from Keycloak.
    The JWKS URL is: {realm_url}/protocol/openid-connect/certs
    """
    if realm_url not in _jwks_cache:
        jwks_url = f"{realm_url}/protocol/openid-connect/certs"
        async with httpx.AsyncClient() as client:
            response = await client.get(jwks_url, timeout=5.0)
            response.raise_for_status()
            _jwks_cache[realm_url] = response.json()
        logger.info(f"JWKS fetched and cached for {realm_url}")
    return _jwks_cache[realm_url]


def clear_jwks_cache():
    """Call this if you rotate Keycloak signing keys."""
    _jwks_cache.clear()


# ---------------------------------------------------------------------------
# Token data model
# ---------------------------------------------------------------------------

class TokenData(BaseModel):
    sub: str                           # user ID or service account ID
    preferred_username: str
    email: Optional[str] = None
    azp: Optional[str] = None         # which client issued the request
    realm_roles: list[str] = []
    client_roles: dict[str, list[str]] = {}  # client_id → [roles]
    is_service_account: bool = False
    
    @property
    def all_roles(self) -> set[str]:
        """Flat set of all roles across realm and all clients."""
        roles = set(self.realm_roles)
        for client_roles in self.client_roles.values():
            roles.update(client_roles)
        return roles
    
    def has_role(self, role: str, client_id: Optional[str] = None) -> bool:
        """
        Check if the token contains a given role.
        If client_id is specified, check only that client's roles.
        Otherwise check realm roles + all client roles.
        """
        if client_id:
            return role in self.client_roles.get(client_id, [])
        return role in self.all_roles
    
    def get_pipeline_client_id(self) -> Optional[str]:
        """For service accounts, return the client ID (azp)."""
        if self.is_service_account:
            return self.azp
        return None


# ---------------------------------------------------------------------------
# Token validation
# ---------------------------------------------------------------------------

async def validate_token(token: str) -> TokenData:
    """
    Validate a JWT from Keycloak.
    Works for both user tokens and service account tokens.
    """
    realm_url = f"{settings.keycloak_url}/realms/{settings.keycloak_realm}"
    
    try:
        jwks = await get_jwks(realm_url)
        
        # jose.jwt.decode handles key selection from the JWKS automatically
        payload = jwt.decode(
            token,
            jwks,
            algorithms=["RS256"],
            audience=settings.keycloak_client_id,
            options={
                # If your Keycloak client doesn't have a specific audience,
                # you may need: "verify_aud": False
                # Better: set the correct audience in Keycloak client config
            }
        )
    except ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has expired",
            headers={"WWW-Authenticate": "Bearer"},
        )
    except JWTError as e:
        logger.warning(f"JWT validation failed: {e}")
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    # Extract realm roles
    realm_access = payload.get("realm_access", {})
    realm_roles = realm_access.get("roles", [])
    
    # Extract all client roles
    resource_access = payload.get("resource_access", {})
    client_roles = {
        client: data.get("roles", [])
        for client, data in resource_access.items()
        if isinstance(data, dict)
    }
    
    # Detect service account
    preferred_username = payload.get("preferred_username", "")
    is_service_account = preferred_username.startswith("service-account-")
    
    return TokenData(
        sub=payload["sub"],
        preferred_username=preferred_username,
        email=payload.get("email"),
        azp=payload.get("azp"),
        realm_roles=realm_roles,
        client_roles=client_roles,
        is_service_account=is_service_account,
    )


# ---------------------------------------------------------------------------
# FastAPI dependencies
# ---------------------------------------------------------------------------

async def get_current_token(
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(security)]
) -> TokenData:
    """Base dependency: validate token and return TokenData."""
    return await validate_token(credentials.credentials)


async def get_current_user(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    """Dependency: requires a human user (not a service account)."""
    if token.is_service_account:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="This endpoint requires human user authentication",
        )
    return token


async def get_current_service(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    """Dependency: requires a service account (M2M only)."""
    if not token.is_service_account:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="This endpoint is for pipeline services only",
        )
    return token


def require_role(role: str, client_id: Optional[str] = None):
    """
    Dependency factory: require a specific role.
    
    Usage:
        @router.get("/", dependencies=[Depends(require_role("pipeline.read", "pipeline-service"))])
    """
    async def _check_role(
        token: Annotated[TokenData, Depends(get_current_token)]
    ) -> TokenData:
        if not token.has_role(role, client_id):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Required role: {role}",
            )
        return token
    return _check_role


def require_any_role(*roles: str):
    """Require at least one of the given roles."""
    async def _check(
        token: Annotated[TokenData, Depends(get_current_token)]
    ) -> TokenData:
        if not any(token.has_role(r) for r in roles):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Required one of roles: {roles}",
            )
        return token
    return _check
```

### 3.3 routers/pipelines.py — M2M Endpoints

```python
"""
routers/pipelines.py

Endpoints exclusively for pipeline service accounts.
All require service account tokens. No human users.
"""
import logging
from uuid import UUID
from datetime import datetime, timezone
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel
from sqlalchemy.orm import Session

from core.auth import TokenData, get_current_service, require_role
from core.database import get_db
from middleware.logging import audit_log

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/pipelines", tags=["Pipeline M2M"])


# ---------------------------------------------------------------------------
# Request / Response models
# ---------------------------------------------------------------------------

class AnalysisResultCreate(BaseModel):
    genome_id: UUID
    pipeline_id: str
    result_data: dict


class AnalysisResultResponse(BaseModel):
    id: UUID
    genome_id: UUID
    pipeline_id: str
    created_at: datetime


class TriggerRequest(BaseModel):
    genome_id: UUID
    next_stage: str


# ---------------------------------------------------------------------------
# Routes
# ---------------------------------------------------------------------------

@router.get(
    "/genomes/",
    summary="List genomes for pipeline processing",
    description="Service accounts with pipeline.read can list genomes by status.",
)
async def list_pipeline_genomes(
    status: str = "pending_analysis",
    service_token: Annotated[TokenData, Depends(
        require_role("pipeline.read", "pipeline-service")
    )] = None,
    db: Session = Depends(get_db),
):
    # Log the M2M access
    audit_log(
        actor=service_token.azp,          # "pipeline-service" or "genomics-analysis-service"
        actor_type="service_account",
        action="list_genomes",
        resource="genome",
        outcome="allowed",
        metadata={"status_filter": status},
    )
    
    # Query — real implementation uses SQLAlchemy models
    # from models.genome import GenomeSequence
    # genomes = db.query(GenomeSequence).filter_by(status=status).all()
    
    # Placeholder for lab exercise:
    return [
        {
            "id": "550e8400-e29b-41d4-a716-446655440000",
            "status": "pending_analysis",
            "sensitivity_level": "high",
            "upload_date": "2024-01-15T10:30:00Z",
        }
    ]


@router.get(
    "/genomes/{genome_id}",
    summary="Fetch a genome sequence for analysis",
)
async def get_genome_for_pipeline(
    genome_id: UUID,
    service_token: Annotated[TokenData, Depends(
        require_role("pipeline.read", "pipeline-service")
    )] = None,
    db: Session = Depends(get_db),
):
    audit_log(
        actor=service_token.azp,
        actor_type="service_account",
        action="read_genome",
        resource=f"genome:{genome_id}",
        outcome="allowed",
    )
    
    # In real code: fetch from DB, check access
    return {
        "id": str(genome_id),
        "sequence_data": "ATCGATCG...",  # would be decrypted from vault
        "metadata": {"chromosome": "all", "build": "GRCh38"},
    }


@router.post(
    "/results/",
    status_code=status.HTTP_201_CREATED,
    summary="Write analysis results",
)
async def create_analysis_result(
    result: AnalysisResultCreate,
    service_token: Annotated[TokenData, Depends(
        require_role("pipeline.write", "pipeline-service")
    )] = None,
    db: Session = Depends(get_db),
):
    audit_log(
        actor=service_token.azp,
        actor_type="service_account",
        action="write_analysis_result",
        resource=f"genome:{result.genome_id}",
        outcome="allowed",
        metadata={
            "pipeline_id": result.pipeline_id,
            "result_keys": list(result.result_data.keys()),
        },
    )
    
    # In real code: db.add(AnalysisResult(...)); db.commit()
    return {
        "id": "new-result-uuid",
        "genome_id": str(result.genome_id),
        "pipeline_id": result.pipeline_id,
        "created_at": datetime.now(timezone.utc).isoformat(),
    }


@router.post(
    "/trigger/",
    summary="Trigger downstream pipeline stage",
)
async def trigger_downstream(
    trigger: TriggerRequest,
    service_token: Annotated[TokenData, Depends(
        require_role("pipeline.trigger", "pipeline-service")
    )] = None,
):
    audit_log(
        actor=service_token.azp,
        actor_type="service_account",
        action="trigger_pipeline",
        resource=f"genome:{trigger.genome_id}",
        outcome="allowed",
        metadata={"next_stage": trigger.next_stage},
    )
    
    # In real code: publish to message queue (RabbitMQ/Kafka)
    logger.info(
        f"Pipeline trigger: genome={trigger.genome_id} "
        f"next_stage={trigger.next_stage} "
        f"triggered_by={service_token.azp}"
    )
    
    return {
        "status": "triggered",
        "genome_id": str(trigger.genome_id),
        "next_stage": trigger.next_stage,
        "triggered_by": service_token.azp,
    }
```

### 3.4 middleware/logging.py — Audit Log

```python
"""
middleware/logging.py

Structured audit log for all authenticated actions.
Every M2M and user action is logged with: who, what, when, decision.
"""
import json
import logging
from datetime import datetime, timezone
from typing import Optional

audit_logger = logging.getLogger("biovault.audit")


def audit_log(
    actor: str,
    actor_type: str,           # "user" | "service_account"
    action: str,
    resource: str,
    outcome: str,              # "allowed" | "denied"
    metadata: Optional[dict] = None,
):
    """
    Write a structured audit log entry.
    
    In production: write to a tamper-evident append-only log store
    (e.g., AWS CloudTrail, a dedicated audit DB table, or a SIEM).
    """
    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "actor": actor,
        "actor_type": actor_type,
        "action": action,
        "resource": resource,
        "outcome": outcome,
    }
    if metadata:
        entry["metadata"] = metadata
    
    audit_logger.info(json.dumps(entry))
```

---

## Part 4: Multiple Pipeline Services

Real genomics platforms have many pipeline services. Each should have its own client and minimum necessary permissions.

### 4.1 Create Additional Clients

Repeat the Keycloak setup from Part 1 for each service:

| Client ID                    | Roles Needed                          | Purpose                     |
|------------------------------|---------------------------------------|-----------------------------|
| `genomics-ingestion-service` | `pipeline.write`                      | Upload raw sequences        |
| `genomics-analysis-service`  | `pipeline.read`, `pipeline.write`     | Run variant analysis        |
| `report-generator-service`   | `pipeline.read`                       | Generate patient reports    |
| `quality-control-service`    | `pipeline.read`, `pipeline.write`     | QC checks on sequences      |
| `external-ncbi-fetcher`      | `pipeline.write`                      | Pull reference data from NCBI|

Principle: if a service only reads, give it only `pipeline.read`. If it has `pipeline.trigger`, it should be a deliberate decision.

### 4.2 Identifying Callers via azp

In your audit log and access control logic, the `azp` claim tells you exactly which service is calling:

```python
# In your FastAPI route:
async def get_genome(
    genome_id: UUID,
    service_token: Annotated[TokenData, Depends(get_current_service)],
):
    caller = service_token.azp  # "genomics-analysis-service"
    
    # Fine-grained: only analysis service can read sequence data
    if caller != "genomics-analysis-service" and not service_token.has_role("pipeline.read"):
        raise HTTPException(403, "Insufficient permissions")
    
    audit_log(actor=caller, ...)
```

---

## Part 5: Secret Rotation

Client secrets are credentials. They should be rotated periodically (or on suspected compromise). Keycloak makes this straightforward.

### 5.1 Rotate a Client Secret

**In Keycloak Admin Console:**
1. Clients → `pipeline-service` → Credentials tab
2. Click **Regenerate** (client secret)
3. Copy the new secret
4. Update the secret in your service's environment variables
5. Restart (or hot-reload) the service
6. The old secret is now invalid

**Via REST API:**
```bash
curl -X POST \
  "http://localhost:8080/admin/realms/biovault/clients/$CLIENT_UUID/client-secret" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
# Returns: { "value": "new-secret-here" }
```

### 5.2 Zero-Downtime Rotation

The problem: if you regenerate and immediately rotate, there's a gap where requests with the old token fail (the service might be mid-request).

Strategy 1: Stagger the rotation
```
1. Generate new secret (Keycloak creates it)
2. Deploy service update with NEW secret (old service still running with old secret)
3. Wait for old service instances to drain (30–60 seconds)
4. Old secret is now unused → revocation window has passed
5. Optionally: set old secret expiry in Keycloak if supported
```

Strategy 2: Use short-lived tokens
- Access tokens expire in 5 minutes
- Even if the secret is compromised, the attacker can only use tokens that have already been issued
- After rotating the secret, no new tokens can be fetched with the old secret
- Maximum blast radius: 5 minutes of valid tokens

### 5.3 Alternative: Client JWT Assertion (No Shared Secret)

Instead of a client secret, the service proves its identity by signing a JWT with its own private key. Keycloak validates using the service's public key — no shared secret ever leaves the service.

```python
# Service generates its own JWT and uses it as a client assertion:
import time
from jose import jwt as jose_jwt

SERVICE_PRIVATE_KEY = open("service-private-key.pem").read()
SERVICE_KEY_ID = "pipeline-service-key-1"  # matches registered public key in Keycloak

def make_client_assertion(client_id: str, token_url: str) -> str:
    now = int(time.time())
    claims = {
        "iss": client_id,
        "sub": client_id,
        "aud": token_url,
        "iat": now,
        "exp": now + 60,  # assertion valid for 60 seconds
        "jti": str(uuid.uuid4()),  # unique per assertion
    }
    return jose_jwt.encode(
        claims,
        SERVICE_PRIVATE_KEY,
        algorithm="RS256",
        headers={"kid": SERVICE_KEY_ID},
    )

# Token request with JWT assertion:
response = await http.post(
    token_url,
    data={
        "grant_type": "client_credentials",
        "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
        "client_assertion": make_client_assertion(client_id, token_url),
    }
)
```

In Keycloak: Clients → `pipeline-service` → Credentials → Client Authenticator → **Signed JWT**. Upload the service's public key.

This is stronger than secrets: the private key never leaves the service, and there's nothing to rotate in Keycloak.

---

## Part 6: Docker Compose

```yaml
# docker-compose.yml
version: "3.9"

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5

  keycloak:
    image: quay.io/keycloak/keycloak:24.0
    command: start-dev --import-realm
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak_password
    volumes:
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8080/health/ready || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 60s

  biovault-api:
    build: ./biovault-api
    environment:
      KEYCLOAK_URL: http://keycloak:8080
      KEYCLOAK_REALM: biovault
      KEYCLOAK_CLIENT_ID: biovault-api
      DATABASE_URL: postgresql://biovault:biovault_password@postgres-biovault:5432/biovault
    ports:
      - "8000:8000"
    depends_on:
      keycloak:
        condition: service_healthy

  genomics-ingestion-service:
    build: ./pipeline-client
    command: python pipeline_runner.py
    environment:
      KEYCLOAK_URL: http://keycloak:8080
      KEYCLOAK_REALM: biovault
      PIPELINE_CLIENT_ID: genomics-ingestion-service
      PIPELINE_CLIENT_SECRET: ${INGESTION_CLIENT_SECRET}
      BIOVAULT_API_URL: http://biovault-api:8000
    depends_on:
      keycloak:
        condition: service_healthy
      biovault-api:
        condition: service_started

  genomics-analysis-service:
    build: ./pipeline-client
    command: python pipeline_runner.py
    environment:
      KEYCLOAK_URL: http://keycloak:8080
      KEYCLOAK_REALM: biovault
      PIPELINE_CLIENT_ID: genomics-analysis-service
      PIPELINE_CLIENT_SECRET: ${ANALYSIS_CLIENT_SECRET}
      BIOVAULT_API_URL: http://biovault-api:8000
    depends_on:
      keycloak:
        condition: service_healthy
      biovault-api:
        condition: service_started

  report-generator-service:
    build: ./pipeline-client
    command: python pipeline_runner.py
    environment:
      KEYCLOAK_URL: http://keycloak:8080
      KEYCLOAK_REALM: biovault
      PIPELINE_CLIENT_ID: report-generator-service
      PIPELINE_CLIENT_SECRET: ${REPORT_CLIENT_SECRET}
      BIOVAULT_API_URL: http://biovault-api:8000
    depends_on:
      keycloak:
        condition: service_healthy
      biovault-api:
        condition: service_started

volumes:
  postgres_data:
```

### .env file

```bash
INGESTION_CLIENT_SECRET=change-me-ingestion-secret
ANALYSIS_CLIENT_SECRET=change-me-analysis-secret
REPORT_CLIENT_SECRET=change-me-report-secret
```

---

## Exercises

1. **Token inspection:** Use the manual curl command to fetch a token for `pipeline-service`. Decode it at jwt.io. Identify the `azp`, `sub`, and roles fields.

2. **Role enforcement:** Start the pipeline runner. Temporarily remove `pipeline.write` from the service account roles in Keycloak. Run the analysis pipeline again. What error do you see? What HTTP status does the API return?

3. **New service:** Create a new client `quality-control-service` with only `pipeline.read`. Write a Python script that tries to call `POST /pipelines/results/` (which needs `pipeline.write`). Confirm it gets a 403.

4. **Audit log review:** After running the pipeline, check the FastAPI logs. Every pipeline action should appear as a structured JSON audit log entry with `actor_type: service_account`.

5. **Secret rotation:** Regenerate the client secret for `genomics-analysis-service` in Keycloak. Update the `.env` file and restart that service container. Confirm the service re-authenticates with the new secret.

6. **Token expiry:** Set the access token lifespan for `pipeline-service` to 30 seconds in Keycloak (Clients → Advanced → Access Token Lifespan). Run the pipeline. After 30 seconds, make another call. Confirm the `KeycloakServiceClient` detects the expiry and re-fetches transparently.

---

## Key Takeaways

- Client Credentials grant issues tokens directly — no user, no browser, no redirect
- Service accounts in Keycloak are auto-created users that represent a client
- `azp` in the token tells the API which service is calling — use it for audit logs
- Client-scoped roles (not realm roles) are the right mechanism for pipeline permissions
- Never share client secrets between services — each gets its own client
- Token caching is essential — fetching a new token per request would overwhelm Keycloak
- For high-security M2M: use signed JWT client assertions instead of shared secrets

---

## References

- RFC 6749 §4.4: Client Credentials Grant
- Keycloak docs: Service Accounts — https://www.keycloak.org/docs/latest/server_admin/#_service_accounts
- httpx AsyncAuth: https://www.python-httpx.org/advanced/#customizing-authentication
- NIST SP 800-63B: Digital Identity Guidelines
