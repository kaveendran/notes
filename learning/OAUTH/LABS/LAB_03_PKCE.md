# Lab 03 — Add PKCE

> **Goal:** Upgrade the Authorization Code flow to **PKCE** (Proof Key for Code Exchange). You'll build the *public-client* variant `photovault-spa` — a client with **no secret** — and add the matching verification to your `auth_server.py`. Then you'll prove it works: a correct verifier succeeds, and a *wrong* verifier is rejected by the AS. That rejection is the entire point: it's what stops a stolen authorization code from being redeemed by anyone but the client that started the flow.

---

## Objective

In [[LAB_02_AUTH_CODE_CLIENT]] the confidential client `photovault-web` proved itself at `/token` with a `client_secret`. But a **public client** — a single-page app in the browser, or a mobile app on a device — has nowhere to hide a secret (see [[../03_AUTHORIZATION_CODE_FLOW]]). Ship it in JavaScript and DevTools reveals it; bake it into an app binary and it can be extracted. So a public client sends **no `client_secret`** — which reopens the exact hole the confidential flow closed: *anyone who steals the code can redeem it.*

**PKCE** plugs that hole with a per-request proof that replaces the missing secret:

- The client invents a fresh random secret, the **`code_verifier`**, and keeps it in its own session.
- It sends only a *hash* of it, the **`code_challenge` = BASE64URL(SHA256(verifier))**, on the front channel at `/authorize`.
- At `/token` it sends the raw **`code_verifier`**. The AS recomputes the hash and checks it equals the challenge it stored with the code.

An attacker who intercepts the front-channel code sees only the *challenge* (a hash) — they can't invent the matching `verifier` to redeem it. This is why **OAuth 2.1 mandates PKCE for all clients**, public and confidential (see [[../10_OAUTH_2.1_AND_PRODUCTION]]).

You'll do two things:

1. **Client side** — build `client_pkce.py` for `photovault-spa` (no secret; generates verifier + challenge).
2. **AS side** — add PKCE storage and verification to `auth_server.py`.

---

## Prerequisites

- [[LAB_01_BUILD_MINI_AS]] (`auth_server.py`) and [[LAB_02_AUTH_CODE_CLIENT]] (`client.py`) complete and working.
- The public client `photovault-spa` registered in your AS:
  - `client_id = photovault-spa`
  - **no `client_secret`** (public client)
  - `redirect_uri = http://localhost:8000/callback`
  - `scope = openid profile photos:read`
- Test user `alice` / `password123`.
- Read [[../04_PKCE]] for the theory this lab makes concrete.

---

## What You're Building

```mermaid
flowchart LR
    U["👤 Browser"]
    C["📱 client_pkce.py<br/>photovault-spa:8000<br/><i>public client — NO secret</i>"]
    AS["🔑 auth_server.py<br/>:9000<br/><i>+ PKCE verification</i>"]

    U -->|"front: challenge only"| AS
    C -->|"back: verifier, no secret"| AS

    style U fill:#fef3c7,stroke:#d97706
    style C fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
```

The SHA256 relationship — the client sends the **challenge** out front, keeps the **verifier** private, and only reveals the verifier over the back channel:

```mermaid
flowchart TD
    V["code_verifier<br/><i>43–128 random chars</i><br/>secrets.token_urlsafe"] -->|"SHA256"| H["SHA256 digest<br/>(32 bytes)"]
    H -->|"BASE64URL, no padding"| CH["code_challenge"]
    CH -->|"sent on FRONT channel<br/>at /authorize (visible)"| AS1["AS stores challenge<br/>with the auth code"]
    V -->|"sent on BACK channel<br/>at /token (private)"| AS2["AS recomputes<br/>BASE64URL of SHA256 of verifier"]
    AS1 --> CMP{"stored challenge<br/>==<br/>recomputed?"}
    AS2 --> CMP
    CMP -->|"yes"| OK["issue tokens ✅"]:::safe
    CMP -->|"no / verifier missing"| REJ["reject: invalid_grant ❌"]:::warn

    classDef safe fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

The full flow over time — watch where the challenge and verifier travel:

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 User / Browser"
    participant C as "📱 client_pkce.py<br/>photovault-spa:8000"
    participant AS as "🔑 auth_server.py<br/>:9000"

    U->>C: GET /login
    Note over C: verifier = secrets.token_urlsafe(64)<br/>challenge = BASE64URL(SHA256(verifier))<br/>session["code_verifier"] = verifier
    C-->>U: 302 → /authorize?...&code_challenge=CH<br/>&code_challenge_method=S256 (FRONT: challenge only)
    U->>AS: GET /authorize (browser follows)
    AS-->>U: Login page
    U->>AS: alice / password123 + Allow
    Note over AS: store code_challenge + method<br/>WITH the single-use auth code
    AS-->>U: 302 → /callback?code=...&state=...
    U->>C: GET /callback?code=...&state=...
    Note over C: verify state (CSRF)<br/>read verifier back from session
    C->>AS: POST /token (BACK: verifier, NO secret)<br/>code + code_verifier + client_id
    Note over AS: recompute BASE64URL(SHA256(verifier))<br/>compare to stored challenge
    AS-->>C: 200 tokens ✅  (or 400 invalid_grant ❌ on mismatch)
    C-->>U: Render tokens
```

