# Capstone — PhotoVault: A Complete Delegated-Access App

> **Goal:** Assemble everything you built across this curriculum into one small-but-complete, secure system: **Alice** stores photos in **PhotoVault**, and a *third-party* app — **PrintShop** — wants to read Alice's photos to print them. Alice must **consent**, PrintShop must **never see Alice's password**, and no token may ever live in Alice's browser. You will stand up the Authorization Server, the Resource Server API, and a **Backend-For-Frontend (BFF)** for the browser, wire in **PKCE**, **refresh-token rotation with reuse detection**, **revocation**, and a full **security-hardening pass**, then drive the classic delegated-access flow end to end.

---

## Objective

This is the payoff lab. Instead of one isolated concept, you compose them:

- **The mini Authorization Server** with PKCE, discovery, and JWKS — from [[LAB_01_BUILD_MINI_AS]] + [[LAB_03_PKCE]].
- **The Resource Server** enforcing `aud` + scopes — from [[LAB_04_RESOURCE_SERVER]].
- **Refresh rotation, introspection, and revocation** — from [[LAB_07_REFRESH_AND_REVOKE]].
- A **new** piece you build here: the **PrintShop BFF**, a thin server you own that runs the OAuth flow for the browser, holds tokens **server-side**, and hands the browser only an `httpOnly` session cookie ([[../10_OAUTH_2.1_AND_PRODUCTION]]).
- A **hardening pass** that turns every attack in [[../09_SECURITY_AND_ATTACKS]] from "possible" into "structurally blocked."

**The story, precisely.** Alice's photos live in PhotoVault (the Resource Server). PrintShop is a *separate company's* web app. Alice visits PrintShop, clicks "Import from PhotoVault," and is bounced to PhotoVault's login + consent screen. She authenticates **to PhotoVault, not to PrintShop**, and approves the specific scope PrintShop asked for (`photos:read` only — PrintShop has no business writing). PhotoVault issues PrintShop a scoped, expiring access token. PrintShop reads Alice's photos and prints them. Alice can revoke PrintShop's access at any time, and PrintShop never once touched her password. **That is the entire reason OAuth exists** ([[../01_WHY_OAUTH]]).

---

## Architecture

Four moving parts. The BFF is the browser's *only* backend — tokens live behind it, never in front of it.

```mermaid
flowchart LR
    U["👤 Alice's Browser<br/><i>holds only a<br/>session cookie</i>"]

    subgraph PRINTSHOP["🖨️ PrintShop — the third-party client"]
        BFF["bff.py<br/>printshop-bff:8000<br/><i>confidential client + BFF</i><br/>PKCE · state · server-side tokens"]
    end

    subgraph PHOTOVAULT["📸 PhotoVault — Alice's data lives here"]
        AS["🔑 auth_server.py<br/>:9000<br/><i>PKCE · discovery · JWKS</i><br/>refresh rotation · revocation"]
        RS["🗄️ resource_server.py<br/>:7000<br/><i>GET/POST /photos</i><br/>validates JWT via JWKS<br/>aud=photovault-api · scopes"]
    end

    GOOG["☁️ Google<br/><i>optional upstream IdP</i>"]

    U -->|"1 . browse, click<br/>Import from PhotoVault"| BFF
    U -->|"2 . login + consent<br/>(front channel)"| AS
    BFF -->|"3 . POST /token<br/>code + verifier + secret<br/>(back channel)"| AS
    BFF -->|"4 . GET /photos<br/>Bearer access_token"| RS
    RS -->|"5 . fetch JWKS,<br/>verify signature"| AS
    AS -.->|"optional:<br/>Sign in with Google"| GOOG

    style U fill:#fef3c7,stroke:#d97706
    style BFF fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
    style GOOG fill:#e9d5ff,stroke:#7c3aed
```

- **PhotoVault AS (`:9000`)** — issues RS256 JWTs, enforces PKCE, publishes discovery (`/.well-known/openid-configuration`) and JWKS (`/jwks.json`), rotates refresh tokens with reuse detection, and honours revocation. This is the union of [[LAB_01_BUILD_MINI_AS]], [[LAB_03_PKCE]], and [[LAB_07_REFRESH_AND_REVOKE]].
- **PhotoVault API / RS (`:7000`)** — `GET /photos` (needs `photos:read`) and `POST /photos` (needs `photos:write`). Validates each token's signature against the AS's JWKS and checks `aud=photovault-api`, `iss`, `exp`. From [[LAB_04_RESOURCE_SERVER]].
- **PrintShop BFF (`:8000`)** — the third-party client. It is *confidential* (has a client secret) **and** acts as a BFF: it runs Authorization Code + PKCE, keeps tokens in a **server-side store**, and gives the browser only an `httpOnly` session cookie ([[../10_OAUTH_2.1_AND_PRODUCTION]]).
- **Google (optional)** — the AS can offer "Sign in with Google" as an *upstream* IdP so Alice authenticates to PhotoVault via Google, from [[LAB_10_GOOGLE_OIDC]]. PrintShop neither knows nor cares how Alice proved herself to PhotoVault.

