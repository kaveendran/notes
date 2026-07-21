# The Other Grant Types — When Code Flow Doesn't Fit

> **Why this exists:** [[03_AUTHORIZATION_CODE_FLOW]] plus [[04_PKCE]] is the answer *most* of the time — a human is present, a browser is available, and you want the strongest flow. But real systems have gaps that don't fit that shape: a cron job with no human, a smart TV with no keyboard, an access token that just expired at 3am. Each of the grants below exists to plug one specific gap. This note is a tour of those gaps — what each grant is *for*, the literal HTTP on the wire, and (for two of them) why they're graveyards you should recognize but never dig into.

We'll keep using **PhotoVault**: an app that stores your photos. The Authorization Server (AS) is `http://localhost:9000`, the client (PhotoVault web app) is `http://localhost:8000`, and the Resource Server / API (RS) is `http://localhost:7000`.

---

## Client Credentials — no human in the loop

**Use when:** one service needs to call another service and there is *no user*. A nightly job that re-encodes thumbnails, a billing worker that tallies storage, a Prometheus exporter scraping usage — none of these act "on behalf of Alice." They act as *themselves*.

The client authenticates with **its own credentials** and gets a token representing a **service account**, not a person. There is no `/authorize` step, no redirect, no consent screen — because there's no human to redirect or ask. The confidential client talks straight to the token endpoint over the back channel.

```mermaid
sequenceDiagram
    autonumber
    participant SVC as "PhotoVault Thumbnailer<br/>(confidential client)"
    participant AS as "Authorization Server<br/>localhost:9000"
    participant RS as "PhotoVault API<br/>localhost:7000"

    Note over SVC,AS: No user, no browser, no redirect
    SVC->>AS: POST /token<br/>grant_type=client_credentials<br/>client_id + client_secret<br/>scope=thumbnails:write
    AS->>AS: Authenticate the client itself
    AS-->>SVC: access_token (JWT)<br/>NO refresh_token
    SVC->>RS: POST /photos/42/thumbnail<br/>Authorization: Bearer eyJ...
    RS->>RS: Validate token, check scope
    RS-->>SVC: 200 OK
```

The literal exchange:

```http
POST /token HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=photovault-thumbnailer
&client_secret=s3cr3t-machine-key
&scope=thumbnails:write
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "thumbnails:write"
}
```

**Read the claims carefully — this is the part people get wrong.** In the resulting JWT:

- **`sub`** is the *service account's* identifier — a machine principal the AS created for this client, **not** a human user ID. Your API's audit log should treat this as "the thumbnailer did X," never "some user did X."
- **`azp`** (authorized party) identifies *which client* obtained the token. With client credentials `sub` and `azp` often point at the same service account, but `azp` is the reliable "who called me" field you log for every automated action.

**No refresh token is issued** — and that's deliberate. A refresh token exists to avoid re-prompting a *human*. There's no human here, so when the 5-minute access token expires the service simply asks for another one with the same credentials. Cache the token in memory and re-fetch ~60s before `expires_in` elapses; never store a machine token to disk.

**Only confidential clients may use this grant.** The client's identity *is* its secret — a public client (SPA, mobile app) can't keep a secret, so it has nothing to authenticate as. Prefer signed **client JWT assertions** (private-key-signed) over static shared secrets in production: rotating a key file beats coordinating a secret change across every deployment.

→ Build it: [[LABS/LAB_05_CLIENT_CREDENTIALS]].

---

## Device Authorization Grant — the device has no browser (RFC 8628)

**Use when:** the thing that needs a token can't render a login page. A smart TV with a 10-foot UI and a remote control. A CLI tool in a headless SSH session. An IoT camera. Typing your password into a TV remote is miserable and typing it into a CLI is an anti-pattern (that's ROPC — see below). RFC 8628 solves this by **splitting the flow across two devices**: the input-poor device gets a short code, and you finish the login on your phone or laptop where a real browser lives.

Concretely: the device asks the AS for a `device_code` (its own secret handle) and a short human-friendly `user_code`. It shows you the `user_code` and a `verification_uri`. You open that URL on any browser, log in, type the code, consent. Meanwhile the device **polls** the token endpoint until the AS says "the human approved."

