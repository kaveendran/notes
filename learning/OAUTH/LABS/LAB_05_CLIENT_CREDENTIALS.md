# Lab 05 — Client Credentials (Machine-to-Machine)

> **Goal:** Add the `client_credentials` grant to your Authorization Server, then build `pipeline.py` — a headless service that authenticates as *itself* (no user, no browser, no redirect), caches its token, and calls the Lab 04 `/photos` API on a schedule, refetching only when the token is about to expire. This is how cron jobs, workers, and backend services talk to APIs.

Every flow so far has had a human at the center: a browser opens, a login page appears, someone clicks "Allow." But a nightly thumbnail worker has no human to click anything. The **client credentials grant** is OAuth for machines — the client proves *its own* identity and gets a token representing a **service account**, not a person. See the conceptual tour in [[../05_OTHER_GRANTS]]; this lab makes it run.

---

## Objective

- **AS side:** extend `POST /token` in `auth_server.py` to handle `grant_type=client_credentials` — authenticate the client by `client_id` + `client_secret`, verify the requested scopes are allowed for that client, and mint an access token whose `sub` is the **service account** and `azp` is the client id. **No refresh token.**
- **Client side:** build `pipeline.py` — fetch a token via client credentials, cache it in memory, call `GET /photos` on a loop, and transparently refetch when the token is within a refresh margin of expiry.
- **Verify:** run the pipeline, watch it obtain a token and hit the API, and inspect the token's `sub` and `azp` claims to prove it's a machine, not Alice.

---

## Prerequisites

- [[LAB_01_BUILD_MINI_AS]] — `auth_server.py` on `:9000` with a working `POST /token`.
- [[LAB_04_RESOURCE_SERVER]] — `resource_server.py` on `:7000` enforcing tokens and scopes. **This lab calls that API.**
- The lab virtualenv from [[LAB_00_SETUP]] with `httpx` and `pyjwt[crypto]` installed:

```powershell
pip install "pyjwt[crypto]>=2.8" "httpx>=0.27"
```

We add one new confidential client to the AS's client registry:

| client_id | secret | grant | scopes |
|---|---|---|---|
| `photovault-pipeline` | `pipeline-secret-xyz` | `client_credentials` | `photos:read` |

---

## What You're Building

```mermaid
flowchart LR
    P["⚙️ pipeline.py<br/>(no user, no browser)"]
    AS["🔑 Authorization Server<br/>localhost:9000"]
    RS["🗄️ Resource Server<br/>localhost:7000"]

    P -->|"1 . POST /token<br/>grant_type=client_credentials<br/>id + secret"| AS
    AS -->|"2 . access_token<br/>(no refresh token)"| P
    P -->|"3 . GET /photos<br/>Bearer eyJ..."| RS
    RS -->|"4 . 200 photos"| P

    style P fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
```

```mermaid
sequenceDiagram
    autonumber
    participant P as "pipeline.py<br/>(service)"
    participant AS as "Authorization Server<br/>localhost:9000"
    participant RS as "Resource Server<br/>localhost:7000"

    Note over P,AS: No /authorize, no redirect, no consent — no human exists
    P->>AS: POST /token<br/>grant_type=client_credentials<br/>client_id=photovault-pipeline<br/>client_secret=pipeline-secret-xyz<br/>scope=photos:read
    AS->>AS: Authenticate the CLIENT itself
    AS->>AS: sub = service account, azp = client_id
    AS-->>P: access_token (JWT), expires_in=300<br/>NO refresh_token

    loop every tick (token cached until near expiry)
        P->>RS: GET /photos<br/>Authorization: Bearer eyJ...
        RS->>RS: validate token + photos:read scope
        RS-->>P: 200 photos JSON
    end

    Note over P,AS: When token is ~30s from expiry, just ask again
    P->>AS: POST /token (same credentials)
    AS-->>P: fresh access_token
```

---

## Step 1 — Contrast: what disappears in M2M

