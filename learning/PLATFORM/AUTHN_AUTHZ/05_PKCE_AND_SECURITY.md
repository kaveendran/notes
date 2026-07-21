# PKCE and Authorization Security

> **The problem PKCE solves:** On a shared device (phone, desktop), multiple apps share the same URL scheme or redirect handler. Without PKCE, a malicious app registers the same redirect URI and intercepts the authorization code. With PKCE, the code is useless without the secret that only the legitimate app generated.

---

## The Authorization Code Interception Attack

Without PKCE, the Authorization Code flow has a specific vulnerability on mobile and desktop:

```
Legitimate App:
  1. Registers redirect URI: myapp://callback
  2. Starts auth flow → Keycloak sends code to myapp://callback

Malicious App on same device:
  1. Also registers: myapp://callback  (custom URL schemes are not exclusive on most OSes)
  2. OS delivers redirect to malicious app INSTEAD (or in addition)
  3. Malicious app has the code

Malicious app → Keycloak /token:
  code=intercepted-code
  client_id=legitimate-app   (public — no secret)
  redirect_uri=myapp://callback

Keycloak: code + client_id + redirect_uri all match → issues tokens to attacker
```

This attack works because:
- Public clients have no client secret
- Custom URL schemes on Android/iOS/desktop are not exclusive
- The code is the only credential in the exchange

---

## PKCE Mechanism — Step by Step

PKCE (Proof Key for Code Exchange, RFC 7636) ties the authorization request to the token request using a secret that only the legitimate app knows at the start.

### Step 1: Generate code_verifier

```python
import secrets
import hashlib
import base64

# 32 random bytes → 43 base64url chars (minimum length)
# Keycloak allows 43-128 characters
code_verifier = secrets.token_urlsafe(32)
# Example: "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
```

**Entropy requirement:** Must be cryptographically random, not derived from predictable data. `secrets` module is correct. `random` module is NOT acceptable.

### Step 2: Derive code_challenge

```python
# S256 method (the only secure method)
# code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))
digest = hashlib.sha256(code_verifier.encode('ascii')).digest()
code_challenge = base64.urlsafe_b64encode(digest).rstrip(b'=').decode('ascii')
# Example: "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"
```

### Step 3: Include challenge in authorization request

```python
auth_params = {
    "response_type": "code",
    "client_id": "biovault-frontend",
    "redirect_uri": "https://app.biovault.io/callback",
    "scope": "openid profile email roles",
    "state": secrets.token_urlsafe(32),
    "nonce": secrets.token_urlsafe(32),
    "code_challenge": code_challenge,          # ← derived value (safe to send)
    "code_challenge_method": "S256",            # ← always S256, never plain
}
# Store code_verifier, state, nonce in session (never transmit)
```

Keycloak stores: (authorization_code → code_challenge, code_challenge_method)

### Step 4: Keycloak redirects with code

```
https://app.biovault.io/callback?code=abc123&state=xyz
```

Even if an attacker intercepts `code=abc123`, they cannot exchange it without the `code_verifier`.

### Step 5: Exchange code with verifier

```python
token_response = httpx.post(
    "http://keycloak:8080/realms/biovault/protocol/openid-connect/token",
    data={
        "grant_type": "authorization_code",
        "code": "abc123",
        "redirect_uri": "https://app.biovault.io/callback",
        "client_id": "biovault-frontend",
        "code_verifier": code_verifier,    # ← the original secret
        # No client_secret for public clients
    }
)
```

### Step 6: Keycloak verifies

```
Keycloak:
  1. Look up code_challenge for this authorization_code
  2. Compute: SHA256(code_verifier) → compare to stored code_challenge
  3. If match: code_verifier is authentic → issue tokens
  4. If mismatch: reject (attacker doesn't have the verifier)
```

The attacker who intercepted the code has `code=abc123` but not `code_verifier` — they cannot compute a verifier that produces the same challenge Keycloak stored.

---

## Why `plain` Method is Insecure

```python
# WRONG: plain method
code_challenge = code_verifier  # Just the verifier itself, no hashing

# Authorization request includes code_challenge = code_verifier
# If an attacker intercepts the authorization REQUEST (not just the code redirect),
# they have the code_challenge — which IS the code_verifier (same thing)
# They can then exchange the intercepted code with the stolen verifier
```

**Use only S256.** RFC 7636 says implementations MUST support S256 and SHOULD reject plain. Keycloak enforces S256 by default.

---

## The Complete Secure Flow — Full FastAPI Implementation

