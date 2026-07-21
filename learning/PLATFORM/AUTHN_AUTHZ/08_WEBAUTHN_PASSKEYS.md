# WebAuthn and Passkeys — Deep

> **The phishing problem:** Passwords can be stolen by phishing because they're sent to a server — a fake server receives them just as well as the real one. WebAuthn credentials are mathematically bound to the origin (domain). A credential registered at `biovault.io` cannot be used at `b1ovault.io`. Phishing is cryptographically impossible, not just harder.

---

## The FIDO2 Stack

```
┌─────────────────────────────────────────────────┐
│         Browser / Application                   │
│  JavaScript API: navigator.credentials.create() │  ← WebAuthn API (W3C standard)
│                  navigator.credentials.get()    │
└─────────────────────────┬───────────────────────┘
                          │ CTAP2 protocol
                          ▼
┌─────────────────────────────────────────────────┐
│         Authenticator                           │
│  Platform: Touch ID, Face ID, Windows Hello     │  ← Built into device
│  Roaming: YubiKey, Titan Key                    │  ← External hardware key
│  Hybrid: Phone via Bluetooth                    │  ← Passkey synced to phone
└─────────────────────────┬───────────────────────┘
                          │ Private key operation
                          ▼
┌─────────────────────────────────────────────────┐
│         Secure Enclave / HSM                    │
│  Private key generated, stored, never leaves    │
└─────────────────────────────────────────────────┘
```

**FIDO2 = WebAuthn + CTAP2:**
- **WebAuthn (Web Authentication API):** W3C specification. Defines the JavaScript API and the data structures exchanged between browser and server.
- **CTAP2 (Client-to-Authenticator Protocol 2):** FIDO Alliance specification. Defines how the browser/platform communicates with hardware authenticators (USB, NFC, BLE).

Together they form FIDO2. The previous generation was FIDO U2F (second factor only). FIDO2 supports both second-factor AND primary authentication.

---

## Authenticator Types

### Platform Authenticators

Built into the device. Cannot be used on a different device.

- **macOS/iOS:** Touch ID, Face ID (Secure Enclave)
- **Windows:** Windows Hello (TPM)
- **Android:** Fingerprint, Face (StrongBox or TEE)

**Characteristics:**
- Tied to one device — not portable
- Very convenient (built-in biometric)
- If device is lost, credential is lost (mitigated by passkey sync)

### Roaming Authenticators

External hardware devices. Can be used across devices.

- **YubiKey** (Yubico) — USB-A, USB-C, NFC, Lightning
- **Titan Key** (Google) — USB-A, USB-C, Bluetooth, NFC
- **SoloKey** — open source

**Characteristics:**
- Cross-device — bring your YubiKey anywhere
- Physical possession required (strong second factor)
- No biometric on basic models (user presence = touch the key)
- Some have PIN protection (user verification)

### Hybrid / Cross-Device Authentication

Phone as authenticator for a desktop browser. Uses Bluetooth proximity check to prevent remote attacks.

```
Desktop browser: shows QR code
User: scans with phone
Phone: uses platform authenticator (Face ID)
Phone → Desktop: CTAP2 over Bluetooth
Desktop → Server: WebAuthn response
```

This enables: "I have a passkey on my iPhone. Use it to sign in on my Windows desktop."

---

## Public Key Cryptography in WebAuthn

**No shared secret.** Each credential is a key pair:

```
Registration:
  Authenticator generates:
    private_key → stored in Secure Enclave, NEVER leaves
    public_key  → sent to server

Server stores:
  credential_id  (opaque identifier for this credential)
  public_key     (used to verify signatures)
  sign_count     (replay detection)
  user_id

Authentication:
  Server → authenticator: challenge (random bytes)
  Authenticator signs challenge with private_key
  Server verifies with stored public_key

Attacker breaches server:
  Gets: credential_id + public_key
  Cannot forge signatures without private_key
  Server database breach yields nothing usable
```

---

## Registration Ceremony — Complete Walkthrough

