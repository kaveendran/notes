# Lab 10 — Sign in with Google (Real OIDC)

> **Goal:** Wire "Sign in with Google" into a real FastAPI app — and, unlike Lab 09, get the user's identity straight out of a cryptographically-verified `id_token` instead of calling a profile API. Google is a full **OpenID Connect** provider, so this lab is really about one artifact: the ID token, and the five checks that make it trustworthy.

Google is the canonical public OIDC provider. Where GitHub (Lab 09) is bare OAuth2 — it hands you an access token and you *call an API* to learn who logged in — Google follows OIDC to the letter: it returns an `id_token` (a signed JWT) whose claims **are** the identity. Your job as the client is to *verify* that JWT: signature, issuer, audience, expiry, and the `nonce` you planted. Get any of those wrong and you'll accept forged or replayed identities.

Grounded in the theory: [[../08_OIDC]] (the ID token, `nonce` vs `state`, discovery, UserInfo) and contrasted against [[LAB_09_GITHUB_OAUTH]] (OAuth2 with no ID token).

---

## Objective

By the end you will:

- Register a **Google OAuth 2.0 Client ID** (Web application) and configure the consent screen with a test user.
- Read Google's **OIDC discovery document** to resolve every endpoint from one URL.
- Build `google_login.py` (FastAPI on `:8000`) that runs the Authorization Code flow with `scope=openid email profile`, `state`, and `nonce`.
- **Validate the `id_token` properly**: fetch Google's JWKS, verify the RS256 signature, then check `iss`, `aud`, `exp`, and `nonce`.
- Render the verified identity claims, and optionally cross-check them against Google's UserInfo endpoint.

---

## Prerequisites

- Finished [[LAB_09_GITHUB_OAUTH]] (you understand the code-flow shape and callback handling) and read [[../08_OIDC]].
- Python 3.11+ and the lab packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install "fastapi>=0.111" "uvicorn[standard]>=0.30" "httpx>=0.27" "pyjwt[crypto]>=2.8" "itsdangerous>=2.2"
```

> `pyjwt[crypto]` pulls in the `cryptography` package — required to verify Google's **RS256** signatures. Plain `pyjwt` (no `[crypto]`) can only do HMAC and will fail on Google's tokens. `itsdangerous` backs Starlette's signed-cookie session, where we stash `state` and `nonce`.

- A Google account (any Gmail account works) to reach the Google Cloud Console.

---

## What You're Building

```mermaid
flowchart LR
    U["👤 You<br/>(browser)"]
    APP["🐍 google_login.py<br/>FastAPI :8000<br/>the CLIENT"]
    G["☁️ Google<br/>accounts.google.com<br/>OIDC provider"]

    U -->|"1 . click Sign in"| APP
    APP -->|"2 . redirect w/ openid scope,<br/>state, nonce"| G
    G -->|"3 . login + consent"| U
    G -->|"4 . redirect ?code&state"| APP
    APP -->|"5 . POST code + secret"| G
    G -->|"6 . id_token + access_token"| APP
    APP -->|"7 . verify id_token via JWKS"| APP

    style U fill:#fef3c7,stroke:#d97706
    style APP fill:#dbeafe,stroke:#2563eb
    style G fill:#dcfce7,stroke:#16a34a
```

The load-bearing step is **7**: the identity is not something you fetch, it is something you *verify*.

---

## Step 1 — Create Google OAuth credentials

Everything happens in the [Google Cloud Console](https://console.cloud.google.com/).

1. **Create (or select) a project.** Top bar → project dropdown → *New Project* → name it `oauth-lab` → *Create*, then select it.

2. **Configure the OAuth consent screen** (`APIs & Services` → `OAuth consent screen`):
   - User type: **External** (unless you have a Workspace org). *Create*.
   - App name: `OAuth Lab`. Pick your email for *User support email* and *Developer contact*.
   - **Scopes:** you can leave the default; `openid`, `email`, `profile` are non-sensitive and don't need extra config.
   - **Test users:** while the app is in *Testing* status, only listed test users can sign in. Click *Add users* and add the Google account you'll log in with. *Save and continue*.

3. **Create the OAuth Client ID** (`APIs & Services` → `Credentials` → `+ Create Credentials` → `OAuth client ID`):
   - Application type: **Web application**.
   - Name: `oauth-lab-web`.
   - **Authorized redirect URIs → Add URI:** `http://localhost:8000/callback` — this must match *exactly* (scheme, host, port, path). Google does strict matching here; this is the [[../09_SECURITY_AND_ATTACKS|redirect_uri defense]] enforced by the provider.
   - *Create*. Copy the **Client ID** and **Client secret** shown in the dialog.

