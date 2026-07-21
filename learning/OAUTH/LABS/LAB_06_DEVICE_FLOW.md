# Lab 06 — Device Authorization Flow

> **Goal:** Log a browserless device (a CLI, smart TV, or IoT box) into PhotoVault by having it print a short code that a human types into a phone or laptop — the **Device Authorization Grant** (RFC 8628). You will add the AS endpoints, build a real polling CLI, and watch tokens land in the terminal after you approve in a browser.

---

## Objective

Some clients simply **cannot** run the Authorization Code flow. A smart TV has no keyboard for typing a Google password. `gh auth login` runs in a terminal with no way to safely open a browser and receive a redirect. A headless Raspberry Pi has no browser at all.

The Device Authorization Grant solves this by **splitting the flow across two devices**:

- The **device** (no good input, no browser) talks only to the AS over the back channel and *polls*.
- The **human** approves on a **second, capable device** (their phone/laptop) by visiting a URL and typing a short `user_code`.

By the end of this lab you will:

- Add `POST /device_authorization` to the PhotoVault AS, returning a `device_code` + a human-friendly `user_code`.
- Add a `GET/POST /device` verification page where Alice enters the code and approves.
- Extend `POST /token` to handle `grant_type=urn:ietf:params:oauth:grant-type:device_code`, returning `authorization_pending`, honoring `interval` with `slow_down`, and finally issuing tokens.
- Build `device_login.py` — a CLI that requests a code, tells the user where to go, and **polls** until it receives tokens.

---

## Prerequisites

- Finished [[LAB_01_BUILD_MINI_AS]] — you have `photovault/auth_server.py` running on `:9000` with `POST /token`, RS256 JWT signing, and the in-memory `AUTH_CODES` / `REFRESH_TOKENS` dicts.
- Read [[../05_OTHER_GRANTS]] (the "device code" section) for the theory this lab makes concrete.
- Python env from [[LAB_00_SETUP]]: `fastapi`, `uvicorn`, `httpx`, `pyjwt`, `cryptography`.

```
photovault/
  auth_server.py      # from Lab 01 — we ADD to it here
  device_login.py     # NEW — the CLI client we build in this lab
  keys/               # RS256 keypair from Lab 01 (private.pem / public.pem)
```

---

## What You're Building

```mermaid
flowchart LR
    subgraph DEVICE["📺 Device - no browser"]
        CLI["device_login.py<br/>polls /token"]
    end
    subgraph HUMAN["📱 Second device - has browser"]
        BROWSER["Alice visits<br/>/device and approves"]
    end
    subgraph AS["🔑 PhotoVault AS :9000"]
        DA["POST /device_authorization"]
        DEV["GET/POST /device"]
        TOK["POST /token<br/>grant_type=device_code"]
    end

    CLI -->|"1 . request device_code + user_code"| DA
    CLI -.->|"2 . poll every interval s"| TOK
    BROWSER -->|"3 . enter user_code, approve"| DEV
    TOK -->|"4 . tokens once approved"| CLI

    style DEVICE fill:#dbeafe,stroke:#2563eb
    style HUMAN fill:#fef3c7,stroke:#d97706
    style AS fill:#dcfce7,stroke:#16a34a
```

The key insight: the `device_code` is the **secret** the device holds and polls with; the `user_code` is the **short, typo-resistant** string the human transcribes. They are linked server-side by a shared record.

---

## Step 1 — Model the device-code store

Add this near your other in-memory stores in `auth_server.py`. Each pending authorization is one record keyed by `device_code`.

```python
# auth_server.py  — ADD near AUTH_CODES / REFRESH_TOKENS

import secrets
import string
import time

# device_code -> record
#   { user_code, client_id, scope, status, sub, issued_at, expires_at,
#     interval, last_polled_at }
# status transitions: "pending" -> "approved" | "denied"; also "expired"
DEVICE_CODES: dict[str, dict] = {}

# user_code -> device_code   (reverse lookup for the /device page)
USER_CODE_INDEX: dict[str, str] = {}

DEVICE_CODE_TTL = 600      # seconds the codes stay valid (RFC: expires_in)
DEVICE_POLL_INTERVAL = 5   # seconds the client must wait between polls

# Unambiguous alphabet: no 0/O, 1/I/L to keep the code easy to read aloud.
_USER_CODE_ALPHABET = "BCDFGHJKLMNPQRSTVWXZ23456789"


def _make_user_code() -> str:
    """Return a human-friendly code like 'WDJB-MJHT'."""
    raw = "".join(secrets.choice(_USER_CODE_ALPHABET) for _ in range(8))
    return f"{raw[:4]}-{raw[4:]}"
```