```
1. SERVER: Generate challenge
   challenge = random 32 bytes (cryptographically secure)
   Store challenge in server-side session (not cookie, server-side)

2. SERVER → CLIENT: PublicKeyCredentialCreationOptions
   {
     "challenge": "<base64url(32 random bytes)>",
     "rp": {
       "id": "biovault.io",     ← Relying Party ID = domain
       "name": "BioVault"
     },
     "user": {
       "id": "<base64url(user UUID)>",   ← opaque user handle
       "name": "alice@mit.edu",
       "displayName": "Alice Smith"
     },
     "pubKeyCredParams": [
       {"type": "public-key", "alg": -7},   ← ES256 (preferred)
       {"type": "public-key", "alg": -257}  ← RS256 (broader compatibility)
     ],
     "authenticatorSelection": {
       "authenticatorAttachment": "platform",     ← "cross-platform" for roaming
       "userVerification": "required",             ← biometric/PIN required
       "residentKey": "preferred"                  ← store as discoverable credential
     },
     "attestation": "none",    ← "direct" if you need to verify authenticator type
     "timeout": 60000
   }

3. CLIENT: navigator.credentials.create(options)
   Browser sends to authenticator via CTAP2

4. AUTHENTICATOR:
   a. Displays prompt: "Register with BioVault? Touch to confirm" (user presence)
   b. If userVerification=required: requests biometric/PIN
   c. Generates key pair for this credential:
      private_key → stored in Secure Enclave/TPM
      public_key
   d. Generates credential_id (opaque, random)
   e. Builds authData (authenticator data):
      rpIdHash     = SHA256("biovault.io") [32 bytes]
      flags        = UP (user present) | UV (user verified) | AT (attestation data)
      signCount    = 0 (initial)
      aaguid       = authenticator type identifier [16 bytes]
      credIdLen    = length of credential_id [2 bytes]
      credId       = credential_id
      credPubKey   = COSE-encoded public_key
   f. Builds attestationObject:
      {
        "fmt": "none",        ← attestation format
        "attStmt": {},        ← attestation statement (empty for "none")
        "authData": <authData bytes>
      }
   g. Builds clientDataJSON:
      {
        "type": "webauthn.create",
        "challenge": "<base64url(challenge)>",
        "origin": "https://biovault.io",
        "crossOrigin": false
      }

5. CLIENT → SERVER: AuthenticatorAttestationResponse
   {
     "id":         "<base64url(credential_id)>",
     "rawId":      <credential_id bytes>,
     "type":       "public-key",
     "response": {
       "attestationObject": <bytes>,
       "clientDataJSON":    <bytes>
     }
   }

6. SERVER VERIFICATION:
   a. Decode clientDataJSON
   b. Verify type == "webauthn.create"
   c. Verify challenge matches stored session challenge (one-time use)
   d. Verify origin == "https://biovault.io"
   e. Decode attestationObject → extract fmt, attStmt, authData
   f. Verify authData.rpIdHash == SHA256("biovault.io")
   g. Verify UP flag is set (user presence confirmed)
   h. If userVerification=required: verify UV flag is set
   i. Extract credentialPublicKey from authData
   j. If fmt != "none": verify attestation statement (chain to FIDO MDS)
   k. STORE: credential_id + public_key + signCount=0 + user_id

7. SERVER: registration complete
```

---

## Authentication Ceremony — Complete Walkthrough

```
1. SERVER: Generate challenge
   challenge = random 32 bytes
   Store in session

2. SERVER → CLIENT: PublicKeyCredentialRequestOptions
   {
     "challenge": "<base64url(challenge)>",
     "rpId": "biovault.io",
     "allowCredentials": [
       {
         "type": "public-key",
         "id": "<credential_id>",        ← if known (non-resident key)
         "transports": ["internal"]      ← hint to browser
       }
     ],
     "userVerification": "required",
     "timeout": 60000
   }
   Note: for resident keys (passkeys), omit allowCredentials
         → authenticator selects from stored credentials

3. CLIENT: navigator.credentials.get(options)

4. AUTHENTICATOR:
   a. User presence check (touch/presence)
   b. User verification check (biometric/PIN) if required
   c. Look up credential by rpId + credential_id
   d. Build authData:
      rpIdHash    = SHA256("biovault.io")
      flags       = UP | UV
      signCount   = previous_count + 1  ← INCREMENTED
   e. Build clientDataJSON:
      {
        "type": "webauthn.get",
        "challenge": "<base64url(challenge)>",
        "origin": "https://biovault.io"
      }
   f. signature = sign(authData || SHA256(clientDataJSON)) using private_key

5. CLIENT → SERVER: AuthenticatorAssertionResponse
   {
     "id":   "<credential_id>",
     "type": "public-key",
     "response": {
       "authenticatorData": <authData bytes>,
       "clientDataJSON":    <clientDataJSON bytes>,
       "signature":         <signature bytes>,
       "userHandle":        <user_id bytes>  ← for resident keys
     }
   }

6. SERVER VERIFICATION:
   a. Decode clientDataJSON
   b. Verify type == "webauthn.get"
   c. Verify challenge matches stored session challenge
   d. Verify origin == "https://biovault.io"
   e. Decode authenticatorData
   f. Verify rpIdHash == SHA256("biovault.io")
   g. Verify UP flag set
   h. If required: verify UV flag set
   i. Verify: signature over (authData || SHA256(clientDataJSON)) using stored public_key
   j. Verify signCount > stored_signCount  ← REPLAY DETECTION
   k. Update stored_signCount to new value
   l. User is authenticated — create session
```

