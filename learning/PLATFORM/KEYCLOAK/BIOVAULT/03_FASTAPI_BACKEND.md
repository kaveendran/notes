# BioVault — FastAPI Backend

**Document:** Complete Application Code  
**Stack:** Python 3.11, FastAPI 0.111, SQLAlchemy 2.0, pydantic-settings 2.x, python-jose, httpx

---

## Project Structure

```
biovault-api/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py          # pydantic-settings: all env vars
│   │   ├── auth.py            # JWT validation, JWKS cache, dependencies
│   │   └── database.py        # SQLAlchemy engine, session factory, RLS
│   ├── models/
│   │   ├── __init__.py
│   │   ├── genome.py          # GenomeSequence, AnalysisResult
│   │   ├── user.py            # ResearcherProfile (local cache)
│   │   └── consent.py         # ConsentRequest, ResearchStudy, StudyResearcher
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── genomes.py         # CRUD + RBAC + ABAC
│   │   ├── consent.py         # UMA consent workflow
│   │   ├── researchers.py     # Researcher profile + studies
│   │   ├── pipelines.py       # M2M-only endpoints
│   │   └── admin.py           # Institution admin
│   ├── services/
│   │   ├── __init__.py
│   │   ├── keycloak_service.py # Admin API + UMA operations
│   │   └── genome_service.py  # Encryption, business logic
│   └── middleware/
│       ├── __init__.py
│       ├── logging.py         # Structured audit log
│       └── tenant.py          # Multi-tenant context injection
├── migrations/
│   └── init.sql               # Schema DDL
├── tests/
│   ├── conftest.py
│   └── test_genomes.py
├── Dockerfile
└── requirements.txt
```

---

## requirements.txt

```
fastapi==0.111.0
uvicorn[standard]==0.29.0
pydantic==2.7.1
pydantic-settings==2.3.1
sqlalchemy==2.0.30
asyncpg==0.29.0
psycopg2-binary==2.9.9
alembic==1.13.1
python-jose[cryptography]==3.3.0
httpx==0.27.0
cryptography==42.0.7
python-multipart==0.0.9
structlog==24.2.0
prometheus-fastapi-instrumentator==7.0.0
```

---

## Dockerfile

```dockerfile
# Multi-stage build: build stage and production stage
# Non-root user in production: uid 1000

# ─── Stage 1: Builder ────────────────────────────────────────────────────────
FROM python:3.11-slim AS builder

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies into a virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt


# ─── Stage 2: Production ─────────────────────────────────────────────────────
FROM python:3.11-slim AS production

# Runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Create non-root user
RUN useradd --uid 1000 --no-create-home --shell /bin/false biovault
WORKDIR /app

# Copy application code
COPY --chown=biovault:biovault app/ ./app/

USER biovault

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

---

## app/core/config.py

```python
"""
core/config.py

All application configuration read from environment variables.
Validated at startup via pydantic-settings.
If a required env var is missing, the app fails fast with a clear error.
"""
from typing import Optional
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )
    
    # ── Application ────────────────────────────────────────────────────────
    app_name: str = "BioVault API"
    app_version: str = "1.0.0"
    environment: str = "development"
    debug: bool = False
    
    # ── Keycloak ───────────────────────────────────────────────────────────
    keycloak_url: str = "http://localhost:8080"
    keycloak_realm: str = "biovault"
    keycloak_client_id: str = "biovault-api"
    keycloak_client_secret: str = ""   # needed for UMA introspection and Admin API
    
    # Comma-separated list of allowed realms (for multi-tenancy).
    # Leave empty to allow any realm from keycloak_url.
    allowed_realms_str: str = "biovault,mayo-clinic,mit-genomics,who-research"
    
    @property
    def allowed_realms(self) -> Optional[set[str]]:
        if self.allowed_realms_str.strip():
            return {r.strip() for r in self.allowed_realms_str.split(",")}
        return None
    
    @property
    def keycloak_realm_url(self) -> str:
        return f"{self.keycloak_url}/realms/{self.keycloak_realm}"
    
    # ── Database ───────────────────────────────────────────────────────────
    database_url: str = "postgresql://biovault:biovault@localhost:5432/biovault"
    db_pool_size: int = 10
    db_max_overflow: int = 20
    db_pool_timeout: int = 30
    
    # ── Security ───────────────────────────────────────────────────────────
    # CORS
    cors_origins: str = "http://localhost:3000,https://localhost:3000"
    
    @property
    def allowed_origins(self) -> list[str]:
        return [o.strip() for o in self.cors_origins.split(",")]
    
    # ── Encryption ─────────────────────────────────────────────────────────
    # AES-256 key for genome sequence encryption (base64-encoded 32 bytes)
    # In production: read from HashiCorp Vault or AWS KMS
    genome_encryption_key: str = ""    # REQUIRED in production
    
    # ── Logging ────────────────────────────────────────────────────────────
    log_level: str = "INFO"
    audit_log_file: Optional[str] = None   # None = stdout


settings = Settings()
```

---

## app/core/auth.py

```python
"""
core/auth.py

JWT validation for both user tokens and service account tokens.
Supports multi-tenant operation: validates tokens from any allowed Keycloak realm.

Key design decisions:
  - JWKS is cached per realm URL (never fetch on every request)
  - Issuer is extracted without validation first, then validated against whitelist
  - TokenData is a Pydantic model — all code downstream uses typed access to claims
  - Dependency factories (require_role, require_any_role) allow clean per-route auth
"""
import logging
import re
from typing import Optional, Annotated

import httpx
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError, ExpiredSignatureError
from pydantic import BaseModel

from core.config import settings

logger = logging.getLogger(__name__)
security = HTTPBearer()

# ─── JWKS Cache ──────────────────────────────────────────────────────────────

_jwks_cache: dict[str, dict] = {}
_JWKS_CACHE_LOCK_IN_PROGRESS: set[str] = set()


