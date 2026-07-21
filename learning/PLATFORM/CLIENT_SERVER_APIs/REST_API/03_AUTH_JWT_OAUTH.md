# 03 — API Authentication & Authorization

## Authentication vs Authorization

| Concept | Question Answered | Example |
|---------|------------------|---------|
| **Authentication** | Who are you? | Login with username + password |
| **Authorization** | What are you allowed to do? | Can this user delete posts? |

> Authentication must happen before Authorization. You can't authorize someone whose identity you haven't verified.

---

## Auth Strategies Comparison

| Strategy | How It Works | Stateless? | Use Case | Downside |
|----------|-------------|------------|----------|----------|
| **API Key** | Secret string in header/query | Yes | Server-to-server, public APIs | No expiry, hard to rotate |
| **Basic Auth** | base64(username:password) in header | Yes | Simple internal APIs, dev tools | Credentials sent every request |
| **Session + Cookie** | Server stores session, sends session_id cookie | No | Traditional web apps | Doesn't scale horizontally easily |
| **JWT** | Signed token with claims, self-contained | Yes | SPAs, mobile apps, microservices | Token revocation is hard |
| **OAuth2** | Delegated authorization via token exchange | Yes | Third-party integrations, SSO | Complex to implement correctly |
| **mTLS** | Both client and server present certificates | Yes | Microservice-to-microservice | Certificate management overhead |

---

## Part 2: JWT Deep Dive

### JWT Structure

A JWT is three base64url-encoded parts separated by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyXzEyMyIsImlzcyI6Im15YXBwIiwiZXhwIjoxNzEyMDAwMDAwfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Breaking it down:

```
HEADER . PAYLOAD . SIGNATURE
```

**Header** (base64url decoded):
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload** (base64url decoded):
```json
{
  "sub": "user_123",
  "iss": "myapp",
  "aud": "myapp-api",
  "exp": 1712000000,
  "iat": 1711996400,
  "nbf": 1711996400,
  "email": "user@example.com",
  "roles": ["admin"]
}
```

**Signature**:
```
HMACSHA256(
  base64url(header) + "." + base64url(payload),
  secret_key
)
```

> The signature ensures the token has not been tampered with. But the payload is only encoded, NOT encrypted — anyone can decode it. Never put secrets in JWT payload.

---

### JWT Standard Claims

| Claim | Full Name | Type | Description |
|-------|-----------|------|-------------|
| `iss` | Issuer | string | Who issued this token (your app name) |
| `sub` | Subject | string | Who the token is about (user ID) |
| `aud` | Audience | string/array | Who the token is intended for |
| `exp` | Expiration | timestamp | Token invalid after this time |
| `iat` | Issued At | timestamp | When the token was created |
| `nbf` | Not Before | timestamp | Token invalid before this time |
| `jti` | JWT ID | string | Unique identifier for this token |

---

### Signing Algorithms

| Algorithm | Type | Key | Verification | Use Case |
|-----------|------|-----|-------------|---------|
| **HS256** | Symmetric (HMAC) | Single shared secret | Same secret | Simple apps, single service |
| **RS256** | Asymmetric (RSA) | Private key signs, Public key verifies | Public key | Multiple services, third-party verification |
| **ES256** | Asymmetric (ECDSA) | Private key signs, Public key verifies | Public key | Same as RS256 but smaller keys, faster |

> Use RS256 or ES256 when multiple services need to verify tokens — they only need the public key, not the secret. With HS256, every service that verifies must know the secret.

---

### JWT Flow

```
CLIENT                        AUTH SERVER                   RESOURCE SERVER
  |                               |                               |
  |  POST /login                  |                               |
  |  {username, password}         |                               |
  |------------------------------>|                               |
  |                               |                               |
  |                        Verify credentials                     |
  |                        Sign JWT with secret                   |
  |                               |                               |
  |  200 OK                       |                               |
  |  {access_token, refresh_token}|                               |
  |<------------------------------|                               |
  |                               |                               |
  |                                    GET /api/data              |
  |                                    Authorization: Bearer <JWT>|
  |---------------------------------------------------------------->
  |                                                               |
  |                                              Decode JWT header|
  |                                              Verify signature |
  |                                              Check exp claim  |
  |                                              Extract sub/roles|
  |                                                               |
  |                               200 OK + data                   |
  |<----------------------------------------------------------------
```

---

### Access Token vs Refresh Token Pattern

```
  ACCESS TOKEN                          REFRESH TOKEN
  ┌─────────────────────────┐           ┌────────────────────────────┐
  │ Short-lived (15min-1hr) │           │ Long-lived (7-30 days)     │
  │ Sent with every request │           │ Stored securely (httpOnly) │
  │ Stateless verification  │           │ Only sent to /refresh      │
  │ If leaked: short window │           │ Used to get new access tkn │
  └─────────────────────────┘           └────────────────────────────┘
```

