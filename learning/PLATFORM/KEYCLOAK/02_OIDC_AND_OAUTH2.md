# Keycloak — OIDC and OAuth2

> **Goal:** Understand every protocol flow Keycloak supports, what each is for, and how tokens move. This is the protocol layer your apps speak.

---

## OAuth2 vs OIDC — The Precise Distinction

**OAuth2** is an authorization framework. It answers: "Can app X access resource Y on behalf of user Z?"
It issues **access tokens** but says nothing about who the user is.

**OpenID Connect (OIDC)** is an authentication layer on top of OAuth2. It answers: "Who is this user?" It adds an **ID token** (JWT) containing user identity.

Keycloak implements both. In practice, you always use OIDC (which includes OAuth2). You use OAuth2 alone only for machine-to-machine where there's no "user" involved.

---

## The 4 Flows

### Flow 1: Authorization Code (+ PKCE) — The Standard Flow

**Use for:** Server-side web apps (confidential clients) and SPAs/mobile (public clients with PKCE).

**Never use without PKCE for public clients.**

```
1. User clicks "Login" on your app

2. App redirects browser to Keycloak:
   GET /realms/myrealm/protocol/openid-connect/auth
     ?response_type=code
     &client_id=my-app
     &redirect_uri=https://app.example.com/callback
     &scope=openid email profile
     &state=random-csrf-token-abc123
     &code_challenge=BASE64URL(SHA256(code_verifier))   ← PKCE
     &code_challenge_method=S256

3. Keycloak shows login page, user authenticates

4. Keycloak redirects back to app:
   GET https://app.example.com/callback
     ?code=AUTHORIZATION_CODE_xyz
     &state=random-csrf-token-abc123

5. App validates state (CSRF check), then exchanges code for tokens:
   POST /realms/myrealm/protocol/openid-connect/token
   Content-Type: application/x-www-form-urlencoded

   grant_type=authorization_code
   &code=AUTHORIZATION_CODE_xyz
   &client_id=my-app
   &client_secret=my-secret              ← only for confidential clients
   &redirect_uri=https://app.example.com/callback
   &code_verifier=original-random-string  ← PKCE

6. Keycloak returns:
   {
     "access_token": "eyJhbGci...",
     "id_token": "eyJhbGci...",
     "refresh_token": "...",
     "token_type": "Bearer",
     "expires_in": 300
   }
```

**Why the authorization code instead of tokens directly?**
The code travels through the browser redirect (visible in browser history, logs). The tokens are exchanged server-to-server (step 5), never exposed to the browser. This is the security property.

**PKCE (Proof Key for Code Exchange):**
- App generates a random `code_verifier` (43-128 chars)
- Sends `SHA256(code_verifier)` as `code_challenge` in step 2
- Sends the original `code_verifier` in step 5
- Keycloak verifies they match — proves same entity made both requests
- Prevents authorization code interception attacks

---

### Flow 2: Client Credentials — Machine to Machine

**Use for:** Backend service calls to other services. No user involved.

```
POST /realms/myrealm/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=payment-service
&client_secret=payment-service-secret

Response:
{
  "access_token": "eyJhbGci...",
  "token_type": "Bearer",
  "expires_in": 300
}
```

The token represents the service itself, not a user. In Keycloak, this uses the client's **Service Account** — every confidential client has one automatically.

**Common use:** Order service → calls Payment service → needs a token to prove it's authorized. The token contains the `client_id` as the subject.

---

### Flow 3: Device Authorization — IoT / CLI Tools

**Use for:** Devices with no browser (smart TVs, CLIs, IoT devices).

```
1. Device requests a code:
   POST /realms/myrealm/protocol/openid-connect/auth/device
   grant_type=urn:ietf:params:oauth:grant-type:device_code
   &client_id=my-cli-tool

   Response:
   {
     "device_code": "DEVICE_CODE_abc",
     "user_code": "WDJB-MJHT",
     "verification_uri": "http://keycloak:8080/realms/myrealm/device",
     "expires_in": 600,
     "interval": 5
   }

2. Device shows user:
   "Go to http://keycloak:8080/realms/myrealm/device and enter code WDJB-MJHT"

3. User goes to URL on phone/laptop, logs in, enters code

4. Device polls (every 5s) until user authorizes:
   POST /realms/myrealm/protocol/openid-connect/token
   grant_type=urn:ietf:params:oauth:grant-type:device_code
   &device_code=DEVICE_CODE_abc
   &client_id=my-cli-tool

5. After user authorizes → device gets tokens
```

---

### Flow 4: Direct Grant (Resource Owner Password) — Avoid

**Use for:** Legacy systems only. Strongly discouraged.

```
POST /realms/myrealm/protocol/openid-connect/token
grant_type=password
&client_id=my-app
&username=alice
&password=hunter2
&scope=openid
```

**Why avoid it:** The app sees the user's password. Defeats the purpose of delegated auth. No MFA support. No SSO. Only use when you have no choice (legacy system, testing).

---

## All OIDC Endpoints (Know These by Heart)

