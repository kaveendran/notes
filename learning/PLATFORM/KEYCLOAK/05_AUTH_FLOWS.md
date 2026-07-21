# Keycloak — Authentication Flows

> **Goal:** Understand how the login experience is built, customised, and extended. This is where MFA, passwordless, and conditional login live.

---

## What Authentication Flows Are

An authentication flow is a **directed graph of steps** a user must complete to authenticate. Each step is an **authenticator** (check password, verify OTP, etc.).

Every client uses a flow. You can:
- Use built-in flows unchanged
- Copy a built-in flow and customise it
- Create entirely custom flows

Flows exist for different scenarios:
- **Browser flow** — standard web login
- **Direct grant flow** — password grant (API)
- **Registration flow** — new user signup
- **Reset credentials flow** — forgot password
- **Client authentication flow** — how clients authenticate to Keycloak

---

## Built-in Browser Flow (Default)

```
Browser Flow:
  ├── Cookie (ALTERNATIVE)
  │     If session cookie exists → skip login → authenticated
  │
  ├── Identity Provider Redirector (ALTERNATIVE)
  │     If client configured for IdP → redirect to external IdP
  │
  └── Browser Forms (ALTERNATIVE)
        │
        ├── Username/Password Form (REQUIRED)
        │     User must enter credentials
        │
        └── Browser-Conditional OTP (CONDITIONAL)
              Condition: OTP configured for user?
              ├── YES → Conditional OTP (REQUIRED) — must enter OTP
              └── NO  → skip OTP step
```

**Execution requirements:**
| Requirement | Meaning |
|---|---|
| `REQUIRED` | Must succeed. If fails → authentication fails. |
| `ALTERNATIVE` | At least one ALTERNATIVE in the set must succeed. |
| `DISABLED` | Skip this step entirely. |
| `CONDITIONAL` | Run if condition evaluates to true. |

---

## Customising a Flow — MFA Example

**Goal:** Add mandatory TOTP (Google Authenticator) for all users in the `admin` group.

**Step 1:** Copy the built-in browser flow (never modify built-ins directly):
```
Admin Console → Authentication → Flows → Browser → Action → Duplicate
Name: "Browser with Admin MFA"
```

**Step 2:** Add a conditional sub-flow after the username/password step:
```
+ Add sub-flow
  Name: "Conditional MFA"
  Requirement: CONDITIONAL

  Inside sub-flow:
  + Add condition: "Condition - User Attribute"
    attribute: group_membership
    value: /admin
    Requirement: REQUIRED

  + Add authenticator: "OTP Form"
    Requirement: REQUIRED
```

**Step 3:** Assign the flow to your client:
```
Clients → admin-portal → Advanced → Authentication flow overrides
Browser flow: Browser with Admin MFA
```

Now only users in `/admin` group see the OTP prompt when using `admin-portal`. Other clients still use the default flow.

---

## Flow Execution Types Deep Dive

### Cookie Authenticator
Checks for an existing SSO session cookie. If valid → user is re-authenticated without credentials. This is what enables SSO — second app login is instant.

### Username/Password Form
Standard credential form. Validates against:
1. Keycloak's own user database
2. LDAP/AD federation provider (if configured)

### OTP Form (TOTP/HOTP)
User enters a 6-digit code from Google Authenticator / Authy.
- TOTP = time-based (new code every 30s) — standard
- HOTP = counter-based — less common

TOTP algorithm:
```
TOTP_code = HMAC-SHA1(secret, floor(unix_time / 30)) mod 10^6
```
Keycloak and the app share the secret. The time window means they'll get the same code.

OTP Policy (Realm Settings → OTP Policy):
```
OTP type:          Time Based (TOTP)
OTP Hash Algorithm: SHA1
Number of Digits:  6
Look Ahead Window: 1   (accept codes 1 window ahead/behind for clock skew)
OTP Token Period:  30 seconds
```

### WebAuthn Authenticator (Passkeys / Security Keys)
Passwordless or second factor using:
- Hardware security key (YubiKey)
- Biometrics (Touch ID, Face ID, Windows Hello)
- Passkeys (synced across devices)

```
Admin Console → Authentication → Required Actions
→ WebAuthn Register (enable, set default = ON for new users to enroll on first login)

Admin Console → Authentication → Policies → WebAuthn Policy
  Signature Algorithms: ES256
  Attestation Conveyance: none | indirect | direct
  Authenticator Attachment: platform | cross-platform | unspecified
  Require Resident Key: No | Yes  (Yes = passkey behavior)
  User Verification: required | preferred | discouraged
```

---

## Required Actions — Forced Completions

Required actions are tasks users must complete before they can access anything.

