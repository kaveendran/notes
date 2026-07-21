# Lab 02 — OAuth2 Authorization Code + PKCE with Keycloak

> **Objective:** Complete the OAuth2 Authorization Code + PKCE flow with a real Keycloak instance. You will build the PKCE challenge manually (no library shortcut), implement the full callback/token exchange in FastAPI, and inspect every HTTP redirect in your browser's network tab.

---

## Learning Outcomes

By the end of this lab you will be able to:
- Start a Keycloak instance with Docker Compose and configure it from scratch via the admin console
- Implement PKCE `code_verifier` and `code_challenge` generation manually in Python
- Build the full Authorization Code + PKCE flow: login redirect → callback → token exchange → session
- Protect API endpoints using access tokens from Keycloak
- Read user identity from the ID token in a FastAPI backend
- Trace every HTTP request in the browser DevTools and understand what each step does

---

## Prerequisites

- Lab 01 complete (you understand what a JWT is)
- Docker Desktop running
- `02_OIDC_AND_OAUTH2.md` read — specifically the Authorization Code + PKCE flow section
- Port 8000 and 8080 free on your machine

---

## Theory Recap

The Authorization Code + PKCE flow solves a specific problem: public clients (SPAs, mobile apps, server-side apps in this lab) cannot safely keep a client secret, yet they need to exchange an authorization code for tokens. PKCE (Proof Key for Code Exchange, RFC 7636) solves this by binding the authorization request to the token request cryptographically: the client generates a random `code_verifier`, sends `SHA256(code_verifier)` as the `code_challenge` with the authorization request, then sends the original `code_verifier` when exchanging the code. Keycloak verifies they match — so even if an attacker intercepts the authorization code, they cannot exchange it without the original verifier. The `state` parameter provides CSRF protection for the redirect.

---

## Project Layout

```
lab02/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   └── templates/
│       ├── index.html
│       └── profile.html
```

---

## Docker Compose Setup

**`lab02/docker-compose.yml`**

```yaml
version: "3.9"

services:
  keycloak:
    image: quay.io/keycloak/keycloak:24.0
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      # Dev mode stores data in memory — restarts wipe everything.
      # For persistence across restarts, mount a volume (see stretch goals).
      KC_HTTP_PORT: 8080
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:8080/realms/master || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    networks:
      - biovault

  biovault-api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      # Keycloak URL as seen FROM THE CONTAINER (internal Docker network name)
      KEYCLOAK_INTERNAL_URL: http://keycloak:8080
      # Keycloak URL as seen FROM THE BROWSER (user's machine)
      KEYCLOAK_PUBLIC_URL: http://localhost:8080
      REALM: biovault
      CLIENT_ID: biovault-frontend
      # Must match what's registered in Keycloak as valid redirect URI
      REDIRECT_URI: http://localhost:8000/callback
      # Secret key for session signing (use a random 32+ byte string in production)
      SECRET_KEY: "dev-secret-key-change-in-production-use-secrets-manager"
    depends_on:
      keycloak:
        condition: service_healthy
    networks:
      - biovault

networks:
  biovault:
    driver: bridge
```

**`lab02/api/Dockerfile`**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

**`lab02/api/requirements.txt`**

```
fastapi==0.111.0
uvicorn[standard]==0.30.1
python-jose[cryptography]==3.3.0
httpx==0.27.0
itsdangerous==2.2.0
python-multipart==0.0.9
jinja2==3.1.4
```

---

## Keycloak Setup — Step by Step

Start only Keycloak first so you can configure it:

```bash
cd lab02
docker compose up keycloak -d
```

Wait ~30 seconds, then open `http://localhost:8080`.

### 1. Create the BioVault Realm

1. Log in with `admin` / `admin`
2. Top-left dropdown shows "Keycloak" (the master realm) → click it → **Create realm**
3. Realm name: `biovault`
4. Enabled: ON
5. Click **Create**

You are now inside the `biovault` realm. All subsequent steps are in this realm.

### 2. Create the Public Client with PKCE

1. Left menu → **Clients** → **Create client**
2. **Client type:** OpenID Connect
3. **Client ID:** `biovault-frontend`
4. **Name:** BioVault Frontend
5. Click **Next**

