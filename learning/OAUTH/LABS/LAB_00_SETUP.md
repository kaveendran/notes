# Lab 00 — Environment Setup

> **Goal:** Stand up the three-service PhotoVault sandbox — Authorization Server (`:9000`), Client (`:8000`), Resource Server (`:7000`) — with a pinned Python venv, and learn to decode JWTs *safely* on your own machine.

Related theory: [[../00_CURRICULUM]] · [[../02_ROLES_AND_TOKENS]] · [[../06_TOKENS_DEEP]]
Next lab: [[LAB_01_BUILD_MINI_AS]]

---

## Objective

By the end of this lab you will have:

- A Python **virtual environment** with every dependency **version-pinned** (so your labs behave identically to mine).
- The `photovault/` **folder layout** every later lab writes into.
- Three `uvicorn` servers you can start on **:9000 / :8000 / :7000**, each mapping to one OAuth **role**.
- A **local, offline** way to decode and inspect JWTs — and a clear-eyed understanding of *why you never paste a real token into jwt.io.*

This lab writes no OAuth code yet. It builds the runway. [[LAB_01_BUILD_MINI_AS]] lands the first plane.

---

## Prerequisites

- **Python 3.11+** on your PATH (`python --version`). On Windows the launcher is `py`; on macOS/Linux it's usually `python3`.
- A terminal you're comfortable in. This lab shows **PowerShell** (your default) and **bash/zsh** side by side.
- No Docker needed until [[LAB_08_KEYCLOAK]].
- HTTP fluency: query string vs. body, redirects, `Authorization: Bearer …`. See [[../02_ROLES_AND_TOKENS]].

---

## What You're Building

Three independent web services that together play the four OAuth roles. **You** (in the browser) are the fourth role, the Resource Owner.

```mermaid
flowchart LR
    RO["👤 Resource Owner<br/>you, in the browser"]

    subgraph SANDBOX["PhotoVault sandbox — three uvicorn processes"]
        AS["🔑 auth_server.py<br/>:9000<br/><i>Authorization Server</i>"]
        C["📱 client.py<br/>:8000<br/><i>Client web app</i>"]
        RS["🗄️ resource_server.py<br/>:7000<br/><i>Resource Server / API</i>"]
    end

    RO -->|"browser"| C
    C -->|"redirect to log in"| AS
    C -->|"exchange code for token"| AS
    C -->|"call API with token"| RS
    RS -->|"fetch JWKS to verify signature"| AS

    style RO fill:#fef3c7,stroke:#d97706
    style AS fill:#dcfce7,stroke:#16a34a
    style C fill:#dbeafe,stroke:#2563eb
    style RS fill:#fce7f3,stroke:#db2777
    style SANDBOX fill:#f8fafc,stroke:#94a3b8
```

### Ports → roles, memorize this

| Port | File | OAuth Role | Job |
|---|---|---|---|
| **9000** | `auth_server.py` | **Authorization Server (AS)** | Authenticates the user, mints & signs tokens, publishes JWKS + discovery |
| **8000** | `client.py` | **Client** | The app the user visits; starts flows, holds a session, calls the API |
| **7000** | `resource_server.py` | **Resource Server (RS)** | The protected API; *validates* tokens (never issues them) |

> **Why three separate processes and three ports?** OAuth's whole point is that these roles **don't trust each other implicitly** — they trust *tokens*. Splitting them across ports forces every hop to go over HTTP with a real token, exactly like production. If they shared one process you'd be tempted to peek at each other's memory and learn nothing about the protocol.

---

## Step 1 — Create the project folder + venv

Make a home for the labs and a virtual environment inside it.

**PowerShell (Windows):**

```powershell
mkdir $HOME\oauth-labs\photovault
cd $HOME\oauth-labs
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> If PowerShell refuses with *"running scripts is disabled on this system"*, allow signed local scripts for your user once:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```
> then re-run `Activate.ps1`.

**bash / zsh (macOS / Linux / Git Bash):**

```bash
mkdir -p ~/oauth-labs/photovault
cd ~/oauth-labs
python3 -m venv .venv
source .venv/bin/activate
```

After activation your prompt shows `(.venv)`. Confirm the interpreter is the venv's:

```powershell
python -c "import sys; print(sys.executable)"
```

You should see a path ending in `oauth-labs\.venv\...` (or `.venv/bin/python`). If not, the venv isn't active — activate it again.

---

## Step 2 — Install the pinned dependencies

Create **`requirements.txt`** in `~/oauth-labs`:

```txt
fastapi==0.115.6
uvicorn[standard]==0.34.0
httpx==0.28.1
pyjwt[crypto]==2.10.1
cryptography==44.0.0
python-multipart==0.0.20
itsdangerous==2.2.0
```

Install:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**What each one is for:**

| Package | Why it's here |
|---|---|
| `fastapi` + `uvicorn[standard]` | The ASGI web framework + server for all three apps |
| `httpx` | HTTP client — the Client calls the AS's `/token`; also our CLI tester |
| `pyjwt[crypto]` | Sign (AS) and verify (RS) **RS256** JWTs. The `[crypto]` extra pulls in RSA support |
| `cryptography` | Generates the AS's RSA keypair at startup |
| `python-multipart` | Lets FastAPI read HTML **form POSTs** (login form, `/token` body) |
| `itsdangerous` | Backs Starlette's signed-cookie `SessionMiddleware` in the Client |

