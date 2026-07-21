# Lab 04 — Build a Protected Resource Server

> **Goal:** Build `resource_server.py` — the PhotoVault API on `:7000` that *actually enforces the token*. It fetches the AS's public keys once, then on every request it cryptographically verifies the incoming JWT, rejects forgeries and `alg:none` tricks, checks `iss` / `aud` / `exp`, and requires the right **scope** before returning data. This is where OAuth stops being about issuing tokens and starts being about *trusting* them.

The AS from [[LAB_01_BUILD_MINI_AS]] mints tokens. The client from [[LAB_02_AUTH_CODE_CLIENT]] / [[LAB_03_PKCE]] obtains them. Nothing so far has *checked* one. A token nobody validates is just a random string — the entire security model of OAuth lives in the Resource Server's validation logic. Get this file wrong and every other lab's security evaporates.

---

## Objective

By the end you will have a running FastAPI Resource Server that:

- Loads the AS **discovery document** and **JWKS** (public signing keys) from `http://localhost:9000` at startup.
- Exposes `GET /photos` (needs `photos:read`) and `POST /photos` (needs `photos:write`).
- Validates every Bearer token **properly**: signature via the correct `kid`, algorithm pinned to `RS256` (no `alg:none`, no HS/RS confusion), `iss` match, `aud=photovault-api`, `exp` not passed — then the scope check.
- Returns **200** for a valid token with the right scope, **401** for a missing/invalid/expired token, and **403** for a valid token that lacks the scope.
- Exposes a reusable `require_scope("photos:read")` FastAPI dependency you drop onto any route.

---

## Prerequisites

- [[LAB_01_BUILD_MINI_AS]] complete — `auth_server.py` runs on `:9000` and serves `/.well-known/openid-configuration` and `/.well-known/jwks.json`.
- Python 3.11+ and the lab virtualenv from [[LAB_00_SETUP]].
- Token deep-dive read at least once: [[../06_TOKENS_DEEP]] (the validation checklist below is the executable version of that note).

Install the two dependencies this lab needs:

```powershell
pip install "fastapi>=0.110" "uvicorn[standard]>=0.29" "pyjwt[crypto]>=2.8" "httpx>=0.27"
```

> `pyjwt[crypto]` pulls in the `cryptography` package — **required** for RS256. Plain `pyjwt` can only do HMAC and will raise `NotImplementedError` on an RSA key. The `[crypto]` extra is the whole difference.

---

## What You're Building

```mermaid
flowchart LR
    C["📱 Client<br/>localhost:8000"]
    RS["🗄️ Resource Server<br/>localhost:7000<br/><i>this lab</i>"]
    AS["🔑 Authorization Server<br/>localhost:9000"]

    C -->|"1 . GET /photos<br/>Authorization: Bearer eyJ..."| RS
    RS -->|"2 . fetch JWKS once, cache keys"| AS
    RS -->|"3 . 200 / 401 / 403"| C

    style C fill:#dbeafe,stroke:#2563eb
    style RS fill:#fce7f3,stroke:#db2777
    style AS fill:#dcfce7,stroke:#16a34a
```

The RS never calls the AS on the hot path. It fetches the **public** keys once, caches them, and from then on verifies tokens **offline** — pure crypto, no network round-trip per request. That is the whole appeal of stateless JWT validation.

```mermaid
sequenceDiagram
    autonumber
    participant C as "Client<br/>localhost:8000"
    participant RS as "Resource Server<br/>localhost:7000"
    participant JWKS as "AS JWKS endpoint<br/>localhost:9000"

    Note over RS,JWKS: Once, lazily on first request (then cached)
    RS->>JWKS: GET /.well-known/openid-configuration
    JWKS-->>RS: jwks_uri, issuer
    RS->>JWKS: GET /.well-known/jwks.json
    JWKS-->>RS: public keys keyed by kid

    Note over C,RS: Every API call (offline verification)
    C->>RS: GET /photos<br/>Authorization: Bearer eyJ...
    RS->>RS: read kid from JWT header
    RS->>RS: pick matching public key
    RS->>RS: verify signature + iss + aud + exp
    RS->>RS: require photos:read in scope
    RS-->>C: 200 photos JSON
```

