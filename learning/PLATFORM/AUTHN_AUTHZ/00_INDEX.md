# Authentication & Authorization — Deep Theory

This section covers the complete theory stack underpinning modern auth systems. Not API docs — internals, threat models, protocol mechanics, and decision criteria. Built to complement the Keycloak hands-on notes in `PLATFORM/KEYCLOAK/`.

---

## Study Order

```
01_AUTHN_VS_AUTHZ          The two systems, their boundaries, and why conflating them causes bugs
02_JWT_DEEP                Token internals: bytes, algorithms, attacks, validation checklist
03_OAUTH2_FLOWS            All 5 flows: when, why, threat model for each
04_OIDC_DEEP               Identity layer on top of OAuth2: ID tokens, discovery, SSO/SLO
05_PKCE_AND_SECURITY       PKCE mechanics, state/nonce, redirect_uri, DPoP
06_ACCESS_CONTROL_MODELS   RBAC → ABAC → ReBAC: models, tradeoffs, when each breaks
07_UMA_DEEP                User-Managed Access: patient consent, resource server, RPT
08_WEBAUTHN_PASSKEYS       FIDO2, WebAuthn ceremonies, passkeys, phishing resistance
09_ZERO_TRUST              Never trust, always verify: BeyondCorp, mTLS, SPIFFE, CAE
10_ATTACK_SURFACE          JWT attacks, OAuth misconfigs, IDOR, privilege escalation
```

---

## Time Budget

| File | Est. Time |
|---|---|
| 01 AuthN vs AuthZ | 20 min |
| 02 JWT Deep | 35 min |
| 03 OAuth2 Flows | 40 min |
| 04 OIDC Deep | 30 min |
| 05 PKCE & Security | 25 min |
| 06 Access Control Models | 35 min |
| 07 UMA Deep | 30 min |
| 08 WebAuthn / Passkeys | 30 min |
| 09 Zero Trust | 25 min |
| 10 Attack Surface | 35 min |
| **Total** | **~5.5 hours** |

---

## The Full Auth Stack — Mental Model

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER / DEVICE / SERVICE                     │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 1. AuthN: prove identity
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              IDENTITY PROVIDER (Keycloak)                       │
│  Authentication flows: password, WebAuthn, SAML federation      │
│  Issues: Access Token (JWT) + ID Token + Refresh Token          │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 2. Token travels to resource
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  API GATEWAY / MIDDLEWARE                        │
│  Validates JWT: signature → alg → iss → aud → exp              │
└──────────────┬──────────────────────────────────────────────────┘
               │ 3. AuthZ: what is this identity allowed to do?
               ▼
┌──────────────────────────────────────────────────────────────────┐
│               ACCESS CONTROL DECISION                            │
│  RBAC: check realm_access.roles in token                         │
│  ABAC: check user attributes + resource attributes + policies    │
│  UMA:  check resource owner's consent (RPT)                      │
│  ReBAC: check relationship graph                                 │
└──────────────────────────────────────────────────────────────────┘
               │ 4. Access granted / denied
               ▼
┌──────────────────────────────────────────────────────────────────┐
│                    RESOURCE (your API data)                       │
└──────────────────────────────────────────────────────────────────┘
```

---

## Relationship to Keycloak Files

| Theory File | Keycloak File | Lab |
|---|---|---|
| 01 AuthN vs AuthZ | 01_FUNDAMENTALS | LAB_01 |
| 02 JWT Deep | 02_OIDC_AND_OAUTH2 | LAB_01 |
| 03 OAuth2 Flows | 02_OIDC_AND_OAUTH2 | LAB_02, LAB_07 |
| 04 OIDC Deep | 02_OIDC_AND_OAUTH2 | LAB_02 |
| 05 PKCE | 05_AUTH_FLOWS | LAB_02 |
| 06 Access Control Models | 07_AUTHORIZATION_SERVICES | LAB_03, LAB_04 |
| 07 UMA Deep | 07_AUTHORIZATION_SERVICES | LAB_05 |
| 08 WebAuthn | 05_AUTH_FLOWS | LAB_08 |
| 09 Zero Trust | 08_HANDS_ON | LAB_10 |
| 10 Attack Surface | all | all |

---

## Capstone Project

All theory is applied in **BioVault** — a genomic data access platform.
See `PLATFORM/KEYCLOAK/BIOVAULT/00_PROJECT_OVERVIEW.md`.
