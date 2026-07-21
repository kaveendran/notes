# OAuth2 Flows — All Five, Deep

> **Critical framing:** OAuth2 is an **authorization** framework, not an authentication protocol. Its original purpose was delegated access: "let my calendar app read my contacts without giving it my password." Authentication (OIDC) was layered on top later. Understanding this lineage prevents confusion about why OAuth2 behaves the way it does.

---

## The 4 Roles

Every OAuth2 interaction involves exactly these 4 roles:

```
┌─────────────────┐         ┌──────────────────────────────────┐
│  Resource Owner │         │  Authorization Server (AS)       │
│  (Alice — user) │         │  (Keycloak — issues tokens)       │
└────────┬────────┘         └──────────────────┬───────────────┘
         │  grants consent                      │  issues access token
         │                                      │
         ▼                                      ▼
┌─────────────────┐         ┌──────────────────────────────────┐
│  Client         │         │  Resource Server (RS)            │
│  (your app)     │ ──────► │  (your API — holds the resources)│
└─────────────────┘  uses   └──────────────────────────────────┘
                     token
```

| Role | In BioVault | Responsibility |
|---|---|---|
| Resource Owner | Alice (patient) | The person who owns the data. Grants consent. |
| Client | BioVault frontend app | Requests tokens, redirects user to Keycloak, uses tokens to call API |
| Authorization Server | Keycloak | Authenticates the user, gets consent, issues tokens |
| Resource Server | BioVault FastAPI | Validates tokens, enforces per-resource authorization |

---

## Flow 1: Authorization Code (The Standard)

**Use when:** A human user needs to log in. The client has a backend server (confidential client) or uses PKCE (public client).

### Full Sequence

```
1. User clicks "Login" in browser

2. Client → Browser: redirect to Keycloak
   GET https://keycloak/realms/biovault/protocol/openid-connect/auth
     ?response_type=code
     &client_id=biovault-frontend
     &redirect_uri=https://app.biovault.io/callback
     &scope=openid profile email
     &state=random-csrf-value-stored-in-session

3. Keycloak → Browser: show login page
   (authenticates user: password, WebAuthn, federated IdP, MFA)

4. Keycloak → Browser: redirect to callback with code
   GET https://app.biovault.io/callback
     ?code=SplxlOBeZQQYbYS6WxSbIA  (short-lived, single-use, ~10 min)
     &state=random-csrf-value-stored-in-session

5. Browser → Client backend: deliver code + state

6. Client backend: verify state matches session value (CSRF check)

7. Client backend → Keycloak: exchange code for tokens
   POST https://keycloak/realms/biovault/protocol/openid-connect/token
   Body:
     grant_type=authorization_code
     code=SplxlOBeZQQYbYS6WxSbIA
     client_id=biovault-frontend
     client_secret=<secret>   (confidential clients only)
     redirect_uri=https://app.biovault.io/callback   (must match step 2)

8. Keycloak → Client:
   {
     "access_token":  "eyJ...",      (JWT, for your API)
     "id_token":      "eyJ...",      (JWT, user identity for your frontend)
     "refresh_token": "abc...",      (opaque, for token refresh)
     "token_type":    "Bearer",
     "expires_in":    300
   }

9. Client → BioVault API:
   GET /genomes
   Authorization: Bearer eyJ...

10. API validates access_token → reads claims → makes authz decision → returns data
```

**The authorization code in step 4 is single-use and short-lived.** Even if intercepted, it's useless once the legitimate client exchanges it. The client secret (step 7) adds a second factor: even with the code, you need the secret to get tokens.

**State parameter explained:**
```python
import secrets

# Before redirecting to Keycloak:
state = secrets.token_urlsafe(32)
session["oauth_state"] = state

# Redirect to Keycloak with &state={state}

# In callback:
if request.query_params["state"] != session.get("oauth_state"):
    raise HTTPException(400, "State mismatch — possible CSRF attack")
```

---

## Flow 2: Client Credentials (Machine-to-Machine)

**Use when:** A service (not a human) needs to call another service. No user involved.