> **Why a test user?** An unverified External app is in *Testing* mode; Google only lets pre-listed test users through and skips the lengthy verification/branding review. That is exactly what you want for a lab. Localhost over plain HTTP is explicitly allowed by Google for `localhost` redirect URIs.

Put the credentials in your shell (do **not** hardcode secrets in the file):

```powershell
$env:GOOGLE_CLIENT_ID     = "1234567890-abc123.apps.googleusercontent.com"
$env:GOOGLE_CLIENT_SECRET = "GOCSPX-your-secret-here"
$env:APP_SESSION_SECRET   = "dev-only-change-me-1234567890"
```

---

## Step 2 — Understand the discovery document

You never hardcode Google's endpoints. OIDC providers publish a metadata JSON at a well-known URL; you read it once and derive everything. Peek at it:

```powershell
curl.exe https://accounts.google.com/.well-known/openid-configuration
```

The fields this lab depends on:

| Field | Example value | We use it for |
|---|---|---|
| `issuer` | `https://accounts.google.com` | The exact string every `id_token.iss` must equal |
| `authorization_endpoint` | `https://accounts.google.com/o/oauth2/v2/auth` | Where we send the user to log in |
| `token_endpoint` | `https://oauth2.googleapis.com/token` | Where we exchange the code for tokens |
| `jwks_uri` | `https://www.googleapis.com/oauth2/v3/certs` | Google's public signing keys — used to **verify the id_token signature** |
| `userinfo_endpoint` | `https://openidconnect.googleapis.com/v1/userinfo` | Optional fresh profile lookup with the access token |

> **Careful:** Google's `issuer` is `https://accounts.google.com` (Google historically also emitted `accounts.google.com` without scheme; modern tokens use the `https://` form). We pin the `https://` value. Never invent these URLs from memory — always read them from discovery so key rotation and endpoint moves are handled for you.

---

## Step 3 — Build `google_login.py`

Create `google_login.py`. This is the complete client — read the inline comments; the ID-token validation in `/callback` is the heart of the lab.

