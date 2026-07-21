# Lab 07 — Refresh, Introspection & Revocation

> **Goal:** Own the whole life of a token. You'll make the PhotoVault AS issue **refresh tokens**, exchange them for fresh access tokens with **rotation**, detect **refresh-token reuse** (theft) and kill the whole family, then implement **introspection** (RFC 7662) and **revocation** (RFC 7009) so a resource server — or a user hitting "log out everywhere" — can find out if a token is still alive and turn it off.

---

## Objective

Access tokens are short-lived on purpose: if one leaks, it's useless in 15 minutes. But you don't want to prompt Alice for her password every 15 minutes. The fix is a **refresh token** — a long-lived credential the client redeems for new access tokens silently.

That creates three new problems this lab solves:

1. **A long-lived credential is a fat target.** Mitigation: **rotation** — every refresh burns the old refresh token and issues a new one. A stolen-but-already-used token is dead.
2. **How do you notice theft?** Mitigation: **reuse detection** — if an already-rotated (invalidated) refresh token shows up again, *someone has a copy*. Revoke the entire token family.
3. **How does anyone know a token is still valid, or turn one off?** **Introspection** (ask the AS) and **revocation** (tell the AS to kill it).

By the end you'll have `grant_type=refresh_token`, `POST /introspect`, and `POST /revoke` on the AS, plus a client that refreshes near expiry — and you'll watch reuse detection nuke a stolen family.

---

## Prerequisites

- [[LAB_01_BUILD_MINI_AS]] (the AS + RS256 signing) and [[LAB_02_AUTH_CODE_CLIENT]] (a client that already gets tokens via the authorization_code grant).
- [[LAB_06_DEVICE_FLOW]] is a natural predecessor (it also issued a refresh token) but isn't required.
- Read [[../06_TOKENS_DEEP]] (introspection & revocation) and skim [[../09_SECURITY_AND_ATTACKS]] (refresh-token theft) for the *why*.

```
photovault/
  auth_server.py     # from Lab 01 — we ADD refresh/introspect/revoke here
  refresh_client.py  # NEW — client that refreshes near expiry
```

---

## What You're Building

```mermaid
flowchart LR
    subgraph CLIENT["📱 photovault-web"]
        C["refresh_client.py<br/>swaps refresh_token<br/>for a new pair near expiry"]
    end
    subgraph AS["🔑 PhotoVault AS :9000"]
        T["POST /token<br/>grant_type=refresh_token<br/><b>rotate + reuse-detect</b>"]
        I["POST /introspect<br/>active? scope? exp?"]
        R["POST /revoke<br/>kill a token"]
    end
    subgraph RS["🗄️ Resource Server"]
        V["validates access token<br/>(may call /introspect)"]
    end

    C -->|"refresh"| T
    T -->|"new access + new refresh"| C
    C -->|"call API"| V
    V -.->|"introspect opaque token"| I
    C -->|"logout"| R

    style CLIENT fill:#dbeafe,stroke:#2563eb
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
```

---

## Step 1 — A refresh-token store that tracks families

Rotation and reuse detection need more than "is this token valid?" — they need lineage. Every refresh token belongs to a **family** (born at first issuance, e.g. the authorization_code exchange). When any token in the family is reused after rotation, we revoke the **whole family**.

```python
# auth_server.py  — ADD near your other stores

import secrets
import time

# refresh_token (opaque string) -> record
#   { sub, client_id, scope, family_id, status, issued_at, expires_at }
# status: "active" | "rotated" | "revoked"
REFRESH_TOKENS: dict[str, dict] = {}

# family_id -> set of every refresh token ever issued in that family
REFRESH_FAMILIES: dict[str, set[str]] = {}

REFRESH_TTL = 60 * 60 * 24 * 30   # 30 days
ACCESS_TTL = 900                  # 15 minutes


def _mint_refresh_token(sub: str, client_id: str, scope: str,
                        family_id: str | None = None) -> str:
    """Create an opaque refresh token, tracked in a family."""
    token = "rt_" + secrets.token_urlsafe(32)
    if family_id is None:
        family_id = "fam_" + secrets.token_urlsafe(12)
    now = time.time()
    REFRESH_TOKENS[token] = {
        "sub": sub,
        "client_id": client_id,
        "scope": scope,
        "family_id": family_id,
        "status": "active",
        "issued_at": now,
        "expires_at": now + REFRESH_TTL,
    }
    REFRESH_FAMILIES.setdefault(family_id, set()).add(token)
    return token


def _revoke_family(family_id: str):
    """Kill every refresh token in a family (theft response)."""
    for tok in REFRESH_FAMILIES.get(family_id, set()):
        rec = REFRESH_TOKENS.get(tok)
        if rec:
            rec["status"] = "revoked"
```

