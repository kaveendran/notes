# Lab 01 — JWT From Scratch

> **Objective:** Understand every byte of a JWT by building issuance and validation manually in Python, with no `python-jose` magic. Then understand *why* the library exists and how to use it safely.

---

## Learning Outcomes

By the end of this lab you will be able to:
- Describe the exact binary structure of a JWT: header, payload, signature
- Implement RS256 JWT creation using only the `cryptography` library
- Implement JWT validation including signature verification, expiry, issuer, audience
- Identify and exploit the `alg: none` vulnerability and the algorithm confusion attack
- Decode and validate tokens using `python-jose` with explicit algorithm pinning
- Serve a JWKS endpoint from FastAPI and validate tokens against it

---

## Prerequisites

- Python 3.11+ installed
- Docker Desktop running
- `01_FUNDAMENTALS.md` and `02_OIDC_AND_OAUTH2.md` read and understood
- Familiarity with base64 encoding and JSON

---

## Theory Recap

A JWT is exactly three base64url-encoded JSON blobs joined by dots: `header.payload.signature`. The header declares the algorithm; the payload carries claims about who you are and what you can do; the signature proves the first two parts haven't been tampered with. Keycloak issues RS256 tokens — meaning it signs with a private RSA key and your API verifies with the corresponding public key fetched from the JWKS endpoint (`/realms/{realm}/protocol/openid-connect/certs`). Local validation is fast because it requires no round-trip to Keycloak; this is the standard pattern for every resource server you build.

---

## Project Layout

```
lab01/
├── requirements.txt
├── part1_build_jwt.py
├── part2_validate_jwt.py
├── part3_jose_safe.py
└── part4_jwks_server/
    ├── main.py
    └── client.py
```

---

## Setup

```bash
mkdir lab01 && cd lab01
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install cryptography python-jose[cryptography] fastapi uvicorn httpx
```

**`requirements.txt`**
```
cryptography==42.0.8
python-jose[cryptography]==3.3.0
fastapi==0.111.0
uvicorn[standard]==0.30.1
httpx==0.27.0
```

---

## Part 1 — Manual JWT Construction

No libraries except `cryptography` for the RSA key and `json`/`base64` from stdlib.

**`part1_build_jwt.py`**

```python
"""
Manual JWT construction using RS256.
We do every step by hand so you can see what the library hides.
"""

import json
import base64
import hashlib
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes, serialization
import time


# ─── Step 1: Generate an RSA key pair ─────────────────────────────────────────
# In production Keycloak holds these keys. Here we generate our own.

private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048,
)
public_key = private_key.public_key()

print("RSA key pair generated.")
print("Private key (never share this):")
print(private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.TraditionalOpenSSL,
    encryption_algorithm=serialization.NoEncryption()
).decode())


# ─── Step 2: Define the JWT Header ────────────────────────────────────────────
# alg: RS256 — HMAC would use HS256. RS256 = RSA + SHA-256.
# typ: JWT   — always "JWT" for JSON Web Tokens.
# kid: key ID — used by the JWKS endpoint so validators pick the right key.

header = {
    "alg": "RS256",
    "typ": "JWT",
    "kid": "my-key-id-001",
}

print("\n--- JWT Header ---")
print(json.dumps(header, indent=2))


# ─── Step 3: Define the JWT Payload (Claims) ──────────────────────────────────
# Standard registered claims (RFC 7519):
#   iss = issuer  (who created this token — your auth server URL)
#   sub = subject (who this token is about — the user's ID)
#   aud = audience (intended recipient — your API's client_id)
#   exp = expiration time (Unix timestamp)
#   iat = issued at (Unix timestamp)
#   jti = JWT ID (unique token ID — prevents replay attacks if you track these)
#
# Custom claims (anything else your application needs):
#   realm_access.roles = the Keycloak RBAC pattern

now = int(time.time())

payload = {
    "iss": "http://localhost:8080/realms/biovault",
    "sub": "user-abc123",
    "aud": "biovault-api",
    "exp": now + 300,          # expires in 5 minutes
    "iat": now,
    "jti": "unique-token-id-xyz",
    "email": "researcher1@hospital.org",
    "preferred_username": "researcher1",
    "realm_access": {
        "roles": ["researcher", "offline_access"]
    },
    "institution": "general-hospital",
    "irb_approved": "true",
}

print("\n--- JWT Payload ---")
print(json.dumps(payload, indent=2))


# ─── Step 4: Base64url Encoding ───────────────────────────────────────────────
# base64url differs from standard base64:
#   + → -
#   / → _
#   = padding removed
# This makes it safe in URLs and HTTP headers.

def base64url_encode(data: bytes) -> str:
    """Encode bytes to base64url string (no padding)."""
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")


def json_to_b64url(obj: dict) -> str:
    """JSON-serialize then base64url-encode a dict."""
    # sort_keys=True for determinism; separators remove spaces (compact JSON)
    json_bytes = json.dumps(obj, separators=(",", ":"), sort_keys=True).encode("utf-8")
    return base64url_encode(json_bytes)


header_b64  = json_to_b64url(header)
payload_b64 = json_to_b64url(payload)

print(f"\n--- Encoded Header ---\n{header_b64}")
print(f"\n--- Encoded Payload ---\n{payload_b64}")


# ─── Step 5: Create the Signing Input ─────────────────────────────────────────
# The signature covers EXACTLY: base64url(header) + "." + base64url(payload)
# Changing any bit of either invalidates the signature.

signing_input = f"{header_b64}.{payload_b64}"
signing_input_bytes = signing_input.encode("ascii")

print(f"\n--- Signing Input (header.payload) ---\n{signing_input}")


# ─── Step 6: Sign with RS256 ──────────────────────────────────────────────────
# RS256 = RSASSA-PKCS1-v1_5 with SHA-256.
# The private key signs; the public key verifies.
# Anyone can verify but only the key holder can sign.

signature_bytes = private_key.sign(
    signing_input_bytes,
    padding.PKCS1v15(),         # PKCS#1 v1.5 padding (not PSS — JWT spec uses v1.5)
    hashes.SHA256()
)

signature_b64 = base64url_encode(signature_bytes)
print(f"\n--- Signature (base64url) ---\n{signature_b64}")


# ─── Step 7: Assemble the Token ───────────────────────────────────────────────

jwt_token = f"{header_b64}.{payload_b64}.{signature_b64}"

print(f"\n--- Complete JWT ---")
print(jwt_token)
print(f"\nToken length: {len(jwt_token)} characters")
print(f"Parts: header={len(header_b64)}, payload={len(payload_b64)}, sig={len(signature_b64)}")

# Save keys and token for Part 2
import pickle
with open("lab01_keys.pkl", "wb") as f:
    pickle.dump({
        "private_key": private_key,
        "public_key": public_key,
        "token": jwt_token,
        "header_b64": header_b64,
        "payload_b64": payload_b64,
    }, f)

print("\nKeys and token saved to lab01_keys.pkl")
print("\nPaste your token at https://jwt.io to inspect it visually.")
```