> **Why pin exact versions?** OAuth libraries change defaults between releases (e.g., PyJWT tightened `aud`/`iat` validation over time). Pinning means the token your AS signs in Lab 01 verifies byte-for-byte in the RS you build in [[LAB_04_RESOURCE_SERVER]]. Reproducibility beats "latest."

---

## Step 3 — Lay out the `photovault/` folder

Everything you build lives under `photovault/`. Create the skeleton now; later labs fill in each file.

```
oauth-labs/
├── .venv/                    # your virtual environment (not committed)
├── requirements.txt
└── photovault/
    ├── auth_server.py        # :9000  Authorization Server   (LAB_01)
    ├── client.py             # :8000  Client web app          (LAB_02, LAB_03)
    ├── resource_server.py    # :7000  Resource Server / API   (LAB_04)
    └── keys/                 # (optional) persisted RSA keys — see note below
```

Create the empty files so imports and `uvicorn` targets resolve:

**PowerShell:**

```powershell
cd $HOME\oauth-labs\photovault
"" | Set-Content auth_server.py
"" | Set-Content client.py
"" | Set-Content resource_server.py
mkdir keys -Force | Out-Null
```

**bash:**

```bash
cd ~/oauth-labs/photovault
touch auth_server.py client.py resource_server.py
mkdir -p keys
```

> **Note on `keys/`.** In these labs the AS **generates a fresh RSA keypair in memory at startup** (simplest, and forces you to fetch the JWKS dynamically — which is exactly what real clients do). That means every restart mints a new signing key, so **tokens issued before a restart stop verifying** — expected and fine for labs. The `keys/` folder is a placeholder for the stretch goal of persisting the key to disk so restarts don't invalidate live tokens. Until then, `keys/` stays empty.

---

## Step 4 — A "hello" sanity check

Before touching OAuth, prove FastAPI + uvicorn work end to end. Put this **temporary** code in `auth_server.py` (Lab 01 overwrites it):

```python
# photovault/auth_server.py  (temporary sanity check — replaced in LAB_01)
from fastapi import FastAPI

app = FastAPI(title="PhotoVault Auth Server — sanity check")

@app.get("/")
def root():
    return {"service": "auth_server", "port": 9000, "status": "alive"}
```

Run it:

```powershell
cd $HOME\oauth-labs\photovault
uvicorn auth_server:app --port 9000 --reload
```

`auth_server:app` means *"import `app` from the module `auth_server`."* You must run this from inside `photovault/` so the module is importable. `--reload` restarts on file save (great while developing; drop it in production).

In another terminal (activate the venv there too), hit it:

```powershell
curl.exe http://localhost:9000/
```

> On Windows, always use **`curl.exe`** in PowerShell. Bare `curl` is an alias for `Invoke-WebRequest`, which parses flags differently and will trip you up in later labs. macOS/Linux users just type `curl`.

Expected:

```json
{"service":"auth_server","port":9000,"status":"alive"}
```

Also open **http://localhost:9000/docs** — FastAPI's auto-generated Swagger UI. You'll use it constantly to poke endpoints by hand.

Stop the server with **Ctrl+C**.

---

## Step 5 — Run all three servers (three terminals)

Later labs need all three up at once. The pattern is **one terminal per service** (each keeps a live log), venv activated in each.

| Terminal | Command (run from `photovault/`) | Serves |
|---|---|---|
| 1 | `uvicorn auth_server:app --port 9000 --reload` | AS on :9000 |
| 2 | `uvicorn client:app --port 8000 --reload` | Client on :8000 |
| 3 | `uvicorn resource_server:app --port 7000 --reload` | RS on :7000 |

> In this lab only `auth_server.py` has code, so only Terminal 1 will start cleanly — the other two are empty files and uvicorn will error with *"has no attribute 'app'"*. That's expected; you'll fill them in Labs 02 and 04. This step is here so the muscle memory is set.

**PowerShell one-liner to open all three (optional):**

```powershell
$dir = "$HOME\oauth-labs\photovault"
Start-Process powershell -ArgumentList "-NoExit","-Command","cd '$dir'; ..\.venv\Scripts\Activate.ps1; uvicorn auth_server:app --port 9000 --reload"
Start-Process powershell -ArgumentList "-NoExit","-Command","cd '$dir'; ..\.venv\Scripts\Activate.ps1; uvicorn client:app --port 8000 --reload"
Start-Process powershell -ArgumentList "-NoExit","-Command","cd '$dir'; ..\.venv\Scripts\Activate.ps1; uvicorn resource_server:app --port 7000 --reload"
```

> **Port already in use?** Something's squatting on the port. Find and stop it:
> ```powershell
> Get-NetTCPConnection -LocalPort 9000 | Select-Object OwningProcess    # find the PID
> Stop-Process -Id <PID>                                                # then stop it
> ```
> bash: `lsof -i :9000` then `kill <PID>`.