---

## Prerequisites

- Labs [[LAB_01_BUILD_MINI_AS]], [[LAB_03_PKCE]], [[LAB_04_RESOURCE_SERVER]], and [[LAB_07_REFRESH_AND_REVOKE]] complete. This capstone *reuses those files* — you should already have a `photovault/auth_server.py` and `photovault/resource_server.py`.
- Python 3.11+ and the packages from [[LAB_00_SETUP]]:
  ```powershell
  pip install "fastapi>=0.110" "uvicorn[standard]>=0.29" "httpx>=0.27" "itsdangerous>=2.1" "python-jose[cryptography]>=3.3"
  ```
- Registered clients at the AS (already present from earlier labs):
  - **`printshop-bff`** — confidential third-party client. `client_secret = printshop-secret-xyz`, `redirect_uri = http://localhost:8000/callback`, allowed scope `photos:read` only.
  - (`photovault-web` / `photovault-spa` from earlier labs may coexist; the capstone uses `printshop-bff` to make the third-party story concrete.)
- Test user **`alice` / `password123`**.
- Read the two theory files this lab operationalizes: [[../10_OAUTH_2.1_AND_PRODUCTION]] and [[../09_SECURITY_AND_ATTACKS]].

> **New registration.** If your AS's client registry doesn't yet have `printshop-bff`, add it exactly as above — confidential, exact `redirect_uri`, scope-limited to `photos:read`. Registering PrintShop as a *distinct* client is what lets Alice see "**PrintShop** wants access" on the consent screen and revoke it independently of PhotoVault's own web app.

---

## Milestone 1 — Stand up the AS: PKCE + discovery + JWKS

This is your Lab 01/03 Authorization Server, running unchanged. The capstone only *depends* on four capabilities it already has; verify each is live before building on it.

| Capability | Endpoint | Why the capstone needs it |
|---|---|---|
| Authorization + PKCE | `GET /authorize` (accepts `code_challenge`, `S256`) | Binds the code to the BFF's verifier so an intercepted code is inert |
| Token exchange | `POST /token` (accepts `code_verifier`) | The back-channel redemption |
| Discovery | `GET /.well-known/openid-configuration` | Lets the RS and BFF *discover* the JWKS URI instead of hard-coding it |
| Signing keys | `GET /jwks.json` | The RS fetches the public key here to verify JWT signatures |

Start it and confirm discovery + JWKS resolve:

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

```powershell
# Discovery should list the endpoints below, incl. jwks_uri and code_challenge_methods_supported
curl.exe http://localhost:9000/.well-known/openid-configuration
# JWKS should return one RSA public key (kty=RSA, use=sig, an "n" and "e")
curl.exe http://localhost:9000/jwks.json
```

> **What "correct" looks like.** `openid-configuration` must advertise `"code_challenge_methods_supported": ["S256"]` and a `"jwks_uri"` of `http://localhost:9000/jwks.json`. The AS mints access tokens with `iss=http://localhost:9000`, `aud=photovault-api`, an `exp` ~5 minutes out, a `scope` claim, and `azp`/`client_id` identifying **which** client called — that last one is how the RS and your logs can tell "Alice via PrintShop" apart from "Alice via PhotoVault's own app" ([[../10_OAUTH_2.1_AND_PRODUCTION]]).

---

## Milestone 2 — Stand up the RS: enforce `aud` + scopes

This is your Lab 04 Resource Server, running unchanged. It is PhotoVault's actual API — it holds Alice's photos and it is the thing PrintShop ultimately calls. Its whole job is to trust *nothing* except a properly validated token.

Confirm it validates the full checklist before serving data. The core of `resource_server.py` from [[LAB_04_RESOURCE_SERVER]] looks like this:

```python
# photovault/resource_server.py  (from Lab 04 — shown for reference)
import httpx
from fastapi import FastAPI, Depends, HTTPException, Request, status
from jose import jwt

AS_BASE = "http://localhost:9000"
JWKS_URL = f"{AS_BASE}/jwks.json"
EXPECTED_ISS = "http://localhost:9000"
EXPECTED_AUD = "photovault-api"
ALLOWED_ALGS = ["RS256"]          # alg pinning — never trust the token's own header alone

app = FastAPI(title="PhotoVault API (Resource Server)")

_jwks_cache: dict | None = None


async def get_jwks() -> dict:
    global _jwks_cache
    if _jwks_cache is None:
        async with httpx.AsyncClient() as http:
            _jwks_cache = (await http.get(JWKS_URL)).json()
    return _jwks_cache


async def require_token(request: Request) -> dict:
    auth = request.headers.get("authorization", "")
    if not auth.startswith("Bearer "):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "missing bearer token")
    token = auth.split(" ", 1)[1]

    jwks = await get_jwks()
    try:
        # Verifies signature, iss, aud, exp — and ONLY RS256 is accepted.
        claims = jwt.decode(
            token,
            jwks,
            algorithms=ALLOWED_ALGS,   # pinned: blocks alg:none and RS256->HS256 confusion
            audience=EXPECTED_AUD,     # this token must be FOR the PhotoVault API
            issuer=EXPECTED_ISS,       # ...minted by OUR auth server
        )
    except Exception as exc:  # noqa: BLE001
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, f"invalid token: {exc}")
    return claims


def require_scope(needed: str):
    async def _dep(claims: dict = Depends(require_token)) -> dict:
        granted = set(claims.get("scope", "").split())
        if needed not in granted:
            raise HTTPException(
                status.HTTP_403_FORBIDDEN,
                f"token is missing required scope '{needed}'",
            )
        return claims
    return _dep


# In-memory "database" of Alice's photos.
PHOTOS = [
    {"id": 1, "title": "Sunset over the bay", "owner": "alice"},
    {"id": 2, "title": "Birthday cake",       "owner": "alice"},
]


@app.get("/photos")
async def list_photos(claims: dict = Depends(require_scope("photos:read"))):
    # Return only the caller's own photos.
    return [p for p in PHOTOS if p["owner"] == claims["sub"]]


@app.post("/photos")
async def add_photo(photo: dict, claims: dict = Depends(require_scope("photos:write"))):
    new = {"id": len(PHOTOS) + 1, "title": photo.get("title", "untitled"), "owner": claims["sub"]}
    PHOTOS.append(new)
    return new
```

Run it and prove it rejects the unauthenticated case:

```powershell
cd photovault
uvicorn resource_server:app --port 7000 --reload
```

```powershell
# No token → 401
curl.exe -i http://localhost:7000/photos
```

> **The load-bearing detail:** `POST /photos` requires `photos:write`, but PrintShop is only ever *granted* `photos:read`. So even if PrintShop's code tried to upload, the RS returns **403** — the scope check at the API is the last, non-bypassable line of defense. Consent limits what Alice *approved*; the RS enforces it on every call ([[LAB_04_RESOURCE_SERVER]], [[../07_SCOPES_AND_CONSENT]]).

---

## Milestone 3 — Build the PrintShop BFF

This is the new code. The BFF is PrintShop's server. The browser talks **only** to the BFF (`:8000`); the BFF talks to the AS and RS. Tokens are stored **server-side, keyed by an opaque session id** that lives in an `httpOnly` cookie — so there is nothing in the browser for XSS to steal ([[../09_SECURITY_AND_ATTACKS]], [[../10_OAUTH_2.1_AND_PRODUCTION]]).

### 3a — Config, server-side session store, and app

```python
# photovault/bff.py  — PrintShop's Backend-For-Frontend
import base64
import hashlib
import os
import secrets
import time
from urllib.parse import urlencode

import httpx
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, JSONResponse, RedirectResponse
from starlette.middleware.sessions import SessionMiddleware

# ---- PhotoVault AS/RS endpoints ----
AS_BASE = "http://localhost:9000"
RS_BASE = "http://localhost:7000"
AUTHORIZE_URL = f"{AS_BASE}/authorize"
TOKEN_URL = f"{AS_BASE}/token"
REVOKE_URL = f"{AS_BASE}/revoke"

# ---- PrintShop's registration at PhotoVault (third-party, confidential) ----
CLIENT_ID = "printshop-bff"
# Secrets come from the environment — never hard-code them (see Milestone 5).
CLIENT_SECRET = os.environ["PRINTSHOP_CLIENT_SECRET"]     # e.g. printshop-secret-xyz
REDIRECT_URI = "http://localhost:8000/callback"           # EXACT match registered at the AS
SCOPE = "photos:read"                                     # least privilege — read only

app = FastAPI(title="PrintShop (BFF)")

# The browser cookie carries ONLY an opaque session id (httpOnly, SameSite=Lax).
# Real tokens never go in this cookie — only the session id that keys them server-side.
app.add_middleware(
    SessionMiddleware,
    secret_key=os.environ.get("BFF_COOKIE_KEY", secrets.token_urlsafe(32)),
    https_only=False,          # True in production (Secure cookie); False for localhost http
    same_site="lax",
    session_cookie="printshop_sid",
)

# ---- Server-side token store: session_id -> {tokens, sub, ...}. ----
# In-memory for the lab; use Redis (see PLATFORM/REDIS) in production.
SESSIONS: dict[str, dict] = {}


def _b64url(raw: bytes) -> str:
    return base64.urlsafe_b64encode(raw).decode().rstrip("=")
```