```
Pipeline Service → Keycloak: POST /token
  Body:
    grant_type=client_credentials
    client_id=genomics-pipeline
    client_secret=<pipeline-secret>

Keycloak → Pipeline Service:
  {
    "access_token": "eyJ...",  (JWT with service account's roles)
    "expires_in": 300,
    "token_type": "Bearer"
    // No refresh_token — just fetch a new access_token when expired
  }

Pipeline Service → BioVault API:
  POST /genomes/{id}/analysis
  Authorization: Bearer eyJ...
```

**The token's `sub`** is the service account user ID, not a human user.  
**The `azp` claim** (authorized party) identifies which client was used — your API can log `azp=genomics-pipeline` for every automated action.

```python
class KeycloakServiceClient:
    """Client Credentials token manager with caching."""

    def __init__(self, keycloak_url, realm, client_id, client_secret):
        self.token_url = f"{keycloak_url}/realms/{realm}/protocol/openid-connect/token"
        self.client_id = client_id
        self.client_secret = client_secret
        self._token = None
        self._expires_at = 0

    def get_token(self) -> str:
        now = time.time()
        if self._token and now < self._expires_at - 60:  # 60s buffer
            return self._token

        response = httpx.post(self.token_url, data={
            "grant_type": "client_credentials",
            "client_id": self.client_id,
            "client_secret": self.client_secret,
        })
        response.raise_for_status()
        data = response.json()
        self._token = data["access_token"]
        self._expires_at = now + data["expires_in"]
        return self._token

    def get_headers(self) -> dict:
        return {"Authorization": f"Bearer {self.get_token()}"}
```

**Secret rotation without downtime:**
1. In Keycloak: Clients → pipeline-service → Credentials → Regenerate Secret
2. Update environment variable in new deployment
3. Old containers still use old secret (still valid in Keycloak for ~1 token lifetime)
4. Deploy new containers with new secret
5. Old containers die → rotation complete

**Better: use client JWT assertion** instead of a static secret. The client signs a JWT with its private key; Keycloak verifies with the registered public key. Rotating the private key requires only a key file change, not coordination.

---

## Flow 3: Device Authorization (IoT / CLI)

**Use when:** The device cannot open a browser (IoT sensor, smart TV, CLI tool, embedded system).

```
1. Device → Keycloak: POST /device_authorization
   Body:
     client_id=biovault-sensor-device
     scope=openid sensor.write

   Keycloak → Device:
   {
     "device_code": "GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS",
     "user_code": "WDJB-MJHT",
     "verification_uri": "https://keycloak/device",
     "verification_uri_complete": "https://keycloak/device?user_code=WDJB-MJHT",
     "expires_in": 1800,
     "interval": 5
   }

2. Device: display to human:
   "Visit https://keycloak/device and enter code: WDJB-MJHT"
   (or show QR code linking to verification_uri_complete)

3. Human → Browser: goes to verification_uri, enters user_code, authenticates

4. Device → Keycloak: polling every 5 seconds
   POST /token
   Body:
     grant_type=urn:ietf:params:oauth:grant-type:device_code
     device_code=GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS
     client_id=biovault-sensor-device

   Before user approves: { "error": "authorization_pending" }
   After user approves:  { "access_token": "...", "refresh_token": "..." }

5. Device: now has tokens — operates normally, refreshes as needed
```

**Rate limiting:** Keycloak enforces the `interval` — polling faster than specified returns `slow_down` error.

**Use in BioVault:** genome sequencing machines in hospitals authenticate this way. A lab technician enters the device code on a workstation to authorize the sequencer; the sequencer can then upload data with its own access token.

---

## Flow 4: Implicit (Deprecated — Know to Avoid)

**Was used for:** Single-page apps that couldn't do token exchange server-side.

```
GET /auth?response_type=token&...
Keycloak → redirect:
  https://app.example.com/callback#access_token=eyJ...&token_type=Bearer
```

**Why it's dangerous:**
- Token delivered in URL fragment → appears in browser history, server logs, Referer headers
- No authorization code → no protection against interception
- No refresh token → every re-auth exposes a new token in the URL
- PKCE solves the same problem (SPAs can do code exchange) without these risks

**RFC 9700 (OAuth2 Best Practices)** explicitly deprecates implicit flow. **OAuth 2.1** removes it.

