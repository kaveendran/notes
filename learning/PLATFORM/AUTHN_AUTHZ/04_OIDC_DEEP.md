# OpenID Connect — Deep

> **The key insight:** OAuth2 tells you a user granted permission, but not *who* that user is. OIDC answers "who?" by adding an Identity Layer: the ID token, UserInfo endpoint, and discovery document. OIDC is OAuth2 + identity — not a replacement.

---

## What OAuth2 Lacks

After a successful OAuth2 Authorization Code flow, you have an access token. The access token proves the user granted consent. But it doesn't tell you: who is the user? What's their name? What's their email?

OAuth2 was designed for delegation, not authentication. If you use OAuth2 "for login" without OIDC, you end up calling a userinfo-like endpoint specific to each provider (Google's `/userinfo`, GitHub's `/user`) — no standard, no interoperability, no guaranteed claims.

OIDC standardizes this: same discovery, same token format, same claims, same session management — across all compliant providers.

---

## The 3 Things OIDC Adds to OAuth2

### 1. ID Token (JWT)

An additional JWT issued alongside the access token, carrying identity claims:

```json
{
  "sub":        "user-uuid-123",
  "iss":        "http://keycloak:8080/realms/biovault",
  "aud":        "biovault-frontend",
  "exp":        1735700000,
  "iat":        1735696400,
  "auth_time":  1735696395,
  "nonce":      "n-0S6_WzA2Mj",
  "at_hash":    "77QmUPtjPfzWtF2AnpK9RQ",
  "name":       "Alice Smith",
  "given_name": "Alice",
  "family_name":"Smith",
  "email":      "alice@mit.edu",
  "email_verified": true,
  "locale":     "en-US"
}
```

**Critical rule: ID tokens are for the CLIENT — never send them to your API.**

The `aud` (audience) of the ID token is the client_id of the frontend app. Your API's resource server should only receive and validate access tokens. If someone sends an ID token to your API, reject it (the aud won't match your API's expected audience).

### 2. UserInfo Endpoint

```
GET /realms/biovault/protocol/openid-connect/userinfo
Authorization: Bearer <access_token>

Response:
{
  "sub":   "user-uuid-123",
  "name":  "Alice Smith",
  "email": "alice@mit.edu",
  "email_verified": true,
  "institution": "mit",
  "irb_approved": "true"
}
```

**When to use UserInfo vs ID token claims:**
- ID token claims are issued at login time — they may be stale if the user updated their profile
- UserInfo is always fresh — queried from Keycloak on each call
- Use ID token for the initial login display
- Use UserInfo for profile pages or when freshness matters
- Don't call UserInfo on every API request — it's a round trip to Keycloak

### 3. Discovery Document

```
GET /.well-known/openid-configuration
(at: /realms/biovault/.well-known/openid-configuration)
```

```json
{
  "issuer": "http://keycloak:8080/realms/biovault",
  "authorization_endpoint": ".../auth",
  "token_endpoint": ".../token",
  "userinfo_endpoint": ".../userinfo",
  "jwks_uri": ".../certs",
  "end_session_endpoint": ".../logout",
  "device_authorization_endpoint": ".../auth/device",
  "registration_endpoint": ".../clients-registrations/openid-connect",
  "response_types_supported": ["code", "none", "id_token", "token"],
  "subject_types_supported": ["public", "pairwise"],
  "id_token_signing_alg_values_supported": ["PS384", "ES384", "RS384", "HS256", "ES256", "RS256"],
  "scopes_supported": ["openid", "profile", "email", "phone", "address", "offline_access"],
  "claims_supported": ["sub", "name", "email", "email_verified", ...],
  "code_challenge_methods_supported": ["S256"]
}
```

**Auto-configuration:** client libraries read this document once at startup to discover all endpoints. This is why you only need to configure the issuer URL — everything else is derived from the discovery document.

---

## ID Token vs Access Token — Side by Side

| | ID Token | Access Token |
|---|---|---|
| **Purpose** | Who the user is — for the client app | What the user is authorized to do — for the API |
| **Audience** | client_id (e.g., "biovault-frontend") | API identifier (e.g., "biovault-api") |
| **Who reads it** | Your frontend/client application | Your resource server (API) |
| **Claims** | User identity: name, email, auth_time | Authorization: roles, scopes, custom attrs |
| **Send to API?** | **Never** | Yes — in Authorization header |
| **Validate nonce?** | Yes — critical for replay prevention | No |
| **at_hash** | Yes — binds to access token | No |

---

## Standard OIDC Scopes and Their Claims

When you request a scope, Keycloak includes the associated claims in the ID token AND UserInfo:

```
scope: openid
  Required — triggers OIDC flow. Adds: sub

scope: profile
  Adds: name, family_name, given_name, middle_name, nickname,
        preferred_username, profile, picture, website, gender,
        birthdate, zoneinfo, locale, updated_at

scope: email
  Adds: email, email_verified

scope: phone
  Adds: phone_number, phone_number_verified

scope: address
  Adds: address (structured: formatted, street_address, locality, region, postal_code, country)

scope: offline_access
  Triggers: offline refresh token (survives server restart)

scope: roles (Keycloak-specific, not standard OIDC)
  Adds: realm_access.roles, resource_access.<client>.roles to access token
```

**Minimal scope for BioVault:** `openid email profile roles`

---

## Custom Claims via Protocol Mappers

Keycloak protocol mappers add custom claims to tokens. This is how `institution` and `irb_approved` appear in BioVault tokens.

Types of mappers:
- **User Attribute Mapper**: maps a user attribute (e.g., `institution`) to a token claim
- **User Property Mapper**: maps built-in user properties (username, email) to a custom claim name
- **Role Name Mapper**: maps roles to a claim
- **Hardcoded Claim Mapper**: adds a static value to every token
- **Script Mapper**: JavaScript — compute a claim from any user data (deprecated in newer Keycloak)

Configuration example in Keycloak:
```
Client Scopes → Create Scope "biovault-claims"
  → Mappers → Add Mapper → By Configuration → User Attribute
    Name: institution-mapper
    User Attribute: institution
    Token Claim Name: institution
    Claim JSON Type: String
    Add to ID token: ON
    Add to access token: ON
    Add to userinfo: ON
```

---

## Claims in Detail

### `auth_time`

When the user **authenticated** (entered their password/WebAuthn), not when the token was issued. If a user has an active session and requests a new token without re-authenticating, `auth_time` reflects the original auth, while `iat` reflects now.

This enables step-up authentication:
```python
# Sensitive operation requires fresh auth (within 5 minutes)
def require_recent_auth(max_age_seconds: int = 300):
    def checker(user: TokenData = Depends(get_current_user)):
        auth_time = user.auth_time  # from token
        if time.time() - auth_time > max_age_seconds:
            raise HTTPException(401, "Re-authentication required for this action",
                              headers={"X-Auth-Age": str(int(time.time() - auth_time))})
        return user
    return checker
```

The client can also request fresh authentication: include `max_age=300` in the authorization request — Keycloak will require re-authentication if the session is older than 300 seconds.

### `nonce`

The nonce is a random value the client generates and includes in the authorization request. Keycloak echoes it back in the ID token. The client verifies that the nonce in the ID token matches what it sent.

**What it prevents:** ID token replay attacks. Without nonce:
1. Attacker intercepts Alice's ID token (e.g., from a compromised channel)
2. Attacker replays it to authenticate as Alice at another time
With nonce: the replayed token has the original nonce — the client's stored nonce won't match.

```python
# In authorization request:
nonce = secrets.token_urlsafe(32)
session["oauth_nonce"] = nonce
# Add &nonce={nonce} to auth URL

# In callback, after getting ID token:
id_token_payload = jwt.decode(id_token, ...)
if id_token_payload.get("nonce") != session.get("oauth_nonce"):
    raise ValueError("Nonce mismatch — possible replay attack")
```

### `at_hash` and `c_hash`

These hash bindings prevent token substitution attacks in hybrid flows.

- `at_hash` (Access Token Hash): first 128 bits of SHA256(access_token), base64url encoded. The ID token carries a hash of the access token that was issued alongside it.
- `c_hash` (Code Hash): first 128 bits of SHA256(authorization_code), base64url encoded.

**What they prevent:** In a hybrid flow where the authorization endpoint directly returns both a code and an ID token, an attacker couldn't substitute a different access token — the `at_hash` in the ID token would no longer match.

---

## SSO — How It Works

SSO works through the Keycloak session cookie, not the application tokens.

```
1. Alice visits App A
   App A → redirect to Keycloak auth
   Alice → not logged in → Keycloak shows login page
   Alice → enters credentials
   Keycloak → creates session, sets cookie: KC_SESSION=xyz (keycloak.example.com domain)
   Keycloak → redirects back to App A with auth code
   App A → exchanges code for tokens → Alice is logged in to App A

2. Alice visits App B (same Keycloak realm)
   App B → redirect to Keycloak auth
   Browser → sends KC_SESSION cookie to Keycloak (same domain)
   Keycloak → sees active session → does NOT show login page
   Keycloak → redirects back to App B with auth code (no user interaction)
   App B → exchanges code for tokens → Alice is logged in to App B without re-entering credentials
```

**SSO scope:** SSO works within a single Keycloak realm. Apps in different realms are isolated — separate sessions. This is why multi-tenant architectures using realm-per-tenant have no cross-tenant SSO (by design).