Run it:
```bash
python part1_build_jwt.py
```

**What to observe:**
1. The token printed has exactly two dots in it
2. Paste it at `https://jwt.io` — it decodes instantly without a key because the header and payload are just base64
3. JWT.io shows "Invalid Signature" because it doesn't have our public key — that's correct and expected

---

## Part 2 — Manual JWT Validation

**`part2_validate_jwt.py`**

```python
"""
Manual JWT validation — and two attacks that break naive implementations.
"""

import json
import base64
import pickle
import time
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives import hashes
from cryptography.exceptions import InvalidSignature


# Load the token and keys from Part 1
with open("lab01_keys.pkl", "rb") as f:
    data = pickle.load(f)

public_key = data["public_key"]
token      = data["token"]

print(f"Token to validate:\n{token}\n")


# ─── Utility: base64url decode ────────────────────────────────────────────────

def base64url_decode(s: str) -> bytes:
    """Decode base64url string to bytes. Adds padding back."""
    # base64 requires length divisible by 4 — add = padding
    padding_needed = 4 - len(s) % 4
    if padding_needed != 4:
        s += "=" * padding_needed
    return base64.urlsafe_b64decode(s)


# ─── Step 1: Split the token ──────────────────────────────────────────────────

def split_token(token: str):
    parts = token.split(".")
    if len(parts) != 3:
        raise ValueError(f"JWT must have 3 parts, got {len(parts)}")
    return parts[0], parts[1], parts[2]

header_b64, payload_b64, sig_b64 = split_token(token)


# ─── Step 2: Decode header and extract algorithm ──────────────────────────────

header_bytes = base64url_decode(header_b64)
header       = json.loads(header_bytes)

print(f"Decoded header: {header}")
alg = header.get("alg")
kid = header.get("kid")
print(f"Algorithm: {alg}, Key ID: {kid}")


# ─── Step 3: CRITICAL — Validate the algorithm BEFORE doing anything else ─────
#
# The alg:none attack: an attacker strips the signature and sets alg="none".
# Naive validators that trust the header's alg value will skip signature check.
# ALWAYS whitelist algorithms. Never trust the token to tell you which alg to use.

ALLOWED_ALGORITHMS = {"RS256"}   # explicit allowlist — never "none", never "HS256"

if alg not in ALLOWED_ALGORITHMS:
    raise ValueError(
        f"SECURITY ERROR: Algorithm '{alg}' is not allowed. "
        f"Allowed: {ALLOWED_ALGORITHMS}. "
        f"This may be an alg:none attack or algorithm confusion attempt."
    )

print(f"Algorithm '{alg}' is in the allowlist. Proceeding.")


# ─── Step 4: Verify the signature ─────────────────────────────────────────────

signing_input = f"{header_b64}.{payload_b64}".encode("ascii")
signature     = base64url_decode(sig_b64)

try:
    public_key.verify(
        signature,
        signing_input,
        padding.PKCS1v15(),
        hashes.SHA256()
    )
    print("Signature VALID.")
except InvalidSignature:
    raise ValueError("SECURITY ERROR: Signature is invalid. Token has been tampered with.")


# ─── Step 5: Decode payload ───────────────────────────────────────────────────

payload_bytes = base64url_decode(payload_b64)
payload       = json.loads(payload_bytes)

print(f"\nDecoded payload:\n{json.dumps(payload, indent=2)}")


# ─── Step 6: Validate claims ──────────────────────────────────────────────────

now = int(time.time())

# Check expiry
exp = payload.get("exp")
if exp is None:
    raise ValueError("Token has no expiry claim. Reject.")
if now >= exp:
    raise ValueError(f"Token expired at {exp}, current time is {now}.")
print(f"Token expires in {exp - now} seconds. Valid.")

# Check issuer
EXPECTED_ISSUER = "http://localhost:8080/realms/biovault"
iss = payload.get("iss")
if iss != EXPECTED_ISSUER:
    raise ValueError(f"Issuer mismatch. Expected '{EXPECTED_ISSUER}', got '{iss}'.")
print(f"Issuer '{iss}' matches.")

# Check audience
EXPECTED_AUDIENCE = "biovault-api"
aud = payload.get("aud")
# aud can be a string or a list of strings (RFC 7519)
aud_list = [aud] if isinstance(aud, str) else aud
if EXPECTED_AUDIENCE not in aud_list:
    raise ValueError(f"Audience mismatch. Expected '{EXPECTED_AUDIENCE}', got '{aud}'.")
print(f"Audience '{aud}' matches.")

print("\nAll validation checks passed.")
print(f"Authenticated user: {payload['sub']} ({payload.get('email')})")
print(f"Roles: {payload.get('realm_access', {}).get('roles', [])}")


# ─────────────────────────────────────────────────────────────────────────────
# ATTACK DEMONSTRATION 1: The alg:none Attack
# ─────────────────────────────────────────────────────────────────────────────
print("\n" + "="*60)
print("ATTACK 1: alg:none")
print("="*60)
print("""
An attacker intercepts a valid token. They:
1. Decode the header
2. Change alg to "none"
3. Drop the signature entirely
4. Re-encode and submit

A VULNERABLE validator that trusts the token's alg claim will
skip the signature check entirely and accept the forged token.
""")

import base64 as _b64

# Attacker forges the header
forged_header = {"alg": "none", "typ": "JWT", "kid": "my-key-id-001"}
forged_header_b64 = base64.urlsafe_b64encode(
    json.dumps(forged_header, separators=(",", ":"), sort_keys=True).encode()
).rstrip(b"=").decode()

# Original payload — attacker hasn't touched it
# They could also modify claims here (e.g., add admin role)
attacker_payload = dict(payload)
attacker_payload["realm_access"] = {"roles": ["researcher", "institution-admin"]}
attacker_payload_b64 = base64.urlsafe_b64encode(
    json.dumps(attacker_payload, separators=(",", ":"), sort_keys=True).encode()
).rstrip(b"=").decode()

forged_token = f"{forged_header_b64}.{attacker_payload_b64}."   # no signature
print(f"Forged token (alg:none):\n{forged_token}\n")

print("Our validator correctly rejects it:")
try:
    forged_alg = json.loads(base64url_decode(forged_token.split(".")[0])).get("alg")
    if forged_alg not in ALLOWED_ALGORITHMS:
        print(f"  BLOCKED: Algorithm '{forged_alg}' not in allowlist.")
except Exception as e:
    print(f"  BLOCKED: {e}")

print("""
VULNERABLE validator (what NOT to do):

  alg = token_header["alg"]        # trusting attacker-supplied value
  if alg == "none":
      return payload                # NO signature check!
  elif alg == "RS256":
      verify_rsa(payload, sig)

Fix: NEVER read the algorithm from the token. Hardcode it in your validator.
""")


# ─────────────────────────────────────────────────────────────────────────────
# ATTACK DEMONSTRATION 2: Algorithm Confusion (RS256 → HS256)
# ─────────────────────────────────────────────────────────────────────────────
print("="*60)
print("ATTACK 2: Algorithm Confusion (RS256 → HS256)")
print("="*60)
print("""
Your API is configured to accept RS256 tokens.
The public key is publicly available (it's on the JWKS endpoint).

Attack:
1. Attacker downloads your API's RSA public key (public — anyone can get it)
2. Attacker forges a token with alg=HS256
3. Signs it using the RSA PUBLIC KEY as the HMAC secret
4. A VULNERABLE validator that accepts both RS256 and HS256 will:
   - See alg=HS256
   - Use the public key as the HMAC secret
   - The verification passes because attacker used that same key to sign

This is the "algorithm confusion" or "key confusion" attack.
""")

import hmac
import hashlib

# Get the public key in PEM format — this is publicly available
public_key_pem = data["public_key"].public_bytes(
    encoding=b"\x2d\x2d\x2d\x2d\x2d" and __import__("cryptography.hazmat.primitives.serialization", fromlist=["Encoding"]).Encoding.PEM,
    format=__import__("cryptography.hazmat.primitives.serialization", fromlist=["PublicFormat"]).PublicFormat.SubjectPublicKeyInfo,
)

# Attacker forges header with HS256
confused_header = {"alg": "HS256", "typ": "JWT"}
confused_header_b64 = base64.urlsafe_b64encode(
    json.dumps(confused_header, separators=(",", ":"), sort_keys=True).encode()
).rstrip(b"=").decode()

confused_payload = dict(payload)
confused_payload["realm_access"] = {"roles": ["institution-admin"]}
confused_payload_b64 = base64.urlsafe_b64encode(
    json.dumps(confused_payload, separators=(",", ":"), sort_keys=True).encode()
).rstrip(b"=").decode()

signing_input_confused = f"{confused_header_b64}.{confused_payload_b64}".encode("ascii")

# Sign with HMAC-SHA256 using the RSA PUBLIC KEY as the secret
confused_sig = hmac.new(public_key_pem, signing_input_confused, hashlib.sha256).digest()
confused_sig_b64 = base64.urlsafe_b64encode(confused_sig).rstrip(b"=").decode()

confused_token = f"{confused_header_b64}.{confused_payload_b64}.{confused_sig_b64}"
print(f"Confusion attack token (HS256 signed with RSA public key):\n{confused_token}\n")

print("Our validator correctly rejects it:")
try:
    confused_alg = json.loads(base64url_decode(confused_token.split(".")[0])).get("alg")
    if confused_alg not in ALLOWED_ALGORITHMS:
        print(f"  BLOCKED: Algorithm 'HS256' not in allowlist {{RS256}}.")
except Exception as e:
    print(f"  BLOCKED: {e}")

print("""
VULNERABLE validator (what NOT to do):

  alg = header["alg"]
  if alg == "RS256":
      jwt.decode(token, public_key, algorithms=["RS256", "HS256"])  # ← BUG: both allowed
  # → attacker's HS256 token passes!

Fix: Pass a SINGLE algorithm. algorithms=["RS256"] only.
""")
```