```
CLIENT                           SERVER
  |                                |
  |  Access token expires          |
  |                                |
  |  POST /auth/refresh            |
  |  {refresh_token}               |
  |------------------------------->|
  |                                |
  |                         Verify refresh token
  |                         Issue new access token
  |                         (optionally rotate refresh token)
  |                                |
  |  {new_access_token}            |
  |<-------------------------------|
  |                                |
  |  Continue making API calls     |
  |  with new access token         |
```

---

### JWT Vulnerabilities

**1. Algorithm None Attack**
```json
// Attacker modifies header to:
{ "alg": "none", "typ": "JWT" }
// Then removes signature
// Vulnerable libraries accept this!
```
Fix: Always explicitly specify allowed algorithms. Never accept `alg: none`.

**2. Weak Secret (HS256)**
```
# If secret is "password" or short string, token can be brute-forced offline
# HMAC signature can be cracked with hashcat/john
```
Fix: Use cryptographically random secret of at least 256 bits.

**3. No Expiry**
```json
// Token with no exp claim — valid forever
{ "sub": "user_123" }
```
Fix: Always set `exp`. Use short expiry (15-60 min) for access tokens.

**4. Trusting Unverified Claims**
```python
# WRONG — decoding without verification
payload = jwt.decode(token, options={"verify_signature": False})
user_id = payload["sub"]  # Attacker controlled!
```
Fix: Always verify signature before trusting any claim.

---

### Python JWT Implementation

```bash
pip install PyJWT bcrypt fastapi python-multipart
```

```python
# auth/jwt_handler.py
import jwt
import secrets
from datetime import datetime, timedelta, timezone
from typing import Optional

# In production: load from environment variable
SECRET_KEY = secrets.token_hex(32)  # 256-bit random key
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7


def create_access_token(
    subject: str,
    additional_claims: dict = None,
    expires_delta: Optional[timedelta] = None
) -> str:
    """Create a signed JWT access token."""
    now = datetime.now(timezone.utc)
    expire = now + (expires_delta or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES))

    payload = {
        "sub": subject,          # Subject (user ID)
        "iss": "myapp",          # Issuer
        "aud": "myapp-api",      # Audience
        "iat": now,              # Issued at
        "exp": expire,           # Expiration
        "type": "access",        # Custom claim: token type
    }

    if additional_claims:
        payload.update(additional_claims)

    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def create_refresh_token(subject: str) -> str:
    """Create a long-lived refresh token."""
    now = datetime.now(timezone.utc)
    expire = now + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)

    payload = {
        "sub": subject,
        "iat": now,
        "exp": expire,
        "type": "refresh",
        "jti": secrets.token_hex(16),  # Unique token ID (for revocation)
    }

    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def verify_token(token: str, expected_type: str = "access") -> dict:
    """
    Verify and decode a JWT token.
    Raises jwt.InvalidTokenError on failure.
    """
    payload = jwt.decode(
        token,
        SECRET_KEY,
        algorithms=[ALGORITHM],       # Explicitly allow ONLY HS256
        audience="myapp-api",         # Validate audience
        issuer="myapp",               # Validate issuer
    )

    # Check custom token type claim
    if payload.get("type") != expected_type:
        raise jwt.InvalidTokenError(f"Expected {expected_type} token, got {payload.get('type')}")

    return payload
```

---

## Part 3: OAuth2

### OAuth2 Roles

```
┌──────────────────┐         ┌──────────────────────┐
│  Resource Owner  │         │  Authorization Server │
│  (The User)      │         │  (Google, GitHub etc) │
└────────┬─────────┘         └──────────┬───────────┘
         │                              │
         │ Grants permission            │ Issues tokens
         │                              │
┌────────▼─────────┐         ┌──────────▼───────────┐
│  Client          │         │  Resource Server      │
│  (Your App)      │         │  (API with user data) │
└──────────────────┘         └──────────────────────┘
```

| Role | Description | Example |
|------|-------------|---------|
| **Resource Owner** | User who owns the data | The person logging in |
| **Client** | App requesting access | Your web/mobile app |
| **Authorization Server** | Issues access tokens | Google, GitHub, Auth0, your own |
| **Resource Server** | API that holds protected data | Google Drive API, GitHub API |

---

### OAuth2 Grant Types