Before the code, understand what's *gone* compared to the user flows in [[LAB_02_AUTH_CODE_CLIENT]] / [[LAB_03_PKCE]]:

| User flow (auth code) | Machine flow (client credentials) |
|---|---|
| `/authorize` redirect to a login page | **none** — straight to `/token` |
| A browser and a human clicking "Allow" | **none** — no interactive channel |
| `state`, PKCE `code_verifier`, `nonce` | **none** — nothing to protect from a browser |
| An **authorization code** exchanged for a token | **none** — credentials go directly for a token |
| `sub` = the *user* (Alice) | `sub` = the *service account* |
| A **refresh token** to avoid re-prompting a human | **none** — no human to re-prompt; just re-ask |
| Consent screen | **none** — the client's access is pre-authorized at registration |

The mental shift: in a user flow the client acts **on behalf of** a person. In client credentials the client acts **as itself**. That single change removes the browser, the redirect, the code, the consent, and the refresh token all at once.

---

## Step 2 — Register the service client on the AS

In `auth_server.py`, your Lab 01 client registry has an entry like `photovault-web`. Add the pipeline client next to it. Adjust the field names to match your Lab 01 structure — the shape below is the reference.

```python
# auth_server.py  — client registry (add the pipeline entry)
CLIENTS = {
    "photovault-web": {
        "client_secret": "web-secret-123",
        "redirect_uris": ["http://localhost:8000/callback"],
        "grant_types": ["authorization_code", "refresh_token"],
        "allowed_scopes": {"openid", "profile", "photos:read", "photos:write"},
    },
    # --- NEW: machine-to-machine service client ---
    "photovault-pipeline": {
        "client_secret": "pipeline-secret-xyz",
        "redirect_uris": [],                        # no redirect: never uses a browser
        "grant_types": ["client_credentials"],      # ONLY this grant
        "allowed_scopes": {"photos:read"},          # least privilege for a worker
        # The stable machine principal this client acts as. Your API logs this.
        "service_account_sub": "svc-photovault-pipeline",
    },
}
```

> **Least privilege matters more for machines.** A service token often has no human watching it and may run unattended for months. Grant a worker exactly the scopes it needs (`photos:read`) and nothing else. A pipeline that only reads should be *incapable* of writing even if compromised.

---

## Step 3 — Handle `client_credentials` in `POST /token`

Add a branch to your token endpoint. The client authenticates via the request body (or HTTP Basic — both are valid per RFC 6749; we use body params here to match the other labs). Reuse whatever JWT-minting helper Lab 01 already has; the key differences are the `sub`, `azp`, and the **absence of a refresh token**.

```python
# auth_server.py
from fastapi import Form, HTTPException
import time, uuid

# Assume Lab 01 already defined: mint_access_token(...) using RS256 + the AS key,
# and constants ISSUER = "http://localhost:9000", AUDIENCE = "photovault-api",
# ACCESS_TOKEN_TTL = 300.

@app.post("/token")
async def token(
    grant_type: str = Form(...),
    # client_credentials params (others like `code` are used by other branches):
    client_id: str | None = Form(None),
    client_secret: str | None = Form(None),
    scope: str | None = Form(None),
    # ... your existing auth_code / refresh_token Form params stay here ...
):
    # ------- Client Credentials grant -------
    if grant_type == "client_credentials":
        return _client_credentials_grant(client_id, client_secret, scope)

    # ------- your existing authorization_code / refresh_token branches -------
    # if grant_type == "authorization_code": ...
    # if grant_type == "refresh_token": ...

    raise HTTPException(400, {"error": "unsupported_grant_type"})


def _client_credentials_grant(client_id, client_secret, scope):
    # 1. Client authentication — the client's identity IS its secret.
    client = CLIENTS.get(client_id)
    if client is None or client_secret != client["client_secret"]:
        # RFC 6749: bad client auth is invalid_client (401).
        raise HTTPException(
            status_code=401,
            detail={"error": "invalid_client"},
            headers={"WWW-Authenticate": "Basic"},
        )

    # 2. This grant must be allowed for this client.
    if "client_credentials" not in client["grant_types"]:
        raise HTTPException(400, {"error": "unauthorized_client"})

    # 3. Resolve requested scopes, defaulting to the client's full allow-list.
    requested = set(scope.split()) if scope else set(client["allowed_scopes"])
    if not requested.issubset(client["allowed_scopes"]):
        raise HTTPException(400, {"error": "invalid_scope"})
    granted_scope = " ".join(sorted(requested))

    # 4. Mint the access token. sub = the SERVICE ACCOUNT, not a user.
    now = int(time.time())
    claims = {
        "iss": ISSUER,
        "sub": client["service_account_sub"],   # machine principal, e.g. svc-...
        "aud": AUDIENCE,                          # photovault-api
        "azp": client_id,                        # which client obtained the token
        "scope": granted_scope,
        "iat": now,
        "exp": now + ACCESS_TOKEN_TTL,           # 300s
        "jti": str(uuid.uuid4()),
    }
    access_token = mint_access_token(claims)      # your Lab 01 RS256 signer

    # 5. Respond. NO refresh_token — there is no human to avoid re-prompting.
    return {
        "access_token": access_token,
        "token_type": "Bearer",
        "expires_in": ACCESS_TOKEN_TTL,
        "scope": granted_scope,
    }
```