Run it:
```bash
python part2_validate_jwt.py
```

---

## Part 3 — Using python-jose the Safe Way

**`part3_jose_safe.py`**

```python
"""
Correct python-jose usage. Shows what the library does under the hood
and the one parameter that makes it safe: algorithms=[].
"""

import pickle
import time
import json
from jose import jwt, JWTError
from jose.constants import ALGORITHMS
from cryptography.hazmat.primitives import serialization


# Load keys from Part 1
with open("lab01_keys.pkl", "rb") as f:
    data = pickle.load(f)

private_key = data["private_key"]
public_key  = data["public_key"]

# python-jose accepts PEM strings
private_pem = private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.TraditionalOpenSSL,
    encryption_algorithm=serialization.NoEncryption()
).decode()

public_pem = public_key.public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo,
).decode()


# ─── Issuing a token with python-jose ─────────────────────────────────────────

now = int(time.time())

claims = {
    "iss": "http://localhost:8080/realms/biovault",
    "sub": "user-abc123",
    "aud": "biovault-api",
    "exp": now + 300,
    "iat": now,
    "email": "researcher1@hospital.org",
    "preferred_username": "researcher1",
    "realm_access": {
        "roles": ["researcher"]
    },
    "institution": "general-hospital",
    "irb_approved": "true",
}

token = jwt.encode(
    claims,
    private_pem,
    algorithm=ALGORITHMS.RS256,   # explicit — no ambiguity
    headers={"kid": "my-key-id-001"},
)

print("Token issued by python-jose:")
print(token)
print()


# ─── Validating a token with python-jose ──────────────────────────────────────
# The CRITICAL parameter: algorithms=["RS256"]
# Without it, jose will accept whatever alg the token claims.

def validate_token_safe(token: str, public_key_pem: str) -> dict:
    """
    Safe token validation.
    - algorithms= is an EXPLICIT allowlist. Never omit this.
    - audience= checks the aud claim. Never skip this.
    - issuer= checks the iss claim. Never skip this.
    """
    try:
        payload = jwt.decode(
            token,
            public_key_pem,
            algorithms=["RS256"],          # EXPLICIT — prevents alg confusion
            audience="biovault-api",       # EXPLICIT — prevents audience confusion
            issuer="http://localhost:8080/realms/biovault",  # EXPLICIT
            options={
                "verify_exp": True,        # verify expiry (default True, explicit is clearer)
                "verify_iat": True,        # verify issued-at
                "verify_nbf": True,        # verify not-before
                "require_aud": True,       # require aud claim to be present
                "require_exp": True,       # require exp claim to be present
                "require_iat": True,       # require iat claim to be present
            }
        )
        return payload
    except JWTError as e:
        raise ValueError(f"Token validation failed: {e}")


payload = validate_token_safe(token, public_pem)
print("Validation passed. Claims:")
print(json.dumps(payload, indent=2))


# ─── Demonstrating jose rejecting the alg:none attack ─────────────────────────

print("\n--- Attempting alg:none with python-jose ---")
import base64

forged_header = base64.urlsafe_b64encode(
    b'{"alg":"none","typ":"JWT"}'
).rstrip(b"=").decode()
forged_payload = base64.urlsafe_b64encode(
    json.dumps(claims).encode()
).rstrip(b"=").decode()
forged_token = f"{forged_header}.{forged_payload}."

try:
    validate_token_safe(forged_token, public_pem)
    print("ERROR: This should not have succeeded!")
except ValueError as e:
    print(f"Correctly rejected: {e}")


# ─── IMPORTANT: Options that disable checks (NEVER use in production) ─────────

print("\n--- DANGEROUS OPTIONS (shown only to understand what NOT to do) ---")
print("""
# DO NOT USE THESE IN PRODUCTION:
jwt.decode(
    token,
    public_key,
    algorithms=["RS256"],
    options={
        "verify_exp": False,    # ← accepts expired tokens
        "verify_aud": False,    # ← accepts tokens for any audience
        "verify_iss": False,    # ← accepts tokens from any issuer
        "verify_signature": False,  # ← accepts forged tokens (CRITICAL)
    }
)

Only legitimate use: debugging with a token that has already expired.
Never commit code with these options disabled.
""")


# ─── Extracting claims after validation ───────────────────────────────────────

print("--- Extracting BioVault-specific claims ---")
try:
    result = validate_token_safe(token, public_pem)

    user_id    = result["sub"]
    email      = result.get("email")
    roles      = result.get("realm_access", {}).get("roles", [])
    institution = result.get("institution")
    irb         = result.get("irb_approved") == "true"

    print(f"User:        {user_id}")
    print(f"Email:       {email}")
    print(f"Roles:       {roles}")
    print(f"Institution: {institution}")
    print(f"IRB Approved:{irb}")

except ValueError as e:
    print(f"Access denied: {e}")
```

