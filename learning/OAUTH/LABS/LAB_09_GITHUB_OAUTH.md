# Lab 09 — Login with GitHub (Real OAuth2)

> **Goal:** Wire "Login with GitHub" into a real FastAPI app against GitHub's **live** OAuth2 endpoints. GitHub is a *pure OAuth2* provider — it is **not** OIDC. There is **no `id_token`**. That single fact drives the whole design: GitHub hands you an access token, and to find out *who the user is* you must call its API (`GET /user`) yourself. That contrast — token but no identity token — is exactly why this lab sits right before [[LAB_10_GOOGLE_OIDC]], where an `id_token` does the identity work for you.

---

## Objective

By the end you will be able to:

- Register a **GitHub OAuth App** and obtain a **Client ID** and **Client Secret**.
- Keep the secret in an **environment variable**, never in source.
- Run the full Authorization Code flow against GitHub's three real endpoints.
- Understand *why* you must call `GET https://api.github.com/user` after getting the token — because GitHub, lacking OIDC, gives you **no identity token** ([[../08_OIDC]]).
- Recognize GitHub-specific quirks: an **opaque** access token (not a JWT), no `id_token`, and scope names like `read:user` / `repo`.

---

## Prerequisites

- A **GitHub account** (free is fine).
- Python env from [[LAB_00_SETUP]] with `fastapi`, `uvicorn`, `httpx`.
- Completed [[LAB_02_AUTH_CODE_CLIENT]] (this is the same flow, pointed at a public provider).
- Theory: [[../03_AUTHORIZATION_CODE_FLOW]], and [[../08_OIDC]] for *why* the missing `id_token` matters.
- Port **8000** free.

---

## OAuth2 vs OIDC — the whole reason this lab exists

```mermaid
flowchart TD
    subgraph GH["GitHub — pure OAuth2 (this lab)"]
        GT["Access token (opaque)"] --> GAPI["Call GET /user<br/>to learn WHO the user is"]
    end
    subgraph GOOG["Google — OIDC (next lab)"]
        OT["Access token"] --> IDT["id_token (JWT)<br/>identity is IN the token"]
    end
    NOTE["GitHub returns permission,<br/>never identity — you go fetch it.<br/>OIDC bakes identity into an id_token."]

    GAPI -.->|contrast| NOTE
    IDT -.->|contrast| NOTE

    style GH fill:#fef3c7,stroke:#d97706
    style GOOG fill:#e9d5ff,stroke:#7c3aed
    style NOTE fill:#f1f5f9,stroke:#64748b
```

OAuth2 answers **"what may this app do?"** — it was never designed to say **"who is this user?"** OIDC ([[../08_OIDC]]) adds the `id_token` to answer the second question. GitHub only implements the first, so identity is a *second, manual step*: call the API with the token. Google (in [[LAB_10_GOOGLE_OIDC]]) hands you both at once.

---

## What You're Building

```mermaid
flowchart LR
    subgraph YOU["Your machine"]
        APP["📱 github_login.py<br/>localhost:8000"]
        BR["🌐 Browser"]
    end
    subgraph GITHUB["☁️ github.com / api.github.com"]
        AUTH["authorize"]
        TOK["access_token"]
        API["GET /user"]
    end

    BR -->|"1 . /login"| APP
    APP -->|"2 . 302 + state"| AUTH
    AUTH -->|"3 . user approves"| BR
    BR -->|"4 . /callback?code&state"| APP
    APP -->|"5 . POST code (Accept: json)"| TOK
    TOK -->|"6 . access_token (opaque)"| APP
    APP -->|"7 . GET /user (Bearer token)"| API
    API -->|"8 . GitHub profile JSON"| APP

    style APP fill:#dbeafe,stroke:#2563eb
    style GITHUB fill:#fef3c7,stroke:#d97706
    style BR fill:#dcfce7,stroke:#16a34a
```

---

## Step 1 — Register a GitHub OAuth App

