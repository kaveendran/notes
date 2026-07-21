# Tokens Deep — JWTs, Validation, Introspection, Revocation

> **Why this exists:** [[05_OTHER_GRANTS]] and [[03_AUTHORIZATION_CODE_FLOW]] are all about *getting* a token. This note is about the token *itself* — what's inside it, and the one job the Resource Server can never get wrong: **deciding whether to trust it.** Most catastrophic OAuth bugs aren't in the flow; they're in a validation step that was skipped, so an attacker's forged token sailed through. We'll dissect a JWT byte by byte, build the validation checklist that stops forgery, and then look at the two token *shapes* — self-contained JWTs vs. opaque handles — and the trade-off between them that decides how fast you can kill a token.

Running example: **PhotoVault**. AS `http://localhost:9000`, client `http://localhost:8000`, API `http://localhost:7000`. When Alice's photos app calls the API, it presents an access token. The API's whole security posture is "can I trust this string?"

---

## JWT anatomy — three base64url parts joined by dots

A JWT is not encrypted. It is three chunks of **base64url** text, separated by `.`, that anyone can decode and read. Its security comes not from hiding the contents but from a **signature** that makes tampering detectable.

```mermaid
flowchart LR
    JWT["eyJhbGciOiJSUzI1Ni...  .  eyJpc3MiOiJodHRw...  .  SflKxwRJSMeKKF2QT4..."]

    JWT --> H["HEADER<br/>base64url(JSON)<br/>alg, kid, typ"]
    JWT --> P["PAYLOAD<br/>base64url(JSON)<br/>the claims"]
    JWT --> S["SIGNATURE<br/>base64url(bytes)<br/>signs header.payload"]

    H -.->|"tells you<br/>which key + algorithm"| S
    P -.->|"what is being<br/>protected"| S

    style H fill:#dbeafe,stroke:#2563eb
    style P fill:#dcfce7,stroke:#16a34a
    style S fill:#fce7f3,stroke:#db2777
```

Decode the three parts of a PhotoVault access token and you get:

```json
// HEADER  — how to verify this token
{
  "alg": "RS256",       // signing algorithm
  "kid": "2024-key-01", // which key in the JWKS signed it
  "typ": "at+jwt"       // this is an access token JWT (RFC 9068)
}
```

```json
// PAYLOAD — the claims (see the table below)
{
  "iss": "http://localhost:9000",
  "sub": "alice-user-id-42",
  "aud": "http://localhost:7000",
  "exp": 1751490000,
  "iat": 1751489700,
  "scope": "photos:read photos:write",
  "azp": "photovault-web"
}
```

```
SIGNATURE = RS256_sign( base64url(header) + "." + base64url(payload),  AS_private_key )
```

The signature is computed over the **first two parts**. Change a single character of the payload — bump your scope from `photos:read` to `admin` — and the signature no longer matches, because you don't have the AS's private key to re-sign it. That's the entire trust model.

### RS256 vs ES256 vs HS256 — and why asymmetric wins

The `alg` header names the algorithm. There are two families:

| alg | Family | Signs with | Verifies with | Notes |
|---|---|---|---|---|
| **HS256** | Symmetric (HMAC) | shared secret | the *same* shared secret | Verifier must hold the signing key |
| **RS256** | Asymmetric (RSA) | private key | **public** key | Verifier needs only the public key |
| **ES256** | Asymmetric (ECDSA) | private key | **public** key | Same trust model, smaller keys/signatures |

With **HS256**, the key that *verifies* a token is the same key that *signs* it. That means every Resource Server that wants to validate tokens must possess the secret that can also *mint* tokens. In a distributed system — one AS, ten microservices behind it — you've now copied a forging key into ten places. Any one compromise forges tokens for the whole fleet.

