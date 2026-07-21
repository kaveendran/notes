# The Four Roles & The Three Tokens

> **Critical framing:** Before any flow makes sense, you must internalize *who* is talking and *what* they exchange. OAuth is four roles passing tokens across two channels. Nearly every design rule — why the client secret goes here but not there, why an access token is short-lived but a refresh token isn't, why a public client needs PKCE — falls out mechanically once you know the roles, the channels, and the three token types. Learn this page cold and the rest of the curriculum becomes bookkeeping.

---

## The Four Roles

Every OAuth interaction, no matter how baroque, is exactly these four parties. We map each onto **PhotoVault** importing photos from a photo backend.

```mermaid
flowchart TD
    RO["👤 <b>Resource Owner</b><br/>Alice — owns the photos<br/>grants or denies consent"]
    C["📱 <b>Client</b><br/>PhotoVault app<br/>wants to act on Alice's behalf<br/>http://localhost:8000"]
    AS["🔑 <b>Authorization Server</b><br/>authenticates Alice, gets consent,<br/>issues tokens<br/>http://localhost:9000"]
    RS["🗄️ <b>Resource Server</b><br/>the Photos API<br/>holds the data, validates tokens<br/>http://localhost:7000"]

    RO -->|"1 . authenticates &<br/>grants consent"| AS
    C -->|"2 . requests tokens"| AS
    AS -->|"3 . issues access token"| C
    C -->|"4 . calls API<br/>with access token"| RS
    RS -->|"5 . validates token,<br/>returns photos"| C

    style RO fill:#fef3c7,stroke:#d97706
    style C fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
```

| Role | In PhotoVault | Responsibility |
|---|---|---|
| **Resource Owner** | Alice (the user) | Owns the resource (her photos). The *only* party who can grant consent. Note: not always a human — for machine-to-machine flows there is no resource owner. |
| **Client** | The PhotoVault app | The thing that *wants access*. It never sees Alice's password; it obtains and presents tokens. Registered with the AS ahead of time (gets a `client_id`). |
| **Authorization Server (AS)** | Auth service at `:9000` | Authenticates Alice (password, passkey, MFA, federation), captures her consent, and **issues tokens**. The trust anchor of the whole system. |
| **Resource Server (RS)** | Photos API at `:7000` | Holds the protected data. **Validates** the access token on each request and enforces authorization. Often a different team/deployment from the AS. |

A subtlety worth burning in: **the AS and RS are separate roles even when the same company runs both.** The AS *mints* tokens; the RS *consumes* them. Keeping them distinct is what lets one AS protect dozens of independent APIs, and it's why the RS must have a well-defined way to validate a token it didn't issue ([[06_TOKENS_DEEP]]).

---

## Client Types: Confidential vs Public

This is the single most consequential classification in OAuth, because it decides *which flows and defenses you must use.* The question is brutally simple:

> **Can this client keep a secret?**

```mermaid
flowchart TD
    Q{"Does the client have a<br/>backend it fully controls,<br/>where a secret is never<br/>shipped to the user?"}
    Q -->|Yes| CONF["<b>Confidential Client</b><br/>server-side web app,<br/>backend service, cron job<br/><br/>Can authenticate to the AS<br/>with a client_secret or<br/>private-key JWT"]
    Q -->|No| PUB["<b>Public Client</b><br/>SPA, mobile app, desktop app,<br/>CLI tool<br/><br/>Any 'secret' ships to the user<br/>and can be extracted, so it<br/>cannot prove its identity"]

    CONF --> CONFR["Auth Code flow<br/>with client_secret"]
    PUB --> PUBR["Auth Code flow<br/>+ PKCE, NO secret<br/>see 04_PKCE"]

    style CONF fill:#dcfce7,stroke:#16a34a
    style PUB fill:#fef3c7,stroke:#d97706
    style Q fill:#dbeafe,stroke:#2563eb
```

- A **confidential client** runs code on a server you control. It can store a `client_secret` (or, better, a private key) that the user's browser never sees. It can therefore *authenticate itself* to the AS. PhotoVault's Django/FastAPI backend at `:8000` is confidential.
- A **public client** executes entirely where the user (and any attacker) can inspect it: JavaScript in the browser, a mobile binary, a CLI. **Any secret you embed is trivially extractable** — view-source, decompile the APK, read the config. So a public client *cannot* prove who it is by holding a secret.

