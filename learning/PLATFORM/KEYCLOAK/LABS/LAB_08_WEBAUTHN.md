# Lab 08: WebAuthn / Passkey Authentication

**Series:** Keycloak Mastery — BioVault Platform  
**Prerequisite:** Labs 01–07  
**Time:** 75 minutes  
**Difficulty:** Intermediate

---

## Objective

Add WebAuthn/passkey authentication to BioVault so researchers can log in without a password. Keycloak has built-in WebAuthn support — you configure an authentication flow and Keycloak's JavaScript handles the browser interaction. Your FastAPI backend requires no changes at all: the resulting JWT is identical.

---

## BioVault Context

Genomic data is uniquely sensitive. A compromised password can be phished. A passkey cannot be: it is a cryptographic key pair where the private key never leaves the device. For BioVault:

- **Patients** use passkeys on their phones — they register once and log in with biometrics
- **Researchers** use passkeys on laptops — Touch ID on MacBooks, Windows Hello, or hardware keys (YubiKey)
- **Clinicians** in hospital environments use platform authenticators on managed workstations

WebAuthn was designed for exactly this threat model. It is phishing-resistant because the credential is scoped to the exact origin (domain). A fake login page at `biovault-research.com` cannot use a credential registered to `biovault.example.com`.

---

## Theory: WebAuthn Internals

Connect this to the concepts in `07_AUTHORIZATION_SERVICES.md`. The flow has two phases.

### Registration (Enrolling a Passkey)

```
User (Browser)                    Keycloak                    Authenticator (TPM/Secure Enclave)
      │                               │                                │
      │  1. Login with password        │                                │
      │──────────────────────────────>│                                │
      │                               │                                │
      │  2. "Register a security key" │                                │
      │<──────────────────────────────│                                │
      │                               │                                │
      │  3. navigator.credentials.create({                             │
      │       challenge: <random>,    │                                │
      │       rp: { name, id },       │                                │
      │       user: { id, name },     │                                │
      │       pubKeyCredParams: ...   │                                │
      │     })                        │                                │
      │──────────────────────────────────────────────────────────────>│
      │                               │                                │
      │                               │  Generate key pair (RSA/EC)   │
      │                               │  Private key: STORED HERE      │
      │                               │  (never exported)              │
      │                               │                                │
      │  4. { credentialId, publicKey, attestation }                   │
      │<──────────────────────────────────────────────────────────────│
      │                               │                                │
      │  5. Send to Keycloak          │                                │
      │──────────────────────────────>│                                │
      │                               │  Store: credentialId + publicKey
      │                               │  Linked to user account        │
      │  6. Registration complete     │                                │
      │<──────────────────────────────│                                │
```

What Keycloak stores per credential:
- `credentialId`: a handle to identify which key to use
- `publicKey`: the COSE-encoded EC public key
- `signCount`: a monotonically increasing counter (detects cloned authenticators)
- `aaguid`: authenticator type identifier (can distinguish YubiKey from Touch ID)

### Authentication (Using a Passkey)

```
User (Browser)                    Keycloak                    Authenticator
      │                               │                                │
      │  1. Enter username (or none   │                                │
      │     for resident key)         │                                │
      │──────────────────────────────>│                                │
      │                               │                                │
      │  2. WebAuthn challenge        │                                │
      │<──────────────────────────────│                                │
      │                               │                                │
      │  3. navigator.credentials.get({                                │
      │       challenge: <from KC>,   │                                │
      │       allowCredentials: [...] │                                │
      │     })                        │                                │
      │──────────────────────────────────────────────────────────────>│
      │                               │                                │
      │                               │  Sign challenge with private key
      │                               │  Increment sign counter        │
      │                               │                                │
      │  4. { signature, authData }   │                                │
      │<──────────────────────────────────────────────────────────────│
      │                               │                                │
      │  5. Send to Keycloak          │                                │
      │──────────────────────────────>│                                │
      │                               │                                │
      │                               │  Verify: signature valid?      │
      │                               │  sign_count > stored_count?    │
      │                               │  Update stored sign_count      │
      │                               │                                │
      │  6. JWT issued                │                                │
      │<──────────────────────────────│                                │
```

