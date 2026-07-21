# Authentication vs Authorization — Foundations

> **The single most common mistake in auth system design:** treating AuthN and AuthZ as one thing. They are two separate concerns with separate mechanisms, separate failure modes, and separate codepaths. Conflating them produces systems that are either too open or too closed — and hard to reason about when something goes wrong.

---

## Precise Definitions

**Authentication (AuthN):** The process of verifying that an entity is who it claims to be.
- Input: a credential (password, token, certificate, biometric)
- Output: a verified identity (or rejection)
- Question: **Who are you?**
- Success = "I have verified that this is Alice with sub=uuid-123"

**Authorization (AuthZ):** The process of determining what an authenticated identity is permitted to do.
- Input: a verified identity + a requested action + a target resource
- Output: permit or deny
- Question: **What can you do?**
- Success = "Alice (uuid-123) is permitted to read genome_seq_001"

These run in sequence. AuthZ without AuthN is meaningless — you're deciding permissions for an unverified identity. AuthN without AuthZ is incomplete — you know who someone is but haven't decided what they're allowed to do.

---

## Why Conflation Causes Security Bugs

### Bug 1: Using AuthN tokens as AuthZ proof

```python
# WRONG: "has a valid token" = "has permission"
@app.get("/genome/{genome_id}")
async def get_genome(token: str = Depends(oauth2_scheme)):
    # Validates the token is real and not expired
    user = validate_jwt(token)
    # Immediately returns data — never checks if user can see THIS genome
    return db.get_genome(genome_id)
```

This is Broken Object Level Authorization (BOLA/IDOR) — OWASP API Top 10 #1. The user authenticated successfully (AuthN passed) but no authorization check was performed for the specific resource.

```python
# CORRECT: AuthN then AuthZ
@app.get("/genome/{genome_id}")
async def get_genome(genome_id: str, user: TokenData = Depends(get_current_user)):
    genome = db.get_genome(genome_id)
    if genome is None:
        raise HTTPException(404)
    # AuthZ: does this user own this genome OR have approved consent?
    if genome.patient_id != user.sub and not has_consent(user.sub, genome_id):
        raise HTTPException(403)
    return genome
```

### Bug 2: Putting authorization logic in the login flow

```python
# WRONG: checking role during authentication
@app.post("/login")
async def login(credentials: Credentials):
    user = authenticate(credentials)        # AuthN
    if user.role != "admin":
        raise HTTPException(403, "Not an admin")  # AuthZ in the wrong place
    return issue_token(user)
```

This prevents non-admins from ever getting a token — they can't even authenticate to access their own non-admin resources. AuthN should always succeed or fail based purely on credential validity. AuthZ happens per request, per resource.

### Bug 3: Role check as a substitute for resource-level authz

```python
# WRONG: role check replaces resource ownership check
@app.get("/genome/{genome_id}")
async def get_genome(genome_id: str, user: TokenData = Depends(require_role("researcher"))):
    return db.get_genome(genome_id)  # Any researcher can read any genome
```

Having the `researcher` role doesn't mean you can read every genome. You still need to check: does this researcher have consent for THIS genome from THIS patient?

---

## Historical Evolution of Auth Systems

Each generation solved the failures of the previous one:

### Generation 1: Password Files (1970s–1980s)

```
/etc/passwd:
alice:$1$salt$hash:1000:1000:Alice:/home/alice:/bin/bash
```

- AuthN: compare hash of submitted password to stored hash
- AuthZ: Unix file permissions (owner/group/other × read/write/execute)
- Failure: passwords stored in plaintext initially, then weak hashes; single-server model; no delegation

### Generation 2: Session Cookies (1990s–2000s)

```
POST /login → server validates password → creates server-side session
Set-Cookie: SESSIONID=abc123; HttpOnly; Secure
GET /genome/1 → server looks up session → retrieves user context → checks permission
```

