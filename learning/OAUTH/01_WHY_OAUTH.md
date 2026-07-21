# Why OAuth Exists — The Delegated Access Problem

> **Critical framing:** OAuth was invented to kill one specific, terrible habit: **apps asking you for the password to a *different* service.** Every design decision in OAuth — redirects, tokens, scopes, expiry — traces back to answering the question "how do I let an app act on my behalf at another service *without ever handing it my password*?" This is **delegated authorization**, and it is not authentication. Getting that distinction wrong is the root cause of most OAuth confusion, so we nail it down here before touching a single flow.

---

## The Story: PhotoVault Wants Your Google Photos

You've built **PhotoVault**, a photo-sharing app running at `http://localhost:8000`. A new user, Alice, signs up and wants to import her existing library from Google Photos so PhotoVault can make a slideshow.

PhotoVault needs to read Alice's photos that live on Google's servers. How does it get them?

**In the pre-OAuth world, there was only one answer:** PhotoVault would show Alice a form that said *"Enter your Google email and password so we can fetch your photos."* Alice types her Google credentials into PhotoVault. PhotoVault logs into Google *as Alice*, screen-scrapes or calls an API, and pulls the photos.

This "just ask for the password" approach is the **password anti-pattern**, and it is a catastrophe on every axis:

```mermaid
flowchart TD
    A["Alice types her Google password<br/>into PhotoVault"]
    A --> B["❌ Unscoped access<br/>PhotoVault can now do<br/>EVERYTHING Alice can:<br/>read Gmail, delete Drive,<br/>change settings"]
    A --> C["❌ Credential storage<br/>PhotoVault must store the<br/>password to keep syncing,<br/>now it is a breach target"]
    A --> D["❌ No revocation<br/>Alice cannot un-share<br/>without changing her<br/>Google password everywhere"]
    A --> E["❌ MFA is defeated<br/>A password form cannot<br/>replay a hardware key<br/>or TOTP prompt"]
    A --> F["❌ No federation<br/>Every app reinvents<br/>Google login, badly"]

    style A fill:#fee2e2,stroke:#dc2626
    style B fill:#fee2e2,stroke:#dc2626
    style C fill:#fee2e2,stroke:#dc2626
    style D fill:#fee2e2,stroke:#dc2626
    style E fill:#fee2e2,stroke:#dc2626
    style F fill:#fee2e2,stroke:#dc2626
```

Let's make each consequence concrete, because they *are* the requirements list OAuth was built to satisfy:

- **Full, unscoped access.** A password is an all-or-nothing credential. Alice only wanted PhotoVault to *read photos*, but her Google password unlocks Gmail, Drive, Calendar, Contacts, YouTube, purchase history, and account deletion. There is no way to say "just the photos."
- **Credentials get stored and leaked.** To keep syncing tomorrow, PhotoVault must keep Alice's password somewhere. Now a modest photo startup is holding the master key to Alice's entire Google identity. When PhotoVault's database leaks — and databases leak — so does Alice's Google account, plus every *other* Google account of every *other* user.
- **No revocation without a nuclear option.** Alice decides she dislikes PhotoVault. Her only way to cut off access is to **change her Google password** — which simultaneously logs her out of her phone, her other apps, and everything else. Revocation should be surgical; the password anti-pattern makes it an amputation.
- **MFA is bypassed.** Alice protects Google with a hardware security key. But PhotoVault only ever collected a password — it can't present her second factor. Either MFA silently doesn't apply to this access path (a security hole) or the integration simply can't work.
- **No federation / no trust boundary.** Every app that wants Google data reimplements "type your Google password here." Users are trained to enter their Google password into random third-party forms — which is *exactly* what phishing looks like. There is no standard, trustworthy way to delegate.

Every one of these is a symptom of a single mistake: **the client held the resource owner's actual credential.**

---

## Delegated Authorization: The Valet-Key Analogy

The fix is to stop sharing the password and instead issue a **narrow, purpose-built credential** that represents *permission to do one thing*, not *the identity of the user*.

The canonical analogy is the **valet key.** Many cars ship with a special key you hand to a parking attendant. The valet key:

- **starts the engine and drives the car** (the one capability the valet needs),
- **but does not open the trunk or the glovebox** (where you keep valuables and documents),
- is **easy to revoke** — you take it back, or it only works while parked,
- and crucially, **is not your master key**. The valet never holds the credential that controls everything.

OAuth is a protocol for minting valet keys for your online accounts. Alice keeps her Google master key (her password + MFA) at Google, and *only* at Google. PhotoVault receives a valet key — an **access token** — that says "may read Alice's photos, expires in one hour." It can drive (read photos) but can't open the trunk (Gmail) or the glovebox (account settings).

```mermaid
flowchart LR
    subgraph BAD["🔴 Password Anti-Pattern"]
        direction TB
        A1["Alice"] -->|"gives full password"| P1["PhotoVault"]
        P1 -->|"logs in AS Alice<br/>full account access"| G1["Google"]
    end

    subgraph GOOD["🟢 OAuth — Scoped Token"]
        direction TB
        A2["Alice"] -->|"authenticates directly<br/>password never leaves Google"| G2["Google AS"]
        G2 -->|"issues scoped,<br/>expiring token<br/>photos:read only"| P2["PhotoVault"]
        P2 -->|"presents token"| RS2["Google Photos API"]
    end

    style BAD fill:#fee2e2,stroke:#dc2626
    style GOOD fill:#dcfce7,stroke:#16a34a
    style A1 fill:#fef3c7,stroke:#d97706
    style A2 fill:#fef3c7,stroke:#d97706
```

The single most important structural difference: in the OAuth path, **Alice's password only ever travels between Alice and Google.** PhotoVault never sees it, never stores it, never becomes a target for it. PhotoVault only ever holds a token that Google can revoke, that expires on its own, and that grants exactly one narrow capability.

---

## What OAuth Actually Gives You

Reframe the anti-pattern's five failures as the five properties OAuth delivers:

| Anti-pattern failure                 | OAuth property                                                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Full unscoped access                 | **Scoped** — token carries exactly the permissions granted (`photos:read`), nothing more. See [[07_SCOPES_AND_CONSENT]]. |
| Password stored forever              | **Password never shared** — the client only holds a token; Alice authenticates directly with the Authorization Server.   |
| Can't revoke without password change | **Revocable** — Alice (or the AS) can invalidate one app's token without touching anything else. See [[06_TOKENS_DEEP]]. |
| Access lasts forever                 | **Expiring** — access tokens are short-lived (minutes); if leaked, the blast radius is a small time window.              |
| MFA bypassed, no federation          | **Authentication stays at the AS** — Google runs MFA, passkeys, and federation; the client is never in that loop.        |

These properties are why the whole edifice exists. A **scoped, expiring, revocable token that the user never gives their password to obtain** is the deliverable. Everything in the rest of this curriculum — the [[03_AUTHORIZATION_CODE_FLOW]], [[04_PKCE]], the [[02_ROLES_AND_TOKENS|roles and token types]] — is machinery for issuing that token safely.

---

## A Brief, Accurate History

OAuth didn't arrive fully formed. Understanding the lineage explains why some parts feel bolted-on (because they were).

```mermaid
flowchart LR
    O1["<b>OAuth 1.0 / 1.0a</b><br/>2007-2010, RFC 5849<br/>Request signing with<br/>shared secrets + nonces.<br/>Secure without TLS,<br/>but painful to implement"]
    O2["<b>OAuth 2.0</b><br/>2012, RFC 6749 + 6750<br/>Bearer tokens over TLS.<br/>Dropped per-request signing;<br/>a framework of grant types,<br/>not one rigid protocol"]
    OIDC["<b>OpenID Connect</b><br/>2014<br/>Identity layer ON TOP<br/>of OAuth 2.0. Adds the<br/>id_token so you finally<br/>know WHO the user is"]
    O21["<b>OAuth 2.1</b><br/>ongoing draft<br/>Consolidation: PKCE for all,<br/>implicit + ROPC removed,<br/>strict redirect matching<br/>baked in as defaults"]

    O1 --> O2 --> OIDC --> O21

    style O1 fill:#e5e7eb,stroke:#6b7280
    style O2 fill:#dbeafe,stroke:#2563eb
    style OIDC fill:#e9d5ff,stroke:#7c3aed
    style O21 fill:#dcfce7,stroke:#16a34a
```

