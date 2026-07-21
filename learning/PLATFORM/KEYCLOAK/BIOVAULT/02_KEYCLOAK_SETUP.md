# BioVault — Keycloak Configuration Guide

**Document:** Complete Keycloak Setup  
**Approach:** Step-by-step UI instructions with REST API equivalents for automation

---

## Setup Order

1. Start Keycloak (from docker-compose)
2. Create the `biovault` realm (main realm for dev/testing)
3. Configure clients
4. Create realm roles
5. Configure user attributes and protocol mappers
6. Set up Authorization Services (UMA + ABAC)
7. Configure WebAuthn policy
8. Set up identity federation (GitHub + Hospital SAML)
9. Create institutional realms (mayo-clinic, mit-genomics, who-research)
10. Apply production security hardening

---

## Part 1: The biovault Realm

### 1.1 Create the Realm

**Admin Console:** http://localhost:8080 → Select realm dropdown → **Create realm**

| Field           | Value          |
|-----------------|----------------|
| Realm name      | `biovault`     |
| Display name    | BioVault       |
| Enabled         | ON             |

**REST equivalent:**
```bash
ADMIN_TOKEN=$(curl -s -X POST \
  http://localhost:8080/realms/master/protocol/openid-connect/token \
  -d "client_id=admin-cli&username=admin&password=admin&grant_type=password" \
  | jq -r '.access_token')

curl -s -X POST http://localhost:8080/admin/realms \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "realm": "biovault",
    "displayName": "BioVault",
    "enabled": true,
    "loginWithEmailAllowed": true,
    "registrationAllowed": false,
    "resetPasswordAllowed": true,
    "rememberMe": false,
    "verifyEmail": true,
    "loginTheme": "keycloak",
    "accountTheme": "keycloak",
    "sslRequired": "external"
  }'
```

---

## Part 2: Clients

### 2.1 biovault-frontend (Public Client, PKCE)

**Clients** → **Create client**

| Field                        | Value                                             |
|------------------------------|---------------------------------------------------|
| Client type                  | OpenID Connect                                    |
| Client ID                    | `biovault-frontend`                               |
| Name                         | BioVault Frontend                                 |
| Client authentication        | OFF (public client)                               |
| Authorization                | OFF                                               |
| Standard flow                | ON                                                |
| Implicit flow                | OFF                                               |
| Direct access grants         | OFF                                               |
| Service accounts             | OFF                                               |

**Access settings:**
- Valid redirect URIs: `http://localhost:3000/auth/callback`, `https://localhost:3000/auth/callback`
- Valid post logout redirect URIs: `http://localhost:3000/`
- Web origins: `http://localhost:3000`, `https://localhost:3000`

**Advanced settings:**
- Proof Key for Code Exchange Code Challenge Method: `S256`
- Access Token Lifespan: leave blank (inherits realm setting)

### 2.2 biovault-api (Confidential, Authorization Services)

| Field                        | Value                                             |
|------------------------------|---------------------------------------------------|
| Client ID                    | `biovault-api`                                    |
| Client authentication        | ON                                                |
| Authorization                | **ON** (enables UMA resource server)              |
| Standard flow                | OFF                                               |
| Service accounts             | OFF                                               |

After saving, go to the **Authorization** tab. This is where you configure resources, scopes, policies, and permissions (built in Lab 04/05).

**Authorization → Settings:**
- Decision strategy: Unanimous (all policies must pass)
- Policy enforcement mode: Enforcing

### 2.3 genomics-ingestion-service (Service Account, M2M)

| Field                  | Value                                |
|------------------------|--------------------------------------|
| Client ID              | `genomics-ingestion-service`         |
| Client authentication  | ON                                   |
| Service accounts       | ON                                   |
| Standard flow          | OFF                                  |
| Authorization          | OFF                                  |

**Service Accounts Roles tab:** Assign `pipeline.write` (from the `pipeline-service` client).

> Note: in the final architecture, each pipeline service has its own client. The roles live on each respective client. See Lab 07 for the full pattern.

### 2.4 genomics-analysis-service

Same as ingestion-service. Assign: `pipeline.read`, `pipeline.write`.

### 2.5 report-generator-service

Same pattern. Assign: `pipeline.read`.

### 2.6 hospital-idp-sp (SAML Service Provider for Hospital Federation)

This client is the BioVault SAML Service Provider when federating with the hospital's SAML IdP.