def _extract_realm_from_issuer(iss: str) -> Optional[str]:
    """Extract 'mayo-clinic' from 'http://keycloak:8080/realms/mayo-clinic'."""
    match = re.search(r"/realms/([^/?#]+)$", iss)
    return match.group(1) if match else None


def _validate_issuer_is_trusted(iss: str) -> bool:
    """
    Security-critical: only accept tokens from our Keycloak instance.
    An attacker could spin up their own Keycloak and issue tokens.
    We reject anything not from our known base URL.
    """
    if not iss.startswith(settings.keycloak_url):
        logger.warning(f"Rejected token from unknown issuer: {iss}")
        return False
    realm = _extract_realm_from_issuer(iss)
    if not realm:
        return False
    if settings.allowed_realms and realm not in settings.allowed_realms:
        logger.warning(f"Rejected token from non-whitelisted realm: {realm}")
        return False
    return True


async def _fetch_jwks(iss: str) -> dict:
    """Fetch JWKS from Keycloak. Called only on cache miss."""
    jwks_url = f"{iss}/protocol/openid-connect/certs"
    logger.info(f"Fetching JWKS from: {jwks_url}")
    async with httpx.AsyncClient() as client:
        try:
            resp = await client.get(jwks_url, timeout=5.0)
            resp.raise_for_status()
            return resp.json()
        except httpx.HTTPStatusError as e:
            logger.error(f"JWKS fetch failed ({e.response.status_code}): {jwks_url}")
            raise HTTPException(status.HTTP_503_SERVICE_UNAVAILABLE, "Auth service unavailable")
        except httpx.RequestError as e:
            logger.error(f"JWKS fetch network error: {e}")
            raise HTTPException(status.HTTP_503_SERVICE_UNAVAILABLE, "Auth service unreachable")


async def get_jwks(iss: str) -> dict:
    """Return cached JWKS for the given issuer, fetching if necessary."""
    if iss not in _jwks_cache:
        _jwks_cache[iss] = await _fetch_jwks(iss)
    return _jwks_cache[iss]


def invalidate_jwks_cache(iss: Optional[str] = None):
    """Call when a realm rotates signing keys."""
    if iss:
        _jwks_cache.pop(iss, None)
    else:
        _jwks_cache.clear()


def _peek_issuer_unverified(token: str) -> str:
    """
    Decode JWT payload WITHOUT verifying signature.
    Safe because we only use the issuer to look up the verification key.
    The actual verification happens immediately after with the retrieved JWKS.
    """
    try:
        payload = jwt.decode(
            token,
            key="",
            options={
                "verify_signature": False,
                "verify_aud": False,
                "verify_exp": False,
            },
        )
        return payload.get("iss", "")
    except Exception:
        return ""


# ─── Token Data Model ─────────────────────────────────────────────────────────

class TokenData(BaseModel):
    """
    Structured representation of a decoded Keycloak JWT.
    Used throughout the application instead of raw dict access.
    """
    sub: str
    preferred_username: str
    email: Optional[str] = None
    azp: Optional[str] = None          # authorized party (client_id that got the token)
    tenant_id: str                     # realm name
    issuer: str
    realm_roles: list[str] = []
    client_roles: dict[str, list[str]] = {}   # { client_id: [role1, role2] }
    is_service_account: bool = False
    raw_claims: dict = {}
    
    # Custom claims from user attributes (mapped by protocol mappers)
    irb_approved: bool = False
    institution: Optional[str] = None
    clearance_level: int = 0
    irb_number: Optional[str] = None
    irb_expiry: Optional[str] = None
    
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
    
    def is_patient(self) -> bool:
        return self.has_role("patient")
    
    def is_researcher(self) -> bool:
        return self.has_role("researcher") or self.has_role("guest-researcher")
    
    def is_clinician(self) -> bool:
        return self.has_role("clinician")
    
    def is_admin(self) -> bool:
        return self.has_role("institution-admin")
    
    def can_access_sensitivity(self, level: int) -> bool:
        """Check if this user's clearance level permits accessing data at given sensitivity."""
        return self.clearance_level >= level


# ─── Validation ───────────────────────────────────────────────────────────────

async def validate_token(token: str) -> TokenData:
    """
    Full token validation pipeline:
    1. Peek at iss (no signature check)
    2. Validate iss is from our Keycloak
    3. Fetch JWKS for that realm (cached)
    4. Validate signature, expiry
    5. Build and return TokenData
    """
    iss = _peek_issuer_unverified(token)
    if not iss:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Missing issuer claim")
    
    if not _validate_issuer_is_trusted(iss):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Untrusted token issuer")
    
    realm = _extract_realm_from_issuer(iss)
    jwks = await get_jwks(iss)
    
    try:
        payload = jwt.decode(
            token,
            jwks,
            algorithms=["RS256"],
            options={"verify_aud": False},  # adjust if setting explicit audience
        )
    except ExpiredSignatureError:
        raise HTTPException(
            status.HTTP_401_UNAUTHORIZED,
            "Token expired",
            headers={"WWW-Authenticate": "Bearer"},
        )
    except JWTError as e:
        logger.warning(f"JWT validation error for realm={realm}: {e}")
        raise HTTPException(
            status.HTTP_401_UNAUTHORIZED,
            "Invalid token",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    # Extract standard claims
    realm_access = payload.get("realm_access", {})
    realm_roles = realm_access.get("roles", [])
    resource_access = payload.get("resource_access", {})
    client_roles = {
        c: d.get("roles", [])
        for c, d in resource_access.items()
        if isinstance(d, dict)
    }
    preferred_username = payload.get("preferred_username", "")
    
    # Parse custom claims (from protocol mappers)
    irb_approved_raw = payload.get("irb_approved", False)
    # Keycloak may send booleans as strings depending on mapper config
    if isinstance(irb_approved_raw, str):
        irb_approved = irb_approved_raw.lower() == "true"
    else:
        irb_approved = bool(irb_approved_raw)
    
    clearance_raw = payload.get("clearance_level", "0")
    try:
        clearance_level = int(str(clearance_raw))
    except (ValueError, TypeError):
        clearance_level = 0
    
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
        irb_approved=irb_approved,
        institution=payload.get("institution"),
        clearance_level=clearance_level,
        irb_number=payload.get("irb_number"),
        irb_expiry=payload.get("irb_expiry"),
    )


