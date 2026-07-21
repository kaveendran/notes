# Scopes, Consent & Audience

> **The key insight:** A token's power is the *intersection* of three things — what the client **asked for** (scopes), what the user **actually has** (roles/permissions), and what the user **agreed to hand over** (consent). Scopes are how a client says "I only need *this much*"; consent is how the user says "OK, but only *that*"; and audience is how the Authorization Server says "…and only for *that one API*." Get all three right and a stolen token is worth almost nothing.

In our running example, **PhotoVault** is a photo-sharing app. The Authorization Server (AS) lives at `http://localhost:9000`, the client (a printing service called *PrintShop* that wants to grab your photos) at `http://localhost:8000`, and the Resource Server (the PhotoVault API) at `http://localhost:7000`.

---

## Scopes — What the Client Asks For

A **scope** is a coarse, human-readable label for a *category* of access. It is not a role, not a permission, not a policy — it is a **request**. The client names the scopes it wants in the `/authorize` request, and everything downstream is a negotiation over that list.

```
GET http://localhost:9000/authorize
      ?response_type=code
      &client_id=printshop
      &redirect_uri=http://localhost:8000/callback
      &scope=openid profile photos:read
      &state=xyz&code_challenge=...&code_challenge_method=S256
```

Scopes are a **space-separated string**. Two families show up:

**Standard OIDC scopes** — reserved names with defined claim payloads (covered in depth in [[08_OIDC]]):

| Scope | What it unlocks |
|---|---|
| `openid` | *Required* to trigger OpenID Connect at all — makes the AS issue an ID token. Without it you get plain OAuth2, no identity. |
| `profile` | `name`, `family_name`, `given_name`, `preferred_username`, `picture`, `locale`, `updated_at` |
| `email` | `email`, `email_verified` |
| `address` | structured `address` claim |
| `phone` | `phone_number`, `phone_number_verified` |

**Custom scopes** — you invent these for your own API. PhotoVault defines:

| Scope | Meaning |
|---|---|
| `photos:read` | list and download the user's photos |
| `photos:write` | upload and delete photos |
| `albums:share` | create shareable album links |

The convention `resource:action` (`photos:read`) is not mandated by the spec — the AS treats a scope as an opaque string — but it reads well and maps cleanly to REST verbs on the Resource Server.

> **Why coarse?** Scopes deliberately are *not* fine-grained ("delete photo #4821"). That fineness belongs to **permissions** enforced at the API. A scope is a consent-screen-sized bucket a human can reason about: *"PrintShop wants to read your photos."* If scopes were per-object, no consent screen could ever be understood.

---

## Scope vs Role vs Permission — Who Decides What

This is the distinction people fumble most. Three different actors own three different things:

- **Scope** = what the **client requests**. Lives in the `/authorize` request. The client can ask for anything.
- **Role / Permission** = what the **user actually has**. Lives on the AS (from an identity store / RBAC config). The client cannot influence this. See [[../PLATFORM/AUTHN_AUTHZ/06_ACCESS_CONTROL_MODELS]].
- **Effective access** = the **intersection**, computed by the AS at token issuance, then re-checked by the RS on every request.

The token you get can never exceed *either* what was asked for *or* what the user is allowed to do.

```mermaid
flowchart LR
    subgraph REQ["Client asks (in /authorize)"]
        S1["photos:read"]
        S2["photos:write"]
        S3["albums:share"]
    end
    subgraph USR["User actually has (on AS)"]
        R1["role: viewer<br/>grants photos:read"]
        R2["role: editor<br/>grants photos:write"]
    end
    AS["Authorization Server<br/>intersect requested ∩ granted"]
    TOK["Access token<br/>scope: photos:read photos:write"]
    RS["Resource Server<br/>re-checks scope per request"]

    S1 --> AS
    S2 --> AS
    S3 --> AS
    R1 --> AS
    R2 --> AS
    AS -->|"albums:share dropped<br/>(no matching role)"| TOK
    TOK --> RS

    style REQ fill:#dbeafe,stroke:#2563eb
    style USR fill:#fef3c7,stroke:#d97706
    style AS fill:#dcfce7,stroke:#16a34a
    style TOK fill:#e9d5ff,stroke:#7c3aed
    style RS fill:#fce7f3,stroke:#db2777
```