**Built-in required actions:**
| Action | What user must do |
|---|---|
| `UPDATE_PASSWORD` | Choose a new password |
| `VERIFY_EMAIL` | Click link in verification email |
| `CONFIGURE_TOTP` | Scan QR code in authenticator app |
| `UPDATE_PROFILE` | Fill in missing profile fields |
| `TERMS_AND_CONDITIONS` | Accept T&C (you must create the terms page) |
| `WEBAUTHN_REGISTER` | Register a passkey or security key |
| `DELETE_ACCOUNT` | (allows self-service account deletion) |

**Enable/disable globally:** Admin Console → Authentication → Required Actions

**Set on user individually:**
```bash
curl -X PUT http://keycloak:8080/admin/realms/myrealm/users/{user-id} \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "requiredActions": ["UPDATE_PASSWORD"] }'
```

**Execution during login:**
1. User enters credentials → valid
2. Keycloak checks if any required actions pending
3. If yes → redirect to required action page (before issuing tokens)
4. User completes action
5. Keycloak issues tokens

---

## Conditions (Conditional Flows)

Conditions control when an authenticator runs. Available conditions:

| Condition | Evaluates |
|---|---|
| `Condition - User Configured` | Has user set up OTP / WebAuthn credential? |
| `Condition - User Attribute` | Does user have a specific attribute value? |
| `Condition - User Role` | Does user have a specific role? |
| `Condition - Client Scope` | Did the client request a specific scope? |
| `Condition - Sub-Flow` | Nesting: run if outer condition passes |

**Example: step-up auth for sensitive operations**

Client requests scope `sensitive-op`:
```
scope=openid profile sensitive-op
```

Flow checks:
```
Condition: Condition - Client Scope
  scope: sensitive-op
  → If true: require fresh password + OTP (step-up)
  → If false: normal cookie/SSO
```

Users in an active SSO session normally skip credentials (cookie), but when they access something requiring `sensitive-op`, they must re-authenticate.

---

## Reset Credentials Flow (Forgot Password)

```
1. User clicks "Forgot password"
2. Enters email
3. Keycloak sends email with reset link (single-use, expires in X minutes)
4. User clicks link → set new password
5. Old password immediately invalid, all sessions revoked (configurable)
```

The link contains a **one-time action token**. Lifetime configured in Realm Settings → Tokens → Action Token Generated by User Lifetime.

**Email is required.** If email not configured or user has no email → password reset won't work.

---

## Registration Flow

Control what happens when a user registers (if self-registration is allowed):

```
Admin Console → Authentication → Flows → Registration

Default steps:
  1. Registration Form (collect username, email, name, password)
  2. reCAPTCHA (optional — add to prevent bots)
  3. Profile Validation (validate required fields)
  4. Password Validation (apply password policies)
  5. Register User (create in Keycloak)
  6. Send Verify Email action (if email verification required)
```

Enable self-registration: Realm Settings → Login → User registration = ON.

---

## Identity Provider Overriding Flows

When users authenticate via Google/GitHub/SAML, a separate **first login flow** runs:

```
Identity Provider First Login Flow (default: "first broker login"):
  1. Review Profile — user can confirm/complete profile from IDP
  2. Create User If Unique — if email doesn't exist → create user
  3. Handle Existing Account (ALTERNATIVE):
     ├── Confirm Link Existing Account — email/confirm to link
     └── Verify Existing Account By Email — send verification email
```

Customise this to enforce additional steps (like requiring company email domain) when users first log in via Google.

---

## Post-Authentication Actions (Execution Policy)

Some flows have a **post-authentication** hook for custom logic after successful login:
- Assign roles based on IDP attributes
- Enforce group membership rules
- Audit log the login event

Use **Script authenticators** (only if enabled — disabled by default for security):
```javascript
// runs after successful authentication
var username = user.getUsername();
var email = user.getEmail();

if (!email.endsWith("@company.com")) {
  context.failure(AuthenticationFlowError.INVALID_USER);
} else {
  context.success();
}
```

Enable scripts: `KC_FEATURES=scripts` in Keycloak startup.

---

## Assigning Flows

Flows are assigned at three levels:

1. **Realm level** (default for all clients):
   ```
   Realm Settings → Flows tab
   Browser Flow: Browser
   Direct Grant Flow: Direct Grant
   Registration Flow: Registration
   Reset Credentials Flow: Reset Credentials
   ```

2. **Client level** (override for specific client):
   ```
   Clients → {client} → Advanced → Authentication Flow Overrides
   Browser Flow: [custom flow]
   ```

3. **Identity Provider level**:
   ```
   Identity Providers → {provider} → First Login Flow
   Post Login Flow
   ```

---

## Check Your Understanding

1. What does the `Cookie` authenticator do and why is it essential for SSO?
2. A user has OTP configured. You want to skip OTP for trusted corporate IPs. What flow mechanism enables this?
3. What is the difference between `REQUIRED` and `CONDITIONAL` execution requirements?
4. A user logs into App A (SSO session created). They then visit App B (same realm). Does Keycloak ask for credentials again?
5. You want to force all users to set up Google Authenticator on their first login. Which required action and where do you configure it?