### 3b — PKCE helpers

The BFF is confidential, but under OAuth 2.1 **PKCE is mandatory for every client**, so we generate a verifier/challenge on every flow ([[LAB_03_PKCE]], [[../10_OAUTH_2.1_AND_PRODUCTION]]).

```python
def make_pkce() -> tuple[str, str]:
    """Return (code_verifier, code_challenge) using the S256 method."""
    verifier = _b64url(secrets.token_bytes(32))                 # high-entropy, 43+ chars
    challenge = _b64url(hashlib.sha256(verifier.encode()).digest())
    return verifier, challenge
```

### 3c — Home + `/login`: start the flow (state + PKCE out the front channel)

```python
@app.get("/", response_class=HTMLResponse)
def home(request: Request):
    sid = request.session.get("sid")
    connected = sid in SESSIONS
    if connected:
        body = (
            "<p>✅ Connected to PhotoVault as <b>"
            + SESSIONS[sid]["sub"]
            + "</b>.</p>"
            '<p><a href="/photos">🖼️ Import &amp; print my PhotoVault photos</a></p>'
            '<p><a href="/logout">Disconnect PhotoVault</a></p>'
        )
    else:
        body = '<p><a href="/login">🔗 Import from PhotoVault</a></p>'
    return f"""
    <html><body style="font-family: system-ui; max-width: 640px; margin: 40px auto">
      <h1>🖨️ PrintShop</h1>
      <p><i>A third-party app that prints your photos. We never see your PhotoVault password.</i></p>
      {body}
    </body></html>
    """


@app.get("/login")
def login(request: Request):
    # Per-flow anti-CSRF state + PKCE, both stashed in the (server-side-backed) session.
    state = secrets.token_urlsafe(24)
    verifier, challenge = make_pkce()
    request.session["oauth_state"] = state
    request.session["pkce_verifier"] = verifier

    params = {
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,          # exact — the AS matches it character-for-character
        "scope": SCOPE,                        # photos:read only → drives the consent screen
        "state": state,                        # returned unchanged; verified in /callback
        "code_challenge": challenge,           # PKCE: the AS binds the code to this
        "code_challenge_method": "S256",       # never "plain"
    }
    # Everything here is public and travels through the browser — no secret on the front channel.
    return RedirectResponse(f"{AUTHORIZE_URL}?{urlencode(params)}", status_code=302)
```

### 3d — `/callback`: verify state, redeem code with the verifier, store tokens server-side

```python
@app.get("/callback")
async def callback(request: Request):
    if err := request.query_params.get("error"):
        return HTMLResponse(f"<h1>PhotoVault denied access</h1><p>{err}</p>", status_code=400)

    code = request.query_params.get("code")
    returned_state = request.query_params.get("state")

    # ---- CSRF check: pop the per-flow state and constant-time compare. ----
    expected_state = request.session.pop("oauth_state", None)
    verifier = request.session.pop("pkce_verifier", None)
    if not expected_state or not returned_state or not secrets.compare_digest(
        returned_state, expected_state
    ):
        return HTMLResponse("<h1>state mismatch — request rejected</h1>", status_code=400)
    if not code or not verifier:
        return HTMLResponse("<h1>missing code or verifier</h1>", status_code=400)

    # ---- Back-channel token exchange: code + PKCE verifier + client_secret. ----
    data = {
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": REDIRECT_URI,          # re-sent so the AS cross-checks it against the code
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,        # confidential client auth — never touches the browser
        "code_verifier": verifier,             # PKCE proof: SHA256(verifier) must equal the challenge
    }
    async with httpx.AsyncClient() as http:
        resp = await http.post(TOKEN_URL, data=data)
    if resp.status_code != 200:
        return HTMLResponse(
            f"<h1>token exchange failed ({resp.status_code})</h1><pre>{resp.text}</pre>",
            status_code=502,
        )
    tokens = resp.json()

    # ---- Store tokens SERVER-SIDE, keyed by an opaque session id. ----
    # The browser only ever receives the session id (in the httpOnly cookie).
    claims_sub = _peek_sub(tokens["access_token"])
    sid = secrets.token_urlsafe(32)
    SESSIONS[sid] = {
        "tokens": tokens,
        "sub": claims_sub,
        "obtained_at": time.time(),
    }
    request.session["sid"] = sid               # cookie now maps browser -> server-side tokens
    return RedirectResponse("/photos", status_code=302)


def _peek_sub(access_token: str) -> str:
    """Read the 'sub' from a JWT for display/keying ONLY — the RS does real verification."""
    payload_b64 = access_token.split(".")[1]
    payload_b64 += "=" * (-len(payload_b64) % 4)
    import json
    return json.loads(base64.urlsafe_b64decode(payload_b64)).get("sub", "unknown")
```