---

## Step 1 — The token validation checklist (why before code)

A JWT is signed, not encrypted — anyone can read it, so the RS must *distrust every claim until the signature proves it came from the AS*. The exact order matters: **verify the signature first**, because an unverified claim is attacker-controlled input. This flowchart is the code you're about to write.

```mermaid
flowchart TD
    START["Incoming request"] --> HDR{"Authorization:<br/>Bearer present?"}
    HDR -->|"No"| E401A["401 — no token"]
    HDR -->|"Yes"| DECODE{"Parse JWT<br/>header + kid?"}
    DECODE -->|"malformed"| E401B["401 — bad token"]
    DECODE -->|"ok"| ALG{"alg == RS256?"}
    ALG -->|"none / HS256 / other"| E401C["401 — alg rejected"]
    ALG -->|"yes"| KEY{"kid found<br/>in JWKS?"}
    KEY -->|"no"| E401D["401 — unknown key"]
    KEY -->|"yes"| SIG{"Signature valid?"}
    SIG -->|"no"| E401E["401 — bad signature"]
    SIG -->|"yes"| CLAIMS{"iss + aud + exp<br/>all valid?"}
    CLAIMS -->|"no"| E401F["401 — bad claims"]
    CLAIMS -->|"yes"| SCOPE{"required scope<br/>in token scope?"}
    SCOPE -->|"no"| E403["403 — insufficient scope"]
    SCOPE -->|"yes"| OK["200 — serve the data"]

    style OK fill:#dcfce7,stroke:#16a34a
    style E403 fill:#fef3c7,stroke:#d97706
    style E401A fill:#fee2e2,stroke:#dc2626
    style E401B fill:#fee2e2,stroke:#dc2626
    style E401C fill:#fee2e2,stroke:#dc2626
    style E401D fill:#fee2e2,stroke:#dc2626
    style E401E fill:#fee2e2,stroke:#dc2626
    style E401F fill:#fee2e2,stroke:#dc2626
```

**The two failure modes you must not confuse:**

- **401 Unauthorized** = "I can't trust who you are." Missing, malformed, expired, wrong-signature, wrong-audience token. The *authentication* failed.
- **403 Forbidden** = "I know exactly who you are, and you're not allowed to do this." A perfectly valid token that simply lacks `photos:write`. The *authorization* failed.

Returning 403 for a bad signature leaks that the token parsed; returning 401 for a scope failure confuses well-behaved clients that would otherwise re-auth with more scopes. Keep them distinct.

---

## Step 2 — Configuration and loading the AS keys

Create `photovault/resource_server.py`. First, the constants and a small key-loader. We use PyJWT's `PyJWKClient`, which fetches the JWKS, caches it, and — critically — picks the right key by the `kid` in the incoming token's header for us.

```python
# photovault/resource_server.py
"""PhotoVault Resource Server — the API that enforces the access token.

Run:  uvicorn resource_server:app --port 7000 --reload
"""
from __future__ import annotations

import httpx
import jwt  # PyJWT
from fastapi import Depends, FastAPI, HTTPException, Request, status
from jwt import PyJWKClient

# ---- Configuration -------------------------------------------------------
AS_ISSUER = "http://localhost:9000"          # MUST equal the token's `iss`
DISCOVERY_URL = f"{AS_ISSUER}/.well-known/openid-configuration"
EXPECTED_AUDIENCE = "photovault-api"         # this API's identifier -> token `aud`
ALLOWED_ALGS = ["RS256"]                     # pin it. never accept `none` or HS*.

app = FastAPI(title="PhotoVault Resource Server")

# ---- One-time discovery + JWKS client ------------------------------------
# We resolve the jwks_uri from discovery (never hard-code key URLs), then hand
# it to PyJWKClient which caches keys and selects the right one by `kid`.
_jwks_client: PyJWKClient | None = None


def get_jwks_client() -> PyJWKClient:
    """Lazily build (and cache) the JWKS client from the AS discovery doc."""
    global _jwks_client
    if _jwks_client is None:
        with httpx.Client(timeout=5.0) as http:
            discovery = http.get(DISCOVERY_URL).json()
        jwks_uri = discovery["jwks_uri"]
        # PyJWKClient caches fetched keys and refreshes on unknown kid.
        _jwks_client = PyJWKClient(jwks_uri, cache_keys=True)
    return _jwks_client
```