---

## Resident Keys / Passkeys

### Regular Credential

Server must send `allowCredentials` with the specific credential_id. This requires knowing the username first.

```
User flow:
  1. Enter username
  2. Server looks up credential_ids for this user
  3. Send allowCredentials with those IDs
  4. Authenticator finds matching key → signs
```

### Resident Key (Discoverable Credential)

The credential is stored ON the authenticator by credential_id, linked to the rpId and userHandle. The server sends empty `allowCredentials`.

```
User flow:
  1. Click "Sign in with passkey" (no username)
  2. Server sends empty allowCredentials
  3. Authenticator shows available credentials for biovault.io
  4. User selects → authenticator sends userHandle
  5. Server maps userHandle → user account
```

### Passkeys = Synced Resident Keys

Apple iCloud Keychain, Google Password Manager, and Windows Hello sync resident keys across devices. A passkey created on an iPhone is available on an iPad and MacBook.

```
iPhone: registers passkey for biovault.io
       → stored in iCloud Keychain (encrypted, synced)

MacBook: "Sign in with passkey"
         → macOS shows available passkeys from iCloud
         → user selects alice@mit.edu
         → authenticates with Touch ID
         → same credential signs the challenge
```

**Security tradeoff:** Passkey sync is convenient and provides backup (no lock-out if device lost), but the credential is now as secure as the sync account (iCloud, Google, Microsoft). For highly sensitive operations, hardware security keys (non-synced) are still preferred.

---

## Attestation — Proving the Authenticator is Genuine

Most applications should use `attestation: "none"`. Here's what attestation is for and when you'd want it.

**What attestation proves:** The authenticator that created this credential is a specific, genuine model (e.g., "This is a YubiKey 5 with FIDO2 certification").

**Attestation formats:**
- `none` — No attestation. The authenticator is real, but we don't know which type.
- `packed` — General format used by many authenticators. The authenticator signs its own certificate.
- `tpm` — Trusted Platform Module attestation. Windows Hello.
- `android-key` — Android StrongBox/TEE attestation.
- `apple` — Apple's attestation for Touch ID, Face ID.
- `fido-u2f` — Legacy FIDO U2F format.

**FIDO MDS (Metadata Service):** FIDO Alliance maintains a database of certified authenticator types with their certificates. Attestation chains to this database.

**When to require attestation:** Enterprise scenarios where you must ensure employees use company-approved YubiKeys, not just any phone.

**For BioVault:** `attestation: "none"` is appropriate. We care that the user authenticated with their device — not which specific device model it is. Attestation would add complexity with no benefit for our threat model.

---

## WebAuthn in Keycloak

### Setup

```
Authentication → Flows → Browser (copy it — don't edit the built-in)
  Create: "BioVault Browser" flow

Steps:
  Cookie (ALTERNATIVE)          ← allows SSO via session cookie
  ↓
  WebAuthn Authenticator (ALTERNATIVE)  ← WebAuthn as primary factor
  ↓
  Forms (ALTERNATIVE)
    ├── Username/Password Form (REQUIRED)
    └── WebAuthn (REQUIRED)   ← WebAuthn as second factor
```

**Mode 1: WebAuthn as 2FA (common)**
- User enters username + password
- If WebAuthn registered: prompted for WebAuthn touch
- Flow: Username → Password → WebAuthn

**Mode 2: WebAuthn as sole authenticator (true passwordless)**
- User just uses passkey/security key
- Flow: Username → WebAuthn (no password)
- Requires resident key for completely usernameless flow

### WebAuthn Policy (in Keycloak)

```
Authentication → WebAuthn Policy:
  Signature Algorithms: ES256 (preferred), RS256 (fallback)
  Relying Party ID: biovault.io
  Relying Party Name: BioVault Genomics
  Attestation Conveyance: none
  Authenticator Attachment: platform (for passkeys) | cross-platform (for hardware keys)
  User Verification: Required
  Require Resident Key: Preferred (Required for truly passwordless)
  Acceptable AAGUIDs: (leave empty to accept all certified authenticators)
```

---

## Python Implementation (py_webauthn)