**The three claims that define a machine token:**

- **`sub` = `svc-photovault-pipeline`** — not `alice`. Your Resource Server's audit log must read this as *"the pipeline did X,"* never *"a user did X."* This is the single most important difference from a user token.
- **`azp` = `photovault-pipeline`** — the authorized party: *which* client got the token. In client credentials `sub` and `azp` are closely related, but `azp` is the reliable "who called me" field to log for every automated action.
- **no `refresh_token`** — deliberate. A refresh token exists only to avoid re-prompting a human. There's no human, so the service just re-runs the grant with its credentials when the token expires.

---

## Step 4 — The pipeline client with a token cache

Create `photovault/pipeline.py`. The interesting engineering is the **cache**: fetching a token on every single API call would hammer the AS pointlessly, since a token is valid for 5 minutes. We cache it and only refetch when it's within `REFRESH_MARGIN` seconds of expiring.

```python
# photovault/pipeline.py
"""PhotoVault ingestion pipeline — a machine-to-machine client.

Fetches a token via client_credentials, caches it, and calls the API
on a schedule, refetching only when the token nears expiry.

Run:  python pipeline.py
"""
from __future__ import annotations

import base64
import json
import time

import httpx

# ---- Configuration -------------------------------------------------------
AS_TOKEN_URL = "http://localhost:9000/token"
API_URL = "http://localhost:7000/photos"
CLIENT_ID = "photovault-pipeline"
CLIENT_SECRET = "pipeline-secret-xyz"     # in prod: from a secret manager, not source
SCOPE = "photos:read"

POLL_INTERVAL = 10        # seconds between API calls (tiny for the demo)
REFRESH_MARGIN = 30       # refetch when <30s of token life remains


class TokenCache:
    """Holds one access token and re-fetches it just before it expires."""

    def __init__(self) -> None:
        self._token: str | None = None
        self._expires_at: float = 0.0   # unix time when the token dies

    def get(self, http: httpx.Client) -> str:
        # Reuse the cached token unless it's missing or about to expire.
        if self._token and time.time() < self._expires_at - REFRESH_MARGIN:
            return self._token
        self._fetch(http)
        return self._token  # type: ignore[return-value]

    def _fetch(self, http: httpx.Client) -> None:
        print("  [token] fetching new access token via client_credentials...")
        resp = http.post(
            AS_TOKEN_URL,
            data={
                "grant_type": "client_credentials",
                "client_id": CLIENT_ID,
                "client_secret": CLIENT_SECRET,
                "scope": SCOPE,
            },
            headers={"Content-Type": "application/x-www-form-urlencoded"},
        )
        resp.raise_for_status()          # 401 invalid_client -> loud failure
        body = resp.json()
        self._token = body["access_token"]
        # Track expiry from expires_in (never trust the clock blindly in prod;
        # here it's fine and keeps the cache honest).
        self._expires_at = time.time() + body["expires_in"]
        print(f"  [token] got token, valid for {body['expires_in']}s, "
              f"scope='{body['scope']}'")
        _print_claims(self._token)


def _print_claims(jwt_str: str) -> None:
    """Decode (do NOT verify — that's the RS's job) the payload to show sub/azp."""
    payload_b64 = jwt_str.split(".")[1]
    payload_b64 += "=" * (-len(payload_b64) % 4)         # fix base64 padding
    claims = json.loads(base64.urlsafe_b64decode(payload_b64))
    print(f"  [token] sub={claims['sub']!r}  azp={claims.get('azp')!r}  "
          f"scope={claims.get('scope')!r}")


def run_once(http: httpx.Client, cache: TokenCache) -> None:
    token = cache.get(http)
    resp = http.get(API_URL, headers={"Authorization": f"Bearer {token}"})
    if resp.status_code == 200:
        photos = resp.json()["photos"]
        print(f"  [api] 200 OK — {len(photos)} photos "
              f"(caller sub={resp.json()['caller']['sub']!r})")
    else:
        print(f"  [api] {resp.status_code} — {resp.text}")


def main() -> None:
    cache = TokenCache()
    print(f"PhotoVault pipeline starting — polling {API_URL} every "
          f"{POLL_INTERVAL}s. Ctrl+C to stop.\n")
    with httpx.Client(timeout=10.0) as http:
        try:
            while True:
                print(f"tick @ {time.strftime('%H:%M:%S')}")
                run_once(http, cache)
                time.sleep(POLL_INTERVAL)
        except KeyboardInterrupt:
            print("\nstopped.")


if __name__ == "__main__":
    main()
```

