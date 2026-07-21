# Lab 06 — Identity Federation: GitHub Social Login + SAML Hospital IdP

> **Objective:** Connect BioVault to two external identity sources. Part 1: GitHub as an OIDC social login for researchers. Part 2: A second Keycloak instance simulating a hospital SAML IdP, so hospital employees can log in to BioVault using their hospital credentials. Part 3: Map federated user attributes (institution, department) into Keycloak user attributes and make them available in the JWT.

---

## Learning Outcomes

By the end of this lab you will be able to:
- Configure GitHub as an OAuth2/OIDC Identity Provider in Keycloak
- Understand and configure the "first broker login" flow for new federated users
- Map GitHub profile claims to Keycloak user attributes
- Run two Keycloak instances — one acting as a SAML Service Provider, one as a SAML IdP
- Configure a SAML 2.0 Identity Provider in Keycloak including metadata exchange
- Map SAML assertion attributes (employee_id, department) to Keycloak user attributes
- Make all federated attributes available in the JWT via protocol mappers

---

## Prerequisites

- Labs 01–03 complete (biovault realm configured, RBAC working)
- `06_FEDERATION.md` read in full
- A GitHub account for Part 1
- Port 8080, 8081, and 8000 available

---

## Theory Recap

Identity federation allows your users to authenticate with their existing credentials from an external provider — GitHub, Google, Active Directory, or another institution's login system — without creating a new password in BioVault. Keycloak acts as an identity broker: it speaks OAuth2/OIDC to GitHub and speaks SAML to the hospital IdP, then translates everything into standard Keycloak OIDC tokens that your FastAPI sees. Your API never knows or cares which external provider the user came from — it just sees a Keycloak JWT with roles and attributes. The key challenge is attribute mapping: the external provider uses different claim names, so you configure mappers that translate `github_username` → Keycloak `username`, and `hospitalEmployeeId` → Keycloak `employee_id`.

---

## Project Layout

```
lab06/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py      (from Lab 02 with additions)
├── hospital-idp/
│   └── realm-export.json  ← pre-configured HospitalIdP realm
```

---

## Docker Compose — Two Keycloak Instances

```yaml
version: "3.9"

services:
  # BioVault Keycloak — the SP (Service Provider) for SAML
  # and the OIDC Auth Server for your app
  keycloak-biovault:
    image: quay.io/keycloak/keycloak:24.0
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_HTTP_PORT: 8080
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:8080/realms/master || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    networks:
      - biovault

  # Hospital IdP — runs its own Keycloak as a SAML IdP
  # In a real scenario this is the hospital's existing authentication system
  # We simulate it with a second Keycloak instance on a different port
  keycloak-hospital:
    image: quay.io/keycloak/keycloak:24.0
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_HTTP_PORT: 8081
    ports:
      - "8081:8081"
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:8081/realms/master || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 30s
    networks:
      - biovault

  biovault-api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      KEYCLOAK_INTERNAL_URL: http://keycloak-biovault:8080
      KEYCLOAK_PUBLIC_URL: http://localhost:8080
      REALM: biovault
      CLIENT_ID: biovault-frontend
      REDIRECT_URI: http://localhost:8000/callback
      SECRET_KEY: "dev-secret-key-change-in-production"
    depends_on:
      keycloak-biovault:
        condition: service_healthy
    networks:
      - biovault

networks:
  biovault:
    driver: bridge
```

---

## Part 1 — GitHub as OIDC Identity Provider

### Step 1: Create a GitHub OAuth App

1. Go to GitHub → Settings → Developer settings → OAuth Apps → New OAuth App
2. Fill in:
   - **Application name:** BioVault Local Dev
   - **Homepage URL:** `http://localhost:3000`
   - **Authorization callback URL:** `http://localhost:8080/realms/biovault/broker/github/endpoint`
     
     This URL is the Keycloak endpoint that receives the GitHub callback. The path format is fixed: `/realms/{realm}/broker/{alias}/endpoint`

3. Click **Register application**
4. Click **Generate a new client secret**
5. Copy the **Client ID** and **Client Secret** — you need these in the next step

> Note for local development: GitHub's OAuth app must have a public-facing callback URL. `localhost` works for personal testing — GitHub sends the callback to localhost, which is your machine. For team use you'd need a public URL or ngrok.

