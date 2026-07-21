# Lab 08 — Run a Real IdP with Keycloak

> **Goal:** Stop *building* the Authorization Server and start *running* a production-grade one. In this lab you spin up **Keycloak** in Docker, configure a realm + user + client through its admin console, read its OIDC discovery document, then point the **same shape of client** you wrote in [[LAB_02_AUTH_CODE_CLIENT]] and [[LAB_03_PKCE]] at it. The protocol does not change — only the AS does. That is the whole point: your Lab 01 mini-AS and Keycloak speak the exact same OAuth2 / OIDC over the wire.

---

## Objective

By the end you will be able to:

- Run Keycloak 26 in dev mode with a single `docker run` (and a `docker-compose.yml` variant).
- Create a **realm**, a **user**, a **confidential client**, and a **client scope** entirely through the admin console.
- Read Keycloak's `/.well-known/openid-configuration` and map every endpoint back to something you built by hand in Lab 01.
- Complete a full **Authorization Code + PKCE** flow against Keycloak from a small FastAPI/`httpx` client on `:8000`.
- Decode a real Keycloak access token and recognize its Keycloak-specific claims (`realm_access.roles`, `azp`, `preferred_username`, `typ`).

This is the pivot from *"I built an AS"* to *"I can integrate with any AS."* It overlaps heavily with your existing Keycloak-flavored theory in [[../../PLATFORM/AUTHN_AUTHZ/00_INDEX]] and [[../../PLATFORM/AUTHN_AUTHZ/03_OAUTH2_FLOWS]] — this lab is the hands-on companion to those notes.

---

## Prerequisites

- **Docker Desktop** running (Keycloak ships as a container). Verify with `docker version`.
- Python env from [[LAB_00_SETUP]] with `fastapi`, `uvicorn`, `httpx`, `python-jose` (or `PyJWT`) installed.
- You have completed [[LAB_02_AUTH_CODE_CLIENT]] and [[LAB_03_PKCE]] — this lab reuses that client shape almost verbatim.
- Theory refresh if needed: [[../03_AUTHORIZATION_CODE_FLOW]], [[../04_PKCE]], [[../08_OIDC]].
- Ports free: **8080** (Keycloak) and **8000** (your client).

---

## What You're Building

```mermaid
flowchart LR
    subgraph YOU["Your machine"]
        CLIENT["📱 FastAPI client<br/>localhost:8000<br/><i>photovault-web</i>"]
        BROWSER["🌐 Browser"]
    end
    subgraph DOCKER["🐳 Docker"]
        KC["🔑 Keycloak 26<br/>localhost:8080<br/><i>realm: photovault</i>"]
    end

    BROWSER -->|"1 . /login"| CLIENT
    CLIENT -->|"2 . 302 to authorize_endpoint"| BROWSER
    BROWSER -->|"3 . login as alice"| KC
    KC -->|"4 . 302 back with code"| BROWSER
    BROWSER -->|"5 . /callback?code"| CLIENT
    CLIENT -->|"6 . POST token_endpoint<br/>code + verifier + secret"| KC
    KC -->|"7 . access + id + refresh tokens"| CLIENT

    style CLIENT fill:#dbeafe,stroke:#2563eb
    style KC fill:#dcfce7,stroke:#16a34a
    style BROWSER fill:#fef3c7,stroke:#d97706
```

The client is *your* code. Keycloak is the thing you no longer have to write.

---

## Step 1 — Start Keycloak in Docker (dev mode)

Keycloak 26 introduced **bootstrap admin** env vars (`KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD`) — these replace the older `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD` pair you may see in older tutorials. `start-dev` runs an in-memory H2 database with HTTP enabled and no clustering — perfect for a lab, **never** for production.

```bash
docker run --name keycloak-lab \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.1 start-dev
```

On Windows PowerShell, use backtick line continuations (or just put it on one line):

```powershell
docker run --name keycloak-lab `
  -p 8080:8080 `
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin `
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin `
  quay.io/keycloak/keycloak:26.1 start-dev
```

Wait ~20-30 seconds for the log line `Keycloak ... started in ...`. Then open the admin console:

- **Admin console:** http://localhost:8080/admin
- **Log in with:** `admin` / `admin`

> **Note:** dev mode uses in-memory H2 — everything you configure below is **lost when the container is removed**. That is fine for the lab; you will re-create it in seconds. To persist, add a volume + real DB (out of scope here).