| Field      | Value                                              |
|------------|----------------------------------------------------|
| Client type| SAML                                               |
| Client ID  | `hospital-biovault-sp`                             |
| IDP-initiated SSO URL name | `biovault`                         |
| Name ID format | `email`                                        |
| Force name ID format | ON                                         |
| Valid redirect URIs | `http://localhost:3000/*`                |

**Fine Grain SAML Endpoint Configuration:**
- Assertion Consumer Service POST Binding URL: `http://localhost:3000/auth/saml/callback`

---

## Part 3: Realm Roles

**Realm** → **Realm roles** → **Create role**

| Role Name           | Description                                             |
|---------------------|---------------------------------------------------------|
| `patient`           | Data owner — controls their own genome data             |
| `researcher`        | Has IRB approval, can request access to datasets        |
| `clinician`         | Medical professional, views clinical interpretations    |
| `institution-admin` | Manages researchers in their institution                |
| `guest-researcher`  | Cross-realm federated researcher (assigned by IDP mapper)|
| `pipeline-operator` | Internal role for pipeline monitoring (human admin)     |

**Create all via REST:**
```bash
REALM=biovault
for ROLE in patient researcher clinician institution-admin guest-researcher pipeline-operator; do
  curl -s -X POST "http://localhost:8080/admin/realms/$REALM/roles" \
    -H "Authorization: Bearer $ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"name\": \"$ROLE\", \"description\": \"BioVault role: $ROLE\"}"
done
```

---

## Part 4: User Attributes and Protocol Mappers

User attributes carry the ABAC context that policies evaluate. They must appear in the JWT.

### 4.1 Define Custom Attributes (No UI needed — just set them on users)

Keycloak doesn't require pre-defining attributes. Set them when creating users or via the Admin API. The attributes we use:

| Attribute Name    | Type    | Example Value      | Used By ABAC Policy               |
|-------------------|---------|--------------------|-----------------------------------|
| `irb_approved`    | boolean | `true`             | Researcher can access datasets    |
| `institution`     | string  | `mit-genomics`     | Institution match for cross-realm |
| `clearance_level` | integer | `3`                | Sensitivity level gate            |
| `irb_number`      | string  | `MIT-2024-0042`    | Audit trail                       |
| `irb_expiry`      | date    | `2025-12-31`       | Time-bound access                 |
| `department`      | string  | `Genomics Lab`     | Informational                     |

### 4.2 Protocol Mappers — Map Attributes into JWT

For the `biovault-api` client scope, we need these attributes to appear in the access token.

**Clients** → `biovault-api` → **Client scopes** → `biovault-api-dedicated` → **Add mapper** → **By configuration**

Add one mapper per attribute:

**irb_approved mapper:**
| Field              | Value                              |
|--------------------|------------------------------------|
| Name               | irb-approved-mapper                |
| Mapper type        | User Attribute                     |
| User Attribute     | `irb_approved`                     |
| Token Claim Name   | `irb_approved`                     |
| Claim JSON Type    | boolean                            |
| Add to access token| ON                                 |
| Add to ID token    | ON                                 |
| Add to userinfo    | ON                                 |

**institution mapper:**
| Field              | Value                              |
|--------------------|------------------------------------|
| Name               | institution-mapper                 |
| Mapper type        | User Attribute                     |
| User Attribute     | `institution`                      |
| Token Claim Name   | `institution`                      |
| Claim JSON Type    | String                             |
| Add to access token| ON                                 |

**Repeat** for `clearance_level` (Integer), `irb_number` (String), `irb_expiry` (String).

**REST API — Add mapper to client scope:**
```bash
# Get the dedicated scope ID for biovault-api
CLIENT_UUID=$(curl -s "http://localhost:8080/admin/realms/biovault/clients?clientId=biovault-api" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.[0].id')

SCOPE_ID=$(curl -s "http://localhost:8080/admin/realms/biovault/clients/$CLIENT_UUID/default-client-scopes" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.[] | select(.name | endswith("dedicated")) | .id')

# Add irb_approved mapper
curl -s -X POST "http://localhost:8080/admin/realms/biovault/client-scopes/$SCOPE_ID/protocol-mappers/models" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "irb-approved",
    "protocol": "openid-connect",
    "protocolMapper": "oidc-usermodel-attribute-mapper",
    "config": {
      "user.attribute": "irb_approved",
      "claim.name": "irb_approved",
      "jsonType.label": "boolean",
      "access.token.claim": "true",
      "id.token.claim": "true",
      "userinfo.token.claim": "true"
    }
  }'
```

---

## Part 5: Authorization Services (UMA + ABAC)

This configures the `biovault-api` client as a UMA resource server.

### 5.1 Scopes