Run it:
```bash
python part3_jose_safe.py
```

---

## Part 4 — JWKS Endpoint + Discovery

In production your API fetches Keycloak's public keys from the JWKS endpoint and caches them. Here we simulate this end-to-end.

**`part4_jwks_server/main.py`**

```python
"""
FastAPI app that:
1. Holds an RSA key pair (simulating Keycloak's keys)
2. Exposes a JWKS endpoint at /realms/biovault/protocol/openid-connect/certs
3. Issues test tokens at /token (simulating Keycloak's token endpoint)
4. Protects /api/genome with JWT validation using its own JWKS

This is a complete simulation. Real code would point to actual Keycloak URLs.
"""

import time
import json
import base64
from typing import Optional

from fastapi import FastAPI, HTTPException, Depends
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError, jwk
from jose.utils import base64url_decode as jose_b64decode
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.backends import default_backend
import uvicorn


app = FastAPI(title="BioVault JWKS Simulation")

# ─── Key Generation ──────────────────────────────────────────────────────────
# In real Keycloak this happens at startup and keys rotate periodically.
# The kid (key ID) is how validators know which key to use when multiple keys exist.

_private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048,
    backend=default_backend()
)
_public_key = _private_key.public_key()

KEY_ID = "biovault-key-2024-001"
REALM  = "biovault"
ISSUER = f"http://localhost:8000/realms/{REALM}"

# Serialize private key to PEM for jose
_private_pem = _private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.TraditionalOpenSSL,
    encryption_algorithm=serialization.NoEncryption()
).decode()


def _public_key_numbers_to_jwk() -> dict:
    """
    Convert RSA public key to JWK format.
    JWK = JSON Web Key. The JWKS endpoint returns an array of these.
    
    For RSA keys:
      kty = "RSA"
      n   = modulus (big integer, base64url encoded)
      e   = public exponent (usually 65537, base64url encoded)
      kid = key ID (matches the kid in the token header)
      use = "sig" (this key is for signatures, not encryption)
      alg = "RS256" (algorithm this key is used with)
    """
    pub_numbers = _public_key.public_key().key_size  # just check it works
    pub_numbers = _public_key.public_numbers()

    def int_to_base64url(n: int) -> str:
        byte_length = (n.bit_length() + 7) // 8
        n_bytes = n.to_bytes(byte_length, byteorder="big")
        return base64.urlsafe_b64encode(n_bytes).rstrip(b"=").decode("ascii")

    return {
        "kty": "RSA",
        "use": "sig",
        "alg": "RS256",
        "kid": KEY_ID,
        "n": int_to_base64url(pub_numbers.n),   # modulus
        "e": int_to_base64url(pub_numbers.e),   # exponent (65537 = "AQAB")
    }


# ─── Endpoints ────────────────────────────────────────────────────────────────

@app.get("/realms/{realm}/protocol/openid-connect/certs")
async def jwks_endpoint(realm: str):
    """
    The JWKS endpoint. This is what your API calls once at startup
    to get the public keys for token validation.
    
    Returns a "JSON Web Key Set" — an array of JWKs.
    Multiple keys can exist simultaneously (for key rotation — old tokens
    still valid while new tokens use the new key).
    """
    if realm != REALM:
        raise HTTPException(404, f"Realm '{realm}' not found")
    
    return {
        "keys": [
            _public_key_numbers_to_jwk()
        ]
    }


@app.get("/realms/{realm}/.well-known/openid-configuration")
async def discovery_endpoint(realm: str):
    """
    OpenID Connect Discovery document.
    Your application should fetch this first — it gives you all other URLs.
    Real Keycloak serves this at: /realms/{realm}/.well-known/openid-configuration
    """
    if realm != REALM:
        raise HTTPException(404, f"Realm '{realm}' not found")
    
    base = f"http://localhost:8000/realms/{realm}"
    return {
        "issuer": base,
        "authorization_endpoint": f"{base}/protocol/openid-connect/auth",
        "token_endpoint": f"{base}/protocol/openid-connect/token",
        "userinfo_endpoint": f"{base}/protocol/openid-connect/userinfo",
        "jwks_uri": f"{base}/protocol/openid-connect/certs",
        "token_introspection_endpoint": f"{base}/protocol/openid-connect/token/introspect",
        "id_token_signing_alg_values_supported": ["RS256"],
        "subject_types_supported": ["public"],
        "response_types_supported": ["code"],
        "grant_types_supported": ["authorization_code", "client_credentials", "refresh_token"],
    }


@app.post("/realms/{realm}/protocol/openid-connect/token")
async def issue_token(realm: str, username: str = "researcher1", role: str = "researcher"):
    """
    Simplified token issuance (for testing only — real Keycloak requires auth).
    Issues a signed JWT using our RSA private key.
    """
    if realm != REALM:
        raise HTTPException(404, f"Realm '{realm}' not found")
    
    now = int(time.time())
    claims = {
        "iss": ISSUER,
        "sub": f"user-{username}-id",
        "aud": "biovault-api",
        "exp": now + 300,
        "iat": now,
        "email": f"{username}@hospital.org",
        "preferred_username": username,
        "realm_access": {
            "roles": [role, "offline_access"]
        },
        "institution": "general-hospital",
        "irb_approved": "true" if role == "researcher" else "false",
    }
    
    token = jwt.encode(
        claims,
        _private_pem,
        algorithm="RS256",
        headers={"kid": KEY_ID},
    )
    
    return {
        "access_token": token,
        "token_type": "Bearer",
        "expires_in": 300,
    }


# ─── Protected Resource ───────────────────────────────────────────────────────

# Cache for JWKS (in production, refresh this when a new kid appears)
_jwks_cache: Optional[dict] = None

security = HTTPBearer()


async def get_jwks() -> dict:
    """Fetch and cache the JWKS. In production use cachetools with TTL."""
    global _jwks_cache
    if _jwks_cache is None:
        # In production: httpx.get(keycloak_jwks_url)
        # Here we just call our own endpoint
        import httpx
        async with httpx.AsyncClient() as client:
            resp = await client.get(f"http://localhost:8000/realms/{REALM}/protocol/openid-connect/certs")
            _jwks_cache = resp.json()
    return _jwks_cache


async def validate_bearer_token(
    credentials: HTTPAuthorizationCredentials = Depends(security)
) -> dict:
    """
    FastAPI dependency that validates the Bearer token from the Authorization header.
    
    Flow:
    1. Extract Bearer token from header
    2. Fetch JWKS (cached)
    3. Find the key matching the token's kid
    4. Validate signature, exp, iss, aud
    5. Return claims
    """
    token = credentials.credentials
    
    # Step 2: Get JWKS
    jwks = await get_jwks()
    
    # Step 3: Find the right key by kid
    # Decode header WITHOUT verification to find kid
    header_segment = token.split(".")[0]
    # Add padding
    padded = header_segment + "=" * (4 - len(header_segment) % 4)
    header = json.loads(base64.urlsafe_b64decode(padded))
    token_kid = header.get("kid")
    
    matching_key = None
    for key_data in jwks.get("keys", []):
        if key_data.get("kid") == token_kid:
            matching_key = key_data
            break
    
    if matching_key is None:
        raise HTTPException(
            status_code=401,
            detail=f"Unknown key ID '{token_kid}'. Token may be from a different issuer."
        )
    
    # Step 4: Validate
    try:
        payload = jwt.decode(
            token,
            matching_key,       # jose can take the JWK dict directly
            algorithms=["RS256"],
            audience="biovault-api",
            issuer=ISSUER,
        )
        return payload
    except JWTError as e:
        raise HTTPException(status_code=401, detail=f"Invalid token: {str(e)}")


@app.get("/api/genome")
async def get_genome_data(claims: dict = Depends(validate_bearer_token)):
    """
    Protected endpoint. Requires a valid JWT.
    Returns mock genome data for the authenticated user.
    """
    roles = claims.get("realm_access", {}).get("roles", [])
    if "researcher" not in roles and "clinician" not in roles:
        raise HTTPException(status_code=403, detail="Requires researcher or clinician role")
    
    return {
        "message": "Genome data access granted",
        "user": claims["sub"],
        "email": claims.get("email"),
        "institution": claims.get("institution"),
        "data": {
            "genome_id": "GEN-001",
            "sequence_length": 3_200_000_000,
            "reference": "GRCh38",
            "variant_count": 4_821_043,
        }
    }


@app.get("/health")
async def health():
    return {"status": "ok"}


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**`part4_jwks_server/client.py`**

```python
"""
Client that demonstrates the full JWKS-based validation flow:
1. Fetch discovery document to find JWKS URI
2. Fetch JWKS
3. Get a token from the token endpoint
4. Call a protected API — token validated using JWKS
"""

