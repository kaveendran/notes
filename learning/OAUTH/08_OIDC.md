# OpenID Connect — The Identity Layer

> **The key insight:** OAuth2 tells you a user granted *permission* — it never tells you *who* that user is. OpenID Connect (OIDC) is a thin identity layer bolted on top of OAuth2 that answers "who?" It does this with one extra artifact — the **ID token** — plus a standard discovery document and a UserInfo endpoint. When you click "Login with Google," you are running OIDC. It is OAuth2 **plus** identity, not a replacement for it.

Running example: **PhotoVault**. The Authorization Server / IdP is at `http://localhost:9000`, the client (PhotoVault's web app) at `http://localhost:8000`, and the Resource Server (PhotoVault API) at `http://localhost:7000`.

---

## The Core Idea — OIDC = OAuth2 + `id_token`

After a plain OAuth2 flow you hold an **access token**. It proves Alice consented and it authorizes API calls — but it is deliberately *opaque about identity*. It doesn't reliably tell you her name, her email, or even that "Alice" is who just logged in. OAuth2 was designed for **delegated authorization**, not **authentication**.

Using OAuth2 "for login" without OIDC forces you to call each provider's bespoke profile endpoint (Google's `/userinfo`, GitHub's `/user`) — different URLs, different claim names, no guaranteed fields, no standard validation. OIDC standardizes all of it.

The trigger is a single scope: **`openid`**. Include it and the AS returns an `id_token` alongside the access token. Omit it and you're back to bare OAuth2.

```mermaid
flowchart TD
    subgraph OAUTH2["OAuth2 — authorization (what you may do)"]
        AT["Access token<br/>→ sent to the API<br/>→ carries scopes"]
    end
    subgraph ADD["OIDC adds — authentication (who you are)"]
        IDT["ID token (JWT)<br/>→ kept by the client<br/>→ carries identity claims"]
        UI["UserInfo endpoint<br/>→ fresh profile on demand"]
        DISC["Discovery document<br/>→ /.well-known/openid-configuration"]
    end
    TRIG["scope=openid"] --> IDT
    AT --> BOTH["One auth code flow<br/>issues BOTH tokens"]
    IDT --> BOTH

    style OAUTH2 fill:#dbeafe,stroke:#2563eb
    style ADD fill:#e9d5ff,stroke:#7c3aed
    style TRIG fill:#fef3c7,stroke:#d97706
```

---

## The ID Token

The ID token is a **JWT** issued to the *client*, asserting facts about the authentication event and the user. A PhotoVault ID token looks like:

```json
{
  "iss":        "http://localhost:9000",
  "sub":        "user-uuid-alice-123",
  "aud":        "photovault-web",
  "exp":        1751490000,
  "iat":        1751486400,
  "auth_time":  1751486395,
  "nonce":      "n-0S6_WzA2Mj",
  "at_hash":    "77QmUPtjPfzWtF2AnpK9RQ",
  "name":       "Alice Smith",
  "given_name": "Alice",
  "email":      "alice@example.com",
  "email_verified": true
}
```

The standard claims and why each exists:

| Claim | Meaning | Why the client checks it |
|---|---|---|
| `iss` | Issuer — the AS's identity | Must equal your configured issuer, exactly. Blocks tokens from a rogue IdP. |
| `sub` | Stable, unique user id | Your primary key for the user. Never the email (emails change). |
| `aud` | Audience — the client this token is for | Must equal *your* `client_id`. If it doesn't, the token isn't yours. |
| `exp` / `iat` | Expiry / issued-at | Reject expired tokens; sanity-check `iat` isn't in the future. |
| `nonce` | Echoes the value the client sent | Binds this token to *this* login request — replay protection. |
| `auth_time` | When the user actually authenticated | Powers step-up auth (`max_age`) — see below. |
| `at_hash` | Hash of the paired access token | Binds ID token to access token in hybrid flows. |
| profile claims | `name`, `email`, `picture`, … | Populated by the `profile` / `email` scopes ([[07_SCOPES_AND_CONSENT]]). |

The `openid` scope is required; add `profile`, `email`, `address`, `phone` to pull in the matching claim sets.

---

## Critical Distinction — ID Token vs Access Token

This is the single most important thing in OIDC, and the #1 source of production bugs. **Two tokens, two audiences, two purposes. They are not interchangeable.**

```mermaid
flowchart LR
    AS["PhotoVault AS<br/>localhost:9000"]
    AS -->|"id_token<br/>aud = photovault-web"| C["PhotoVault web app<br/>localhost:8000<br/>(the CLIENT)"]
    AS -->|"access_token<br/>aud = localhost:7000"| C
    C -->|"Bearer access_token"| RS["PhotoVault API<br/>localhost:7000<br/>(the RESOURCE SERVER)"]
    C -.->|"❌ NEVER send<br/>id_token here"| RS
    RS -.->|"❌ NEVER use access_token<br/>to identify the user"| C

    style C fill:#dbeafe,stroke:#2563eb
    style RS fill:#fce7f3,stroke:#db2777
    style AS fill:#dcfce7,stroke:#16a34a
```

| | ID Token | Access Token |
|---|---|---|
| **Answers** | *Who* logged in? | What may the bearer *do*? |
| **Audience (`aud`)** | the client (`photovault-web`) | the API (`http://localhost:7000`) |
| **Who consumes it** | the client app | the Resource Server |
| **Payload** | identity: `sub`, `name`, `email`, `auth_time` | authorization: `scope`, roles, `aud`=API |
| **Send to the API?** | **Never** | **Yes** — in the `Authorization` header |
| **Validate `nonce`?** | Yes — replay protection | No |
| **Format** | Always a JWT (defined by OIDC) | JWT *or* opaque (OAuth2 leaves it open) |

**The common bug, both directions:**

- **Sending the ID token to the API.** Developers see a JWT with the user's name in it and think "great, my API knows who the user is." But the ID token's `aud` is the *client*, not the API, and it carries no scopes. A correctly-written RS rejects it on `aud` mismatch. A carelessly-written RS accepts it and now has an *unscoped* identity assertion standing in for authorization — a privilege hole.
- **Using the access token to identify the user.** An opaque access token has no readable identity; even a JWT access token's identity claims are not guaranteed and were never meant for client-side identity. If you want "who is logged in," read the **ID token** (or call **UserInfo**).

Rule of thumb: **ID token is for the client, access token is for the API.** See [[02_ROLES_AND_TOKENS]] for the roles and [[06_TOKENS_DEEP]] for validation internals.

---

## `nonce` vs `state` — Two Different Guards

Both are random values the client generates before redirecting to `/authorize`, and both are *required*, but they defend against different attacks:

| | `state` | `nonce` |
|---|---|---|
| **Threat** | CSRF on the redirect (an attacker tricks your callback into finishing *their* login) | ID token **replay** (an old/stolen ID token re-injected) |
| **Bound to** | the browser session / callback | the specific `id_token` |
| **Checked where** | callback, before token exchange | after decoding the `id_token` |
| **How** | callback `state` must equal the value you stored | `id_token.nonce` must equal the value you stored |

```python
# before redirect
state = secrets.token_urlsafe(32)
nonce = secrets.token_urlsafe(32)
session["state"], session["nonce"] = state, nonce
# ...&state={state}&nonce={nonce} on the auth URL

# in the callback
if request.query["state"] != session["state"]:
    raise ValueError("CSRF: state mismatch")           # state guard
# ... exchange code for tokens ...
claims = verify_id_token(id_token)                       # sig, iss, aud, exp
if claims["nonce"] != session["nonce"]:
    raise ValueError("replay: nonce mismatch")           # nonce guard
```

`state` protects the *flow*; `nonce` protects the *token*. Dropping either is a real vulnerability — covered further in [[09_SECURITY_AND_ATTACKS]].

---

## Discovery — `/.well-known/openid-configuration`

Every compliant OIDC provider publishes a JSON metadata document at a well-known URL. A client library reads it *once at startup* and derives every endpoint — you only ever configure the **issuer URL**.

```
GET http://localhost:9000/.well-known/openid-configuration
```

```json
{
  "issuer":                          "http://localhost:9000",
  "authorization_endpoint":          "http://localhost:9000/authorize",
  "token_endpoint":                  "http://localhost:9000/token",
  "userinfo_endpoint":               "http://localhost:9000/userinfo",
  "jwks_uri":                        "http://localhost:9000/jwks.json",
  "end_session_endpoint":            "http://localhost:9000/logout",
  "scopes_supported":                ["openid", "profile", "email", "photos:read", "photos:write"],
  "response_types_supported":        ["code"],
  "grant_types_supported":           ["authorization_code", "refresh_token"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "code_challenge_methods_supported": ["S256"]
}
```

The load-bearing fields:

- `issuer` — the exact string you validate every ID token's `iss` against.
- `authorization_endpoint`, `token_endpoint` — where the auth code flow happens.
- `userinfo_endpoint` — profile on demand (below).
- `jwks_uri` — the public signing keys; your library fetches these to **verify ID token signatures** and caches them, honoring key rotation via `kid`.
- `scopes_supported`, `response_types_supported` — what this provider actually offers, so you fail fast on unsupported requests.

This is why "point my app at Google" is one config line: the discovery doc supplies the rest.

---

## UserInfo Endpoint

The ID token's identity claims are a *snapshot from login time* — they can go stale. When you need **fresh** profile data, call UserInfo with the **access token** (not the ID token):

```
GET http://localhost:9000/userinfo
Authorization: Bearer <access_token>

200 OK
{
  "sub":   "user-uuid-alice-123",
  "name":  "Alice Smith",
  "email": "alice@example.com",
  "email_verified": true,
  "picture": "http://localhost:9000/avatars/alice.png"
}
```

- Use **ID token claims** for the immediate post-login display (no round trip).
- Use **UserInfo** for profile pages or anywhere freshness matters.
- Don't call it on every API request — it's a round trip to the IdP. Cache it.
- The returned `sub` **must** match the ID token's `sub`; if it doesn't, treat the token as suspect.

---

## The OIDC Authorization Code Flow

Here is the full flow, issuing **both** tokens and showing exactly what the client validates on the ID token.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as "Alice (browser)"
    participant C as "PhotoVault web<br/>localhost:8000"
    participant AS as "PhotoVault IdP<br/>localhost:9000"
    participant RS as "PhotoVault API<br/>localhost:7000"

    Alice->>C: Click "Log in"
    Note over C: generate state + nonce + PKCE
    C->>AS: redirect /authorize<br/>scope=openid profile email photos:read<br/>state, nonce, code_challenge
    AS->>Alice: login + consent
    Alice->>AS: authenticate & approve
    AS->>C: redirect /callback?code=abc&state=xyz
    Note over C: verify state == stored
    C->>AS: POST /token (code + PKCE verifier)
    AS->>C: id_token + access_token
    Note over C: Validate ID TOKEN:<br/>1 signature via jwks_uri<br/>2 iss == localhost:9000<br/>3 aud == photovault-web<br/>4 exp not passed<br/>5 nonce == stored
    Note over C: Alice is now logged in.<br/>Store access_token for API calls.
    C->>RS: GET /photos<br/>Authorization: Bearer access_token
    Note over RS: validate access_token:<br/>sig, exp, iss, aud==localhost:7000, scope
    RS->>C: 200 photos
    C->>Alice: render gallery
```

Steps 12's five checks are the mandatory ID-token validation. Skip any one and you have a hole: skip signature → forged tokens; skip `iss` → tokens from a rogue IdP; skip `aud` → another app's token; skip `exp` → replay of stale tokens; skip `nonce` → replay of intercepted tokens. This is the same code you'll write in [[LABS/LAB_10_GOOGLE_OIDC]].

---

## SSO & Logout (Brief)

**Single Sign-On** falls out of OIDC naturally: the IdP keeps its *own* session (a cookie on `localhost:9000`). Once Alice has logged in to one PhotoVault app, a second app's redirect to `/authorize` finds that live IdP session and comes straight back with a code — no re-login.

Logout is harder, because there are *two* session layers: the IdP session and each app's local session. Three patterns:

```mermaid
flowchart TD
    LO["Alice clicks logout in App A"] --> RP["RP-initiated logout<br/>redirect to end_session_endpoint<br/>+ id_token_hint + post_logout_redirect_uri"]
    RP --> KILL["IdP destroys its SSO session"]
    KILL --> FC["Front-channel logout<br/>hidden iframes hit each app's<br/>logout URL in the browser"]
    KILL --> BC["Back-channel logout<br/>IdP POSTs a signed logout_token<br/>(with sid) server-to-server"]
    FC --> RISK["⚠ iframes blocked by CSP /<br/>X-Frame-Options → may silently fail"]
    BC --> OK["✔ reliable, no browser needed"]

    style RP fill:#dbeafe,stroke:#2563eb
    style FC fill:#fef3c7,stroke:#d97706
    style BC fill:#dcfce7,stroke:#16a34a
    style RISK fill:#fee2e2,stroke:#dc2626
```

- **RP-initiated logout** — the app redirects to the IdP's `end_session_endpoint`, passing `id_token_hint` (so the IdP knows which session) and `post_logout_redirect_uri` (where to land after).
- **Front-channel logout** — the IdP loads each participating app's logout URL in a hidden iframe so they can clear local sessions. Simple, but iframes get blocked by CSP / `X-Frame-Options`, so it can fail silently.
- **Back-channel logout** — the IdP sends a signed `logout_token` (a JWT carrying `sid`) directly to each app's server-side endpoint. More moving parts, but reliable because it doesn't depend on the browser.

---

## "Login with Google" — Mapped to These Concepts

Everything above *is* "Sign in with Google," just with Google as the IdP:

| PhotoVault concept | "Login with Google" reality |
|---|---|
| Authorization Server / IdP | `accounts.google.com` |
| Discovery doc | `https://accounts.google.com/.well-known/openid-configuration` |
| `scope=openid profile email` | the checkboxes on Google's consent screen |
| `id_token` (JWT) | Google's ID token — your app reads `email`, `sub`, `name` |
| `sub` | Google's stable per-user id (your DB key) |
| ID token validation | verify signature via Google's `jwks_uri`, then `iss`, `aud`=your client_id, `exp`, `nonce` |
| access token → UserInfo / APIs | call Google APIs (Drive, Calendar) *if* you requested their scopes |

The mistake to avoid, restated for Google: **don't send Google's ID token to your own backend API as an authorization credential, and don't treat a Google access token as proof of identity.** Read identity from the validated ID token; authorize API calls with the access token. You build this end to end in [[LABS/LAB_10_GOOGLE_OIDC]].

---

## Check Your Understanding

1. Your API (`localhost:7000`) receives a request whose `Authorization: Bearer` header contains a valid, unexpired JWT — but it's an *ID token* (`aud = photovault-web`). What should the API do, exactly which claim tips you off, and why is accepting it dangerous even though the JWT signature is valid?

2. A teammate proposes "we don't need the access token — the ID token already has the user's `sub` and `email`, so let's just send that to the API for every request." Give two concrete reasons this is wrong.

3. Explain the difference between `nonce` and `state`. For each, name the attack it stops and the exact point in the flow where the client checks it. What happens to security if you implement `state` but forget `nonce`?

4. You configure a new OIDC provider by giving your library only its issuer URL, and everything works. Walk through how the library learned the `token_endpoint` and how it verifies ID token signatures — which discovery field powers each?

5. Alice is logged into PhotoVault-Web and PhotoVault-Print (same IdP, same browser). She clicks logout in PhotoVault-Web, which does RP-initiated logout. PhotoVault-Print only implements front-channel logout, and Alice's browser blocks third-party iframes. What is the state of her PhotoVault-Print session afterward, and which logout mechanism would have reliably fixed it?