Why does this drive everything? In the [[03_AUTHORIZATION_CODE_FLOW]], a confidential client proves it's the legitimate app by presenting `client_secret` when redeeming the authorization code. A public client has no secret to present, so an attacker who steals the authorization code could redeem it. **PKCE** ([[04_PKCE]]) exists precisely to give public clients a per-request, dynamically-generated proof-of-possession that replaces the missing secret. Remember the classification and the need for PKCE follows automatically.

---

## The Authorization Server's Endpoints

The AS exposes a handful of endpoints. Two do the heavy lifting in every user-facing flow, and they live on **different channels** (next section).

```mermaid
flowchart LR
    subgraph AS["Authorization Server :9000"]
        AUTH["<b>/authorize</b><br/>authorization endpoint<br/>FRONT channel<br/>reached via browser redirect<br/>where Alice logs in & consents"]
        TOK["<b>/token</b><br/>token endpoint<br/>BACK channel<br/>server-to-server POST<br/>exchanges code → tokens"]
        MORE["/introspect, /revoke,<br/>/jwks, /.well-known/openid-configuration<br/><i>covered in 06_TOKENS_DEEP</i>"]
    end

    style AUTH fill:#fef3c7,stroke:#d97706
    style TOK fill:#dcfce7,stroke:#16a34a
    style MORE fill:#e5e7eb,stroke:#6b7280
```

- **Authorization endpoint (`/authorize`)** — the **front-channel** entry point. The client redirects Alice's *browser* here. This is where the AS shows a login page and a consent screen. It returns a short-lived authorization *code* (not tokens) back through the browser.
- **Token endpoint (`/token`)** — the **back-channel** entry point. The client's *server* POSTs here to exchange the code (plus its secret or PKCE verifier) for actual tokens. Nothing sensitive ever transits the browser here.

The remaining endpoints — **introspection** (ask the AS if an opaque token is valid), **revocation** (invalidate a token), **JWKS** (public keys for verifying JWT signatures), and the **discovery document** (`/.well-known/openid-configuration`, which advertises all the URLs and capabilities) — we develop in [[06_TOKENS_DEEP]].

---

## Front Channel vs Back Channel

This is the mental model that makes redirects, `state`, and PKCE click. OAuth messages travel over one of two channels, and *which* channel a message uses determines how much you can trust it.

```mermaid
sequenceDiagram
    autonumber
    participant B as "Browser (Alice)"
    participant C as "PhotoVault backend :8000"
    participant AS as "Auth Server :9000"

    note over B,AS: FRONT CHANNEL — through the browser, visible, untrusted
    C-->>B: redirect to /authorize (302)
    B->>AS: GET /authorize?client_id=...&state=...
    AS-->>B: login + consent, then redirect back with ?code=...
    B->>C: GET /callback?code=...&state=...

    note over C,AS: BACK CHANNEL — server-to-server, private, authenticated
    C->>AS: POST /token (code + client_secret / PKCE verifier)
    AS->>C: access_token, refresh_token, id_token
```

- **Front channel** = messages routed **through the user's browser via HTTP redirects.** Everything on it is *visible* to the user, sits in browser history, can leak via the `Referer` header, and — most importantly — **the endpoints cannot authenticate each other.** Anyone can craft a redirect. The front channel is *untrusted plumbing*. That's why the only sensitive thing it's allowed to carry is a short-lived, single-use **authorization code**, and why we attach a `state` value to detect tampering/CSRF ([[03_AUTHORIZATION_CODE_FLOW]]).
- **Back channel** = a **direct server-to-server HTTPS call** (client backend → AS token endpoint) that never touches the browser. It is private and **authenticated**: the confidential client presents its `client_secret`, the connection is TLS, and no third party can observe it. This is the *only* channel trustworthy enough to carry **actual tokens** and **client credentials**.

