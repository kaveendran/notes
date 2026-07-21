# JWT — Deep Internals

> **Critical framing:** A JWT is not encryption. It is a signed data structure. Anyone who has the token can read the payload. The signature only proves who issued it and that it hasn't been tampered with. Never put secrets in a JWT.

---

## Structure: Header.Payload.Signature

A JWT is three base64url-encoded strings joined by dots:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6InB1YmxpYzoxIn0
.
eyJzdWIiOiJ1c2VyLTEyMyIsImlzcyI6Imh0dHA6Ly9rZXljbG9hayIsImF1ZCI6ImJpb3ZhdWx0LWFwaSIsImV4cCI6MTczNTcwMDAwMCwiaWF0IjoxNzM1Njk2NDAwLCJlbWFpbCI6ImFsaWNlQG1pdC5lZHUiLCJyZWFsbV9hY2Nlc3MiOnsicm9sZXMiOlsicmVzZWFyY2hlciJdfSwiaXJiX2FwcHJvdmVkIjoidHJ1ZSIsImluc3RpdHV0aW9uIjoibWl0In0
.
SIGNATURE_BYTES_HERE
```

**base64url** is base64 with `+` → `-`, `/` → `_`, and padding `=` removed. This makes JWTs safe to use in URLs and HTTP headers.

---

## Header

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "public:1"
}
```

| Field | Meaning | Security importance |
|---|---|---|
| `alg` | Signing algorithm | **Critical.** Must be validated by receiver. Never accept algorithms you didn't expect. |
| `typ` | Token type ("JWT") | Low. Informational. |
| `kid` | Key ID — which key signed this token | **High.** Used to look up the correct public key in JWKS. Enables key rotation. |

The `kid` maps to an entry in the JWKS endpoint. When Keycloak rotates signing keys, new tokens get a new `kid`. Old tokens remain valid until expiry (their `kid` still resolves to the old public key which Keycloak keeps for a grace period).

---

## Payload — Registered Claims

Every claim has a security purpose. Ignoring any of them creates a vulnerability.

```json
{
  "sub":   "user-uuid-123",
  "iss":   "http://keycloak:8080/realms/biovault",
  "aud":   ["biovault-api"],
  "exp":   1735700000,
  "nbf":   1735696400,
  "iat":   1735696400,
  "jti":   "unique-token-id-xyz",
  "email": "alice@mit.edu",
  "realm_access": { "roles": ["researcher"] },
  "irb_approved": "true",
  "institution":  "mit"
}
```

| Claim | Full Name | Purpose | If ignored |
|---|---|---|---|
| `sub` | Subject | Unique user identifier | Can't distinguish users |
| `iss` | Issuer | Who issued this token (Keycloak realm URL) | Tokens from other realms/issuers accepted |
| `aud` | Audience | Who this token is intended for | Token for App A accepted by App B |
| `exp` | Expiration | Unix timestamp — token invalid after this | Expired tokens remain valid forever |
| `nbf` | Not Before | Token invalid before this time | Future-dated tokens accepted immediately |
| `iat` | Issued At | When the token was issued | Can't detect tokens with bogus timestamps |
| `jti` | JWT ID | Unique token identifier | Replay attacks possible (same token used twice) |

**The `aud` claim is the most commonly skipped.** If your API doesn't check that `aud` contains its own identifier, a token issued for a different service (e.g., the frontend) will be accepted by your API.

---

## Signing Algorithms — Deep Comparison

### HS256 (HMAC-SHA256) — Symmetric

```
signature = HMAC-SHA256(base64url(header) + "." + base64url(payload), secret_key)
```

- **Same key** used to sign and verify
- Keycloak and your API must share the secret
- **Problem:** if the API is compromised → secret leaked → attacker can forge tokens
- **Problem:** algorithm confusion attack (see Attacks section)
- **When OK:** internal microservices where Keycloak and API are in the same trust boundary and the secret is properly managed
- **When not OK:** multiple resource servers, third-party APIs consuming your tokens