### Step 2: Add GitHub as an Identity Provider in Keycloak

Open `http://localhost:8080` (BioVault Keycloak), log in as admin/admin.

1. Switch to the `biovault` realm (top-left dropdown)
2. Left menu → **Identity Providers** → **Add provider** → **GitHub**

Fill in:
```
Alias:              github
Display Name:       GitHub
Enabled:            ON
Client ID:          {paste your GitHub OAuth App client_id}
Client Secret:      {paste your GitHub OAuth App client_secret}
Default Scopes:     user:email
```

Advanced settings:
```
Trust Email:              ON
  ↑ Marks email as verified without Keycloak re-verification.
  GitHub verifies emails — we trust that.

Store Tokens:             OFF   (we don't need to store GitHub's access token)
Stored Tokens Readable:   OFF
Sync Mode:                IMPORT
  ↑ IMPORT = only sync attributes on first login (faster)
  FORCE = always update attributes from GitHub on every login (keeps in sync)
First Login Flow:         first broker login
```

Click **Save**.

Keycloak now shows a "Login with GitHub" button on the login page.

### Step 3: Configure Identity Provider Mappers

After saving, go to the **Mappers** tab of the GitHub provider. Add mappers to copy GitHub attributes to Keycloak user attributes.

**Mapper 1: Username from GitHub login**

- Add mapper → **Username Template Importer**
- Name: `github-username`
- Template: `${ALIAS}.${CLAIM.login}`
  - This creates usernames like `github.johndoe` — avoids conflicts with local users
- Sync Mode: IMPORT

**Mapper 2: Copy GitHub username to user attribute**