---

## Single Logout (SLO)

When Alice logs out of App A, you want her logged out of all apps that share the SSO session.

### Front-Channel Logout (iFrame/Redirect-based)

```
Alice → App A: clicks logout
App A → Keycloak: redirect to /logout?redirect_uri=https://app-a.com/logged-out

Keycloak → App A: iframe (invisible)
            + App B: iframe
            + App C: iframe
(each app's logout URL is called via iframe)

All apps: clear their local session/tokens

Keycloak: destroys the SSO session
```

**Problem:** iFrames can be blocked by CSP, X-Frame-Options, or browser security settings. Logout may silently fail for some apps.

### Back-Channel Logout (Direct HTTP — More Reliable)

```
Alice → App A: clicks logout
App A → Keycloak: POST /logout {token}

Keycloak → App B: POST /backchannel-logout {logout_token}
Keycloak → App C: POST /backchannel-logout {logout_token}

Apps receive logout_token (a JWT with sid claim), invalidate the session server-side

Keycloak: destroys SSO session
```

**Logout token format:**
```json
{
  "iss": "http://keycloak/realms/biovault",
  "sub": "user-uuid-123",
  "aud": "biovault-api",
  "iat": 1735696400,
  "jti": "unique-logout-token-id",
  "events": { "http://schemas.openid.net/event/backchannel-logout": {} },
  "sid": "session-id-xyz"
}
```

**FastAPI back-channel logout handler:**
```python
@app.post("/backchannel-logout")
async def backchannel_logout(logout_token: str = Form(...)):
    try:
        payload = validate_logout_token(logout_token)  # validate signature, iss, aud
        sid = payload.get("sid")
        sub = payload.get("sub")
        # Invalidate server-side session for this user/session ID
        await session_store.invalidate(sid=sid, sub=sub)
        return Response(status_code=204)
    except ValueError:
        raise HTTPException(400, "Invalid logout token")
```

---

## OIDC in Keycloak — Practical Points

**Discovery URL:** `http://keycloak:8080/realms/biovault/.well-known/openid-configuration`
→ Use this URL to configure any OIDC client library. The library fetches all endpoints from this document.

**Using authlib with FastAPI:**
```python
from authlib.integrations.starlette_client import OAuth
from starlette.config import Config

config = Config('.env')
oauth = OAuth(config)

oauth.register(
    name='keycloak',
    server_metadata_url='http://keycloak:8080/realms/biovault/.well-known/openid-configuration',
    client_id='biovault-frontend',
    client_secret='your-secret',
    client_kwargs={
        'scope': 'openid profile email roles',
        'code_challenge_method': 'S256',  # PKCE
    }
)

@app.get('/login')
async def login(request: Request):
    redirect_uri = request.url_for('auth_callback')
    return await oauth.keycloak.authorize_redirect(request, redirect_uri)

@app.get('/callback')
async def auth_callback(request: Request):
    token = await oauth.keycloak.authorize_access_token(request)
    id_token = token.get('id_token')
    userinfo = token.get('userinfo')  # authlib validates nonce automatically
    # Store tokens in session
    request.session['user'] = dict(userinfo)
    request.session['access_token'] = token['access_token']
    return RedirectResponse('/')
```

---

## Pairwise vs Public Subject Identifiers

The `sub` claim can be issued in two modes:

**Public:** Same `sub` value for a user across all clients. If App A and App B both know Alice's `sub`, they can correlate Alice's activity across apps.

**Pairwise:** Different `sub` for each client. App A sees Alice as `sub-hash-app-a`, App B sees `sub-hash-app-b`. Prevents correlation across clients — better for privacy.

BioVault uses **public** subjects — we want the API (biovault-api) and the frontend (biovault-frontend) to both identify Alice by the same `sub` so genome ownership can be correlated across tokens.

Use pairwise when: you're building a general-purpose IdP where client apps should not be able to correlate users across applications (privacy-sensitive federation).

---

## Check Your Understanding

1. After a successful OIDC login, you have both an ID token and an access token. Your API receives a request with an ID token in the Authorization header. What do you do and why?
2. Alice logs into App A and App B (both in the same Keycloak realm, same browser). She then clicks logout in App A. App B doesn't implement back-channel logout. What happens to her App B session? How would back-channel logout fix this?
3. Explain why the nonce claim in the ID token matters. What specific attack does it prevent?
4. You add `department` and `projects_list` as protocol mappers to the access token. The `projects_list` contains 200 project IDs. What problem does this create? What's a better approach?
5. A user authenticates at 9:00 AM (auth_time=9:00). They keep using the app via refresh tokens until 11:00 AM. At 11:00 AM, they try to delete their genome sequence (a destructive action). What should your API do, and why does `auth_time` matter here?