The `signCount` check is the clone detection mechanism: if you clone a physical authenticator, the original and the clone will both start incrementing from the same number. Keycloak sees a count lower than expected and flags it.

---

## Part 1: Keycloak WebAuthn Setup

### 1.1 Enable WebAuthn Policy

In your `biovault` realm:

1. **Realm Settings** → **Authentication** → **WebAuthn Policy** tab
2. Configure:

| Setting                      | Value               | Reason                                      |
|------------------------------|---------------------|---------------------------------------------|
| Relying Party Entity Name    | BioVault            | Displayed to user during registration       |
| Relying Party ID             | localhost           | Must match the domain serving the app       |
| Signature Algorithms         | ES256, RS256        | Broad authenticator compatibility           |
| Attestation Conveyance       | none                | "none" = privacy-preserving, no device ID   |
| Authenticator Attachment     | platform            | Use built-in (Touch ID, Windows Hello)      |
| Require Resident Key         | No (for now)        | We'll change this later for usernameless    |
| User Verification            | required            | Force biometric/PIN — don't allow tap-only  |

> Note on Relying Party ID: In production this is `biovault.example.com`. For local dev, `localhost` works because WebAuthn treats `localhost` as a secure origin. Any other non-HTTPS hostname will fail.

### 1.2 Create a WebAuthn Authentication Flow

You'll create a new browser flow that replaces the password step with WebAuthn.

**Path:** Authentication → Flows → **Create flow**

**Flow name:** BioVault WebAuthn Browser

**Steps to add:**

1. Click **Add step**
2. Add **Cookie** (executes first; if session cookie exists, skip everything else)
   - Requirement: **Alternative**

3. Add **Identity Provider Redirector** (for social/SAML login)
   - Requirement: **Alternative**

4. Add sub-flow: **Forms** (Requirement: **Alternative**)
   - Inside Forms, add:
     1. **Username Form** — Requirement: **Required**
     2. **WebAuthn Authenticator** — Requirement: **Required**

The resulting flow:

```
BioVault WebAuthn Browser
├── Cookie [Alternative]
├── Identity Provider Redirector [Alternative]
└── Forms [Alternative]
    ├── Username Form [Required]
    └── WebAuthn Authenticator [Required]
```

This flow asks for username, then presents the WebAuthn challenge. There is no password step. Users who haven't registered a passkey will be unable to log in — that's intentional, but see the fallback section below.

### 1.3 Assign the Flow to the Browser Binding

1. Go to **Authentication** → **Bindings** tab
2. **Browser Flow** → select **BioVault WebAuthn Browser**
3. Click **Save**

### 1.4 Password + WebAuthn Required Flow (Recommended for Initial Rollout)

For a rollout where users start with passwords and are prompted to register a passkey:

```
BioVault MFA Browser
├── Cookie [Alternative]
├── Identity Provider Redirector [Alternative]
└── Forms [Alternative]
    ├── Username Form [Required]
    ├── Password Form [Required]
    └── WebAuthn Authenticator [Required]  ← second factor
```

This is "WebAuthn as a second factor." After completing it, you can remove the password step once all users have registered.

### 1.5 Enable WebAuthn Required Action

This is what prompts users to register a passkey after their first login.

1. **Authentication** → **Required Actions** tab
2. Find **Webauthn Register** → toggle **Enabled** ON
3. Toggle **Default Action** ON — this means new users are automatically prompted to register a passkey

---

## Part 2: Testing with Chrome Virtual Authenticator

WebAuthn requires a secure origin (HTTPS or `localhost`). In a development setup with Keycloak on `http://localhost:8080`, this works because `localhost` is special-cased. If you're running on a non-localhost hostname, you need HTTPS (see Part 5).

### 2.1 Enable Virtual Authenticator in Chrome

1. Open Chrome DevTools (F12)
2. Click the `>>` overflow menu → **WebAuthn**
   - If not visible: DevTools → Settings (gear icon) → Experiments → "WebAuthn Tab"
