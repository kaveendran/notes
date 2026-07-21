# BioVault — Architecture

**Document:** Capstone Architecture Reference  
**Model:** C4 (Context → Container → Component)

---

## C4 Level 1: System Context

Who interacts with BioVault, and how.

```
╔═══════════════════════════════════════════════════════════════════════════════════╗
║                              BioVault System                                     ║
║                                                                                  ║
║  [biovault-frontend]   [biovault-api]   [keycloak]   [postgres-biovault]         ║
╚═══════════════════════════════════════════════════════════════════════════════════╝
         ▲                      ▲                 ▲                    
         │                      │                 │                    
         │ HTTPS/PKCE            │ Bearer JWT      │ SAML/OIDC         
         │ browser               │ REST API        │ federation        
         │                      │                 │                    
  ┌──────┴──────┐         ┌─────┴──────┐   ┌─────┴─────────────────────┐
  │  Patient    │         │  Pipeline  │   │  External Identity        │
  │  Researcher │         │  Services  │   │  Providers                │
  │  Clinician  │         │  (M2M)     │   │  - MIT Touchstone (SAML)  │
  │  Admin      │         │            │   │  - Hospital AD FS (SAML)  │
  └─────────────┘         └────────────┘   │  - GitHub (OIDC)          │
                                           └───────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │  External Bioinformatics APIs (called by pipeline services)          │
  │  - NCBI Entrez (gene reference data)                                 │
  │  - UniProt (protein database)                                        │
  │  - Ensembl REST API (genome annotation)                              │
  └──────────────────────────────────────────────────────────────────────┘
```

---

## C4 Level 2: Containers

Every Docker service in the system and what it owns.

```
╔═══════════════════════════════════════════════════════════════════════════════════╗
║                              BioVault System                                     ║
║                                                                                  ║
║  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────────────┐  ║
║  │  biovault-      │    │  nginx          │    │  haproxy                    │  ║
║  │  frontend       │    │  Port: 80/443   │    │  Port: 443                  │  ║
║  │  Port: 3000     │    │                 │    │                             │  ║
║  │                 │    │  TLS termination│    │  Load balances Keycloak     │  ║
║  │  React/Next.js  │    │  Reverse proxy  │    │  nodes (active/active)      │  ║
║  │  Patient portal │    │  CORS headers   │    │  Health-check based         │  ║
║  │  Research portal│    │  Static files   │    │  routing                    │  ║
║  └────────┬────────┘    └────────┬────────┘    └────────────┬────────────────┘  ║
║           │                     │                           │                   ║
║           │ HTTPS               │                    ┌──────┴──────────────┐    ║
║           ▼                     ▼                    │  Keycloak Cluster   │    ║
║  ┌─────────────────┐    ┌───────┴─────────┐         │                     │    ║
║  │  biovault-api   │    │  Static assets  │         │  ┌──────────────┐   │    ║
║  │  Port: 8000     │    │  (if not CDN)   │         │  │  keycloak-1  │   │    ║
║  │                 │    └─────────────────┘         │  │  Port: 8443  │   │    ║
║  │  FastAPI        │                                │  └──────────────┘   │    ║
║  │  JWT validation │◄──── Bearer JWT ───────────    │  ┌──────────────┐   │    ║
║  │  RBAC + ABAC    │                                │  │  keycloak-2  │   │    ║
║  │  UMA enforcement│                                │  │  Port: 8443  │   │    ║
║  │  Audit logging  │                                │  └──────────────┘   │    ║
║  └────────┬────────┘                                │  Shared Infinispan  │    ║
║           │                                         │  distributed cache  │    ║
║           │ SQLAlchemy                              └──────────┬──────────┘    ║
║           ▼                                                    │               ║
║  ┌─────────────────┐                                  ┌────────▼────────┐      ║
║  │  postgres-      │                                  │  postgres-      │      ║
║  │  biovault       │                                  │  keycloak       │      ║
║  │  Port: 5432     │                                  │  Port: 5432     │      ║
║  │                 │                                  │                 │      ║
║  │  genome_        │                                  │  Keycloak       │      ║
║  │  sequences      │                                  │  sessions       │      ║
║  │  analysis_      │                                  │  users          │      ║
║  │  results        │                                  │  realms         │      ║
║  │  consent_       │                                  │  clients        │      ║
║  │  requests       │                                  └─────────────────┘      ║
║  │  research_      │                                                            ║
║  │  studies        │    ┌─────────────────────────────────────────────────┐   ║
║  └─────────────────┘    │  Pipeline Services (M2M)                        │   ║
║                          │                                                 │   ║
║  ┌─────────────────┐     │  ┌──────────────────────┐                      │   ║
║  │  prometheus     │     │  │ genomics-ingestion   │  pipeline.write      │   ║
║  │  Port: 9090     │     │  └──────────────────────┘                      │   ║
║  │                 │     │  ┌──────────────────────┐                      │   ║
║  │  Scrapes metrics│     │  │ genomics-analysis    │  pipeline.read/write │   ║
║  │  from Keycloak  │     │  └──────────────────────┘                      │   ║
║  │  and API        │     │  ┌──────────────────────┐                      │   ║
║  └─────────────────┘     │  │ report-generator     │  pipeline.read       │   ║
║  ┌─────────────────┐     │  └──────────────────────┘                      │   ║
║  │  grafana        │     └─────────────────────────────────────────────────┘   ║
║  │  Port: 3001     │                                                            ║
║  └─────────────────┘                                                            ║
╚═══════════════════════════════════════════════════════════════════════════════════╝
```

