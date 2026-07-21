# OAuth 2.1 & Production Patterns

> **Why this file exists:** OAuth 2.0 (RFC 6749, 2012) was a *framework* — a menu of options, several of which turned out to be footguns. A decade of breaches produced a pile of security errata (the BCP, PKCE, PAR, DPoP, mix-up defenses). OAuth 2.1 is the cleanup: it takes RFC 6749, deletes the dangerous options, folds in the mandatory security practices, and hands you **one coherent baseline you can build to without memorizing a decade of "actually, don't do that."** This file covers what 2.1 changes, then the production questions the spec doesn't answer for you: *where do tokens live, how long do they last, and how do you log a user out of a stateless system?* Grounded in **PhotoVault** — Client `http://localhost:8000`, AS `http://localhost:9000`, RS `http://localhost:7000`.

---

## What OAuth 2.1 Is

OAuth 2.1 is not a new protocol — it's a **consolidation**. It merges RFC 6749 + RFC 7636 (PKCE) + the Security BCP (RFC 9700) + related errata into a single document, and in doing so *removes* the insecure grants entirely so nobody can accidentally reach for them.

```mermaid
flowchart LR
    subgraph OLD["OAuth 2.0 — a framework of options"]
        A["RFC 6749 core"]
        B["+ PKCE (7636)"]
        C["+ Security BCP (9700)"]
        D["+ errata, drafts..."]
    end
    OLD ==>|"consolidate &<br/>remove footguns"| NEW["OAuth 2.1<br/>one secure baseline"]

    style OLD fill:#fee2e2,stroke:#dc2626
    style NEW fill:#dcfce7,stroke:#16a34a
```

### 2.0 vs 2.1 — what actually changed

| Concern | OAuth 2.0 (as commonly deployed) | OAuth 2.1 |
|---|---|---|
| **PKCE** | Optional; expected mainly for public clients | **Mandatory for ALL clients** using the authorization code flow (public *and* confidential) |
| **Implicit flow** (`response_type=token`) | Allowed | **Removed** — tokens must never come back in the front-channel fragment |
| **ROPC** (password grant) | Allowed | **Removed** — apps must never handle the user's password |
| **`redirect_uri` matching** | Spec permitted some flexibility; loose matching common | **Exact string matching required** — no wildcards, no prefix/subdomain |
| **Bearer token in query string** | Discouraged | **Forbidden** — tokens go in the `Authorization` header only |
| **Refresh tokens (public clients)** | Often static and long-lived | Must be **sender-constrained OR rotated** with reuse detection |

The through-line: **the front channel may never carry a token, and the authorization code must always be proof-bound.** Everything a 2.0 attacker relied on (implicit-flow token leakage, unprotected codes, wildcard redirects, password grants) is simply gone. The full catalog of the attacks these rules defend against is in [[09_SECURITY_AND_ATTACKS]].

---

## Where to Store Tokens

This is the single most consequential production decision, and it depends entirely on **client type**. The wrong answer here re-opens the token-leakage and XSS attacks from [[09_SECURITY_AND_ATTACKS]].

```mermaid
flowchart TD
    START["What kind of client?"]
    START --> Q1{"Runs in the<br/>browser (SPA)?"}
    Q1 -->|"Yes"| BFF["BFF pattern:<br/>tokens in server-side<br/>httpOnly session.<br/>Browser holds only<br/>a session cookie."]
    Q1 -->|"No"| Q2{"Native / mobile<br/>app?"}
    Q2 -->|"Yes"| MOBILE["OS secure storage<br/>(Keychain / Keystore)<br/>+ PKCE"]
    Q2 -->|"No"| Q3{"Server-rendered<br/>web app with a<br/>backend?"}
    Q3 -->|"Yes"| SERVER["Server-side session;<br/>tokens never reach<br/>the browser"]
    Q3 -->|"No (M2M)"| M2M["Client credentials;<br/>secret in a vault /<br/>secret manager"]

    NEVER["❌ NEVER:<br/>refresh tokens in<br/>localStorage / sessionStorage"]

    style BFF fill:#dcfce7,stroke:#16a34a
    style MOBILE fill:#dbeafe,stroke:#2563eb
    style SERVER fill:#fef3c7,stroke:#d97706
    style M2M fill:#e9d5ff,stroke:#7c3aed
    style NEVER fill:#fee2e2,stroke:#dc2626
```

### SPA → Backend-For-Frontend (BFF)

The BFF pattern is the current best practice for browser apps. Instead of the SPA holding tokens, a **thin server component that you own** (the BFF, same origin as the SPA) runs the OAuth flow, holds the access and refresh tokens **server-side**, and exposes the browser only a normal **httpOnly, Secure, SameSite session cookie**. The browser never sees a token, so there is nothing for XSS to steal from `localStorage`, and refresh tokens never touch client-side JavaScript. The BFF proxies API calls, attaching the real access token server-side.