| Grant Type | Used When | Flow |
|------------|-----------|------|
| **Authorization Code** | Web app with server-side component | User redirected to auth server, gets code, exchanges for token |
| **Authorization Code + PKCE** | Mobile apps / SPAs (no client secret) | Same as above but with code_challenge to prevent interception |
| **Client Credentials** | Machine-to-machine (no user) | App authenticates directly with client_id + client_secret |
| **Device Code** | TVs, CLIs, limited-input devices | Device shows code, user authorizes on phone |
| ~~Implicit~~ | ~~SPAs (deprecated)~~ | ~~Replaced by PKCE~~ |
| ~~Password~~ | ~~Trusted first-party apps (deprecated)~~ | ~~User gives password directly to client~~ |

> Use PKCE for any public client (mobile, SPA). Use Client Credentials for backend-to-backend. Use Authorization Code for traditional web apps with a backend.

---

### Authorization Code Flow

```
USER BROWSER          YOUR APP (Client)        AUTH SERVER          YOUR API
     |                      |                       |                   |
     |  Click "Login with   |                       |                   |
     |  Google"             |                       |                   |
     |--------------------->|                       |                   |
     |                      |                       |                   |
     |                 Generate state (CSRF token)  |                   |
     |                 Generate code_verifier (PKCE)|                   |
     |                 Generate code_challenge      |                   |
     |                      |                       |                   |
     |  Redirect to auth    |                       |                   |
     |  server              |                       |                   |
     |<---------------------|                       |                   |
     |                      |                       |                   |
     |  GET /authorize?     |                       |                   |
     |  client_id=...       |                       |                   |
     |  redirect_uri=...    |                       |                   |
     |  response_type=code  |                       |                   |
     |  scope=openid email  |                       |                   |
     |  state=xyz           |                       |                   |
     |  code_challenge=...  |                       |                   |
     |------------------------------------------------>                 |
     |                      |                       |                   |
     |              User sees login/consent page     |                   |
     |              User grants permission           |                   |
     |                      |                       |                   |
     |  Redirect back:      |                       |                   |
     |  /callback?code=ABC  |                       |                   |
     |  &state=xyz          |                       |                   |
     |<------------------------------------------------                 |
     |                      |                       |                   |
     |  GET /callback?      |                       |                   |
     |  code=ABC&state=xyz  |                       |                   |
     |--------------------->|                       |                   |
     |                      |                       |                   |
     |                 Verify state matches          |                   |
     |                      |                       |                   |
     |                 POST /token                   |                   |
     |                 {code=ABC,                    |                   |
     |                  code_verifier,               |                   |
     |                  client_id,                   |                   |
     |                  redirect_uri}                |                   |
     |                      |---------------------->|                   |
     |                      |                       |                   |
     |                      |  {access_token,        |                   |
     |                      |   refresh_token,       |                   |
     |                      |   id_token}            |                   |
     |                      |<----------------------|                   |
     |                      |                       |                   |
     |                      |    GET /api/resource   |                   |
     |                      |    Bearer access_token |                   |
     |                      |------------------------------------------>|
     |                      |                       |                   |
     |                      |    Protected data      |                   |
     |                      |<------------------------------------------|
```

---

### Scopes

Scopes define what permissions the client is requesting. They are space-separated strings.

```
scope=openid profile email read:repos write:repos
```

| Scope | What it grants |
|-------|---------------|
| `openid` | Identity information (required for OIDC) |
| `profile` | Name, picture, locale |
| `email` | Email address |
| `read:repos` | Read repository data (GitHub style) |
| `write:repos` | Write to repositories |

> Always request the minimum scopes needed — principle of least privilege. Users are less likely to grant overly broad permissions.

---

## Part 4: FastAPI Auth Implementation

### Full Working Implementation

```bash
pip install fastapi uvicorn PyJWT bcrypt python-multipart
```