---

## C4 Level 3: FastAPI Application Components

The internal structure of `biovault-api`.

```
biovault-api
│
├── main.py
│   ├── Creates FastAPI app
│   ├── Registers middleware (Tenant, CORS, Logging)
│   ├── Includes all routers
│   └── Startup: validates Keycloak connectivity
│
├── core/
│   ├── config.py ──────────── Reads env vars via pydantic-settings
│   │                          All settings in one place, validated at startup
│   │
│   ├── auth.py ─────────────┐ JWT validation + dependency injection
│   │   ├── get_jwks()        │ Fetches + caches JWKS per realm
│   │   ├── validate_token()  │ Decodes + validates JWT
│   │   ├── get_current_token │ FastAPI Depends()
│   │   ├── get_current_user  │ Requires human user (not service account)
│   │   ├── get_current_service│ Requires service account
│   │   ├── require_role()    │ Dependency factory for role checks
│   │   └── TokenData         │ Pydantic model of decoded claims
│   │
│   └── database.py ─────────┘ SQLAlchemy setup
│       ├── engine             Connection pool to PostgreSQL
│       ├── Base               Declarative base for models
│       ├── get_db()           Standard session dependency
│       └── get_tenant_session() Tenant-scoped session with RLS
│
├── models/
│   ├── genome.py ──────────── GenomeSequence, AnalysisResult
│   ├── user.py ────────────── ResearcherProfile (Keycloak user metadata cache)
│   └── consent.py ─────────── ConsentRequest, ResearchStudy, StudyResearcher
│
├── routers/
│   ├── genomes.py ─────────── CRUD for genome sequences
│   │   ├── GET  /genomes/     List (tenant-scoped, role-filtered)
│   │   ├── POST /genomes/     Upload (patient only)
│   │   ├── GET  /genomes/{id} Fetch (consent-gated for researchers)
│   │   ├── PUT  /genomes/{id} Update metadata (patient only)
│   │   └── DELETE /genomes/{id} Soft delete (patient only)
│   │
│   ├── consent.py ─────────── UMA consent workflow
│   │   ├── GET  /consent/pending         Patient's pending requests
│   │   ├── POST /consent/request         Researcher requests access
│   │   ├── POST /consent/{id}/approve    Patient approves
│   │   ├── POST /consent/{id}/deny       Patient denies
│   │   └── DELETE /consent/{id}         Researcher revokes their request
│   │
│   ├── researchers.py ──────── Researcher-specific operations
│   │   ├── GET  /researchers/me          Own profile + IRB status
│   │   ├── GET  /researchers/studies     Studies researcher is part of
│   │   └── GET  /researchers/{id}        Public researcher profile
│   │
│   ├── pipelines.py ─────────── M2M-only endpoints (service accounts)
│   │   ├── GET  /pipelines/genomes/      List by status
│   │   ├── GET  /pipelines/genomes/{id}  Fetch for processing
│   │   ├── POST /pipelines/results/      Write analysis results
│   │   └── POST /pipelines/trigger/      Signal next pipeline stage
│   │
│   └── admin.py ─────────────── Institution admin operations
│       ├── GET  /admin/researchers        List researchers in tenant
│       ├── POST /admin/researchers/{id}/approve-irb
│       ├── POST /admin/researchers/{id}/revoke
│       └── GET  /admin/audit-log         Recent audit events
│
├── services/
│   ├── keycloak_service.py ──── Keycloak Admin API wrapper
│   │   ├── get_user()           Fetch user by Keycloak sub
│   │   ├── update_user_attribute()
│   │   ├── register_uma_resource() Register a genome as UMA resource
│   │   └── grant_uma_permission()  Grant researcher UMA permission
│   │
│   └── genome_service.py ──────  Business logic for genome ops
│       ├── encrypt_sequence()   AES-256-GCM before DB storage
│       └── decrypt_sequence()   Decrypt for authorized access
│
└── middleware/
    ├── logging.py ─────────────  Structured audit log
    │   └── audit_log()          who + what + when + decision → JSON
    └── tenant.py ──────────────  Multi-tenant context injection
        └── TenantMiddleware     Extracts tenant_id from JWT iss claim
```