> **Why lazy, not at import time?** If the RS boots before the AS is up, an import-time fetch would crash the whole server. Lazily fetching on the first request means the RS starts regardless and self-heals once the AS is reachable. `PyJWKClient` additionally re-fetches the JWKS automatically if it sees a `kid` it doesn't recognize — which is exactly what you want when the AS rotates keys.

---

## Step 3 — The core validator

This function is the heart of the lab. It does every step of the checklist in order and returns the decoded, *trusted* claims. Read every keyword argument to `jwt.decode` — each one turns on a specific check.

```python
def validate_token(token: str) -> dict:
    """Verify a JWT access token and return its claims, or raise 401.

    Performs, in order: kid lookup -> signature verify -> alg pin ->
    iss check -> aud check -> exp check. Any failure is a 401.
    """
    jwks_client = get_jwks_client()

    try:
        # 1. Find the public key whose `kid` matches the token header.
        #    This reads the UNVERIFIED header only to pick a key — the
        #    signature check below is what actually establishes trust.
        signing_key = jwks_client.get_signing_key_from_jwt(token)

        # 2. Verify signature + registered claims in one shot.
        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=ALLOWED_ALGS,        # <-- kills alg:none & HS/RS confusion
            audience=EXPECTED_AUDIENCE,     # <-- raises if aud != photovault-api
            issuer=AS_ISSUER,               # <-- raises if iss != our AS
            options={
                "require": ["exp", "iat", "iss", "aud", "sub"],
                "verify_signature": True,
                "verify_exp": True,
                "verify_aud": True,
                "verify_iss": True,
            },
        )
        return claims

    except jwt.ExpiredSignatureError:
        raise _unauthorized("token expired")
    except jwt.InvalidAudienceError:
        raise _unauthorized("wrong audience — token not for this API")
    except jwt.InvalidIssuerError:
        raise _unauthorized("wrong issuer")
    except jwt.MissingRequiredClaimError as e:
        raise _unauthorized(f"missing required claim: {e}")
    except jwt.InvalidTokenError as e:
        # Covers bad signature, alg not allowed, malformed token, etc.
        raise _unauthorized(f"invalid token: {e}")


def _unauthorized(detail: str) -> HTTPException:
    # 401 carries a WWW-Authenticate header per RFC 6750 (Bearer usage).
    return HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail=detail,
        headers={"WWW-Authenticate": 'Bearer error="invalid_token"'},
    )
```

**Why `algorithms=["RS256"]` is the single most important line here:** PyJWT looks at the token *header's* `alg` and will happily verify with whatever it says — unless you constrain it. Two classic attacks this closes:

- **`alg: none`** — a token with no signature at all. Without the `algorithms` allow-list, some libraries treat it as "already verified." Pinning to `RS256` makes an unsigned token fail.
- **Algorithm confusion (RS256 → HS256)** — the attacker changes the header to `HS256` and signs the token using your *public* key as if it were an HMAC secret. Since the public key is, well, public, they can forge a valid-looking HMAC. Pinning to `RS256` means an `HS256` token is rejected before its signature is even considered.

---

## Step 4 — Extract the Bearer token and build the scope dependency

