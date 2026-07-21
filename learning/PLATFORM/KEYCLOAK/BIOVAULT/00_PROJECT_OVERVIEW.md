# BioVault — Project Overview

**Capstone Project:** Keycloak Mastery Series  
**Stack:** Python + FastAPI + Keycloak + PostgreSQL + React + Docker Compose  
**Domain:** Genomic Data Access Platform

---

## Vision

BioVault is a secure genomic data access platform built on the principle that **patients own their genomic data**.

Genomic data is not like other personal data. A password can be changed. A genomic sequence cannot. If your genome is exposed, it reveals not just your data but predicts disease risk, identifies biological relatives, and can be used for insurance discrimination, employment bias, or targeted surveillance — for the rest of your life and into your descendants' lives.

Traditional access control — usernames, passwords, and role checks — is insufficient for this threat model. BioVault implements the full spectrum of modern identity and access management:

- **Patients** log in with passkeys (WebAuthn) — phishing-resistant, biometric-backed
- **Researchers** federate through their university identity providers — SSO with no additional password
- **Pipelines** authenticate with client credentials — no human, no browser, auditable service identity
- **Consent** is enforced at the data level — a researcher with the right role cannot access data the patient has not consented to
- **ABAC policies** gate access on verifiable attributes — IRB approval numbers, institution membership, clearance level
- **Multi-tenancy** isolates institutions at the Keycloak realm level — not just application logic

---

## The Problem It Solves

