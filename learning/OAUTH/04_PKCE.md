# PKCE — Proof Key for Code Exchange

> **Critical framing:** PKCE (pronounced "pixy", RFC 7636) is the fix for a hole that opens up the moment a client **can't keep a secret**. [[03_AUTHORIZATION_CODE_FLOW]] made the authorization code safe by requiring a `client_secret` at the token exchange — steal the code, and without the secret it's worthless. But a **public client** (an SPA in the browser, an app on a phone) has no secret it can hide. So the code becomes stealable-and-redeemable again. PKCE plugs that hole with a per-request, disposable proof: the client commits to a secret it *generates on the fly* at the start of the flow, and must reveal it at the exchange. No pre-registered secret required — and the commitment travels through the untrusted browser in a form that's useless to an interceptor.

Read [[03_AUTHORIZATION_CODE_FLOW]] first — PKCE is a small addition bolted onto that flow, not a separate flow.

---

## The Problem: A Stolen Code With No Secret To Stop It

Recall the confidential-client guarantee: even if an attacker grabs the authorization `code`, they can't redeem it because the token exchange demands `client_secret=web-secret-123`, which lives only on PhotoVault's server.

Now switch to our public client, `photovault-spa` (no secret). Its token exchange looks like:

```http
POST http://localhost:9000/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=http://localhost:8000/callback
&client_id=photovault-spa
```

There is **no secret** in that request — anyone holding the `code` and the (public) `client_id` can send it. So *whoever steals the code, wins.*

### The concrete mobile attack

This isn't theoretical. On mobile, apps receive their redirect via a **custom URI scheme** like `photovault://callback`. The OS routes `photovault://` to whichever app claims it — and, historically, **nothing stopped a second, malicious app from also registering `photovault://`.**

```mermaid
sequenceDiagram
    autonumber
    participant U as "👤 User"
    participant Legit as "📱 PhotoVault app<br/>(public client)"
    participant OS as "📲 Mobile OS"
    participant AS as "🔑 Auth Server :9000"
    participant Evil as "😈 Malicious app<br/>(also claims photovault://)"

    U->>Legit: Tap "Log in"
    Legit->>AS: GET /authorize?response_type=code&client_id=photovault-spa...
    AS-->>OS: Redirect photovault://callback?code=STOLEN
    Note over OS,Evil: OS delivers custom-scheme URI<br/>to a registered handler…<br/>the MALICIOUS app grabs it
    OS-->>Evil: photovault://callback?code=STOLEN
    Evil->>AS: POST /token (code=STOLEN, client_id=photovault-spa)
    Note over AS: No secret required for a<br/>public client → issues tokens ❌
    AS-->>Evil: access_token + refresh_token 😱
```

The malicious app now holds tokens for the victim's account. The redirect interception did all the work; the missing secret did nothing to stop it. **PKCE closes exactly this gap.**

---

## PKCE Mechanics (RFC 7636)

PKCE introduces two values, both created by the client at the *start* of each flow:

- **`code_verifier`** — a fresh, high-entropy random string (43–128 chars, unreserved URL characters). This is the real secret. It **never leaves the client** until the back-channel token exchange.
- **`code_challenge`** — a *transformed* version of the verifier that the client sends up front:
  `code_challenge = BASE64URL( SHA256( code_verifier ) )` (with padding stripped).
- **`code_challenge_method`** — how the challenge was derived: **`S256`** (SHA-256, the one you must use) or `plain` (challenge == verifier, avoid it).

The trick: the client sends the **challenge** in the front-channel `/authorize` request (visible, interceptable), but proves possession of the **verifier** only in the back-channel `/token` request. Because SHA-256 is a one-way hash, seeing the challenge tells an attacker *nothing* about the verifier they'd need to redeem the code.

> **Why `S256`, never `plain`:** with `plain`, `code_challenge == code_verifier`, so the "secret" is sent in the clear in the front channel — an interceptor who grabs the challenge also has the verifier and can redeem the code. That's no protection at all. `S256` sends only the *hash*; the pre-image (the verifier) stays hidden. A conformant server should reject `plain` when `S256` is available; OAuth 2.1 effectively requires `S256`. Only ancient clients that literally can't compute SHA-256 have any excuse for `plain`.

---

## The PKCE Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as "📱 photovault-spa<br/>(public client)"
    participant U as "👤 User / Browser"
    participant AS as "🔑 Auth Server :9000"

    Note over C: verifier = random 43–128 chars<br/>challenge = BASE64URL(SHA256(verifier))
    C->>C: Store verifier locally (memory)
    C-->>U: Redirect to /authorize<br/>...&code_challenge=CHAL&code_challenge_method=S256
    U->>AS: GET /authorize (front channel — carries CHAL)
    Note over AS: Bind CHAL to the code<br/>it is about to issue
    AS-->>U: Redirect /callback?code=CODE
    U->>C: /callback?code=CODE
    C->>AS: POST /token (BACK channel)<br/>code=CODE + code_verifier=VER
    Note over AS: Compute BASE64URL(SHA256(VER))<br/>Compare to stored CHAL
    alt hash matches
        AS-->>C: 200 access_token + refresh_token ✅
    else mismatch / missing verifier
        AS-->>C: 400 invalid_grant ❌
    end