```python
import secrets
import hashlib
import base64
from urllib.parse import urlencode
import httpx
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import RedirectResponse
from starlette.middleware.sessions import SessionMiddleware

app = FastAPI()
app.add_middleware(SessionMiddleware, secret_key=secrets.token_urlsafe(32))

KEYCLOAK_URL = "http://keycloak:8080/realms/biovault"
CLIENT_ID = "biovault-frontend"
REDIRECT_URI = "http://localhost:8000/callback"

def generate_pkce():
    """Generate PKCE code_verifier and code_challenge pair."""
    verifier = secrets.token_urlsafe(32)
    digest = hashlib.sha256(verifier.encode()).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b'=').decode()
    return verifier, challenge

@app.get("/login")
async def login(request: Request):
    verifier, challenge = generate_pkce()
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)

    # Store all secrets in server-side session — never in URL or client
    request.session["pkce_verifier"] = verifier
    request.session["oauth_state"] = state
    request.session["oauth_nonce"] = nonce

    params = {
        "response_type": "code",
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope": "openid profile email roles",
        "state": state,
        "nonce": nonce,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    }
    auth_url = f"{KEYCLOAK_URL}/protocol/openid-connect/auth?{urlencode(params)}"
    return RedirectResponse(auth_url)

@app.get("/callback")
async def callback(request: Request):
    # Step 1: Verify state (anti-CSRF)
    state = request.query_params.get("state")
    if not state or state != request.session.get("oauth_state"):
        raise HTTPException(400, "Invalid state — possible CSRF")

    # Step 2: Get the code
    code = request.query_params.get("code")
    if not code:
        error = request.query_params.get("error", "unknown")
        raise HTTPException(400, f"Auth failed: {error}")

    # Step 3: Exchange code + verifier for tokens
    verifier = request.session.pop("pkce_verifier", None)
    if not verifier:
        raise HTTPException(400, "No PKCE verifier in session")

    token_response = httpx.post(
        f"{KEYCLOAK_URL}/protocol/openid-connect/token",
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": REDIRECT_URI,
            "client_id": CLIENT_ID,
            "code_verifier": verifier,
        }
    )
    if token_response.status_code != 200:
        raise HTTPException(401, "Token exchange failed")

    tokens = token_response.json()

    # Step 4: Validate ID token (nonce check)
    id_token = tokens.get("id_token")
    id_payload = validate_id_token(id_token, expected_nonce=request.session.pop("oauth_nonce"))

    # Step 5: Store tokens in session
    request.session["user"] = {
        "sub": id_payload["sub"],
        "email": id_payload.get("email"),
        "name": id_payload.get("name"),
    }
    request.session["access_token"] = tokens["access_token"]
    request.session["refresh_token"] = tokens.get("refresh_token")

    return RedirectResponse("/dashboard")

def validate_id_token(id_token: str, expected_nonce: str) -> dict:
    """Validate ID token including nonce check."""
    jwks = get_jwks()
    payload = jwt.decode(
        id_token,
        jwks,
        algorithms=["RS256"],
        audience=CLIENT_ID,    # ID token audience is the client_id
        issuer=KEYCLOAK_URL,
    )
    if payload.get("nonce") != expected_nonce:
        raise ValueError("Nonce mismatch")
    return payload
```

---

## State Parameter — Anti-CSRF

The state parameter is a CSRF token for the OAuth2 flow.

**The attack without state:**
```
Attacker crafts:
  https://keycloak/auth?response_type=code&client_id=biovault-frontend
                       &redirect_uri=https://app.biovault.io/callback

Attacker tricks Alice into clicking this link (phishing, XSS, etc.)
Alice authenticates → Keycloak redirects to Alice's browser:
  https://app.biovault.io/callback?code=attacker-controlled-flow

App exchanges code → issues session for Alice that attacker initiated
(OAuth2 CSRF — attacker can link their account to Alice's, for example)
```

**With state:**
```
App generates state = random_value and stores in Alice's session.
Keycloak echoes state back in callback.
App verifies state matches session — it won't match the attacker's crafted flow.
```

**State content:** Use only random bytes. Do NOT encode user data in state — it's visible in the URL and browser history. If you need to restore a specific page after login, encode the URL in a separate server-side session value keyed by the state.

---

## redirect_uri — Exact Matching

Keycloak must validate redirect_uri exactly. Partial matching is a vulnerability.