> **Opaque, not JWT.** Refresh tokens are deliberately opaque random strings, not JWTs. The whole point of rotation and revocation is that the AS holds mutable state about them — a self-contained JWT you can't invalidate defeats that.

Make your **authorization_code** grant issue a refresh token via `_mint_refresh_token` so there's something to refresh. (In Lab 01 you likely returned only an access token; add the refresh token to that response.)

```python
# auth_server.py  — in your authorization_code branch, after minting the access token
refresh_token = _mint_refresh_token(sub=sub, client_id=client_id, scope=scope)
# include refresh_token in the /token JSON response
```

---

## Step 2 — `grant_type=refresh_token` with rotation + reuse detection

This is the heart of the lab. The logic order matters — check for *reuse of a spent token* before anything else, because that's the theft signal.

```python
# auth_server.py  — ADD to your /token dispatcher

from fastapi.responses import JSONResponse

# Confidential client from Lab 01
CLIENTS = {"photovault-web": {"secret": "web-secret-123", "confidential": True}}


def _token_error(error: str, status: int = 400):
    return JSONResponse(status_code=status, content={"error": error})


async def handle_refresh_grant(refresh_token: str, client_id: str,
                               client_secret: str | None, scope: str | None):
    # 1. Authenticate the client (confidential clients must present a secret).
    client = CLIENTS.get(client_id)
    if client is None:
        return _token_error("invalid_client", 401)
    if client["confidential"] and client_secret != client["secret"]:
        return _token_error("invalid_client", 401)

    # 2. Look up the presented refresh token.
    record = REFRESH_TOKENS.get(refresh_token)
    if record is None:
        return _token_error("invalid_grant")

    # 3. REUSE DETECTION — the critical check.
    #    A "rotated" token was already spent. Seeing it again means a copy
    #    exists somewhere it shouldn't: revoke the ENTIRE family and refuse.
    if record["status"] in ("rotated", "revoked"):
        _revoke_family(record["family_id"])
        return _token_error("invalid_grant")  # RFC 6749: reuse -> invalid_grant

    # 4. Ordinary validity checks.
    if record["client_id"] != client_id:
        return _token_error("invalid_grant")
    if time.time() > record["expires_at"]:
        record["status"] = "revoked"
        return _token_error("invalid_grant")

    # 5. Scope must be equal-or-narrower than originally granted.
    granted = set(record["scope"].split())
    new_scope = record["scope"]
    if scope:
        requested = set(scope.split())
        if not requested.issubset(granted):
            return _token_error("invalid_scope")
        new_scope = " ".join(sorted(requested))

    # 6. ROTATE: burn the old token, mint a new pair in the same family.
    record["status"] = "rotated"
    new_refresh = _mint_refresh_token(
        sub=record["sub"], client_id=client_id,
        scope=new_scope, family_id=record["family_id"],
    )
    access_token = issue_access_token(
        sub=record["sub"], scope=new_scope, client_id=client_id
    )

    return {
        "access_token": access_token,
        "token_type": "Bearer",
        "expires_in": ACCESS_TTL,
        "refresh_token": new_refresh,   # the client MUST store this new one
        "scope": new_scope,
    }
```

Wire it into `/token`:

```python
# auth_server.py  — in the /token dispatcher
from fastapi import Request

@app.post("/token")
async def token(request: Request):
    form = await request.form()
    grant_type = form.get("grant_type")

    if grant_type == "refresh_token":
        return await handle_refresh_grant(
            refresh_token=form.get("refresh_token", ""),
            client_id=form.get("client_id", ""),
            client_secret=form.get("client_secret"),
            scope=form.get("scope"),
        )
    # ... authorization_code / device_code / client_credentials branches ...
    return _token_error("unsupported_grant_type")
```