Today, genomic data is stored in research databases protected by:
- Institutional firewalls (perimeter security — collapses if you're inside)
- Username/password authentication (phishable, shareable, not auditable)
- Role-based authorization (coarse-grained — you're a "researcher" or you're not)
- Manual consent processes (spreadsheets, emails, institutional review paperwork)

**The consequences of failure are irreversible.** A single breach means:
- Patient data sold to insurance companies
- Family members identified and discriminated against
- Political profiling based on genetic ancestry
- Permanent loss of trust in genomic research

BioVault's architecture is designed so that a breach of any single component — a stolen token, a compromised service account, a rogue researcher account — cannot cascade into unauthorized data access. Defense in depth, with Keycloak as the enforcement engine.

---

## Users and Roles

### Patient

The data owner. The most important user in the system.

**Who they are:** A person who has had their genome sequenced and has uploaded it to BioVault for potential research contribution or clinical interpretation.

**What they do:**
- Upload genome sequences via the patient portal
- Review and approve or deny consent requests from researchers
- View which researchers have active access to their data
- Revoke consent at any time
- View their own clinical interpretation reports

**Auth:** WebAuthn passkeys (Lab 08). Patients log in from consumer devices. Passkeys work on iPhone Face ID, Android fingerprint, and laptops with biometric readers. They are never asked for a password.

**Key Keycloak config:** Realm role `patient`. Protected by WebAuthn-required authentication flow.

---

### Researcher

The data consumer. High-value user, high-risk identity.

**Who they are:** A scientist at a university or hospital with institutional ethics (IRB) approval for a specific study. They need access to genome sequences to perform research.

**What they do:**
- Browse available datasets (metadata only, without genome content)
- Submit consent requests to patients for specific datasets
- Access approved datasets within the scope of their IRB
- Upload analysis results
- Collaborate with researchers at other institutions (federated access)

**Auth:** SAML federation from their university IdP (Lab 06). Researchers don't create a BioVault account — they log in with their existing university credentials. MIT researchers use MIT SSO. Mayo Clinic researchers use the clinic's AD-backed IdP.

**Key Keycloak config:** Realm role `researcher`. ABAC requires `irb_approved=true`, `institution` match, and `irb_expiry` in the future.

---

### Clinician

The healthcare interpreter.

**Who they are:** A physician or genetic counselor who interprets a patient's genomic sequence in a clinical context. They see one patient's data — their own patient.

**What they do:**
- View a specific patient's genome and clinical interpretation report
- Add clinical annotations to genome records
- Cannot access other patients' data

**Auth:** Hospital SSO (SAML or OIDC from hospital IdP). Clinicians authenticate via hospital systems.

**Key Keycloak config:** Realm role `clinician`. UMA resource server: clinician can only access resources owned by their patients.

---

### Institution Admin

The tenant administrator.

**Who they are:** The IT or research admin at Mayo Clinic, MIT, or WHO who manages their institution's BioVault presence.

**What they do:**
- Onboard new researchers (assign roles, verify IRB approval)
- Revoke researcher access when their IRB expires
- View audit logs for their institution
- Configure institution-level ABAC attributes

**Auth:** Standard OIDC with MFA. Institution admins manage sensitive operations.

**Key Keycloak config:** Realm role `institution-admin`. Has realm management privileges scoped to their own realm (not cross-tenant).

---

### Pipeline Service Account

The automated processor. Has no human counterpart.

**Who they are:** A running Docker container executing a genome analysis algorithm — variant calling, structural analysis, report generation.

**What they do:**
- Read pending genome sequences from the API
- Write analysis results back
- Trigger downstream pipeline stages
- Call external bioinformatics APIs (NCBI, UniProt) with forwarded credentials

**Auth:** Client Credentials grant (Lab 07). The service has a client ID and secret stored in Docker secrets or a vault. It fetches a token, caches it, and re-fetches when it expires.

**Key Keycloak config:** Confidential client with service accounts enabled. Client roles: `pipeline.read`, `pipeline.write`, `pipeline.trigger`. No realm roles — minimal footprint.

---

## The Authentication Story: End to End

```
                        ┌────────────────────────────────────────────────────┐
                        │              Patient Journey                        │
                        │                                                     │
                        │  1. Patient opens biovault.example.com             │
                        │  2. Clicks "Sign in with passkey"                  │
                        │  3. Browser calls navigator.credentials.get()      │
                        │  4. Phone Face ID confirms identity                 │
                        │  5. JWT issued → access_token has role: patient     │
                        │  6. Patient uploads genome → own dataset            │
                        │  7. Consent request arrives → patient approves      │
                        └────────────────────────────────────────────────────┘

                        ┌────────────────────────────────────────────────────┐
                        │              Researcher Journey                     │
                        │                                                     │
                        │  1. Researcher clicks "Sign in with MIT account"   │
                        │  2. Redirect to MIT Touchstone SAML IdP            │
                        │  3. MIT authenticates with Duo MFA                  │
                        │  4. SAML assertion → Keycloak maps to researcher   │
                        │  5. JWT has: institution=mit-genomics,              │
                        │             irb_approved=true,                     │
                        │             irb_number=MIT-2024-0042               │
                        │  6. ABAC policy evaluates attributes → grant/deny  │
                        │  7. Researcher can only see consented datasets      │
                        └────────────────────────────────────────────────────┘

                        ┌────────────────────────────────────────────────────┐
                        │              Pipeline Journey                       │
                        │                                                     │
                        │  1. Container starts, reads PIPELINE_CLIENT_SECRET  │
                        │  2. POST /token with grant_type=client_credentials  │
                        │  3. JWT issued → azp=genomics-analysis-service      │
                        │  4. Token cached in memory until near-expiry        │
                        │  5. API calls include Authorization: Bearer <token> │
                        │  6. Every call → audit log entry: who, what, when   │
                        └────────────────────────────────────────────────────┘
```

---

## System Architecture

```
                              ┌───────────────────────────────────────────┐
                              │              BioVault System                │
                              └───────────────────────────────────────────┘

  ┌──────────────┐    HTTPS     ┌──────────────┐    HTTP/2   ┌────────────────┐
  │   Browser    │─────────────>│    Nginx     │────────────>│ BioVault API   │
  │  (Patient,   │              │ (TLS term +  │             │   (FastAPI)    │
  │  Researcher, │              │  Reverse     │             │                │
  │  Clinician)  │              │  Proxy)      │             │  /genomes/*    │
  └──────────────┘              └──────────────┘             │  /consent/*   │
                                                              │  /researchers/*│
  ┌──────────────┐    M2M        ┌──────────────┐            │  /pipelines/* │
  │  Pipeline    │─────────────>│  BioVault API │            │  /admin/*     │
  │  Services    │  (Bearer JWT) │              │            └───────┬────────┘
  │  (Docker     │              └──────────────┘                    │
  │  containers) │                                                   │
  └──────────────┘                                            ┌──────▼────────────┐
          │                                                    │    PostgreSQL     │
          │ client_credentials                                 │    (BioVault DB)  │
          ▼                                                    │                  │
  ┌───────────────────────────────────────────────┐           │  genome_sequences │
  │                  Keycloak                     │           │  analysis_results │
  │                                               │           │  consent_requests │
  │  ┌─────────────┐  ┌─────────────────────────┐│           │  research_studies │
  │  │ mayo-clinic │  │      mit-genomics        ││           └──────────────────┘
  │  │   realm     │  │         realm            ││
  │  └─────────────┘  └─────────────────────────┘│
  │  ┌─────────────┐  ┌─────────────────────────┐│  ┌────────────────────────────┐
  │  │ who-research│  │     biovault (main)      ││  │       PostgreSQL           │
  │  │   realm     │  │         realm            ││  │    (Keycloak DB)           │
  │  └─────────────┘  └─────────────────────────┘│  │                           │
  │                                               │  │  Sessions, users,          │
  │  JWKS endpoints, token issuance, ABAC         │  │  realms, clients          │
  └───────────────────────────────────────────────┘  └────────────────────────────┘
          ▲
          │ SAML / OIDC
  ┌───────┴───────────────────────────────────────┐
  │             External Identity Providers       │
  │  MIT Touchstone (SAML)                        │
  │  Hospital AD FS (SAML)                        │
  │  GitHub (OIDC, for open-source researchers)   │
  └───────────────────────────────────────────────┘
```

---

## Lab Cross-Reference

Every lab in this series built a specific BioVault feature. Here is how they connect:

| Lab | Title                     | BioVault Feature Built                                        |
|-----|---------------------------|---------------------------------------------------------------|
| 01  | Keycloak Fundamentals     | biovault realm, first client, basic OIDC flow                |
| 02  | OIDC & OAuth2 Flows       | Authorization Code + PKCE for biovault-frontend              |
| 03  | Realms and Clients        | Client configuration for frontend, API, pipeline clients      |
| 04  | Users, Roles, Groups      | patient/researcher/clinician roles; IRB group management     |
| 05  | Authentication Flows      | Custom flows with ABAC conditions; MFA configuration          |
| 06  | Federation                | MIT university SAML IdP; GitHub social login                 |
| 07  | M2M Service Accounts      | Pipeline services (ingestion, analysis, report)              |
| 08  | WebAuthn                  | Passkey login for patients                                   |
| 09  | Multi-Tenancy             | mayo-clinic, mit-genomics, who-research realms               |
| 10  | Production Hardening      | PostgreSQL backend, clustering, token settings, monitoring   |
| **CAP** | **BioVault Capstone** | **Everything assembled into a running system**            |

---

## What You Will Build

The capstone assembles every lab into a deployable system:

### Infrastructure
- `docker-compose.yml` — all services, healthchecks, networks
- `nginx/nginx.conf` — TLS termination, routing, CORS
- `keycloak/realm-export.json` — complete realm configuration
- `.env.example` — all required variables

### BioVault API (`biovault-api/`)
- `core/auth.py` — multi-tenant JWT validation, JWKS caching
- `core/config.py` — pydantic-settings configuration
- `core/database.py` — SQLAlchemy + PostgreSQL + tenant isolation
- `models/` — genome, user, consent SQLAlchemy models
- `routers/genomes.py` — CRUD with RBAC + ABAC
- `routers/consent.py` — UMA consent management
- `routers/pipelines.py` — M2M-only endpoints
- `routers/researchers.py` — researcher profile and study management
- `routers/admin.py` — institution admin endpoints
- `services/keycloak_service.py` — UMA operations
- `middleware/logging.py` — structured audit log
- `middleware/tenant.py` — tenant context injection
- `Dockerfile` — multi-stage, non-root

### Pipeline Client (`pipeline-client/`)
- `keycloak_client.py` — token lifecycle management
- `biovault_client.py` — typed API client
- Three pipeline service configurations

### Keycloak Configuration
- Four realms (biovault, mayo-clinic, mit-genomics, who-research)
- All clients configured
- ABAC authorization services with resource server
- WebAuthn policy
- SAML federation for hospital IdP
- Production security settings

### Scripts
- `scripts/setup.sh` — first-time initialization
- `scripts/seed.sh` — sample data for testing
- `scripts/backup-realm.sh` — automated realm backup

---

## Prerequisites

Before starting the capstone:

- [ ] Completed Labs 01–10
- [ ] Docker + Docker Compose installed and working
- [ ] Python 3.11+ with pip
- [ ] Node.js 20+ (if building the React frontend)
- [ ] `openssl` available in PATH
- [ ] `jq` available in PATH (for scripts)
- [ ] 8 GB RAM available for Docker (Keycloak is memory-hungry in cluster mode)

---

## Continue Reading

- [[01_ARCHITECTURE]] — detailed C4 architecture diagrams and data model
- [[02_KEYCLOAK_SETUP]] — complete Keycloak configuration guide
- [[03_FASTAPI_BACKEND]] — full FastAPI application code
- [[04_DOCKER_COMPOSE]] — complete Docker Compose and supporting scripts
