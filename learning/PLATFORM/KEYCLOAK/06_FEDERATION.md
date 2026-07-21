# Keycloak — Identity Federation

> **Goal:** Connect Keycloak to external identity sources — social logins, enterprise SSO, and corporate directories. Users authenticate with their existing identity; Keycloak brokers it.

---

## Two Types of Federation

| Type | What It Does | Examples |
|---|---|---|
| **Identity Provider (Brokering)** | Delegate login to external auth server | Google, GitHub, Azure AD, SAML IdP, any OIDC provider |
| **User Federation** | Pull users from external directory | LDAP, Active Directory |

**Brokering:** User logs in at Google. Keycloak receives the Google-issued token, creates/links a local user, issues Keycloak tokens. Your app only ever sees Keycloak tokens.

**User federation:** Users live in your LDAP/AD. Keycloak doesn't copy them — it queries LDAP on authentication and attribute lookups.

---

## Identity Provider Brokering

### How It Works

```
1. User clicks "Login with Google" on Keycloak's login page
2. Keycloak redirects to Google's auth endpoint
   (Keycloak is acting as an OAuth2 client to Google)
3. User authenticates with Google
4. Google redirects back to Keycloak with an authorization code
5. Keycloak exchanges code for Google's access + ID tokens
6. Keycloak runs the "First Login Flow":
   a. Extract email/name from Google's ID token
   b. Check: does a user with this email already exist in Keycloak?
      YES → link accounts (or prompt user to confirm)
      NO  → create a new local Keycloak user
7. Keycloak creates a Keycloak session and issues Keycloak tokens
8. App receives Keycloak tokens (never sees Google's tokens)
```

---

### Adding Google as an Identity Provider

Admin Console → Identity Providers → Google

```
Client ID:     {your-google-oauth-client-id}
Client Secret: {your-google-oauth-client-secret}
Default Scopes: openid email profile
```

**Get credentials from:** Google Cloud Console → APIs & Services → Credentials → Create OAuth 2.0 Client ID
Set Authorized redirect URI to: `http://keycloak:8080/realms/myrealm/broker/google/endpoint`

**Additional options:**
```
Trust Email:      ON     → mark email as verified without Keycloak re-verification
Sync Mode:        FORCE  → always update user attributes from IDP on each login
                  IMPORT → only on first login
First Login Flow: first broker login  (or a custom one)
```

---

### Adding GitHub as an Identity Provider

Admin Console → Identity Providers → GitHub

```
Client ID:     {github-oauth-app-client-id}
Client Secret: {github-oauth-app-secret}
Default Scopes: user:email
```

**Get credentials from:** GitHub → Settings → Developer Settings → OAuth Apps
Set Authorization callback URL to: `http://keycloak:8080/realms/myrealm/broker/github/endpoint`

---

### Adding Any OIDC Provider

Admin Console → Identity Providers → OpenID Connect v1.0

```
Alias:                    my-company-idp
Display Name:             My Company SSO
Discovery URL:            https://company-idp.example.com/.well-known/openid-configuration
Client ID:                keycloak-client
Client Secret:            secret
Default Scopes:           openid email profile
Validate Signatures:      ON
Use JWKS URL:             ON    (auto-fetch public keys)
Forward Parameters:       login_hint  (pass to external IdP)
```

Everything else (token endpoint, auth endpoint, etc.) is auto-discovered.

---

### Adding a SAML Provider (Enterprise SSO)

Admin Console → Identity Providers → SAML v2.0

```
Service Provider Entity ID: http://keycloak:8080/realms/myrealm
Single Sign-On Service URL: https://saml-idp.company.com/sso
Single Logout Service URL:  https://saml-idp.company.com/slo
NameID Policy Format:       email / persistent / transient
Principal Type:             Subject NameID / Attribute (choose based on IdP)
Validate Signatures:        ON
Signing Certificate:        (paste IdP's certificate)
Want AuthnRequests Signed:  ON
Signature Algorithm:        RSA_SHA256
```

**Keycloak's SAML SP metadata** (give to the SAML IdP admin):
`http://keycloak:8080/realms/myrealm/broker/{alias}/endpoint/descriptor`

---

### Identity Provider Mappers

After federated login, IDP attributes (from Google, SAML assertion, etc.) must map to Keycloak user attributes or roles.

Navigate: Identity Providers → {provider} → Mappers → Add Mapper

**Mapper types:**

| Type | What It Does |
|---|---|
| `Attribute Importer` | Copy IDP claim to Keycloak user attribute |
| `Hardcoded Attribute` | Always set a specific attribute value |
| `Hardcoded Role` | Always assign a specific role to federated users |
| `Role Importer` | Map IDP role/group to Keycloak role |
| `Username Template Importer` | Transform IDP claim into Keycloak username |

**Example: map Google's `hd` (hosted domain) to department attribute:**
```
Mapper Type:    Attribute Importer
Name:           map-google-hd
Sync Mode:      INHERIT (use IdP sync mode)
Claim:          hd
User Attribute: organization_domain
```

**Example: assign `google-user` role to everyone logging in with Google:**
```
Mapper Type:   Hardcoded Role
Name:          assign-google-role
Role:          google-user
Sync Mode:     INHERIT
```

**Example: map SAML attribute `memberOf` → Keycloak role:**
```
Mapper Type:    Role Importer
Attribute Name: memberOf               (SAML attribute)
Attribute Value: CN=Admins,DC=corp     (the specific value to match)
Role:           admin                  (Keycloak role to assign)
```

---

### First Login Flow — What Happens When a New Federated User Arrives