### Rotation, as a sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as "📱 photovault-web"
    participant AS as "🔑 PhotoVault AS"

    Note over C: "access token about to expire"
    C->>AS: "POST /token grant_type=refresh_token<br/>refresh_token=RT1"
    Note over AS: "RT1 active -> mark RT1 rotated<br/>mint RT2 in same family"
    AS-->>C: "new access token + RT2"
    Note over C: "discard RT1, store RT2"

    rect rgb(254, 226, 226)
    Note over C,AS: "THEFT: attacker replays the old RT1"
    C->>AS: "POST /token refresh_token=RT1 (reuse!)"
    Note over AS: "RT1 is rotated -> reuse detected<br/>revoke WHOLE family (RT1, RT2, ...)"
    AS-->>C: "400 invalid_grant"
    end
    Note over C: "next legit refresh with RT2 also fails<br/>-> user must re-authenticate"
```

---

## Step 3 — `POST /introspect` (RFC 7662)

Introspection lets a resource server (or you, debugging) ask the AS "is this token alive, and what's in it?" It works for **both** access tokens (JWTs) and refresh tokens (opaque). Per the RFC, an inactive/unknown token returns simply `{"active": false}` — never an error, so you can't probe for token existence.

```python
# auth_server.py  — ADD

import jwt  # PyJWT

# Introspection should itself be authenticated (only trusted RS/clients call it).
def _client_authenticated(client_id: str, client_secret: str | None) -> bool:
    client = CLIENTS.get(client_id)
    if not client:
        return False
    if client["confidential"]:
        return client_secret == client["secret"]
    return True


@app.post("/introspect")
async def introspect(request: Request):
    form = await request.form()
    if not _client_authenticated(form.get("client_id", ""), form.get("client_secret")):
        return _token_error("invalid_client", 401)

    token = form.get("token", "")

    # Refresh token? (opaque, in our store)
    rec = REFRESH_TOKENS.get(token)
    if rec is not None:
        active = rec["status"] == "active" and time.time() < rec["expires_at"]
        if not active:
            return {"active": False}
        return {
            "active": True,
            "token_type": "refresh_token",
            "sub": rec["sub"],
            "scope": rec["scope"],
            "client_id": rec["client_id"],
            "exp": int(rec["expires_at"]),
        }

    # Otherwise treat it as a JWT access token.
    try:
        claims = jwt.decode(
            token, PUBLIC_KEY, algorithms=["RS256"],
            audience="photovault-api", options={"verify_aud": False},
        )
    except jwt.PyJWTError:
        return {"active": False}

    # Also honor explicit access-token revocation (see Step 4).
    if claims.get("jti") in REVOKED_ACCESS_JTIS:
        return {"active": False}

    return {
        "active": True,
        "token_type": "access_token",
        "sub": claims.get("sub"),
        "scope": claims.get("scope"),
        "client_id": claims.get("client_id"),
        "exp": claims.get("exp"),
        "iat": claims.get("iat"),
    }
```

> `PUBLIC_KEY` is your Lab 01 RS256 public key. Give every access-token JWT a unique `jti` claim when you sign it — Step 4 needs it to revoke individual JWTs.

---

## Step 4 — `POST /revoke` (RFC 7009)

Revocation is how "log out" and "revoke this app's access" actually work. The RFC says: authenticate the client, revoke the token, and **always return 200** (even for an unknown token) so attackers can't use the endpoint as an oracle.

```python
# auth_server.py  — ADD

from fastapi import Response

# JWT access tokens are self-contained, so revoking one means blocklisting its jti
# until it would have expired anyway. Refresh tokens flip status in the store.
REVOKED_ACCESS_JTIS: set[str] = set()