### 3e — `/photos`: the BFF proxies the API call, attaching the real token server-side

```python
@app.get("/photos", response_class=HTMLResponse)
async def photos(request: Request):
    sid = request.session.get("sid")
    if not sid or sid not in SESSIONS:
        return RedirectResponse("/login", status_code=302)

    access_token = await valid_access_token(sid)   # transparently refreshes if near expiry (3f)
    if access_token is None:
        request.session.clear()
        return RedirectResponse("/login", status_code=302)

    # The browser sent only a cookie. The BFF attaches the REAL bearer token here, server-side.
    async with httpx.AsyncClient() as http:
        resp = await http.get(
            f"{RS_BASE}/photos",
            headers={"Authorization": f"Bearer {access_token}"},
        )
    if resp.status_code != 200:
        return HTMLResponse(
            f"<h1>PhotoVault API said {resp.status_code}</h1><pre>{resp.text}</pre>",
            status_code=502,
        )

    rows = "".join(f"<li>🖼️ {p['title']}</li>" for p in resp.json())
    return f"""
    <html><body style="font-family: system-ui; max-width: 640px; margin: 40px auto">
      <h1>🖨️ Ready to print {SESSIONS[sid]['sub']}'s photos</h1>
      <ul>{rows}</ul>
      <p><i>PrintShop fetched these via the BFF — no token was ever in your browser.</i></p>
      <p><a href="/logout">Disconnect PhotoVault</a></p>
    </body></html>
    """
```

---

## Milestone 4 — Refresh rotation + logout/revocation

PrintShop should keep working across the short life of an access token *without* forcing Alice to re-consent, and "disconnect" must actually revoke access — not just forget the token locally ([[LAB_07_REFRESH_AND_REVOKE]], [[../10_OAUTH_2.1_AND_PRODUCTION]]).

### 4f — Transparent refresh (rotation-aware)

```python
def _exp(access_token: str) -> int:
    payload_b64 = access_token.split(".")[1]
    payload_b64 += "=" * (-len(payload_b64) % 4)
    import json
    return int(json.loads(base64.urlsafe_b64decode(payload_b64)).get("exp", 0))


async def valid_access_token(sid: str) -> str | None:
    """Return a usable access token, refreshing (with rotation) if it's within 30s of expiry."""
    sess = SESSIONS[sid]
    access_token = sess["tokens"]["access_token"]
    if _exp(access_token) - time.time() > 30:
        return access_token                       # still fresh

    refresh_token = sess["tokens"].get("refresh_token")
    if not refresh_token:
        return None
    async with httpx.AsyncClient() as http:
        resp = await http.post(
            TOKEN_URL,
            data={
                "grant_type": "refresh_token",
                "refresh_token": refresh_token,
                "client_id": CLIENT_ID,
                "client_secret": CLIENT_SECRET,
            },
        )
    if resp.status_code != 200:
        # AS refused (expired/revoked, or REUSE DETECTED → family revoked). Force re-auth.
        del SESSIONS[sid]
        return None

    # Rotation: the AS returns a NEW refresh token and retires the old one. Persist both.
    new_tokens = resp.json()
    sess["tokens"]["access_token"] = new_tokens["access_token"]
    if "refresh_token" in new_tokens:            # rotated refresh token replaces the old one
        sess["tokens"]["refresh_token"] = new_tokens["refresh_token"]
    return new_tokens["access_token"]
```

### 4g — Logout: revoke at the AS, then clear the server session

```python
@app.get("/logout")
async def logout(request: Request):
    sid = request.session.get("sid")
    if sid and sid in SESSIONS:
        refresh_token = SESSIONS[sid]["tokens"].get("refresh_token")
        # 1. REVOKE the refresh token at the AS (RFC 7009) so no new access tokens can be minted.
        if refresh_token:
            async with httpx.AsyncClient() as http:
                await http.post(
                    REVOKE_URL,
                    data={
                        "token": refresh_token,
                        "token_type_hint": "refresh_token",
                        "client_id": CLIENT_ID,
                        "client_secret": CLIENT_SECRET,
                    },
                )
        # 2. Drop the server-side tokens.
        del SESSIONS[sid]
    # 3. Clear the browser cookie/session.
    request.session.clear()
    return RedirectResponse("/", status_code=302)
```