```
# Discovery — returns ALL other endpoint URLs
GET /realms/{realm}/.well-known/openid-configuration

# Authorization — user login redirect
GET /realms/{realm}/protocol/openid-connect/auth

# Token exchange — get/refresh tokens
POST /realms/{realm}/protocol/openid-connect/token

# User info — get claims with access token
GET /realms/{realm}/protocol/openid-connect/userinfo
Authorization: Bearer {access_token}

# Token introspection — validate any token
POST /realms/{realm}/protocol/openid-connect/token/introspect
client_id=my-app&client_secret=secret&token={token_to_check}

# JWKS — public keys for JWT validation
GET /realms/{realm}/protocol/openid-connect/certs

# Logout — end session
GET /realms/{realm}/protocol/openid-connect/logout
  ?id_token_hint={id_token}
  &post_logout_redirect_uri=https://app.example.com

# Logout (back-channel — server side)
POST /realms/{realm}/protocol/openid-connect/logout
client_id=my-app&client_secret=secret&refresh_token={refresh_token}
```

Always start from the discovery URL — it gives you all the rest. Don't hardcode endpoint URLs.

---

## Token Lifecycle

```
expires_in=300 (5 min)         ← access token lifetime
refresh_expires_in=1800 (30 min) ← refresh token lifetime

Timeline:
t=0    → Login, get access_token (exp: t+300) + refresh_token (exp: t+1800)
t=300  → Access token expires
t=301  → App uses refresh token to get new access token:
          POST /token
          grant_type=refresh_token
          &refresh_token={refresh_token}
          &client_id=my-app
          &client_secret=secret
          → new access_token (exp: t+600) + new refresh_token
t=1800 → Refresh token expires → user must log in again
```

**Access token lifetime:** Keep short (5–15 minutes). If compromised, exposure is limited.
**Refresh token lifetime:** Match your "remember me" expectation (30 min session, or days for mobile).

---

## Token Validation (How Your API Validates)

Your API **never calls Keycloak** to validate a token (except for introspection, which is slower). It validates locally using the public key.

```python
# Python example with python-jose
from jose import jwt, JWTError
import requests

# Step 1: Fetch public keys from JWKS endpoint (cache this)
jwks = requests.get(
    "http://keycloak:8080/realms/myrealm/protocol/openid-connect/certs"
).json()

# Step 2: Validate token
def validate_token(token: str):
    try:
        payload = jwt.decode(
            token,
            jwks,
            algorithms=["RS256"],
            audience="my-api",          # must match 'aud' claim
            issuer="http://keycloak:8080/realms/myrealm"
        )
        return payload
    except JWTError as e:
        raise HTTPException(401, f"Invalid token: {e}")

# Step 3: Use claims
payload = validate_token(token)
user_id = payload["sub"]
roles = payload["realm_access"]["roles"]
```

**What the library checks automatically:**
- Signature valid (using public key)
- `exp` not in the past
- `iss` matches your Keycloak realm URL
- `aud` matches your API's expected audience

**JWKS caching:** Fetch public keys once at startup, refresh when you encounter a key ID (`kid`) you don't recognize. Don't fetch on every request.

---

## Token Introspection (When JWT Validation Isn't Enough)

Use introspection when you need **immediate revocation** visibility or when you have opaque tokens (refresh tokens).

```bash
POST /realms/myrealm/protocol/openid-connect/token/introspect
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)

token=eyJhbGci...

Response:
{
  "active": true,
  "sub": "user-uuid",
  "username": "alice",
  "email": "alice@example.com",
  "realm_access": { "roles": ["user"] },
  "exp": 1735700000,
  "client_id": "my-app"
}

# If token is invalid/expired/revoked:
{ "active": false }
```

**Tradeoff:** Every request calls Keycloak → adds latency. JWT local validation adds zero latency.
Hybrid: short-lived JWTs (5 min) + introspection only when you need immediate revocation.

---

## Scopes — What Claims Go Into the Token

When requesting authorization, you request **scopes**. Scopes control:
1. What permissions are being requested (OAuth2 purpose)
2. What claims appear in the token (OIDC purpose)

**Standard OIDC scopes:**
| Scope | Claims added to token |
|---|---|
| `openid` | `sub` (required to get an ID token) |
| `profile` | `name`, `given_name`, `family_name`, `preferred_username` |
| `email` | `email`, `email_verified` |
| `address` | `address` claim |
| `phone` | `phone_number`, `phone_number_verified` |
| `offline_access` | Issues a refresh token that survives session expiry |
| `roles` | Includes realm and client roles in the token |

**Request only what you need:**
```
scope=openid email roles
```

Don't request `offline_access` unless you actually need persistent refresh tokens (mobile apps).

---

## Refresh Token Rotation

Keycloak can be configured to issue a **new refresh token** on every use (rotation). The old refresh token is invalidated.

If an attacker steals a refresh token and uses it before you do → Keycloak sees the old token used again (after rotation) → detects theft → invalidates the entire family.

Enable in Realm Settings → Tokens → Revoke Refresh Token = ON.

---

## Check Your Understanding

1. What is the authorization code used for? Why doesn't Keycloak return the token directly in the redirect?
2. Why is PKCE necessary for public clients (SPAs, mobile apps)?
3. Your service needs to call another service. No user is involved. Which flow?
4. An access token expires every 5 minutes. How does the client get a new one without making the user log in again?
5. Your API receives a JWT. What three things must you validate?
6. When would you use token introspection instead of local JWT validation?