import httpx
import json

BASE = "http://localhost:8000"
REALM = "biovault"


def print_section(title: str):
    print(f"\n{'='*60}")
    print(f"  {title}")
    print('='*60)


def main():
    with httpx.Client() as client:

        # ─── Step 1: Discovery ────────────────────────────────────────────
        print_section("1. OpenID Connect Discovery")
        discovery = client.get(
            f"{BASE}/realms/{REALM}/.well-known/openid-configuration"
        ).json()
        print(json.dumps(discovery, indent=2))

        jwks_uri       = discovery["jwks_uri"]
        token_endpoint = discovery["token_endpoint"]

        # ─── Step 2: Fetch JWKS ───────────────────────────────────────────
        print_section("2. JWKS Public Keys")
        jwks = client.get(jwks_uri).json()
        print(json.dumps(jwks, indent=2))
        print(f"\nNumber of keys: {len(jwks['keys'])}")
        print(f"Key IDs: {[k['kid'] for k in jwks['keys']]}")
        print(f"Key type: {jwks['keys'][0]['kty']}")
        print(f"Algorithm: {jwks['keys'][0]['alg']}")
        print(f"Usage: {jwks['keys'][0]['use']}")
        print(f"n (modulus, first 40 chars): {jwks['keys'][0]['n'][:40]}...")

        # ─── Step 3: Get a token ──────────────────────────────────────────
        print_section("3. Requesting Token")
        token_response = client.post(
            token_endpoint,
            params={"username": "researcher1", "role": "researcher"}
        ).json()
        access_token = token_response["access_token"]
        print(f"Token type: {token_response['token_type']}")
        print(f"Expires in: {token_response['expires_in']}s")
        print(f"\nJWT (paste at jwt.io):\n{access_token}\n")

        # Decode header manually to show kid
        import base64
        header_b64 = access_token.split(".")[0]
        padded = header_b64 + "=" * (4 - len(header_b64) % 4)
        header = json.loads(base64.urlsafe_b64decode(padded))
        print(f"Token header: {json.dumps(header, indent=2)}")

        # ─── Step 4: Call protected endpoint ─────────────────────────────
        print_section("4. Calling Protected API")
        response = client.get(
            f"{BASE}/api/genome",
            headers={"Authorization": f"Bearer {access_token}"}
        )
        print(f"Status: {response.status_code}")
        print(json.dumps(response.json(), indent=2))

        # ─── Step 5: Call with wrong role ─────────────────────────────────
        print_section("5. Access Denied: Patient Role (no researcher/clinician)")
        patient_token = client.post(
            token_endpoint,
            params={"username": "patient1", "role": "patient"}
        ).json()["access_token"]

        response = client.get(
            f"{BASE}/api/genome",
            headers={"Authorization": f"Bearer {patient_token}"}
        )
        print(f"Status: {response.status_code}")
        print(f"Response: {response.json()}")

        # ─── Step 6: Call with no token ───────────────────────────────────
        print_section("6. Missing Token → 403")
        response = client.get(f"{BASE}/api/genome")
        print(f"Status: {response.status_code}")

        # ─── Step 7: Call with tampered token ────────────────────────────
        print_section("7. Tampered Token → 401")
        parts = access_token.split(".")
        # Flip one character in the signature
        sig = list(parts[2])
        sig[5] = "X" if sig[5] != "X" else "Y"
        tampered_token = f"{parts[0]}.{parts[1]}.{''.join(sig)}"

        response = client.get(
            f"{BASE}/api/genome",
            headers={"Authorization": f"Bearer {tampered_token}"}
        )
        print(f"Status: {response.status_code}")
        print(f"Response: {response.json()}")