Now the reusable pieces: pull the token out of the `Authorization` header, and a dependency **factory** `require_scope(...)` that both authenticates (401) and authorizes (403).

```python
def _bearer_token(request: Request) -> str:
    """Pull the raw JWT out of the Authorization: Bearer <token> header."""
    auth = request.headers.get("Authorization", "")
    scheme, _, token = auth.partition(" ")
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="missing bearer token",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return token


def require_scope(required: str):
    """FastAPI dependency FACTORY. Usage:  Depends(require_scope("photos:read")).

    Returns a dependency that validates the token (401 on failure) and then
    checks the required scope is present (403 on failure). On success it hands
    the route the trusted claims dict.
    """

    def dependency(request: Request) -> dict:
        token = _bearer_token(request)
        claims = validate_token(token)  # raises 401 on any auth failure

        # `scope` is a space-separated string per RFC 6749.
        granted = set(claims.get("scope", "").split())
        if required not in granted:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"insufficient_scope: need '{required}', "
                f"token has [{' '.join(sorted(granted)) or 'none'}]",
                headers={
                    "WWW-Authenticate": (
                        f'Bearer error="insufficient_scope", scope="{required}"'
                    )
                },
            )
        return claims

    return dependency
```

> **Why a factory (a function that returns a function)?** `require_scope("photos:read")` is called *once* at route-definition time and returns the actual dependency callable FastAPI invokes per request. This lets you parameterize the scope per route while keeping all the token logic in one place — no copy-paste validation on every endpoint.

---

## Step 5 — The protected routes

Finally, the endpoints. Note how thin they are: all the security is in the `Depends(...)`. The route body only runs if validation *and* the scope check passed, and it receives the trusted `claims`.

```python
# ---- Fake data store -----------------------------------------------------
PHOTOS: list[dict] = [
    {"id": 1, "title": "Sunset over the bay", "owner": "alice"},
    {"id": 2, "title": "Team offsite 2026", "owner": "alice"},
]


@app.get("/photos")
def list_photos(claims: dict = Depends(require_scope("photos:read"))):
    """Return the caller's photos. Requires a valid token with photos:read."""
    return {
        "caller": {"sub": claims["sub"], "azp": claims.get("azp")},
        "photos": PHOTOS,
    }


@app.post("/photos", status_code=status.HTTP_201_CREATED)
def add_photo(
    photo: dict,
    claims: dict = Depends(require_scope("photos:write")),
):
    """Add a photo. Requires a valid token with photos:write."""
    new = {"id": len(PHOTOS) + 1, "title": photo.get("title", "untitled"),
           "owner": claims["sub"]}
    PHOTOS.append(new)
    return {"created": new, "created_by": claims["sub"]}


@app.get("/health")
def health():
    return {"status": "ok"}
```

That's the complete `resource_server.py` — Steps 2 through 5 concatenated in order form the whole file.

---

## Run It

Open **two terminals**. Terminal 1 runs the AS from Lab 01; Terminal 2 runs this RS.

**Terminal 1 — the Authorization Server (Lab 01):**

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

**Terminal 2 — the Resource Server (this lab):**

```powershell
cd photovault
uvicorn resource_server:app --port 7000 --reload
```

### Grab an access token fast

You can reuse the full browser flow from [[LAB_02_AUTH_CODE_CLIENT]], but for testing the RS a direct token grab is quicker. Once you finish [[LAB_05_CLIENT_CREDENTIALS]], the pipeline client credentials grant is the one-liner way to get a token. For now, use whatever your Lab 01 AS supports to get a token string, then export it:

```powershell
# Paste the access_token value you obtained from the AS:
$TOKEN = "eyJhbGciOiJSUzI1NiIsImtpZCI6..."
```

### Test 1 — valid token + right scope → 200

```powershell
curl.exe -s http://localhost:7000/photos -H "Authorization: Bearer $TOKEN"
```

Expected (a token carrying `photos:read`):