```mermaid
sequenceDiagram
    autonumber
    participant Browser as "Browser (SPA)<br/>localhost:8000"
    participant BFF as "BFF (you own)<br/>localhost:8000/api"
    participant AS as "Auth Server<br/>localhost:9000"
    participant RS as "Resource Server<br/>localhost:7000"

    Browser->>BFF: GET /login
    BFF->>BFF: generate state + PKCE verifier<br/>(server-side session)
    BFF->>Browser: 302 to AS /authorize (S256)
    Browser->>AS: authenticate + consent
    AS->>Browser: 302 /callback?code&state
    Browser->>BFF: GET /callback?code&state
    BFF->>AS: POST /token (code + verifier + secret)
    AS-->>BFF: access_token + refresh_token
    Note over BFF: Tokens stored server-side.<br/>Browser gets ONLY an<br/>httpOnly session cookie.
    BFF-->>Browser: Set-Cookie: session=... (httpOnly, Secure, SameSite)

    Note over Browser,RS: Later API call
    Browser->>BFF: GET /api/albums (cookie only)
    BFF->>RS: GET /albums<br/>Authorization: Bearer (real token)
    RS-->>BFF: 200 albums
    BFF-->>Browser: 200 albums (no token ever exposed)
```

### Mobile → OS secure storage + PKCE

Native apps are public clients (no secret can be safely shipped in a binary). Use PKCE for the code flow and store the resulting tokens in **OS-backed secure storage** — iOS **Keychain**, Android **Keystore** — which is hardware-isolated and per-app. Use the system authentication browser (ASWebAuthenticationSession / Custom Tabs), never an embedded WebView, so credentials aren't exposed to the app.

### Server web app → server session

A traditional server-rendered app with its own backend is the easy case: run the confidential-client code flow, keep tokens in the **server-side session**, and the browser holds only the session cookie. Same principle as the BFF — tokens stay off the client.

### The non-negotiable

**Never put refresh tokens in `localStorage` or `sessionStorage`.** They are readable by any JavaScript on the origin, they are long-lived, and they mint fresh access tokens — the worst possible thing to leave exposed to XSS.

---

## Token Lifetime & Rotation Strategy

Lifetimes are a blast-radius knob. Short access tokens limit how long a leaked token is useful; refresh tokens buy UX (no constant re-login) at the cost of being a longer-lived secret — which rotation then contains.

| Token | Typical production lifetime | Rationale |
|---|---|---|
| Access token | 5–15 minutes | Small replay window if leaked; validated statelessly by the RS |
| Refresh token | Hours to days, **rotating** | Rotates on every use; reuse trips revocation of the whole family |
| ID token | Minutes (consumed once at login) | Only proves authentication at login; not a bearer credential for APIs |

**Rotation with reuse detection** (mandatory for public clients in 2.1): every refresh returns a *new* refresh token and retires the old one. If a retired token is ever replayed, the AS revokes the entire family and forces re-auth — this is how you contain a stolen refresh token. Mechanics and the reuse-detection sequence are in [[06_TOKENS_DEEP]] and [[09_SECURITY_AND_ATTACKS]].

---

## Logout Is Genuinely Hard

In session-based auth, logout is trivial: delete the server session. In **token-based** auth it is not, and pretending otherwise ships security bugs. The core problem:

> **A signed, self-contained access token remains valid until its `exp` — the Authorization Server has no way to "un-issue" it.** Deleting it from the client just means the client stops sending it; a *copy* still works at the Resource Server until it expires.

So "logout" is really several distinct operations, and you usually need more than one:

```mermaid
flowchart TD
    LOGOUT["User clicks 'Log out'"]
    LOGOUT --> L1["Clear local session /<br/>cookie (client stops<br/>sending the token)"]
    LOGOUT --> L2["RP-initiated logout:<br/>redirect to AS end_session<br/>endpoint → end AS SSO session"]
    LOGOUT --> L3["Revoke refresh token<br/>(RFC 7009) → no new<br/>access tokens can be minted"]
    LOGOUT --> L4["Back-channel logout:<br/>AS notifies other RPs<br/>in the SSO session"]

    GAP["⚠️ Still valid until exp:<br/>any already-issued<br/>access token"]
    L1 -.->|"does not solve"| GAP

    style LOGOUT fill:#dbeafe,stroke:#2563eb
    style GAP fill:#fee2e2,stroke:#dc2626
    style L3 fill:#dcfce7,stroke:#16a34a
```

- **RP-initiated logout (OIDC):** the app (Relying Party) redirects the user to the AS's `end_session_endpoint` to terminate the **SSO session** at the AS, so the next login actually re-prompts instead of silently re-issuing.
- **Back-channel logout (OIDC):** the AS sends server-to-server logout tokens to every other app in the same SSO session, so logging out of one truly logs you out of all — without relying on the browser.
- **Token revocation (RFC 7009):** revoke the **refresh token** at the AS. This is what actually stops the bleeding — it can't reverse an outstanding access token, but it prevents new ones.

