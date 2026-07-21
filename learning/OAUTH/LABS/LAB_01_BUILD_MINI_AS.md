# Lab 01 — Build Your Own Authorization Server

> **Goal:** Build a real OAuth 2.0 **Authorization Server** from scratch — `/authorize` (login + consent + code) and `/token` (code → signed RS256 JWTs) — and watch a client exchange a code for tokens you minted yourself.

Related theory: [[../00_CURRICULUM]] · [[../03_AUTHORIZATION_CODE_FLOW]] · [[../06_TOKENS_DEEP]] · [[../08_OIDC]]
Prev: [[LAB_00_SETUP]] · Next: [[LAB_02_AUTH_CODE_CLIENT]] · Later: [[LAB_03_PKCE]] · [[LAB_05_CLIENT_CREDENTIALS]]

---

## Objective

This is the cornerstone lab. You will build `photovault/auth_server.py` — the **:9000** service — implementing the **Authorization Code** grant end to end:

- Generate an **RSA keypair at startup** and publish it as a **JWKS** (with a `kid`).
- Serve **OIDC discovery** (`/.well-known/openid-configuration`) and **`/.well-known/jwks.json`**.
- `GET /authorize`: validate the request, render a **login + consent** page.
- `POST /authorize`: authenticate the user, mint a **single-use, short-lived authorization code**, redirect back with `code` + `state`.
- `POST /token`: authenticate the **confidential client**, verify the code, and issue a signed **access token** (RS256 JWT) plus an **id_token** when `openid` scope is present.

Everything else (PKCE, client-credentials, device flow, refresh/revoke) hangs off this skeleton in later labs. Get this one right and the rest are variations.

---

## Prerequisites

- Finished [[LAB_00_SETUP]]: venv active, pinned deps installed, `photovault/` folder in place.
- The theory in [[../03_AUTHORIZATION_CODE_FLOW]] (front channel vs. back channel, `state`, `redirect_uri` matching) and [[../06_TOKENS_DEEP]] (JWT structure, RS256, JWKS).
- A browser + a second terminal for `curl.exe`/httpx.

---

## What You're Building

### The flow this server implements

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 Alice (browser)"
    participant AS as "🔑 auth_server.py :9000"
    participant C as "📱 Client :8000"

    Note over U,AS: FRONT CHANNEL (browser redirects)
    U->>AS: GET /authorize?client_id&redirect_uri&scope&state
    AS->>AS: validate client_id + redirect_uri (exact) + scope
    AS-->>U: 200 login + consent HTML
    U->>AS: POST /authorize (username, password, Allow)
    AS->>AS: authenticate user, mint single-use code
    AS-->>U: 302 redirect_uri?code=...&state=...
    U->>C: browser follows redirect to Client callback

    Note over C,AS: BACK CHANNEL (server-to-server, no browser)
    C->>AS: POST /token (grant_type=authorization_code,<br/>code, redirect_uri, client_id+secret)
    AS->>AS: auth client, verify code (unused, unexpired,<br/>redirect_uri + client match), burn code
    AS->>AS: sign access_token (RS256) + id_token
    AS-->>C: 200 {access_token, id_token, token_type, expires_in, scope}
```

### Where this server sits

```mermaid
flowchart LR
    U["👤 Alice<br/>browser"]
    subgraph AS["🔑 auth_server.py — :9000 (this lab)"]
        D[".well-known/*<br/>discovery + JWKS"]
        AZ["/authorize<br/>login + consent + code"]
        TK["/token<br/>code to signed JWTs"]
    end
    C["📱 Client :8000<br/>LAB_02"]
    RS["🗄️ Resource Server :7000<br/>LAB_04"]

    U --> AZ
    C --> TK
    RS -->|"fetch JWKS to verify"| D

    style AS fill:#dcfce7,stroke:#16a34a
    style U fill:#fef3c7,stroke:#d97706
    style C fill:#dbeafe,stroke:#2563eb
    style RS fill:#fce7f3,stroke:#db2777