> **Why cache in memory only, never to disk?** A machine access token is a live bearer credential. Writing it to a file widens the blast radius of a breach (anyone who reads the file owns the token until it expires). Since re-fetching is a single cheap request with the client's own credentials, there's no reason to persist it. Keep it in a variable; let it die with the process.

---

## Run It

You need **three** things running. Terminals 1 and 2 are the AS and RS from the previous labs; terminal 3 is the pipeline.

```powershell
# Terminal 1 — Authorization Server (with the Step 3 additions)
cd photovault
uvicorn auth_server:app --port 9000 --reload

# Terminal 2 — Resource Server (Lab 04)
cd photovault
uvicorn resource_server:app --port 7000 --reload

# Terminal 3 — the pipeline
cd photovault
python pipeline.py
```

### Expected output

```
PhotoVault pipeline starting — polling http://localhost:7000/photos every 10s. Ctrl+C to stop.

tick @ 14:02:11
  [token] fetching new access token via client_credentials...
  [token] got token, valid for 300s, scope='photos:read'
  [token] sub='svc-photovault-pipeline'  azp='photovault-pipeline'  scope='photos:read'
  [api] 200 OK — 2 photos (caller sub='svc-photovault-pipeline')
tick @ 14:02:21
  [api] 200 OK — 2 photos (caller sub='svc-photovault-pipeline')
tick @ 14:02:31
  [api] 200 OK — 2 photos (caller sub='svc-photovault-pipeline')
```

Notice the second and third ticks print **no** `[token]` line — the cache is doing its job, reusing the token instead of re-fetching. Roughly 4.5 minutes in (when the 300s token is within 30s of expiry) you'll see one fresh `[token] fetching...` line, then quiet ticks again.

### Prove it's a machine, not a user

Grab the token and inspect it directly:

```powershell
$RESP = curl.exe -s -X POST http://localhost:9000/token `
  -d "grant_type=client_credentials" `
  -d "client_id=photovault-pipeline" `
  -d "client_secret=pipeline-secret-xyz" `
  -d "scope=photos:read"
$RESP
```