---

## Step 1 — Client side: generate verifier + challenge

The verifier and challenge are pure crypto — `secrets`, `hashlib`, `base64`. Create `photovault/client_pkce.py`. First, the PKCE helper.

```python
# photovault/client_pkce.py
import base64
import hashlib
import secrets


def generate_pkce_pair() -> tuple[str, str]:
    """Return (code_verifier, code_challenge) for PKCE with method S256.

    - code_verifier: high-entropy random string, 43–128 chars (RFC 7636).
    - code_challenge: BASE64URL( SHA256(verifier) ), with '=' padding stripped.
    """
    # token_urlsafe(64) yields ~86 URL-safe chars → well within the 43–128 range,
    # and every character is already in the allowed [A-Za-z0-9-._~] set.
    code_verifier = secrets.token_urlsafe(64)

    digest = hashlib.sha256(code_verifier.encode("ascii")).digest()
    code_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")

    return code_verifier, code_challenge
```

> **Two encodings, don't mix them up.** The *verifier* is already URL-safe text (from `token_urlsafe`). The *challenge* is the SHA-256 **digest bytes** run through `urlsafe_b64encode` with padding (`=`) stripped — that stripped-padding base64url is exactly what the RFC and the AS expect. A trailing `=` here is the classic PKCE bug that makes challenges never match.

---

## Step 2 — Client side: `/login` sends the challenge

Same skeleton as [[LAB_02_AUTH_CODE_CLIENT]], but the client is now `photovault-spa` with **no secret**, and `/login` generates the PKCE pair, stores the *verifier* in the session, and adds `code_challenge` + `code_challenge_method=S256` to the authorize request.

```python
from urllib.parse import urlencode

import httpx
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, RedirectResponse
from starlette.middleware.sessions import SessionMiddleware

AS_BASE = "http://localhost:9000"
CLIENT_ID = "photovault-spa"                # PUBLIC client — no client_secret exists
REDIRECT_URI = "http://localhost:8000/callback"
SCOPE = "openid profile photos:read"

AUTHORIZE_URL = f"{AS_BASE}/authorize"
TOKEN_URL = f"{AS_BASE}/token"

app = FastAPI(title="PhotoVault SPA client (photovault-spa)")
app.add_middleware(SessionMiddleware, secret_key=secrets.token_urlsafe(32))


@app.get("/", response_class=HTMLResponse)
def home(request: Request):
    if "tokens" in request.session:
        return '<a href="/photos">View tokens</a> &middot; <a href="/logout">Log out</a>'
    return '<h1>📸 PhotoVault SPA</h1><a href="/login">🔑 Login with PhotoVault (PKCE)</a>'


@app.get("/login")
def login(request: Request):
    # CSRF state (as in Lab 02) ...
    state = secrets.token_urlsafe(24)
    request.session["oauth_state"] = state

    # ... PLUS the PKCE pair. Keep the verifier PRIVATE (session); send only the challenge.
    code_verifier, code_challenge = generate_pkce_pair()
    request.session["code_verifier"] = code_verifier

    params = {
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope": SCOPE,
        "state": state,
        "code_challenge": code_challenge,          # the HASH goes on the front channel
        "code_challenge_method": "S256",           # tell the AS how it was derived
    }
    return RedirectResponse(f"{AUTHORIZE_URL}?{urlencode(params)}", status_code=302)
```

---

## Step 3 — Client side: `/callback` sends the verifier (no secret)

Verify `state` (the CSRF check from Lab 02), pull the *verifier* back out of the session, and send it — **and no `client_secret`** — in the token exchange.