```

---

## Step 1 — Startup: RSA keypair + JWKS

The AS signs tokens with a private key it generates at boot; everyone else *verifies* with the matching public key, published as a **JWKS** at a well-known URL. Asymmetric (RS256) means the Resource Server can validate a token **without ever holding a secret** — it just needs the public key. That's the whole reason production OAuth uses RS256, not HS256.

A JWKS entry publishes the RSA public key as two base64url big integers: `n` (modulus) and `e` (exponent), tagged with a `kid` (key id) so clients know *which* key signed a given token (the `kid` also appears in each JWT's header).

```python
# photovault/auth_server.py  (part 1 of 5)
"""
PhotoVault Authorization Server — Lab 01
Implements the OAuth 2.0 Authorization Code grant end-to-end with RS256 JWTs.
Run:  uvicorn auth_server:app --port 9000 --reload
"""
import time
import uuid
import base64
import secrets
import urllib.parse
from typing import Optional

import jwt  # PyJWT
from fastapi import FastAPI, Form, HTTPException, Header
from fastapi.responses import HTMLResponse, RedirectResponse, JSONResponse
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization

# --------------------------------------------------------------------------- #
# Configuration & seed data (in-memory — resets on restart)
# --------------------------------------------------------------------------- #
ISSUER = "http://localhost:9000"
ACCESS_TOKEN_TTL = 5 * 60      # 5 minutes
ID_TOKEN_TTL = 5 * 60
AUTH_CODE_TTL = 60             # 1 minute — codes are short-lived by design

USERS = {
    "alice": {
        "password": "password123",
        "sub": "user-alice",
        "name": "Alice Doe",
        "email": "alice@example.com",
    }
}

CLIENTS = {
    "photovault-web": {
        "client_secret": "web-secret-123",
        "redirect_uris": ["http://localhost:8000/callback"],
        "scopes": {"openid", "profile", "photos:read", "photos:write"},
        "public": False,
    },
    "photovault-spa": {
        "client_secret": None,  # public client, PKCE (LAB_03)
        "redirect_uris": ["http://localhost:8000/callback"],
        "scopes": {"openid", "profile", "photos:read"},
        "public": True,
    },
}

AUTH_CODES: dict = {}      # code -> {client_id, redirect_uri, scope, sub, nonce, code_challenge, exp, used}
REFRESH_TOKENS: dict = {}  # (populated in LAB_07)
DEVICE_CODES: dict = {}    # (populated in LAB_06)

# --------------------------------------------------------------------------- #
# RSA keypair + JWKS, generated once at startup
# --------------------------------------------------------------------------- #
_private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
_public_key = _private_key.public_key()
KID = "photovault-key-1"

# PEM the private key so PyJWT can sign with it.
PRIVATE_PEM = _private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption(),
)


def _b64url_uint(val: int) -> str:
    """Encode a big int as base64url (no padding) — JWKS format for n and e."""
    length = (val.bit_length() + 7) // 8
    return base64.urlsafe_b64encode(val.to_bytes(length, "big")).rstrip(b"=").decode()


def build_jwks() -> dict:
    numbers = _public_key.public_numbers()
    return {
        "keys": [
            {
                "kty": "RSA",
                "use": "sig",
                "alg": "RS256",
                "kid": KID,
                "n": _b64url_uint(numbers.n),
                "e": _b64url_uint(numbers.e),
            }
        ]
    }


JWKS = build_jwks()

app = FastAPI(title="PhotoVault Authorization Server")
```

> **Why generate the key in memory?** It keeps the lab zero-config, and it *forces* the Resource Server (in [[LAB_04_RESOURCE_SERVER]]) to fetch the JWKS dynamically — which is exactly how real clients discover a rotating key. The catch: **every restart mints a new key**, so tokens issued before a restart stop verifying. Fine for labs; the [[LAB_00_SETUP]] stretch goal shows how to persist the key.

---

## Step 2 — Discovery + JWKS endpoints

Two GET endpoints let any client *auto-configure* against your AS. `/.well-known/openid-configuration` is the OIDC discovery document (advertises every endpoint + supported features); `/.well-known/jwks.json` publishes the public key. Real clients read these instead of hardcoding URLs.

```python
# photovault/auth_server.py  (part 2 of 5)