```

Step by step:

1. **Client generates** `code_verifier` (kept private) and `code_challenge = BASE64URL(SHA256(verifier))`.
2. **Client sends `code_challenge`** (not the verifier) in the `/authorize` request, with `code_challenge_method=S256`.
3. **AS stores the challenge** alongside the authorization code it issues — the two are now bound.
4. **Client sends `code_verifier`** in the back-channel `/token` request.
5. **AS recomputes** `BASE64URL(SHA256(received_verifier))` and checks it **equals the stored challenge**. Match → tokens. Mismatch or missing → `invalid_grant`, no tokens.

Now replay the mobile attack: the malicious app intercepts the redirect and gets `CODE`, but at `/token` it must supply a `code_verifier` whose SHA-256 equals the stored challenge. It never saw the verifier (it stayed inside the legitimate app), and it can't reverse the hash. The stolen code is dead.

---

## Why It Works: The Hash Asymmetry

PKCE is a **commitment scheme**. The client commits to a secret (by publishing its hash) *before* anyone could tamper, and reveals the secret *only over the trusted back channel*. The front channel carries the hash; the hash is one-way; therefore the front channel carries nothing an attacker can use.

```mermaid
flowchart LR
    V["code_verifier<br/>(random secret,<br/>stays in client)"] -->|"SHA-256<br/>one-way"| H["code_challenge<br/>(BASE64URL of hash)"]
    H -->|"sent in FRONT channel<br/>(interceptable, but useless)"| AUTHZ["/authorize"]
    V -->|"sent in BACK channel<br/>(private) at exchange"| TOKEN["/token"]
    AUTHZ -.->|"AS stores challenge<br/>with the code"| STORE["stored challenge"]
    TOKEN -->|"AS: SHA256(verifier) == stored?"| CHECK{"match?"}
    STORE --> CHECK
    CHECK -->|"yes"| OK["issue tokens ✅"]:::safe
    CHECK -->|"no"| NO["invalid_grant ❌"]:::warn

    classDef safe fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