Settings screen:
6. **Client authentication:** OFF (this makes it a public client — no client secret)
7. **Authorization:** OFF
8. **Standard flow:** ON (Authorization Code flow)
9. **Direct access grants:** OFF (we don't need password grant)
10. Click **Next**

Login settings:
11. **Valid redirect URIs:** `http://localhost:8000/callback`
12. **Valid post logout redirect URIs:** `http://localhost:8000/`
13. **Web origins:** `http://localhost:8000`
14. Click **Save**

#### Enable PKCE on the Client

After saving, go to the **Advanced** tab of the client:
- Scroll to **Advanced Settings**
- **Proof Key for Code Exchange Code Challenge Method:** S256
- Click **Save**

This forces PKCE. Keycloak will reject authorization requests without a valid `code_challenge`.

### 3. Create Test Users

#### User: researcher1

1. Left menu → **Users** → **Add user**
2. Username: `researcher1`
3. Email: `researcher1@hospital.org`
4. First name: `Researcher`
5. Last name: `One`
6. Email verified: ON
7. Click **Create**
8. Go to **Credentials** tab → **Set password**
   - Password: `research123`
   - Temporary: OFF
   - Click **Save password**

#### User: patient1

Repeat the above with:
- Username: `patient1`
- Email: `patient1@biovault.org`
- Password: `patient123`

### 4. Create Realm Roles and Assign Them

1. Left menu → **Realm roles** → **Create role**
   - Role name: `researcher` → Save
2. Create another role: `patient`

Assign `researcher` to researcher1:
1. Left menu → **Users** → click `researcher1`
2. **Role mapping** tab → **Assign role**
3. Filter by realm roles → select `researcher` → **Assign**

Assign `patient` to patient1:
1. Left menu → **Users** → click `patient1`
2. **Role mapping** tab → **Assign role** → select `patient` → **Assign**

### 5. Add Custom Claim: institution

We want `institution` to appear in the access token. We'll use a Protocol Mapper.

1. Left menu → **Client scopes** → **Create client scope**
   - Name: `biovault-claims`
   - Protocol: OpenID Connect
   - Include in token scope: ON
   - Save
2. Go to the **Mappers** tab of the new scope → **Add mapper** → **By configuration**
3. Choose **User Attribute**
   - Name: `institution-mapper`
   - User Attribute: `institution`
   - Token Claim Name: `institution`
   - Claim JSON Type: String
   - Add to access token: ON
   - Add to ID token: ON
   - Add to userinfo: ON
   - Save

4. Left menu → **Clients** → `biovault-frontend` → **Client scopes** tab
5. **Add client scope** → select `biovault-claims` → **Add** (Default)

Now set the institution attribute on researcher1:
1. **Users** → `researcher1` → **Attributes** tab
2. Key: `institution` | Value: `general-hospital` → **Save**

---

## FastAPI Application

**`lab02/api/main.py`**

```python
"""
BioVault FastAPI backend implementing OAuth2 Authorization Code + PKCE.

Flow:
  GET /login         → generates PKCE verifier + challenge, redirects to Keycloak
  GET /callback      → receives code from Keycloak, validates state, exchanges for tokens
  GET /me            → returns user info from ID token (requires session)
  GET /protected     → validates access token on every request, returns genome data
  GET /logout        → clears session, redirects to Keycloak logout
  GET /              → HTML home page
"""

import os
import hashlib
import base64
import secrets
import time
import json
from typing import Optional

import httpx
from fastapi import FastAPI, HTTPException, Request, Depends
from fastapi.responses import HTMLResponse, RedirectResponse, JSONResponse
from fastapi.templating import Jinja2Templates
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError
from itsdangerous import URLSafeTimedSerializer, BadSignature


# ─── Configuration ────────────────────────────────────────────────────────────

KEYCLOAK_INTERNAL_URL = os.environ.get("KEYCLOAK_INTERNAL_URL", "http://localhost:8080")
KEYCLOAK_PUBLIC_URL   = os.environ.get("KEYCLOAK_PUBLIC_URL", "http://localhost:8080")
REALM                 = os.environ.get("REALM", "biovault")
CLIENT_ID             = os.environ.get("CLIENT_ID", "biovault-frontend")
REDIRECT_URI          = os.environ.get("REDIRECT_URI", "http://localhost:8000/callback")
SECRET_KEY            = os.environ.get("SECRET_KEY", "dev-secret-key")

# Keycloak OIDC endpoint URLs
# Internal URL is used for server-to-server calls (inside Docker network)
# Public URL is used for browser redirects (user's browser must be able to reach it)
OIDC_BASE_INTERNAL = f"{KEYCLOAK_INTERNAL_URL}/realms/{REALM}/protocol/openid-connect"
OIDC_BASE_PUBLIC   = f"{KEYCLOAK_PUBLIC_URL}/realms/{REALM}/protocol/openid-connect"

AUTH_URL      = f"{OIDC_BASE_PUBLIC}/auth"      # browser redirect → must be public
TOKEN_URL     = f"{OIDC_BASE_INTERNAL}/token"   # server-to-server → internal
USERINFO_URL  = f"{OIDC_BASE_INTERNAL}/userinfo"
JWKS_URL      = f"{OIDC_BASE_INTERNAL}/certs"
LOGOUT_URL    = f"{OIDC_BASE_PUBLIC}/logout"    # browser redirect → must be public


# ─── App Setup ────────────────────────────────────────────────────────────────

app = FastAPI(title="BioVault API", description="Genomic data access platform")
templates = Jinja2Templates(directory="templates")

# Session serializer — signs session data with SECRET_KEY
# In production use Redis-backed sessions. Here we use a signed cookie for simplicity.
session_serializer = URLSafeTimedSerializer(SECRET_KEY)

# In-memory session store keyed by session ID
# In production: replace with Redis
_sessions: dict = {}

# JWKS cache
_jwks_cache: Optional[dict] = None
_jwks_fetched_at: float = 0
JWKS_CACHE_TTL = 3600  # refresh every hour


# ─── PKCE Implementation ──────────────────────────────────────────────────────

def generate_pkce_pair() -> tuple[str, str]:
    """
    Generate a PKCE code_verifier and code_challenge.
    
    code_verifier:
      - Random string, 43-128 characters
      - Characters: A-Z, a-z, 0-9, -, ., _, ~
      - RFC 7636 Section 4.1
    
    code_challenge:
      - BASE64URL(SHA256(ASCII(code_verifier)))
      - Method S256 (always use S256, never plain — plain is insecure)
      - RFC 7636 Section 4.2
    
    Returns: (code_verifier, code_challenge)
    """
    # Generate 32 random bytes → 43 characters of base64url (exactly 43 = minimum)
    # Using 64 bytes → 86 characters (well within the 128 max)
    random_bytes = secrets.token_bytes(64)
    
    # base64url without padding
    code_verifier = base64.urlsafe_b64encode(random_bytes).rstrip(b"=").decode("ascii")
    
    # S256: SHA-256 hash of the verifier, then base64url encode it
    verifier_bytes = code_verifier.encode("ascii")
    digest = hashlib.sha256(verifier_bytes).digest()
    code_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    
    return code_verifier, code_challenge


def verify_pkce_challenge(code_verifier: str, code_challenge: str) -> bool:
    """
    Verify that a code_verifier matches a previously issued code_challenge.
    This is what Keycloak does internally when you send the verifier in the token request.
    """
    verifier_bytes = code_verifier.encode("ascii")
    digest = hashlib.sha256(verifier_bytes).digest()
    expected_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    return expected_challenge == code_challenge


# ─── Session Helpers ──────────────────────────────────────────────────────────

def create_session(data: dict) -> str:
    """Store session data, return a signed session ID for the cookie."""
    session_id = secrets.token_urlsafe(32)
    _sessions[session_id] = data
    # Sign the session ID so clients can't forge it
    signed_id = session_serializer.dumps(session_id)
    return signed_id


def get_session(request: Request) -> Optional[dict]:
    """Extract and validate session from cookie."""
    signed_id = request.cookies.get("session_id")
    if not signed_id:
        return None
    try:
        # Validate signature and max_age (1 hour)
        session_id = session_serializer.loads(signed_id, max_age=3600)
        return _sessions.get(session_id)
    except BadSignature:
        return None


def clear_session(request: Request):
    """Remove session from store."""
    signed_id = request.cookies.get("session_id")
    if signed_id:
        try:
            session_id = session_serializer.loads(signed_id, max_age=3600)
            _sessions.pop(session_id, None)
        except BadSignature:
            pass


# ─── JWKS / Token Validation ──────────────────────────────────────────────────

async def get_jwks() -> dict:
    """
    Fetch the JWKS from Keycloak with in-memory caching.
    
    In production use cachetools.TTLCache or cache in Redis.
    Refresh strategy: re-fetch when a token presents an unknown kid.
    """
    global _jwks_cache, _jwks_fetched_at
    if _jwks_cache is None or (time.time() - _jwks_fetched_at) > JWKS_CACHE_TTL:
        async with httpx.AsyncClient() as client:
            response = await client.get(JWKS_URL, timeout=10.0)
            response.raise_for_status()
            _jwks_cache = response.json()
            _jwks_fetched_at = time.time()
    return _jwks_cache


async def validate_access_token(token: str) -> dict:
    """
    Validate a Keycloak access token.
    
    Steps:
    1. Peek at the header to find the kid
    2. Fetch JWKS and find the matching key
    3. Validate signature, exp, iss, aud
    4. Return the decoded claims
    """
    # Peek at header without verification (we just need the kid)
    try:
        unverified_header = jwt.get_unverified_header(token)
    except JWTError as e:
        raise HTTPException(401, f"Malformed token header: {e}")
    
    token_kid = unverified_header.get("kid")
    token_alg = unverified_header.get("alg")
    
    # Enforce algorithm — never trust what the token says, match against allowlist
    if token_alg not in {"RS256"}:
        raise HTTPException(401, f"Algorithm '{token_alg}' is not permitted")
    
    # Fetch JWKS
    jwks = await get_jwks()
    
    # Find matching key
    matching_key = None
    for key in jwks.get("keys", []):
        if key.get("kid") == token_kid:
            matching_key = key
            break
    
    if matching_key is None:
        # Unknown kid — could be key rotation. Try refreshing JWKS once.
        global _jwks_cache
        _jwks_cache = None
        jwks = await get_jwks()
        for key in jwks.get("keys", []):
            if key.get("kid") == token_kid:
                matching_key = key
                break
    
    if matching_key is None:
        raise HTTPException(401, f"No public key found for kid='{token_kid}'")
    
    # Validate the token
    try:
        issuer = f"{KEYCLOAK_INTERNAL_URL}/realms/{REALM}"
        payload = jwt.decode(
            token,
            matching_key,
            algorithms=["RS256"],        # EXPLICIT algorithm pin
            audience=CLIENT_ID,          # Keycloak puts the client_id in aud for public clients
            issuer=issuer,
            options={"verify_exp": True},
        )
        return payload
    except JWTError as e:
        raise HTTPException(401, f"Token validation failed: {e}")


# ─── HTTP Bearer security for API endpoints ───────────────────────────────────

security = HTTPBearer(auto_error=False)


async def get_current_user_from_bearer(
    credentials: Optional[HTTPAuthorizationCredentials] = Depends(security),
) -> dict:
    """Dependency: validate Bearer token from Authorization header."""
    if not credentials:
        raise HTTPException(401, "Missing Authorization header")
    return await validate_access_token(credentials.credentials)


# ─── Routes ───────────────────────────────────────────────────────────────────

@app.get("/", response_class=HTMLResponse)
async def home(request: Request):
    session = get_session(request)
    return templates.TemplateResponse("index.html", {
        "request": request,
        "user": session.get("user") if session else None,
        "logged_in": session is not None,
    })


@app.get("/login")
async def login(request: Request):
    """
    Step 1: Generate PKCE pair + state, store them, redirect to Keycloak.
    
    The state is a random CSRF token. When Keycloak redirects back to /callback,
    we verify the state matches what we stored. This prevents CSRF attacks where
    an attacker tricks your browser into accepting an authorization code they obtained.
    """
    code_verifier, code_challenge = generate_pkce_pair()
    
    # state: random CSRF token
    state = secrets.token_urlsafe(32)
    
    # nonce: prevents ID token replay attacks
    nonce = secrets.token_urlsafe(32)
    
    # Store in session (temporary — only needed until /callback)
    # In production: store in Redis with short TTL (2 minutes)
    temp_session = {
        "pkce_verifier": code_verifier,
        "oauth_state": state,
        "nonce": nonce,
    }
    signed_id = create_session(temp_session)
    
    # Build the authorization URL
    # These parameters are sent TO Keycloak in the browser redirect
    params = {
        "response_type": "code",                    # we want an authorization code
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,               # where Keycloak sends the user back
        "scope": "openid email profile roles",      # what claims we want in the token
        "state": state,                             # CSRF protection
        "nonce": nonce,                             # ID token replay protection
        "code_challenge": code_challenge,           # PKCE: SHA256(verifier)
        "code_challenge_method": "S256",            # PKCE method
    }
    
    # Build query string manually for clarity
    from urllib.parse import urlencode
    auth_redirect = f"{AUTH_URL}?{urlencode(params)}"
    
    # Log what we're doing (educational — remove in production)
    print(f"\n[LOGIN] PKCE verifier (store securely): {code_verifier[:20]}...")
    print(f"[LOGIN] PKCE challenge (sent to Keycloak): {code_challenge[:20]}...")
    print(f"[LOGIN] State (CSRF token): {state[:20]}...")
    print(f"[LOGIN] Redirecting to: {auth_redirect[:100]}...")
    
    response = RedirectResponse(auth_redirect, status_code=302)
    response.set_cookie(
        key="session_id",
        value=signed_id,
        httponly=True,      # not accessible from JavaScript
        secure=False,       # set True in production (HTTPS only)
        samesite="lax",     # CSRF protection via same-site cookies
        max_age=120,        # 2 minute TTL — callback must happen within this time
    )
    return response


@app.get("/callback")
async def callback(
    request: Request,
    code: Optional[str] = None,
    state: Optional[str] = None,
    error: Optional[str] = None,
    error_description: Optional[str] = None,
):
    """
    Step 2: Receive the authorization code from Keycloak.
    
    Keycloak redirects here after the user authenticates:
      GET /callback?code=AUTH_CODE_xyz&state=RANDOM_STATE_abc
    
    Or if something went wrong:
      GET /callback?error=access_denied&error_description=User+cancelled
    """
    
    # Handle errors from Keycloak (user cancelled, realm not found, etc.)
    if error:
        raise HTTPException(400, f"Authorization error: {error} — {error_description}")
    
    if not code:
        raise HTTPException(400, "Missing authorization code in callback")
    
    # Retrieve the temporary session we stored in /login
    session = get_session(request)
    if not session:
        raise HTTPException(400, "No session found. Did the login session expire? Try /login again.")
    
    # ── CSRF Check: validate the state ────────────────────────────────────────
    # The state we sent in /login must match what Keycloak echoes back.
    # If they don't match, someone may have injected a forged callback.
    stored_state = session.get("oauth_state")
    if not stored_state or stored_state != state:
        raise HTTPException(400, f"State mismatch — possible CSRF attack. Expected '{stored_state}', got '{state}'")
    
    print(f"\n[CALLBACK] State validated: {state[:20]}...")
    print(f"[CALLBACK] Authorization code: {code[:20]}...")
    
    # ── Token Exchange ────────────────────────────────────────────────────────
    # Exchange the authorization code + PKCE verifier for tokens.
    # This is a server-to-server request — NOT a browser redirect.
    # The code_verifier proves this request comes from the same client
    # that made the original /login request.
    
    code_verifier = session.get("pkce_verifier")
    
    print(f"[CALLBACK] Exchanging code with verifier: {code_verifier[:20]}...")
    print(f"[CALLBACK] Sending POST to: {TOKEN_URL}")
    
    token_request_data = {
        "grant_type": "authorization_code",
        "code": code,
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,          # must match what was sent in /login
        "code_verifier": code_verifier,         # PKCE: Keycloak verifies SHA256(this) == challenge
    }
    
    async with httpx.AsyncClient() as http:
        token_response = await http.post(
            TOKEN_URL,
            data=token_request_data,
            headers={"Content-Type": "application/x-www-form-urlencoded"},
            timeout=15.0,
        )
    
    if token_response.status_code != 200:
        error_body = token_response.json()
        raise HTTPException(
            400,
            f"Token exchange failed: {error_body.get('error')} — {error_body.get('error_description')}"
        )
    
    tokens = token_response.json()
    access_token  = tokens["access_token"]
    id_token      = tokens.get("id_token")
    refresh_token = tokens.get("refresh_token")
    
    print(f"[CALLBACK] Token exchange successful!")
    print(f"[CALLBACK] Access token (first 40 chars): {access_token[:40]}...")
    
    # ── Decode the ID Token (for user identity) ───────────────────────────────
    # The ID token identifies the user. We decode it without validation here
    # because we just received it directly from Keycloak over a server connection.
    # For higher security: validate the ID token signature and nonce.
    
    id_claims = {}
    if id_token:
        try:
            # get_unverified_claims — safe here because we just received this from KC
            # In production: fully validate including nonce
            id_claims = jwt.get_unverified_claims(id_token)
            
            # Validate nonce to prevent ID token replay
            stored_nonce = session.get("nonce")
            if stored_nonce and id_claims.get("nonce") != stored_nonce:
                raise HTTPException(400, "Nonce mismatch in ID token — possible replay attack")
            
        except JWTError as e:
            print(f"[CALLBACK] Warning: could not decode ID token: {e}")
    
    # ── Store authenticated session ───────────────────────────────────────────
    # Now we replace the temporary pre-auth session with the real authenticated session.
    
    user_info = {
        "sub": id_claims.get("sub"),
        "email": id_claims.get("email"),
        "name": id_claims.get("name"),
        "preferred_username": id_claims.get("preferred_username"),
        "roles": id_claims.get("realm_access", {}).get("roles", []),
    }
    
    auth_session = {
        "user": user_info,
        "access_token": access_token,
        "id_token": id_token,
        "refresh_token": refresh_token,
        "token_expires_at": int(time.time()) + tokens.get("expires_in", 300),
    }
    
    signed_id = create_session(auth_session)
    
    # Redirect to home page with authenticated session
    response = RedirectResponse("/", status_code=302)
    response.set_cookie(
        key="session_id",
        value=signed_id,
        httponly=True,
        secure=False,
        samesite="lax",
        max_age=1800,    # 30 minute session
    )
    return response


@app.get("/me")
async def me(request: Request):
    """
    Return user info from the current session's ID token.
    This endpoint is for the frontend to know who is logged in.
    Note: this reads from the session (ID token claims), not from an API call.
    """
    session = get_session(request)
    if not session:
        raise HTTPException(401, "Not authenticated. Please visit /login")
    
    user = session.get("user", {})
    token_expires_at = session.get("token_expires_at", 0)
    
    return {
        "sub": user.get("sub"),
        "email": user.get("email"),
        "name": user.get("name"),
        "preferred_username": user.get("preferred_username"),
        "roles": user.get("roles", []),
        "token_expires_in": max(0, token_expires_at - int(time.time())),
        "session_active": True,
    }


@app.get("/protected")
async def protected_endpoint(
    claims: dict = Depends(get_current_user_from_bearer)
):
    """
    API endpoint that requires a Bearer token in the Authorization header.
    
    Validates the access token (not the session cookie — this is for API calls).
    The frontend sends: Authorization: Bearer {access_token}
    
    Use this pattern for:
    - Ajax/fetch calls from JavaScript
    - Mobile app API calls
    - Service-to-service calls
    """
    roles = claims.get("realm_access", {}).get("roles", [])
    
    # Example RBAC check
    if "researcher" not in roles and "clinician" not in roles:
        raise HTTPException(
            403,
            detail=f"Access denied. Required: researcher or clinician. You have: {roles}"
        )
    
    return {
        "message": "Access granted to protected genome data",
        "user_id": claims["sub"],
        "email": claims.get("email"),
        "institution": claims.get("institution", "unknown"),
        "roles": roles,
        "data": {
            "genome_id": "GEN-2024-001",
            "patient": "Patient-XYZ (de-identified)",
            "variant_count": 4_821_043,
            "analysis_date": "2024-01-15",
            "access_tier": "research",
        }
    }


@app.get("/logout")
async def logout(request: Request):
    """
    1. Clear the local session
    2. Redirect to Keycloak's logout endpoint to end the SSO session
    
    After Keycloak logout, the user cannot SSO into any other app in this realm
    without re-authenticating.
    """
    session = get_session(request)
    id_token = session.get("id_token") if session else None
    
    # Clear local session
    clear_session(request)
    
    # Build Keycloak logout URL
    from urllib.parse import urlencode
    logout_params = {
        "post_logout_redirect_uri": "http://localhost:8000/",
        "client_id": CLIENT_ID,
    }
    if id_token:
        # id_token_hint tells Keycloak which user to log out
        # Without it, Keycloak may show a confirmation page
        logout_params["id_token_hint"] = id_token
    
    keycloak_logout_url = f"{LOGOUT_URL}?{urlencode(logout_params)}"
    
    response = RedirectResponse(keycloak_logout_url, status_code=302)
    response.delete_cookie("session_id")
    return response


@app.get("/debug/token")
async def debug_token(request: Request):
    """
    Development helper: return the raw access token and its decoded claims.
    REMOVE THIS IN PRODUCTION — it exposes the access token.
    """
    session = get_session(request)
    if not session:
        raise HTTPException(401, "Not authenticated")
    
    access_token = session.get("access_token")
    if not access_token:
        raise HTTPException(400, "No access token in session")
    
    # Decode without validation (for display only)
    unverified_claims = jwt.get_unverified_claims(access_token)
    unverified_header = jwt.get_unverified_header(access_token)
    
    return {
        "access_token": access_token,
        "header": unverified_header,
        "claims": unverified_claims,
        "note": "REMOVE THIS ENDPOINT IN PRODUCTION",
    }
```

---

## HTML Templates

**`lab02/api/templates/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BioVault — Genomic Data Platform</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #0f1117;
      color: #e2e8f0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .container {
      max-width: 600px;
      width: 100%;
      padding: 2rem;
    }
    .card {
      background: #1a1f2e;
      border: 1px solid #2d3748;
      border-radius: 12px;
      padding: 2.5rem;
      margin-bottom: 1.5rem;
    }
    h1 { font-size: 1.8rem; color: #63b3ed; margin-bottom: 0.5rem; }
    h2 { font-size: 1.1rem; color: #a0aec0; margin-bottom: 1.5rem; }
    .badge {
      display: inline-block;
      padding: 0.25rem 0.75rem;
      border-radius: 20px;
      font-size: 0.8rem;
      font-weight: 600;
      background: #2d3748;
      color: #68d391;
      margin: 0.25rem;
    }
    .btn {
      display: inline-block;
      padding: 0.75rem 1.5rem;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 600;
      text-decoration: none;
      cursor: pointer;
      border: none;
      margin: 0.5rem 0.25rem 0 0;
      transition: opacity 0.2s;
    }
    .btn:hover { opacity: 0.85; }
    .btn-primary { background: #3182ce; color: white; }
    .btn-danger  { background: #e53e3e; color: white; }
    .btn-ghost   { background: #2d3748; color: #e2e8f0; }
    .user-info { margin: 1.25rem 0; }
    .user-info p { margin: 0.5rem 0; color: #a0aec0; }
    .user-info span { color: #e2e8f0; font-weight: 500; }
    #api-result {
      background: #0d1117;
      border: 1px solid #2d3748;
      border-radius: 8px;
      padding: 1rem;
      font-family: monospace;
      font-size: 0.85rem;
      color: #68d391;
      white-space: pre-wrap;
      word-break: break-all;
      margin-top: 1rem;
      min-height: 60px;
    }
    .status { font-size: 0.8rem; color: #718096; margin-top: 0.5rem; }
  </style>
</head>
<body>
<div class="container">
  <div class="card">
    <h1>BioVault</h1>
    <h2>Genomic Data Access Platform</h2>

    {% if logged_in %}
    <div class="user-info">
      <p>Logged in as: <span>{{ user.preferred_username }} ({{ user.email }})</span></p>
      <p>Roles:
        {% for role in user.roles %}
          <span class="badge">{{ role }}</span>
        {% endfor %}
      </p>
    </div>

    <a href="/me" class="btn btn-ghost">View /me</a>
    <a href="/debug/token" class="btn btn-ghost">Debug Token</a>
    <button onclick="callProtectedApi()" class="btn btn-primary">Call /protected API</button>
    <a href="/logout" class="btn btn-danger">Logout</a>

    <div id="api-result">Click "Call /protected API" to test the Bearer token flow...</div>
    <p class="status">Access token expires soon — check /me for remaining time.</p>

    {% else %}
    <p style="color: #a0aec0; margin-bottom: 1.5rem;">
      You are not logged in. Click below to authenticate via Keycloak using
      OAuth2 Authorization Code + PKCE.
    </p>
    <a href="/login" class="btn btn-primary">Login with Keycloak</a>
    {% endif %}
  </div>

  <div class="card" style="font-size: 0.85rem; color: #718096;">
    <p><strong style="color: #a0aec0;">OAuth2 PKCE Flow:</strong></p>
    <ol style="margin-top: 0.75rem; padding-left: 1.25rem; line-height: 2;">
      <li>/login → generates PKCE pair → redirects to Keycloak</li>
      <li>Keycloak → user authenticates → redirects to /callback?code=...</li>
      <li>/callback → validates state → exchanges code + verifier for tokens</li>
      <li>Session cookie set → browser redirects to /</li>
      <li>/protected → sends Bearer token → API validates against JWKS</li>
    </ol>
  </div>
</div>

<script>
async function callProtectedApi() {
  const resultEl = document.getElementById("api-result");
  resultEl.textContent = "Fetching /me to get access token...";

  try {
    // Step 1: get the access token from /me (which reads from session)
    const meResp = await fetch("/me");
    if (!meResp.ok) {
      resultEl.textContent = `Error: ${meResp.status} — are you logged in?`;
      return;
    }

    // Note: We can't get the raw access token from /me for security reasons.
    // In a real SPA, the access token would be stored in memory (not a cookie).
    // Here we demonstrate by calling the session-backed /debug/token endpoint.
    // NEVER expose the access token via a debug endpoint in production.

    const tokenResp = await fetch("/debug/token");
    if (!tokenResp.ok) {
      resultEl.textContent = `Could not get token: ${tokenResp.status}`;
      return;
    }

    const tokenData = await tokenResp.json();
    const accessToken = tokenData.access_token;

    resultEl.textContent = `Got token (first 60 chars): ${accessToken.substring(0, 60)}...\n\nCalling /protected with Bearer token...`;

    // Step 2: call the protected API with the Bearer token
    const protectedResp = await fetch("/protected", {
      headers: {
        "Authorization": `Bearer ${accessToken}`
      }
    });

    const body = await protectedResp.json();
    resultEl.textContent = `Status: ${protectedResp.status}\n\n${JSON.stringify(body, null, 2)}`;

  } catch (err) {
    resultEl.textContent = `Error: ${err.message}`;
  }
}
</script>
</body>
</html>
```

---

## Running the Lab

```bash
cd lab02
docker compose up --build
```

Wait for Keycloak to be healthy (watch the logs — look for "Keycloak 24.0 ... started"), then:

1. Complete the Keycloak setup steps above (realm, client, users, roles)
2. Open `http://localhost:8000` in your browser
3. Click **Login with Keycloak**
4. Log in as `researcher1` / `research123`
5. You are redirected back to BioVault

---

## Step-by-Step: Inspecting the Flow

Open **Chrome DevTools → Network tab** before clicking Login. Filter by "Doc" to see only HTML navigations.

**Request 1: GET /login**
- Your browser hits `http://localhost:8000/login`
- Response: 302 redirect to Keycloak
- In the Location header, find: `code_challenge=...&state=...&code_challenge_method=S256`
- Copy the `code_challenge` value

**Request 2: GET /realms/biovault/protocol/openid-connect/auth**
- Your browser follows the redirect to Keycloak
- Keycloak renders the login form
- Enter researcher1 credentials

**Request 3: GET /callback?code=...&state=...**
- Keycloak redirects back to your app
- The `code` parameter is the authorization code (one-time use, ~30 seconds lifetime)
- The `state` matches what you sent in Request 1 (CSRF check)
- Your FastAPI `/callback` calls Keycloak's token endpoint (you won't see this in browser — it's server-to-server)

**Request 4: GET /**
- After token exchange, your app sets a session cookie and redirects to /
- You are now logged in

**Check the Token:**
- Visit `http://localhost:8000/debug/token`
- Copy the `access_token` value
- Paste it at `https://jwt.io`
- Observe: `iss`, `sub`, `aud`, `exp`, `realm_access.roles`, `institution`

---

## Verification — You Know It's Working When...

- The Keycloak admin console shows your `biovault` realm with `biovault-frontend` client
- Visiting `http://localhost:8000/login` redirects you to `http://localhost:8080/realms/biovault/...`
- After logging in, `http://localhost:8000/me` returns your user details as JSON
- The `/debug/token` access token decoded at `jwt.io` shows `researcher` in `realm_access.roles`
- The **Call /protected API** button returns HTTP 200 with genome data
- Logging in as `patient1` and clicking /protected returns HTTP 403 (patient role not allowed)
- The PKCE `code_challenge` in the authorization URL is exactly 43 characters (SHA256 → 32 bytes → base64url = 43 chars)
- Changing one character in the authorization code URL causes a `Token exchange failed` error

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| "Keycloak not healthy" during `docker compose up` | Keycloak takes ~30s to start | Wait longer; check `docker compose logs keycloak` |
| "Realm not found" | The `biovault` realm wasn't created | Complete the Keycloak setup steps |
| "Invalid redirect_uri" | Redirect URI mismatch | In Keycloak client settings, set Valid redirect URIs to exactly `http://localhost:8000/callback` |
| "PKCE not enforced" | PKCE method not set | In client Advanced tab, set Code Challenge Method to S256 |
| "State mismatch" in /callback | Session expired between /login and /callback | Try again quickly (within 2 minutes); increase `max_age` in the login cookie |
| `JWTError: Invalid audience` | `aud` in token doesn't match `CLIENT_ID` | Check that `audience=CLIENT_ID` in `validate_access_token` matches exactly |
| "Connection refused" to keycloak:8080 | Container DNS | The API container uses `KEYCLOAK_INTERNAL_URL=http://keycloak:8080` (Docker network name) |
| Token not appearing in /me | ID token not decoded | Check that `openid` scope is in the authorization request |
| `institution` missing from token | Protocol mapper not configured | Re-do the Keycloak mapper setup for `biovault-claims` scope |

---

## Stretch Goals

1. **Token refresh:** When `/protected` returns 401 (expired token), use the refresh token stored in the session to get a new access token automatically, update the session, and retry the request.
2. **PKCE plain method (and why to avoid it):** Implement `code_challenge_method=plain` where `code_challenge = code_verifier`. Show why this gives no protection if the authorization code is intercepted (attacker has the verifier in the URL).
3. **Persistent Keycloak configuration:** Add a Keycloak PostgreSQL database to docker-compose. Use a `keycloak-export.json` realm export so setup survives restarts. Generate the export with: `docker exec keycloak /opt/keycloak/bin/kc.sh export --realm biovault --file /tmp/export.json`
4. **SPA pattern without session:** Remove the session cookie. Store the access token in JavaScript memory (not localStorage). Implement token refresh in the frontend using the refresh token. This is the correct architecture for pure SPAs.
5. **Keycloak admin API automation:** Write a Python script that creates the realm, client, users, and roles using the Keycloak Admin REST API. This makes the setup repeatable and scriptable.