**Clients** → `biovault-api` → **Authorization** → **Scopes** → **Create authorization scope**

| Scope Name               | Description                                          |
|--------------------------|------------------------------------------------------|
| `genome:read`            | Read a genome sequence record                        |
| `genome:write`           | Upload or modify a genome record                     |
| `genome:delete`          | Soft-delete a genome record                          |
| `genome:read-sequence`   | Read the actual sequence data (higher sensitivity)   |
| `result:read`            | Read analysis results                                |
| `result:write`           | Write analysis results (pipeline only)               |
| `consent:manage`         | Approve/deny consent requests                        |

### 5.2 Resources (registered per-genome via API, not console)

Resources represent individual genome records. They are registered programmatically when a patient uploads a genome:

```python
# services/keycloak_service.py — register a genome as a UMA resource
async def register_genome_resource(
    genome_id: str,
    patient_sub: str,
    sensitivity_level: int,
) -> str:
    """Register a genome as a UMA resource owned by the patient."""
    
    pat_token = await self._get_patient_access_token(patient_sub)
    
    async with httpx.AsyncClient() as http:
        response = await http.post(
            f"{self.keycloak_url}/realms/biovault/authz/protection/resource_set",
            headers={"Authorization": f"Bearer {pat_token}"},
            json={
                "name": f"genome:{genome_id}",
                "type": "genome",
                "ownerManagedAccess": True,  # Patient manages their own permissions
                "resource_scopes": [
                    {"name": "genome:read"},
                    {"name": "genome:read-sequence"},
                    {"name": "result:read"},
                ],
                "attributes": {
                    "sensitivity_level": [str(sensitivity_level)],
                    "genome_id": [genome_id],
                }
            }
        )
        response.raise_for_status()
        return response.json()["_id"]  # Returns the resource ID
```

### 5.3 Policies

**Clients** → `biovault-api` → **Authorization** → **Policies** → **Create policy**

**Policy 1: Patient is Owner**
| Field           | Value                                            |
|-----------------|--------------------------------------------------|
| Name            | patient-is-owner                                 |
| Type            | JavaScript                                       |
| Logic           | Positive                                         |

```javascript
// Patient can only access their own genomes
var context = $evaluation.getContext();
var token = context.getIdentity().getAttributes();
var resource = $evaluation.getPermission().getResource();

var patientSub = token.getValue("sub");
var ownerId = resource.getAttribute("owner");  // set when resource created

if (patientSub === ownerId) {
  $evaluation.grant();
} else {
  $evaluation.deny();
}
```

**Policy 2: IRB Approved Researcher**
| Field | Value |
|-------|-------|
| Name  | irb-approved-researcher |
| Type  | JavaScript |

```javascript
var context = $evaluation.getContext();
var token = context.getIdentity().getAttributes();

var roles = token.getValue("realm_roles") || [];
var irbApproved = token.getValue("irb_approved");
var irbExpiry = token.getValue("irb_expiry");
var clearanceLevel = parseInt(token.getValue("clearance_level") || "0");

var isResearcher = roles.includes("researcher");
var hasApproval = irbApproved === "true";
var notExpired = !irbExpiry || new Date(irbExpiry) > new Date();
var hasAccess = clearanceLevel >= 2;

if (isResearcher && hasApproval && notExpired && hasAccess) {
  $evaluation.grant();
} else {
  $evaluation.deny();
}
```

**Policy 3: Pipeline Service Account**
| Field | Value |
|-------|-------|
| Name  | pipeline-service-account |
| Type  | Client |
| Clients | `genomics-ingestion-service`, `genomics-analysis-service`, `report-generator-service` |

### 5.4 Permissions

**Authorization** → **Permissions** → **Create resource-based permission**

| Permission Name           | Resources  | Policies                                     | Strategy  |
|---------------------------|------------|----------------------------------------------|-----------|
| patient-genome-permission | genome     | patient-is-owner                             | Unanimous |
| researcher-read-permission| genome     | irb-approved-researcher                      | Unanimous |
| pipeline-read-permission  | genome     | pipeline-service-account                     | Unanimous |
| pipeline-write-permission | result     | pipeline-service-account                     | Unanimous |

---

## Part 6: WebAuthn Policy

**Realm Settings** → **Authentication** → **WebAuthn Policy** tab:

| Setting                         | Value                    |
|---------------------------------|--------------------------|
| Relying Party Entity Name       | BioVault                 |
| Relying Party ID                | localhost                |
| Signature Algorithms            | ES256, RS256             |
| Attestation Conveyance          | none                     |
| Authenticator Attachment        | platform                 |
| Require Resident Key            | No (change to Yes for resident keys) |
| User Verification               | required                 |
| Acceptable AAGUIDs              | (leave empty for dev; add YubiKey AAGUIDs for prod) |