With **RS256 / ES256**, signing and verifying use *different* keys. The AS keeps the **private** key locked up and hands out only the **public** key. Every Resource Server can verify signatures, and none of them can forge a token. This is why asymmetric is the default for anything distributed: **verification is safe to distribute; signing is not.** (ES256 is RS256's leaner cousin — elliptic-curve keys are far smaller for equivalent strength; prefer it for new systems.)

---

## Standard claims — and why each one matters at validation time

Claims are just JSON fields, but each maps to a specific validation check. Skipping a check means trusting something you shouldn't.

| Claim | Meaning | Why it matters for validation |
|---|---|---|
| `iss` | Issuer — who minted the token | You must pin the *exact* expected issuer. A token from a different AS is not yours to trust. |
| `sub` | Subject — the principal (user or service account) | The stable identity your app keys off. Never assume it's human; M2M tokens put a service account here. |
| `aud` | Audience — who the token is *for* | The token must be intended for **your** API. Accepting a token minted for another service is the classic confused-deputy bug. |
| `exp` | Expiry (Unix seconds) | Reject if `now > exp`. Short expiry limits the blast radius of a leaked token. |
| `iat` | Issued-at | Freshness signal; also used to detect implausibly old tokens. |
| `nbf` | Not-before | Reject if `now < nbf`. Token isn't valid yet. |
| `jti` | JWT ID — unique token identifier | Enables a denylist / replay detection (blacklist a specific `jti`). |
| `scope` | Space-delimited granted permissions | Authorization gate: does the token carry the scope this endpoint requires? |
| `azp` | Authorized party — which client obtained it | "Who called me" for audit; distinguishes clients sharing a `sub`. |
| `client_id` | The client identifier | Same role as `azp` in many implementations; useful to log/allowlist callers. |

The mental split: **`iss` + `aud` + `exp`/`nbf` + signature** answer *"is this token real and mine and current?"* (authentication of the token). **`scope`** answers *"is the bearer allowed to do this?"* (authorization). Both must pass.

---

## The validation checklist — the one thing you cannot get wrong

Order matters, and **every** box must be checked. A token that fails any step is rejected, full stop. This is the code that runs on every request to `localhost:7000`.

```mermaid
flowchart TD
    START["Incoming: Authorization: Bearer eyJ..."] --> PARSE["Parse header, payload, signature"]
    PARSE --> ALG{"Is alg one we<br/>explicitly allow?<br/>(e.g. RS256)"}
    ALG -->|"No / 'none' / unexpected"| REJECT["🚫 REJECT"]
    ALG -->|"Yes"| KID["Read kid → fetch matching<br/>public key from JWKS"]
    KID --> SIG{"Signature valid<br/>for that key?"}
    SIG -->|"No"| REJECT
    SIG -->|"Yes"| ISS{"iss == expected AS?"}
    ISS -->|"No"| REJECT
    ISS -->|"Yes"| AUD{"aud includes<br/>THIS API?"}
    AUD -->|"No"| REJECT
    AUD -->|"Yes"| TIME{"now within<br/>nbf .. exp ?"}
    TIME -->|"No"| REJECT
    TIME -->|"Yes"| SCOPE{"Has the scope<br/>this endpoint needs?"}
    SCOPE -->|"No"| FORBID["🚫 403 insufficient_scope"]
    SCOPE -->|"Yes"| ALLOW["✅ Serve the request"]

    style REJECT fill:#fee2e2,stroke:#dc2626
    style FORBID fill:#fee2e2,stroke:#dc2626
    style ALLOW fill:#dcfce7,stroke:#16a34a
    style ALG fill:#fef3c7,stroke:#d97706
```

### Reject `alg:none` and algorithm confusion — the two forgery classics

Two attacks target the `alg` header specifically, and both are defeated by the *first* box in that flowchart:

- **`alg: none`.** The spec technically defines an "unsecured JWT" with algorithm `none` and *no signature*. If your library naively honors the header, an attacker sends `{"alg":"none"}` with any payload they like and no signature at all — instant forgery. **Never let the token's own header choose whether to verify.** Your verifier must be configured with an *allowlist* of acceptable algorithms and reject everything else.

- **Algorithm confusion (RS256 → HS256).** The nastier one. Suppose your API knows the AS's RS256 **public** key (which is, by design, public). An attacker crafts a token with header `alg: HS256` and signs it using that **public key as if it were an HMAC secret**. A careless verifier that "trusts the header" will run HMAC-SHA256 with the public key it already has — and it *matches*, because the attacker used the same key. The token is forged with public information. The fix is the same: **pin the expected algorithm out-of-band**; don't let RS256-expecting code silently accept HS256.

The rule behind both: **the caller decides the algorithm and key type, not the token.** Deep dive on JWT internals and these attacks: [[../PLATFORM/AUTHN_AUTHZ/02_JWT_DEEP]].

---

## JWKS & discovery — how the verifier finds the right key

The verifier needs the AS's public key to check RS256/ES256 signatures — but keys rotate, so it can't be hard-coded. Two well-known endpoints solve this.

**Discovery** — one document that describes the whole AS:

```http
GET /.well-known/openid-configuration HTTP/1.1
Host: localhost:9000
```

```json
{
  "issuer": "http://localhost:9000",
  "authorization_endpoint": "http://localhost:9000/authorize",
  "token_endpoint": "http://localhost:9000/token",
  "jwks_uri": "http://localhost:9000/.well-known/jwks.json",
  "introspection_endpoint": "http://localhost:9000/introspect",
  "revocation_endpoint": "http://localhost:9000/revoke"
}
```

**JWKS** (JSON Web Key Set) — the set of public keys the AS is currently signing with, each tagged with a `kid`:

```http
GET /.well-known/jwks.json HTTP/1.1
Host: localhost:9000
```

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "2024-key-01",     ← matches the token header's kid
      "use": "sig",
      "alg": "RS256",
      "n": "0vx7agoebGcQ...",   ← modulus (the public key material)
      "e": "AQAB"
    },
    {
      "kty": "RSA",
      "kid": "2024-key-02",     ← next key, published BEFORE it's used
      "use": "sig", "alg": "RS256",
      "n": "sXchYd...", "e": "AQAB"
    }
  ]
}
```

**Key rotation via `kid` is the point of all this.** When the AS rolls to a new signing key, it *publishes the new key in the JWKS first* (so verifiers can fetch it), then starts signing with it. A token's `kid` header tells the verifier exactly which JWKS entry to use — so old tokens signed with `2024-key-01` and new tokens signed with `2024-key-02` both validate during the overlap window. Verifiers cache the JWKS and refetch on a `kid` miss. This is why you must **look up the key by `kid`**, never pin a single hard-coded key.

---

## Opaque tokens + Introspection — when the token carries no claims

A JWT is **self-contained**: the API can validate it offline, with just the cached public key, no call back to the AS. Fast — but with a catch we'll get to. The alternative is an **opaque token**: a random, meaningless string that is just a *handle*. All the real state lives in the AS's database. To learn anything about it, the RS must ask the AS via **introspection (RFC 7662)**.

```http
POST /introspect HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <rs-client-credentials>