### docker-compose.yml variant

If you prefer compose (recommended so `docker compose up`/`down` manages it cleanly), create `keycloak/docker-compose.yml`:

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.1
    container_name: keycloak-lab
    command: start-dev
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
      KC_HTTP_ENABLED: "true"
    ports:
      - "8080:8080"
```

Then:

```bash
docker compose up
# ... and later:
docker compose down          # stop + remove (loses in-memory data)
```

---

## Step 2 — Create the `photovault` realm

A **realm** is Keycloak's top-level tenant boundary: its own users, clients, roles, and tokens. The built-in `master` realm is only for administering Keycloak itself — never put app users there.

1. In the admin console, click the realm dropdown (top-left, says **Keycloak** / `master`).
2. Click **Create realm**.
3. **Realm name:** `photovault`
4. Click **Create**.

You are now scoped to the `photovault` realm. Its issuer will be `http://localhost:8080/realms/photovault` — memorize that shape; every endpoint hangs off it.

---

## Step 3 — Create the user `alice`

1. Left nav → **Users** → **Create new user**.
2. **Username:** `alice`
3. (Optional but nice) **Email:** `alice@example.com`, **First name:** `Alice`, **Last name:** `Smith`, toggle **Email verified** on.
4. Click **Create**.
5. Open the new user → **Credentials** tab → **Set password**.
6. Password: `alice-password`. **Turn OFF "Temporary"** (otherwise Keycloak forces a password reset on first login, which will trip up the lab).
7. **Save** → confirm.

This is the human — the Resource Owner. Keycloak, not your code, now owns authentication (password, and later MFA/passkeys if you enable them).

---

## Step 4 — Create the confidential client `photovault-web`

This is the OAuth **Client** registration — the Keycloak equivalent of the client row you hand-coded in your Lab 01 mini-AS.

1. Left nav → **Clients** → **Create client**.
2. **Client type:** `OpenID Connect`
3. **Client ID:** `photovault-web`
4. Click **Next**.
5. **Capability config:**
   - **Client authentication:** **ON** → this makes it a **confidential** client (it gets a secret). (Leaving it OFF makes it a *public* client — that is the PKCE-only path from [[LAB_03_PKCE]].)
   - **Authorization:** OFF (that's Keycloak's fine-grained UMA authorization services — [[../../PLATFORM/AUTHN_AUTHZ/07_UMA_DEEP]] — not needed here).
   - **Authentication flow:** check **Standard flow** (this is Authorization Code). Uncheck Direct access grants (ROPC) — you don't want the password grant.
6. Click **Next**.
7. **Login settings:**
   - **Valid redirect URIs:** `http://localhost:8000/callback`
   - **Web origins:** `http://localhost:8000` (or `+` to derive from redirect URIs).
8. Click **Save**.

### Grab the client secret

1. Open the `photovault-web` client → **Credentials** tab.
2. Copy the **Client secret** (a long random string). You'll paste it into the client code as an env var.

> **PKCE note:** Keycloak enforces PKCE per-client via **Advanced → Advanced settings → Proof Key for Code Exchange Code Challenge Method → `S256`**. Even for a confidential client, sending PKCE is best practice ([[../04_PKCE]]) and our client below does. Set it to `S256` if you want Keycloak to *require* it.

---

## Step 5 — Create the client scope `photos:read` and map it

Scopes in Keycloak are first-class objects called **client scopes** — reusable bundles of protocol mappers and role mappings ([[../07_SCOPES_AND_CONSENT]]). We'll create one so our client can request `photos:read` and see it reflected in the token's `scope` claim.