The core asymmetry: **going verifier → challenge is easy (hash it); going challenge → verifier is infeasible (that's what "one-way" means).** So the value exposed to interception (challenge) can't be turned back into the value required for redemption (verifier). It's the same front-channel-visible / back-channel-secret asymmetry that made confidential clients safe — except PKCE manufactures the secret *per request, on the fly*, instead of relying on a pre-shared `client_secret`.

---

## Generating Verifier + S256 Challenge (Python)

```python
import secrets
import hashlib
import base64

def generate_pkce_pair() -> tuple[str, str]:
    # 1. code_verifier: high-entropy, URL-safe, 43–128 chars.
    #    token_urlsafe(32) → ~43 chars of unreserved characters.
    code_verifier = secrets.token_urlsafe(32)

    # 2. code_challenge = BASE64URL( SHA256(verifier) ), padding stripped.
    digest = hashlib.sha256(code_verifier.encode("ascii")).digest()
    code_challenge = base64.urlsafe_b64encode(digest).decode("ascii").rstrip("=")

    return code_verifier, code_challenge

verifier, challenge = generate_pkce_pair()
# Send in /authorize:  code_challenge={challenge}&code_challenge_method=S256
# Keep `verifier` (session/memory); send it in POST /token as code_verifier.
```

Three details that trip people up:

- **`secrets`, not `random`.** The verifier must be cryptographically unpredictable. `random` is not; `secrets` is.
- **`urlsafe_b64encode`, not standard `b64encode.`** BASE64**URL** uses `-` and `_` instead of `+` and `/`, so the challenge is safe in a query string. Getting this wrong means the AS computes a different hash and you get `invalid_grant`.
- **Strip the `=` padding** (`.rstrip("=")`). RFC 7636 mandates *unpadded* BASE64URL. Leaving padding on is a classic silent mismatch.

The verifier is single-use per flow: generate a fresh pair for every login attempt, store it bound to the same session as your `state`, and discard both after the exchange.

---

## The Verifier's Lifecycle

A `code_verifier` is not a long-lived credential like a `client_secret` — it's a throwaway that exists for the span of *one* login attempt. Treating it like a durable secret (reusing it, persisting it to disk, logging it) defeats the point.

```mermaid
stateDiagram-v2
    [*] --> Generated: "client starts login,<br/>secrets.token_urlsafe(32)"
    Generated --> Committed: "hash it →<br/>send code_challenge to /authorize"
    Committed --> Stored: "held in session/memory<br/>alongside state"
    Stored --> Revealed: "sent as code_verifier<br/>to /token (back channel)"
    Revealed --> Discarded: "AS verified hash,<br/>tokens issued"
    Stored --> Expired: "flow abandoned /<br/>code expired"
    Revealed --> Rejected: "hash mismatch →<br/>invalid_grant"
    Discarded --> [*]
    Expired --> [*]
    Rejected --> [*]
```

Rules the lifecycle implies:
- **One verifier per flow.** Generate a fresh pair on every login click; never reuse across attempts.
- **Keep it in the same trust boundary as `state`** — server session for a BFF, or in-memory (not `localStorage`, which is XSS-readable) for a pure SPA.
- **Never log it.** A verifier in your logs is exactly the secret PKCE tried to keep out of leaky places.
- **Discard after exchange.** Once tokens are issued, the verifier has no further use.

## PKCE vs. `client_secret`: Same Job, Different Model

| | `client_secret` | PKCE `code_verifier` |
|---|---|---|
| Established | Once, at client registration | Freshly, per login flow |
| Shared with AS ahead of time? | Yes (pre-shared) | No — only the *hash* commitment is sent per flow |
| Suitable for public clients? | No (nowhere to hide it) | Yes (nothing to pre-store) |
| Binds code to a client *instance*? | No (any holder of the secret) | Yes (the instance that made the verifier) |
| Lifetime | Long-lived, rotated occasionally | Seconds — one flow |

They are complementary, not either/or. A confidential client under OAuth 2.1 uses **both**: the secret authenticates the client *application*, PKCE binds the code to the specific *flow instance*.

## The Death of Implicit, and OAuth 2.1's PKCE-for-All

PKCE didn't just patch public clients — it **killed the reason the Implicit flow existed.** Implicit (`response_type=token`) was the old workaround for SPAs that "couldn't do a server-side token exchange": the AS returned the access token straight in the URL fragment. That meant the token landed in browser history, `Referer` headers, and logs, with no back-channel and no single-use code between the internet and your token. (Full autopsy in [[05_OTHER_GRANTS]].)

Once PKCE existed, SPAs *could* safely use the Authorization Code flow — get a single-use code, exchange it with a `code_verifier`, no secret needed. Implicit had no remaining advantage and every disadvantage.

```mermaid
flowchart TD
    START["Public client<br/>(SPA / mobile) needs login"] --> OLD{"Before PKCE"}
    OLD -->|"only option was"| IMP["Implicit flow<br/>token in URL fragment ❌<br/>leaky, no code, no refresh"]:::warn
    START --> NEW{"With PKCE"}
    NEW -->|"now the standard"| AC["Auth Code + PKCE<br/>single-use code + verifier ✅<br/>no secret required"]:::safe
    IMP -.->|"deprecated by RFC 9700,<br/>removed in OAuth 2.1"| GONE["🪦 Implicit"]
    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef safe fill:#dcfce7,stroke:#16a34a,color:#14532d
```

**OAuth 2.1 goes further: it mandates PKCE for *all* clients using the Authorization Code flow — including confidential ones.** Why require it even when there's already a `client_secret`?

- **Defense in depth against code injection.** PKCE binds the code to the specific client instance that started the flow. Even if a code leaks and the attacker somehow has the secret (misconfig, shared secret, a compromised second client), they still can't redeem without the verifier.
- **It hardens the whole flow uniformly**, so you don't have two security postures (public vs confidential) to reason about and get wrong.
- **It's nearly free** — a hash and a random string per login.

So the modern default is simple: **Authorization Code flow + PKCE, always.** More on the 2.1 consolidation and production patterns in [[10_OAUTH_2.1_AND_PRODUCTION]]; build it hands-on in [[LABS/LAB_03_PKCE]]; see the downgrade/injection attacks it defends in [[09_SECURITY_AND_ATTACKS]].

---

## Check Your Understanding

1. Your SPA uses Authorization Code **without** PKCE. An attacker intercepts the redirect and grabs the `code`. Walk through exactly why they succeed in getting tokens — and then re-run the same interception *with* PKCE and pinpoint the precise step where the attacker now fails.

2. A developer sets `code_challenge_method=plain` because "SHA-256 was annoying to set up." Explain concretely what protection is lost, and why `plain` over an intercepted front channel is essentially equivalent to having no PKCE at all.

3. Your token exchange keeps returning `invalid_grant` even though the `code` is fresh and unused. Given the Python generator above, list the three most likely encoding/formatting bugs in how you produced the `code_challenge`, and how each one causes the AS's hash comparison to fail.

4. OAuth 2.1 requires PKCE even for `photovault-web`, a confidential client that already sends `client_secret=web-secret-123`. Give a concrete scenario where PKCE stops an attack that the client secret alone would not.

5. Someone argues your SPA should keep using the Implicit flow "because it's one fewer round trip." Rebut this: name at least three concrete ways Implicit leaks or weakens the token, and explain what Auth Code + PKCE gives the SPA that Implicit cannot.