---

## Step 6 — Inspecting tokens (do this locally, not on jwt.io)

A JWT is three base64url chunks joined by dots: `header.payload.signature`. The header and payload are **not encrypted** — just encoded — so anyone can read them. That's exactly why the next warning matters.

> ⚠️ **Never paste a real access token into jwt.io or any web decoder.** A bearer token *is a credential*: whoever holds it can call the API as you until it expires. Pasting it into a third-party site hands that credential to that site's servers (and your clipboard history, and any browser extension watching the page). For learning, jwt.io with a **fake/expired** token is fine. For anything real, **decode locally.** More on token hygiene in [[../06_TOKENS_DEEP]] and [[../09_SECURITY_AND_ATTACKS]].

### Local decode with PyJWT — no verification (just peek)

Save as `photovault/decode.py`. This reads the claims **without** checking the signature — useful for inspecting a token's shape:

```python
# photovault/decode.py — peek at a JWT's header + claims WITHOUT verifying.
# Usage:  python decode.py <token>
import sys, json, jwt

if len(sys.argv) != 2:
    print("usage: python decode.py <jwt>")
    raise SystemExit(1)

token = sys.argv[1]

# Header tells you the algorithm and which key (kid) signed it.
header = jwt.get_unverified_header(token)

# options: skip every check — we only want to READ, not TRUST.
claims = jwt.decode(
    token,
    options={"verify_signature": False, "verify_aud": False, "verify_exp": False},
)

print("HEADER:")
print(json.dumps(header, indent=2))
print("\nCLAIMS:")
print(json.dumps(claims, indent=2, default=str))
```

Try it with a throwaway HS256 token (safe — it's fake and self-generated):

```powershell
$fake = python -c "import jwt; print(jwt.encode({'sub':'demo','scope':'photos:read'}, 'notsecret', algorithm='HS256'))"
python decode.py $fake
```

Expected shape:

```json
HEADER:
{
  "alg": "HS256",
  "typ": "JWT"
}

CLAIMS:
{
  "sub": "demo",
  "scope": "photos:read"
}
```

`verify_signature=False` is a **debug-only** convenience. In [[LAB_04_RESOURCE_SERVER]] you'll do it the real way: fetch the AS's JWKS and *verify* the signature, `aud`, and `exp` before trusting a single claim.

### Inspecting an endpoint with httpx

`httpx` is our scriptable HTTP client (same one the Client uses internally). A quick interactive check:

```powershell
python -c "import httpx; print(httpx.get('http://localhost:9000/').json())"
```

Expected (with the Step 4 server running):

```python
{'service': 'auth_server', 'port': 9000, 'status': 'alive'}
```

You'll lean on `httpx` heavily in [[LAB_01_BUILD_MINI_AS]] to script the `/token` exchange from the command line.

---

## Run It

Full green-path checklist for this lab:

```powershell
# 1. venv is active  → prompt shows (.venv)
python -c "import sys; print(sys.executable)"      # ends in .venv\...

# 2. deps installed
pip show fastapi uvicorn pyjwt cryptography httpx | Select-String "Name|Version"

# 3. sanity server runs (Step 4 code in auth_server.py)
#    Terminal A:
uvicorn auth_server:app --port 9000 --reload

#    Terminal B:
curl.exe http://localhost:9000/
```

**Expected final output** from the `curl.exe` call:

```json
{"service":"auth_server","port":9000,"status":"alive"}
```

And browsing to **http://localhost:9000/docs** shows the Swagger UI with the `GET /` route. If both of those work, your runway is built.

---

## What You Learned

- OAuth's four roles map to three processes here — **AS :9000, Client :8000, RS :7000** — and why keeping them apart teaches the protocol honestly.
- A **pinned venv** makes tokens signed in one lab verify in another; version drift silently breaks JWT validation.
- The `photovault/` layout and the `module:app` convention `uvicorn` expects (and why you run it *from* `photovault/`).
- A JWT's header/payload are **encoded, not encrypted** — hence **never** paste real tokens into web decoders; decode locally with PyJWT instead.
- `verify_signature=False` is for *peeking only*; real validation (JWKS + `aud` + `exp`) comes in [[LAB_04_RESOURCE_SERVER]].

---

## Stretch Goals

1. **Persist the RSA key** to `keys/` so AS restarts don't invalidate live tokens (peek ahead — you'll fully appreciate this after [[LAB_01_BUILD_MINI_AS]]). Write the private key as PEM on first run, load it if present.
2. **Makefile / `tasks.ps1`** with `up-as`, `up-client`, `up-rs` targets so you stop retyping uvicorn commands.
3. **`.env` + pydantic-settings** to centralize ports and URLs instead of hardcoding `localhost:9000` in every file.
4. Add a `pretty-decode` mode to `decode.py` that also prints `exp`/`iat` as human-readable local times (`datetime.fromtimestamp`).
5. Verify determinism: `pip freeze > frozen.txt` and diff it against `requirements.txt` to see the full transitive dependency tree that got pinned.