**If you see implicit flow in legacy code:**
```python
# WRONG legacy:
response_type=token  # implicit

# Replace with PKCE:
response_type=code   # + code_challenge + code_challenge_method=S256
```

---

## Flow 5: Resource Owner Password Credentials (Anti-Pattern)

**What it does:** Client collects username + password directly, sends to AS.

```
POST /token
Body:
  grant_type=password
  username=alice
  password=secret123
  client_id=biovault-frontend
  scope=openid
```

**Why it's dangerous:**
- Your app handles raw passwords — it must be trusted as much as the auth server
- Defeats the purpose of OAuth2 (delegated access without exposing credentials)
- No federation possible (can't use "Login with GitHub" through ROPC)
- No MFA possible
- Phishing: attacker builds a fake app that uses ROPC to steal credentials

**The only valid use case:** migrating users from a legacy system where you have plaintext passwords (or can validate them). After migration: disable ROPC immediately.

In Keycloak: Clients → your-client → Settings → Direct Access Grants: **OFF** (except during migration).

---

## Refresh Token Flow

Not a "flow" in the OAuth2 spec — it's a grant type used within any flow that issues refresh tokens.

```
Access token expires (5 min):

Client → Keycloak: POST /token
  Body:
    grant_type=refresh_token
    refresh_token=abc123
    client_id=biovault-frontend
    client_secret=<secret>  (confidential clients)

Keycloak:
  → validates refresh token (not expired, not revoked, belongs to this client)
  → invalidates abc123 (with rotation enabled)
  → issues new access_token + new refresh_token

Client: stores new refresh_token, uses new access_token
```

**Offline access:** for mobile apps that need access when the user isn't present (e.g., background sync). Keycloak issues an offline refresh token that doesn't expire on server restart. Requires `offline_access` scope. Keycloak stores offline tokens in its database — they're revocable.

---

## Scope

Scopes are permission categories. They're coarser than roles — they describe what category of access the client is requesting.

```python
# Standard OAuth2 scopes:
openid       # required for OIDC — triggers ID token issuance
profile      # name, given_name, family_name, locale, etc.
email        # email, email_verified
phone        # phone_number, phone_number_verified
address      # address claim

# Custom scopes in Keycloak:
genome:read          # can read genome sequences
genome:write         # can write genome sequences
study:enroll         # can enroll in research studies
pipeline:trigger     # can trigger analysis pipelines
```

**Scope vs Role:**
- Scope: what the CLIENT is asking for (declared in authorization request)
- Role: what the USER has (stored on the user in Keycloak)
- A user with the `researcher` role requesting scope `genome:read` gets a token scoped to genome reading — but only if they have the researcher role and the policy permits it.
- The AS enforces that the requested scope is within what the user's roles allow.

**Consent screen:** shown when a client requests scopes on behalf of a user. Keycloak shows: "BioVault Frontend wants to: read your genome data (genome:read), access your profile (profile)." User can approve or deny per scope.

---

## Comparing All Flows

| Flow | Has User? | Client Type | Token Delivery | Use Case |
|---|---|---|---|---|
| Auth Code | Yes | Any | Via redirect callback | Standard user login |
| Auth Code + PKCE | Yes | Public (SPA/mobile) | Via redirect callback | SPA/mobile user login |
| Client Credentials | No | Confidential | Direct response | M2M, service accounts |
| Device Authorization | Yes (on other device) | Any | After polling | IoT, CLI, TV |
| Implicit | Yes | Public | In URL fragment | **Deprecated** |
| ROPC | Yes | Any | Direct response | **Anti-pattern** |

---

## Check Your Understanding

1. Your colleague builds a mobile app and uses Authorization Code flow without PKCE. Another app on the same phone intercepts the redirect URI. What happens? What does PKCE prevent?
2. A genomics pipeline service needs to call BioVault API every 15 minutes to upload results. No human is involved. Which flow do you use and why? What do you do when the access token expires?
3. An old BioVault client uses the Implicit flow. Your security team says to fix it. What do you change, and what do you need to add to make the replacement secure?
4. You have scope `genome:read` and role `researcher`. Explain how these two concepts interact — can having one without the other cause a problem?
5. A legacy hospital system uses ROPC to authenticate its integration with BioVault. What risks does this introduce, and what's your migration plan?
