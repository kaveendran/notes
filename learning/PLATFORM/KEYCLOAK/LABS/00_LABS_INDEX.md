# Keycloak Labs — Index

10 progressive labs building from JWT primitives to production-hardened multi-tenant Keycloak. Each lab adds one layer to the BioVault genomics platform.

---

## Lab Sequence

```
LAB 01  JWT From Scratch           Build and break JWTs manually before using libraries
LAB 02  OAuth2 + PKCE + Keycloak   First real Keycloak integration: auth code flow, PKCE
LAB 03  RBAC in FastAPI            Role-based access control using JWT claims
LAB 04  ABAC Policies              Attribute-based access with Keycloak Authorization Services
LAB 05  UMA Consent                Patient-controlled consent using UMA 2.0
LAB 06  Federation                 GitHub OIDC + hospital SAML federation
LAB 07  M2M Service Accounts       Pipeline services authenticate with client_credentials
LAB 08  WebAuthn                   Passwordless login for researchers
LAB 09  Multitenancy               Realm-per-institution + cross-realm access
LAB 10  Production Hardening       PostgreSQL, HTTPS, clustering, security config
```

---

## Cumulative Build

Each lab builds on the previous. By Lab 10, you have the full BioVault stack:

```
LAB 01  → Understand JWT internals
LAB 02  → Running Keycloak + PKCE login working
LAB 03  → API has role-based auth middleware
LAB 04  → ABAC: IRB + institution + embargo policies
LAB 05  → Patient consent via UMA
LAB 06  → GitHub login + hospital SAML IdP federated
LAB 07  → Genomics pipelines authenticate autonomously
LAB 08  → Researchers use passkeys (no password)
LAB 09  → Multiple institutions, isolated realms
LAB 10  → Production-grade: PostgreSQL, HTTPS, HA, hardened
          ↓
       BioVault — complete
```

---

## Time Budget

| Lab | Est. Time |
|---|---|
| LAB 01 JWT From Scratch | 45 min |
| LAB 02 OAuth2 + PKCE | 60 min |
| LAB 03 RBAC FastAPI | 45 min |
| LAB 04 ABAC Policies | 60 min |
| LAB 05 UMA Consent | 90 min |
| LAB 06 Federation | 60 min |
| LAB 07 M2M Service Accounts | 45 min |
| LAB 08 WebAuthn | 45 min |
| LAB 09 Multitenancy | 60 min |
| LAB 10 Production | 60 min |
| **Total** | **~9 hours** |

---

## Prerequisites

- Docker Desktop installed and running
- Python 3.11+
- `pip install fastapi uvicorn httpx python-jose[cryptography] authlib itsdangerous pydantic-settings sqlalchemy asyncpg`
- Basic FastAPI knowledge
- Read `PLATFORM/AUTHN_AUTHZ/` theory files before each corresponding lab

---

## Capstone

After completing all 10 labs, build the full BioVault application:
`PLATFORM/KEYCLOAK/BIOVAULT/`
