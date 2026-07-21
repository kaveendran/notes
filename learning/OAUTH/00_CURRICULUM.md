# OAuth 2.0 & 2.1 — Complete Curriculum

> **What this is:** A self-contained, hands-on mastery track for OAuth 2.0 / 2.1 and OpenID Connect. Not API docs — protocol mechanics, threat models, and *why* each piece exists, learned by **building an authorization server from scratch**, then running a **real enterprise IdP (Keycloak)**, then plugging into **real public providers (GitHub, Google)**.
>
> Complements the Keycloak-flavored theory in [[../PLATFORM/AUTHN_AUTHZ/00_INDEX|AUTHN_AUTHZ]]. This folder stands on its own.

---

## The One Diagram That Explains OAuth

Every OAuth interaction is four parties passing one short-lived credential around so that **an app can act on your behalf without ever seeing your password.**

```mermaid
flowchart LR
    RO["👤 Resource Owner<br/><i>the user, Alice</i>"]
    C["📱 Client<br/><i>the app that wants access</i>"]
    AS["🔑 Authorization Server<br/><i>authenticates user, issues tokens</i>"]
    RS["🗄️ Resource Server<br/><i>the API holding the data</i>"]

    RO -->|"1 . grants consent"| AS
    C -->|"2 . asks for tokens"| AS
    AS -->|"3 . issues access token"| C
    C -->|"4 . calls API with token"| RS
    RS -->|"5 . validates token, returns data"| C

    style RO fill:#fef3c7,stroke:#d97706
    style C fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
```

**If you remember nothing else:** OAuth exists to replace the anti-pattern of *"give the app your password."* Instead, the app gets a **scoped, expiring token** that it can use in your place — and you can revoke it any time.

---

## The Mental Model — Full Stack

```mermaid
flowchart TD
    subgraph AUTHN["AUTHENTICATION — who are you?"]
        U["User proves identity<br/>(password, passkey, MFA)"]
    end
    subgraph OAUTH["OAUTH2 — delegated authorization"]
        T["Authorization Server issues<br/>Access + Refresh tokens"]
    end
    subgraph OIDC["OIDC — identity layer on top"]
        ID["Adds ID Token<br/>(who the user is, for the client)"]
    end
    subgraph AUTHZ["AUTHORIZATION — what may you do?"]
        P["Resource Server checks<br/>scopes / roles / policies"]
    end

    U --> T --> ID --> P

    style AUTHN fill:#fef9c3,stroke:#ca8a04
    style OAUTH fill:#dbeafe,stroke:#2563eb
    style OIDC fill:#e9d5ff,stroke:#7c3aed
    style AUTHZ fill:#dcfce7,stroke:#16a34a
```

- **OAuth2 = authorization** (delegated access). It was *never* designed to tell you who the user is.
- **OIDC = authentication** bolted on top of OAuth2 (the `id_token`). This is what "Login with Google" actually uses.
- Getting these two backwards is the #1 source of OAuth bugs. See [[08_OIDC]].

---

## Study Order

```
01_WHY_OAUTH                 The problem: delegated access & the password anti-pattern
02_ROLES_AND_TOKENS          4 roles, channels, access vs refresh vs ID, JWT vs opaque
03_AUTHORIZATION_CODE_FLOW   The standard flow, front/back channel, state, redirect_uri
04_PKCE                      Public clients, verifier/challenge, S256, death of implicit
05_OTHER_GRANTS              Client credentials, device code, refresh, ROPC/implicit
06_TOKENS_DEEP               JWT internals, validation checklist, introspection, revocation
07_SCOPES_AND_CONSENT        Scopes vs roles, consent, incremental auth, audience/resource
08_OIDC                      Identity layer: ID token, nonce, discovery, userinfo, SSO
09_SECURITY_AND_ATTACKS      Threat model + mitigations: CSRF, redirect hijack, mix-up
10_OAUTH_2.1_AND_PRODUCTION  What 2.1 consolidates + prod patterns (BFF, storage, logout)
```

---

## Labs — you will build, run, and consume all three stacks