```python
# google_login.py — Sign in with Google (real OIDC) on FastAPI :8000
import os
import secrets

import httpx
import jwt  # PyJWT
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import RedirectResponse, HTMLResponse
from starlette.middleware.sessions import SessionMiddleware

# ---- Config (from environment; never hardcode secrets) --------------------
CLIENT_ID = os.environ["GOOGLE_CLIENT_ID"]
CLIENT_SECRET = os.environ["GOOGLE_CLIENT_SECRET"]
REDIRECT_URI = "http://localhost:8000/callback"
DISCOVERY_URL = "https://accounts.google.com/.well-known/openid-configuration"
SCOPES = "openid email profile"  # 'openid' is what turns OAuth2 into OIDC

app = FastAPI(title="Lab 10 - Sign in with Google")
# Signed cookie session holds our per-flow state + nonce (server-trusted).
app.add_middleware(SessionMiddleware, secret_key=os.environ["APP_SESSION_SECRET"])

# ---- Discovery: fetch Google's OIDC metadata once, then cache -------------
_oidc_config: dict | None = None
_jwks_client: jwt.PyJWKClient | None = None


async def get_oidc_config() -> dict:
    """Load and cache Google's discovery document."""
    global _oidc_config, _jwks_client
    if _oidc_config is None:
        async with httpx.AsyncClient(timeout=10) as client:
            resp = await client.get(DISCOVERY_URL)
            resp.raise_for_status()
            _oidc_config = resp.json()
        # PyJWKClient fetches + caches Google's public keys from jwks_uri,
        # selecting the right key per token via the 'kid' header.
        _jwks_client = jwt.PyJWKClient(_oidc_config["jwks_uri"])
    return _oidc_config


@app.get("/")
async def home():
    return HTMLResponse(
        '<h1>Lab 10 — OIDC with Google</h1>'
        '<p>Identity comes from a <b>verified id_token</b>, not an API call.</p>'
        '<p><a href="/login">Sign in with Google</a></p>'
    )


@app.get("/login")
async def login(request: Request):
    cfg = await get_oidc_config()

    # state -> CSRF guard on the redirect (checked in /callback).
    # nonce -> replay guard on the id_token (checked after decode).
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    request.session["state"] = state
    request.session["nonce"] = nonce

    params = {
        "client_id": CLIENT_ID,
        "response_type": "code",
        "redirect_uri": REDIRECT_URI,
        "scope": SCOPES,
        "state": state,
        "nonce": nonce,
        "access_type": "online",   # no refresh token needed for a login demo
        "prompt": "select_account",
    }
    auth_url = str(httpx.URL(cfg["authorization_endpoint"], params=params))
    return RedirectResponse(auth_url)


@app.get("/callback")
async def callback(request: Request):
    cfg = await get_oidc_config()

    # Google may bounce back an error (e.g. user hit "Cancel").
    if error := request.query_params.get("error"):
        raise HTTPException(400, f"Google returned error: {error}")

    # --- Guard 1: state must match what we stored (CSRF / injection) -------
    returned_state = request.query_params.get("state")
    expected_state = request.session.pop("state", None)
    if not expected_state or returned_state != expected_state:
        raise HTTPException(400, "state mismatch — possible CSRF, aborting")

    code = request.query_params.get("code")
    if not code:
        raise HTTPException(400, "no authorization code in callback")

    # --- Exchange the code for tokens (back channel, with client secret) ---
    async with httpx.AsyncClient(timeout=10) as client:
        token_resp = await client.post(
            cfg["token_endpoint"],
            data={
                "grant_type": "authorization_code",
                "code": code,
                "redirect_uri": REDIRECT_URI,
                "client_id": CLIENT_ID,
                "client_secret": CLIENT_SECRET,
            },
            headers={"Accept": "application/json"},
        )
    if token_resp.status_code != 200:
        raise HTTPException(400, f"token exchange failed: {token_resp.text}")
    tokens = token_resp.json()

    id_token = tokens.get("id_token")
    access_token = tokens.get("access_token")
    if not id_token:
        raise HTTPException(400, "no id_token returned (did you request 'openid'?)")

    # --- The heart of OIDC: VALIDATE the id_token -------------------------
    claims = verify_id_token(id_token, request.session.pop("nonce", None))

    # Identity is now trustworthy. Optionally fetch fresh profile via UserInfo.
    userinfo = await fetch_userinfo(cfg, access_token) if access_token else None

    return render_result(claims, userinfo)


def verify_id_token(id_token: str, expected_nonce: str | None) -> dict:
    """Verify signature + iss/aud/exp, then check nonce manually.

    PyJWT enforces exp, aud and iss for us when we pass them. It does NOT
    know about 'nonce' (not a JWT-standard claim) — we check that ourselves.
    """
    assert _jwks_client is not None, "call get_oidc_config() first"
    signing_key = _jwks_client.get_signing_key_from_jwt(id_token)  # picks key by 'kid'

    try:
        claims = jwt.decode(
            id_token,
            signing_key.key,
            algorithms=["RS256"],              # pin the alg — never trust the header
            audience=CLIENT_ID,                # aud must equal OUR client id
            issuer="https://accounts.google.com",  # iss must be Google
            options={
                "require": ["exp", "iat", "aud", "iss", "sub"],
                "verify_exp": True,
                "verify_aud": True,
                "verify_iss": True,
                "verify_signature": True,
            },
            leeway=30,  # tolerate small clock skew
        )
    except jwt.InvalidTokenError as e:
        raise HTTPException(401, f"id_token validation failed: {e}")

    # nonce: bind this token to THIS login request (replay protection).
    if not expected_nonce or claims.get("nonce") != expected_nonce:
        raise HTTPException(401, "nonce mismatch — possible id_token replay")

    return claims


async def fetch_userinfo(cfg: dict, access_token: str) -> dict | None:
    """Optional: call the UserInfo endpoint with the ACCESS token (not id_token)."""
    try:
        async with httpx.AsyncClient(timeout=10) as client:
            resp = await client.get(
                cfg["userinfo_endpoint"],
                headers={"Authorization": f"Bearer {access_token}"},
            )
        resp.raise_for_status()
        return resp.json()
    except httpx.HTTPError:
        return None


def render_result(claims: dict, userinfo: dict | None) -> HTMLResponse:
    def row(k, v):
        return f"<tr><td><code>{k}</code></td><td>{v}</td></tr>"

    id_rows = "".join(row(k, claims.get(k)) for k in
                      ("iss", "aud", "sub", "email", "email_verified",
                       "name", "picture", "iat", "exp", "nonce"))
    ui_block = ""
    if userinfo:
        ui_rows = "".join(row(k, v) for k, v in userinfo.items())
        ui_block = (f"<h2>UserInfo (fresh, via access token)</h2>"
                    f"<table border=1 cellpadding=6>{ui_rows}</table>")

    return HTMLResponse(
        "<h1>✅ Signed in — id_token verified</h1>"
        "<p>Every claim below survived signature + iss + aud + exp + nonce checks.</p>"
        f"<h2>Verified id_token claims</h2>"
        f"<table border=1 cellpadding=6>{id_rows}</table>"
        f"{ui_block}"
        '<p><a href="/login">Sign in again</a></p>'
    )
```