@app.post("/revoke")
async def revoke(request: Request):
    form = await request.form()
    if not _client_authenticated(form.get("client_id", ""), form.get("client_secret")):
        return _token_error("invalid_client", 401)

    token = form.get("token", "")

    # Refresh token -> revoke it (and, defensively, its whole family).
    rec = REFRESH_TOKENS.get(token)
    if rec is not None:
        _revoke_family(rec["family_id"])
        return Response(status_code=200)

    # Access token (JWT) -> blocklist its jti.
    try:
        claims = jwt.decode(
            token, PUBLIC_KEY, algorithms=["RS256"],
            options={"verify_aud": False},
        )
        if claims.get("jti"):
            REVOKED_ACCESS_JTIS.add(claims["jti"])
    except jwt.PyJWTError:
        pass  # unknown/garbage token: still return 200 per RFC 7009

    return Response(status_code=200)
```

> **Caveat for JWTs.** A resource server that validates JWTs *offline* (signature + `exp` only) won't see your blocklist. To make revocation truly effective for access tokens you either (a) keep them short-lived and lean on rotation, or (b) have the RS call `/introspect` for sensitive operations. This tension is exactly why refresh tokens are opaque and access tokens are short.

---

## Step 5 — Client-side: refresh near expiry (`refresh_client.py`)

A good client refreshes **proactively** — a little before `expires_in` — rather than waiting for a 401. And it must **replace** its stored refresh token with the rotated one every time.

```python
# photovault/refresh_client.py
"""Get tokens, then refresh proactively. Also demos reuse detection."""
import time
import httpx

AS = "http://localhost:9000"
CLIENT_ID = "photovault-web"
CLIENT_SECRET = "web-secret-123"
SKEW = 30  # refresh this many seconds before expiry


class TokenSet:
    def __init__(self, data: dict):
        self.update(data)

    def update(self, data: dict):
        self.access_token = data["access_token"]
        self.refresh_token = data["refresh_token"]
        self.scope = data.get("scope", "")
        self.expires_at = time.time() + data["expires_in"]

    def expiring_soon(self) -> bool:
        return time.time() >= self.expires_at - SKEW


def refresh(refresh_token: str) -> httpx.Response:
    return httpx.post(
        f"{AS}/token",
        data={
            "grant_type": "refresh_token",
            "refresh_token": refresh_token,
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
        },
    )


def ensure_fresh(tokens: TokenSet) -> TokenSet:
    if tokens.expiring_soon():
        print("  access token near expiry -> refreshing (rotation)")
        resp = refresh(tokens.refresh_token)
        resp.raise_for_status()
        old_rt = tokens.refresh_token
        tokens.update(resp.json())
        print(f"    old refresh {old_rt[:12]}... is now dead;")
        print(f"    new refresh {tokens.refresh_token[:12]}... stored")
    return tokens
```

For the demo we bootstrap a `TokenSet` from the authorization_code flow you built in [[LAB_02_AUTH_CODE_CLIENT]]. If you just want to exercise refresh quickly, temporarily set `ACCESS_TTL = 5` in the AS so tokens expire in seconds.

---

## Run It

**Terminal 1 — AS** (set `ACCESS_TTL = 5` temporarily so you don't wait 15 minutes):

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

**Terminal 2 — walk the whole lifecycle** with `curl`/httpx. First get a token pair (via your Lab 02 client, or the device flow from Lab 06). Assume you captured `$AT` (access token) and `$RT1` (refresh token).

**1. Introspect the access token — expect `active: true`:**

```powershell
curl -s -X POST http://localhost:9000/introspect `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123" `
  -d "token=$AT"
# {"active": true, "token_type": "access_token", "sub": "user-alice-001", ...}
```

**2. Let it expire (wait 6s with ACCESS_TTL=5), introspect again — now `active: false`:**

```powershell
Start-Sleep 6
curl -s -X POST http://localhost:9000/introspect `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123" -d "token=$AT"
# {"active": false}
```

**3. Refresh — get a new pair, capture the new `$RT2`:**

```powershell
curl -s -X POST http://localhost:9000/token `
  -d "grant_type=refresh_token" -d "refresh_token=$RT1" `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123"
# {"access_token":"eyJ...","refresh_token":"rt_NEW...","expires_in":5,...}
```

**4. Revoke a token, then introspect it — `active: false`:**