> **Why revoke *and* clear.** Clearing the cookie alone just makes PrintShop stop *sending* the token — a copy of the refresh token would still mint fresh access tokens. Revoking the refresh token at the AS is what actually stops the bleeding; the already-issued access token then dies on its own within minutes because its `exp` is short. This is exactly the "logout is hard" problem from [[../10_OAUTH_2.1_AND_PRODUCTION]].

---

## Milestone 5 — Security hardening pass

Now walk the deployment against [[../09_SECURITY_AND_ATTACKS]] and [[../10_OAUTH_2.1_AND_PRODUCTION]] and confirm each defense is *actively on*, not merely assumed.

| Hardening | Where enforced | Attack it closes |
|---|---|---|
| **PKCE `S256` on every flow** | BFF `make_pkce()` + AS binds code to challenge | Code interception / injection |
| **`state` per flow, popped + constant-time compared** | BFF `/callback` | CSRF / login-code injection |
| **Exact `redirect_uri` match** | AS registry (no wildcards) | `redirect_uri` manipulation / open redirect |
| **Signature + `aud` + `iss` + `exp` verified** | RS `require_token` | Forged / cross-service token replay |
| **Algorithm pinned to `RS256`** | RS `ALLOWED_ALGS=["RS256"]` | `alg:none`, RS256→HS256 confusion |
| **Scope enforced at the API** | RS `require_scope` | Over-privileged access (write via a read grant) |
| **Refresh rotation + reuse detection** | AS + BFF `valid_access_token` | Refresh-token theft |
| **No tokens in the browser** | BFF server-side `SESSIONS`, `httpOnly` cookie | XSS token exfiltration |
| **Revocation on logout** | BFF `/logout` → AS `/revoke` | Lingering access after "logout" |
| **Secrets from env vars** | `os.environ["PRINTSHOP_CLIENT_SECRET"]` | Secret leakage in source control |
| **Short access-token TTL (~5 min)** | AS token minting | Bounded replay window |
| **Consent required for third-party** | AS consent screen for `printshop-bff` | Silent over-broad delegation |

Two hardening steps are worth writing out because they are easy to leave implicit:

**Secrets in env vars.** The BFF reads `PRINTSHOP_CLIENT_SECRET` and `BFF_COOKIE_KEY` from the environment — never literals in the file. Set them before launch:

```powershell
$env:PRINTSHOP_CLIENT_SECRET = "printshop-secret-xyz"
$env:BFF_COOKIE_KEY = python -c "import secrets;print(secrets.token_urlsafe(32))"
```

**Security headers.** Add a middleware to the BFF so the browser side is locked down (`Referrer-Policy` stops the code/URL leaking via `Referer`; a strict `CSP` shrinks the XSS surface that the BFF pattern already defends against). In production also flip the session cookie to `Secure` (`https_only=True`) and serve over HTTPS.

```python
@app.middleware("http")
async def security_headers(request: Request, call_next):
    resp = await call_next(request)
    resp.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    resp.headers["X-Content-Type-Options"] = "nosniff"
    resp.headers["Content-Security-Policy"] = "default-src 'self'"
    return resp
```

---

## End-to-End Flow

The full delegated-access dance, over time. Watch where the secret and the tokens live: PrintShop's secret and Alice's tokens stay on the back channel and server-side; Alice's browser only ever carries a session cookie.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as "👤 Alice"
    participant Browser as "🌐 Browser<br/>(cookie only)"
    participant BFF as "🖨️ PrintShop BFF<br/>:8000"
    participant AS as "🔑 PhotoVault AS<br/>:9000"
    participant RS as "🗄️ PhotoVault API<br/>:7000"

    Alice->>Browser: click "Import from PhotoVault"
    Browser->>BFF: GET /login
    Note over BFF: state = token_urlsafe<br/>verifier,challenge = PKCE S256<br/>stash both server-side
    BFF-->>Browser: 302 to AS /authorize<br/>+ state + code_challenge (FRONT CHANNEL)
    Browser->>AS: GET /authorize (browser follows)
    AS-->>Browser: PhotoVault login page
    Alice->>AS: authenticate alice / password123
    AS-->>Browser: Consent: "PrintShop wants photos:read"
    Alice->>AS: Allow
    Note over AS: bind single-use code to<br/>printshop-bff + redirect_uri<br/>+ code_challenge
    AS-->>Browser: 302 /callback?code&state
    Browser->>BFF: GET /callback?code&state
    Note over BFF: verify state (CSRF), pop verifier
    BFF->>AS: POST /token (BACK CHANNEL)<br/>code + verifier + client_secret
    Note over AS: validate PKCE, redirect_uri,<br/>secret, single-use code
    AS-->>BFF: access_token + refresh_token
    Note over BFF: store tokens server-side<br/>set httpOnly session cookie
    BFF-->>Browser: 302 /photos + Set-Cookie sid
    Browser->>BFF: GET /photos (cookie only)
    Note over BFF: refresh if near exp,<br/>attach real Bearer token
    BFF->>RS: GET /photos + Bearer access_token
    RS->>AS: fetch JWKS (cached)
    Note over RS: verify sig + aud + iss + exp,<br/>require scope photos:read
    RS-->>BFF: 200 Alice's photos
    BFF-->>Browser: rendered photos (no token exposed)
