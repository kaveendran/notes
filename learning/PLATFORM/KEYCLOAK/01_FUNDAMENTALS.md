# Keycloak — Fundamentals

> **Goal:** Build the complete mental model before touching config. Every concept defined precisely.

---

## What Keycloak Is

Keycloak is an **Identity and Access Management (IAM) server**. It centralises authentication and authorisation across all your applications.

Without it, every app you build must:
- Implement login forms and password hashing
- Handle JWT issuance and validation
- Build password reset, email verification, MFA
- Manage sessions and logout
- Integrate Google/GitHub/SAML login

Keycloak provides all of this as a service. Your apps don't implement auth — they **delegate to Keycloak** and receive tokens.

```
WITHOUT KEYCLOAK:
User → App A (has login, session, JWT, password reset, MFA)
User → App B (same — duplicated, inconsistent)
User → App C (same — but someone skipped MFA)

WITH KEYCLOAK:
User → Keycloak (single auth server) → issues tokens
       ↓
App A, App B, App C → validate tokens (no auth code in apps)
```

---

## The 7 Core Concepts

### 1. Realm

A realm is an **isolated namespace** containing its own users, clients, roles, and groups. It is the top-level organisational unit.

- One Keycloak installation hosts **multiple realms**
- Realms are completely isolated — users in Realm A cannot log into Realm B
- The **master realm** is created at startup and used only for Keycloak admin operations. Never put your app users in master.

**Example structure:**
```
master realm         → only for Keycloak itself
  ├── company-realm  → employees, internal tools
  └── customer-realm → external customers, product apps
```

Every URL, every token, every config lives under a realm:
```
http://keycloak:8080/realms/company-realm/...
```

---

### 2. Client

A **client** is your application registered in Keycloak. When your app needs to authenticate a user, it redirects to Keycloak acting as this client.

Clients have **three types:**

| Type | Who uses it | Has secret? | Initiates login? |
|---|---|---|---|
| **Public** | Browser SPAs, mobile apps | No — can't keep secrets | Yes |
| **Confidential** | Server-side apps, backend services | Yes — client_id + secret | Yes |
| **Bearer-only** | Pure APIs / microservices | No | No — only validates tokens |

A client defines:
- What flows are allowed (authorization code, client credentials, etc.)
- Valid redirect URIs (where Keycloak sends users after login)
- Which scopes/claims to include in tokens
- Protocol mappers (custom claims in tokens)

---

### 3. User

A user is an entity that authenticates. Users have:
- `username`, `email`, `firstName`, `lastName`
- Custom attributes (add anything: `department`, `tenantId`, etc.)
- Credentials (password, OTP, WebAuthn)
- Role mappings
- Group memberships
- Required actions (things they must do before accessing anything)

Users can be stored:
- In Keycloak's own database
- In LDAP/Active Directory (user federation)
- In external providers (social login — user created on first login)

---

### 4. Role

A role is a **named permission category**. Examples: `admin`, `editor`, `viewer`, `billing-manager`.

**Two scopes of roles:**

| Scope | Where defined | Who can use it |
|---|---|---|
| **Realm role** | At realm level | Any client in the realm |
| **Client role** | Inside a specific client | Only that client |

**Composite role** = a role that contains other roles. Assign a user `superadmin` and they automatically have `admin`, `user-manager`, `billing-manager`.

```
superadmin (composite)
  ├── admin
  ├── user-manager
  └── billing-manager
```

---

### 5. Group

A group is a **collection of users** with shared roles and attributes. When you add a user to a group, they inherit all roles and attributes assigned to that group.

**Groups vs Roles:**
- Role = permission ("what you can do")
- Group = organisational unit ("who you are")

```
group: /engineering/backend
  roles: developer, ci-access
  attributes: slack_channel=backend

All users in /engineering/backend automatically:
  → have developer + ci-access roles
  → have attribute slack_channel=backend in their token
```

---

### 6. Token Types

Keycloak issues three token types after successful authentication:

| Token | Format | Purpose | Who uses it |
|---|---|---|---|
| **Access Token** | JWT | Prove authorization to APIs | Your APIs validate this |
| **ID Token** | JWT | User identity information | Your CLIENT app reads this |
| **Refresh Token** | Opaque (or JWT) | Get new access tokens | Client uses to refresh, never sent to API |

**Access Token contents (JWT claims):**
```json
{
  "sub": "user-uuid-123",            // user ID
  "iss": "http://keycloak/realms/myrealm",
  "aud": "my-api",
  "exp": 1735700000,
  "iat": 1735696400,
  "email": "alice@example.com",
  "realm_access": {
    "roles": ["user", "editor"]
  },
  "resource_access": {
    "my-client": {
      "roles": ["order-manager"]
    }
  },
  "name": "Alice Smith"
}
```

**Never send the ID token to your API.** It's for your frontend app to know who logged in. The access token is what APIs validate.

---

### 7. Session

A session is created when a user successfully logs in. It tracks:
- When the login happened
- Which clients the user has logged into (SSO participants)
- Session expiry times

**SSO works through sessions:** When Alice logs into App A (which uses Keycloak), a session is created. When she goes to App B (same Keycloak realm), Keycloak sees the active session and issues tokens for App B without asking for credentials again.

**Session types:**
- **User session** — tied to the browser/device, expires on inactivity
- **Offline session** — persistent, survives browser close (for mobile apps, long-lived tokens)

---

## How It All Connects

```
1. Alice visits app.example.com (a confidential client registered in Keycloak)
2. App redirects Alice to Keycloak login: /realms/myrealm/protocol/openid-connect/auth
3. Keycloak runs the authentication flow:
   a. Show login page
   b. Validate password
   c. (if MFA enabled) request OTP code
   d. (if required actions pending) force password change
4. Alice authenticates successfully
5. Keycloak creates a USER SESSION
6. Keycloak issues: ACCESS TOKEN + ID TOKEN + REFRESH TOKEN
7. App receives tokens via redirect (authorization code flow)
8. App sends ACCESS TOKEN to backend API in Authorization header
9. API validates JWT signature using Keycloak's public key (from JWKS endpoint)
10. API reads claims: user ID, roles — makes authorization decisions
```

---

## Keycloak vs Other IAM Solutions

| | Keycloak | Auth0 | AWS Cognito |
|---|---|---|---|
| Hosting | Self-hosted (you own the data) | SaaS (Auth0 hosts it) | SaaS (AWS hosts it) |
| Cost | Free (infra cost only) | Free up to 7500 MAU, paid after | Pay per MAU |
| Customisation | Full (open source) | Limited | Limited |
| LDAP/AD federation | Built-in | Enterprise tier | Limited |
| Fine-grained authz | Built-in (UMA, policies) | Requires external | Not built-in |
| Learning curve | High | Low | Medium |

Use Keycloak when: you need self-hosted IAM, full control over user data, LDAP integration, or complex fine-grained authorization.

---

## Check Your Understanding

1. What is the difference between a Realm role and a Client role?
2. You have a React SPA and a Node.js backend API. Which Keycloak client type is each?
3. What is the difference between an Access Token and an ID Token? Which does your API validate?
4. Alice is in the `/engineering` group which has the `developer` role. Bob has the `developer` role directly. Is there any functional difference?
5. What happens to SSO when a user's Keycloak session expires?