- AuthN: password → session token
- AuthZ: server-side, server has full user context in session
- Failure: sessions don't scale horizontally (sticky sessions or shared cache); no inter-service auth; CSRF

### Generation 3: JWT / Token-based (2010s)

```
POST /login → Keycloak validates credential → issues signed JWT
Authorization: Bearer eyJhbG...
GET /genome/1 → server validates JWT signature → reads claims → makes authz decision
```

- AuthN: password/social/federated → JWT
- AuthZ: claims in the JWT (roles, attributes) — stateless validation
- Failure: token revocation is hard (stateless = can't easily invalidate); tokens can be large; requires key management

### Generation 4: Federated Identity + Delegated Authorization (2010s–now)

```
User logs in with university SAML IdP → Keycloak receives SAML assertion → 
issues OIDC tokens → user accesses multiple apps with one login (SSO) → 
apps validate tokens against Keycloak's JWKS
```

- AuthN: delegate to specialist IdP (Keycloak, Okta, Azure AD)
- AuthZ: centralized policy engine (Keycloak Authorization Services, OPA)
- Emerging failure: complex policy sprawl, consent fatigue, token proliferation

### Generation 5: Zero Trust + Continuous Evaluation (now)

- AuthN: every request authenticated, not just at login (short token lifetime)
- AuthZ: evaluated continuously against device posture + identity + context
- Tokens bound to requesting key (DPoP) or mutual TLS certificate

---

## The Identity Lifecycle

```
ENROLLMENT ──► CREDENTIAL ISSUANCE ──► AUTHENTICATION ──► SESSION ──► AUTHORIZATION ──► REVOCATION
     │                  │                    │               │              │                │
  Register user      Set password        Verify cred     Issue token   Check each req    Expire/disable
  Store attributes   Configure MFA       Run auth flow   Track session  per resource      token/session
  Link IdP           Issue WebAuthn      Evaluate risks  Expiry clock   Per action        Invalidate
```

**Where things go wrong:**
- Enrollment: weak identity verification → attacker registers as someone else
- Credential issuance: weak passwords allowed, no MFA enforced
- Authentication: no rate limiting → brute force
- Session: infinite sessions → stolen session valid forever
- Authorization: IDOR, privilege escalation, missing resource-level checks
- Revocation: no way to invalidate stateless JWTs → compromised accounts remain active

---

## Vocabulary — Used Precisely

| Term | Definition |
|---|---|
| **Principal** | The entity being authenticated (user, service, device) |
| **Subject** | The authenticated principal within a security context (JWT `sub` claim) |
| **Identity** | The collection of attributes that identify a principal (name, email, role, institution) |
| **Credential** | What the principal presents to prove identity (password, private key, biometric) |
| **Claim** | A stated assertion about a subject (e.g., "sub=uuid-123", "role=researcher") |
| **Token** | A data structure carrying claims, signed by an authority |
| **Session** | A period of authenticated access, represented server-side or as a token |
| **Resource** | The thing being accessed (API endpoint, file, genome record) |
| **Action** | The operation requested (read, write, delete, share) |
| **Policy** | A rule that maps (subject + action + resource + context) → permit/deny |

---

## The Auth Decision Point: Where In Your Stack?

This is an architectural decision with significant implications:

### Option A: At the API Gateway

```
Client → [API Gateway: validates JWT, enforces coarse-grained policy] → Microservice
```

Pros: single enforcement point, all services protected automatically
Cons: can only enforce coarse-grained rules (can the caller use this API at all?), can't enforce per-resource rules (can this caller access genome_id=123 specifically?)
Use for: rate limiting, basic role checks, bot protection

### Option B: In a Middleware Layer

```
Client → [FastAPI middleware: validates JWT per request] → Route handler → [Route handler: per-resource authz]
```

Pros: JWT validation is automatic; per-resource checks are manual but possible
Cons: developers must remember to add per-resource checks (they forget → IDOR)
Use for: JWT validation; role-level checks

### Option C: At the Resource Server (UMA)

```
Client → [Resource Server: no permission] → [Keycloak: evaluate policy] → [RPT issued] → [Resource Server: permit]
```

Pros: centralized policy, resource owners control access (patient consent model)
Cons: complexity, latency for each authorization request
Use for: UMA consent flows, fine-grained access where resource owners are not system admins

### Option D: In a Policy Engine (OPA, Casbin)

```
Client → [Service: calls OPA for every request] → [OPA: evaluates Rego policy] → permit/deny
```

Pros: policies as code, testable, language-agnostic
Cons: network call per request (mitigated by local OPA agent), policy complexity
Use for: complex ABAC where policies change frequently

**The correct answer: layered.** Gateway for coarse checks, middleware for JWT validation, route handler for per-resource ownership checks, policy engine for complex attribute-based decisions.

---

## Centralized vs Decentralized Auth

| | Centralized (Keycloak) | Decentralized (each service owns auth) |
|---|---|---|
| Consistency | Single policy, enforced everywhere | Policies drift across services |
| SSO | Built in | Each service needs its own session |
| Revocation | Centralized session invalidation | Each service must be notified |
| Complexity | High upfront (run Keycloak) | Low upfront, high total (N auth systems) |
| Single point of failure | Yes (mitigated by HA clustering) | No (but every service is its own risk) |
| Audit trail | Complete, centralized log | Fragmented across services |

**Rule of thumb:** if you have more than 2 services, centralize. The operational cost of running Keycloak is far less than the security cost of inconsistent auth implementations.

---

## How Keycloak Fits: Two Roles in One

Keycloak wears two hats simultaneously:

**Identity Provider (IdP):**
- Authenticates users (verifies who they are)
- Manages user database, credentials, MFA
- Issues identity claims (ID token)
- Federates external IdPs (university LDAP, hospital SAML, GitHub)

**Authorization Server (AS):**
- Issues access tokens (JWT) scoped for specific resources
- Manages OAuth2/OIDC flows
- Hosts the Authorization Services (UMA, policies, permissions)
- Validates resource access at the policy level

```
┌────────────────────────────────────────┐
│            KEYCLOAK                    │
│                                        │
│  ┌──────────────┐  ┌────────────────┐  │
│  │ IdP role     │  │ AS role        │  │
│  │              │  │                │  │
│  │ Authenticates│  │ Issues tokens  │  │
│  │ Manages users│  │ Manages scopes │  │
│  │ Runs flows   │  │ Enforces UMA   │  │
│  │ Federates    │  │ Hosts JWKS     │  │
│  └──────────────┘  └────────────────┘  │
└────────────────────────────────────────┘
         ↑ delegates auth to     ↑ validates tokens from
    Your Applications          Your APIs
```

Your applications never implement either role. They delegate to Keycloak.

---

## The 4 Questions Every Auth System Must Answer

1. **Who initiated the request?** — Is there a valid identity assertion? (JWT present, signature valid, not expired)
2. **Is the credential valid?** — Was it issued by a trusted authority? Is the signature correct? Has it been revoked?
3. **Has the authorization expired?** — Is `exp` in the future? Is the session still active?
4. **Is this identity permitted to perform this action on this resource?** — Role check, ABAC policy, resource ownership, consent

If your system cannot answer all 4 for every request, it has an authorization gap.

---

## Check Your Understanding

1. A user has a valid Keycloak JWT. Is this sufficient to grant them access to any endpoint in your API? Explain why or why not.
2. You have an endpoint `DELETE /studies/{id}`. A user calls it with a valid JWT containing the `researcher` role. What checks should happen before you delete anything?
3. What is the difference between a session and a token? When would you use each, and what are the failure modes of each?
4. Your API gateway validates the JWT and checks that the caller has the `researcher` role. A researcher calls `GET /genome/abc123` — is this sufficient authorization? What's missing?
5. Keycloak is both an IdP and an Authorization Server. Describe a scenario where these two roles produce different answers to the same request.