- **OAuth 1.0 / 1.0a (2007-2010, RFC 5849).** The pioneer. It achieved security *without* relying on TLS by making clients cryptographically **sign every request** with a shared secret, timestamps, and nonces. It worked, but the signing (canonicalizing parameters, computing HMACs by hand) was so fiddly that interoperability suffered. It solved the delegation problem but at a steep developer-experience cost.
- **OAuth 2.0 (2012, RFC 6749; bearer tokens in RFC 6750).** A deliberate reset. It assumes **TLS everywhere** and replaces per-request signing with **bearer tokens** — "whoever holds this token may use it." This traded some self-contained security for enormous simplicity. Critically, 2.0 is a **framework**, not a single protocol: it defines several *grant types* (authorization code, client credentials, device, etc.) for different client situations. This flexibility is its strength and, when misused, its footgun.
- **OpenID Connect (2014).** OAuth 2.0 was purely about *authorization* and deliberately said nothing about *who the user is*. So the industry kept abusing access tokens to guess identity. OIDC standardized the missing piece: an **`id_token`** (a JWT about the user, for the client) plus a discovery document and `userinfo` endpoint. "Login with Google" is OIDC, not raw OAuth. See [[08_OIDC]].
- **OAuth 2.1 (ongoing).** Not a from-scratch rewrite — a **consolidation** of a decade of hard-won best practice (RFC 9700 and friends) into sane defaults. It makes **PKCE mandatory for all clients** ([[04_PKCE]]), **removes the implicit grant and ROPC** as unsafe, requires **exact redirect-URI matching**, and forbids tokens in query strings. If you learn OAuth 2.1 idioms, you're already following the modern security guidance by default.

---

## What OAuth is NOT

Three misconceptions cause most real-world bugs. Kill them now:

- **OAuth is NOT authentication (by itself).** OAuth answers *"is this app allowed to do X on the user's behalf?"* — authorization. It does **not** reliably answer *"who is this user?"* An access token is a valet key; possessing one proves permission, not identity. The identity layer is **OpenID Connect**, which adds the `id_token`. Treating an access token as proof of login is a classic vulnerability (the "confused deputy" / token substitution problem). See [[08_OIDC]] and [[09_SECURITY_AND_ATTACKS]].
- **OAuth is NOT a product.** There is no "OAuth server" you buy the way you buy a database. Keycloak, Auth0, Okta, and Google's endpoints are *implementations* of the OAuth/OIDC specs. OAuth is the contract they conform to.
- **OAuth is NOT an API.** It doesn't define *your* endpoints or data shapes. It's an **authorization framework**: a set of roles, grant types, and message formats that let a client obtain a token, which it then presents to *your* API. What that API returns is entirely up to you.

> **The one-sentence takeaway:** OAuth is a framework for issuing **scoped, expiring, revocable tokens** so an app can act on a user's behalf **without ever holding the user's password** — and identity ("who is this?") is a separate concern handled by OIDC layered on top.

Next: [[02_ROLES_AND_TOKENS]] introduces the four parties passing that token around and the three kinds of token they pass. Then [[03_AUTHORIZATION_CODE_FLOW]] shows the flow that actually mints one. Back to [[00_CURRICULUM]].

---

## Check Your Understanding

1. Alice pastes her Google password into PhotoVault so it can import her library. Six months later PhotoVault's database is breached. Walk through the concrete damage to Alice — and explain which *specific* OAuth property would have contained each part of it.
2. Using the valet-key analogy, map each part (the valet key, the master key, the trunk, revocation) onto the PhotoVault ↔ Google Photos scenario. Which OAuth concept is the "trunk that stays locked"?
3. A teammate says "we added OAuth, so now we know who the logged-in user is from the access token." Why is this statement both a bug and a security risk, and what should they be using instead?
4. OAuth 1.0 signed every request; OAuth 2.0 uses bearer tokens over TLS. What did 2.0 gain by dropping per-request signing, and what new assumption did it take on as a result? What class of attack does that assumption make relevant?
5. Your CTO asks you to "install OAuth" on the project. Explain why that sentence is a category error, and rephrase the task in terms of what OAuth actually is (a framework) and what concrete component you'd actually deploy or integrate.