```

---

## Token Lifecycle

What happens to Alice's access and refresh tokens across the running app — issuance, use, silent rotation, and revocation on logout.

```mermaid
stateDiagram-v2
    [*] --> Consented: Alice approves<br/>PrintShop photos:read
    Consented --> Active: AS issues<br/>access + refresh token

    Active --> Active: BFF calls RS<br/>(token still fresh)
    Active --> NearExpiry: exp within 30s

    NearExpiry --> Refreshing: BFF POST /token<br/>grant_type=refresh_token
    Refreshing --> Active: AS rotates:<br/>new access + new refresh<br/>(old refresh retired)
    Refreshing --> Revoked: reuse detected OR<br/>refresh expired/revoked<br/>→ family revoked

    Active --> Expired: access token exp<br/>passes, no refresh
    Expired --> Refreshing: BFF still holds<br/>a valid refresh token

    Active --> Revoked: Alice clicks<br/>"Disconnect" → /revoke
    Revoked --> [*]: session cleared,<br/>re-consent required
    Expired --> [*]: nothing left to use
```

---

## Run It

You need **three** terminals (four if you add Google upstream). All commands run from the `photovault/` folder.

**Terminal 1 — PhotoVault Authorization Server (Labs 01/03/07):**

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

**Terminal 2 — PhotoVault API / Resource Server (Lab 04):**

```powershell
cd photovault
uvicorn resource_server:app --port 7000 --reload
```

**Terminal 3 — PrintShop BFF (this lab). Set secrets first:**

```powershell
cd photovault
$env:PRINTSHOP_CLIENT_SECRET = "printshop-secret-xyz"
$env:BFF_COOKIE_KEY = python -c "import secrets;print(secrets.token_urlsafe(32))"
uvicorn bff:app --port 8000 --reload
```

Now drive the delegated-access story in the browser:

1. Open **http://localhost:8000/** — this is **PrintShop**, a third party. Click **"Import from PhotoVault."**
2. You are redirected to **http://localhost:9000/authorize?...**. Read the URL bar: `client_id=printshop-bff`, `scope=photos:read`, your random `state`, and a `code_challenge` (`S256`). No secret, no token — this is the front channel.
3. Log in as **alice / password123**. The consent screen says **"PrintShop wants photos:read."** Note you are authenticating *to PhotoVault*, and PrintShop never sees the password. Click **Allow.**
4. PhotoVault redirects to **http://localhost:8000/callback?code=...&state=...**. The BFF verifies `state`, then makes the invisible **back-channel** `POST /token` carrying `printshop-secret-xyz` **and** the PKCE `code_verifier`.
5. You land on **/photos** showing Alice's photo titles. The BFF fetched them from `:7000` with a real bearer token — **which never entered your browser.**

### Prove the security properties

```powershell
# (a) No token in the browser — the cookie is opaque and httpOnly.
#     Open DevTools → Application → Cookies. You see printshop_sid, NOT a JWT.

# (b) The RS enforces scope: PrintShop has photos:read only, so a write is 403 even with a valid token.
#     (Grab a token from the BFF logs / a debug route, then:)
curl.exe -i -X POST http://localhost:7000/photos -H "Authorization: Bearer <printshop-access-token>" -H "Content-Type: application/json" -d "{\"title\":\"hack\"}"
# Expected: 403  token is missing required scope 'photos:write'

# (c) CSRF check: a forged callback with the wrong state is rejected before any exchange.
curl.exe -i "http://localhost:8000/callback?code=whatever&state=not-the-real-state"
# Expected: 400  state mismatch — request rejected