```python
# main.py
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel
from typing import Optional
import jwt
import bcrypt
import secrets
from datetime import datetime, timedelta, timezone

app = FastAPI(title="Auth Example API")

# ─── Configuration ────────────────────────────────────────────────────────────

SECRET_KEY = secrets.token_hex(32)  # In prod: load from env
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

# ─── Fake User Database ────────────────────────────────────────────────────────

def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

FAKE_USERS_DB = {
    "alice@example.com": {
        "user_id": "user_001",
        "email": "alice@example.com",
        "hashed_password": hash_password("supersecret"),
        "roles": ["user", "admin"],
        "is_active": True,
    },
    "bob@example.com": {
        "user_id": "user_002",
        "email": "bob@example.com",
        "hashed_password": hash_password("password123"),
        "roles": ["user"],
        "is_active": True,
    },
}

# ─── Token Models ──────────────────────────────────────────────────────────────

class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
    expires_in: int  # seconds

class RefreshRequest(BaseModel):
    refresh_token: str

class UserInfo(BaseModel):
    user_id: str
    email: str
    roles: list[str]

# ─── Token Utilities ───────────────────────────────────────────────────────────

def create_access_token(user_id: str, email: str, roles: list[str]) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": user_id,
        "email": email,
        "roles": roles,
        "type": "access",
        "iat": now,
        "exp": now + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def create_refresh_token(user_id: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": user_id,
        "type": "refresh",
        "jti": secrets.token_hex(16),
        "iat": now,
        "exp": now + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def decode_token(token: str, token_type: str) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != token_type:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail=f"Invalid token type"
            )
        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has expired"
        )
    except jwt.InvalidTokenError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )

# ─── Auth Dependency ───────────────────────────────────────────────────────────

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

def get_current_user(token: str = Depends(oauth2_scheme)) -> UserInfo:
    """
    FastAPI dependency that extracts and validates the JWT from the
    Authorization: Bearer <token> header.
    Inject this into any protected route.
    """
    payload = decode_token(token, "access")
    return UserInfo(
        user_id=payload["sub"],
        email=payload["email"],
        roles=payload["roles"],
    )

def require_admin(current_user: UserInfo = Depends(get_current_user)) -> UserInfo:
    """Dependency that additionally checks for admin role."""
    if "admin" not in current_user.roles:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin access required"
        )
    return current_user

# ─── Auth Endpoints ────────────────────────────────────────────────────────────

@app.post("/auth/login", response_model=TokenResponse)
def login(form_data: OAuth2PasswordRequestForm = Depends()):
    """
    Login with email + password.
    Uses OAuth2PasswordRequestForm so it works with FastAPI's built-in /docs auth.
    username field = email in this example.
    """
    user = FAKE_USERS_DB.get(form_data.username)

    if not user or not verify_password(form_data.password, user["hashed_password"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )

    if not user["is_active"]:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Account is disabled"
        )

    access_token = create_access_token(
        user_id=user["user_id"],
        email=user["email"],
        roles=user["roles"],
    )
    refresh_token = create_refresh_token(user_id=user["user_id"])

    return TokenResponse(
        access_token=access_token,
        refresh_token=refresh_token,
        expires_in=ACCESS_TOKEN_EXPIRE_MINUTES * 60,
    )


@app.post("/auth/refresh", response_model=TokenResponse)
def refresh(body: RefreshRequest):
    """Exchange a valid refresh token for a new access token."""
    payload = decode_token(body.refresh_token, "refresh")
    user_id = payload["sub"]

    # Look up user to get fresh data (roles may have changed)
    user = next((u for u in FAKE_USERS_DB.values() if u["user_id"] == user_id), None)
    if not user or not user["is_active"]:
        raise HTTPException(status_code=401, detail="User not found or disabled")

    access_token = create_access_token(
        user_id=user["user_id"],
        email=user["email"],
        roles=user["roles"],
    )
    # Rotate the refresh token (issue a new one)
    new_refresh_token = create_refresh_token(user_id=user_id)

    return TokenResponse(
        access_token=access_token,
        refresh_token=new_refresh_token,
        expires_in=ACCESS_TOKEN_EXPIRE_MINUTES * 60,
    )

# ─── Protected Endpoints ───────────────────────────────────────────────────────

@app.get("/api/me", response_model=UserInfo)
def get_me(current_user: UserInfo = Depends(get_current_user)):
    """Any authenticated user can access this."""
    return current_user


@app.delete("/api/users/{user_id}")
def delete_user(
    user_id: str,
    current_user: UserInfo = Depends(require_admin)  # Admin only
):
    """Only admins can delete users."""
    return {"deleted": user_id, "deleted_by": current_user.email}


# Run: uvicorn main:app --reload
# Test: open http://localhost:8000/docs — click "Authorize" to log in
```

### Testing with curl

```bash
# 1. Login
TOKEN=$(curl -s -X POST http://localhost:8000/auth/login \
  -d "username=alice@example.com&password=supersecret" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 2. Access protected endpoint
curl -H "Authorization: Bearer $TOKEN" http://localhost:8000/api/me

# 3. Refresh token
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "<your_refresh_token>"}'
```

---

## Key Takeaways

> Always use HTTPS — JWT signatures only guarantee integrity, not confidentiality. The payload is readable by anyone who intercepts the token.

> Keep access tokens short-lived (15-30 min). Use refresh tokens for seamless UX without compromising security.

> Never store sensitive data in JWT payload — it is base64 encoded, not encrypted.

> For microservices: RS256 lets each service verify tokens using only the public key, without sharing the signing secret.

---

## Next Steps
→ `04_REST_BEST_PRACTICES.md` — Versioning, pagination, error handling, caching