---

## Service Communication Map

```
  Browser (PKCE)
       │
       │ 1. Auth Code Request
       ▼
  Keycloak ──────────────────────► External IdP (SAML/OIDC)
       │
       │ 2. JWT (access_token)
       ▼
  biovault-frontend
       │
       │ 3. REST calls + Bearer JWT
       ▼
  nginx (TLS term)
       │
       │ 4. Forward to API
       ▼
  biovault-api ──────────────────► Keycloak JWKS (cached)
       │               JWT validate
       │
       │ 5. DB queries (tenant-scoped)
       ▼
  postgres-biovault

  Pipeline Services
       │
       │ A. client_credentials POST /token
       ▼
  Keycloak
       │
       │ B. JWT (service account token)
       ▼
  Pipeline Service (token cached in memory)
       │
       │ C. REST calls + Bearer JWT
       ▼
  biovault-api ──────────────────► Same JWT validation as browser tokens
```

---

## Data Model

### genome_sequences

The central table. Every genome record belongs to exactly one tenant (institution) and one patient.

```sql
CREATE TABLE genome_sequences (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               VARCHAR(100) NOT NULL,
    patient_id              VARCHAR(255) NOT NULL,     -- Keycloak sub (UUID)
    sequence_data_encrypted BYTEA,                     -- AES-256-GCM encrypted
    encryption_key_id       VARCHAR(100),              -- References key in vault
    upload_date             TIMESTAMPTZ DEFAULT NOW(),
    status                  VARCHAR(50) DEFAULT 'uploaded',
    sensitivity_level       SMALLINT NOT NULL DEFAULT 3,  -- 1=low, 2=med, 3=high
    genome_build            VARCHAR(20) DEFAULT 'GRCh38',
    chromosome_count        INTEGER,
    total_variant_count     INTEGER,
    owning_institution      VARCHAR(100) NOT NULL,
    keycloak_resource_id    VARCHAR(255),  -- UMA resource ID in Keycloak
    is_deleted              BOOLEAN DEFAULT FALSE,
    deleted_at              TIMESTAMPTZ,
    
    CONSTRAINT valid_sensitivity CHECK (sensitivity_level BETWEEN 1 AND 3),
    CONSTRAINT valid_status CHECK (status IN (
        'uploaded', 'pending_analysis', 'analyzing', 
        'analysis_complete', 'error', 'withdrawn'
    ))
);

-- Indexes
CREATE INDEX idx_genome_tenant_patient ON genome_sequences(tenant_id, patient_id);
CREATE INDEX idx_genome_status ON genome_sequences(tenant_id, status);
CREATE INDEX idx_genome_resource ON genome_sequences(keycloak_resource_id);

-- Row Level Security
ALTER TABLE genome_sequences ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON genome_sequences
    USING (tenant_id = current_setting('app.current_tenant', TRUE));
```

