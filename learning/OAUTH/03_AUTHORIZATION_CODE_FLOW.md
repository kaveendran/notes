# Authorization Code Flow — The Standard

> **Critical framing:** The Authorization Code flow is the *default* OAuth flow — the one you should reach for whenever a **human is present in a browser** and you want to log them in or act on their behalf. Its entire design is a single clever trick: instead of handing the app a token through the browser (where anything can read it), the Authorization Server hands over a **useless-on-its-own code** that the app must *redeem in a second, authenticated, back-channel call*. Everything else in this note — `state`, `redirect_uri` matching, front vs back channel — exists to protect that trick. Miss the trick and every detail looks arbitrary; get it and the whole flow becomes obvious.

See the four roles and channel definitions in [[02_ROLES_AND_TOKENS]] first if they're not fresh.

---

## When To Use It

| Situation | Use Auth Code? |
|---|---|
| Human logging into a web app / SPA / mobile app | ✅ Yes — this is *the* flow |
| You need to call an API **on behalf of a user** | ✅ Yes |
| Machine-to-machine, no human (cron job, backend → backend) | ❌ No → [[05_OTHER_GRANTS]] (client credentials) |
| Input-constrained device (smart TV, CLI) that can't open a browser easily | ❌ No → [[05_OTHER_GRANTS]] (device code) |

> If a human clicks "Login with PhotoVault" and a browser is involved, the answer is **Authorization Code flow** — and, per [[04_PKCE]], *with PKCE*. There is essentially no modern case where returning a token straight to the browser (the old Implicit flow) is the right call.

Our running example: **PhotoVault** lets a third-party photo-printing app view a user's albums. The user (Alice) is the Resource Owner; the printing app is the Client (`photovault-web`); PhotoVault's login service is the Authorization Server; PhotoVault's albums API is the Resource Server.

Infra for this note:
- **Authorization Server** — `http://localhost:9000`
- **Client** — `http://localhost:8000` (confidential, `client_id=photovault-web`, `client_secret=web-secret-123`, `redirect_uri=http://localhost:8000/callback`)
- **Resource Server** — `http://localhost:7000`

---

## The Full Flow, Step by Step

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 User / Browser"
    participant C as "📱 Client<br/>photovault-web:8000"
    participant AS as "🔑 Auth Server<br/>:9000"
    participant RS as "🗄️ Resource Server<br/>:7000"

    U->>C: Click "Connect PhotoVault"
    Note over C: Generate state<br/>(and code_challenge — see PKCE)
    C-->>U: 302 Redirect to /authorize?...
    U->>AS: GET /authorize (front channel)
    AS-->>U: Login page
    U->>AS: Enter credentials + click "Allow"
    Note over AS: Authenticate user<br/>Record consent<br/>Mint short-lived code
    AS-->>U: 302 Redirect to<br/>/callback?code=...&state=...
    U->>C: GET /callback?code=...&state=...
    Note over C: Verify state == stored state<br/>(CSRF check)
    C->>AS: POST /token (BACK channel)<br/>code + client_secret
    Note over AS: Validate code (single-use),<br/>redirect_uri, client_secret
    AS-->>C: 200 { access_token, refresh_token, ... }
    C->>RS: GET /albums<br/>Authorization: Bearer <access_token>
    RS-->>C: 200 album data
    C-->>U: Render Alice's albums
```

Read the diagram as three phases:

1. **Steps 1–4 — the authorization request (front channel).** The client bounces the user's browser over to the AS. Nothing secret travels here; everything is in the URL.
2. **Steps 5–9 — user authenticates and the code comes back (still front channel).** The AS proves who the user is (password, passkey, MFA — the client never sees any of it), records consent, and redirects back with a `code`.
3. **Steps 10–13 — the token exchange (back channel).** The client, server-to-server, trades the code (plus its secret) for real tokens, then calls the API.

The dividing line between "front channel" (through the browser, visible) and "back channel" (server-to-server, authenticated) is the single most important concept in this note. Hold onto it.

---

## The Authorization Request (Step 4), Literally

The client redirects the browser to the AS's `/authorize` endpoint. This is a plain `GET` — every parameter is a query-string parameter, visible in the address bar, browser history, and any logs along the way. That visibility is *fine*, because nothing here is a secret.

```http
GET http://localhost:9000/authorize
      ?response_type=code
      &client_id=photovault-web
      &redirect_uri=http://localhost:8000/callback
      &scope=albums:read
      &state=xQ3v9Zt7Kp2mN8rL
      &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
      &code_challenge_method=S256