1. Left nav → **Client scopes** → **Create client scope**.
2. **Name:** `photos:read`
3. **Type:** `Optional` (means: only granted when the client explicitly asks for it via the `scope` request parameter — exactly like incremental/least-privilege scoping).
4. **Protocol:** `OpenID Connect`.
5. **Include in token scope:** ON (so it appears in the access token's `scope` claim).
6. **Save**.

Now attach it to the client:

1. Left nav → **Clients** → `photovault-web` → **Client scopes** tab.
2. Click **Add client scope**.
3. Check `photos:read` → **Add** → choose **Optional**.

Because it's *optional*, your client must include `photos:read` in its `scope` request parameter to receive it — which the client below does. (Default scopes like `openid`, `profile`, `email`, `roles` are added automatically.)

---

## Step 6 — Read Keycloak's discovery document

Everything you built by hand in Lab 01 (the `/authorize` and `/token` routes) is advertised by Keycloak automatically. Open:

```
http://localhost:8080/realms/photovault/.well-known/openid-configuration
```

You'll get a big JSON doc. The fields that matter:

```json
{
  "issuer": "http://localhost:8080/realms/photovault",
  "authorization_endpoint": "http://localhost:8080/realms/photovault/protocol/openid-connect/auth",
  "token_endpoint":         "http://localhost:8080/realms/photovault/protocol/openid-connect/token",
  "userinfo_endpoint":      "http://localhost:8080/realms/photovault/protocol/openid-connect/userinfo",
  "jwks_uri":               "http://localhost:8080/realms/photovault/protocol/openid-connect/certs",
  "end_session_endpoint":   "http://localhost:8080/realms/photovault/protocol/openid-connect/logout",
  "introspection_endpoint": "http://localhost:8080/realms/photovault/protocol/openid-connect/token/introspect",
  "code_challenge_methods_supported": ["plain", "S256"],
  "grant_types_supported": ["authorization_code", "refresh_token", "client_credentials", "..."]
}
```

**Map it back to what you built:**

| Lab 01 mini-AS (you built) | Keycloak (given for free) |
|---|---|
| `GET /authorize` route | `.../protocol/openid-connect/auth` |
| `POST /token` route | `.../protocol/openid-connect/token` |
| in-memory user check | full realm user store + login themes + MFA |
| hard-coded signing key | `jwks_uri` with key rotation |
| no discovery — you memorized URLs | `/.well-known/openid-configuration` |
| no userinfo | `.../userinfo` |
| no introspection/revocation | `.../introspect`, `.../revoke` |
| no logout | `.../logout` (`end_session_endpoint`) |

The endpoint *paths* differ from your mini-AS (Keycloak namespaces them under `protocol/openid-connect/`), but the **request/response contract is identical**. That is the entire lesson of this lab.

---

## Step 7 — Point your client at Keycloak

This is the same client shape from [[LAB_02_AUTH_CODE_CLIENT]] / [[LAB_03_PKCE]] — the only change is which URLs we hit and that we read them from discovery instead of hard-coding. Save as `keycloak_client.py`.

First, set the secret from Step 4 as an env var (never hard-code it):

```powershell
# PowerShell
$env:KC_CLIENT_SECRET = "paste-the-secret-from-step-4"
```

```bash
# bash / git-bash
export KC_CLIENT_SECRET="paste-the-secret-from-step-4"
```

```python
# keycloak_client.py
import base64, hashlib, os, secrets
import httpx
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import RedirectResponse, HTMLResponse

# ---- Config -------------------------------------------------------------
REALM_BASE   = "http://localhost:8080/realms/photovault"
DISCOVERY    = f"{REALM_BASE}/.well-known/openid-configuration"
CLIENT_ID    = "photovault-web"
CLIENT_SECRET = os.environ["KC_CLIENT_SECRET"]          # from env, not code
REDIRECT_URI = "http://localhost:8000/callback"
SCOPE        = "openid profile email photos:read"        # openid => we also get an id_token

app = FastAPI()

# In-memory per-request transient store (fine for a single-user lab).
# Maps state -> code_verifier so /callback can finish PKCE.
_pending: dict[str, str] = {}
_oidc: dict[str, str] = {}   # cached discovery endpoints


async def endpoints() -> dict:
    """Fetch (and cache) the discovery doc so we never hard-code URLs."""
    if not _oidc:
        async with httpx.AsyncClient() as c:
            doc = (await c.get(DISCOVERY)).json()
        _oidc["authorize"] = doc["authorization_endpoint"]
        _oidc["token"]     = doc["token_endpoint"]
        _oidc["userinfo"]  = doc["userinfo_endpoint"]
    return _oidc


def make_pkce() -> tuple[str, str]:
    """Return (code_verifier, code_challenge) using S256 — see LAB_03_PKCE."""
    verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode()
    digest = hashlib.sha256(verifier.encode()).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return verifier, challenge


@app.get("/login")
async def login():
    ep = await endpoints()
    state = secrets.token_urlsafe(16)             # CSRF protection (LAB_02)
    verifier, challenge = make_pkce()
    _pending[state] = verifier

    params = {
        "response_type": "code",
        "client_id":     CLIENT_ID,
        "redirect_uri":  REDIRECT_URI,
        "scope":         SCOPE,
        "state":         state,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
    }
    url = httpx.URL(ep["authorize"], params=params)
    return RedirectResponse(str(url))


@app.get("/callback", response_class=HTMLResponse)
async def callback(request: Request):
    err = request.query_params.get("error")
    if err:
        raise HTTPException(400, f"Keycloak returned error: {err}")

    code  = request.query_params.get("code")
    state = request.query_params.get("state")

    # 1) Verify state matches something we issued (CSRF check).
    verifier = _pending.pop(state, None)
    if verifier is None:
        raise HTTPException(400, "Unknown or reused state — possible CSRF")

    # 2) Exchange the code (back channel) — code + verifier + client_secret.
    ep = await endpoints()
    data = {
        "grant_type":    "authorization_code",
        "code":          code,
        "redirect_uri":  REDIRECT_URI,
        "client_id":     CLIENT_ID,
        "client_secret": CLIENT_SECRET,     # confidential client authenticates here
        "code_verifier": verifier,          # PKCE proof
    }
    async with httpx.AsyncClient() as c:
        tok = (await c.post(ep["token"], data=data)).json()

    if "access_token" not in tok:
        raise HTTPException(400, f"Token exchange failed: {tok}")

    access_token = tok["access_token"]
    id_token     = tok.get("id_token")

    # 3) Decode the access token payload (no signature check here — for learning).
    #    In production you'd verify against jwks_uri (see LAB_04_RESOURCE_SERVER).
    claims = decode_jwt_payload(access_token)

    # 4) Also call userinfo to show the OIDC identity endpoint working.
    async with httpx.AsyncClient() as c:
        userinfo = (
            await c.get(ep["userinfo"],
                        headers={"Authorization": f"Bearer {access_token}"})
        ).json()

    return f"""
    <h1>Logged in via Keycloak ✅</h1>
    <h2>preferred_username: {claims.get('preferred_username')}</h2>
    <h3>Access-token claims (Keycloak-specific)</h3>
    <pre>azp   = {claims.get('azp')}
scope = {claims.get('scope')}
realm_access.roles = {claims.get('realm_access', {}).get('roles')}
typ   = {claims.get('typ')}
iss   = {claims.get('iss')}
aud   = {claims.get('aud')}</pre>
    <h3>id_token present?</h3><pre>{'yes' if id_token else 'no'}</pre>
    <h3>/userinfo response</h3><pre>{userinfo}</pre>
    """


def decode_jwt_payload(token: str) -> dict:
    """Base64url-decode the JWT payload segment. Learning only — NO verification."""
    import json
    payload_b64 = token.split(".")[1]
    payload_b64 += "=" * (-len(payload_b64) % 4)          # pad
    return json.loads(base64.urlsafe_b64decode(payload_b64))
```

> **Why decode without verifying?** So you can *see* the claims. A real Resource Server MUST verify the signature against `jwks_uri` and check `iss`, `aud`, `exp` — that's [[LAB_04_RESOURCE_SERVER]] and the [[../06_TOKENS_DEEP]] validation checklist. Never trust an unverified token in production.

---

## Step 8 — The flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 Alice / Browser"
    participant C as "📱 FastAPI client<br/>:8000"
    participant KC as "🔑 Keycloak<br/>:8080 realm photovault"

    U->>C: GET /login
    Note over C: Make state + PKCE verifier/challenge<br/>Read authorize_endpoint from discovery
    C-->>U: 302 to .../openid-connect/auth?...
    U->>KC: GET authorize (front channel)
    KC-->>U: Keycloak login page
    U->>KC: username alice + password
    Note over KC: Authenticate, record consent,<br/>mint single-use code
    KC-->>U: 302 to /callback?code=...&state=...
    U->>C: GET /callback?code&state
    Note over C: Verify state == stored (CSRF)
    C->>KC: POST token_endpoint<br/>code + code_verifier + client_secret
    Note over KC: Validate code, redirect_uri,<br/>PKCE verifier, client_secret
    KC-->>C: 200 access_token + id_token + refresh_token
    C->>KC: GET userinfo (Bearer access_token)
    KC-->>C: 200 profile claims
    C-->>U: Render Alice's identity + claims
```

Compare this to the mini-AS sequence in [[../03_AUTHORIZATION_CODE_FLOW]] — it is the **same diagram**. Only the participant on the right changed from "your code" to "Keycloak."

---

## Run It

1. **Start Keycloak** (Step 1) and confirm it's up at http://localhost:8080/admin.
2. Confirm the realm/user/client/scope from Steps 2-5 exist.
3. **Set the secret** and run the client:

   ```powershell
   $env:KC_CLIENT_SECRET = "paste-the-secret"
   uvicorn keycloak_client:app --port 8000 --reload
   ```

4. In a browser, go to **http://localhost:8000/login**.
5. You're bounced to the **Keycloak login page** (note the URL is now `localhost:8080`). Log in as **`alice` / `alice-password`**.
6. Keycloak redirects back to `/callback` and your page renders. You should see something like:

   ```
   preferred_username: alice
   azp   = photovault-web
   scope = openid email profile photos:read
   realm_access.roles = ['default-roles-photovault', 'offline_access', 'uma_authorization']
   typ   = Bearer
   iss   = http://localhost:8080/realms/photovault
   aud   = account
   id_token present? yes
   ```

7. Paste the raw access token into https://jwt.io (or `python -c "..."`) to inspect the full JWT header + payload yourself.

### Keycloak-specific claims to notice

| Claim | Meaning | Contrast with your mini-AS |
|---|---|---|
| `azp` | **Authorized party** — which client the token was issued to. | Your mini-AS may have used `client_id`; `azp` is the OIDC-standard field. |
| `preferred_username` | Human-friendly login name (`alice`). | You'd have to add this yourself. |
| `realm_access.roles` | Keycloak's realm-level RBAC roles baked into the token. | Realm RBAC is free here — see [[../../PLATFORM/AUTHN_AUTHZ/06_ACCESS_CONTROL_MODELS]]. |
| `typ` = `Bearer` | Keycloak tags access tokens `Bearer`, id tokens `ID`. | Distinguishes token *kinds* — [[../02_ROLES_AND_TOKENS]]. |
| `aud` = `account` | Default audience Keycloak assigns; you usually add a mapper to set your own API's audience. | Audience matters for [[LAB_04_RESOURCE_SERVER]] validation. |

---

## What You Learned

- **The protocol is portable.** Your Lab 01/02/03 client works against Keycloak with only URL changes, because OAuth2/OIDC is a *wire contract*, not an implementation.
- **Discovery removes hard-coding.** Reading `/.well-known/openid-configuration` means your client never needs to know Keycloak's URL layout — it asks.
- **A real IdP gives you the boring-but-critical parts for free:** user store, login UI, MFA, key rotation via `jwks_uri`, userinfo, introspection, revocation, logout, and realm RBAC — all the things your mini-AS skipped.
- **Realms are tenant boundaries**, clients are app registrations, client scopes are reusable claim/role bundles.
- **Keycloak's tokens carry provider-specific claims** (`azp`, `realm_access`, `preferred_username`, `typ`) on top of the OIDC standard set — a resource server must know which it relies on.

This is also the foundation for the [[CAPSTONE_PHOTOVAULT]] and dovetails with your deeper Keycloak notes under [[../../PLATFORM/AUTHN_AUTHZ/00_INDEX]].

---

## Stretch Goals

1. **Verify the signature properly.** Fetch `jwks_uri`, pick the key by `kid`, and validate the access token with `python-jose`. Fold this into a `/protected` route (mini [[LAB_04_RESOURCE_SERVER]] against Keycloak).
2. **Add an audience mapper** so `aud` contains `photovault-api` instead of `account`, then reject tokens whose `aud` isn't your API.
3. **Turn on consent.** In the client's settings enable **Consent required** and watch Keycloak show Alice a consent screen for `photos:read` — real [[../07_SCOPES_AND_CONSENT]] in action.
4. **Refresh + logout.** Use the `refresh_token` against the token endpoint, then hit `end_session_endpoint` and confirm the session is gone ([[LAB_07_REFRESH_AND_REVOKE]]).
5. **Make it a public client.** Turn Client authentication OFF, drop `client_secret` from the exchange, and rely on PKCE alone — proving the SPA/mobile story from [[LAB_03_PKCE]].
6. **Import instead of click.** Export your realm to JSON (`Realm settings → Action → Partial export`) so the whole config is reproducible — a first taste of IdP-as-code.