1. Go to GitHub → your avatar → **Settings**.
2. Bottom of the left sidebar → **Developer settings**.
3. **OAuth Apps** → **New OAuth App** (or **Register a new application**).
4. Fill in:
   - **Application name:** `PhotoVault Lab` (anything).
   - **Homepage URL:** `http://localhost:8000`
   - **Authorization callback URL:** `http://localhost:8000/callback`
5. Click **Register application**.
6. On the app page, note the **Client ID** (shown immediately).
7. Click **Generate a new client secret**, then **copy it now** — GitHub shows the secret **only once**.

> **OAuth App vs GitHub App:** GitHub has two kinds. Use a classic **OAuth App** for this lab — it's the plain OAuth2 "log in as a user" flow. GitHub Apps are a separate, finer-grained installation model; not what we want here.

### The secret goes in an env var — never in code

Committing a client secret to source is the classic OAuth footgun ([[../09_SECURITY_AND_ATTACKS]]). Put both values in the environment:

```powershell
# PowerShell
$env:GH_CLIENT_ID     = "your-client-id"
$env:GH_CLIENT_SECRET = "your-client-secret"
```

```bash
# bash / git-bash
export GH_CLIENT_ID="your-client-id"
export GH_CLIENT_SECRET="your-client-secret"
```

The code below reads `os.environ[...]` so the secret never touches the file.

---

## Step 2 — Know the three GitHub endpoints

GitHub has **no discovery document** (that's an OIDC feature it doesn't implement), so you hard-code its URLs:

| Purpose | URL | Channel |
|---|---|---|
| **Authorize** (send the user here) | `https://github.com/login/oauth/authorize` | Front channel (browser) |
| **Token** (exchange the code) | `https://github.com/login/oauth/access_token` | Back channel (server) |
| **Identity** (who is this user?) | `https://api.github.com/user` | Back channel (API call) |

Two GitHub quirks to internalize now:

1. **The token endpoint returns form-encoded by default.** Send `Accept: application/json` to get JSON back. (Miss this and you'll get `access_token=gho_...&scope=...` as a string.)
2. **The access token is opaque** — a `gho_...` string, **not a JWT**. You cannot decode it to learn anything; the *only* way to discover the user is to call `/user` with it. That is the missing-`id_token` consequence made concrete.

---

## Step 3 — Build `github_login.py`

Complete, runnable FastAPI app on `:8000`. Same Authorization Code shape as [[LAB_02_AUTH_CODE_CLIENT]] — the differences are all GitHub-flavored and called out in comments.

```python
# github_login.py
import os
import secrets
import httpx
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import RedirectResponse, HTMLResponse

# ---- Config (secret comes from the environment, not the file) ----------
CLIENT_ID     = os.environ["GH_CLIENT_ID"]
CLIENT_SECRET = os.environ["GH_CLIENT_SECRET"]
REDIRECT_URI  = "http://localhost:8000/callback"
SCOPE         = "read:user"          # least privilege: just read the profile

AUTHORIZE_URL = "https://github.com/login/oauth/authorize"
TOKEN_URL     = "https://github.com/login/oauth/access_token"
USER_API_URL  = "https://api.github.com/user"

app = FastAPI()

# state -> True, so /callback can confirm it issued this login (CSRF defense).
_pending_states: dict[str, bool] = {}


@app.get("/", response_class=HTMLResponse)
def home():
    return '<h1>PhotoVault</h1><a href="/login">Login with GitHub</a>'


@app.get("/login")
def login():
    # 1) Generate an unguessable state and remember it (CSRF — see LAB_02).
    state = secrets.token_urlsafe(16)
    _pending_states[state] = True

    # 2) Redirect the browser to GitHub's authorize endpoint (front channel).
    params = {
        "client_id":    CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "scope":        SCOPE,
        "state":        state,
        "allow_signup": "true",
    }
    url = httpx.URL(AUTHORIZE_URL, params=params)
    return RedirectResponse(str(url))


@app.get("/callback", response_class=HTMLResponse)
async def callback(request: Request):
    # GitHub can bounce back an error (e.g. user clicked "Cancel").
    if err := request.query_params.get("error"):
        raise HTTPException(400, f"GitHub error: {err} - "
                                 f"{request.query_params.get('error_description')}")

    code  = request.query_params.get("code")
    state = request.query_params.get("state")

    # 3) Verify the state we got back is one we issued (CSRF check).
    if not _pending_states.pop(state, None):
        raise HTTPException(400, "Invalid or reused state — possible CSRF")

    async with httpx.AsyncClient() as client:
        # 4) Exchange code -> access token (BACK channel).
        #    Accept: application/json makes GitHub return JSON instead of
        #    form-encoded text — a GitHub-specific quirk.
        token_resp = await client.post(
            TOKEN_URL,
            headers={"Accept": "application/json"},
            data={
                "client_id":     CLIENT_ID,
                "client_secret": CLIENT_SECRET,
                "code":          code,
                "redirect_uri":  REDIRECT_URI,
            },
        )
        token_json = token_resp.json()
        if "access_token" not in token_json:
            raise HTTPException(400, f"Token exchange failed: {token_json}")

        access_token = token_json["access_token"]   # opaque 'gho_...' — NOT a JWT
        granted_scope = token_json.get("scope", "")

        # 5) There is no id_token. To learn WHO the user is, call the API.
        #    This is the manual identity step OIDC would do for us.
        user_resp = await client.get(
            USER_API_URL,
            headers={
                "Authorization": f"Bearer {access_token}",
                "Accept": "application/vnd.github+json",
                "X-GitHub-Api-Version": "2022-11-28",
            },
        )
        user = user_resp.json()

    return f"""
    <h1>Logged in with GitHub ✅</h1>
    <img src="{user.get('avatar_url')}" width="80" style="border-radius:50%">
    <h2>{user.get('name') or user.get('login')} (@{user.get('login')})</h2>
    <p>ID: {user.get('id')} &middot; Public repos: {user.get('public_repos')}</p>

    <h3>The access token (opaque — try to decode it, you can't)</h3>
    <pre>{access_token[:12]}... (a 'gho_' string, not a JWT)</pre>
    <p>Granted scope: <code>{granted_scope}</code></p>

    <h3>Full GET /user response</h3>
    <pre>{ {k: user.get(k) for k in
              ('login','id','name','email','company','public_repos','html_url')} }</pre>

    <p><b>Note:</b> there was no <code>id_token</code>. Identity came from the API
       call, not the token. Contrast with OIDC (next lab).</p>
    """
```

---

## The flow

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 User / Browser"
    participant C as "📱 github_login.py<br/>:8000"
    participant GH as "☁️ github.com"
    participant API as "🗄️ api.github.com"

    U->>C: GET /login
    Note over C: Make + store random state (CSRF)
    C-->>U: 302 to github.com/login/oauth/authorize
    U->>GH: GET authorize (front channel)
    GH-->>U: "Authorize PhotoVault Lab?" (scope read:user)
    U->>GH: Click Authorize
    GH-->>U: 302 to /callback?code=...&state=...
    U->>C: GET /callback?code&state
    Note over C: Verify state == stored (CSRF)
    C->>GH: POST /access_token<br/>code + client_secret + Accept: json
    GH-->>C: 200 { access_token: "gho_...", scope, token_type }
    Note over C: Token is OPAQUE — no identity inside.<br/>No id_token exists.
    C->>API: GET /user (Authorization: Bearer gho_...)
    API-->>C: 200 { login, id, name, avatar_url, ... }
    C-->>U: Render the GitHub profile
```

Notice steps 12-14: with OIDC you'd already know the user from the `id_token` at step 11. With GitHub you must make an **extra API round-trip** to get identity. Same flow shape as [[../03_AUTHORIZATION_CODE_FLOW]], one extra step because there's no identity layer.

---

## Run It

1. Register the app (Step 1) and export `GH_CLIENT_ID` / `GH_CLIENT_SECRET`.
2. Start the server:

   ```powershell
   $env:GH_CLIENT_ID     = "your-client-id"
   $env:GH_CLIENT_SECRET = "your-client-secret"
   uvicorn github_login:app --port 8000 --reload
   ```

3. Open **http://localhost:8000/** and click **Login with GitHub**.
4. GitHub shows an **authorization screen**: *"PhotoVault Lab wants to access your account"* with the `read:user` scope. Click **Authorize**.
5. You're redirected to `/callback` and your page renders your GitHub avatar, name, and profile.

### What you should see

The token response (from GitHub's token endpoint) looks like:

```json
{
  "access_token": "gho_16C7e42F292c6912E7710c838347Ae178B4a",
  "token_type": "bearer",
  "scope": "read:user"
}
```

The `GET /user` response (partial):

```json
{
  "login": "octocat",
  "id": 583231,
  "name": "The Octocat",
  "avatar_url": "https://avatars.githubusercontent.com/u/583231?v=4",
  "company": "@github",
  "public_repos": 8,
  "html_url": "https://github.com/octocat"
}
```

> **Try to decode the token.** Paste `gho_...` into https://jwt.io — it fails, because it's **opaque**, not a JWT. That's the physical proof that GitHub gave you *authorization*, not *identity*.

---

## GitHub-specific quirks (call these out in your notes)

| Quirk | Detail | Contrast |
|---|---|---|
| **No `id_token`** | GitHub is OAuth2, not OIDC. Identity = a separate `GET /user` call. | Google/OIDC returns identity in the token ([[../08_OIDC]], [[LAB_10_GOOGLE_OIDC]]). |
| **Opaque access token** | `gho_...` string; not decodable. | Keycloak/many IdPs issue JWT access tokens ([[LAB_08_KEYCLOAK]], [[../06_TOKENS_DEEP]]). |
| **Form-encoded token response** | Default is `a=b&c=d`. Send `Accept: application/json` for JSON. | OIDC token endpoints always return JSON. |
| **No discovery doc** | No `/.well-known/openid-configuration`; hard-code URLs. | OIDC providers publish discovery ([[LAB_08_KEYCLOAK]] Step 6). |
| **Scope naming** | `read:user`, `user:email`, `repo`, `gist`, ... (colon-namespaced, GitHub-specific). | Standard OIDC scopes are `openid profile email`. |
| **Getting the email** | `read:user` may not expose a private email; add `user:email` and call `GET /user/emails`. | OIDC `email` scope puts it in the token/userinfo. |
| **Token validation** | To check a token, the resource server (GitHub) validates it *itself* — you can't verify a signature offline. | JWT access tokens are self-validating against `jwks_uri`. |

---

## What You Learned

- **OAuth2 grants access, not identity.** GitHub returns a token that authorizes API calls but says nothing about *who* logged in — you had to call `GET /user` to find out.
- **Opaque vs JWT tokens.** GitHub's `gho_...` token carries no readable claims; identity and authority live server-side, reachable only via the API.
- **Provider quirks are real integration work:** `Accept: application/json`, no discovery, colon-namespaced scopes, a separate emails endpoint. Every provider bends the spec a little.
- **`state` is non-negotiable** even against a big provider — it's your CSRF defense ([[../09_SECURITY_AND_ATTACKS]]).
- **This is precisely what OIDC fixes.** Everything awkward here — the extra round-trip, no standard claim names, no discovery — disappears in [[LAB_10_GOOGLE_OIDC]] because the `id_token` and discovery document standardize it.

---

## Stretch Goals

1. **Fetch the verified email.** Add scope `user:email`, call `GET https://api.github.com/user/emails`, and display the primary verified address.
2. **List repos.** Add scope `repo` (or `public_repo`), then `GET /user/repos` with the same Bearer token — feel what a broader scope unlocks ([[../07_SCOPES_AND_CONSENT]]).
3. **Session cookie.** After login, set a signed session cookie so the user stays logged in across requests instead of re-running the flow each time.
4. **Revoke the grant.** Go to GitHub → Settings → Applications → Authorized OAuth Apps → revoke *PhotoVault Lab*, then retry — watch the consent screen reappear ([[LAB_07_REFRESH_AND_REVOKE]]).
5. **Side-by-side.** Run this and [[LAB_10_GOOGLE_OIDC]] together and diff the code: the GitHub version needs the extra `GET /user`; the Google version reads identity straight from the decoded `id_token`. That diff *is* the OAuth2-vs-OIDC distinction.