token=Xy9aB3cD7eF...opaque-handle
```

```json
{
  "active": true,                       ← the ONE field you must check first
  "sub": "alice-user-id-42",
  "scope": "photos:read photos:write",
  "aud": "http://localhost:7000",
  "exp": 1751490000,
  "client_id": "photovault-web"
}
```

If the token is expired, revoked, or unknown, the AS simply returns `{ "active": false }` and nothing else. Because the RS asks the AS *every time*, an opaque token can be **killed instantly** — the very next introspection returns `active:false`.

### The trade-off: revocation immediacy vs. network cost

This is the central decision, and it's a genuine trade-off, not a "best practice."

```mermaid
flowchart TD
    Q1{"Must a token be<br/>killable within seconds?"}
    Q1 -->|"Yes — high-stakes,<br/>logout must be instant"| OPAQUE["Opaque + Introspection<br/>(or JWT + introspection)"]
    Q1 -->|"No — short expiry<br/>is good enough"| Q2{"Is a network call to the AS<br/>on every request acceptable?"}
    Q2 -->|"No — need offline,<br/>low-latency validation"| JWT["Self-contained JWT<br/>verify locally via JWKS"]
    Q2 -->|"Yes"| OPAQUE

    OPAQUE --> C1["✅ Instant revocation<br/>❌ AS call per request<br/>❌ AS is a hot dependency"]
    JWT --> C2["✅ Offline, fast, scalable<br/>❌ Valid until exp — can't<br/>un-issue a live JWT"]

    style JWT fill:#dcfce7,stroke:#16a34a
    style OPAQUE fill:#dbeafe,stroke:#2563eb