### RS256 (RSA-SHA256) — Asymmetric

```
signature = RSA-PKCS1v15-SHA256(base64url(header) + "." + base64url(payload), private_key)
verification = RSA-verify(signature, base64url(header) + "." + base64url(payload), public_key)
```

- Keycloak holds the **private key** (signs tokens)
- Your API holds only the **public key** (verifies signatures)
- If your API is compromised → attacker gets the public key → can verify tokens but **cannot forge** them
- **Key size:** minimum 2048-bit, prefer 4096-bit for long-lived keys
- **This is what Keycloak uses by default**

### ES256 (ECDSA-P256) — Asymmetric, Smaller Keys

```
signature = ECDSA-SHA256(base64url(header) + "." + base64url(payload), private_key_P256)
```

- Same asymmetric properties as RS256
- P-256 (secp256r1) curve
- **Smaller signatures** (~72 bytes vs ~256 bytes for RS256) → smaller tokens
- **Faster verification** than RSA
- Preferred for mobile and IoT where bandwidth and compute matter
- Not universally supported in older libraries (verify library support before switching)

### PS256 (RSA-PSS-SHA256) — Asymmetric with Randomized Padding

- Like RS256 but with probabilistic signature scheme (PSS padding instead of PKCS1v15)
- PSS is theoretically more secure (no known weaknesses vs PKCS1v15's side-channel concerns)
- Produces different signatures for the same input each time (randomized) — no two identical signatures
- Same key sizes as RS256
- Use if your threat model demands maximum RSA security

### Decision Table

| Scenario | Algorithm |
|---|---|
| Keycloak default | RS256 |
| Mobile/IoT token consumers | ES256 |
| Internal service, tight control | HS256 (with care) |
| Maximum RSA security | PS256 |
| Never use | none, HS1, RS512 with <2048 bit |

---

## Token Validation — The Complete Checklist

**Never skip steps.** Every skipped step is a vulnerability.

```python
from jose import jwt, JWTError, ExpiredSignatureError
from jose.exceptions import JWTClaimsError
import httpx
from functools import lru_cache
from datetime import datetime, timezone

KEYCLOAK_URL = "http://keycloak:8080/realms/biovault"
EXPECTED_AUDIENCE = "biovault-api"
ALLOWED_ALGORITHMS = ["RS256"]  # Explicit whitelist — never ["*"]

@lru_cache(maxsize=1)
def get_jwks():
    """Cache JWKS. In production: cache with TTL and refresh on kid miss."""
    response = httpx.get(f"{KEYCLOAK_URL}/protocol/openid-connect/certs")
    response.raise_for_status()
    return response.json()

def validate_token(token: str) -> dict:
    """
    Complete JWT validation. Raises on any failure.
    Returns decoded payload on success.
    """
    # Step 1: Decode header WITHOUT verification to get kid and alg
    # jose does this internally, but understand what's happening
    try:
        unverified_header = jwt.get_unverified_header(token)
    except JWTError:
        raise ValueError("Malformed token: cannot parse header")

    # Step 2: Validate alg BEFORE choosing verification path
    # This prevents algorithm confusion attacks
    alg = unverified_header.get("alg")
    if alg not in ALLOWED_ALGORITHMS:
        raise ValueError(f"Rejected algorithm: {alg}")

    # Step 3: Get kid and find matching key in JWKS
    kid = unverified_header.get("kid")
    jwks = get_jwks()
    signing_key = None
    for key in jwks.get("keys", []):
        if key.get("kid") == kid:
            signing_key = key
            break
    if signing_key is None:
        # kid not found — key might have rotated, refresh JWKS once
        get_jwks.cache_clear()
        jwks = get_jwks()
        for key in jwks.get("keys", []):
            if key.get("kid") == kid:
                signing_key = key
                break
    if signing_key is None:
        raise ValueError(f"No matching key for kid: {kid}")

    # Step 4: Verify signature + all standard claims
    try:
        payload = jwt.decode(
            token,
            signing_key,
            algorithms=ALLOWED_ALGORITHMS,    # Step 2 repeated here — defense in depth
            audience=EXPECTED_AUDIENCE,        # Validates aud claim
            issuer=KEYCLOAK_URL,               # Validates iss claim
            options={
                "verify_exp": True,            # Check expiration
                "verify_nbf": True,            # Check not-before
                "verify_iat": True,            # Check issued-at
                "verify_aud": True,            # Verify audience
                "require_exp": True,           # exp MUST be present
                "require_iat": True,           # iat MUST be present
                "require_nbf": False,          # nbf optional
            }
        )
    except ExpiredSignatureError:
        raise ValueError("Token has expired")
    except JWTClaimsError as e:
        raise ValueError(f"Token claims invalid: {e}")
    except JWTError as e:
        raise ValueError(f"Token validation failed: {e}")

    # Step 5: Additional custom checks
    if "sub" not in payload:
        raise ValueError("Token missing sub claim")

    # Step 6: jti replay check (optional but recommended for sensitive endpoints)
    # In production: check jti against a short-lived Redis cache
    # if redis.get(f"jti:{payload['jti']}"):
    #     raise ValueError("Token replay detected")
    # redis.setex(f"jti:{payload['jti']}", ttl=token_remaining_lifetime, value=1)

    return payload
```

---

## JWKS — Key Discovery and Rotation

**JWKS (JSON Web Key Set)** is a standard JSON document listing public keys.

Keycloak publishes it at:
```
http://keycloak:8080/realms/biovault/protocol/openid-connect/certs
```

Example response:
```json
{
  "keys": [
    {
      "kid": "public:1",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "sVzEq...",   // RSA modulus (base64url)
      "e": "AQAB"        // RSA exponent (65537)
    },
    {
      "kid": "public:2",  // New key — rotation in progress
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "new-n...",
      "e": "AQAB"
    }
  ]
}
```

**Key rotation without downtime:**
1. Keycloak generates new key pair (kid: public:2)
2. New tokens signed with public:2
3. Old tokens (signed with public:1) still valid because Keycloak keeps both in JWKS
4. Old tokens expire naturally (within `exp` window — typically 5 minutes)
5. After grace period, Keycloak removes public:1 from JWKS

**JWKS caching strategy for production:**
```python
import time
from threading import Lock

class JWKSCache:
    def __init__(self, jwks_url: str, ttl: int = 300):
        self.url = jwks_url
        self.ttl = ttl
        self._cache = None
        self._fetched_at = 0
        self._lock = Lock()

    def get(self) -> dict:
        now = time.time()
        if self._cache is None or (now - self._fetched_at) > self.ttl:
            with self._lock:
                if self._cache is None or (now - self._fetched_at) > self.ttl:
                    self._cache = httpx.get(self.url).json()
                    self._fetched_at = now
        return self._cache

    def refresh(self):
        """Called when a kid is not found — force refresh once."""
        with self._lock:
            self._cache = httpx.get(self.url).json()
            self._fetched_at = time.time()
        return self._cache
```

---

## Token Size

JWTs grow with every claim you add. This matters because:
- HTTP headers have limits (typically 8KB per header, but nginx default is 4KB)
- Cookies have a 4KB limit
- Every request carries the token → large tokens increase bandwidth

**Keycloak default access token with all claims enabled:** 1.5–3KB
**With custom attributes (irb_approved, institution, etc.):** 2–4KB
**With group memberships:** grows quickly

**Solutions:**
- Only include claims you actually need (minimize protocol mappers)
- Use token introspection: store token reference, validate via Keycloak's `/introspect` endpoint (costs a network call per request)
- Audience scoping: different tokens for different APIs, each with only relevant claims

---

## Opaque Tokens vs JWTs

| | JWT | Opaque Token |
|---|---|---|
| Validation | Local (verify signature) — no network call | Remote (introspect at Keycloak) — network call per request |
| Revocation | Can't revoke before expiry (stateless) | Revoke immediately at Keycloak |
| Contents | Visible to anyone with the token | Hidden — reference to server-side data |
| Performance | Fast local validation | Latency of network call |
| Token theft window | Duration of exp (5-15 min) | Immediate on revocation |

**Keycloak's refresh tokens are opaque** (by default) — they exist only as references, making them revocable. Access tokens are JWTs.

For high-security scenarios (financial, medical): use short-lived JWTs (5 min) + token introspection on revocation events (CAE).

---

## Refresh Token Rotation

Every time you use a refresh token, you should receive a new one — and the old one should be invalidated.

```
Initial login:
  access_token:  eyJ... (expires in 5 min)
  refresh_token: abc123  (expires in 30 min)

After 5 minutes (access token expired):
Client → POST /token {grant_type: refresh_token, refresh_token: abc123}
Keycloak:
  → invalidates abc123
  → issues new access_token + new refresh_token
  ← access_token: eyJ... (new, 5 min)
  ← refresh_token: def456 (new, 30 min)
```

**Why rotation matters:** If refresh token abc123 is stolen, the attacker also uses it. When the legitimate client next tries to refresh, Keycloak detects that abc123 was already used (it's invalidated) and invalidates the entire session — forcing re-authentication. Without rotation: the attacker silently uses the stolen refresh token indefinitely.

In Keycloak: Realm Settings → Tokens → Revoke Refresh Token: ON, Refresh Token Max Reuse: 0

---

## Attacks

### 1. alg:none Attack

JWT allows `"alg": "none"` meaning unsigned — verification is supposed to reject this.

```python
# Attacker crafts:
header = {"alg": "none", "typ": "JWT"}
payload = {"sub": "attacker", "role": "admin", "exp": 9999999999}
token = base64url(header) + "." + base64url(payload) + "."  # empty signature

# Vulnerable library:
jwt.decode(token, key, algorithms=["RS256", "none"])  # "none" in the list!
```

**Prevention:** explicit algorithm whitelist that never includes "none":
```python
jwt.decode(token, key, algorithms=["RS256"])  # Never include "none"
```

### 2. Algorithm Confusion (RS256 → HS256)

If your system accepts both RS256 and HS256:

```
Keycloak's public key = (a known RSA public key — not secret, in JWKS)

Attacker:
  header = {"alg": "HS256"}  # Changed to symmetric
  payload = {whatever claims they want}
  signature = HMAC-SHA256(header + "." + payload, keycloak_public_key_as_bytes)

Vulnerable server:
  sees alg=HS256 → uses symmetric verification
  uses the server's "public key" as the HMAC secret (it's public — attacker has it)
  → signature verifies → token accepted
```

**Prevention:** 
```python
# On the server, pin the algorithm — never accept what the token header claims
EXPECTED_ALG = "RS256"
unverified_header = jwt.get_unverified_header(token)
if unverified_header["alg"] != EXPECTED_ALG:
    raise ValueError("Algorithm mismatch")
# Then decode with explicit algorithm
jwt.decode(token, rsa_public_key, algorithms=["RS256"])
```

### 3. Weak Secret Brute Force (HS256)

HS256 secrets that are short, dictionary-based, or predictable can be brute-forced offline.

```bash
# Attacker has a JWT with HS256. They run:
hashcat -a 0 -m 16500 <token> wordlist.txt
# Or john:
john --wordlist=wordlist.txt --format=HMAC-SHA256 jwt.txt
```

Once cracked: attacker can forge arbitrary tokens.

**Prevention:** Use RS256/ES256. If you must use HS256: minimum 256 bits of entropy (32 random bytes), stored in a secret manager, never in code or config files.

### 4. `aud` Claim Bypass

```python
# App A issues tokens with aud: ["app-a"]
# App B should reject these, but doesn't check aud:

# Vulnerable App B:
payload = jwt.decode(token, key, algorithms=["RS256"])  # No audience check!
# Token for App A now works at App B
```

**Prevention:** Always specify audience in decode:
```python
jwt.decode(token, key, algorithms=["RS256"], audience="biovault-api")
```

### 5. JWT Leakage in Logs / Referrer Headers

```
# If token in URL query param:
GET /genome?token=eyJhbG...
# → appears in nginx access logs
# → appears in Referer header when user navigates to external link
# → appears in browser history
```

**Prevention:**
- Tokens only in `Authorization: Bearer` header or `httpOnly` cookie — never in URL
- Configure logging to mask Authorization headers:
```python
import logging

class SensitiveDataFilter(logging.Filter):
    def filter(self, record):
        if hasattr(record, 'message'):
            record.message = record.message.replace(
                re.search(r'Bearer [A-Za-z0-9._-]+', record.message).group(),
                'Bearer [REDACTED]'
            ) if re.search(r'Bearer [A-Za-z0-9._-]+', record.message) else record.message
        return True
```

### 6. localStorage vs httpOnly Cookie

| | localStorage | httpOnly Cookie |
|---|---|---|
| XSS risk | **High** — any JS can read it | Safe — JS cannot access httpOnly |
| CSRF risk | Safe — not auto-sent | **Present** — browser auto-sends cookies |
| Mobile | Fine | Difficult |
| Mitigation | CSP, sanitize inputs | SameSite=Strict or CSRF token |

**Recommendation:** httpOnly cookie + SameSite=Strict for web apps. For mobile/SPA that needs to send to multiple domains: localStorage + aggressive CSP + XSS prevention.

---

## FastAPI JWT Dependency Pattern

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2AuthorizationCodeBearer
from pydantic import BaseModel
from typing import List, Optional

oauth2_scheme = OAuth2AuthorizationCodeBearer(
    authorizationUrl="http://keycloak:8080/realms/biovault/protocol/openid-connect/auth",
    tokenUrl="http://keycloak:8080/realms/biovault/protocol/openid-connect/token",
)

class TokenData(BaseModel):
    sub: str
    email: Optional[str] = None
    roles: List[str] = []
    institution: Optional[str] = None
    irb_approved: bool = False

async def get_current_user(token: str = Depends(oauth2_scheme)) -> TokenData:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = validate_token(token)
        return TokenData(
            sub=payload["sub"],
            email=payload.get("email"),
            roles=payload.get("realm_access", {}).get("roles", []),
            institution=payload.get("institution"),
            irb_approved=payload.get("irb_approved", "false").lower() == "true",
        )
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=str(e),
            headers={"WWW-Authenticate": "Bearer"},
        )

def require_role(role: str):
    async def role_checker(user: TokenData = Depends(get_current_user)) -> TokenData:
        if role not in user.roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Role '{role}' required"
            )
        return user
    return role_checker
```

---

## Check Your Understanding

1. A JWT has `"alg": "RS256"` in the header. Your validation code calls `jwt.decode(token, public_key, algorithms=["RS256", "HS256"])`. What attack does this enable, and why?
2. Your access tokens have a 5-minute expiry. A researcher's account is compromised and you disable their Keycloak account immediately. How long do their existing access tokens remain valid? How would you reduce this window?
3. Explain why the `aud` claim matters even if you validate the signature and expiry correctly.
4. A developer adds `department` and `projects` (an array of 50 project IDs) to the JWT via protocol mapper. What problem does this create, and what's a better architecture?
5. Your API validates tokens from Keycloak. A colleague's API also validates tokens from Keycloak. Alice gets a token for the colleague's API. Can she use it at your API? Walk through the validation steps that prevent this.