```python
@app.get("/callback", response_class=HTMLResponse)
async def callback(request: Request):
    if request.query_params.get("error"):
        return HTMLResponse(f"<h1>Denied: {request.query_params['error']}</h1>", status_code=400)

    code = request.query_params.get("code")
    returned_state = request.query_params.get("state")

    # CSRF check (same as Lab 02) — pop, constant-time compare.
    expected_state = request.session.pop("oauth_state", None)
    if not expected_state or not returned_state or not secrets.compare_digest(
        returned_state, expected_state
    ):
        return HTMLResponse("<h1>state mismatch — rejected</h1>", status_code=400)

    code_verifier = request.session.pop("code_verifier", None)
    if not code or not code_verifier:
        return HTMLResponse("<h1>missing code or verifier</h1>", status_code=400)

    # Public-client token exchange: NO client_secret. The proof is the code_verifier.
    data = {
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": REDIRECT_URI,
        "client_id": CLIENT_ID,
        "code_verifier": code_verifier,   # the AS re-hashes this and compares to the stored challenge
    }
    async with httpx.AsyncClient() as http:
        resp = await http.post(TOKEN_URL, data=data)

    if resp.status_code != 200:
        return HTMLResponse(
            f"<h1>Token exchange failed ({resp.status_code})</h1><pre>{resp.text}</pre>",
            status_code=502,
        )

    request.session["tokens"] = resp.json()
    return RedirectResponse("/photos", status_code=302)


@app.get("/photos", response_class=HTMLResponse)
def photos(request: Request):
    import json
    tokens = request.session.get("tokens")
    if not tokens:
        return RedirectResponse("/login", status_code=302)
    return f"<h1>Tokens (photovault-spa)</h1><pre>{json.dumps(tokens, indent=2)}</pre>" \
           '<a href="/logout">Log out</a>'


@app.get("/logout")
def logout(request: Request):
    request.session.clear()
    return RedirectResponse("/", status_code=302)
```

`client_pkce.py` is now complete.

---

## Step 4 — AS side: store the challenge at `/authorize`

Now the additions to `auth_server.py` from [[LAB_01_BUILD_MINI_AS]]. Your AS already mints a single-use code and stores it (say, in an `AUTH_CODES` dict). PKCE requires you to **store the `code_challenge` alongside that code** when you issue it at `/authorize`.

Read the two new query params and stash them with the code record:

```python
# auth_server.py  —  inside your /authorize handler, where you create the auth code

# ... after authenticating the user and getting consent ...
code = secrets.token_urlsafe(32)

# NEW: capture PKCE parameters from the authorization request (may be absent).
code_challenge = request.query_params.get("code_challenge")
code_challenge_method = request.query_params.get("code_challenge_method")  # expect "S256"

AUTH_CODES[code] = {
    "client_id": client_id,
    "redirect_uri": redirect_uri,
    "scope": scope,
    "sub": "alice",
    "expires_at": time.time() + 60,          # single-use, short-lived
    # NEW: bind the PKCE challenge to this code.
    "code_challenge": code_challenge,
    "code_challenge_method": code_challenge_method,
}

# ... then 302 redirect back to redirect_uri?code=...&state=... as before ...
```

> If your AS registry marks `photovault-spa` as a **public client**, you can (and per OAuth 2.1 *should*) reject any authorize request from it that arrives **without** a `code_challenge`. That prevents a downgrade to the unprotected flow.

---

## Step 5 — AS side: verify the verifier at `/token`

This is the enforcement. When redeeming a code at `/token`, after you've validated that the code exists, isn't expired, and matches `client_id` + `redirect_uri`, add PKCE verification.

The rule: if a `code_challenge` was stored with the code, the request **must** include a `code_verifier`, and `BASE64URL(SHA256(code_verifier))` **must equal** the stored challenge. Also: a **public** client that presented a challenge is authenticated *by PKCE*, so it sends no secret; verify PKCE instead of a secret.

```python
# auth_server.py  —  inside your /token handler, after the code is found & basic checks pass

import base64
import hashlib
import secrets

record = AUTH_CODES.get(code)
# ... you already checked: record exists, not expired, client_id matches, redirect_uri matches ...

stored_challenge = record.get("code_challenge")
code_verifier = form.get("code_verifier")   # `form` = the parsed x-www-form-urlencoded body

if stored_challenge:
    # PKCE was used at /authorize → a verifier is now REQUIRED.
    if not code_verifier:
        raise HTTPException(400, "invalid_grant: code_verifier required (PKCE)")

    method = record.get("code_challenge_method", "plain")
    if method == "S256":
        digest = hashlib.sha256(code_verifier.encode("ascii")).digest()
        computed = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    else:  # "plain" — allowed by the RFC but discouraged; S256 is what we use
        computed = code_verifier

    # Constant-time compare; reject on any mismatch.
    if not secrets.compare_digest(computed, stored_challenge):
        raise HTTPException(400, "invalid_grant: PKCE verification failed")

# For a CONFIDENTIAL client (photovault-web) with no challenge stored, you still
# validate client_secret here as in Lab 01. A public client (photovault-spa)
# presents no secret and is authenticated by the PKCE check above.

# All checks passed → burn the code (single-use) and mint tokens.
del AUTH_CODES[code]
# ... issue access_token / id_token / refresh_token as in Lab 01 ...
```