The rule that falls out: **secrets and tokens travel the back channel; only codes and non-secret parameters travel the front channel.** The whole point of the authorization-code design is to use the untrusted front channel merely to obtain a *reference* (the code), then redeem that reference for the *real prize* (tokens) over the trusted back channel. A public client with no back channel of its own is exactly why PKCE ([[04_PKCE]]) has to reintroduce a proof-of-possession the front channel can't provide.

---

## The Three Tokens

OAuth/OIDC issue up to three distinct tokens. Confusing their audiences is a top-tier source of bugs and vulnerabilities.

```mermaid
flowchart LR
    AS["🔑 Auth Server"]
    C["📱 Client<br/>PhotoVault"]
    RS["🗄️ Resource Server<br/>Photos API"]

    AS -->|"<b>access token</b><br/>audience: RS"| C
    C -->|"presents access token"| RS
    AS -->|"<b>refresh token</b><br/>audience: AS only"| C
    C -.->|"refresh token goes<br/>ONLY back to AS"| AS
    AS -->|"<b>id token</b> (OIDC)<br/>audience: the Client"| C

    style AS fill:#dcfce7,stroke:#16a34a
    style C fill:#dbeafe,stroke:#2563eb
    style RS fill:#fce7f3,stroke:#db2777
```

- **Access token** — the valet key. A **bearer** credential the client presents to the **Resource Server** (`Authorization: Bearer ...`) to call the API. Deliberately **short-lived** (minutes) so a leak has a small blast radius. Its *audience* is the RS — the client should treat it as opaque and never try to read it for identity.
- **Refresh token** — a long-lived credential the client presents **only to the AS's token endpoint** to mint fresh access tokens without dragging Alice back through a login. It is **never** sent to the Resource Server. Because it's powerful and long-lived, it's high-value loot; production systems rotate it and can revoke it ([[06_TOKENS_DEEP]], [[05_OTHER_GRANTS]]).
- **ID token** — an **OIDC-only** token, a signed JWT *about the user* whose audience is the **Client itself**. It answers "who logged in?" (subject, name, email, when they authenticated). It is **not** an API credential — never send an ID token to a Resource Server, and never accept an access token as proof of identity. Identity is OIDC's job; see [[08_OIDC]].

### Token comparison

| | **Access token** | **Refresh token** | **ID token** |
|---|---|---|---|
| **Audience (who consumes it)** | Resource Server | Authorization Server | The Client |
| **Purpose** | Authorize API calls | Obtain new access tokens | Convey user identity |
| **Lifetime** | Short (minutes) | Long (hours–weeks) | Short; used once at login |
| **Format** | JWT *or* opaque | Usually opaque | Always a JWT (OIDC) |
| **Sent to RS?** | Yes | **Never** | **Never** |
| **Spec** | OAuth 2.0 | OAuth 2.0 | OpenID Connect |

The load-bearing row is **audience**. A token is only valid for the party it was minted for. Presenting a refresh token to the API, or an ID token to the API, or using an access token to identify the user — each is a category error, and several map directly onto real attacks in [[09_SECURITY_AND_ATTACKS]].

---

## Token Formats: JWT vs Opaque

Access tokens come in two structural flavors. This choice is about *where validation happens.*

```mermaid
flowchart TD
    subgraph JWTV["JWT — self-contained"]
        J1["RS receives token"] --> J2["verify signature<br/>with AS public key (JWKS)"]
        J2 --> J3["read claims locally<br/>exp, aud, scope, sub"]
        J3 --> J4["decision — NO network call"]
    end
    subgraph OPQ["Opaque / reference"]
        O1["RS receives token"] --> O2["POST /introspect to AS<br/>network call every time"]
        O2 --> O3["AS answers active:true<br/>+ claims"]
        O3 --> O4["decision — depends on AS"]
    end

    style JWTV fill:#dbeafe,stroke:#2563eb
    style OPQ fill:#fef3c7,stroke:#d97706
```