3. Check **Enable virtual authenticator environment**
4. Click **Add authenticator**:
   - **Protocol:** ctap2
   - **Transport:** internal
   - **Supports resident keys:** checked
   - **Supports user verification:** checked

The virtual authenticator simulates a platform authenticator like Touch ID. It stores credentials in DevTools memory.

### 2.2 Register a Passkey (First Login)

1. Open `http://localhost:8080/realms/biovault/account/`
2. Log in with an existing username and password
3. Keycloak redirects to the required actions page
4. **Set up Security Key** prompt appears
5. Click **Register**
6. The browser calls `navigator.credentials.create()` — the virtual authenticator intercepts it
7. A "New credential" appears in the DevTools WebAuthn panel
8. Keycloak stores the credential ID and public key
9. You're now logged in with a registered passkey

### 2.3 Log In with Passkey (Subsequent Logins)

1. Log out
2. Go to `http://localhost:8080/realms/biovault/account/`
3. Enter your username → click Next
4. The WebAuthn Authenticator step triggers
5. The browser calls `navigator.credentials.get()`
6. Virtual authenticator signs the challenge
7. Keycloak verifies — you are logged in, no password entered

### 2.4 Inspect the Token

The token issued after WebAuthn login is identical in structure to a password login token. The only difference you might see: an `acr` (Authentication Context Class Reference) claim that indicates the authentication strength.

For WebAuthn with user verification: `acr: "urn:mace:incommon:iap:silver"` (or similar, depending on your ACR mapping configuration).

In Keycloak you can configure custom ACR values per authentication flow.

---

## Part 3: Resident Keys — True Usernameless Login

With resident keys (discoverable credentials), the credential is stored on the authenticator indexed by the relying party. The user doesn't need to type a username.

### 3.1 Update WebAuthn Policy for Resident Keys

**Realm Settings** → **Authentication** → **WebAuthn Policy**:
- **Require Resident Key:** Yes

### 3.2 Create Usernameless Flow

```
BioVault Usernameless Browser
├── Cookie [Alternative]
├── Identity Provider Redirector [Alternative]
└── WebAuthn Authenticator — Usernameless [Required]
```

Add a new step: **WebAuthn Authenticator - Usernameless Security Key** (this is a separate authenticator type in Keycloak 22+).

When the user clicks "Sign in with passkey," Keycloak calls `navigator.credentials.get()` with an empty `allowCredentials` array. The authenticator presents all matching resident credentials for `localhost` (or your domain). The user picks one. Keycloak receives the credential, looks up which user it belongs to, and issues the token.

### 3.3 Update Virtual Authenticator

Make sure the virtual authenticator has **Supports resident keys** checked (you checked this in Part 2). Re-register a credential with resident keys enabled — the credential needs to be re-created with the new policy.

---

## Part 4: Frontend Conditional UI

Your frontend should detect whether the browser supports WebAuthn and show the appropriate login option.

### 4.1 Feature Detection

```javascript
// In your login page JavaScript:

function isWebAuthnAvailable() {
  return (
    window.PublicKeyCredential !== undefined &&
    typeof window.PublicKeyCredential === 'function'
  );
}

function isConditionalMediationAvailable() {
  // Conditional UI = the browser auto-fills passkey suggestions in username field
  return (
    window.PublicKeyCredential &&
    window.PublicKeyCredential.isConditionalMediationAvailable &&
    window.PublicKeyCredential.isConditionalMediationAvailable()
  );
}
```

### 4.2 Login Page Logic