```mermaid
sequenceDiagram
    autonumber
    participant DEV as "PhotoVault CLI / TV<br/>(no browser)"
    participant AS as "Authorization Server<br/>localhost:9000"
    participant USER as "You, on your phone<br/>(a real browser)"

    DEV->>AS: POST /device_authorization<br/>client_id + scope=photos:read
    AS-->>DEV: device_code, user_code=WDJB-MJHT<br/>verification_uri, expires_in, interval=5
    DEV->>USER: "Go to localhost:9000/device<br/>and enter WDJB-MJHT"

    loop poll every 'interval' seconds
        DEV->>AS: POST /token<br/>grant_type=...device_code<br/>device_code=...
        AS-->>DEV: error=authorization_pending
    end

    USER->>AS: Opens verification_uri,<br/>logs in, enters code, consents
    AS->>AS: Bind device_code to the approval

    DEV->>AS: POST /token (next poll)
    AS-->>DEV: access_token + refresh_token
```

Step 1 — the device kicks things off:

```http
POST /device_authorization HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded

client_id=photovault-cli&scope=photos:read offline_access
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "device_code": "GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS",
  "user_code": "WDJB-MJHT",
  "verification_uri": "http://localhost:9000/device",
  "verification_uri_complete": "http://localhost:9000/device?user_code=WDJB-MJHT",
  "expires_in": 1800,
  "interval": 5
}
```

The device then displays *"Visit `localhost:9000/device` and enter `WDJB-MJHT`"* — or, better, renders a QR code pointing at `verification_uri_complete` so you don't type anything.

Step 4 — the device polls with a **different** grant type. Note the URN; it is verbatim and must not be abbreviated:

```http
POST /token HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:device_code
&device_code=GmRhmhcxhwAzkoEqiMEg_DnyEysNkuNhszIySk9eS
&client_id=photovault-cli
```

The poll response is a small state machine, and handling all three cases is the whole game:

```http
HTTP/1.1 400 Bad Request     ← human hasn't finished yet; keep polling
{ "error": "authorization_pending" }

HTTP/1.1 400 Bad Request     ← you're polling too fast; add 5s to interval
{ "error": "slow_down" }

HTTP/1.1 200 OK              ← human approved; you're done
{
  "access_token": "eyJ...",
  "refresh_token": "def...",
  "token_type": "Bearer",
  "expires_in": 300
}
```

> **The polling contract is a hard rule, not a suggestion.** Respect `interval` (start at 5s). On `slow_down`, permanently increase your interval by 5s — the AS is rate-limiting you and will keep rejecting fast polls. Stop when `expires_in` (30 min here) elapses; the `device_code` is then dead and you restart. Other terminal errors: `access_denied` (user said no) and `expired_token` (they waited too long).

**Why is the flow split like this?** Because the `device_code` never touches the browser and the `user_code` is short enough to type but too short to brute-force within its lifetime. The device proves *it* started the flow (via `device_code`); the human proves *they* approved it (via `user_code` in a trusted browser). Neither half is useful alone.

→ Build it: [[LABS/LAB_06_DEVICE_FLOW]].

---

## Refresh Token grant — a new access token without re-login

**Use when:** an access token expired but you don't want to drag the user back through login. Access tokens are deliberately short-lived (minutes) so a leaked one is useless fast. The **refresh token** is the longer-lived credential that buys new access tokens silently — it's the reason "Login with X" doesn't ask you to re-authenticate every five minutes.

A refresh token isn't a *flow* of its own; it's a grant you run *after* some flow (auth code, device) already handed you one.

```mermaid
sequenceDiagram
    autonumber
    participant C as "PhotoVault app<br/>localhost:8000"
    participant AS as "Authorization Server<br/>localhost:9000"
    participant RS as "PhotoVault API<br/>localhost:7000"

    Note over C,RS: Access token has expired
    C->>RS: GET /photos<br/>Authorization: Bearer (expired)
    RS-->>C: 401 Unauthorized
    C->>AS: POST /token<br/>grant_type=refresh_token<br/>refresh_token=RT_old
    AS->>AS: Validate RT_old:<br/>not expired, not revoked,<br/>bound to this client
    AS->>AS: ROTATE: invalidate RT_old,<br/>mint RT_new
    AS-->>C: new access_token + RT_new
    C->>RS: GET /photos<br/>Authorization: Bearer (new)
    RS-->>C: 200 OK
```

The exchange:

```http
POST /token HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=eyJ...RT_old
&client_id=photovault-web
&client_secret=<secret>            ← confidential clients only
&scope=photos:read                 ← optional: may down-scope, never up-scope
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "access_token": "eyJ...NEW",
  "refresh_token": "eyJ...RT_new",   ← the OLD one is now dead (rotation)
  "token_type": "Bearer",
  "expires_in": 300
}
```

### Rotation and reuse detection — the important part

A refresh token is a bearer credential that lives for days or weeks. If it leaks, an attacker can mint access tokens indefinitely. **Refresh token rotation** shrinks that window: every time you redeem a refresh token, the AS invalidates it and issues a brand-new one. Old tokens die on first use.

That single rule enables **reuse detection**, the real payoff:

```mermaid
flowchart TD
    A["Client redeems refresh token RT_old"] --> B{"Has RT_old<br/>already been used?"}
    B -->|"No — first use"| C["Rotate: kill RT_old, issue RT_new"]
    C --> D["Return new access + refresh tokens"]
    B -->|"Yes — SEEN BEFORE"| E["🚨 Two parties hold the same RT<br/>= one is a thief"]
    E --> F["Revoke the ENTIRE token family<br/>Force full re-login"]

    style E fill:#fee2e2,stroke:#dc2626
    style F fill:#fee2e2,stroke:#dc2626
```