```powershell
curl -s -X POST http://localhost:9000/revoke `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123" -d "token=$RT2"
# (200, empty body)
curl -s -X POST http://localhost:9000/introspect `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123" -d "token=$RT2"
# {"active": false}
```

**5. Reuse detection — replay the OLD `$RT1` (already rotated in step 3):**

```powershell
curl -s -X POST http://localhost:9000/token `
  -d "grant_type=refresh_token" -d "refresh_token=$RT1" `
  -d "client_id=photovault-web" -d "client_secret=web-secret-123"
# {"error":"invalid_grant"}   <-- reuse detected; the WHOLE family is now revoked
```

To *see* the family die, before step 5 obtain an `$RT3` by refreshing `$RT2` legitimately — then replay `$RT1`. Afterward `$RT3` will also fail, proving the whole family was killed. That is the theft response: one leaked+replayed token logs the attacker *and* the victim out, forcing a fresh login.

---

## The token lifecycle

```mermaid
stateDiagram-v2
    [*] --> Issued: "AS mints access + refresh"
    Issued --> Active: "client uses access token"

    Active --> Expired: "exp reached"
    Active --> Refreshed: "client presents refresh token"
    Active --> Revoked: "POST /revoke or logout"

    Refreshed --> Active: "new access + rotated refresh<br/>(old refresh -> Rotated)"

    Expired --> Refreshed: "still refreshable if refresh valid"

    state "Rotated (spent)" as Rotated
    Refreshed --> Rotated: "old refresh token is burned"
    Rotated --> ReuseDetected: "spent token presented AGAIN"

    state "Reuse Detected = THEFT" as ReuseDetected
    ReuseDetected --> FamilyRevoked: "revoke entire family"

    Revoked --> [*]
    FamilyRevoked --> [*]: "user must re-authenticate"
    Expired --> [*]: "if no valid refresh"
```

---

## What You Learned

- **Rotation** turns a long-lived credential into a chain of single-use ones: every refresh burns the old token and issues a new pair, so a captured-then-used refresh token is already dead.
- **Reuse detection** is the payoff of rotation: an already-spent refresh token reappearing is a theft signal, and the correct response is to **revoke the entire family** — logging out attacker and victim both, which is the safe failure.
- **Introspection (RFC 7662)** is the AS answering "is this token active, and what's in it?" — works for opaque and JWT tokens, must be authenticated, and returns `{"active": false}` (never an error) for anything invalid.
- **Revocation (RFC 7009)** always returns 200 (no oracle), flips refresh tokens in the store, and blocklists access-token `jti`s — but **offline JWT validation won't see the blocklist**, which is *why* access tokens stay short and opaque refresh tokens carry the long-lived state.
- **Opaque vs JWT, revisited:** refresh tokens are opaque precisely so the AS can hold mutable, revocable state about them.

---

## Stretch Goals

1. **Refresh-token binding (sender-constrained tokens).** Bind each refresh token to the client instance (e.g. DPoP or mTLS thumbprint) so a stolen token is useless without the matching key. See [[../10_OAUTH_2.1_AND_PRODUCTION]].
2. **Sliding vs absolute expiry.** Give the *family* an absolute max lifetime (say 30 days from first login) even as individual tokens rotate, so a compromised chain can't live forever.
3. **`/revoke` cascade to access tokens.** When a refresh family is revoked, also blocklist any outstanding access-token `jti`s from that session so they die immediately, not at `exp`.
4. **Move state to Redis.** Store `REFRESH_TOKENS`, `REFRESH_FAMILIES`, and `REVOKED_ACCESS_JTIS` in Redis with TTLs so revocation and reuse-detection survive restarts and scale horizontally.
5. **RS-side introspection caching.** Have the resource server cache introspection results for a few seconds to cut AS load, and reason about the trade-off: a longer cache means a revoked token lingers slightly longer. Tie this back to the threat model in [[../09_SECURITY_AND_ATTACKS]].

---

**Prev:** [[LAB_06_DEVICE_FLOW]] · **Next:** [[LAB_08_KEYCLOAK]] — see the same rotation/introspection/revocation against a real enterprise IdP. Theory: [[../06_TOKENS_DEEP]] and [[../09_SECURITY_AND_ATTACKS]].
