# Lab 02 — Build the OAuth Client

> **Goal:** Build `client.py`, the confidential client `photovault-web`, and drive the **entire Authorization Code flow** against the mini Authorization Server you built in [[LAB_01_BUILD_MINI_AS]]. By the end you will have clicked "Login with PhotoVault" in a real browser, watched the front-channel redirects fly, exchanged a code for tokens over the back channel, and decoded the JWT your own AS minted.

---

## Objective

You already have an Authorization Server ([[LAB_01_BUILD_MINI_AS]]) that speaks `/authorize` and `/token`. It's useless without something to *talk* to it. In this lab you build that something: a small server-side web app that is the **Client** in OAuth terms.

Concretely, `client.py` will:

1. Show a home page with a **"Login with PhotoVault"** link.
2. On `/login`, generate an anti-CSRF `state`, stash it in the session, and **redirect the browser** to the AS's `/authorize` endpoint (this is the *front channel*).
3. On `/callback`, **verify `state`** (the CSRF check), then make a server-to-server `POST /token` call carrying the `client_secret` to trade the `code` for tokens (this is the *back channel*).
4. Store the tokens in the session and render them **decoded**.
5. On `/logout`, clear the session.

The whole point is to *feel* the front-channel / back-channel split from the code, not just read about it in [[../03_AUTHORIZATION_CODE_FLOW]].

---

## Prerequisites