# --------------------------------------------------------------------------- #
# Discovery + JWKS
# --------------------------------------------------------------------------- #
@app.get("/.well-known/openid-configuration")
def discovery():
    return {
        "issuer": ISSUER,
        "authorization_endpoint": f"{ISSUER}/authorize",
        "token_endpoint": f"{ISSUER}/token",
        "jwks_uri": f"{ISSUER}/.well-known/jwks.json",
        "response_types_supported": ["code"],
        "grant_types_supported": ["authorization_code"],
        "subject_types_supported": ["public"],
        "id_token_signing_alg_values_supported": ["RS256"],
        "scopes_supported": ["openid", "profile", "photos:read", "photos:write"],
        "token_endpoint_auth_methods_supported": [
            "client_secret_basic",
            "client_secret_post",
        ],
        "code_challenge_methods_supported": ["S256"],  # used in LAB_03
    }


@app.get("/.well-known/jwks.json")
def jwks():
    return JWKS
```

---

## Step 3 — `GET /authorize`: validate + render login/consent

This is the **front channel** — it runs in the user's browser. The server's job here is to *validate the request strictly* and then show a login form. The two validations that matter most for security:

- **`redirect_uri` must be an exact registered match.** This is the #1 defense against open-redirect / token-theft attacks. If it doesn't match, we **do not redirect** — we return a plain 400. (Redirecting an unvalidated URI is the vulnerability itself.)
- **Every requested scope must be allowed for the client.** Scope creep is caught here.

The login form carries `state`, `scope`, `redirect_uri`, `client_id`, `nonce`, and the (empty for now) `code_challenge` fields forward as hidden inputs so the POST has everything it needs. PKCE fields ride along unused until [[LAB_03_PKCE]].

```python
# photovault/auth_server.py  (part 3 of 5)

# --------------------------------------------------------------------------- #
# /authorize — GET renders login+consent, POST authenticates & issues a code
# --------------------------------------------------------------------------- #
LOGIN_PAGE = """
<!doctype html>
<html><head><meta charset="utf-8"><title>PhotoVault — Sign in</title>
<style>
 body{{font-family:system-ui,sans-serif;background:#f8fafc;display:flex;
      justify-content:center;padding-top:60px}}
 .card{{background:#fff;border:1px solid #e2e8f0;border-radius:12px;
        padding:28px 32px;width:340px;box-shadow:0 4px 14px rgba(0,0,0,.06)}}
 h1{{font-size:20px;margin:0 0 4px}} .sub{{color:#64748b;font-size:13px;margin-bottom:18px}}
 label{{display:block;font-size:13px;margin:12px 0 4px;color:#334155}}
 input{{width:100%;padding:9px;border:1px solid #cbd5e1;border-radius:8px;box-sizing:border-box}}
 .scopes{{background:#f1f5f9;border-radius:8px;padding:12px;margin:16px 0;font-size:13px}}
 .scopes code{{background:#e2e8f0;padding:1px 6px;border-radius:4px}}
 button{{width:100%;margin-top:16px;padding:11px;border:0;border-radius:8px;
         background:#2563eb;color:#fff;font-size:15px;cursor:pointer}}
 .err{{color:#dc2626;font-size:13px;margin-top:10px}}
</style></head><body>
<div class="card">
  <h1>Sign in to PhotoVault</h1>
  <div class="sub"><b>{client_id}</b> wants to access your account.</div>
  <div class="scopes">This app is requesting:<br>{scope_list}</div>
  {error_html}
  <form method="post" action="/authorize">
    <label>Username</label>
    <input name="username" autocomplete="username" value="alice">
    <label>Password</label>
    <input name="password" type="password" autocomplete="current-password">
    <input type="hidden" name="client_id" value="{client_id}">
    <input type="hidden" name="redirect_uri" value="{redirect_uri}">
    <input type="hidden" name="scope" value="{scope}">
    <input type="hidden" name="state" value="{state}">
    <input type="hidden" name="nonce" value="{nonce}">
    <input type="hidden" name="code_challenge" value="{code_challenge}">
    <input type="hidden" name="code_challenge_method" value="{code_challenge_method}">
    <button type="submit">Allow access</button>
  </form>
</div></body></html>
"""