**Authentication flow:** Create "BioVault WebAuthn Browser" flow as described in Lab 08.

**Required Actions:** Enable "Webauthn Register" and set as default.

---

## Part 7: Identity Federation

### 7.1 GitHub Social Login (OIDC)

For open-source researchers who don't have institutional accounts.

**Pre-requisite:** Create a GitHub OAuth App at https://github.com/settings/applications/new
- Application name: BioVault
- Homepage URL: http://localhost:3000
- Authorization callback URL: `http://localhost:8080/realms/biovault/broker/github/endpoint`

**Identity Providers** → **Add provider** → **GitHub**

| Field          | Value                  |
|----------------|------------------------|
| Client ID      | (your GitHub app ID)   |
| Client Secret  | (your GitHub app secret)|
| Default Scopes | user:email             |

**Mappers** (after saving, click Add mapper):
- Map `email` from GitHub to Keycloak email
- Map `login` from GitHub to `preferred_username`
- Hardcoded Role: assign `researcher` (GitHub users are external researchers)
- Hardcoded Attribute: `institution=external`, `irb_approved=false`

Note: GitHub researchers still need `irb_approved=true` set by an admin before they can access data. The GitHub login just handles authentication; authorization is still ABAC-controlled.

### 7.2 Hospital SAML IdP (Federation Simulation)

For production use with a real hospital IdP. For dev, we simulate the hospital IdP with a second Keycloak instance.

**Identity Providers** → **Add provider** → **SAML v2.0**