The response has an `access_token` and — importantly — **no `refresh_token`**:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "photos:read"
}
```

Decode the payload segment (middle part between the dots) at any JWT decoder and confirm:

```json
{
  "iss": "http://localhost:9000",
  "sub": "svc-photovault-pipeline",   // <-- a service account, not "alice"
  "aud": "photovault-api",
  "azp": "photovault-pipeline",       // <-- which client got the token
  "scope": "photos:read",
  "iat": 1751457731,
  "exp": 1751458031,
  "jti": "b3f1..."
}
```

### Bad secret → `invalid_client`

```powershell
curl.exe -s -i -X POST http://localhost:9000/token `
  -d "grant_type=client_credentials" `
  -d "client_id=photovault-pipeline" `
  -d "client_secret=WRONG"
```

```http
HTTP/1.1 401 Unauthorized
www-authenticate: Basic

{"detail":{"error":"invalid_client"}}
```

---

## What You Learned

- **Client credentials is OAuth with no human.** No `/authorize`, no browser, no redirect, no consent, no refresh token — the client authenticates as *itself* and gets a token straight from `/token`.
- **The token represents a service account.** `sub` is a machine principal (`svc-photovault-pipeline`), not a user. Your API's audit trail must attribute actions to the service, and `azp` records which client called.
- **No refresh token, on purpose.** Refresh tokens exist to spare *humans* re-authentication. A machine simply re-runs the grant — so caching + margin-based refetch is the whole token-lifecycle story here.
- **Least privilege is non-negotiable for unattended clients.** A read-only worker gets only `photos:read`. Scope the machine to exactly its job.
- **Cache in memory, refetch near expiry.** Fetching per request wastes the AS; persisting to disk widens the breach surface. Cache the token, refresh with margin, never write it down.

### Secret rotation and a stronger alternative

A static shared secret (`pipeline-secret-xyz`) is the weak point: it sits in config, it's the same everywhere the service runs, and rotating it means coordinating a change across every deployment simultaneously. Two mitigations:

- **Rotate with overlap.** Support *two* valid secrets per client at once. Issue secret B, deploy it everywhere, then retire secret A — so there's no window where a running instance is using a secret the AS no longer accepts. Never do a hard cutover.
- **Prefer JWT client assertions (RFC 7523).** Instead of sending a shared secret, the client signs a short-lived JWT with its **private key** and sends `client_assertion` + `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. The AS verifies it with the client's **public** key. Now the secret (the private key) *never leaves the client* — nothing sensitive travels on the wire, and rotating a key file beats coordinating a shared-secret change. This is the production-grade version of what you built here.

More on grant selection and the M2M rationale: [[../05_OTHER_GRANTS]]. The API that enforces these tokens: [[LAB_04_RESOURCE_SERVER]].

---

## Stretch Goals

1. **HTTP Basic client auth.** Accept credentials via the `Authorization: Basic base64(client_id:client_secret)` header (RFC 6749 §2.3.1) in addition to body params, and make the pipeline send them that way.
2. **JWT client assertion.** Implement RFC 7523: give `photovault-pipeline` an RSA keypair, register its public key on the AS, and have `pipeline.py` sign a `client_assertion` instead of sending a secret. Verify it AS-side. This is the biggest security upgrade you can make to this lab.
3. **Handle a 401 mid-run.** If the API returns 401 (e.g. the AS rotated signing keys or the token was revoked), force `TokenCache` to discard its token and refetch once before failing. Make the retry idempotent.
4. **Concurrency-safe cache.** Wrap the token fetch in a lock so that if ten worker threads all notice the token expired at once, only *one* calls the AS and the rest wait for the result (the "thundering herd" fix).
5. **Backoff on AS failure.** If `/token` is down, retry with exponential backoff + jitter instead of hammering it every tick.
6. **Audit correlation.** Add the Lab 04 structured audit log and confirm every pipeline call shows up as `sub=svc-photovault-pipeline, azp=photovault-pipeline` — then answer "what did the pipeline do in the last hour?" from the logs alone.