```python
from webauthn import generate_registration_options, verify_registration_response
from webauthn import generate_authentication_options, verify_authentication_response
from webauthn.helpers.structs import (
    PublicKeyCredentialDescriptor, AuthenticatorAttachment,
    ResidentKeyRequirement, UserVerificationRequirement, AttestationConveyancePreference
)

# REGISTRATION
@app.get("/webauthn/register/options")
async def registration_options(user: TokenData = Depends(get_current_user)):
    options = generate_registration_options(
        rp_id="biovault.io",
        rp_name="BioVault",
        user_id=user.sub.encode(),
        user_name=user.email,
        user_display_name=user.name,
        attestation=AttestationConveyancePreference.NONE,
        authenticator_selection=AuthenticatorSelectionCriteria(
            authenticator_attachment=AuthenticatorAttachment.PLATFORM,
            resident_key=ResidentKeyRequirement.PREFERRED,
            user_verification=UserVerificationRequirement.REQUIRED,
        ),
    )
    # Store challenge in session
    session["webauthn_challenge"] = options.challenge
    return options

@app.post("/webauthn/register")
async def register_credential(
    body: RegistrationResponse,
    user: TokenData = Depends(get_current_user)
):
    expected_challenge = session.pop("webauthn_challenge")
    verification = verify_registration_response(
        credential=body,
        expected_challenge=expected_challenge,
        expected_rp_id="biovault.io",
        expected_origin="https://biovault.io",
        require_user_verification=True,
    )
    # Store credential
    await db.store_credential(
        user_id=user.sub,
        credential_id=verification.credential_id,
        public_key=verification.credential_public_key,
        sign_count=verification.sign_count,
        attestation_type=verification.attestation_type,
    )
    return {"status": "registered"}

# AUTHENTICATION
@app.get("/webauthn/auth/options")
async def authentication_options(username: str | None = None):
    credentials = []
    if username:
        user = await db.get_user_by_email(username)
        if user:
            creds = await db.get_credentials(user.id)
            credentials = [PublicKeyCredentialDescriptor(id=c.credential_id) for c in creds]

    options = generate_authentication_options(
        rp_id="biovault.io",
        allow_credentials=credentials,  # empty = discoverable credentials
        user_verification=UserVerificationRequirement.REQUIRED,
    )
    session["webauthn_challenge"] = options.challenge
    return options

@app.post("/webauthn/auth")
async def authenticate_credential(body: AuthenticationResponse):
    expected_challenge = session.pop("webauthn_challenge")
    user_handle = body.response.user_handle
    user = await db.get_user_by_id(user_handle)
    credential = await db.get_credential(body.id)

    verification = verify_authentication_response(
        credential=body,
        expected_challenge=expected_challenge,
        expected_rp_id="biovault.io",
        expected_origin="https://biovault.io",
        credential_public_key=credential.public_key,
        credential_current_sign_count=credential.sign_count,
        require_user_verification=True,
    )

    # Update sign count (replay detection)
    await db.update_sign_count(credential.id, verification.new_sign_count)

    # Issue session / redirect to Keycloak (if using Keycloak for WebAuthn)
    return create_session(user)
```

---

## Security Properties

| Property | How WebAuthn Achieves It |
|---|---|
| Phishing resistance | Credentials bound to `rp.id` — cannot be used at a different origin |
| No server-side secrets | Server stores only public key — a breach yields nothing usable |
| No password reuse | Each site gets a unique key pair |
| Replay resistance | Challenge (per-session random bytes) + signCount (monotonically increasing) |
| Man-in-the-middle resistance | TLS required + origin binding (browser enforces HTTPS for WebAuthn) |
| Cloning resistance | Private key in Secure Enclave/TPM — designed to be non-extractable |

---

## Check Your Understanding

1. Alice registers a passkey on her iPhone. Her phone is stolen. Explain what the attacker can and cannot do. What must they have to use the passkey?
2. Explain the sign count mechanism. A YubiKey has sign_count=42 stored on the server. A WebAuthn authentication arrives with sign_count=38. What does this mean and what should your server do?
3. Why does WebAuthn bind credentials to the origin (`rp.id`)? Walk through a phishing scenario: attacker sets up `b1ovault.io`. Why can't they use Alice's legitimate `biovault.io` credential?
4. What is the difference between `userVerification=required` and `userVerification=preferred`? When would you choose each in BioVault?
5. You're building a "high-stakes" endpoint: `DELETE /genomes/{id}`. Should you require re-authentication even if the user has an active session? If so, how would you implement this with WebAuthn?