> **Read `code_challenge_method` from the stored record, not the token request.** Deriving the method from the code you issued (not from attacker-controllable request input) keeps an attacker from forcing a weaker `plain` comparison.

---

## Run It

Restart the AS (it now understands PKCE) and run the SPA client:

```powershell
# Terminal 1 — Authorization Server (now with PKCE verification)
cd photovault
uvicorn auth_server:app --port 9000 --reload

# Terminal 2 — the public/PKCE client
cd photovault
uvicorn client_pkce:app --port 8000 --reload
```

### 1) The SUCCESSFUL PKCE exchange

1. Open **http://localhost:8000/** → **"Login with PhotoVault (PKCE)"**.
2. In the address bar at `:9000/authorize`, note the extra params: `code_challenge=...` and `code_challenge_method=S256`. There is **no secret** anywhere.
3. Log in as **alice / password123**, click **Allow**.
4. Back at `/callback`, the client sends the `code_verifier` (no secret) to `/token`. The AS re-hashes it, it matches the stored challenge, and you land on `/photos` with real tokens.

Expected: the `/photos` page shows a normal token response — the flow works end to end with zero client secret.

### 2) The FAILED exchange (wrong verifier) — this is the proof

Now show the AS rejecting a mismatched verifier. Do a **manual** exchange with a wrong verifier so you don't need a matching session. First grab a fresh code by starting a login and copying the `code=...` out of the `/callback` URL (before the client consumes it), or add a temporary log line. Then:

```powershell
# Replace <CODE> with a fresh, unused authorization code from a login you just started.
curl.exe -i -X POST http://localhost:9000/token `
  -d "grant_type=authorization_code" `
  -d "code=<CODE>" `
  -d "redirect_uri=http://localhost:8000/callback" `
  -d "client_id=photovault-spa" `
  -d "code_verifier=this-is-the-WRONG-verifier-deliberately"
```

Expected — the AS refuses to issue tokens:

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"detail":"invalid_grant: PKCE verification failed"}
```

And omitting the verifier entirely:

```powershell
curl.exe -i -X POST http://localhost:9000/token `
  -d "grant_type=authorization_code" -d "code=<CODE>" `
  -d "redirect_uri=http://localhost:8000/callback" -d "client_id=photovault-spa"
```

Expected:

```
HTTP/1.1 400 Bad Request
{"detail":"invalid_grant: code_verifier required (PKCE)"}
```

That rejection **is** the protection. An attacker who intercepted the code and challenge on the front channel still cannot produce a verifier that hashes to the stored challenge — so the stolen code is worthless to them.

---

## What You Learned

- **PKCE = a per-request secret to replace the missing client secret.** The client generates a random `code_verifier`, sends only `code_challenge = BASE64URL(SHA256(verifier))` on the front channel, and reveals the raw verifier only on the back channel at `/token`.
- **Encodings matter:** the challenge is the SHA-256 **digest bytes** base64url-encoded with padding stripped. A stray `=` is the #1 PKCE bug.
- **The AS binds the challenge to the code** at `/authorize`, then at `/token` recomputes `SHA256(verifier)` and compares in constant time. Mismatch or missing verifier → `invalid_grant`.
- **Why it defeats code interception:** the front channel only ever exposes a *hash*. SHA-256 is one-way, so an attacker who steals the code and challenge cannot derive the verifier needed to redeem the code.
- **Public clients** (SPA, mobile) have no secret and are authenticated *by PKCE alone*. Confidential clients can use PKCE too — and under **OAuth 2.1 every client must** ([[../10_OAUTH_2.1_AND_PRODUCTION]]). The implicit flow, which returned tokens straight to the browser, is gone precisely because it had no equivalent protection.

---

## Stretch Goals

1. **Enforce PKCE for public clients.** Make `/authorize` reject any request from `photovault-spa` that lacks a `code_challenge` (an anti-downgrade rule) and confirm the SPA still works.
2. **Reject `plain`.** Change the AS to only accept `code_challenge_method=S256` and return `invalid_request` for `plain` — matching OAuth 2.1 guidance.
3. **Show the mismatch visually.** Add a `/attack` route to the SPA client that deliberately swaps in a bad verifier at `/token` and renders the AS's `400` — an in-browser demo of the defense.
4. **Add PKCE to the confidential client too.** Retrofit `client.py` from [[LAB_02_AUTH_CODE_CLIENT]] to send a challenge/verifier *in addition* to its secret — the belt-and-suspenders posture OAuth 2.1 expects.
5. **Verify signatures for real.** Move on to [[LAB_04_RESOURCE_SERVER]], where the token you just obtained is validated properly (signature via JWKS, `aud`, `scope`) instead of merely decoded for display.