```mermaid
flowchart LR
    subgraph BUILD["🐍 BUILD IT — FastAPI"]
        L1["L01 Mini Auth Server"] --> L2["L02 Auth Code Client"]
        L2 --> L3["L03 PKCE"] --> L4["L04 Resource Server"]
        L4 --> L5["L05 Client Creds"] --> L6["L06 Device Flow"]
        L6 --> L7["L07 Refresh & Revoke"]
    end
    subgraph RUN["🐳 RUN A REAL ONE"]
        L8["L08 Keycloak"]
    end
    subgraph CONSUME["☁️ CONSUME PUBLIC"]
        L9["L09 GitHub OAuth2"] --> L10["L10 Google OIDC"]
    end
    subgraph HARDEN["🛡️ ATTACK & DEFEND"]
        L11["L11 Attacks"]
    end
    L7 --> L8 --> L9
    L10 --> L11 --> CAP["🏛️ CAPSTONE: PhotoVault"]

    style BUILD fill:#dcfce7,stroke:#16a34a
    style RUN fill:#dbeafe,stroke:#2563eb
    style CONSUME fill:#fef3c7,stroke:#d97706
    style HARDEN fill:#fee2e2,stroke:#dc2626
```

| Lab | Stack | Build |
|---|---|---|
| [[LABS/LAB_00_SETUP]] | — | Environment: Python, Docker, httpx, jwt CLI |
| [[LABS/LAB_01_BUILD_MINI_AS]] | 🐍 FastAPI | Your own Authorization Server (`/authorize` + `/token`) |
| [[LABS/LAB_02_AUTH_CODE_CLIENT]] | 🐍 FastAPI | A client doing the full Auth Code flow |
| [[LABS/LAB_03_PKCE]] | 🐍 FastAPI | Add PKCE (public-client / SPA style) |
| [[LABS/LAB_04_RESOURCE_SERVER]] | 🐍 FastAPI | A protected API validating tokens + scopes |
| [[LABS/LAB_05_CLIENT_CREDENTIALS]] | 🐍 FastAPI | Machine-to-machine flow |
| [[LABS/LAB_06_DEVICE_FLOW]] | 🐍 FastAPI | Device Authorization (CLI login) |
| [[LABS/LAB_07_REFRESH_AND_REVOKE]] | 🐍 FastAPI | Refresh rotation, introspection, revocation |
| [[LABS/LAB_08_KEYCLOAK]] | 🐳 Keycloak | Same flow against a real enterprise IdP |
| [[LABS/LAB_09_GITHUB_OAUTH]] | ☁️ GitHub | "Login with GitHub" (real OAuth2) |
| [[LABS/LAB_10_GOOGLE_OIDC]] | ☁️ Google | "Sign in with Google" (real OIDC) |
| [[LABS/LAB_11_ATTACKS]] | 🐍 FastAPI | CSRF, redirect manipulation, PKCE downgrade |
| [[LABS/CAPSTONE_PHOTOVAULT]] | mixed | Full delegated-access app tying it together |

---

## Time Budget

| Track | Est. Time |
|---|---|
| Theory (01–10) | ~5 hours |
| Build labs (L01–L07) | ~6 hours |
| Real-world labs (L08–L10) | ~3 hours |
| Attacks + Capstone (L11 + CAP) | ~4 hours |
| **Total** | **~18 hours** |

---

## How to Read the Diagrams

This curriculum uses three mermaid diagram types consistently:

- **`sequenceDiagram`** — for *flows over time* (who sends what to whom, in order). Every OAuth flow gets one.
- **`stateDiagram-v2`** — for *lifecycles* (a token's life: issued → active → expired → refreshed → revoked).
- **`flowchart`** — for *decisions* ("which grant do I use?") and *architecture* (box-and-arrow layouts).

---

## Prerequisites

- Comfortable with HTTP (methods, headers, status codes, redirects, query vs body).
- Basic Python; we use FastAPI + httpx (all labs pin versions in [[LABS/LAB_00_SETUP]]).
- Docker for the Keycloak lab only.

Related deep-dives you already have: [[../PLATFORM/AUTHN_AUTHZ/02_JWT_DEEP|JWT internals]], [[../PLATFORM/AUTHN_AUTHZ/05_PKCE_AND_SECURITY|PKCE & security]], [[../PLATFORM/AUTHN_AUTHZ/10_ATTACK_SURFACE|Attack surface]].