```html
<!DOCTYPE html>
<html>
<head>
  <title>BioVault — Sign In</title>
</head>
<body>
  <div id="login-container">
    <!-- Passkey button: shown only if WebAuthn available -->
    <div id="passkey-login" style="display:none;">
      <button onclick="loginWithPasskey()">
        Sign in with passkey
      </button>
      <p>Use Touch ID, Face ID, or a security key</p>
    </div>
    
    <div id="separator" style="display:none;">— or —</div>
    
    <!-- Password fallback: always available -->
    <div id="password-login">
      <a href="/auth/login">Sign in with password</a>
    </div>
  </div>

  <script>
    // On page load, detect capabilities
    document.addEventListener('DOMContentLoaded', async () => {
      if (isWebAuthnAvailable()) {
        document.getElementById('passkey-login').style.display = 'block';
        document.getElementById('separator').style.display = 'block';
      }
    });

    function isWebAuthnAvailable() {
      return (
        window.PublicKeyCredential !== undefined &&
        typeof window.PublicKeyCredential === 'function'
      );
    }

    function loginWithPasskey() {
      // Redirect to Keycloak with a hint to use the passkey flow
      // Keycloak handles the WebAuthn challenge internally
      const params = new URLSearchParams({
        client_id: 'biovault-frontend',
        redirect_uri: window.location.origin + '/auth/callback',
        response_type: 'code',
        scope: 'openid profile email',
        code_challenge_method: 'S256',
        code_challenge: generateCodeChallenge(), // your PKCE implementation
      });
      
      window.location.href = 
        `http://localhost:8080/realms/biovault/protocol/openid-connect/auth?${params}`;
      
      // Keycloak's own login page handles the WebAuthn UI
      // You're redirecting to the Keycloak login page, which now uses WebAuthn flow
    }

    // For true inline passkey (without redirect to Keycloak login page),
    // you would use Keycloak's JavaScript adapter or a direct WebAuthn API call.
    // The redirect pattern is simpler and works fine for most use cases.
    
    function generateCodeChallenge() {
      // Implement PKCE — covered in Lab 03
      return 'your-pkce-code-challenge';
    }
  </script>
</body>
</html>
```

### 4.3 FastAPI: No Changes Required

This is the elegance of having Keycloak handle WebAuthn. Your FastAPI backend validates the JWT and checks claims — it does not know or care whether the user authenticated with a password or a passkey. The token is the same.

The only optional enhancement: check the `acr` claim if you want to enforce stronger authentication for sensitive endpoints.

```python
# Optional: require WebAuthn-strength authentication for sensitive endpoints
async def require_webauthn_acr(
    token: Annotated[TokenData, Depends(get_current_token)]
) -> TokenData:
    """
    Require that the token was obtained via WebAuthn (or equivalent strong auth).
    ACR values are configured in Keycloak Authentication → Browser Flow → Advanced Settings.
    """
    acr = token.raw_claims.get("acr", "")
    # Example ACR value for WebAuthn with user verification:
    webauthn_acr_values = {"urn:mace:incommon:iap:silver", "webauthn"}
    
    if acr not in webauthn_acr_values:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="This operation requires passkey authentication",
        )
    return token
```

---

## Part 5: HTTPS for Non-Localhost Environments

WebAuthn is restricted to secure origins by the browser. `localhost` is special-cased as secure. Any other hostname requires HTTPS, including `127.0.0.1` (that is NOT treated as secure by modern browsers).

### 5.1 Generate a Self-Signed Certificate

```bash
# Generate self-signed cert for local dev
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout biovault-dev.key \
  -out biovault-dev.crt \
  -days 365 \
  -subj "/C=US/ST=Dev/L=Local/O=BioVault/CN=biovault.local" \
  -addext "subjectAltName=DNS:biovault.local,DNS:localhost,IP:127.0.0.1"

# Trust the cert in your OS:
# macOS:  sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain biovault-dev.crt
# Linux:  sudo cp biovault-dev.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates
# Windows: certlm.msc → Trusted Root Certification Authorities → Import
```

### 5.2 Update Keycloak to Use HTTPS

```yaml
# docker-compose.yml addition for Keycloak HTTPS:
keycloak:
  image: quay.io/keycloak/keycloak:24.0
  command: start-dev
  environment:
    KC_HTTPS_CERTIFICATE_FILE: /opt/keycloak/conf/biovault-dev.crt
    KC_HTTPS_CERTIFICATE_KEY_FILE: /opt/keycloak/conf/biovault-dev.key
    KC_HTTPS_PORT: 8443
  volumes:
    - ./certs/biovault-dev.crt:/opt/keycloak/conf/biovault-dev.crt:ro
    - ./certs/biovault-dev.key:/opt/keycloak/conf/biovault-dev.key:ro
  ports:
    - "8080:8080"    # HTTP (for admin, non-WebAuthn)
    - "8443:8443"    # HTTPS (for WebAuthn)