### analysis_results

Written by pipeline services (service accounts). Linked to a genome and a pipeline.

```sql
CREATE TABLE analysis_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    genome_id       UUID NOT NULL REFERENCES genome_sequences(id) ON DELETE CASCADE,
    tenant_id       VARCHAR(100) NOT NULL,
    pipeline_id     VARCHAR(255) NOT NULL,   -- e.g. "genomics-analysis-service@2.3.1"
    pipeline_azp    VARCHAR(255) NOT NULL,   -- azp claim from service account token
    result_data     JSONB NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    is_validated    BOOLEAN DEFAULT FALSE,
    validated_by    VARCHAR(255),            -- Clinician Keycloak sub
    validated_at    TIMESTAMPTZ
);

CREATE INDEX idx_result_genome ON analysis_results(genome_id);
CREATE INDEX idx_result_tenant ON analysis_results(tenant_id);
ALTER TABLE analysis_results ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON analysis_results
    USING (tenant_id = current_setting('app.current_tenant', TRUE));
```

### research_studies

An IRB-approved research study that justifies a researcher's access.

```sql
CREATE TABLE research_studies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           VARCHAR(100) NOT NULL,
    name                VARCHAR(500) NOT NULL,
    description         TEXT,
    lead_institution    VARCHAR(100) NOT NULL,
    irb_number          VARCHAR(100) NOT NULL UNIQUE,
    irb_approved_date   DATE NOT NULL,
    irb_expiry_date     DATE NOT NULL,
    status              VARCHAR(50) DEFAULT 'active',
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    
    CONSTRAINT valid_study_status CHECK (status IN ('pending', 'active', 'completed', 'revoked'))
);

CREATE INDEX idx_study_tenant ON research_studies(tenant_id);
CREATE INDEX idx_study_irb ON research_studies(irb_number);
ALTER TABLE research_studies ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON research_studies
    USING (tenant_id = current_setting('app.current_tenant', TRUE));
```

### study_researchers

Maps researchers (Keycloak users) to studies they are approved for.

```sql
CREATE TABLE study_researchers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    study_id            UUID NOT NULL REFERENCES research_studies(id),
    researcher_id       VARCHAR(255) NOT NULL,   -- Keycloak sub
    researcher_email    VARCHAR(255) NOT NULL,
    home_institution    VARCHAR(100) NOT NULL,
    granted_by          VARCHAR(255) NOT NULL,   -- admin Keycloak sub
    granted_at          TIMESTAMPTZ DEFAULT NOW(),
    expires_at          TIMESTAMPTZ,
    revoked             BOOLEAN DEFAULT FALSE,
    revoked_at          TIMESTAMPTZ,
    
    UNIQUE(study_id, researcher_id)
);

CREATE INDEX idx_sr_researcher ON study_researchers(researcher_id);
CREATE INDEX idx_sr_study ON study_researchers(study_id);
```

### consent_requests

The patient consent workflow. A researcher requests access; the patient decides.