```json
{
  "caller": { "sub": "alice", "azp": "photovault-web" },
  "photos": [
    { "id": 1, "title": "Sunset over the bay", "owner": "alice" },
    { "id": 2, "title": "Team offsite 2026", "owner": "alice" }
  ]
}
```

### Test 2 — no token → 401

```powershell
curl.exe -s -i http://localhost:7000/photos
```

```http
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer
content-type: application/json

{"detail":"missing bearer token"}
```

### Test 3 — garbage / tampered token → 401

```powershell
curl.exe -s -i http://localhost:7000/photos -H "Authorization: Bearer not.a.jwt"
```

```http
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer error="invalid_token"
content-type: application/json

{"detail":"invalid token: Not enough segments"}
```

### Test 4 — valid token, wrong scope → 403

Get a token that only has `photos:read` and try to **write**:

```powershell
curl.exe -s -i -X POST http://localhost:7000/photos `
  -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"New upload\"}'
```

```http
HTTP/1.1 403 Forbidden
www-authenticate: Bearer error="insufficient_scope", scope="photos:write"
content-type: application/json

{"detail":"insufficient_scope: need 'photos:write', token has [openid photos:read profile]"}
```

Three different outcomes — **200 / 401 / 403** — from one validation pipeline. That is a correctly enforcing Resource Server.

---

## What You Learned

- **The RS is the trust boundary.** The AS issues tokens; the RS is where a token is actually *checked*. All of OAuth's security promises are only as strong as this file.
- **Verify the signature before you read any claim.** An unverified JWT is attacker-controlled text. The `kid` is used only to *pick a key*; trust is established solely by the signature check.
- **Pin the algorithm.** `algorithms=["RS256"]` single-handedly defeats `alg:none` and RS256→HS256 confusion — two of the most common JWT exploits.
- **Check `iss`, `aud`, and `exp` — not just the signature.** A validly signed token for a *different* API (`aud`) or from a *different* AS (`iss`) must be rejected. `aud=photovault-api` stops a token minted for another service being replayed here.
- **401 vs 403 are different questions.** 401 = "who are you?" failed; 403 = "you may not do this." Keep them distinct for both security and client UX.
- **Validation is offline and cheap.** Fetch the public JWKS once, cache it, and verify every request locally — no per-request call to the AS. This is why JWTs scale. (Contrast: opaque tokens require introspection, covered in [[../06_TOKENS_DEEP]].)

Full checklist reference: [[../06_TOKENS_DEEP]]. Scope semantics: [[../07_SCOPES_AND_CONSENT]].

---

## Stretch Goals

1. **Manual JWKS (no PyJWKClient).** Replace `PyJWKClient` with your own: fetch `jwks.json`, index keys by `kid`, and build an RSA public key with `jwt.algorithms.RSAAlgorithm.from_jwk(...)`. You'll understand exactly what the helper hid from you.
2. **Prove the attacks fail.** Craft an `alg:none` token (`{"alg":"none"}` header, no signature) and confirm it's rejected. Then forge an `HS256` token signed with the AS's *public key as the HMAC secret* and watch the `RS256` pin reject it.
3. **Add `require_all_scopes([...])`** for routes that need multiple scopes at once, and `require_any_scope([...])` for either-or access. Same factory pattern.
4. **Opaque-token mode.** Add a config flag that, instead of local JWT validation, calls the AS `POST /introspect` (RFC 7662) and enforces on `active: true` + returned `scope`. Compare latency and revocation-freshness against JWT mode — this is the exact tradeoff explored in [[../06_TOKENS_DEEP]].
5. **Leeway and clock skew.** Add `leeway=30` to `jwt.decode` and reason about why a *little* skew tolerance is safe but a large one is dangerous.
6. **Structured audit log.** Log every request as `{ts, sub, azp, scope, path, decision}` so a security reviewer can answer "what did `photovault-pipeline` do yesterday?" — this pays off in [[LAB_05_CLIENT_CREDENTIALS]] where the caller is a machine.