def _render_login(client_id, redirect_uri, scope, state, nonce,
                  code_challenge, code_challenge_method, error=""):
    scope_items = "".join(f"<div>• <code>{s}</code></div>" for s in scope.split())
    error_html = f'<div class="err">{error}</div>' if error else ""
    return LOGIN_PAGE.format(
        client_id=client_id, redirect_uri=redirect_uri, scope=scope,
        state=state or "", nonce=nonce or "",
        code_challenge=code_challenge or "", code_challenge_method=code_challenge_method or "",
        scope_list=scope_items, error_html=error_html,
    )


@app.get("/authorize", response_class=HTMLResponse)
def authorize_get(
    response_type: str,
    client_id: str,
    redirect_uri: str,
    scope: str = "",
    state: str = "",
    nonce: str = "",
    code_challenge: str = "",
    code_challenge_method: str = "",
):
    # 1. Validate the client exists.
    client = CLIENTS.get(client_id)
    if not client:
        raise HTTPException(400, "unknown client_id")
    # 2. redirect_uri must be an EXACT registered match (anti open-redirect).
    if redirect_uri not in client["redirect_uris"]:
        raise HTTPException(400, "redirect_uri not registered for this client")
    # 3. We only support the authorization code flow here.
    if response_type != "code":
        return _redirect_error(redirect_uri, state, "unsupported_response_type")
    # 4. Every requested scope must be allowed for this client.
    requested = set(scope.split())
    if not requested.issubset(client["scopes"]):
        return _redirect_error(redirect_uri, state, "invalid_scope")

    return HTMLResponse(
        _render_login(client_id, redirect_uri, scope, state, nonce,
                      code_challenge, code_challenge_method)
    )
```

> **Why validate `redirect_uri` *before* anything else, and never redirect on failure?** Because the redirect target is attacker-controllable input. If you redirect errors to an unvalidated URI, you've built an open redirector and, worse, a place to leak codes. Only *known-good* URIs ever receive a redirect. Bad `client_id`/`redirect_uri` → a blunt 400 the user sees, not a redirect. More in [[../09_SECURITY_AND_ATTACKS]].

---

## Step 4 — `POST /authorize`: authenticate + mint the code

The user submitted the form. Re-validate the client/redirect (never trust a round-trip), check the password with a **constant-time compare** (`secrets.compare_digest` — resists timing attacks), then mint a **random, single-use, 60-second** authorization code. We stash everything the `/token` call will need to verify later — including which `redirect_uri` and `client_id` this code belongs to, and the `nonce` for the id_token.

On success: a **302 redirect** back to the client's `redirect_uri` with `code` and the echoed `state`.

```python
# photovault/auth_server.py  (part 4 of 5)

@app.post("/authorize")
def authorize_post(
    username: str = Form(...),
    password: str = Form(...),
    client_id: str = Form(...),
    redirect_uri: str = Form(...),
    scope: str = Form(""),
    state: str = Form(""),
    nonce: str = Form(""),
    code_challenge: str = Form(""),
    code_challenge_method: str = Form(""),
):
    # Re-validate client + redirect_uri on POST too (never trust the round-trip).
    client = CLIENTS.get(client_id)
    if not client or redirect_uri not in client["redirect_uris"]:
        raise HTTPException(400, "invalid client_id / redirect_uri")

    # Authenticate the resource owner.
    user = USERS.get(username)
    if not user or not secrets.compare_digest(user["password"], password):
        html = _render_login(client_id, redirect_uri, scope, state, nonce,
                             code_challenge, code_challenge_method,
                             error="Invalid username or password.")
        return HTMLResponse(html, status_code=401)

    # Mint a single-use, short-lived authorization code.
    code = secrets.token_urlsafe(32)
    AUTH_CODES[code] = {
        "client_id": client_id,
        "redirect_uri": redirect_uri,
        "scope": scope,
        "sub": user["sub"],
        "username": username,
        "nonce": nonce,
        "code_challenge": code_challenge,           # verified in LAB_03
        "code_challenge_method": code_challenge_method,
        "exp": time.time() + AUTH_CODE_TTL,
        "used": False,
    }

    # Redirect back to the client's redirect_uri with code (+ state).
    params = {"code": code}
    if state:
        params["state"] = state
    sep = "&" if "?" in redirect_uri else "?"
    return RedirectResponse(url=f"{redirect_uri}{sep}{urllib.parse.urlencode(params)}",
                            status_code=302)