```

| Param | Meaning | Why it matters |
|---|---|---|
| `response_type=code` | "I want an authorization **code** back, not a token." | This literally *selects the flow*. `response_type=token` would be the dead Implicit flow. |
| `client_id` | Which registered app is asking. | The AS looks up this client's registered `redirect_uri`(s), name, and type. |
| `redirect_uri` | Where to send the browser back. | Must **exactly match** a pre-registered value (see below). |
| `scope` | What access is requested. | Drives the consent screen and the token's permissions. See [[07_SCOPES_AND_CONSENT]]. |
| `state` | Opaque anti-CSRF value the client generated. | Comes back unchanged; the client verifies it. See below. |
| `code_challenge` / `..._method` | PKCE binding (preview). | Ties this request to a secret only the client holds. Full story in [[04_PKCE]]. |

> **`state` and `code_challenge` are both here for the same reason:** the front channel is untrusted, so we plant values now that let us *verify later* that the response we get back belongs to the request we made.

---

## The Token Exchange (Step 11), Literally

After the browser returns to `/callback` with a `code`, the client makes a **server-to-server** `POST` directly to the AS's `/token` endpoint. This never touches the browser — it's the back channel. The client authenticates itself here with its secret.

```http
POST http://localhost:9000/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=http://localhost:8000/callback
&client_id=photovault-web
&client_secret=web-secret-123
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

| Param | Meaning |
|---|---|
| `grant_type=authorization_code` | "I'm redeeming a code." |
| `code` | The single-use code from the redirect. |
| `redirect_uri` | **Must equal** the `redirect_uri` from the original authorization request — the AS cross-checks it. |
| `client_id` | Which client. |
| `client_secret` | Proves this is really `photovault-web`, not an impostor holding a stolen code. **Confidential clients only.** |
| `code_verifier` | PKCE proof (the secret behind the earlier `code_challenge`) — see [[04_PKCE]]. |

The AS validates: the code exists, hasn't been used, hasn't expired, was issued to *this* `client_id`, the `redirect_uri` matches, the `client_secret` is correct, and (with PKCE) `SHA256(code_verifier) == stored code_challenge`. Only if **all** hold does it issue tokens.

### The Token Response

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJhbGljZSIsInNjb3BlIjoiYWxidW1zOnJlYWQiLCJhdWQiOiJwaG90b3ZhdWx0LWFwaSIsImV4cCI6MTcxOTg2NDAwMH0...",
  "token_type": "Bearer",
  "expires_in": 300,
  "refresh_token": "def50200a1b2c3d4e5f6...",
  "scope": "albums:read"
}
```

- `access_token` — the credential the client sends to the Resource Server (token internals in [[06_TOKENS_DEEP]]).
- `token_type: Bearer` — send it as `Authorization: Bearer <token>`.
- `expires_in: 300` — short-lived (5 min here), by design.
- `refresh_token` — used to get a fresh access token without re-prompting the user (see [[05_OTHER_GRANTS]]).
- `scope` — what was actually granted (may be narrower than requested).

### Calling the API (Step 12)

```http
GET http://localhost:7000/albums
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJhbGljZSIs...
```

The Resource Server validates the token (signature, `exp`, `aud`, `scope`) and returns Alice's albums. It never talks to the client's secret or the code — it only trusts the token.

---

## The Key Insight: Why Split Into Code + Exchange?

The obvious question: why not have the AS just redirect back with the `access_token` directly? Why the two-step dance with a throwaway code?

Because **the browser redirect is untrustworthy** and **the token is precious**. A redirect URL can leak into browser history, the `Referer` header, proxy logs, browser extensions, and shoulder-surfers. If the *token* rode back in that URL, any of those leaks would be a full account compromise — and access tokens are long-lived enough to do real damage.

So instead the redirect carries a **code** that is deliberately:

- **Single-use** — the AS marks it consumed the instant it's redeemed. A replayed code is dead.
- **Short-lived** — typically ≤ 60 seconds. The window to abuse it is tiny.
- **Redeemable only over the authenticated back channel** — turning it into a token requires the client's `client_secret` (and/or the PKCE `code_verifier`), neither of which ever appears in the browser.

The result: **intercepting the front-channel redirect alone is useless.** An attacker who scrapes the `code` from a log still can't exchange it — they lack the secret, and by the time they try, the legitimate client has already burned the code.

```mermaid
flowchart LR
    subgraph FRONT["FRONT CHANNEL — via browser, VISIBLE, untrusted"]
      direction TB
      A1["/authorize request<br/>(params in URL)"]
      A2["/callback?code=...&state=...<br/>(code in URL)"]
    end
    subgraph BACK["BACK CHANNEL — server↔server, AUTHENTICATED, private"]
      direction TB
      B1["POST /token<br/>code + client_secret + code_verifier"]
      B2["access_token + refresh_token"]
    end

    A1 --> A2
    A2 -->|"client redeems the code"| B1
    B1 --> B2

    NOTE["🔓 If leaked here:<br/>only a dead, single-use code"]:::warn
    A2 -.-> NOTE
    NOTE2["🔒 Real tokens live only here"]:::safe
    B2 -.-> NOTE2

    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef safe fill:#dcfce7,stroke:#16a34a,color:#14532d
    style FRONT fill:#fef9c3,stroke:#ca8a04
    style BACK fill:#dbeafe,stroke:#2563eb