if __name__ == "__main__":
    main()
```

Run both:
```bash
# Terminal 1
cd part4_jwks_server
uvicorn main:app --reload --port 8000

# Terminal 2
cd part4_jwks_server
python client.py
```

---

## Verification — You Know It's Working When...

- `part1_build_jwt.py` prints a three-part token you can paste into `jwt.io` and decode
- `jwt.io` shows your custom claims (email, realm_access, institution) and displays "Invalid Signature" (expected — it doesn't have your private key)
- `part2_validate_jwt.py` prints "Signature VALID" and "All validation checks passed" for the legitimate token
- `part2_validate_jwt.py` prints "BLOCKED" for both the `alg:none` and algorithm confusion tokens
- `part3_jose_safe.py` validates your token and prints the decoded claims
- `part3_jose_safe.py` prints "Correctly rejected" when you pass the forged `alg:none` token
- The JWKS server (Part 4) starts on port 8000 without errors
- The client prints HTTP 200 with genome data for the researcher token
- The client prints HTTP 403 for the patient token
- The client prints HTTP 401 for the tampered token

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: cryptography` | Not installed | `pip install cryptography` |
| `Invalid padding` when decoding | base64url decode missing re-padding | Ensure you add `=` padding back before `base64.urlsafe_b64decode()` |
| `jwt.io` shows "Invalid Signature" | Expected — jwt.io doesn't have your private key | This is correct behavior |
| `JWTError: Signature verification failed` | Token was tampered or signed with wrong key | Verify you're using the correct public key; check key rotation |
| `JWTError: Signature has expired` | Token's `exp` is in the past | Regenerate the token; or check your system clock |
| `JWTError: Invalid audience` | `aud` claim doesn't match what you passed to `jwt.decode` | Match `audience=` to what's in the token's `aud` field |
| Connection refused on port 8000 | FastAPI server not running | `cd part4_jwks_server && uvicorn main:app --port 8000` |
| `pickle` not found | Running part2 before part1 | Run `part1_build_jwt.py` first to generate `lab01_keys.pkl` |

---

## Stretch Goals

1. **Key rotation simulation:** Generate a second RSA key pair. Add both to the JWKS response. Issue tokens with the second key (different `kid`). Verify the client resolves the right key by `kid`.
2. **Token revocation list:** Add a `jti` (JWT ID) to your tokens. In the API, maintain an in-memory set of revoked `jti` values. After validating the signature, check the JTI against the revocation list.
3. **Short-lived tokens:** Set `exp = now + 5`. Watch the API return 401 after 5 seconds. Implement a refresh token flow using a long-lived opaque token that exchanges for a new JWT.
4. **Ed25519 signature:** Replace RS256 with EdDSA + Ed25519 keys. Ed25519 signatures are 64 bytes (vs ~256 for RSA). Change the `alg` in the header and observe the size difference.
5. **HMAC vs RSA tradeoffs:** Create an HS256 token using the same claims. Explain in a comment why HS256 is unsuitable for the BioVault API architecture (hint: every service that validates would need the shared secret).