- Add mapper → **Attribute Importer**
- Name: `github-login-attribute`
- Claim: `login`  (GitHub's claim name for the username)
- User Attribute Name: `github_username`
- Sync Mode: IMPORT

**Mapper 3: Assign researcher role to all GitHub users**

This is a common pattern: everyone authenticating via GitHub gets a base role, and an admin can then elevate specific users.

- Add mapper → **Hardcoded Role**
- Name: `github-researcher-role`
- Role: `researcher`
- Sync Mode: IMPORT

> Remove this mapper in production — instead of auto-assigning roles to all GitHub users, require an admin to manually assign roles after the first login.

**Mapper 4: Set institution from GitHub organization (stretch goal)**

If your GitHub OAuth App requests the `read:org` scope, you can map the user's primary GitHub organization to the `institution` attribute. For now we set a hardcoded value.

- Add mapper → **Hardcoded Attribute**
- Name: `github-institution`
- User Attribute: `institution`
- Attribute Value: `github-research-consortium`
- Sync Mode: IMPORT

### Step 4: Configure the First Login Flow

The first broker login flow runs when a GitHub user authenticates for the first time. The important question is: what happens if a Keycloak user with the same email already exists?

Navigate: Authentication → Flows → First broker login → **Review Profile** step.

The default behavior:
1. User logs in via GitHub
2. Keycloak extracts their email from the GitHub ID token
3. Keycloak checks: does a local user with this email exist?
4. **If NO:** creates a new local Keycloak user (linked to GitHub)
5. **If YES:** shows "Account with this email exists" dialog

For BioVault, we want option: **Verify existing account by email** — this sends a verification email to confirm the user controls the existing account before linking.

This prevents the attack where an attacker registers a local Keycloak account with someone's GitHub email, then when that person logs in via GitHub, accounts auto-link and the attacker gains access.

To configure:
1. Authentication → Flows → First broker login → copy it (Action → Duplicate)
2. Name: "BioVault First Broker Login"
3. In the copy, find "Handle Existing Account" → expand
4. Disable "Confirm Link Existing Account" 
5. Enable "Verify Existing Account By Email" (ALTERNATIVE)
6. Save

Set this flow on the GitHub Identity Provider:
Identity Providers → GitHub → First Login Flow: "BioVault First Broker Login"

### Step 5: Test GitHub Login

1. In an incognito window, go to `http://localhost:8000/login`
2. You are redirected to Keycloak's login page
3. A "Login with GitHub" button appears
4. Click it → GitHub login page
5. Authorize the BioVault OAuth App
6. GitHub redirects to Keycloak's callback endpoint (`/realms/biovault/broker/github/endpoint`)
7. Keycloak runs the first broker login flow → creates a new user
8. Keycloak redirects to BioVault (`/callback`)
9. You are logged in

**Verify the token:**
- Visit `http://localhost:8000/debug/token`
- The token should show:
  - `preferred_username`: `github.{your-github-username}`
  - `email`: your GitHub email
  - `realm_access.roles`: includes `researcher`
  - User attributes include `github_username` and `institution`

### Understanding What Happened Behind the Scenes

```
Browser                  BioVault API       BioVault Keycloak        GitHub
  |                           |                    |                    |
  | GET /login                |                    |                    |
  | ← 302 → Keycloak login    |                    |                    |
  |                           |                    |                    |
  |                           |         GET /realms/biovault/...auth    |
  |                           |  (has identity_provider=github hint)   |
  |                           |                    |                    |
  |                           |              302 → GitHub /authorize   |
  |                                                                     |
  | User clicks "Authorize"                                            |
  |                                                                     |
  |                                     GitHub GET /callback?code=...  |
  |                                                ↓ exchange code     |
  |                                         POST /token → GitHub tokens|
  |                                         GET /user → profile        |
  |                                         email = alice@github.com   |
  |                                                |                    |
  |                                      First broker login flow       |
  |                                      create/link KC user           |
  |                                      apply mappers                 |
  |                                      assign researcher role        |
  |                                                |                    |
  |                           |← 302 /callback?code=KC_AUTH_CODE       |
  | GET /callback?code=...    |                    |                    |
  |                           | exchange KC code   |                    |
  |                           |    for KC tokens   |                    |
  | ← 302 / (session set)     |                    |                    |
```

---

## Part 2 — Hospital SAML Identity Provider

We run a second Keycloak instance that acts as the "hospital's" SAML IdP. In a real deployment this would be the hospital's Active Directory Federation Services (ADFS), Okta, or existing Keycloak.

### Step 1: Set up the Hospital IdP (Second Keycloak, port 8081)

Open `http://localhost:8081`, log in as admin/admin.

**Create the HospitalIdP realm:**

1. Create realm → Name: `hospital-idp` → Create
2. Switch to `hospital-idp` realm

**Create hospital employees:**

Create two users in the `hospital-idp` realm:

User 1 — Dr. Sarah Wilson (clinician):
- Username: `sarah.wilson`
- Email: `sarah.wilson@generalhospital.org`
- First name: Sarah, Last name: Wilson
- Email verified: ON
- Password: `hospital123` (temporary: OFF)
- Attributes:
  - `employee_id`: `EMP-001`
  - `department`: `oncology`
  - `hospital_role`: `clinician`
  - `institution`: `general-hospital`

User 2 — Prof. James Kirk (researcher with hospital affiliation):
- Username: `james.kirk`
- Email: `james.kirk@generalhospital.org`
- Password: `hospital456`
- Attributes:
  - `employee_id`: `EMP-002`
  - `department`: `research`
  - `hospital_role`: `principal-investigator`
  - `institution`: `general-hospital`
  - `irb_approved`: `true`

**Create a SAML client in the hospital realm:**

This client represents BioVault Keycloak as the SAML Service Provider.

1. Clients → Create client
2. Client type: **SAML** (not OIDC!)
3. Client ID (Entity ID): `http://localhost:8080/realms/biovault`
   
   This MUST match the entity ID that BioVault Keycloak uses as a SAML SP.
   The Keycloak SAML SP entity ID is always: `http://{host}/realms/{realm}`

4. Click **Next**, then Save

Configure the SAML client settings:
- **Name ID format:** email
- **Force NameID format:** ON
- **Valid redirect URIs:** `http://localhost:8080/realms/biovault/broker/hospital-idp/endpoint`

  This is the Keycloak ACS (Assertion Consumer Service) URL — where the hospital IdP sends the SAML response.

- **Base URL:** `http://localhost:8080/realms/biovault`
- **Master SAML Processing URL:** `http://localhost:8080/realms/biovault/broker/hospital-idp/endpoint`

**Add SAML Attribute Mappers to include hospital attributes in the assertion:**

Go to the client → Client scopes tab → `hospital-idp-dedicated` → Mappers → Add mapper

Add these mappers (all type: **User Attribute**):

| Name | User Attribute | SAML Attribute Name | Name Format |
|---|---|---|---|
| map-employee-id | employee_id | employee_id | Basic |
| map-department | department | department | Basic |
| map-hospital-role | hospital_role | hospital_role | Basic |
| map-institution | institution | institution | Basic |
| map-irb | irb_approved | irb_approved | Basic |

These attributes will appear in the SAML assertion as `<saml:Attribute Name="employee_id">`.

### Step 2: Export Hospital IdP SAML Metadata

The SAML metadata document describes the IdP's endpoints and certificates. BioVault Keycloak needs this to:
- Know where to send SAML authentication requests
- Know which certificate to use to verify SAML response signatures

Get the metadata URL:
```
http://localhost:8081/realms/hospital-idp/protocol/saml/descriptor
```

Open this URL in your browser. You'll see XML with:
- `EntityDescriptor entityID="http://localhost:8081/realms/hospital-idp"`
- `SingleSignOnService` — the SSO URL
- `X509Certificate` — the signing certificate

Copy the full URL — you'll need it in the next step.

### Step 3: Configure BioVault Keycloak as SAML Service Provider

Open `http://localhost:8080` (BioVault Keycloak), switch to `biovault` realm.

1. Identity Providers → Add provider → **SAML v2.0**

```
Alias:           hospital-idp
Display Name:    General Hospital Employee Login
Enabled:         ON
```

**Import config from metadata URL:**
- Service provider entity ID: `http://localhost:8080/realms/biovault`
- Use entity descriptor: ON
- Entity descriptor URL: `http://localhost:8081/realms/hospital-idp/protocol/saml/descriptor`

Wait — there's a problem. The metadata URL uses `localhost:8081` but BioVault Keycloak is inside a Docker container. From inside the container, `localhost` refers to itself, not your host machine.

**Fix:** Change the URL to use the Docker service name:
```
Entity descriptor URL: http://keycloak-hospital:8081/realms/hospital-idp/protocol/saml/descriptor
```

After importing, Keycloak auto-fills:
- Single Sign-On Service URL
- Single Logout Service URL
- Validate Signatures: ON
- Signing Certificate: (auto-imported from metadata)

Additional settings:
```
Principal Type:           Subject NameID
NameID Policy Format:     Email
Want AuthnRequests Signed: ON
Signature Algorithm:       RSA_SHA256
First Login Flow:          first broker login
Sync Mode:                 IMPORT
```

Click **Save**.

**Get BioVault's SAML SP Metadata (for the hospital):**

BioVault Keycloak generates its own SAML metadata. The hospital IdP admin needs this to configure the SAML client on their end (which we already did in Step 1, but in a real scenario you'd exchange metadata).

URL: `http://localhost:8080/realms/biovault/broker/hospital-idp/endpoint/descriptor`

### Step 4: Configure Identity Provider Mappers

After the SAML login, we need to map the SAML assertion attributes to Keycloak user attributes.

Navigate: Identity Providers → `hospital-idp` → Mappers → Add mapper

**Mapper 1: employee_id**
- Type: Attribute Importer
- Name: `saml-employee-id`
- Attribute Name: `employee_id`  (matches SAML attribute name from hospital)
- User Attribute Name: `employee_id`
- Sync Mode: INHERIT

**Mapper 2: department**
- Type: Attribute Importer
- Name: `saml-department`
- Attribute Name: `department`
- User Attribute Name: `department`
- Sync Mode: INHERIT

**Mapper 3: institution**
- Type: Attribute Importer
- Name: `saml-institution`
- Attribute Name: `institution`
- User Attribute Name: `institution`
- Sync Mode: INHERIT

**Mapper 4: irb_approved**
- Type: Attribute Importer
- Name: `saml-irb`
- Attribute Name: `irb_approved`
- User Attribute Name: `irb_approved`
- Sync Mode: INHERIT

**Mapper 5: Map hospital_role to Keycloak roles**
- Type: Role Importer
- Name: `saml-role-clinician`
- Attribute Name: `hospital_role`
- Attribute Value: `clinician`  (match this specific SAML value)
- Role: `clinician`  (Keycloak realm role to assign)
- Sync Mode: INHERIT

**Mapper 6: Map principal-investigator to researcher**
- Type: Role Importer
- Name: `saml-role-researcher`
- Attribute Name: `hospital_role`
- Attribute Value: `principal-investigator`
- Role: `researcher`
- Sync Mode: INHERIT

### Step 5: Test the SAML Login Flow

1. Open `http://localhost:8000/login` in an incognito window
2. You are redirected to Keycloak's login page for the `biovault` realm
3. Two login options appear: username/password + "General Hospital Employee Login" button
4. Click "General Hospital Employee Login"
5. You are redirected to `http://localhost:8081/realms/hospital-idp/...` (the hospital's login page)
6. Log in as `sarah.wilson` / `hospital123`
7. Hospital Keycloak sends a SAML assertion back to BioVault Keycloak
8. BioVault Keycloak runs first broker login, creates a user, applies mappers
9. BioVault Keycloak issues an OIDC token to BioVault API
10. You are logged in to BioVault as sarah.wilson

**Verify at `http://localhost:8000/debug/token`:**
- `preferred_username`: `sarah.wilson` (from SAML NameID)
- `email`: `sarah.wilson@generalhospital.org`
- `realm_access.roles`: `["clinician", ...]` (mapped from hospital_role=clinician)
- User attributes: `institution: general-hospital`, `department: oncology`, `employee_id: EMP-001`

---

## Part 3 — Attribute Sync and JWT Claims

After federation, the user attributes exist in Keycloak. But they don't automatically appear in the JWT until you add protocol mappers to the client.

### Ensure All Attributes Appear in JWT

For the `biovault-frontend` client (or whichever client issues the token the API validates):

1. Clients → `biovault-frontend` → Client scopes
2. `biovault-frontend-dedicated` → Mappers → Add mapper

Add mappers for each attribute you need in the JWT:

**employee_id mapper:**
- Type: User Attribute
- Name: employee-id-claim
- User Attribute: `employee_id`
- Token Claim Name: `employee_id`
- Claim JSON Type: String
- Add to access token: ON, Add to ID token: ON

**department mapper:**
- Type: User Attribute
- Name: department-claim
- User Attribute: `department`
- Token Claim Name: `department`
- Claim JSON Type: String
- Add to access token: ON

**irb_approved mapper:**
(may already be configured from Lab 04 — verify it's on the right client)
- Type: User Attribute
- Name: irb-approved-claim
- User Attribute: `irb_approved`
- Token Claim Name: `irb_approved`
- Claim JSON Type: String
- Add to access token: ON

### Extended TokenData Model

Update your `models.py` to include federation-sourced attributes:

**`lab06/api/models.py`** (additions to Lab 03 model)

```python
from pydantic import BaseModel, Field
from typing import Optional


class RealmAccess(BaseModel):
    roles: list[str] = Field(default_factory=list)


class TokenData(BaseModel):
    sub: str
    iss: str
    aud: str | list[str]
    exp: int
    iat: int

    email: Optional[str] = None
    preferred_username: Optional[str] = None
    name: Optional[str] = None

    realm_access: RealmAccess = Field(default_factory=RealmAccess)

    # Custom BioVault claims
    institution: Optional[str] = None
    irb_approved: Optional[str] = None
    clearance_level: Optional[str] = None

    # Federation-sourced attributes
    # GitHub-specific
    github_username: Optional[str] = None

    # Hospital SAML-sourced
    employee_id: Optional[str] = None
    department: Optional[str] = None
    hospital_role: Optional[str] = None

    @property
    def realm_roles(self) -> list[str]:
        return self.realm_access.roles

    @property
    def has_irb_approval(self) -> bool:
        return self.irb_approved == "true"

    @property
    def clearance(self) -> int:
        try:
            return int(self.clearance_level or "0")
        except ValueError:
            return 0

    @property
    def identity_source(self) -> str:
        """Detect where this user's identity came from."""
        if self.github_username:
            return "github"
        if self.employee_id:
            return "hospital-saml"
        return "local"

    def has_role(self, role: str) -> bool:
        return role in self.realm_roles

    def has_any_role(self, *roles: str) -> bool:
        return any(self.has_role(r) for r in roles)

    class Config:
        extra = "ignore"
```

### FastAPI Endpoint: Identity Source Awareness

Add an endpoint that shows what federation source the user came from, useful for UIs and auditing:

```python
@app.get("/me/identity")
async def identity_details(user: TokenData = Depends(get_current_user)):
    """
    Shows where this user authenticated from and what federation attributes they have.
    Useful for UIs that display "Logged in via GitHub" or "Hospital SSO".
    """
    return {
        "sub": user.sub,
        "preferred_username": user.preferred_username,
        "email": user.email,
        "identity_source": user.identity_source,
        "roles": user.realm_roles,
        "institution": user.institution,
        "github_profile": {
            "github_username": user.github_username,
        } if user.identity_source == "github" else None,
        "hospital_profile": {
            "employee_id": user.employee_id,
            "department": user.department,
            "hospital_role": user.hospital_role,
        } if user.identity_source == "hospital-saml" else None,
        "access_capabilities": {
            "can_read_genomes": user.has_any_role("researcher", "clinician"),
            "can_write_genomes": user.has_role("researcher"),
            "irb_approved": user.has_irb_approval,
            "clearance_level": user.clearance,
        }
    }
```

### Handling Sync Mode: IMPORT vs FORCE

With Sync Mode: **IMPORT**, user attributes are only copied from the IdP at first login. If the hospital updates `sarah.wilson`'s department from `oncology` to `genomics`, Keycloak does NOT update automatically.

With Sync Mode: **FORCE**, Keycloak updates the user's attributes on every login from the IdP. The token will always reflect the current hospital attributes.

Change the sync mode:
1. Identity Providers → `hospital-idp` → Sync Mode → **FORCE**

Now, every time a hospital employee logs in, their Keycloak attributes are refreshed from the SAML assertion.

**The attribute update cycle:**
```
t=0   Sarah logs in → hospital SAML assertion has department=oncology
      → Keycloak user attribute: department=oncology
      → JWT: department=oncology

t=1hr Hospital IT updates Sarah's department to genomics

t=2hr Sarah logs in again → hospital SAML assertion has department=genomics
      → Keycloak FORCE sync → updates user attribute to genomics
      → New JWT: department=genomics
      
      OLD tokens still say department=oncology until they expire (5 min)
      → This is fine for short-lived tokens
      → For longer-lived tokens, use introspection to get current attributes
```

---

## Debugging Federation Issues

### Check what Keycloak Received in the SAML Assertion

1. BioVault Keycloak admin console → Events (left menu)
2. Filter: Type = LOGIN
3. Click on a login event → Details
4. You can see the identity provider, the user it created/linked, and any errors

### Test SAML Attribute Mapping

The Policy Evaluator doesn't directly help with federation, but you can verify attributes by:
1. Logging in as the hospital user
2. Calling `GET /me` on the BioVault API
3. Checking what claims appear

Or use the Keycloak Admin API:
```bash
# Get the user's attributes after federation
ADMIN_TOKEN=$(curl -s -X POST \
  http://localhost:8080/realms/master/protocol/openid-connect/token \
  -d "grant_type=password&client_id=admin-cli&username=admin&password=admin" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -s "http://localhost:8080/admin/realms/biovault/users?search=sarah.wilson" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  | python3 -m json.tool
```

The response shows the Keycloak user with their federated attributes:
```json
[{
  "id": "uuid-...",
  "username": "sarah.wilson",
  "email": "sarah.wilson@generalhospital.org",
  "attributes": {
    "employee_id": ["EMP-001"],
    "department": ["oncology"],
    "institution": ["general-hospital"],
    "irb_approved": ["false"]
  },
  "federationLink": "hospital-idp"
}]
```

### Debug SAML Assertion Content

When the hospital logs you in, it sends a SAML assertion (XML). You can capture and decode it using browser DevTools:

1. Open DevTools → Network tab → Filter: `POST`
2. During SAML login, look for a POST to `http://localhost:8080/realms/biovault/broker/hospital-idp/endpoint`
3. This POST contains a `SAMLResponse` form field
4. The value is base64-encoded SAML XML
5. Decode it:

```python
import base64, zlib

saml_response = "..."  # paste the SAMLResponse value here
decoded = base64.b64decode(saml_response)
try:
    xml = zlib.decompress(decoded, -15)  # deflate
except:
    xml = decoded  # not compressed

print(xml.decode("utf-8"))
```

You'll see the SAML attributes in the XML:
```xml
<saml:AttributeStatement>
  <saml:Attribute Name="employee_id">
    <saml:AttributeValue>EMP-001</saml:AttributeValue>
  </saml:Attribute>
  <saml:Attribute Name="department">
    <saml:AttributeValue>oncology</saml:AttributeValue>
  </saml:Attribute>
</saml:AttributeStatement>
```

If attributes are missing here, the problem is in the hospital's SAML client mappers (Step 1 of Part 2). If they're present in the assertion but not in Keycloak, the problem is in the BioVault IdP mappers (Step 4 of Part 2).

---

## Federation Security Considerations

### Account Linking Security Risk

The default "first broker login" flow can create a security vulnerability:

**Scenario:**
1. Alice has a local BioVault account with email `alice@hospital.org`
2. Attacker registers at GitHub using the email `alice@hospital.org`
3. Attacker logs in to BioVault via GitHub
4. Default behavior: Keycloak sees email matches → offers to link accounts → auto-links
5. Attacker now has access to Alice's BioVault account via GitHub

**Mitigations:**
1. Use "Verify Existing Account By Email" (requires Alice to confirm via email before linking)
2. Disable account linking entirely: In the first broker login flow, remove or disable the "Handle Existing Account" step
3. Require separate email domains for each IdP: only link GitHub accounts if they use `@research-consortium.org` emails

### Validating Email Domain for GitHub Users

In the first broker login flow, add an authenticator that checks the email domain:

1. Authentication → Flows → First broker login → copy → "BioVault First Broker Login"
2. Add step: Script Authenticator (if scripts feature enabled in Keycloak)

```javascript
// Script: Require GitHub users to have research domain email
var identity = user;
var email = identity.getEmail() || "";

if (!email.endsWith("@research-consortium.org") && 
    !email.endsWith("@university.edu")) {
    context.failure(
        AuthenticationFlowError.GENERIC_AUTHENTICATION_ERROR,
        new FormMessage("Email domain not permitted for GitHub login. " +
                       "Use a research institution email.")
    );
} else {
    context.success();
}
```

Enable scripts: Set `KC_FEATURES=scripts` in the Keycloak service environment vars.

---

## Complete `main.py` Updates

The API from Lab 02 works as-is. Add these endpoints for federation awareness:

**`lab06/api/main.py`** (additions)

```python
# Add to imports
from models import TokenData

# Add federation-aware endpoint
@app.get("/me/identity")
async def identity_details(user: TokenData = Depends(get_current_user)):
    """Return full identity source information."""
    return {
        "sub": user.sub,
        "preferred_username": user.preferred_username,
        "email": user.email,
        "identity_source": user.identity_source,
        "institution": user.institution,
        "roles": user.realm_roles,
        "github_profile": {
            "github_username": user.github_username,
        } if user.identity_source == "github" else None,
        "hospital_profile": {
            "employee_id": user.employee_id,
            "department": user.department,
        } if user.identity_source == "hospital-saml" else None,
        "capabilities": {
            "can_read_genomes": user.has_any_role("researcher", "clinician"),
            "can_write_genomes": user.has_role("researcher"),
            "irb_approved": user.has_irb_approval,
        }
    }


@app.get("/admin/federated-users", summary="List users by federation source")
async def list_federated_users(
    source: Optional[str] = None,   # "github", "hospital-saml", "local"
    user: TokenData = Depends(require_role("institution-admin")),
):
    """
    Admin endpoint: list users by their federation source.
    In production this would query Keycloak's admin API for users
    where federationLink == the IdP alias.
    """
    # In production, call:
    # GET /admin/realms/{realm}/users?federated_identity=github
    # This returns only users who have a federated identity with that provider
    
    return {
        "note": "In production, query Keycloak Admin API for federated users",
        "keycloak_query": f"GET /admin/realms/biovault/users",
        "federation_identities_endpoint": (
            "GET /admin/realms/biovault/users/{id}/federated-identity"
        ),
        "filter_by_provider": (
            f"GET /admin/realms/biovault/users?idpAlias={source}"
            if source else "No source filter applied"
        ),
    }
```

---

## Verification — You Know It's Working When...

**GitHub Login (Part 1):**
- The BioVault login page shows a "Login with GitHub" button
- Clicking it redirects to `github.com/login/oauth/authorize`
- After GitHub login, you land at `http://localhost:8000/` as the logged-in user
- `/debug/token` shows `preferred_username: github.{your-github-username}`
- `/debug/token` shows `realm_access.roles` includes `researcher`
- Logging in again as the same GitHub user does NOT create a duplicate Keycloak user (the account is linked, not duplicated)

**Hospital SAML Login (Part 2):**
- The BioVault login page shows a "General Hospital Employee Login" button
- Clicking it redirects to `http://localhost:8081/realms/hospital-idp/...`
- After hospital login as `sarah.wilson`, you land in BioVault
- `/me/identity` shows:
  - `identity_source: "hospital-saml"`
  - `employee_id: "EMP-001"`
  - `department: "oncology"`
  - `roles: ["clinician", ...]`
- Logging in as `james.kirk` shows `roles: ["researcher"]` (mapped from `principal-investigator`)

**Attribute sync (Part 3):**
- After updating sarah.wilson's attributes in the hospital Keycloak (localhost:8081), logging out and back in causes the BioVault token to reflect the new values
- `/me` shows `institution: general-hospital` from the SAML attribute mapper

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| "GitHub button doesn't appear on login page" | Identity Provider not enabled | KC admin → Identity Providers → GitHub → Enabled: ON |
| "redirect_uri_mismatch" from GitHub | GitHub OAuth App callback URL doesn't match | GitHub → OAuth App → Authorization callback URL must be exactly `http://localhost:8080/realms/biovault/broker/github/endpoint` |
| GitHub login redirects back with "Authentication error" | Client ID or secret wrong | Double-check GitHub OAuth App credentials in Keycloak IdP settings |
| "SAML button doesn't appear" | Hospital IdP not enabled | KC admin → Identity Providers → hospital-idp → Enabled: ON |
| "Unable to process response" after hospital login | Entity ID mismatch | The hospital SAML client ID must be `http://localhost:8080/realms/biovault` exactly |
| Hospital SAML metadata URL unreachable | Docker network DNS | Use `http://keycloak-hospital:8081/...` (Docker service name), not `localhost:8081` |
| Attributes not in JWT despite mappers | Wrong client scope | Ensure mappers are on `biovault-frontend-dedicated` scope, not a different client |
| `department` appears in user attributes but not in token | Protocol mapper missing | Add User Attribute mapper for `department` → Token Claim Name: `department` |
| First login creates duplicate users | Email domain conflicts across providers | Configure distinct email domains per provider or use account linking verification |
| "Connection refused" in Keycloak logs for metadata fetch | Keycloak container can't reach hospital Keycloak | Both services must be on the same Docker network: `biovault` |

---

## Stretch Goals

1. **Multiple GitHub organizations → institution mapping:** Request the `read:org` scope from GitHub. Write a JavaScript Identity Provider mapper that reads the user's primary GitHub organization and maps it to the BioVault `institution` claim. Test by having members of different organizations log in.

2. **Automated realm setup script:** Write a Python script using Keycloak's Admin REST API that:
   - Creates the `biovault` realm
   - Creates all clients with correct settings
   - Creates roles and test users
   - Configures the GitHub Identity Provider (requires env var with GitHub credentials)
   - Configures all protocol mappers
   
   Use the Admin API: `POST /admin/realms` for realm creation, `POST /admin/realms/{realm}/identity-provider/instances` for IdPs.

3. **Google Workspace as OIDC IdP:** Instead of GitHub, configure Google as an Identity Provider. Use a Google Cloud OAuth2 client (restrict to a specific `hd` hosted domain — e.g., only `@your-university.edu` accounts). Map `hd` to the `institution` claim.

4. **Force specific email domain for GitHub:** Add a JavaScript authenticator to the first broker login flow that rejects GitHub users whose email doesn't end in an allowed domain list (e.g., `@research-consortium.org`, `@university.edu`). Return a helpful error message rather than a generic Keycloak error.

5. **SAML attribute not in assertion — graceful handling:** Update the institution mapper to use `Hardcoded Attribute` as a fallback when `institution` is missing from the SAML assertion. This ensures hospital users always have an institution even if the IdP doesn't send the attribute. Test by removing the institution attribute from sarah.wilson and logging in again.