PrintShop asked for `photos:read photos:write albums:share`. Alice has the `viewer` and `editor` roles but is not allowed to create share links. The AS mints a token with `scope=photos:read photos:write` — `albums:share` silently drops out. **Two independent enforcement points:**

1. **AS at issuance** — refuses to put a scope in the token the user's roles don't back.
2. **RS at request time** — even a valid token is re-checked: does its `scope` claim cover *this* endpoint? (Tokens outlive role changes; the RS is the last line of defense.)

> A frequent bug: assuming a scope in the token *means* the user has permission. It means the user *had* permission *when the token was issued*. If Alice was demoted five minutes ago, the still-valid token lies. For anything sensitive, the RS should re-check against live authorization, or use short-lived tokens + [[06_TOKENS_DEEP|introspection]].

---

## The Consent Screen

Consent is the user saying "yes, hand this app that access." It is the beating heart of OAuth's value proposition: the app never sees your password, and *you* decide what it gets.

**When is consent shown?**

```mermaid
flowchart TD
    START["Authorization request arrives"] --> Q1{"First-party client?<br/>(client the AS owns)"}
    Q1 -->|"Yes"| AUTO["Auto-consent<br/>(no screen)"]
    Q1 -->|"No — third party"| Q2{"Previously consented<br/>to these exact scopes?"}
    Q2 -->|"Yes, remembered"| SKIP["Skip screen<br/>reuse stored grant"]
    Q2 -->|"No, or new scope added"| SHOW["Show consent screen<br/>per-scope checkboxes"]
    SHOW --> Q3{"prompt=consent<br/>forced?"}
    Q3 -->|"Yes"| SHOW
    AUTO --> ISSUE["Issue code"]
    SKIP --> ISSUE
    SHOW -->|"user approves"| ISSUE
    SHOW -->|"user denies"| DENY["Redirect with<br/>error=access_denied"]

    style AUTO fill:#dcfce7,stroke:#16a34a
    style SHOW fill:#fef3c7,stroke:#d97706
    style DENY fill:#fee2e2,stroke:#dc2626
```