### Why each validation step exists

| Check | What it stops if present | What breaks if you skip it |
|---|---|---|
| **signature** (via JWKS) | Anyone forging a token | Attacker mints any identity |
| **`iss` == `https://accounts.google.com`** | A token from some *other* IdP | Rogue-IdP tokens accepted |
| **`aud` == your `client_id`** | A valid Google token minted for a *different* app | Another app's token logs your user in |
| **`exp`** (not passed) | Stale tokens | Indefinite replay of old tokens |
| **`nonce`** == stored | An intercepted/old `id_token` re-injected | Replay of a captured token |

This is exactly the five-check list from [[../08_OIDC#The OIDC Authorization Code Flow|the OIDC theory]] — now in code.

---

## Step 4 — The full flow, with both tokens and validation

```mermaid
sequenceDiagram
    autonumber
    actor U as "You (browser)"
    participant APP as "google_login.py<br/>:8000 (client)"
    participant G as "Google<br/>accounts.google.com"

    U->>APP: GET /login
    Note over APP: make state + nonce,<br/>store in session cookie
    APP->>U: 302 to Google /authorize<br/>scope=openid email profile<br/>+ state + nonce
    U->>G: authenticate + consent
    G->>U: 302 /callback?code&state
    U->>APP: GET /callback?code&state
    Note over APP: check state == stored
    APP->>G: POST /token<br/>code + client_id + client_secret
    G->>APP: id_token (JWT) + access_token
    Note over APP: VALIDATE id_token:<br/>1 sig via jwks_uri<br/>2 iss == accounts.google.com<br/>3 aud == client_id<br/>4 exp not passed<br/>5 nonce == stored
    opt fresh profile
        APP->>G: GET /userinfo<br/>Authorization: Bearer access_token
        G->>APP: profile JSON
    end
    APP->>U: render verified identity
```

Note that **both** tokens arrive in step 8: the `id_token` (identity, `aud` = your client) and the `access_token` (for calling Google APIs / UserInfo, a different audience). We only *validate* the `id_token` — the access token is opaque to us and is simply forwarded to Google's UserInfo. See [[../08_OIDC#Critical Distinction — ID Token vs Access Token|why they aren't interchangeable]].

---

## Step 5 — GitHub (OAuth2) vs Google (OIDC): where does identity come from?

This is the whole point of doing Lab 09 and Lab 10 back to back.

```mermaid
flowchart TD
    START["App gets an authorization code"] --> EXCH["Exchange code at token endpoint"]

    EXCH --> GH_T["GitHub returns:<br/>access_token ONLY"]
    EXCH --> GG_T["Google returns:<br/>access_token + id_token"]

    GH_T --> GH_ID["Identity? Not in any token.<br/>Must CALL an API:<br/>GET api.github.com/user<br/>with the access token"]
    GH_ID --> GH_TRUST["Trust = 'the API answered',<br/>bespoke claim names,<br/>no standard validation"]

    GG_T --> GG_ID["Identity IS the id_token (JWT).<br/>No API call needed —<br/>VERIFY the JWT:<br/>sig + iss + aud + exp + nonce"]
    GG_ID --> GG_TRUST["Trust = cryptographic proof,<br/>standard claims (sub, email),<br/>portable across all OIDC IdPs"]

    style GH_T fill:#fef3c7,stroke:#d97706
    style GH_ID fill:#fef3c7,stroke:#d97706
    style GH_TRUST fill:#fee2e2,stroke:#dc2626
    style GG_T fill:#dbeafe,stroke:#2563eb
    style GG_ID fill:#dcfce7,stroke:#16a34a
    style GG_TRUST fill:#dcfce7,stroke:#16a34a
```