```

### 5.3 Update Relying Party ID

If you switch from `localhost` to `biovault.local`:
- Update `/etc/hosts`: `127.0.0.1  biovault.local`
- Update Keycloak WebAuthn Policy → Relying Party ID: `biovault.local`
- All existing passkey registrations become invalid (the RP ID is bound at registration time)

---

## Part 6: Common Issues and Fixes

### Issue: "NotAllowedError: The operation either timed out or was not allowed"

**Cause:** User cancelled the dialog, or the authenticator wasn't available.  
**Fix:** Handle gracefully in UI, offer password fallback.

### Issue: Credentials don't work after changing Relying Party ID

**Cause:** Passkey credentials are cryptographically bound to the RP ID at registration. Changing the RP ID invalidates all existing credentials.  
**Fix:** Never change the RP ID in production. For dev, delete the virtual authenticator and re-register.

### Issue: "SecurityError: The relying party ID is not a registrable domain suffix"

**Cause:** You're accessing Keycloak via IP address (e.g., `192.168.1.10`) and set that as the RP ID.  
**Fix:** Use a hostname. Map the IP to a name in `/etc/hosts`. WebAuthn requires domain names, not IPs.

### Issue: "InvalidStateError: An authenticator was previously registered"

**Cause:** Trying to register the same authenticator twice for the same user.  
**Fix:** Expected behavior. User is already registered. Keycloak will show an error if you try to register the same credential again — which is correct.

### Issue: sign_count mismatch warning in Keycloak logs

**Cause:** The authenticator's sign count went backwards, indicating a potential clone.  
**What Keycloak does by default:** Logs a warning but continues.  
**How to reject clones:** WebAuthn Policy → **Acceptable AAGUIDs** — add the AAGUID of your trusted authenticators, reject unknown ones. Or configure Keycloak to fail on sign count regression (advanced configuration).

---

## Exercises

1. **Full WebAuthn registration flow:** Following Part 1, create the WebAuthn flow. Log in as an existing user, register a passkey using the Chrome virtual authenticator. Screenshot the credential appearing in the DevTools WebAuthn panel.

2. **Passwordless login:** Log out, log back in using only username + the virtual authenticator. Confirm you are logged in without entering a password.

3. **Token inspection:** After WebAuthn login, inspect the JWT. Compare it to a password-login JWT. What is identical? What is different (look at `acr`)?

4. **Resident key flow:** Configure resident keys in the WebAuthn policy. Re-register a credential. Create a flow that asks for no username. Test the usernameless login.

5. **Frontend feature detection:** Write the JavaScript from Part 4. Open the browser console and call `isWebAuthnAvailable()`. If you're on localhost, it should return `true`.

6. **Fallback for non-WebAuthn browsers:** Create a second authentication flow that is password-only. Configure it as an alternative flow. In a browser with WebAuthn disabled (use a browser flag or private window with virtual authenticator disabled), confirm the user can still log in with password.

---

## Key Takeaways

- WebAuthn is fully handled by Keycloak — you configure a flow and Keycloak's built-in JS does the rest
- Your FastAPI backend requires zero changes — the JWT output is the same
- Passkeys are phishing-resistant: they are domain-scoped cryptographic keys, not shareable secrets
- Registration requires user verification (biometric or PIN) — this is what separates passkeys from basic presence-only keys
- The sign count is a clone detection mechanism — monitor Keycloak logs for warnings
- WebAuthn requires HTTPS (except `localhost`) — plan your dev/prod environments accordingly
- Resident keys enable true usernameless login — the credential itself carries the user identity

---

## References

- WebAuthn Specification: https://www.w3.org/TR/webauthn-3/
- Keycloak WebAuthn Documentation: https://www.keycloak.org/docs/latest/server_admin/#webauthn
- WebAuthn.io (test site): https://webauthn.io
- FIDO Alliance Device Onboarding: https://fidoalliance.org/
- Chrome DevTools Virtual Authenticator: https://developer.chrome.com/docs/devtools/webauthn/