def _redirect_error(redirect_uri: str, state: str, error: str):
    params = {"error": error}
    if state:
        params["state"] = state
    sep = "&" if "?" in redirect_uri else "?"
    return RedirectResponse(url=f"{redirect_uri}{sep}{urllib.parse.urlencode(params)}",
                            status_code=302)
```

> **Why is the code single-use and short-lived?** The code travels through the browser (the front channel) where it can be logged, cached, or shoulder-surfed. Making it expire in ~60s and burn on first use shrinks the attack window to almost nothing. In [[LAB_03_PKCE]] you'll add PKCE so that even a *stolen* code is useless without the verifier.

---

## Step 5 — `POST /token`: authenticate client, verify code, sign JWTs

The **back channel** — server-to-server, no browser. Here we:

1. **Authenticate the confidential client.** Accept credentials via HTTP **Basic** header *or* form body (`client_secret_basic` / `client_secret_post`) — both are standard.
2. **Verify the code**: exists, not used, not expired, and the `client_id` + `redirect_uri` match what was bound at issue time. Then **burn it**. A replayed code returns `invalid_grant`.
3. **Sign an access token** (RS256, `aud="photovault-api"`, 5-min `exp`, unique `jti`) and, when `openid` scope is present, an **id_token** (`aud=<client_id>`, carries `name`/`email`/`nonce`).

```python
# photovault/auth_server.py  (part 5 of 5)

# --------------------------------------------------------------------------- #
# /token — exchange the authorization code for tokens
# --------------------------------------------------------------------------- #
class ClientAuthError(Exception):
    """Raised when client authentication fails; carries an OAuth error code."""
    def __init__(self, error: str):
        self.error = error


def _authenticate_client(client_id_body, client_secret_body, authorization):
    """Resolve client credentials from HTTP Basic OR form body."""
    client_id, client_secret = client_id_body, client_secret_body
    if authorization and authorization.lower().startswith("basic "):
        raw = base64.b64decode(authorization.split(" ", 1)[1]).decode()
        client_id, client_secret = raw.split(":", 1)

    if not client_id:
        raise ClientAuthError("invalid_client")
    client = CLIENTS.get(client_id)
    if not client:
        raise ClientAuthError("invalid_client")
    # Confidential clients MUST present the matching secret.
    if not client["public"]:
        if client_secret is None or not secrets.compare_digest(
            client["client_secret"], client_secret
        ):
            raise ClientAuthError("invalid_client")
    return client_id, client


def _sign(claims: dict) -> str:
    return jwt.encode(claims, PRIVATE_PEM, algorithm="RS256",
                      headers={"kid": KID})


@app.post("/token")
def token(
    grant_type: str = Form(...),
    code: str = Form(None),
    redirect_uri: str = Form(None),
    client_id: str = Form(None),
    client_secret: str = Form(None),
    code_verifier: str = Form(None),   # used in LAB_03
    authorization: Optional[str] = Header(None),
):
    if grant_type != "authorization_code":
        return JSONResponse({"error": "unsupported_grant_type"}, status_code=400)

    # Per RFC 6749, client-auth failures return 401 with an OAuth `error` body.
    try:
        client_id, client = _authenticate_client(client_id, client_secret, authorization)
    except ClientAuthError as e:
        return JSONResponse({"error": e.error}, status_code=401)

    # Validate the authorization code.
    entry = AUTH_CODES.get(code)
    if not entry:
        return JSONResponse({"error": "invalid_grant", "error_description": "unknown code"},
                            status_code=400)
    if entry["used"]:
        # Replay! A code must be used exactly once. Revoke defensively.
        AUTH_CODES.pop(code, None)
        return JSONResponse({"error": "invalid_grant", "error_description": "code already used"},
                            status_code=400)
    if time.time() > entry["exp"]:
        AUTH_CODES.pop(code, None)
        return JSONResponse({"error": "invalid_grant", "error_description": "code expired"},
                            status_code=400)
    if entry["client_id"] != client_id:
        return JSONResponse({"error": "invalid_grant", "error_description": "client mismatch"},
                            status_code=400)
    if entry["redirect_uri"] != redirect_uri:
        return JSONResponse({"error": "invalid_grant", "error_description": "redirect_uri mismatch"},
                            status_code=400)

    # Burn the code (single use).
    entry["used"] = True

    now = int(time.time())
    scope = entry["scope"]

    # ---- Access token (for the Resource Server, aud = photovault-api) ----
    access_claims = {
        "iss": ISSUER,
        "sub": entry["sub"],
        "aud": "photovault-api",
        "azp": client_id,
        "scope": scope,
        "iat": now,
        "exp": now + ACCESS_TOKEN_TTL,
        "jti": str(uuid.uuid4()),
    }
    access_token = _sign(access_claims)

    body = {
        "access_token": access_token,
        "token_type": "Bearer",
        "expires_in": ACCESS_TOKEN_TTL,
        "scope": scope,
    }

    # ---- ID token (only when openid scope requested; aud = client_id) ----
    if "openid" in scope.split():
        user = USERS[entry["username"]]
        id_claims = {
            "iss": ISSUER,
            "sub": entry["sub"],
            "aud": client_id,
            "iat": now,
            "exp": now + ID_TOKEN_TTL,
            "name": user["name"],
            "email": user["email"],
        }
        if entry.get("nonce"):
            id_claims["nonce"] = entry["nonce"]
        body["id_token"] = _sign(id_claims)

    return JSONResponse(body)