> **Why two codes?** The `device_code` is a long, high-entropy secret only the device ever sees — safe to poll with. The `user_code` is short *because a human must retype it*; its low entropy is acceptable because it is only usable for a few minutes and is rate-limited on the `/device` page.

---

## Step 2 — `POST /device_authorization`

This is the device's first call. It authenticates only its `client_id` (our `photovault-tv` is a **public** client, so no secret) and mints the paired codes.

```python
# auth_server.py  — ADD a new endpoint

from fastapi import Form, Request
from fastapi.responses import JSONResponse

DEVICE_CLIENTS = {"photovault-tv"}  # public device clients


@app.post("/device_authorization")
async def device_authorization(
    client_id: str = Form(...),
    scope: str = Form("photos:read"),
):
    if client_id not in DEVICE_CLIENTS:
        return JSONResponse(
            status_code=400,
            content={"error": "invalid_client"},
        )

    device_code = secrets.token_urlsafe(32)
    user_code = _make_user_code()
    now = time.time()

    DEVICE_CODES[device_code] = {
        "user_code": user_code,
        "client_id": client_id,
        "scope": scope,
        "status": "pending",
        "sub": None,
        "issued_at": now,
        "expires_at": now + DEVICE_CODE_TTL,
        "interval": DEVICE_POLL_INTERVAL,
        "last_polled_at": 0.0,
    }
    USER_CODE_INDEX[user_code] = device_code

    base = "http://localhost:9000"
    return {
        "device_code": device_code,
        "user_code": user_code,
        "verification_uri": f"{base}/device",
        # verification_uri_complete lets QR codes / smart TVs pre-fill the code
        "verification_uri_complete": f"{base}/device?user_code={user_code}",
        "expires_in": DEVICE_CODE_TTL,
        "interval": DEVICE_POLL_INTERVAL,
    }
```

---

## Step 3 — The `/device` verification page (human side)

`GET /device` shows a form (optionally pre-filled from `verification_uri_complete`). `POST /device` authenticates Alice, looks up the code, and flips the record to `approved`. To keep the lab focused, we authenticate with a simple username/password form; in production this is your full login + consent screen.

```python
# auth_server.py  — ADD the human-facing verification page

from fastapi.responses import HTMLResponse

# Reuse the user store from Lab 01. Shown here for completeness.
USERS = {"alice": {"password": "password123", "sub": "user-alice-001"}}


def _device_page(user_code: str = "", message: str = "") -> str:
    banner = f'<p style="color:#b91c1c">{message}</p>' if message else ""
    return f"""
    <!doctype html><html><body style="font-family:sans-serif;max-width:28rem;margin:3rem auto">
      <h2>PhotoVault — Device Login</h2>
      {banner}
      <form method="post" action="/device">
        <p><label>Code<br><input name="user_code" value="{user_code}"
             style="font-size:1.4rem;letter-spacing:.2em" autofocus></label></p>
        <p><label>Username<br><input name="username" value="alice"></label></p>
        <p><label>Password<br><input name="password" type="password"></label></p>
        <button type="submit" name="action" value="approve">Approve</button>
        <button type="submit" name="action" value="deny">Deny</button>
      </form>
    </body></html>
    """


@app.get("/device", response_class=HTMLResponse)
async def device_page(user_code: str = ""):
    return _device_page(user_code=user_code)


@app.post("/device", response_class=HTMLResponse)
async def device_verify(
    user_code: str = Form(...),
    username: str = Form(...),
    password: str = Form(...),
    action: str = Form("approve"),
):
    user_code = user_code.strip().upper()
    device_code = USER_CODE_INDEX.get(user_code)
    if not device_code:
        return _device_page(user_code, "Unknown or expired code.")

    record = DEVICE_CODES[device_code]
    if time.time() > record["expires_at"]:
        record["status"] = "expired"
        return _device_page("", "This code has expired. Start again on your device.")

    user = USERS.get(username)
    if not user or user["password"] != password:
        return _device_page(user_code, "Bad username or password.")

    if action == "deny":
        record["status"] = "denied"
        return HTMLResponse("<p>Access denied. You can close this window.</p>")

    # Approve: bind this authorization to the authenticated user.
    record["status"] = "approved"
    record["sub"] = user["sub"]
    return HTMLResponse(
        "<p>✅ Approved! Return to your device — it will sign in automatically.</p>"
    )
```

---

## Step 4 — Extend `POST /token` for the device-code grant

This is where the polling contract lives. The device calls `/token` repeatedly with its `device_code`. We return standardized errors until approval, then issue tokens.

The four states the device must handle:

| AS returns | HTTP | Meaning for the device |
|---|---|---|
| `authorization_pending` | 400 | User hasn't approved yet — keep polling. |
| `slow_down` | 400 | You polled too fast — add 5s to your interval. |
| `access_denied` | 400 | User clicked Deny — stop, tell the user. |
| `expired_token` | 400 | The code timed out — stop, restart the flow. |
| *(tokens)* | 200 | Approved — you're in. |

```python
# auth_server.py  — ADD this branch to your existing /token endpoint.
# If your Lab 01 /token is one function, add an `elif` for this grant_type.

DEVICE_GRANT = "urn:ietf:params:oauth:grant-type:device_code"


def _token_error(error: str, status: int = 400):
    return JSONResponse(status_code=status, content={"error": error})


async def handle_device_code_grant(device_code: str, client_id: str):
    record = DEVICE_CODES.get(device_code)
    if record is None or record["client_id"] != client_id:
        return _token_error("invalid_grant")

    now = time.time()

    # Expiry check first.
    if now > record["expires_at"]:
        record["status"] = "expired"
        return _token_error("expired_token")

    # Rate limiting: the device must wait at least `interval` seconds.
    if now - record["last_polled_at"] < record["interval"]:
        record["last_polled_at"] = now
        return _token_error("slow_down")
    record["last_polled_at"] = now

    if record["status"] == "denied":
        return _token_error("access_denied")

    if record["status"] != "approved":
        return _token_error("authorization_pending")

    # Approved — issue tokens, then consume the device_code (single use).
    access_token = issue_access_token(sub=record["sub"], scope=record["scope"],
                                      client_id=client_id)
    refresh_token = issue_refresh_token(sub=record["sub"], scope=record["scope"],
                                        client_id=client_id)

    USER_CODE_INDEX.pop(record["user_code"], None)
    DEVICE_CODES.pop(device_code, None)

    return {
        "access_token": access_token,
        "token_type": "Bearer",
        "expires_in": 900,
        "refresh_token": refresh_token,
        "scope": record["scope"],
    }
```

Wire it into the token endpoint:

```python
# auth_server.py  — inside your /token route dispatcher

@app.post("/token")
async def token(request: Request):
    form = await request.form()
    grant_type = form.get("grant_type")

    if grant_type == DEVICE_GRANT:
        return await handle_device_code_grant(
            device_code=form.get("device_code", ""),
            client_id=form.get("client_id", ""),
        )

    # ... your existing authorization_code / client_credentials branches ...
    return _token_error("unsupported_grant_type")
```

> `issue_access_token` and `issue_refresh_token` are your Lab 01 helpers that sign an RS256 JWT and mint an opaque refresh token. If yours have different names, substitute them here — the device grant just calls the same issuing code every other grant uses.

---

## Step 5 — The polling CLI (`device_login.py`)

Now the device side. This is deliberately close to what `gh auth login` and `az login --use-device-code` actually do.

```python
# photovault/device_login.py
"""PhotoVault device-flow CLI. Run:  python device_login.py"""
import sys
import time
import httpx

AS = "http://localhost:9000"
CLIENT_ID = "photovault-tv"
SCOPE = "photos:read"


def request_device_code() -> dict:
    resp = httpx.post(
        f"{AS}/device_authorization",
        data={"client_id": CLIENT_ID, "scope": SCOPE},
    )
    resp.raise_for_status()
    return resp.json()


def poll_for_token(device_code: str, interval: int) -> dict:
    """Poll /token until we get tokens, an error, or a timeout."""
    while True:
        time.sleep(interval)
        resp = httpx.post(
            f"{AS}/token",
            data={
                "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
                "device_code": device_code,
                "client_id": CLIENT_ID,
            },
        )
        if resp.status_code == 200:
            return resp.json()

        error = resp.json().get("error", "unknown_error")
        if error == "authorization_pending":
            continue                      # keep waiting
        if error == "slow_down":
            interval += 5                 # back off, as the spec instructs
            print(f"  (slowing down — polling every {interval}s)")
            continue
        if error == "access_denied":
            sys.exit("❌ You denied the request on the other device.")
        if error == "expired_token":
            sys.exit("⌛ The code expired. Run the command again.")
        sys.exit(f"❌ Unexpected error: {error}")


def main():
    print("Requesting device code from PhotoVault...\n")
    da = request_device_code()

    print("=" * 48)
    print("  To sign in, on any phone or computer open:")
    print(f"    {da['verification_uri']}")
    print(f"  and enter the code:  {da['user_code']}")
    print()
    print("  (Or open directly:)")
    print(f"    {da['verification_uri_complete']}")
    print("=" * 48)
    print("\nWaiting for you to approve...")

    tokens = poll_for_token(da["device_code"], da["interval"])
    print("\n✅ Signed in! Received tokens:")
    print(f"  access_token:  {tokens['access_token'][:40]}...")
    print(f"  refresh_token: {tokens['refresh_token'][:24]}...")
    print(f"  scope:         {tokens['scope']}")
    print(f"  expires_in:    {tokens['expires_in']}s")


if __name__ == "__main__":
    main()
```