```

| | Self-contained JWT | Opaque + Introspection |
|---|---|---|
| Validation | Local, offline (JWKS) | Network call to AS per request |
| Revocation | **Weak** — valid until `exp` | **Instant** — AS says `active:false` |
| Latency / scale | Excellent — no AS round-trip | AS becomes a per-request dependency |
| What leaks if stolen | Readable claims (not encrypted) | Nothing — it's a meaningless handle |

The pragmatic middle ground most systems land on: **short-lived JWTs** (so the revocation gap is only minutes) for high-volume API calls, and introspection (or a `jti` denylist) reserved for the moments that must be instant — password change, "log out everywhere," account compromise. You can also introspect JWTs to get the best of both when latency budget allows.

---

## Revocation — explicitly killing a token (RFC 7009)

When a user clicks "log out" or "revoke this device," the client tells the AS to invalidate the token — most importantly the **refresh token**, so no new access tokens can be minted from it.

```http
POST /revoke HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <client-credentials>

token=eyJ...RT_to_kill
&token_type_hint=refresh_token
```

```http
HTTP/1.1 200 OK
```

RFC 7009 says the endpoint returns `200 OK` even for an unknown or already-revoked token — revocation is idempotent and reveals nothing to a probing attacker. Revoking a **refresh token** is the high-value move: it stops the chain of future access tokens. Any *already-issued* JWT access token stays technically valid until its `exp` — which is exactly why you keep access-token lifetimes short, and why "log out everywhere" often pairs revocation with a `jti` denylist checked at the RS. See rotation and reuse detection in [[05_OTHER_GRANTS]] and the hands-on in [[LABS/LAB_07_REFRESH_AND_REVOKE]].

---

## Token lifetimes strategy — short access, long refresh, always rotate

The whole design is a hedge against theft. **Access tokens are short-lived** (minutes) because they're presented constantly and hard to revoke individually — a short `exp` caps the damage of a leak. **Refresh tokens are long-lived** (days/weeks) but presented rarely, stored carefully, revocable, and **rotated** on every use (so a stolen one is detectable — see reuse detection in [[05_OTHER_GRANTS]]).

```mermaid
stateDiagram-v2
    [*] --> Issued: token endpoint returns it
    Issued --> Active: client presents it, checks pass
    Active --> Active: successful API calls (within exp)
    Active --> Refreshed: access token expires,<br/>redeem refresh token
    Refreshed --> Active: new access token issued<br/>(refresh token rotated)
    Active --> Expired: now > exp
    Active --> Revoked: user logs out /<br/>POST /revoke
    Refreshed --> Revoked: reuse detected →<br/>kill whole family
    Expired --> [*]
    Revoked --> [*]
```

Read the diagram as the life of a *credential*: it's **Issued**, becomes **Active** as it's used, and leaves the graph one of three ways — it quietly **Expires** (the common, healthy path), it gets **Refreshed** into a new active token before expiring (silent renewal), or it's **Revoked** deliberately (logout) or defensively (reuse detected). A well-designed system makes the *expire* path frequent and cheap, the *refresh* path silent, and the *revoke* path instant when it matters.

---

## Check Your Understanding

1. An attacker sends PhotoVault's API a JWT with header `{"alg":"none"}` and a payload claiming `scope: "admin"`, with an empty signature. Walk through exactly which validation step stops this — and explain why a verifier that "trusts the `alg` header" is the root cause of both this attack and RS256→HS256 confusion.
2. Your API knows the AS's RS256 *public* key. Explain, mechanically, how an attacker could forge a token using only that public key if your verifier accepts HS256. What single configuration choice defeats it?
3. PhotoVault issues 5-minute JWT access tokens validated locally via JWKS. A user's laptop is stolen and they click "log out everywhere." Why is the stolen *access* token still usable for up to 5 minutes, what *does* revoking accomplish, and what two mechanisms would you add to make logout truly instant?
4. Compare self-contained JWTs and opaque-plus-introspection for a high-traffic photo API. State the concrete trade-off in one sentence each, and describe the hybrid most production systems actually deploy.
5. The AS rotates its signing key from `kid=2024-key-01` to `kid=2024-key-02`. Tokens signed with the old key are still floating around. Explain how the JWKS + `kid` mechanism lets both old and new tokens validate during the overlap, and what would break if a verifier hard-coded a single key instead of looking it up by `kid`.