# (d) Revocation on logout: after clicking "Disconnect", the old refresh token is dead.
curl.exe -i -X POST http://localhost:9000/token -d "grant_type=refresh_token&refresh_token=<old-rt>&client_id=printshop-bff&client_secret=printshop-secret-xyz"
# Expected: 400/401 — the AS refuses; reuse of a revoked token also revokes the family.
```

### Optional — "Sign in with Google" upstream

Point the AS's login page at Google as an upstream IdP ([[LAB_10_GOOGLE_OIDC]]). Alice then proves herself to PhotoVault *via Google*, but **nothing about PrintShop changes** — it still just gets a PhotoVault access token for `photos:read`. This cleanly demonstrates the separation of concerns: how the user authenticated to the AS is invisible to the client.

---

## Acceptance Criteria

- [ ] **PKCE enforced** — the BFF sends `code_challenge` (`S256`) on `/authorize` and `code_verifier` on `/token`; the AS rejects a token exchange whose verifier doesn't hash to the challenge.
- [ ] **`state` validated** — every `/callback` pops the per-flow `state` and constant-time compares it; a mismatch is rejected *before* the code is touched.
- [ ] **Exact `redirect_uri` match** — the AS matches `http://localhost:8000/callback` character-for-character; no wildcards or prefixes are accepted.
- [ ] **JWT fully verified at the RS** — signature (via JWKS), `aud=photovault-api`, `iss=http://localhost:9000`, and `exp` are all checked on every request.
- [ ] **Scope enforced at the RS** — `GET /photos` requires `photos:read`; `POST /photos` requires `photos:write` and returns 403 for PrintShop's read-only token.
- [ ] **Refresh rotation with reuse detection** — refreshing returns a new refresh token and retires the old; replaying a retired token revokes the whole family.
- [ ] **No tokens in the browser** — the browser holds only an opaque `httpOnly` session cookie; DevTools shows no JWT anywhere client-side.
- [ ] **Revocation works** — `/logout` calls the AS `/revoke` endpoint; the revoked refresh token can no longer mint access tokens.
- [ ] **Logout clears the server session** — the server-side token entry is deleted and the cookie cleared.
- [ ] **Secrets in env vars** — `PRINTSHOP_CLIENT_SECRET` and the cookie key come from the environment, never from source.
- [ ] **Algorithm pinned** — the RS accepts only `RS256`; `alg:none` and HS256-confusion tokens are rejected.
- [ ] **Consent required for the third-party client** — Alice sees and must approve "PrintShop wants photos:read" before any token is issued.

---

## What You Learned

- **Delegated access is the whole point.** A third party (PrintShop) acted on Alice's behalf against PhotoVault's API, scoped to exactly what she approved, and never saw her password — the anti-pattern OAuth was invented to kill ([[../01_WHY_OAUTH]]).
- **The BFF is how browsers do OAuth safely.** Tokens live server-side keyed by an opaque session id; the browser holds only an `httpOnly` cookie, so XSS has nothing to steal and refresh tokens never touch JavaScript ([[../10_OAUTH_2.1_AND_PRODUCTION]]).
- **Every layer enforces its own invariant.** Consent limits what Alice *approved*; the AS binds and signs; the RS independently verifies signature/`aud`/`iss`/`exp` and enforces scope. No single component is trusted to be enough — defense is layered ([[LAB_04_RESOURCE_SERVER]]).
- **PKCE is universal now.** Even a confidential client runs it, because it defeats code injection/interception regardless of client type ([[LAB_03_PKCE]], [[../10_OAUTH_2.1_AND_PRODUCTION]]).
- **Logout in token systems is revocation, not forgetting.** You revoke the refresh token to stop new access tokens and rely on short TTLs to age out the live one ([[LAB_07_REFRESH_AND_REVOKE]]).
- **The hardening checklist maps one-to-one to real attacks** — `state`, exact redirect, alg pinning, rotation with reuse detection, and short TTLs each close a specific entry in [[../09_SECURITY_AND_ATTACKS]].

---

## Stretch Goals

1. **Swap the mini-AS for Keycloak.** Replace your hand-built `auth_server.py` with a real enterprise IdP ([[LAB_08_KEYCLOAK]]). Register `printshop-bff` as a Keycloak client, point the BFF's `AS_BASE` at the realm's discovery document, and the RS's JWKS URL at Keycloak's JWKS — nothing else in PrintShop should need to change. That "nothing else changes" is the payoff of building to the standard.
2. **Add DPoP sender-constrained tokens.** Make the BFF generate a key pair and send a signed `DPoP` proof alongside each request; have the RS verify the token's `cnf.jkt` thumbprint matches the proof's key ([[../09_SECURITY_AND_ATTACKS]]). Now a stolen access token is useless without the private key — closing the bearer-replay hole.
3. **Add a second resource server with audience-restricted tokens.** Stand up a "PhotoVault Albums API" (`aud=albums-api`) alongside the photos API. Confirm a token minted for `photovault-api` is **rejected** by the albums API's `aud` check, and use down-scoped, per-audience tokens (or RFC 8693 token exchange) so no over-broad token is replayed across services ([[../10_OAUTH_2.1_AND_PRODUCTION]]).
4. **Move the session store to Redis.** Replace the in-memory `SESSIONS` dict with a Redis-backed store so the BFF can scale horizontally and survive restarts — the production shape of the BFF pattern (see `PLATFORM/REDIS`).