---

## Run It

Two terminals.

**Terminal 1 — the AS:**

```powershell
cd photovault
uvicorn auth_server:app --port 9000 --reload
```

**Terminal 2 — the device:**

```powershell
cd photovault
python device_login.py
```

You'll see:

```
========================================
  To sign in, on any phone or computer open:
    http://localhost:9000/device
  and enter the code:  WDJB-MJHT

  (Or open directly:)
    http://localhost:9000/device?user_code=WDJB-MJHT
========================================

Waiting for you to approve...
```

Now **approve** (this is the human on the second device):

1. Open `http://localhost:9000/device` in your browser (or the `verification_uri_complete` to pre-fill the code).
2. Confirm the code is `WDJB-MJHT`, keep username `alice`, type password `password123`.
3. Click **Approve**. The page confirms "✅ Approved!".

Flip back to Terminal 2 — within a few seconds (one poll interval) the CLI prints:

```
✅ Signed in! Received tokens:
  access_token:  eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
  refresh_token: r_9fK2q...
  scope:         photos:read
  expires_in:    900s
```

**Try the failure paths too:** click **Deny** and watch the CLI exit with "You denied the request." Or just wait 10 minutes without approving and see `expired_token`.

### The full flow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as "👤 Alice (phone)"
    participant CLI as "📺 device_login.py"
    participant AS as "🔑 PhotoVault AS :9000"

    CLI->>AS: "POST /device_authorization<br/>client_id=photovault-tv"
    AS-->>CLI: "device_code, user_code=WDJB-MJHT,<br/>verification_uri, interval=5, expires_in=600"
    Note over CLI: "Prints: go to /device<br/>and enter WDJB-MJHT"

    loop "every interval seconds"
        CLI->>AS: "POST /token grant_type=device_code<br/>device_code=..."
        AS-->>CLI: "400 authorization_pending"
    end

    Alice->>AS: "GET /device"
    AS-->>Alice: "code entry + login form"
    Alice->>AS: "POST /device user_code=WDJB-MJHT<br/>alice / password123 / approve"
    AS-->>Alice: "✅ Approved — return to device"
    Note over AS: "record.status = approved<br/>record.sub = alice"

    CLI->>AS: "POST /token (next poll)"
    AS-->>CLI: "200 access_token + refresh_token"
    Note over CLI: "device_code consumed<br/>(single use)"
```

---

## What You Learned

- **Two-device split.** The Device Grant exists precisely because the polling device can't render a browser or receive a redirect. Authorization happens on a *different*, capable device and is correlated server-side.
- **Two codes, two jobs.** `device_code` = long secret for polling; `user_code` = short, typo-resistant string for a human to transcribe (unambiguous alphabet, hyphenated).
- **Polling is a protocol, not a hack.** `authorization_pending`, `slow_down`, `access_denied`, and `expired_token` are the four standardized answers, and a good client handles all four — including backing off its interval on `slow_down`.
- **Single use + expiry.** The `device_code` is consumed on success and has a short TTL, limiting the window an intercepted code is useful.
- **This is everywhere.** `gh auth login`, `az login --use-device-code`, `docker login` on some setups, and every "enter this code on your TV" screen (YouTube, Netflix, Disney+) are this exact RFC 8628 flow.

---

## Stretch Goals

1. **Add `verification_uri_complete` QR support.** Encode the complete URI as a QR code in the CLI (e.g. via `qrcode`) so a phone can scan instead of type — exactly how smart TVs do it.
2. **Enforce a per-`user_code` attempt limit** on `POST /device` (e.g. 5 wrong passwords → invalidate the record). Short user codes need brute-force protection.
3. **Add real consent.** Split the `/device` page into login → then a scope-consent screen listing `photos:read`, and only approve after Alice ticks the box. Cross-check with [[../07_SCOPES_AND_CONSENT]].
4. **Issue an `id_token`** alongside the access token when `scope` includes `openid`, then verify it in the CLI. This is what "Sign in on your TV with Google" returns — see [[../08_OIDC]].
5. **Persist `DEVICE_CODES`** to Redis with a TTL instead of an in-memory dict, so expiry is enforced by the store and the AS can scale horizontally. Continue to [[LAB_07_REFRESH_AND_REVOKE]] for what happens to those refresh tokens next.

---

**Next:** [[LAB_07_REFRESH_AND_REVOKE]] — managing the refresh token you just received: rotation, introspection, revocation, and detecting theft. See also [[../05_OTHER_GRANTS]] and [[../06_TOKENS_DEEP]].