The practical reconciliation: **short access-token lifetimes are what make logout tolerable.** Revoke the refresh token immediately; accept that any live access token dies within minutes. If you need instant hard revocation of access tokens too, you must move to **token introspection** (opaque/reference tokens the RS checks against the AS on every call — see [[06_TOKENS_DEEP]]), trading statelessness for immediacy.

---

## Gateways & Token Exchange (RFC 8693)

In a microservice mesh, PhotoVault's API gateway holds a user's token but the *thumbnail service* needs to call the *storage service* on the user's behalf — with a token that has the right audience and reduced scope, still carrying the user's identity. **OAuth 2.0 Token Exchange (RFC 8693)** is the standard for this delegation: a service presents an incoming token to the AS and receives a *new* token minted for the downstream audience, optionally down-scoped and marked with `act` (actor) / `may_act` claims that preserve "service X acting for user Y." This keeps every hop audience-restricted (no over-broad token replayed across services — see the `aud` discussion in [[09_SECURITY_AND_ATTACKS]]) and gives you an auditable delegation chain instead of one god-token passed everywhere.

---

## Observability

You cannot investigate an incident you didn't log, and you must **never log the token itself.** Log the *identity-bearing claims* for every token-authorized action so you can answer "who did what, via which app, with which token":

- **`sub`** — the subject (which user/principal acted).
- **`azp`** (authorized party) / `client_id` — which application made the call. Distinguishes "Alice via PhotoVault web" from "Alice via a third-party app."
- **`jti`** — the token's unique ID. Lets you trace a specific token's whole usage trail and pin down exactly which token was replayed or leaked.

Pair these with request method, path (no query string — it may hold secrets), status, and source IP. Decode claims for logging **without treating the decode as validation**. This audit trail is also what lets refresh-token reuse detection and anomaly detection work at all.

---

## Production Pitfalls Checklist

- [ ] **PKCE on every code flow** — including confidential/server clients (2.1 requires it).
- [ ] **Implicit and ROPC disabled** at the AS — not just unused, actively turned off.
- [ ] **Exact-match `redirect_uri`** — no wildcards, no prefix or subdomain matching.
- [ ] **No tokens in URLs** — `Authorization: Bearer` header only; nothing in query strings or fragments.
- [ ] **Tokens off the browser** — httpOnly cookies or a BFF; refresh tokens *never* in `localStorage`.
- [ ] **Short access-token lifetime** (5–15 min) with **rotating refresh tokens + reuse detection**.
- [ ] **Every RS validates `aud`, `iss`, `exp`, and signature** with a pinned algorithm allowlist (no `alg:none`, no RS256→HS256 confusion — see [[../PLATFORM/AUTHN_AUTHZ/10_ATTACK_SURFACE]]).
- [ ] **Refresh-token revocation wired to logout** — deleting the cookie is not logout.
- [ ] **`state` verified on every callback** and **`nonce` verified on every OIDC `id_token`**.
- [ ] **Security headers set** — `Referrer-Policy`, `HSTS`, a strict `CSP`, and CORS restricted to exact origins.
- [ ] **Audit logging of `sub` / `azp` / `jti`** — and confirm the raw token is never written to any log or trace.
- [ ] **Consent scoped least-privilege** with admin-consent policies for sensitive scopes (see [[../PLATFORM/AUTHN_AUTHZ/09_ZERO_TRUST]]).
- [ ] **Attacks rehearsed** — actually run the [[LABS/LAB_11_ATTACKS]] suite against your own deployment before you trust it.

---

## Check Your Understanding

1. A colleague argues your confidential server-side web app doesn't need PKCE because it has a client secret and does the exchange server-side. Under OAuth 2.1, is PKCE still required, and what class of attack does it defend against even for confidential clients?

2. Your SPA currently stores the access token in memory and the refresh token in `localStorage`. Walk through migrating it to the BFF pattern: what runs where after the change, what does the browser hold, and which specific attack from [[09_SECURITY_AND_ATTACKS]] does this eliminate?

3. A user clicks "Log out" and you delete their session cookie, but their access token was captured by an attacker 30 seconds earlier. Can the attacker still call `localhost:7000/albums`? For how long, and what two actions actually shorten or close that window?

4. Explain why RP-initiated logout, back-channel logout, and refresh-token revocation are three *different* operations. Which one stops new access tokens from being minted, and which one is needed to log a user out of *other* apps in the same SSO session?

5. Your thumbnail service holds a user's access token (`aud: photovault-api`) and needs to call the storage service (`aud: storage-api`) on the user's behalf. Why is forwarding the original token the wrong move, and how does RFC 8693 token exchange fix it while preserving the audit trail?
