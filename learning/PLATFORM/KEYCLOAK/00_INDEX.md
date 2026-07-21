# Keycloak — Ruthless Learning Plan

Keycloak is an open-source Identity and Access Management (IAM) server. It handles authentication and authorization so your applications don't have to. Learn it once, stop reinventing auth in every project.

---

## Study Order

```
01_FUNDAMENTALS           Core concepts: realm, client, user, role, group, token, session
02_OIDC_AND_OAUTH2        The protocols Keycloak speaks: flows, endpoints, tokens
03_REALMS_AND_CLIENTS     Configure the auth server and register your apps
04_USERS_ROLES_GROUPS     Identity model: who can do what
05_AUTH_FLOWS             Login experiences: MFA, passwordless, step-up, required actions
06_FEDERATION             Delegate to Google/GitHub/LDAP/SAML — external identity sources
07_AUTHORIZATION          Fine-grained access: policies, resources, permissions
08_HANDS_ON               End-to-end: Docker setup → realm → client → JWT → protect API
```

---

## Time Budget

| File | Minutes |
|---|---|
| 01 Fundamentals | 15 |
| 02 OIDC and OAuth2 | 20 |
| 03 Realms and Clients | 20 |
| 04 Users Roles Groups | 15 |
| 05 Auth Flows | 20 |
| 06 Federation | 15 |
| 07 Authorization Services | 20 |
| 08 Hands-On | 25 |
| **Total** | **~2.5 hrs** |

---

## The One-Diagram Mental Model

```
┌──────────────────────────────────────────────────────┐
│                    REALM                             │
│  (isolated namespace — one per app domain/tenant)    │
│                                                      │
│  ┌─────────┐   logs into   ┌──────────┐             │
│  │  USER   │ ─────────────►│ SESSION  │             │
│  └─────────┘               └──────────┘             │
│       │                          │                   │
│  has roles/groups            issues tokens           │
│       │                          │                   │
│  ┌─────────┐               ┌──────────────┐         │
│  │  ROLE   │               │ ACCESS TOKEN │          │
│  │  GROUP  │               │  ID TOKEN    │          │
│  └─────────┘               │ REFRESH TOKEN│          │
│                             └──────────────┘         │
│  ┌─────────────────────────────────────────┐         │
│  │              CLIENT                     │         │
│  │  (your app — registered here)           │         │
│  │  type: public | confidential            │         │
│  │  flows: authorization code | PKCE | ... │         │
│  │  scopes, protocol mappers               │         │
│  └─────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────┘
```

---

## Concepts Cheatsheet

```
Realm              Isolated tenant. Users, clients, roles all belong to one realm.
Client             Your app registered in Keycloak. Gets tokens on behalf of users.
Public client      SPA/mobile — no client secret (can't keep secrets)
Confidential client Server-side app — has client secret, used in server-to-server
Bearer-only        Microservice that only VALIDATES tokens, never initiates login
User               A person or system that authenticates
Role               A permission category (admin, editor, viewer)
Group              A collection of users. Members inherit the group's roles.
Client scope       Reusable bundle of claims/mappers attached to clients
Protocol mapper    Adds custom claims to the token (e.g., add user.department)
Access token       JWT that proves authorization — sent in Authorization header
ID token           JWT with user info — for the CLIENT's use only
Refresh token      Opaque token to get new access tokens without re-login
Session            Server-side record of an active login
Authentication flow The steps a user goes through to log in (can add MFA, etc.)
Required action    Something a user MUST do before access (change password, verify email)
Identity provider  External auth source Keycloak delegates to (Google, GitHub, SAML IdP)
User federation    Sync users from external directory (LDAP, Active Directory)
```

---

## Key URLs (default local setup)

```
Admin Console:    http://localhost:8080/admin
Account Console:  http://localhost:8080/realms/{realm}/account
Discovery URL:    http://localhost:8080/realms/{realm}/.well-known/openid-configuration
Token endpoint:   http://localhost:8080/realms/{realm}/protocol/openid-connect/token
Auth endpoint:    http://localhost:8080/realms/{realm}/protocol/openid-connect/auth
JWKS:             http://localhost:8080/realms/{realm}/protocol/openid-connect/certs
Userinfo:         http://localhost:8080/realms/{realm}/protocol/openid-connect/userinfo
Introspect:       http://localhost:8080/realms/{realm}/protocol/openid-connect/token/introspect
Logout:           http://localhost:8080/realms/{realm}/protocol/openid-connect/logout
```