- [[LAB_01_BUILD_MINI_AS]] complete — `auth_server.py` runs on `:9000` and issues RS256 JWTs.
- Python 3.11+ and the packages from [[LAB_00_SETUP]]:
  ```powershell
  pip install "fastapi>=0.110" "uvicorn[standard]>=0.29" "httpx>=0.27" "itsdangerous>=2.1" "python-jose[cryptography]>=3.3"
  ```
  (`itsdangerous` backs Starlette's `SessionMiddleware`; `python-jose` is only used to *decode* the JWT for display.)
- The client `photovault-web` is already registered in your AS with:
  - `client_id = photovault-web`
  - `client_secret = web-secret-123`
  - `redirect_uri = http://localhost:8000/callback`
  - `scope = openid profile photos:read photos:write`
- Test user `alice` / `password123`.
- Read the flow first: [[../03_AUTHORIZATION_CODE_FLOW]].

---

## What You're Building

```mermaid
flowchart LR
    U["👤 Browser"]
    C["📱 client.py<br/>photovault-web:8000<br/><i>confidential client</i>"]
    AS["🔑 auth_server.py<br/>:9000<br/><i>from Lab 01</i>"]

    U -->|"front channel<br/>redirects"| C
    U -->|"GET /authorize<br/>+ login"| AS
    C -->|"back channel<br/>POST /token + secret"| AS

    style U fill:#fef3c7,stroke:#d97706
    style C fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
```

The full round trip over time:

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 User / Browser"
    participant C as "📱 client.py<br/>photovault-web:8000"
    participant AS as "🔑 auth_server.py<br/>:9000"

    U->>C: GET / (home page)
    C-->>U: "Login with PhotoVault" link
    U->>C: GET /login
    Note over C: state = secrets.token_urlsafe<br/>session["oauth_state"] = state<br/>build /authorize URL
    C-->>U: 302 → /authorize?...&state=... (FRONT CHANNEL)
    U->>AS: GET /authorize (browser follows redirect)
    AS-->>U: Login page
    U->>AS: POST alice / password123 + Allow
    Note over AS: authenticate, record consent,<br/>mint single-use code bound to<br/>client_id + redirect_uri
    AS-->>U: 302 → /callback?code=...&state=...
    U->>C: GET /callback?code=...&state=...
    Note over C: verify state == session state<br/>(CSRF check) — pop it
    C->>AS: POST /token (BACK CHANNEL)<br/>code + client_id + client_secret + redirect_uri
    Note over AS: validate code (single-use, not expired),<br/>redirect_uri match, client_secret
    AS-->>C: 200 { access_token, refresh_token, id_token, ... }
    Note over C: store tokens in session,<br/>decode JWT for display
    C-->>U: Render tokens + decoded claims
```

> **The one thing to watch:** steps 5–11 travel *through the browser* — anyone watching the URL bar sees them. Step 12 (`POST /token`) never touches the browser; it's a direct server-to-server call carrying the `client_secret`. That asymmetry is the whole security model — see [[../03_AUTHORIZATION_CODE_FLOW]].

---

## Step 1 — Project skeleton and config

Create `photovault/client.py`. Start with the imports, config, and the app with session support.

```python
# photovault/client.py
import base64
import json
import secrets

import httpx
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, RedirectResponse
from starlette.middleware.sessions import SessionMiddleware

# ---- Config: matches the client registered in auth_server.py (Lab 01) ----
AS_BASE = "http://localhost:9000"          # Authorization Server
CLIENT_ID = "photovault-web"               # confidential client
CLIENT_SECRET = "web-secret-123"           # kept ONLY on this server, never in the browser
REDIRECT_URI = "http://localhost:8000/callback"
SCOPE = "openid profile photos:read photos:write"

AUTHORIZE_URL = f"{AS_BASE}/authorize"
TOKEN_URL = f"{AS_BASE}/token"

app = FastAPI(title="PhotoVault Client (photovault-web)")

# SessionMiddleware gives us a signed cookie-backed `request.session` dict.
# The signing key must be secret in production; a random dev key is fine here.
app.add_middleware(SessionMiddleware, secret_key=secrets.token_urlsafe(32))
```

**Why a session at all?** The `state` we generate in `/login` has to be remembered until `/callback` runs — a *different HTTP request*. The session (a signed cookie) is where we hold that value between the two hops. It's also where we'll park the tokens once we have them.

---

## Step 2 — The home page (`/`)

A trivial page. If we already have tokens in the session, show a link to view them; otherwise offer the login link.

```python
@app.get("/", response_class=HTMLResponse)
def home(request: Request):
    logged_in = "tokens" in request.session
    if logged_in:
        body = """
            <p>✅ You are connected to PhotoVault.</p>
            <p><a href="/photos">View my tokens &amp; claims</a></p>
            <p><a href="/logout">Log out</a></p>
        """
    else:
        body = '<p><a href="/login">🔑 Login with PhotoVault</a></p>'
    return f"""
    <html><body style="font-family: system-ui; max-width: 640px; margin: 40px auto">
      <h1>📸 PhotoVault Printing (photovault-web)</h1>
      {body}
    </body></html>
    """
```

---

## Step 3 — `/login`: start the flow (front channel out)

This is where the client kicks off the Authorization Code flow. Three things happen:

1. Generate a high-entropy `state` and **store it in the session**.
2. Build the `/authorize` URL with `response_type=code`, `client_id`, `redirect_uri`, `scope`, and `state`.
3. **302-redirect the browser** to that URL — handing control to the AS.

```python
from urllib.parse import urlencode


@app.get("/login")
def login(request: Request):
    # 1. Anti-CSRF state — unguessable, one per flow.
    state = secrets.token_urlsafe(24)
    request.session["oauth_state"] = state

    # 2. Build the front-channel authorization request.
    params = {
        "response_type": "code",       # "give me a CODE, not a token" -> selects Auth Code flow
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,  # must EXACTLY match what's registered at the AS
        "scope": SCOPE,
        "state": state,                # comes back unchanged; we verify it in /callback
    }
    authorize_url = f"{AUTHORIZE_URL}?{urlencode(params)}"

    # 3. Redirect the browser to the AS. Everything here is in the URL — that's fine,
    #    nothing secret travels on the front channel.
    return RedirectResponse(authorize_url, status_code=302)
```

> Notice there is **no `client_secret` anywhere in `/login`.** The secret must never touch the browser. It appears exactly once, in the back-channel `/token` call in the next step.

---

## Step 4 — `/callback`: verify state, then exchange the code (back channel)

The AS sends the browser back to `http://localhost:8000/callback?code=...&state=...`. Two jobs:

**Job 1 — the CSRF check.** Compare the returned `state` to the one in the session, in constant time, and *pop* it so it can't be replayed.

> **The attack this blocks (login CSRF / code injection):** without `state`, an attacker starts their *own* flow, grabs *their own* code, then tricks your logged-in victim's browser into hitting `/callback?code=<ATTACKER_CODE>`. The client blindly exchanges the attacker's code and now the victim's session is bound to the **attacker's** account — every photo the victim uploads flows to the attacker. Because the attacker never knew our per-session `state`, their forged callback carries the wrong `state` (or none) and we reject it before exchanging anything. Full write-up in [[../03_AUTHORIZATION_CODE_FLOW]] and [[../09_SECURITY_AND_ATTACKS]].

**Job 2 — the token exchange (back channel).** `POST /token` server-to-server with `grant_type=authorization_code`, the `code`, the `redirect_uri` (the AS cross-checks it), and — because we're a *confidential* client — the `client_id` + `client_secret`.

```python
@app.get("/callback", response_class=HTMLResponse)
async def callback(request: Request):
    err = request.query_params.get("error")
    if err:
        return HTMLResponse(f"<h1>Authorization failed</h1><p>{err}</p>", status_code=400)

    code = request.query_params.get("code")
    returned_state = request.query_params.get("state")

    # ---- Job 1: CSRF check. Pop → one-time use. Constant-time compare. ----
    expected_state = request.session.pop("oauth_state", None)
    if not expected_state or not returned_state or not secrets.compare_digest(
        returned_state, expected_state
    ):
        return HTMLResponse(
            "<h1>state mismatch — possible CSRF, request rejected</h1>",
            status_code=400,
        )
    if not code:
        return HTMLResponse("<h1>No code returned</h1>", status_code=400)

    # ---- Job 2: back-channel token exchange. The client_secret rides HERE, never the browser. ----
    data = {
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": REDIRECT_URI,   # must equal the one used at /authorize
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
    }
    async with httpx.AsyncClient() as http:
        resp = await http.post(TOKEN_URL, data=data)

    if resp.status_code != 200:
        return HTMLResponse(
            f"<h1>Token exchange failed ({resp.status_code})</h1><pre>{resp.text}</pre>",
            status_code=502,
        )

    tokens = resp.json()
    request.session["tokens"] = tokens
    return RedirectResponse("/photos", status_code=302)
```

---

## Step 5 — `/photos`: show what we got (decode the JWT)

Now that tokens are in the session, render them and **decode the access token** so you can *see* the claims your AS minted (`sub`, `scope`, `aud`, `exp`). We decode without verifying the signature here — we're just displaying it; real signature verification is the Resource Server's job in [[LAB_04_RESOURCE_SERVER]].

```python
def decode_jwt_payload(token: str) -> dict:
    """Decode a JWT payload for DISPLAY ONLY (no signature verification)."""
    try:
        payload_b64 = token.split(".")[1]
        payload_b64 += "=" * (-len(payload_b64) % 4)          # restore base64 padding
        return json.loads(base64.urlsafe_b64decode(payload_b64))
    except Exception as exc:  # noqa: BLE001
        return {"error": f"could not decode: {exc}"}


@app.get("/photos", response_class=HTMLResponse)
def photos(request: Request):
    tokens = request.session.get("tokens")
    if not tokens:
        return RedirectResponse("/login", status_code=302)

    access_claims = decode_jwt_payload(tokens.get("access_token", ""))
    id_claims = decode_jwt_payload(tokens["id_token"]) if tokens.get("id_token") else {}

    return f"""
    <html><body style="font-family: system-ui; max-width: 760px; margin: 40px auto">
      <h1>🎟️ Tokens issued to photovault-web</h1>
      <h3>Raw token response</h3>
      <pre style="background:#f4f4f5;padding:12px;overflow:auto">{json.dumps(tokens, indent=2)}</pre>
      <h3>Decoded access_token claims</h3>
      <pre style="background:#eff6ff;padding:12px;overflow:auto">{json.dumps(access_claims, indent=2)}</pre>
      <h3>Decoded id_token claims</h3>
      <pre style="background:#f0fdf4;padding:12px;overflow:auto">{json.dumps(id_claims, indent=2)}</pre>
      <p><a href="/logout">Log out</a></p>
    </body></html>
    """
```

---

## Step 6 — `/logout`: clear the session

```python
@app.get("/logout")
def logout(request: Request):
    request.session.clear()
    return RedirectResponse("/", status_code=302)
```

That's the whole client. `client.py` is now complete and runnable.

---

## Run It

Open **two** terminals.

**Terminal 1 — the Authorization Server (Lab 01):**

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

**Terminal 2 — the client:**

```powershell
cd photovault
uvicorn client:app --port 8000 --reload
```

Now drive the browser flow:

1. Open **http://localhost:8000/** → click **"Login with PhotoVault"**.
2. The browser is redirected to `http://localhost:9000/authorize?...`. Look at the URL bar — you can read every parameter: `response_type=code`, `client_id=photovault-web`, `redirect_uri`, `scope`, and your random `state`. This is the **front channel**: visible, untrusted.
3. Log in as **alice / password123** and click **Allow**.
4. The AS redirects you back to `http://localhost:8000/callback?code=...&state=...`. The client verifies `state`, then — invisibly, without any browser navigation you can see — makes the **back-channel** `POST /token` call carrying `web-secret-123`.
5. You land on `/photos`, which shows the raw token response and the **decoded** claims.

**What you should see on `/photos`** (values will differ; `sub`, `aud`, `scope`, `exp` are the parts that matter):

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 300,
  "refresh_token": "def50200a1b2c3d4e5f6...",
  "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "scope": "openid profile photos:read photos:write"
}
```

Decoded `access_token` claims:

```json
{
  "iss": "http://localhost:9000",
  "sub": "alice",
  "aud": "photovault-api",
  "scope": "openid profile photos:read photos:write",
  "client_id": "photovault-web",
  "iat": 1719863700,
  "exp": 1719864000
}
```

### See the back channel with your own eyes

Watch Terminal 2's logs — you'll see the `POST /token` request the *server* made to `:9000` never appears in your browser's network tab, only in the client's logs. That is literally the back channel.

### Prove the CSRF check works

Manually forge a callback with a bogus `state` (from a fresh terminal, so there's no matching session cookie):

```powershell
curl.exe "http://localhost:8000/callback?code=whatever&state=not-the-real-state"
```

Expected: **HTTP 400** with `state mismatch — possible CSRF, request rejected`. The client refuses to even attempt the token exchange. That's the CSRF defense doing its job.

---

## What You Learned

- A **Client** is just a small web app that (a) redirects the browser to the AS and (b) redeems the returned code for tokens over a back channel.
- **`state`** is generated *before* the redirect, stored in the session, and re-checked in `/callback` — this is the CSRF / code-injection defense. Use `secrets.compare_digest` and **pop** it (one-time use).
- The **front channel** (browser redirects to `/authorize` and back to `/callback`) carries only non-secret values in the URL. The **back channel** (`POST /token` via `httpx`) carries the `client_secret` and never touches the browser.
- A **confidential client** authenticates at `/token` with its `client_secret`. That secret is what makes a stolen front-channel `code` useless to an attacker.
- The tokens you got back are the same RS256 JWTs your Lab 01 AS mints — you decoded the `access_token` to see `sub`, `aud`, `scope`, `exp`.

---

## Stretch Goals

1. **Handle the deny path.** Click "Deny" on the consent screen and make `/callback` render a friendly message from the `error`/`error_description` query params (it already returns 400 — improve the wording).
2. **Add token expiry awareness.** On `/photos`, compare the `exp` claim to `time.time()` and show "expired" vs "valid for N more seconds".
3. **Call the API.** Once you finish [[LAB_04_RESOURCE_SERVER]], add a `/photos` fetch that sends `Authorization: Bearer <access_token>` to `http://localhost:7000/photos` and renders the JSON.
4. **Switch to PKCE.** This client is confidential. In [[LAB_03_PKCE]] you'll build the *public-client* variant (`photovault-spa`) that has no secret and proves itself with a code verifier instead.
5. **Store less in the cookie.** The signed session cookie currently holds the whole token response. Move tokens to a server-side store keyed by a session id — closer to a real Backend-for-Frontend pattern ([[../10_OAUTH_2.1_AND_PRODUCTION]]).