- A **JWT** access token is **self-contained**: it carries its own signed claims. The RS validates it *locally* by checking the AS's signature (public keys fetched from the **JWKS** endpoint) plus `exp`, `aud`, `iss`, and `scope`. No round-trip to the AS per request — fast and scalable. The cost: it's valid until it **expires**, so instant revocation is hard (a stolen JWT works until `exp`). Keep JWT access tokens short-lived to bound that risk.
- An **opaque / reference** token is just a random string — a database handle. The RS learns nothing by inspecting it; it must call the AS's **introspection** endpoint to ask "is this active, and what does it authorize?" The cost is a network call (often cached) per validation; the benefit is **instant revocation** — the AS can flip a token off and the very next introspection says `active:false`.

| | **JWT** | **Opaque / reference** |
|---|---|---|
| Validation | Local, verify signature | Remote, call `/introspect` |
| Per-request network call | No | Yes (cacheable) |
| Revocation | Hard (valid until `exp`) | Immediate |
| RS coupling to AS | Loose (just needs JWKS) | Tighter (live dependency) |
| Payload visibility | Anyone can *read* claims (base64) | Nothing readable in the token |
| Best when | High throughput, many RSes | Need instant revoke, sensitive scopes |

Full validation checklists, key rotation, and introspection mechanics live in [[06_TOKENS_DEEP]]; JWT internals (header/payload/signature, alg pitfalls) are in [[../PLATFORM/AUTHN_AUTHZ/02_JWT_DEEP]]. A common hybrid: **JWT access tokens** (fast) + **opaque refresh tokens** stored server-side (revocable).

---

## Bearer Semantics: "Whoever Holds It Can Use It"

OAuth 2.0 access tokens are **bearer** tokens: the RS grants access to *anyone who presents a valid token*, with no further proof that the presenter is the legitimate client. It's cash, not a chip-and-PIN card — find it, spend it.

This single property dictates a pile of operational rules:

- **Transport only over TLS.** A bearer token in cleartext is a credential on the wire. Never in a query string (it lands in logs, history, `Referer`); use the `Authorization` header or a POST body.
- **Store carefully.** In an SPA, tokens in `localStorage` are readable by any XSS payload; prefer memory or a backend-for-frontend that keeps tokens server-side. On mobile, use the platform keystore.
- **Keep lifetimes short.** Since anyone holding the token can use it, minimize the window it's useful if stolen — hence minutes-long access tokens and revocable refresh tokens.
- **Never log tokens.** They're credentials; treat them like passwords in every logging/observability pipeline.

The alternative — **sender-constrained** tokens (mTLS-bound or DPoP), which cryptographically bind a token to a specific client so a thief can't replay it — is a more advanced hardening covered alongside the threat model in [[09_SECURITY_AND_ATTACKS]]. For now, internalize the default: **a bearer token is a bearer token; protect it like cash.**

> **The takeaway:** four roles (owner, client, AS, RS), split by *can the client keep a secret* (confidential vs public); two channels (untrusted front via browser, trusted back server-to-server); three tokens each with a strict audience (access→RS, refresh→AS, id→client); two formats (self-validating JWT vs introspected opaque); and one warning label (bearer = whoever holds it, uses it).

Next: [[03_AUTHORIZATION_CODE_FLOW]] puts these pieces in motion to mint a token; [[04_PKCE]] hardens it for public clients. Back to [[00_CURRICULUM]].

---

## Check Your Understanding

1. PhotoVault ships a React SPA (no backend) *and* a separate FastAPI service. Classify each as confidential or public, and state which flow/defense each must use to log a user in — and why the SPA can't just embed a `client_secret`.
2. During the flow, the authorization *code* comes back through Alice's browser but the *tokens* do not. Explain in terms of front vs back channel why that split exists, and what would go wrong if tokens were returned on the front channel.
3. A junior dev sends the **refresh token** to the Photos API in the `Authorization` header "to save a round trip." What's wrong with the audience here, and what should be sent to the API instead?
4. Your Photos API runs on 40 pods and validates thousands of requests per second, but the security team demands that a compromised token be killable within seconds. Discuss the JWT-vs-opaque tradeoff and propose a concrete hybrid that satisfies both.
5. A teammate stores the access token in `localStorage` and passes it as `?token=...` in image URLs so `<img>` tags load. Identify every bearer-token rule this violates and describe the concrete leak paths it opens up.