| Field                              | Value                                                        |
|------------------------------------|--------------------------------------------------------------|
| Alias                              | `hospital-idp`                                               |
| Display name                       | Hospital Identity Provider                                   |
| Service Provider Entity ID         | `http://localhost:8080/realms/biovault`                      |
| Single Sign-On Service URL         | `http://localhost:8081/realms/hospital/protocol/saml`        |
| Validate Signature                 | ON                                                           |
| Validating X509 Certificates       | (paste the hospital IdP's signing cert)                      |
| NameID Policy Format               | Email                                                        |
| HTTP-POST Binding Response         | ON                                                           |
| HTTP-POST Binding for AuthnRequest | ON                                                           |

**After saving — get BioVault's SP metadata for the hospital IdP to trust:**
```
http://localhost:8080/realms/biovault/broker/hospital-idp/endpoint/descriptor
```
Provide this XML to the hospital IdP administrator. They register BioVault as a trusted SP.

**SAML Attribute Mappers:**
Add mappers to map SAML attributes into Keycloak user attributes:

| SAML Attribute                | Keycloak User Attribute | Notes                             |
|-------------------------------|-------------------------|-----------------------------------|
| `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` | email | Standard SAML email |
| `urn:oid:2.16.840.1.113730.3.1.241` | displayName | LDAP display name |
| `department`                  | `department`            | Hospital-specific                 |
| `employeeType`                | `institution`           | Map "Clinician" to `clinician`    |

**Role Mapper:**
- If SAML attribute `employeeType` = `ClinicalStaff` → assign realm role `clinician`
- If SAML attribute `employeeType` = `Researcher` → assign realm role `researcher`

---

## Part 8: Institutional Realms

Repeat for each of: `mayo-clinic`, `mit-genomics`, `who-research`.

For each realm:

1. **Create realm** (as shown in Lab 09)
2. **Create clients:** `biovault-frontend` (public PKCE), `biovault-api` (confidential)
3. **Create realm roles:** patient, researcher, clinician, institution-admin
4. **Configure token settings:** same as production hardening below
5. **Set up federation:** each institution has their own LDAP/AD federation
6. **WebAuthn policy:** same as biovault realm (for patients)

For cross-realm federation (MIT researcher accessing Mayo data):
- In `mayo-clinic` realm: add `mit-genomics` as an OIDC Identity Provider
- Mapper: map `preferred_username` from MIT token
- Mapper: hardcoded role `guest-researcher` for federated MIT users
- Mapper: hardcoded attribute `home_institution=mit-genomics`

---

## Part 9: Production Security Hardening

Apply these to all realms after initial setup.

### Token Settings

Navigate to **Realm Settings** → **Tokens** tab:

```json
{
  "accessTokenLifespan": 120,
  "accessTokenLifespanForImplicitFlow": 300,
  "ssoSessionIdleTimeout": 1800,
  "ssoSessionMaxLifespan": 28800,
  "offlineSessionIdleTimeout": 604800,
  "offlineSessionMaxLifespan": 5184000,
  "clientSessionIdleTimeout": 900,
  "clientSessionMaxLifespan": 28800,
  "refreshTokenMaxReuse": 0,
  "revokeRefreshToken": true
}
```

### Brute Force Protection

**Realm Settings** → **Security Defenses**:

```json
{
  "bruteForceProtected": true,
  "permanentLockout": false,
  "maxFailureWaitSeconds": 600,
  "minimumQuickLoginWaitSeconds": 60,
  "waitIncrementSeconds": 10,
  "quickLoginCheckMilliSeconds": 1000,
  "maxDeltaTimeSeconds": 43200,
  "failureFactor": 5
}
```

### Password Policy

**Authentication** → **Password Policy**:

```
length(12) and upperCase(1) and lowerCase(1) and digits(1) and specialChars(1) and notUsername and notEmail and passwordHistory(5)
```

### Disable Insecure Flows

For every client: set `implicitFlowEnabled: false`, `directAccessGrantsEnabled: false`.

The only exceptions:
- `pipeline-*` clients need `serviceAccountsEnabled: true`
- `biovault-frontend` needs `standardFlowEnabled: true`

### Headers

**Realm Settings** → **Security Defenses** → **Headers**:

| Header                      | Value                                          |
|-----------------------------|------------------------------------------------|
| X-Frame-Options             | SAMEORIGIN                                     |
| Content-Security-Policy     | frame-src 'self'; frame-ancestors 'self'; object-src 'none'; |
| X-Content-Type-Options      | nosniff                                        |
| X-XSS-Protection            | 1; mode=block                                  |
| Strict-Transport-Security   | max-age=31536000; includeSubDomains            |
| Referrer-Policy             | no-referrer                                    |

---

## Realm Export (realm-export.json)

The `keycloak/realm-export.json` file in the capstone project captures all of the above configuration. When Keycloak starts with `--import-realm` and finds this file, it creates the realm exactly as configured — no manual steps required.

**What the export contains:**
- Realm metadata (name, display, settings)
- All clients with their configuration (IDs, flows, mappers)
- Realm roles and their descriptions
- Client roles
- Authentication flows (Browser, Direct Grant, Registration, etc.)
- Required actions
- WebAuthn policy
- Client scopes and protocol mappers
- Identity provider configurations (without secrets — those are env vars)

**What it does NOT contain:**
- Client secrets (these are `${CLIENT_SECRET_VAR}` placeholders)
- User accounts (import separately or create via seed script)
- User passwords
- Session state

**To generate a realm export from a running instance:**
```bash
docker exec -it biovault-keycloak-1 \
  /opt/keycloak/bin/kc.sh export \
  --realm biovault \
  --dir /tmp/exports \
  --users skip    # Don't include users — they're created by seed.sh

docker cp biovault-keycloak-1:/tmp/exports/biovault-realm.json ./keycloak/
```

---

## Verification Checklist

After completing setup, verify each piece:

```bash
# 1. Can fetch a token as a user
curl -s -X POST http://localhost:8080/realms/biovault/protocol/openid-connect/token \
  -d "grant_type=password&client_id=biovault-frontend&username=testuser&password=Password123!" \
  | jq .

# 2. Token contains expected claims
TOKEN=$(curl -s ... | jq -r '.access_token')
echo $TOKEN | cut -d. -f2 | base64 --decode | jq .
# Look for: realm_roles, irb_approved, institution, azp

# 3. Can fetch token as service account
curl -s -X POST http://localhost:8080/realms/biovault/protocol/openid-connect/token \
  -d "grant_type=client_credentials" \
  -d "client_id=genomics-analysis-service" \
  -d "client_secret=$CLIENT_SECRET" \
  | jq .

# 4. Service account token has correct roles
# Check: resource_access.genomics-analysis-service.roles = [pipeline.read, pipeline.write]

# 5. JWKS endpoint is accessible
curl -s http://localhost:8080/realms/biovault/protocol/openid-connect/certs | jq .

# 6. Authorization services endpoint is accessible
curl -s http://localhost:8080/realms/biovault/authz/protection/resource_set \
  -H "Authorization: Bearer $TOKEN" | jq .
```

---

## Continue Reading

- [[03_FASTAPI_BACKEND]] — the application code that consumes this Keycloak configuration
- [[04_DOCKER_COMPOSE]] — Docker Compose that starts all of this with one command