- **GitHub = OAuth2.** No `id_token`. "Who is this?" is answered by calling `GET https://api.github.com/user` with the access token. You trust the *response of an API call*, and every provider spells its profile differently.
- **Google = OIDC.** The `id_token` you already hold *is* the identity, signed by Google. You trust *math*, and `sub` / `email` mean the same thing at every OIDC provider. Point your identical validation code at Microsoft, Auth0, or Keycloak by changing only the issuer — that portability is the payoff of OIDC.

---

## Run It

1. Set the three environment variables (Step 1), then start the app:

```powershell
uvicorn google_login:app --port 8000 --reload
```

2. Open `http://localhost:8000/` and click **Sign in with Google**.
3. You are redirected to Google's real consent screen. Sign in with the **test user** you added, and approve the `email`/`profile` request.
4. Google redirects to `http://localhost:8000/callback?code=...&state=...`. Your app checks `state`, exchanges the code, and validates the `id_token`.
5. You land on the result page. Expect a verified-claims table like:

```
iss             https://accounts.google.com
aud             1234567890-abc123.apps.googleusercontent.com
sub             117200000000000000000
email           you@gmail.com
email_verified  True
name            Your Name
iat             1751486400
exp             1751490000
nonce           kQ7f...   (equals the value your /login planted)
```

If it renders, every one of the five checks passed. **Prove the checks are real** by breaking one:

- Temporarily change `audience=CLIENT_ID` to `audience="wrong"` and retry — you should get `401 id_token validation failed: Invalid audience`.
- Temporarily hardcode `expected_nonce = "wrong"` — you should get `401 nonce mismatch`.
- Restore both afterward.

---

## What You Learned

- **`openid` is the switch.** Adding it to `scope` is what makes Google return an `id_token` and turns OAuth2 into OIDC.
- **Identity is verified, not fetched.** With OIDC you validate a signed JWT locally (`PyJWKClient` + `jwt.decode` with pinned `RS256`, `aud`, `iss`, `exp`) and check `nonce` yourself — no per-provider profile API.
- **Two tokens, two jobs.** The `id_token` (aud = your client) tells you *who*; the `access_token` (aud = Google's APIs) lets you *call* Google, e.g. UserInfo. Never swap their roles.
- **Discovery makes providers pluggable.** One issuer URL → every endpoint and the signing keys, with rotation handled for you.
- **The five checks are load-bearing.** Signature, `iss`, `aud`, `exp`, `nonce` — skipping any one is a concrete vulnerability, which you saw by deliberately breaking two.

---

## Stretch Goals

1. **Make it multi-provider.** Refactor `verify_id_token` and discovery to take an issuer/client pair, then add Microsoft Entra ID (`https://login.microsoftonline.com/common/v2.0`) alongside Google. Notice the *only* code that changes is config — the validation is identical. That's OIDC portability.
2. **Add PKCE.** Even with a confidential web client, [[../09_SECURITY_AND_ATTACKS|RFC 9700 / OAuth 2.1]] want PKCE everywhere. Generate a `code_verifier`/`code_challenge` (S256), send the challenge on `/authorize`, and the verifier on the token exchange — see [[../04_PKCE]].
3. **Establish a real session.** Right now the app forgets you immediately. On successful validation, store `sub` + `email` in the session and add a `/me` route and a `/logout` that clears it. Key the user by `sub`, never by `email`.
4. **Cross-check UserInfo.** Assert that `userinfo["sub"] == claims["sub"]`; a mismatch means the access token and id_token describe different users — reject it. (See [[../08_OIDC#UserInfo Endpoint]].)
5. **Inspect `at_hash`.** Google includes `at_hash` in the id_token. Compute the left-half SHA-256 of the access token and verify it matches — this binds the two tokens together, the check hybrid flows rely on.