```sql
CREATE TABLE consent_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    genome_id       UUID NOT NULL REFERENCES genome_sequences(id),
    patient_id      VARCHAR(255) NOT NULL,       -- genome owner Keycloak sub
    researcher_id   VARCHAR(255) NOT NULL,       -- requester Keycloak sub
    researcher_email VARCHAR(255) NOT NULL,
    study_id        UUID REFERENCES research_studies(id),
    purpose         TEXT NOT NULL,               -- Why they need access
    status          VARCHAR(50) DEFAULT 'pending',
    requested_at    TIMESTAMPTZ DEFAULT NOW(),
    decided_at      TIMESTAMPTZ,
    decision_note   TEXT,
    expires_at      TIMESTAMPTZ,                 -- Consent expiry (even if approved)
    
    CONSTRAINT valid_consent_status CHECK (status IN (
        'pending', 'approved', 'denied', 'revoked', 'expired'
    ))
);

CREATE INDEX idx_consent_patient ON consent_requests(patient_id, status);
CREATE INDEX idx_consent_researcher ON consent_requests(researcher_id, status);
CREATE INDEX idx_consent_genome ON consent_requests(genome_id);
-- Note: consent is cross-tenant (MIT researcher accessing Mayo data)
-- Do NOT apply RLS to this table, or handle cross-tenant consent carefully.
```

---

## API Routes Reference

### Authentication Routes (handled by Keycloak redirect, not direct API)

| Method | Path                   | Auth     | Description                             |
|--------|------------------------|----------|-----------------------------------------|
| GET    | /auth/login            | None     | Initiates PKCE flow, redirects to KC   |
| GET    | /auth/callback         | None     | Receives auth code, exchanges for token |
| POST   | /auth/refresh          | Refresh  | Exchange refresh token for new access   |
| POST   | /auth/logout           | Bearer   | Invalidates session in Keycloak         |

### Genomes

| Method | Path                    | Roles Required     | Description                          |
|--------|-------------------------|--------------------|--------------------------------------|
| GET    | /genomes/               | patient, researcher| List genomes (tenant-scoped, ABAC)   |
| POST   | /genomes/               | patient            | Upload new genome sequence           |
| GET    | /genomes/{id}           | patient, researcher| Get single genome (consent-gated)    |
| PUT    | /genomes/{id}           | patient (owner)    | Update metadata                      |
| DELETE | /genomes/{id}           | patient (owner)    | Soft-delete (withdraw from research) |
| GET    | /genomes/{id}/results   | patient, researcher| Get analysis results for genome      |

### Consent

| Method | Path                      | Roles Required | Description                       |
|--------|---------------------------|----------------|-----------------------------------|
| GET    | /consent/pending          | patient        | List pending consent requests     |
| GET    | /consent/my-requests      | researcher     | My outstanding requests           |
| POST   | /consent/request          | researcher     | Request access to a genome        |
| POST   | /consent/{id}/approve     | patient        | Approve a consent request         |
| POST   | /consent/{id}/deny        | patient        | Deny a consent request            |
| DELETE | /consent/{id}             | researcher     | Withdraw a consent request        |

### Researchers

| Method | Path                          | Roles Required | Description               |
|--------|-------------------------------|----------------|---------------------------|
| GET    | /researchers/me               | researcher     | Own profile, IRB status   |
| GET    | /researchers/studies          | researcher     | Studies I'm enrolled in   |
| GET    | /researchers/{id}             | researcher     | Public researcher profile |

### Pipelines (M2M only — service accounts)

| Method | Path                       | Client Role Required   | Description                    |
|--------|----------------------------|------------------------|--------------------------------|
| GET    | /pipelines/genomes/        | pipeline.read          | List pending genomes           |
| GET    | /pipelines/genomes/{id}    | pipeline.read          | Fetch genome for processing    |
| POST   | /pipelines/results/        | pipeline.write         | Write analysis results         |
| POST   | /pipelines/trigger/        | pipeline.trigger       | Trigger downstream stage       |

### Admin (institution-admin only)