The default "first broker login" flow:

```
1. Create User If Unique
   → If email from IDP doesn't exist in Keycloak → create local user, done

2. If email exists → Handle Existing Account:
   Option A: Confirm Link Existing Account
     → Show message: "Account with this email exists. Do you want to link?"
     → User confirms → accounts linked

   Option B: Verify Existing Account By Email
     → Send verification email to the existing account's email
     → User clicks → accounts linked
```

**Security note:** Auto-linking based on email alone is a security risk. If you allow Google login AND password login, a malicious user could create a Keycloak account with someone else's Google email, then when that person logs in with Google, accounts auto-link and attacker has access.

**Fix:** Require email verification on the existing account before linking, or disable auto-linking.

---

## User Federation (LDAP / Active Directory)

### How It Works

```
User logs in → Keycloak checks if user is in LDAP
→ If YES: LDAP validates password, Keycloak fetches attributes
→ Creates a "shadow" user in Keycloak (linked to LDAP DN)
→ Issues Keycloak tokens with LDAP attributes mapped to claims
```

Users don't need to be pre-imported. They're created in Keycloak on first login from LDAP.

---

### Configuring LDAP

Admin Console → User Federation → Add provider → ldap

```
Vendor:                Active Directory | Red Hat Directory Server | Other

Connection URL:        ldap://ldap.internal:389
                       ldaps://ldap.internal:636   ← use this in prod (TLS)
Enable StartTLS:       ON   (if using ldap:// but want encryption)
Bind Type:             simple
Bind DN:               CN=keycloak-svc,OU=Service Accounts,DC=company,DC=com
Bind Credential:       service-account-password

Users DN:              OU=Users,DC=company,DC=com
Username LDAP attribute: sAMAccountName   (AD) or uid (OpenLDAP)
RDN LDAP attribute:    sAMAccountName
UUID LDAP attribute:   objectGUID         (AD) or entryUUID (OpenLDAP)
User Object Classes:   person, organizationalPerson, user

Search Scope:          Subtree   (search recursively)
Read Timeout:          10000     (ms)
```

**Edit Mode:**
| Mode | What It Means |
|---|---|
| `READ_ONLY` | Keycloak cannot modify LDAP. Password changes → update LDAP. (Most common for AD) |
| `WRITABLE` | Keycloak can push changes back to LDAP |
| `UNSYNCED` | User attributes stored in Keycloak only, not synced back |

---

### LDAP Mappers

Map LDAP attributes to Keycloak user attributes:

```
Admin Console → User Federation → {ldap-provider} → Mappers
```

**Auto-created default mappers:**
- `username` → maps `sAMAccountName` to Keycloak username
- `first name` → maps `givenName`
- `last name` → maps `sn`
- `email` → maps `mail`
- `creation date` → maps `whenCreated`

**Add custom mapper — map `department` LDAP attribute:**
```
Mapper Type:       User Attribute Mapper
Name:              department-mapper
User Model Attribute: department
LDAP Attribute:    department
Read Only:         true
Always Read Value From LDAP: true
```

**Group mapper — sync AD groups to Keycloak groups:**
```
Mapper Type:           Group Mapper
Name:                  group-sync
LDAP Groups DN:        OU=Groups,DC=company,DC=com
Group Name LDAP Attribute: cn
Group Object Classes:  group
Preserve Group Inheritance: ON     (maintain OU hierarchy)
Membership Attribute:  member
Mode:                  READ_ONLY
User Groups Retrieve Strategy: LOAD_GROUPS_BY_MEMBER_ATTRIBUTE
```

---

### Sync Modes

```
Sync Changed Users:
  Full sync:    Import ALL LDAP users into Keycloak (can be slow for large AD)
  Changed sync: Only import users modified since last sync

Periodic Sync:
  Full sync period:    604800 (seconds = 1 week)
  Changed sync period: 86400  (seconds = 1 day)
```

Trigger sync manually:
```bash
curl -X POST http://keycloak:8080/admin/realms/myrealm/user-storage/{provider-id}/sync \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d 'action=triggerFullSync'
  # or: action=triggerChangedUsersSync
```

---

### Kerberos / SPNEGO (Windows SSO)

If users are on a corporate Windows domain, they can authenticate to Keycloak silently using their Windows login — no password prompt.

```
User Federation → LDAP → Kerberos Integration:
  Allow Kerberos Authentication: ON
  Kerberos Realm:                COMPANY.COM
  Server Principal:              HTTP/keycloak.company.com@COMPANY.COM
  KeyTab:                        /etc/keycloak.keytab
  Debug:                         OFF
```

Browser receives a SPNEGO challenge → uses Kerberos ticket → authenticated silently.
Requires: Keycloak server joined to the domain, keytab file configured.

---

## Testing Federation

```bash
# Test LDAP connection
Admin Console → User Federation → {provider} → Action → Test connection

# Test user lookup
Admin Console → User Federation → {provider} → Action → Test authentication
Username: alice
Password: alice-ldap-password

# Force a user to be imported
curl http://keycloak:8080/admin/realms/myrealm/users?search=alice \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

## Check Your Understanding

1. A user logs in with Google. The email already exists in Keycloak. What does the first login flow do by default? What's the security risk?
2. You're using LDAP `READ_ONLY` mode. A user tries to change their password in Keycloak. Where does the change go?
3. What's the difference between `Sync Mode: IMPORT` and `FORCE` on an IDP?
4. You have SAML assertions containing a `groups` attribute. How do you map that to Keycloak roles?
5. What is `Users DN` and why must it be set correctly?