**The open redirect attack:**
```
Keycloak configured with: redirect_uri=https://app.biovault.io/callback

Attacker tries:
  redirect_uri=https://app.biovault.io/callback/../attacker
  redirect_uri=https://app.biovault.io/callback%00evil.com
  redirect_uri=https://evil.app.biovault.io/callback  (subdomain)
  redirect_uri=https://app.biovault.io.evil.com/callback

If Keycloak does prefix matching: some of these pass
Token is delivered to attacker's domain
```

**Keycloak default:** exact matching for all registered redirect URIs.
**Never configure:** wildcards like `https://app.biovault.io/*`
**Validate server-side too:** your callback handler should verify redirect_uri matches expected value.

In Keycloak Clients → Valid Redirect URIs:
- ✓ `https://app.biovault.io/callback`
- ✗ `https://app.biovault.io/*`
- ✗ `*`

---

## Pushed Authorization Requests (PAR)

PAR (RFC 9126) solves a different problem: the authorization request parameters are sent in the browser redirect URL, where they can be manipulated.

```
WITHOUT PAR:
  Client → Browser redirect with all params in URL:
  https://keycloak/auth?response_type=code&client_id=...&scope=...&redirect_uri=...
  (URL visible in browser history, logs, intermediaries)

WITH PAR:
  Step 1: Client → Keycloak (direct, server-to-server):
    POST /pushed-authorization-requests
    Body: all the authorization params (authenticated with client_secret/cert)
    Response: { "request_uri": "urn:ietf:params:oauth:request_uri:xyz", "expires_in": 60 }

  Step 2: Client → Browser redirect (minimal):
    https://keycloak/auth?client_id=...&request_uri=urn:ietf:params:oauth:request_uri:xyz

Benefits:
  - Authorization params not in browser history/logs
  - Client is authenticated before any redirect (prevents unsigned requests)
  - Attacker cannot forge authorization requests (requires client auth)
  - Prevents SSRF via redirect_uri (params already validated server-side)
```

---

## DPoP — Demonstration of Proof-of-Possession

DPoP (RFC 9449) binds tokens to a key pair. If a token is stolen, it's useless without the private key.

```
Client generates ephemeral key pair: public_key / private_key

Client → API:
  Authorization: DPoP eyJ...          ← access token (issued with DPoP binding)
  DPoP: eyJ...                        ← DPoP proof JWT, signed with private_key

DPoP proof JWT:
{
  "typ": "dpop+jwt",
  "alg": "ES256",
  "jwk": { ...public_key... }   ← the public key matching private_key
}
.
{
  "jti": "unique-proof-id",
  "htm": "GET",                  ← HTTP method
  "htu": "https://api/genomes",  ← HTTP URI
  "iat": 1735696400
}
.
<signed by private_key>

API:
  1. Validate access token (standard JWT validation)
  2. Check token's cnf.jkt claim = SHA256(public_key from DPoP proof)
     → token was issued for THIS key pair
  3. Validate DPoP proof signature using public_key in proof
  4. Verify htm, htu, iat match current request
  5. Check jti not replayed

Stolen access token without private_key = useless (API rejects — no valid DPoP proof)
```

---

## Common Mistakes Checklist

```
□ Using plain method for PKCE → use S256 always
□ Reusing code_verifier across requests → generate fresh per login
□ Storing state in localStorage → XSS can steal it; use server-side session
□ Not checking state in callback → CSRF vulnerability
□ Not checking nonce in ID token → replay attack possible
□ Wildcard redirect URIs → open redirect vulnerability
□ Not validating redirect_uri in callback handler → delivery of code to wrong handler
□ Logging full authorization URLs → state and code in logs
□ Reusing nonce across sessions → replay detection bypassed
□ Not cleaning up session values after use → verifier, state, nonce should be consumed once
```

---

## OAuth2.1 Summary

OAuth2.1 (upcoming consolidation RFC) mandates:
- PKCE for all clients (public AND confidential)
- Exact redirect URI matching
- No implicit flow
- No ROPC
- Refresh token rotation

Keycloak already supports all of these — enable them explicitly in your realm/client config.

---

## Check Your Understanding

1. Walk through exactly what an attacker who intercepts an authorization code can do WITHOUT PKCE vs WITH PKCE. Where does the attack fail with PKCE?
2. Your SPA stores `code_verifier` in sessionStorage before redirecting to Keycloak. Why is this wrong? Where should it be stored, and how?
3. A developer sets Valid Redirect URIs to `https://app.biovault.io/*` in Keycloak for convenience. Describe a specific attack this enables.
4. The state parameter is missing from an authorization request. What attack is now possible? Write the attack flow.
5. Explain DPoP in one paragraph suitable for a code review comment. Why would you choose DPoP over standard Bearer tokens for BioVault?