Key rules:
- **Third-party clients** (PrintShop, a stranger's app) → consent required. This is the whole point.
- **First-party clients** (PhotoVault's own web app talking to PhotoVault's own API) → usually **auto-consent**. Asking users to "allow PhotoVault to access PhotoVault" is theater. The AS trusts clients it owns.
- **Per-scope granularity** — a good consent screen shows one line per scope with plain language, ideally with checkboxes so the user can *decline* individual scopes. If Alice unchecks `photos:write`, the token comes back with only `photos:read`.
- **"Remember my choice"** — the AS stores the grant so repeat visits skip the screen — *until a new scope is requested*, which re-triggers consent for the delta only.
- **`prompt=consent`** — the client can force the screen to reappear even if remembered.

### Consent inside the Authorization Code flow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as "Alice (browser)"
    participant PS as "PrintShop client<br/>localhost:8000"
    participant AS as "PhotoVault AS<br/>localhost:9000"

    Alice->>PS: "Import my PhotoVault photos"
    PS->>AS: redirect /authorize<br/>scope=photos:read photos:write
    AS->>Alice: login page (if no AS session)
    Alice->>AS: authenticates
    Note over AS: Third-party client + new scopes<br/>→ consent required
    AS->>Alice: Consent screen<br/>☑ Read your photos<br/>☑ Upload/delete photos
    Alice->>AS: Approves read only<br/>(unchecks write)
    Note over AS: Store grant, intersect with roles<br/>final scope = photos:read
    AS->>PS: redirect /callback?code=abc&state=xyz
    PS->>AS: POST /token (code + PKCE verifier)
    AS->>PS: access_token (scope=photos:read)
    Note over PS: Token can read photos, NOT write —<br/>exactly what Alice agreed to
```

---

## Incremental Authorization

The naive approach is to demand **every scope you might ever need at first login**. This is bad UX (a scary wall of permissions) and bad security (the app hoards access it isn't using yet — a fat target if the token leaks).

**Incremental authorization** flips it: request the *minimum* to get started, then ask for more *when you actually need it*.

```mermaid
sequenceDiagram
    autonumber
    actor Alice
    participant PS as "PrintShop<br/>localhost:8000"
    participant AS as "PhotoVault AS<br/>localhost:9000"

    Note over Alice,AS: Day 1 — Alice just wants to browse
    PS->>AS: /authorize?scope=openid photos:read
    AS->>Alice: Consent: "Read your photos"
    Alice->>AS: Approve
    AS->>PS: token (scope=photos:read)

    Note over Alice,AS: Day 3 — Alice clicks "Upload edited print"
    PS->>AS: /authorize?scope=openid photos:read photos:write
    Note over AS: photos:read already granted<br/>→ consent only for photos:write
    AS->>Alice: Consent: "Upload & delete photos"
    Alice->>AS: Approve
    AS->>PS: token (scope=photos:read photos:write)
```

Why it wins:
- **UX** — the consent Alice sees is tied to an action she just took ("Upload"), so it makes sense. She isn't asked to reason about permissions in the abstract.
- **Security** — until day 3, no token in existence can write to Alice's photos. Least privilege by construction.
- **Trust** — apps that ask for less up front convert better.

Google's SDKs popularized this (`include_granted_scopes=true` merges old + new grants into one token). The mechanism is just: re-run the auth flow with the superset of scopes; the AS only prompts for the *new* ones.

---

## Audience & Resource Indicators (RFC 8707)

Scopes say *what kind of access*. **Audience** says *which API the token is for*. Without audience binding, a token minted for one API can be **replayed** at another — the classic **confused-deputy / mix-up** problem (see [[09_SECURITY_AND_ATTACKS]]).

The `aud` claim in an access token names its intended Resource Server. **RFC 8707 Resource Indicators** let the client explicitly request *which* audience by passing a `resource` (or, in some ASs, `audience`) parameter:

```
GET http://localhost:9000/authorize
      ?response_type=code&client_id=printshop
      &scope=photos:read
      &resource=http://localhost:7000     ← "mint this for the PhotoVault API only"
      ...
```

The AS puts `"aud": "http://localhost:7000"` in the token. Now:

```mermaid
flowchart LR
    TOK["Access token<br/>aud: localhost:7000<br/>scope: photos:read"]
    A["PhotoVault API<br/>localhost:7000"]
    B["BillingAPI<br/>localhost:7500"]

    TOK -->|"aud matches ✔"| A
    TOK -.->|"aud mismatch<br/>rejected"| B

    A -->|"200 OK"| OK["photos returned"]
    B -->|"401 invalid_token"| NO["replay blocked"]

    style A fill:#dcfce7,stroke:#16a34a
    style B fill:#fee2e2,stroke:#dc2626
```

The BillingAPI validates `aud` and sees the token was never meant for it → rejects it. A token stolen from the PhotoVault API is **useless** against Billing. This is the single most effective mitigation against token replay across services in a multi-API estate: **every RS validates `aud`, every client requests the specific `resource`.**

---

## Downscoping

Sometimes a client holds a **broad** token but wants to hand a **narrower** one to a downstream component it doesn't fully trust (a plugin, a worker, a third-party microservice). **Downscoping** exchanges a wide token for a strictly-narrower one via **Token Exchange (RFC 8693)**.

```
POST http://localhost:9000/token
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token=<broad token: photos:read photos:write>
scope=photos:read                         ← ask for less
resource=http://localhost:7000            ← and pin the audience
```

The AS returns a new token with `scope=photos:read` only. Rules of the game:
- You can **only narrow**, never broaden. The AS refuses to add scopes the subject token lacked.
- Combine with `resource` to also **re-target the audience** — hand a component a token that only reads photos *and* only works against one API.
- The narrowed token can (and should) be **shorter-lived**.

Use case: PrintShop's main service holds `photos:read photos:write`, but its thumbnail-generation worker only needs read. PrintShop downscopes to `photos:read` before passing a token to the worker — if the worker is compromised, the blast radius is read-only.

---

## How the Resource Server Enforces Scope

Scopes are worthless if the RS doesn't check them. The RS validates the token (signature, `exp`, `iss`, `aud`), then confirms the `scope` claim covers the requested operation. A minimal FastAPI-style guard:

```python
from fastapi import Depends, HTTPException, Request

def require_scope(*required: str):
    def checker(request: Request):
        token = verify_bearer_token(request)          # sig, exp, iss, aud checked here
        # audience binding — reject tokens minted for another API
        if token["aud"] != "http://localhost:7000":
            raise HTTPException(401, "invalid_token: wrong audience")
        granted = set(token.get("scope", "").split())
        missing = set(required) - granted
        if missing:
            raise HTTPException(
                403,
                detail=f"insufficient_scope: need {' '.join(missing)}",
                headers={"WWW-Authenticate":
                         f'Bearer error="insufficient_scope", scope="{" ".join(required)}"'},
            )
        return token
    return checker

@app.get("/photos", dependencies=[Depends(require_scope("photos:read"))])
def list_photos(): ...

@app.delete("/photos/{id}", dependencies=[Depends(require_scope("photos:write"))])
def delete_photo(id: str): ...
```

Note the details that matter in production:
- **`403 insufficient_scope` vs `401 invalid_token`** — the RFC 6750 distinction. `401` = the token is bad/absent; `403` = the token is fine but lacks the scope. The `WWW-Authenticate` header tells a well-behaved client which scope to go request (feeding straight into incremental authorization).
- **Audience is checked first** — a token with the right scope but the wrong `aud` must still be rejected.
- **Scope ⊇ required**, computed as a set operation, so multi-scope endpoints are trivial.

You build exactly this guard in [[LABS/LAB_04_RESOURCE_SERVER]], and it plugs directly into the flows from [[03_AUTHORIZATION_CODE_FLOW]] and the token internals in [[06_TOKENS_DEEP]].

---

## Putting It Together

```mermaid
flowchart LR
    C["Client<br/>requests scopes"] -->|"/authorize"| AS
    U["User<br/>roles + consent"] --> AS
    AS["AS: intersect scopes ∩ roles,<br/>apply consent, bind aud"] -->|"token"| RS
    RS["RS: validate sig/exp/iss/aud,<br/>re-check scope per endpoint"] --> DATA["Data returned"]

    style C fill:#dbeafe,stroke:#2563eb
    style U fill:#fef3c7,stroke:#d97706
    style AS fill:#dcfce7,stroke:#16a34a
    style RS fill:#fce7f3,stroke:#db2777
```

Three questions, three answers, one token whose power is the smallest of them all — pinned to exactly one API. That is least privilege made mechanical.

---

## Check Your Understanding

1. PrintShop requests `scope=photos:read photos:write albums:share`. Alice has roles that grant `photos:read` and `photos:write` but not sharing, and on the consent screen she *unchecks* "upload/delete photos." What `scope` ends up in the issued access token, and which two components each removed something?

2. A junior dev checks the `scope` claim on an incoming token, sees `photos:write`, and lets the delete proceed. Alice was demoted from `editor` to `viewer` two minutes ago but her token is still valid for another eight. What went wrong, and what are two ways to prevent it?

3. The PhotoVault API (`localhost:7000`) and a new BillingAPI (`localhost:7500`) both trust tokens from the same AS. An attacker steals a valid `photos:read` token from PhotoVault and replays it against BillingAPI. What single mechanism, correctly applied on both the client and BillingAPI, makes this attack fail — and what parameter does the client send to enable it?

4. Your app currently asks for `openid profile email photos:read photos:write albums:share` at first login and conversion is poor. Describe how you'd restructure this with incremental authorization, and name one security benefit that has nothing to do with UX.

5. PrintShop holds a token with `scope=photos:read photos:write` and needs to hand a token to an untrusted thumbnail worker that should only read. Which RFC 8693 mechanism does it use, what scope does it ask for, and why can it *not* accidentally hand the worker a token that can also delete photos?