If a refresh token is ever presented *twice*, the AS knows something is wrong: the legitimate client already swapped it for `RT_new`, so a second presentation of `RT_old` means the token was stolen and *someone* is racing the real client. The correct response is nuclear — revoke the whole chain of tokens descended from that original grant and force a fresh login. The thief and the victim both get logged out; only re-authentication (which the thief can't do) restores access.

**`offline_access` scope** controls whether you even *get* a refresh token that survives the user leaving. Request `offline_access` when your app needs to act while the user is away — a mobile app doing background photo sync at 3am. Without it, many AS implementations issue refresh tokens that only work while the user's session is live; with it, you get a long-lived, database-backed, revocable token designed for offline use.

→ Build rotation, introspection, and revocation: [[LABS/LAB_07_REFRESH_AND_REVOKE]]. Token internals: [[06_TOKENS_DEEP]].

---

## Implicit flow — deprecated, know it to avoid it

**What it was for:** SPAs, back when browsers couldn't safely do a server-side code exchange and CORS on the token endpoint was rare. The implicit flow skipped the authorization *code* entirely: the AS put the **access token directly in the redirect URL fragment**.

```http
GET /authorize?response_type=token          ← 'token', not 'code'
  &client_id=photovault-web
  &redirect_uri=http://localhost:8000/callback
  &scope=photos:read HTTP/1.1
```

```http
HTTP/1.1 302 Found
Location: http://localhost:8000/callback#access_token=eyJ...&token_type=Bearer&expires_in=3600
```

**Why it's dangerous:**

- **The token lands in the URL.** Fragments leak into browser history, `Referer` headers, proxy and server access logs, and anything reading `window.location`. A token in a log is a token in the wrong hands.
- **No exchange step, so no proof of possession.** With auth code, an intercepted code is useless without the second round-trip (and PKCE verifier). Implicit hands over the live token in one hop — intercept the redirect, own the account.
- **No refresh token** (issuing one in a URL would be even worse), so apps re-ran the flow constantly, exposing a fresh token in the URL each time.

The fix is [[04_PKCE]]: modern browsers *can* do the code exchange, and PKCE makes it safe for a public client with no secret. **RFC 9700 (Security BCP)** deprecates implicit; **OAuth 2.1 removes it from the spec entirely.** If you see `response_type=token` in a codebase, that's the migration target:

```
response_type=token     →     response_type=code
                              + code_challenge
                              + code_challenge_method=S256
```

---

## ROPC / Password grant — the anti-pattern

**What it does:** the client collects the user's **actual username and password** and posts them to the token endpoint.

```http
POST /token HTTP/1.1
Host: localhost:9000
Content-Type: application/x-www-form-urlencoded

grant_type=password
&username=alice
&password=hunter2
&client_id=photovault-web
&scope=photos:read
```

**Why this defeats the entire point of OAuth:**

- **The client sees the raw password.** OAuth exists precisely so an app *never* touches your credentials — ROPC hands them right back. Now every client is as sensitive as the AS itself.
- **No federation.** You can't "Login with Google" through ROPC — there's no browser hop to Google. You've locked yourself out of every external IdP.
- **No MFA, no risk-based auth, no consent.** All of that lives in the browser login page ROPC skips. The AS can't step up to a second factor because there's no interactive channel.
- **It normalizes phishing.** Once users are trained to type their real password into random apps, a fake app harvesting credentials looks identical to a real one.

**The only defensible use:** a short, bounded migration off a legacy system where the app already holds passwords (or a trusted first-party app in a walled garden). Enable it, migrate, then turn `grant_type=password` **off** immediately. OAuth 2.1 omits ROPC entirely.

---

## Which grant do I use?

```mermaid
flowchart TD
    START["I need an access token"] --> HUMAN{"Is a human<br/>present and acting?"}

    HUMAN -->|"No — service-to-service"| CC["Client Credentials<br/>token sub = service account"]
    HUMAN -->|"Yes"| BROWSER{"Can the device show<br/>a real browser?"}

    BROWSER -->|"No — TV, CLI, IoT"| DEVICE["Device Authorization Grant<br/>RFC 8628, poll /token"]
    BROWSER -->|"Yes"| CONF{"Can the client keep<br/>a secret? (has a backend)"}

    CONF -->|"Yes — confidential"| CODE["Authorization Code<br/>+ PKCE (defense in depth)"]
    CONF -->|"No — SPA / mobile"| PKCE["Authorization Code + PKCE<br/>(mandatory here)"]

    CODE --> REFRESH["Access token expired?<br/>→ Refresh Token grant"]
    PKCE --> REFRESH
    DEVICE --> REFRESH

    NEVER1["Implicit"] -.->|"deprecated → use PKCE"| PKCE
    NEVER2["ROPC / password"] -.->|"anti-pattern → use Auth Code"| CODE

    style CC fill:#dbeafe,stroke:#2563eb
    style DEVICE fill:#fef3c7,stroke:#d97706
    style CODE fill:#dcfce7,stroke:#16a34a
    style PKCE fill:#dcfce7,stroke:#16a34a
    style REFRESH fill:#e9d5ff,stroke:#7c3aed
    style NEVER1 fill:#fee2e2,stroke:#dc2626
    style NEVER2 fill:#fee2e2,stroke:#dc2626
```

The decision collapses to three questions: **Is a human acting?** No → client credentials. Yes but **no browser?** → device code. Yes with a browser → **authorization code + PKCE**, then **refresh** to keep it alive. Implicit and ROPC are never the answer in new code.

---

## Comparison table

| Grant | User present? | Client type | Token delivery | Use case |
|---|---|---|---|---|
| Authorization Code + PKCE | Yes | Any (PKCE mandatory for public) | Redirect callback → back-channel exchange | Standard user login, SPA, mobile |
| Client Credentials | **No** | Confidential only | Direct token response | M2M, cron jobs, service accounts |
| Device Authorization | Yes (on a *second* device) | Any | Poll `/token` after approval | Smart TV, CLI, IoT, headless |
| Refresh Token | Not at redemption time | Any that was issued one | Direct token response | Silent renewal, background sync |
| Implicit | Yes | Public | **In URL fragment** | **Deprecated — use PKCE** |
| ROPC / Password | Yes | Any | Direct token response | **Anti-pattern — legacy migration only** |

---

## Check Your Understanding

1. PhotoVault's nightly thumbnail worker needs to call the API with no human involved. Which grant do you pick, what does the token's `sub` represent, and why does the AS refuse to give the worker a refresh token?
2. A user is setting up the PhotoVault app on a smart TV. Walk through why the device flow splits work across two devices, and explain what `device_code` vs `user_code` each prove. What must your polling loop do when it gets `slow_down`?
3. Your logs show the same refresh token being redeemed twice, five seconds apart, from two different IPs. What has almost certainly happened, and what is the correct server-side response — and why does it log *both* the attacker and the legitimate user out?
4. A teammate's SPA uses `response_type=token` and reads the access token from `window.location.hash`. List three concrete ways that token can leak, and describe exactly what you change to migrate it to a safe flow.
5. A vendor integration proposes sending PhotoVault users' usernames and passwords directly to your `/token` endpoint with `grant_type=password`. Give three reasons this defeats OAuth's purpose, and name the *only* situation where you'd temporarily allow it.