| Method | Path                                    | Roles Required     | Description                   |
|--------|-----------------------------------------|--------------------|-------------------------------|
| GET    | /admin/researchers                      | institution-admin  | All researchers in tenant     |
| POST   | /admin/researchers/{id}/approve-irb     | institution-admin  | Mark IRB as approved          |
| POST   | /admin/researchers/{id}/revoke          | institution-admin  | Revoke researcher access      |
| GET    | /admin/studies                          | institution-admin  | All studies in tenant         |
| POST   | /admin/studies                          | institution-admin  | Create new research study     |
| GET    | /admin/audit-log                        | institution-admin  | Recent audit events           |

### System

| Method | Path      | Auth  | Description                     |
|--------|-----------|-------|---------------------------------|
| GET    | /health   | None  | API health (DB connectivity)    |
| GET    | /metrics  | None  | Prometheus metrics              |
| GET    | /docs     | None  | OpenAPI documentation (dev only)|

---

## Network Architecture

```
External Traffic (Internet)
           │
           ▼
     ┌─────────────┐
     │    nginx    │  :443 (HTTPS)
     │             │  :80  (redirects to 443)
     └──────┬──────┘
            │ routes by path:
            │  /auth/*   → haproxy:443 → Keycloak
            │  /api/*    → biovault-api:8000
            │  /*        → biovault-frontend:3000
            │
     ┌──────┴──────────────────────────────┐
     │                                      │
     ▼                                      ▼
┌─────────┐                          ┌──────────────┐
│ haproxy │ :443                     │ biovault-api │ :8000
│ LB      │──────┐                   │  (FastAPI)   │
└─────────┘      │                   └──────┬───────┘
                 ├─► keycloak-1:8443         │
                 └─► keycloak-2:8443    ┌────▼───────────────┐
                                        │  postgres-biovault  │
                                        │  :5432 (internal)   │
                                        └────────────────────┘

Networks:
  frontend (bridge):  nginx, haproxy, biovault-api, grafana accessible from host
  backend (internal): postgres-*, keycloak-*, prometheus — no external access
```

---

## Security Boundaries

```
TRUST BOUNDARY: Public Internet
══════════════════════════════════════════════════════════════════
TRUST BOUNDARY: nginx / haproxy (TLS terminated here)
══════════════════════════════════════════════════════════════════
TRUST BOUNDARY: biovault-api application (JWT validated here)
══════════════════════════════════════════════════════════════════
TRUST BOUNDARY: PostgreSQL (RLS enforced here)
══════════════════════════════════════════════════════════════════
TRUST BOUNDARY: PostgreSQL encrypted storage (at-rest encryption)
```

Each boundary is an independent enforcement point. If an attacker bypasses one layer, the next layer still enforces restrictions. This is defense in depth.

---

## Deployment Topology

### Development (Single Machine)

```
docker-compose.yml (single file)
  keycloak (1 node, start-dev, H2)
  biovault-api
  biovault-frontend
  postgres-biovault
```

### Staging (Docker Compose, Production Mode)

```
docker-compose.full.yml
  keycloak-1 + keycloak-2 (clustered, PostgreSQL backend, HTTPS)
  haproxy
  nginx
  biovault-api
  postgres-keycloak
  postgres-biovault
  prometheus
  grafana
```

### Production (Kubernetes / ECS)

Not covered in this capstone — the architecture is Kubernetes-ready. The Docker Compose is the local equivalent. In production:
- Keycloak on EKS or GKE with HPA (horizontal pod autoscaler)
- RDS PostgreSQL with Multi-AZ
- ALB (Application Load Balancer) instead of HAProxy
- Secrets in AWS Secrets Manager / Vault, not .env files
- Client secrets rotated automatically via Vault dynamic secrets

---

## Continue Reading

- [[02_KEYCLOAK_SETUP]] — realm configuration and all Keycloak settings
- [[03_FASTAPI_BACKEND]] — full application code
- [[04_DOCKER_COMPOSE]] — complete Docker Compose file