```

> **Why two different `aud` values?** The **access token** is for the *API* (`aud="photovault-api"`) — the Resource Server checks this so a token minted for another API can't be replayed against yours. The **id_token** is for the *client* (`aud=<client_id>`) — it answers "who logged in," a question only the client should consume. Mixing these up is the classic OIDC bug (see [[../08_OIDC]]). The `azp` ("authorized party") on the access token records *which client* obtained it, distinct from the API audience.

That's the whole server — five parts, one file. Concatenate parts 1–5 into `photovault/auth_server.py`.

---

## Run It

### 1. Start the server

From inside `photovault/`, with the venv active:

```powershell
cd $HOME\oauth-labs\photovault
uvicorn auth_server:app --port 9000 --reload
```

Sanity-check discovery + JWKS in a second terminal:

```powershell
curl.exe http://localhost:9000/.well-known/openid-configuration
curl.exe http://localhost:9000/.well-known/jwks.json
```

The JWKS should show one key with `"kid":"photovault-key-1"` and long `n`/`e` values.

### 2. Drive `/authorize` in a browser

Open this URL (it's the request a client would build):

```
http://localhost:9000/authorize?response_type=code&client_id=photovault-web&redirect_uri=http://localhost:8000/callback&scope=openid%20profile%20photos:read&state=xyz123&nonce=n-99
```

You'll see the **Sign in to PhotoVault** page listing the scopes. The password is `password123` (username is prefilled as `alice`). Click **Allow access**.

The browser redirects to `http://localhost:8000/callback?code=...&state=xyz123`. Nothing is listening on :8000 yet (that's [[LAB_02_AUTH_CODE_CLIENT]]), so you'll get a connection error — **but copy the `code` value out of the address bar.** That's your authorization code.

### 3. Exchange the code for tokens (`curl.exe`)

Paste the code from step 2 (do it within 60 seconds — the code expires):

```powershell
curl.exe -s -u "photovault-web:web-secret-123" `
  -d "grant_type=authorization_code" `
  -d "code=PASTE_THE_CODE_HERE" `
  -d "redirect_uri=http://localhost:8000/callback" `
  http://localhost:9000/token
```

**Expected JSON** (tokens abbreviated):

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6InBob3RvdmF1bHQta2V5LTEi...",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "openid profile photos:read",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6InBob3RvdmF1bHQta2V5LTEi..."
}
```

Re-run the exact same command a second time → the code is burned:

```json
{"error":"invalid_grant","error_description":"code already used"}
```

### 4. Script the whole flow with httpx (no browser)

For a fully automated round trip, save `photovault/drive_lab01.py`:

```python
# photovault/drive_lab01.py — automated authorize + token exchange, then verify.
import base64, urllib.parse
import httpx, jwt
from jwt import PyJWKClient

AS = "http://localhost:9000"
REDIRECT = "http://localhost:8000/callback"