```

> **One-line version:** the value in the front channel (the code) is worthless without a matching secret in the back channel. That asymmetry *is* the Authorization Code flow.

---

## The `state` Parameter = CSRF Protection

`state` is an opaque, unguessable value the client generates *before* the redirect, stashes in the user's session, and expects to receive back **unchanged** in the callback. If it doesn't match, the client rejects the request.

### The attack it prevents (login CSRF / code injection)

Without `state`, an attacker can start their *own* auth flow, capture *their own* authorization code, then trick a victim's browser into hitting `http://localhost:8000/callback?code=<ATTACKER_CODE>`. The victim's client dutifully exchanges the attacker's code and the victim ends up logged into — or with their data connected to — the **attacker's** account. Anything the victim then uploads flows to the attacker.

```mermaid
sequenceDiagram
    autonumber
    participant Atk as "😈 Attacker"
    participant V as "👤 Victim Browser"
    participant C as "📱 Client :8000"
    Atk->>Atk: Start own flow, obtain ATTACKER_CODE
    Atk->>V: Trick victim into loading<br/>/callback?code=ATTACKER_CODE
    V->>C: GET /callback?code=ATTACKER_CODE (no state!)
    Note over C: No state to check →<br/>accepts blindly ❌
    C->>C: Exchanges ATTACKER_CODE →<br/>victim now tied to attacker's account
```

With `state`, the forged callback carries no matching `state` (or none at all), so the client rejects it before ever exchanging the code.

### The check (Python)

```python
import secrets

# Before redirecting to /authorize:
state = secrets.token_urlsafe(24)
session["oauth_state"] = state
# ...include &state={state} in the authorize URL...

# In the /callback handler:
returned = request.query_params.get("state")
expected = session.pop("oauth_state", None)   # pop → one-time use
if not expected or not secrets.compare_digest(returned or "", expected):
    raise HTTPException(400, "state mismatch — possible CSRF")
```

Use `secrets.compare_digest` (constant-time) and **pop** the stored value so a `state` can't be replayed. More attacks and mitigations in [[09_SECURITY_AND_ATTACKS]].

> `state` and PKCE defend *different* things: `state` protects the **client** (was this callback triggered by the flow I started?); PKCE protects the **code** (was this code redeemed by the client that requested it?). You want both.

---

## `redirect_uri` Exact Matching, and Why

When you register `photovault-web`, you register its exact `redirect_uri`: `http://localhost:8000/callback`. At `/authorize`, the AS checks the incoming `redirect_uri` against the registered set using **exact string matching** — no wildcards, no "starts with", no ignoring the query string.

Why so strict? The `redirect_uri` is *where the code gets delivered*. If the AS were loose about matching, an attacker could register a valid `client_id` sighting and send:

```http
GET http://localhost:9000/authorize
      ?client_id=photovault-web
      &redirect_uri=http://localhost:8000/callback/../../evil@attacker.com/steal
      &response_type=code&...
```

Any fuzzy matcher — substring checks, honoring `../`, allowing extra path segments, permitting `?` overrides — becomes an **open redirect** that ships the authorization code to the attacker's server. Exact matching closes that door.

```mermaid
flowchart TD
    R["Incoming redirect_uri<br/>at /authorize"] --> Q{"Exact match to a<br/>registered URI?"}
    Q -->|"Yes"| OK["Proceed — deliver code here"]:::safe
    Q -->|"No"| REJ["Reject: invalid redirect_uri<br/>(do NOT redirect anywhere)"]:::warn
    classDef safe fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

Practical rules:
- Register the **full** URI including path. Use `localhost` (not `127.0.0.1` unless you register that too — they're different strings).
- On a mismatch, the AS must **not** redirect — it shows an error page. Redirecting the error itself would leak the flow to an unvalidated URL.
- The *same* `redirect_uri` must appear again in the token exchange, and the AS cross-checks the two.

---

## Confidential vs Public Clients → The PKCE Cliffhanger

Notice that the whole "the code is safe because you also need the `client_secret`" argument assumes the client *has* a secret it can keep. That's a **confidential client** — like our `photovault-web`, a server-side app that stores `web-secret-123` in server memory the browser never sees.

```mermaid
flowchart LR
    subgraph CONF["Confidential client"]
      direction TB
      CS["photovault-web<br/>server-side backend"]
      SEC["🔒 client_secret<br/>web-secret-123<br/>stays on the server"]
      CS --- SEC
    end
    subgraph PUB["Public client"]
      direction TB
      SPA["photovault-spa<br/>SPA / mobile app"]
      NOSEC["❌ no secret it can hide<br/>(ships in JS / on device)"]
      SPA --- NOSEC
    end
    classDef c fill:#dbeafe,stroke:#2563eb
    classDef p fill:#fef3c7,stroke:#d97706
    class CS,SEC c
    class SPA,NOSEC p
```

But a **public client** — a single-page app whose code runs in the browser, or a mobile app on a user's device — has **nowhere to hide a secret**. Ship the secret in JavaScript and anyone can read it in DevTools; bake it into a mobile binary and anyone can extract it. So a public client's token exchange has *no `client_secret`*.

That reopens the exact hole we closed: if a public client redeems the code with no secret, then anyone who **steals the code** can redeem it too. The back-channel authentication that made the code useless… isn't there for public clients.

> This is precisely the gap **PKCE** fills — a per-request proof that replaces the missing secret, so even a secretless client can prove *"I'm the one who started this flow."* Continue to **[[04_PKCE]]**, then build both variants in [[LABS/LAB_02_AUTH_CODE_CLIENT]] and [[LABS/LAB_03_PKCE]].

---

## Check Your Understanding

1. A teammate proposes "simplifying" the flow by having the Authorization Server redirect back with the `access_token` directly in the callback URL, skipping the `/token` exchange. Which specific protections does this throw away, and what class of leak (history, `Referer`, logs) suddenly becomes a full compromise?

2. You capture a valid, unused authorization code from an application log five seconds after it was issued. You have the `client_id` and the `redirect_uri`, but not the `client_secret`. Can you obtain tokens? Walk through exactly which validation step at `/token` stops you (and which step would stop you even for a *public* client with PKCE).

3. During a callback, `photovault-web` receives `?code=...` but the `state` value doesn't match what's in the session — or there's no `state` at all. What real attack is this check defending against, and what should the client do? Contrast what `state` protects versus what PKCE protects.

4. An engineer configures the Authorization Server to accept any `redirect_uri` that *starts with* `http://localhost:8000/`. Construct a concrete malicious `redirect_uri` that abuses this, and explain why exact matching is the only safe policy.

5. Your `photovault-spa` single-page app needs to log users in. Explain why you cannot securely reuse the confidential-client token exchange (with `client_secret=web-secret-123`) from browser JavaScript, and name the mechanism that lets the SPA use the Authorization Code flow safely instead.