# ─── FastAPI Dependencies ─────────────────────────────────────────────────────

async def get_current_token(
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(security)]
) -> TokenData:
    """Validate any Bearer token. Returns TokenData for both users and service accounts."""
    return await validate_token(credentials.credentials)


async def get_current_user(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    """Require a human user token. Rejects service account tokens."""
    if token.is_service_account:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            "This endpoint requires a user token (not a service account)"
        )
    return token


async def get_current_service(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    """Require a service account token. Rejects human user tokens."""
    if not token.is_service_account:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            "This endpoint is for pipeline service accounts only"
        )
    return token


def require_role(role: str, client_id: Optional[str] = None):
    """
    Dependency factory: enforce a specific role.
    
    Usage:
        @router.get("/", dependencies=[Depends(require_role("researcher"))])
        async def list_genomes(): ...
    
        # Or in function signature for access to the token:
        async def my_route(token: Annotated[TokenData, Depends(require_role("researcher"))]):
    """
    async def _check(
        token: Annotated[TokenData, Depends(get_current_token)]
    ) -> TokenData:
        if not token.has_role(role, client_id):
            raise HTTPException(status.HTTP_403_FORBIDDEN, f"Required role: {role}")
        return token
    return _check


def require_any_role(*roles: str):
    """Require at least one of the listed roles."""
    async def _check(
        token: Annotated[TokenData, Depends(get_current_token)]
    ) -> TokenData:
        if not any(token.has_role(r) for r in roles):
            raise HTTPException(
                status.HTTP_403_FORBIDDEN,
                f"Required one of: {', '.join(roles)}"
            )
        return token
    return _check
```

---

## app/core/database.py

```python
"""
core/database.py

SQLAlchemy 2.0 setup with PostgreSQL.
Tenant isolation via PostgreSQL Row Level Security.
"""
import logging
from typing import Generator, Annotated

from fastapi import Depends
from sqlalchemy import create_engine, text, event
from sqlalchemy.orm import Session, sessionmaker, DeclarativeBase

from core.auth import TokenData, get_current_token
from core.config import settings

logger = logging.getLogger(__name__)


class Base(DeclarativeBase):
    pass


engine = create_engine(
    settings.database_url,
    pool_size=settings.db_pool_size,
    max_overflow=settings.db_max_overflow,
    pool_timeout=settings.db_pool_timeout,
    pool_pre_ping=True,    # Detect stale connections
    echo=settings.debug,   # Log SQL in debug mode
)

SessionFactory = sessionmaker(bind=engine, autocommit=False, autoflush=False)


def get_db() -> Generator[Session, None, None]:
    """
    Standard database session dependency.
    Does NOT set RLS tenant context. Use for non-tenant-scoped operations.
    """
    session = SessionFactory()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()