# 1. POST the login form directly (skips rendering the HTML).
r = httpx.post(f"{AS}/authorize", data={
    "username": "alice", "password": "password123",
    "client_id": "photovault-web", "redirect_uri": REDIRECT,
    "scope": "openid profile photos:read", "state": "xyz123", "nonce": "n-99",
}, follow_redirects=False)
code = urllib.parse.parse_qs(urllib.parse.urlparse(r.headers["location"]).query)["code"][0]
print("got code:", code[:16], "...")

# 2. Exchange it (HTTP Basic client auth).
basic = base64.b64encode(b"photovault-web:web-secret-123").decode()
tok = httpx.post(f"{AS}/token",
    headers={"Authorization": f"Basic {basic}"},
    data={"grant_type": "authorization_code", "code": code, "redirect_uri": REDIRECT},
).json()
print("token keys:", sorted(tok))

# 3. Verify the access token the way a Resource Server will (JWKS + aud).
signing_key = PyJWKClient(f"{AS}/.well-known/jwks.json").get_signing_key_from_jwt(tok["access_token"])
claims = jwt.decode(tok["access_token"], signing_key.key,
                    algorithms=["RS256"], audience="photovault-api")
print("verified access_token claims:", claims)
```

Run it:

```powershell
python drive_lab01.py
```

**Expected output** (values will differ):

```
got code: 8NZSJEjHF4Ik... ...
token keys: ['access_token', 'expires_in', 'id_token', 'scope', 'token_type']
verified access_token claims: {'iss': 'http://localhost:9000', 'sub': 'user-alice', 'aud': 'photovault-api', 'azp': 'photovault-web', 'scope': 'openid profile photos:read', 'iat': 1782934102, 'exp': 1782934402, 'jti': '...'}
```

### 5. Decode the JWT locally

Using the `decode.py` from [[LAB_00_SETUP]] (peek only, no verification):

```powershell
python decode.py PASTE_ACCESS_TOKEN_HERE
```

You'll see the header (`alg: RS256`, `kid: photovault-key-1`) and the claims (`iss`, `sub`, `aud=photovault-api`, `azp`, `scope`, `exp`, `iat`, `jti`). The `kid` in the header is how the Resource Server picks the right key from your JWKS.

---

## What You Learned

- The **authorization code grant** splits into a **front channel** (`/authorize`, browser, user login + consent → code) and a **back channel** (`/token`, server-to-server, client-authenticated → tokens). The code is the one-time bridge between them.
- **RS256 + JWKS**: the AS signs with a private key; anyone verifies with the published public key — no shared secret leaves the AS. The `kid` links a token to its verification key.
- **Authorization codes are single-use and short-lived**, and bound to `client_id` + `redirect_uri`. Replay → `invalid_grant`. This shrinks the front-channel attack window.
- **Exact `redirect_uri` matching** and validating-before-redirecting are the core defenses against open-redirect and code theft.
- **Two audiences, two purposes**: access token `aud=photovault-api` (for the API), id_token `aud=<client_id>` (for the client). Confusing them is the classic OIDC mistake.
- Client auth accepts **both** `client_secret_basic` (header) and `client_secret_post` (body).

---

## Stretch Goals

1. **Consent memory.** Add a `CONSENTS` dict so a returning user who already approved a client's scopes skips the consent step (but still authenticates).
2. **Persist the RSA key** ([[LAB_00_SETUP]] stretch): write/read the PEM in `keys/` so restarts don't invalidate live tokens.
3. **`prompt=login`.** Honor the OIDC `prompt` param to force re-authentication even with a session.
4. **Tighten scope semantics.** Return `invalid_scope` as a redirect error (already done) *and* echo the effectively-granted scope if you let the user *deselect* scopes on the consent screen.
5. **Look ahead to [[LAB_03_PKCE]]:** the `code_challenge`/`code_verifier` plumbing is already stored on the code and accepted at `/token` — all that's missing is the S256 comparison. Try adding it: on `/token`, if `code_challenge` was set, require `code_verifier` and check `base64url(sha256(code_verifier)) == code_challenge`.
6. **Refresh tokens** ([[LAB_05_CLIENT_CREDENTIALS]] and [[LAB_07_REFRESH_AND_REVOKE]] build these): issue a `refresh_token` alongside the access token and add a `grant_type=refresh_token` branch to `/token`.