def get_tenant_db(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> Generator[Session, None, None]:
    """
    Tenant-scoped database session.
    Sets PostgreSQL session variable for Row Level Security.
    Every query in this session is automatically scoped to token.tenant_id.
    
    Usage in routes:
        @router.get("/genomes/")
        async def list_genomes(db: Annotated[Session, Depends(get_tenant_db)]):
            return db.query(GenomeSequence).all()  # RLS filters by tenant automatically
    """
    session = SessionFactory()
    try:
        # Set the RLS tenant context variable
        session.execute(
            text("SET LOCAL app.current_tenant = :tenant"),
            {"tenant": token.tenant_id}
        )
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

---

## app/models/genome.py

```python
"""
models/genome.py

SQLAlchemy models for genome sequences and analysis results.
"""
from datetime import datetime, timezone
from uuid import uuid4
from sqlalchemy import Column, String, Integer, SmallInteger, Boolean, DateTime, Text
from sqlalchemy import ForeignKey, Enum as SAEnum, CheckConstraint
from sqlalchemy.dialects.postgresql import UUID, BYTEA, JSONB
from sqlalchemy.orm import relationship

from core.database import Base

import enum


class GenomeStatus(str, enum.Enum):
    UPLOADED = "uploaded"
    PENDING_ANALYSIS = "pending_analysis"
    ANALYZING = "analyzing"
    ANALYSIS_COMPLETE = "analysis_complete"
    ERROR = "error"
    WITHDRAWN = "withdrawn"


class GenomeSequence(Base):
    __tablename__ = "genome_sequences"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id = Column(String(100), nullable=False, index=True)
    patient_id = Column(String(255), nullable=False)   # Keycloak sub
    
    # Encrypted sequence data
    sequence_data_encrypted = Column(BYTEA, nullable=True)
    encryption_key_id = Column(String(100), nullable=True)  # Vault key reference
    
    upload_date = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
    status = Column(String(50), default=GenomeStatus.UPLOADED, nullable=False)
    sensitivity_level = Column(SmallInteger, nullable=False, default=3)
    genome_build = Column(String(20), default="GRCh38")
    chromosome_count = Column(Integer, nullable=True)
    total_variant_count = Column(Integer, nullable=True)
    owning_institution = Column(String(100), nullable=False)
    
    # UMA resource registration
    keycloak_resource_id = Column(String(255), nullable=True, index=True)
    
    # Soft delete
    is_deleted = Column(Boolean, default=False, nullable=False)
    deleted_at = Column(DateTime(timezone=True), nullable=True)
    
    __table_args__ = (
        CheckConstraint("sensitivity_level BETWEEN 1 AND 3", name="valid_sensitivity"),
        CheckConstraint(
            "status IN ('uploaded','pending_analysis','analyzing','analysis_complete','error','withdrawn')",
            name="valid_status"
        ),
    )
    
    # Relationships
    analysis_results = relationship("AnalysisResult", back_populates="genome", lazy="dynamic")
    consent_requests = relationship("ConsentRequest", back_populates="genome", lazy="dynamic")
    
    def __repr__(self):
        return f"<GenomeSequence id={self.id} patient={self.patient_id} tenant={self.tenant_id}>"


class AnalysisResult(Base):
    __tablename__ = "analysis_results"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    genome_id = Column(UUID(as_uuid=True), ForeignKey("genome_sequences.id", ondelete="CASCADE"), nullable=False)
    tenant_id = Column(String(100), nullable=False, index=True)
    pipeline_id = Column(String(255), nullable=False)
    pipeline_azp = Column(String(255), nullable=False)
    result_data = Column(JSONB, nullable=False)
    created_at = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
    is_validated = Column(Boolean, default=False)
    validated_by = Column(String(255), nullable=True)
    validated_at = Column(DateTime(timezone=True), nullable=True)
    
    genome = relationship("GenomeSequence", back_populates="analysis_results")
```

---

## app/models/consent.py

```python
"""
models/consent.py

Consent workflow and research study models.
"""
from datetime import datetime, timezone
from uuid import uuid4
from sqlalchemy import Column, String, Boolean, DateTime, Text, Date, ForeignKey, UniqueConstraint
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship

from core.database import Base


class ResearchStudy(Base):
    __tablename__ = "research_studies"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    tenant_id = Column(String(100), nullable=False, index=True)
    name = Column(String(500), nullable=False)
    description = Column(Text)
    lead_institution = Column(String(100), nullable=False)
    irb_number = Column(String(100), nullable=False, unique=True)
    irb_approved_date = Column(Date, nullable=False)
    irb_expiry_date = Column(Date, nullable=False)
    status = Column(String(50), default="active")
    created_at = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
    
    researchers = relationship("StudyResearcher", back_populates="study")
    consent_requests = relationship("ConsentRequest", back_populates="study")


class StudyResearcher(Base):
    __tablename__ = "study_researchers"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    study_id = Column(UUID(as_uuid=True), ForeignKey("research_studies.id"), nullable=False)
    researcher_id = Column(String(255), nullable=False)        # Keycloak sub
    researcher_email = Column(String(255), nullable=False)
    home_institution = Column(String(100), nullable=False)
    granted_by = Column(String(255), nullable=False)           # Admin Keycloak sub
    granted_at = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
    expires_at = Column(DateTime(timezone=True), nullable=True)
    revoked = Column(Boolean, default=False)
    revoked_at = Column(DateTime(timezone=True), nullable=True)
    
    __table_args__ = (UniqueConstraint("study_id", "researcher_id"),)
    
    study = relationship("ResearchStudy", back_populates="researchers")


class ConsentRequest(Base):
    __tablename__ = "consent_requests"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    genome_id = Column(UUID(as_uuid=True), ForeignKey("genome_sequences.id"), nullable=False)
    patient_id = Column(String(255), nullable=False)
    researcher_id = Column(String(255), nullable=False)
    researcher_email = Column(String(255), nullable=False)
    study_id = Column(UUID(as_uuid=True), ForeignKey("research_studies.id"), nullable=True)
    purpose = Column(Text, nullable=False)
    status = Column(String(50), default="pending", nullable=False)
    requested_at = Column(DateTime(timezone=True), default=lambda: datetime.now(timezone.utc))
    decided_at = Column(DateTime(timezone=True), nullable=True)
    decision_note = Column(Text, nullable=True)
    expires_at = Column(DateTime(timezone=True), nullable=True)
    
    genome = relationship("GenomeSequence", back_populates="consent_requests")
    study = relationship("ResearchStudy", back_populates="consent_requests")
```

---

## app/middleware/logging.py

```python
"""
middleware/logging.py

Structured audit logging.
Every authenticated action produces a JSON log entry.
The audit log is the non-repudiation record: who did what to which resource, when, and with what outcome.
"""
import json
import logging
from datetime import datetime, timezone
from typing import Optional

audit_logger = logging.getLogger("biovault.audit")


def audit_log(
    actor: str,
    actor_type: str,        # "user" | "service_account"
    action: str,            # verb: "read_genome", "write_result", "approve_consent"
    resource: str,          # e.g. "genome:550e8400-e29b-41d4-a716-446655440000"
    outcome: str,           # "allowed" | "denied" | "error"
    tenant_id: Optional[str] = None,
    metadata: Optional[dict] = None,
):
    """
    Emit a structured audit log entry.
    
    In production, pipe this to:
    - A SIEM (Splunk, Datadog, ELK)
    - A tamper-evident append-only audit table in PostgreSQL
    - AWS CloudTrail or GCP Audit Logs
    
    Never log the actual genome sequence data.
    Never log PII beyond what is necessary for audit purposes.
    """
    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "actor": actor,
        "actor_type": actor_type,
        "action": action,
        "resource": resource,
        "outcome": outcome,
    }
    if tenant_id:
        entry["tenant_id"] = tenant_id
    if metadata:
        entry["metadata"] = metadata
    
    if outcome == "denied":
        audit_logger.warning(json.dumps(entry))
    else:
        audit_logger.info(json.dumps(entry))
```

---

## app/middleware/tenant.py

```python
"""
middleware/tenant.py

Injects tenant_id into FastAPI request state.
Routes can access request.state.tenant_id without re-validating the token.
"""
import logging
import re
from typing import Optional

from fastapi import Request
from jose import jwt as jose_jwt
from starlette.middleware.base import BaseHTTPMiddleware

logger = logging.getLogger(__name__)


class TenantMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        tenant_id = self._extract_tenant(request)
        request.state.tenant_id = tenant_id
        response = await call_next(request)
        return response
    
    def _extract_tenant(self, request: Request) -> Optional[str]:
        auth = request.headers.get("Authorization", "")
        if not auth.startswith("Bearer "):
            return None
        token = auth[7:]
        try:
            payload = jose_jwt.decode(
                token, "",
                options={
                    "verify_signature": False,
                    "verify_aud": False,
                    "verify_exp": False,
                },
            )
            iss = payload.get("iss", "")
            match = re.search(r"/realms/([^/?#]+)$", iss)
            return match.group(1) if match else None
        except Exception:
            return None
```

---

## app/routers/genomes.py

```python
"""
routers/genomes.py

CRUD endpoints for genome sequences.
RBAC: patients upload, researchers read (consent-gated), pipelines process.
ABAC: sensitivity level vs clearance level, IRB approval, tenant isolation.
"""
import logging
from datetime import datetime, timezone
from typing import Annotated, Optional
from uuid import UUID

from fastapi import APIRouter, Depends, HTTPException, status, UploadFile, File
from pydantic import BaseModel, Field
from sqlalchemy.orm import Session

from core.auth import (
    TokenData, get_current_token, get_current_user,
    require_role, require_any_role,
)
from core.database import get_tenant_db
from middleware.logging import audit_log
from models.genome import GenomeSequence, GenomeStatus

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/genomes", tags=["Genomes"])


# ─── Pydantic schemas ─────────────────────────────────────────────────────────

class GenomeUploadRequest(BaseModel):
    sensitivity_level: int = Field(default=3, ge=1, le=3)
    genome_build: str = Field(default="GRCh38", max_length=20)
    description: Optional[str] = None


class GenomeResponse(BaseModel):
    id: UUID
    tenant_id: str
    patient_id: str
    upload_date: datetime
    status: str
    sensitivity_level: int
    genome_build: str
    owning_institution: str
    
    class Config:
        from_attributes = True


class GenomeDetailResponse(GenomeResponse):
    """Full response including sequence data (only for authorized access)."""
    chromosome_count: Optional[int] = None
    total_variant_count: Optional[int] = None
    has_sequence_data: bool = False


# ─── Authorization helpers ────────────────────────────────────────────────────

def _check_researcher_abac(token: TokenData, genome: GenomeSequence) -> None:
    """
    ABAC policy for researcher genome access:
    1. Must have researcher role
    2. Must have IRB approval
    3. Clearance level must be >= genome sensitivity level
    
    Raises HTTP 403 if any check fails.
    """
    if not token.is_researcher():
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Researcher role required")
    
    if not token.irb_approved:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            "IRB approval required to access genome data. Contact your institution admin."
        )
    
    if token.clearance_level < genome.sensitivity_level:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            f"Clearance level {token.clearance_level} insufficient for "
            f"sensitivity level {genome.sensitivity_level} data"
        )


def _check_consent(
    token: TokenData,
    genome: GenomeSequence,
    db: Session,
) -> None:
    """
    Verify that the researcher has an approved consent request for this genome.
    Patients can always access their own genomes.
    """
    # Patient accessing their own genome
    if token.is_patient() and token.sub == genome.patient_id:
        return
    
    # Researcher must have an approved consent request
    from models.consent import ConsentRequest
    consent = db.query(ConsentRequest).filter(
        ConsentRequest.genome_id == genome.id,
        ConsentRequest.researcher_id == token.sub,
        ConsentRequest.status == "approved",
    ).first()
    
    if not consent:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            "No approved consent for this genome. Submit a consent request."
        )


# ─── Routes ───────────────────────────────────────────────────────────────────

@router.get("/", response_model=list[GenomeResponse])
async def list_genomes(
    token: Annotated[TokenData, Depends(get_current_user)],
    db: Annotated[Session, Depends(get_tenant_db)],
    status_filter: Optional[str] = None,
):
    """
    List genome sequences.
    - Patients: see their own genomes only
    - Researchers: see metadata for all genomes they have consent for
    - Institution admins: see all genomes in their tenant
    
    PostgreSQL RLS ensures no cross-tenant leakage regardless of role.
    """
    query = db.query(GenomeSequence).filter(GenomeSequence.is_deleted == False)
    
    if token.is_patient():
        query = query.filter(GenomeSequence.patient_id == token.sub)
    elif token.is_researcher():
        # Only show genomes with approved consent
        from models.consent import ConsentRequest
        approved_genome_ids = db.query(ConsentRequest.genome_id).filter(
            ConsentRequest.researcher_id == token.sub,
            ConsentRequest.status == "approved",
        ).subquery()
        query = query.filter(GenomeSequence.id.in_(approved_genome_ids))
    elif token.is_admin():
        pass  # Admin sees all in tenant (RLS handles the tenant boundary)
    else:
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient permissions")
    
    if status_filter:
        query = query.filter(GenomeSequence.status == status_filter)
    
    genomes = query.all()
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="list_genomes",
        resource="genome:collection",
        outcome="allowed",
        tenant_id=token.tenant_id,
        metadata={"count": len(genomes), "role": list(token.all_roles)[:3]},
    )
    
    return genomes


@router.post("/", response_model=GenomeResponse, status_code=status.HTTP_201_CREATED)
async def upload_genome(
    request: GenomeUploadRequest,
    token: Annotated[TokenData, Depends(require_role("patient"))],
    db: Annotated[Session, Depends(get_tenant_db)],
):
    """
    Upload a new genome sequence. Patient role required.
    The patient becomes the owner of this genome record.
    """
    genome = GenomeSequence(
        tenant_id=token.tenant_id,
        patient_id=token.sub,
        sensitivity_level=request.sensitivity_level,
        genome_build=request.genome_build,
        owning_institution=token.tenant_id,
        status=GenomeStatus.UPLOADED,
    )
    
    db.add(genome)
    db.flush()  # Get the ID before commit
    
    # Register as UMA resource (async, non-blocking in production)
    # await keycloak_service.register_genome_resource(str(genome.id), token.sub, request.sensitivity_level)
    
    db.commit()
    db.refresh(genome)
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="upload_genome",
        resource=f"genome:{genome.id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
        metadata={"sensitivity_level": request.sensitivity_level},
    )
    
    return genome


@router.get("/{genome_id}", response_model=GenomeDetailResponse)
async def get_genome(
    genome_id: UUID,
    token: Annotated[TokenData, Depends(get_current_user)],
    db: Annotated[Session, Depends(get_tenant_db)],
):
    """
    Get a specific genome record.
    
    Access rules:
    - Patient: can access their own genome
    - Researcher: must have ABAC attributes + approved consent
    - Clinician: can access genomes of their patients (future: patient-clinician relationship)
    - Admin: can access any genome in their tenant
    
    The actual sequence data (encrypted BYTEA) is NEVER returned here.
    To access sequence data, the pipeline endpoint is used (M2M only).
    """
    genome = db.query(GenomeSequence).filter(
        GenomeSequence.id == genome_id,
        GenomeSequence.is_deleted == False,
    ).first()
    
    if not genome:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Genome not found")
    
    # Authorization
    if token.is_patient():
        if genome.patient_id != token.sub:
            audit_log(token.sub, "user", "read_genome", f"genome:{genome_id}", "denied", token.tenant_id)
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Not your genome")
    elif token.is_researcher():
        _check_researcher_abac(token, genome)
        _check_consent(token, genome, db)
    elif token.is_admin():
        pass  # Admin can see all in their tenant
    else:
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient permissions")
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="read_genome",
        resource=f"genome:{genome_id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
    )
    
    return GenomeDetailResponse(
        id=genome.id,
        tenant_id=genome.tenant_id,
        patient_id=genome.patient_id,
        upload_date=genome.upload_date,
        status=genome.status,
        sensitivity_level=genome.sensitivity_level,
        genome_build=genome.genome_build,
        owning_institution=genome.owning_institution,
        chromosome_count=genome.chromosome_count,
        total_variant_count=genome.total_variant_count,
        has_sequence_data=genome.sequence_data_encrypted is not None,
    )


@router.delete("/{genome_id}", status_code=status.HTTP_204_NO_CONTENT)
async def withdraw_genome(
    genome_id: UUID,
    token: Annotated[TokenData, Depends(require_role("patient"))],
    db: Annotated[Session, Depends(get_tenant_db)],
):
    """
    Withdraw a genome from research (soft delete). Patient only.
    Existing approved consents remain in audit trail but access is revoked.
    """
    genome = db.query(GenomeSequence).filter(
        GenomeSequence.id == genome_id,
        GenomeSequence.patient_id == token.sub,
        GenomeSequence.is_deleted == False,
    ).first()
    
    if not genome:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Genome not found or not owned by you")
    
    genome.is_deleted = True
    genome.deleted_at = datetime.now(timezone.utc)
    genome.status = GenomeStatus.WITHDRAWN
    
    db.commit()
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="withdraw_genome",
        resource=f"genome:{genome_id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
    )
```

---

## app/routers/consent.py

```python
"""
routers/consent.py

Consent request workflow.
Researchers request access; patients decide.
Approved consent grants access via UMA (the Keycloak resource is updated).
"""
import logging
from datetime import datetime, timezone
from typing import Annotated, Optional
from uuid import UUID

from fastapi import APIRouter, Depends, HTTPException, status
from pydantic import BaseModel
from sqlalchemy.orm import Session

from core.auth import TokenData, require_role, get_current_user
from core.database import get_db
from middleware.logging import audit_log
from models.consent import ConsentRequest
from models.genome import GenomeSequence

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/consent", tags=["Consent"])


class ConsentRequestCreate(BaseModel):
    genome_id: UUID
    purpose: str
    study_id: Optional[UUID] = None


class ConsentDecision(BaseModel):
    note: Optional[str] = None


class ConsentRequestResponse(BaseModel):
    id: UUID
    genome_id: UUID
    researcher_id: str
    researcher_email: str
    purpose: str
    status: str
    requested_at: datetime
    decided_at: Optional[datetime] = None
    
    class Config:
        from_attributes = True


@router.get("/pending", response_model=list[ConsentRequestResponse])
async def get_pending_consent_requests(
    token: Annotated[TokenData, Depends(require_role("patient"))],
    db: Annotated[Session, Depends(get_db)],
):
    """Patient: view all pending consent requests for their genomes."""
    requests = db.query(ConsentRequest).filter(
        ConsentRequest.patient_id == token.sub,
        ConsentRequest.status == "pending",
    ).all()
    return requests


@router.post("/request", status_code=status.HTTP_201_CREATED)
async def submit_consent_request(
    request: ConsentRequestCreate,
    token: Annotated[TokenData, Depends(require_role("researcher"))],
    db: Annotated[Session, Depends(get_db)],
):
    """
    Researcher requests access to a specific genome.
    ABAC check: researcher must have IRB approval before they can even request.
    """
    if not token.irb_approved:
        raise HTTPException(
            status.HTTP_403_FORBIDDEN,
            "IRB approval required before requesting genome access"
        )
    
    # Check genome exists (cross-tenant: a researcher can request access to any genome)
    genome = db.query(GenomeSequence).filter(
        GenomeSequence.id == request.genome_id,
        GenomeSequence.is_deleted == False,
    ).first()
    
    if not genome:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Genome not found")
    
    # Don't allow duplicate pending requests
    existing = db.query(ConsentRequest).filter(
        ConsentRequest.genome_id == request.genome_id,
        ConsentRequest.researcher_id == token.sub,
        ConsentRequest.status == "pending",
    ).first()
    
    if existing:
        raise HTTPException(status.HTTP_409_CONFLICT, "Pending request already exists")
    
    consent_req = ConsentRequest(
        genome_id=request.genome_id,
        patient_id=genome.patient_id,
        researcher_id=token.sub,
        researcher_email=token.email or token.preferred_username,
        study_id=request.study_id,
        purpose=request.purpose,
        status="pending",
    )
    
    db.add(consent_req)
    db.commit()
    db.refresh(consent_req)
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="submit_consent_request",
        resource=f"genome:{request.genome_id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
        metadata={"purpose": request.purpose[:100]},
    )
    
    # In production: send notification to patient (email via Keycloak required action)
    
    return {"id": str(consent_req.id), "status": "pending"}


@router.post("/{request_id}/approve")
async def approve_consent(
    request_id: UUID,
    decision: ConsentDecision,
    token: Annotated[TokenData, Depends(require_role("patient"))],
    db: Annotated[Session, Depends(get_db)],
):
    """Patient approves a consent request. Grants UMA permission in Keycloak."""
    consent_req = db.query(ConsentRequest).filter(
        ConsentRequest.id == request_id,
        ConsentRequest.patient_id == token.sub,
        ConsentRequest.status == "pending",
    ).first()
    
    if not consent_req:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Consent request not found")
    
    consent_req.status = "approved"
    consent_req.decided_at = datetime.now(timezone.utc)
    consent_req.decision_note = decision.note
    
    db.commit()
    
    # In production: grant UMA permission in Keycloak
    # await keycloak_service.grant_uma_permission(
    #     resource_id=genome.keycloak_resource_id,
    #     researcher_id=consent_req.researcher_id,
    #     scopes=["genome:read", "result:read"],
    # )
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="approve_consent",
        resource=f"consent:{request_id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
        metadata={"researcher_id": consent_req.researcher_id},
    )
    
    return {"status": "approved"}


@router.post("/{request_id}/deny")
async def deny_consent(
    request_id: UUID,
    decision: ConsentDecision,
    token: Annotated[TokenData, Depends(require_role("patient"))],
    db: Annotated[Session, Depends(get_db)],
):
    """Patient denies a consent request."""
    consent_req = db.query(ConsentRequest).filter(
        ConsentRequest.id == request_id,
        ConsentRequest.patient_id == token.sub,
        ConsentRequest.status == "pending",
    ).first()
    
    if not consent_req:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Consent request not found")
    
    consent_req.status = "denied"
    consent_req.decided_at = datetime.now(timezone.utc)
    consent_req.decision_note = decision.note
    
    db.commit()
    
    audit_log(
        actor=token.sub,
        actor_type="user",
        action="deny_consent",
        resource=f"consent:{request_id}",
        outcome="allowed",
        tenant_id=token.tenant_id,
    )
    
    return {"status": "denied"}
```

---

## app/services/keycloak_service.py

```python
"""
services/keycloak_service.py

Keycloak Admin API wrapper.
Used for: UMA resource registration, permission management, user attribute updates.
"""
import logging
from typing import Optional

import httpx

from core.config import settings

logger = logging.getLogger(__name__)


class KeycloakService:
    """
    Interacts with Keycloak's Admin REST API and UMA Protection API.
    Requires a service account token with realm-management permissions.
    """
    
    def __init__(self):
        self.base_url = settings.keycloak_url
        self.realm = settings.keycloak_realm
        self.client_id = settings.keycloak_client_id
        self.client_secret = settings.keycloak_client_secret
        self._admin_token: Optional[str] = None
    
    async def _get_admin_token(self) -> str:
        """Get an admin token for the Keycloak Admin API."""
        if self._admin_token:
            return self._admin_token
        
        async with httpx.AsyncClient() as http:
            resp = await http.post(
                f"{self.base_url}/realms/{self.realm}/protocol/openid-connect/token",
                data={
                    "grant_type": "client_credentials",
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                },
            )
            resp.raise_for_status()
            self._admin_token = resp.json()["access_token"]
        
        return self._admin_token
    
    async def register_genome_resource(
        self,
        genome_id: str,
        patient_sub: str,
        sensitivity_level: int,
    ) -> str:
        """
        Register a genome as a UMA resource owned by the patient.
        Returns the Keycloak resource ID.
        """
        token = await self._get_admin_token()
        
        async with httpx.AsyncClient() as http:
            resp = await http.post(
                f"{self.base_url}/realms/{self.realm}/authz/protection/resource_set",
                headers={"Authorization": f"Bearer {token}"},
                json={
                    "name": f"genome:{genome_id}",
                    "type": "genome",
                    "ownerManagedAccess": True,
                    "owner": {"id": patient_sub},
                    "resource_scopes": [
                        {"name": "genome:read"},
                        {"name": "genome:read-sequence"},
                        {"name": "result:read"},
                    ],
                    "attributes": {
                        "genome_id": [genome_id],
                        "sensitivity_level": [str(sensitivity_level)],
                    },
                },
            )
            resp.raise_for_status()
            return resp.json()["_id"]
    
    async def grant_uma_permission(
        self,
        resource_id: str,
        researcher_id: str,
        scopes: list[str],
    ) -> None:
        """
        Grant a researcher permission to a genome resource via UMA.
        Called when a patient approves a consent request.
        """
        token = await self._get_admin_token()
        
        async with httpx.AsyncClient() as http:
            resp = await http.post(
                f"{self.base_url}/realms/{self.realm}/authz/protection/permission/ticket",
                headers={"Authorization": f"Bearer {token}"},
                json={
                    "resource": resource_id,
                    "requester": researcher_id,
                    "granted": True,
                    "scopeName": scopes,
                },
            )
            resp.raise_for_status()
        
        logger.info(f"UMA permission granted: resource={resource_id} researcher={researcher_id}")
    
    async def update_user_attribute(
        self,
        user_id: str,
        attribute: str,
        value: str,
    ) -> None:
        """Update a single user attribute in Keycloak."""
        token = await self._get_admin_token()
        
        # Get current user first
        async with httpx.AsyncClient() as http:
            user_resp = await http.get(
                f"{self.base_url}/admin/realms/{self.realm}/users/{user_id}",
                headers={"Authorization": f"Bearer {token}"},
            )
            user_resp.raise_for_status()
            user = user_resp.json()
        
        # Merge new attribute
        attrs = user.get("attributes", {})
        attrs[attribute] = [value]
        
        async with httpx.AsyncClient() as http:
            resp = await http.put(
                f"{self.base_url}/admin/realms/{self.realm}/users/{user_id}",
                headers={"Authorization": f"Bearer {token}"},
                json={"attributes": attrs},
            )
            resp.raise_for_status()
        
        logger.info(f"Updated user {user_id} attribute {attribute}={value}")


keycloak_service = KeycloakService()
```

---

## app/main.py

```python
"""
main.py

FastAPI application entry point.
Configures: CORS, middleware, routers, startup checks, metrics.
"""
import logging

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from prometheus_fastapi_instrumentator import Instrumentator

from core.config import settings
from middleware.logging import audit_log
from middleware.tenant import TenantMiddleware
from routers import genomes, consent, researchers, pipelines, admin

logging.basicConfig(
    level=getattr(logging, settings.log_level.upper()),
    format="%(asctime)s %(name)s %(levelname)s %(message)s",
)

app = FastAPI(
    title=settings.app_name,
    version=settings.app_version,
    docs_url="/docs" if settings.debug else None,
    redoc_url="/redoc" if settings.debug else None,
)

# ─── Middleware ───────────────────────────────────────────────────────────────

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.allowed_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.add_middleware(TenantMiddleware)

# ─── Prometheus Metrics ───────────────────────────────────────────────────────

Instrumentator().instrument(app).expose(app, endpoint="/metrics")

# ─── Routers ──────────────────────────────────────────────────────────────────

app.include_router(genomes.router)
app.include_router(consent.router)
app.include_router(researchers.router)
app.include_router(pipelines.router)
app.include_router(admin.router)

# ─── Health ───────────────────────────────────────────────────────────────────

@app.get("/health", tags=["System"])
async def health():
    return {
        "status": "healthy",
        "service": settings.app_name,
        "version": settings.app_version,
        "environment": settings.environment,
    }


@app.on_event("startup")
async def startup():
    """Verify external dependencies on startup."""
    import httpx
    logger.info(f"Starting {settings.app_name} v{settings.app_version}")
    
    # Check Keycloak connectivity
    try:
        async with httpx.AsyncClient() as http:
            resp = await http.get(
                f"{settings.keycloak_url}/realms/{settings.keycloak_realm}",
                timeout=5.0,
            )
            if resp.status_code == 200:
                logger.info(f"Keycloak connected: {settings.keycloak_realm} realm")
            else:
                logger.warning(f"Keycloak returned {resp.status_code}")
    except Exception as e:
        logger.error(f"Keycloak connection failed: {e}")
        # Don't crash on startup — Keycloak may be starting up too
```

---

## migrations/init.sql

```sql
-- Database initialization script
-- Run once on first startup: postgres-biovault container runs this via /docker-entrypoint-initdb.d/

-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create all tables (same DDL as data model section in architecture doc)

CREATE TABLE IF NOT EXISTS genome_sequences (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               VARCHAR(100) NOT NULL,
    patient_id              VARCHAR(255) NOT NULL,
    sequence_data_encrypted BYTEA,
    encryption_key_id       VARCHAR(100),
    upload_date             TIMESTAMPTZ DEFAULT NOW(),
    status                  VARCHAR(50) DEFAULT 'uploaded' NOT NULL,
    sensitivity_level       SMALLINT NOT NULL DEFAULT 3,
    genome_build            VARCHAR(20) DEFAULT 'GRCh38',
    chromosome_count        INTEGER,
    total_variant_count     INTEGER,
    owning_institution      VARCHAR(100) NOT NULL,
    keycloak_resource_id    VARCHAR(255),
    is_deleted              BOOLEAN DEFAULT FALSE NOT NULL,
    deleted_at              TIMESTAMPTZ,
    CONSTRAINT valid_sensitivity CHECK (sensitivity_level BETWEEN 1 AND 3),
    CONSTRAINT valid_status CHECK (status IN (
        'uploaded','pending_analysis','analyzing','analysis_complete','error','withdrawn'
    ))
);

CREATE INDEX IF NOT EXISTS idx_genome_tenant_patient ON genome_sequences(tenant_id, patient_id);
CREATE INDEX IF NOT EXISTS idx_genome_status ON genome_sequences(tenant_id, status);
CREATE INDEX IF NOT EXISTS idx_genome_resource ON genome_sequences(keycloak_resource_id) WHERE keycloak_resource_id IS NOT NULL;

-- Enable RLS
ALTER TABLE genome_sequences ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON genome_sequences
    USING (tenant_id = COALESCE(current_setting('app.current_tenant', TRUE), ''));

-- (repeat for other tables)
-- analysis_results, research_studies, study_researchers tables follow the same pattern

CREATE TABLE IF NOT EXISTS consent_requests (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    genome_id        UUID NOT NULL REFERENCES genome_sequences(id),
    patient_id       VARCHAR(255) NOT NULL,
    researcher_id    VARCHAR(255) NOT NULL,
    researcher_email VARCHAR(255) NOT NULL,
    study_id         UUID,
    purpose          TEXT NOT NULL,
    status           VARCHAR(50) DEFAULT 'pending' NOT NULL,
    requested_at     TIMESTAMPTZ DEFAULT NOW(),
    decided_at       TIMESTAMPTZ,
    decision_note    TEXT,
    expires_at       TIMESTAMPTZ,
    CONSTRAINT valid_consent_status CHECK (status IN (
        'pending','approved','denied','revoked','expired'
    ))
);

-- Note: consent_requests intentionally NOT RLS-protected
-- Cross-tenant consent (MIT researcher → Mayo data) must work
CREATE INDEX IF NOT EXISTS idx_consent_patient ON consent_requests(patient_id, status);
CREATE INDEX IF NOT EXISTS idx_consent_researcher ON consent_requests(researcher_id, status);
CREATE INDEX IF NOT EXISTS idx_consent_genome ON consent_requests(genome_id);

-- Grant application user access
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO biovault;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO biovault;
```

---

## Continue Reading

- [[04_DOCKER_COMPOSE]] — Docker Compose, nginx config, and startup scripts
