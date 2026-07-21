# Keycloak — End-to-End Hands-On

> **Goal:** Go from zero to a working auth system. Realm → Client → Users → Tokens → Protected API → APISIX integration.

---

## What We're Building

```
React SPA (public client)
    ↓  Authorization Code + PKCE
Keycloak (auth server)
    ↓  JWT Access Token
FastAPI Backend (validates token, enforces roles)
    ↑  (optional: via APISIX gateway which validates JWT first)

Users:
  alice → realm role: user, client role: editor
  bob   → realm role: user, admin
  carol → admin group (inherits admin role)
```

---

## Step 1: Start Keycloak

```bash
docker run -d \
  --name keycloak \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.0 start-dev

# Wait for startup
docker logs -f keycloak | grep "Keycloak 26"
```

Open Admin Console: http://localhost:8080/admin
Login: admin / admin

---

## Step 2: Get Admin Token (for API operations)

```bash
export KEYCLOAK="http://localhost:8080"
export MASTER_TOKEN=$(curl -s -X POST \
  "$KEYCLOAK/realms/master/protocol/openid-connect/token" \
  -d "grant_type=password" \
  -d "client_id=admin-cli" \
  -d "username=admin" \
  -d "password=admin" | jq -r .access_token)

echo "Token acquired: ${MASTER_TOKEN:0:20}..."
```

---

## Step 3: Create a Realm

```bash
curl -s -X POST "$KEYCLOAK/admin/realms" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "realm": "myrealm",
    "displayName": "My Application",
    "enabled": true,
    "sslRequired": "none",
    "registrationAllowed": false,
    "loginWithEmailAllowed": true,
    "duplicateEmailsAllowed": false,
    "resetPasswordAllowed": true,
    "bruteForceProtected": true,
    "accessTokenLifespan": 300,
    "ssoSessionIdleTimeout": 1800,
    "ssoSessionMaxLifespan": 36000
  }'
echo "Realm created"
```

---

## Step 4: Create Realm Roles

```bash
# Create roles
for role in user admin editor viewer; do
  curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/roles" \
    -H "Authorization: Bearer $MASTER_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"name\": \"$role\"}"
  echo "Role created: $role"
done

# Get role IDs for later use
export USER_ROLE_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/roles/user" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r .id)
export ADMIN_ROLE_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/roles/admin" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r .id)
```

---

## Step 5: Create a Group

```bash
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/groups" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "admins"}'

export ADMINS_GROUP_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/groups?search=admins" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r '.[0].id')

# Assign admin role to the admins group
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/groups/$ADMINS_GROUP_ID/role-mappings/realm" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d "[{\"id\": \"$ADMIN_ROLE_ID\", \"name\": \"admin\"}]"
echo "Group created and admin role assigned"
```

---

## Step 6: Create Users

```bash
# Create alice
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/users" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "alice",
    "email": "alice@example.com",
    "firstName": "Alice",
    "lastName": "Smith",
    "enabled": true,
    "emailVerified": true,
    "attributes": { "department": ["engineering"] },
    "credentials": [{"type": "password", "value": "password123", "temporary": false}]
  }'

export ALICE_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/users?username=alice" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r '.[0].id')

# Assign user role to alice
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/users/$ALICE_ID/role-mappings/realm" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d "[{\"id\": \"$USER_ROLE_ID\", \"name\": \"user\"}]"

# Create carol (admin via group)
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/users" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "carol",
    "email": "carol@example.com",
    "firstName": "Carol",
    "lastName": "Admin",
    "enabled": true,
    "emailVerified": true,
    "credentials": [{"type": "password", "value": "password123", "temporary": false}]
  }'

export CAROL_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/users?username=carol" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r '.[0].id')

# Add carol to admins group
curl -s -X PUT "$KEYCLOAK/admin/realms/myrealm/users/$CAROL_ID/groups/$ADMINS_GROUP_ID" \
  -H "Authorization: Bearer $MASTER_TOKEN"

echo "Users created: alice (user role), carol (admins group)"
```

---

## Step 7: Create Clients

### Frontend SPA (public client)
```bash
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/clients" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "frontend-spa",
    "name": "Frontend SPA",
    "publicClient": true,
    "standardFlowEnabled": true,
    "implicitFlowEnabled": false,
    "directAccessGrantsEnabled": false,
    "serviceAccountsEnabled": false,
    "redirectUris": ["http://localhost:3000/*", "https://app.example.com/*"],
    "webOrigins": ["http://localhost:3000", "https://app.example.com"],
    "attributes": {
      "pkce.code.challenge.method": "S256"
    }
  }'
echo "Frontend SPA client created"
```

### Backend API (confidential, validates tokens)
```bash
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/clients" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "backend-api",
    "name": "Backend API",
    "publicClient": false,
    "standardFlowEnabled": false,
    "serviceAccountsEnabled": true,
    "directAccessGrantsEnabled": false,
    "bearerOnly": false
  }'

export BACKEND_CLIENT_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/clients?clientId=backend-api" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r '.[0].id')

# Get the client secret
export BACKEND_SECRET=$(curl -s "$KEYCLOAK/admin/realms/myrealm/clients/$BACKEND_CLIENT_ID/client-secret" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r .value)

echo "Backend API secret: $BACKEND_SECRET"
```

---

## Step 8: Add Audience Mapper to Frontend Client

Without this, `aud` won't contain `backend-api` and your API validation will fail.

```bash
export FRONTEND_CLIENT_ID=$(curl -s "$KEYCLOAK/admin/realms/myrealm/clients?clientId=frontend-spa" \
  -H "Authorization: Bearer $MASTER_TOKEN" | jq -r '.[0].id')

curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/clients/$FRONTEND_CLIENT_ID/protocol-mappers/models" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "backend-api-audience",
    "protocol": "openid-connect",
    "protocolMapper": "oidc-audience-mapper",
    "consentRequired": false,
    "config": {
      "included.client.audience": "backend-api",
      "id.token.claim": "false",
      "access.token.claim": "true"
    }
  }'

# Also add department attribute mapper
curl -s -X POST "$KEYCLOAK/admin/realms/myrealm/clients/$FRONTEND_CLIENT_ID/protocol-mappers/models" \
  -H "Authorization: Bearer $MASTER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "department",
    "protocol": "openid-connect",
    "protocolMapper": "oidc-usermodel-attribute-mapper",
    "config": {
      "user.attribute": "department",
      "claim.name": "department",
      "jsonType.label": "String",
      "id.token.claim": "true",
      "access.token.claim": "true"
    }
  }'
echo "Mappers added"
```

---

## Step 9: Get a Token (Test the Setup)

```bash
# Alice logs in (direct grant for testing only — use authorization code in prod)
export ALICE_TOKEN=$(curl -s -X POST \
  "$KEYCLOAK/realms/myrealm/protocol/openid-connect/token" \
  -d "grant_type=password" \
  -d "client_id=frontend-spa" \
  -d "username=alice" \
  -d "password=password123" \
  -d "scope=openid email profile" | jq -r .access_token)

# Decode and inspect the token
echo $ALICE_TOKEN | cut -d. -f2 | base64 -d 2>/dev/null | jq .
```

Expected token payload:
```json
{
  "sub": "alice-uuid",
  "iss": "http://localhost:8080/realms/myrealm",
  "aud": ["backend-api", "account"],
  "email": "alice@example.com",
  "department": "engineering",
  "realm_access": {
    "roles": ["user", "offline_access", "uma_authorization", "default-roles-myrealm"]
  },
  "exp": 1735696700
}
```

---

## Step 10: Protect a FastAPI Backend

```python
# main.py
from fastapi import FastAPI, Depends, HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import jwt, JWTError
import requests
from functools import lru_cache

app = FastAPI()
security = HTTPBearer()

KEYCLOAK_URL = "http://localhost:8080"
REALM = "myrealm"
AUDIENCE = "backend-api"

@lru_cache(maxsize=1)
def get_jwks():
    url = f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/certs"
    return requests.get(url).json()

def validate_token(credentials: HTTPAuthorizationCredentials = Security(security)):
    token = credentials.credentials
    try:
        jwks = get_jwks()
        payload = jwt.decode(
            token,
            jwks,
            algorithms=["RS256"],
            audience=AUDIENCE,
            issuer=f"{KEYCLOAK_URL}/realms/{REALM}"
        )
        return payload
    except JWTError as e:
        raise HTTPException(status_code=401, detail=f"Invalid token: {str(e)}")

def require_role(role: str):
    def checker(payload: dict = Depends(validate_token)):
        realm_roles = payload.get("realm_access", {}).get("roles", [])
        if role not in realm_roles:
            raise HTTPException(status_code=403, detail=f"Role '{role}' required")
        return payload
    return checker

# Public endpoint (no auth needed)
@app.get("/api/public")
def public():
    return {"message": "Anyone can access this"}

# Authenticated endpoint (any valid token)
@app.get("/api/profile")
def profile(payload: dict = Depends(validate_token)):
    return {
        "user_id": payload["sub"],
        "email": payload.get("email"),
        "department": payload.get("department"),
        "roles": payload.get("realm_access", {}).get("roles", [])
    }

# Admin-only endpoint
@app.get("/api/admin/users")
def admin_users(payload: dict = Depends(require_role("admin"))):
    return {"users": ["alice", "bob", "carol"]}
```

```bash
# Test
uvicorn main:app --port 8000

# Public
curl http://localhost:8000/api/public

# With alice's token
curl http://localhost:8000/api/profile \
  -H "Authorization: Bearer $ALICE_TOKEN"

# Admin — alice doesn't have admin role, should get 403
curl http://localhost:8000/api/admin/users \
  -H "Authorization: Bearer $ALICE_TOKEN"
# → 403 {"detail": "Role 'admin' required"}

# Get carol's token (she has admin via group)
export CAROL_TOKEN=$(curl -s -X POST \
  "$KEYCLOAK/realms/myrealm/protocol/openid-connect/token" \
  -d "grant_type=password" \
  -d "client_id=frontend-spa" \
  -d "username=carol" \
  -d "password=password123" \
  -d "scope=openid email profile" | jq -r .access_token)

curl http://localhost:8000/api/admin/users \
  -H "Authorization: Bearer $CAROL_TOKEN"
# → 200 {"users": ["alice", "bob", "carol"]}
```

---

## Step 11: Integrate with APISIX (Gateway-Level Auth)

Move JWT validation from your service to the APISIX gateway (from the API_GATEWAYS notes).

```bash
export APISIX_ADMIN="http://localhost:9180/apisix/admin"
export APISIX_KEY="your-apisix-admin-key"

# APISIX discovers Keycloak's public keys automatically via JWKS URL
# Create a route that validates Keycloak JWTs at the gateway
curl "$APISIX_ADMIN/routes/api-route" -X PUT \
  -H "X-API-KEY: $APISIX_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "backend-api-route",
    "uri": "/api/*",
    "upstream": {
      "type": "roundrobin",
      "nodes": { "localhost:8000": 1 }
    },
    "plugins": {
      "openid-connect": {
        "client_id": "backend-api",
        "client_secret": "'"$BACKEND_SECRET"'",
        "discovery": "http://localhost:8080/realms/myrealm/.well-known/openid-configuration",
        "bearer_only": true,
        "realm": "myrealm",
        "introspection_endpoint_auth_method": "client_secret_post",
        "token_signing_alg_values_expected": ["RS256"]
      }
    }
  }'
```

Now APISIX validates the JWT. Your FastAPI app doesn't need JWT validation code — the gateway rejects invalid tokens before they reach your service.

---

## Step 12: Verify the Discovery Endpoint

```bash
curl http://localhost:8080/realms/myrealm/.well-known/openid-configuration | jq '{
  issuer: .issuer,
  authorization_endpoint: .authorization_endpoint,
  token_endpoint: .token_endpoint,
  jwks_uri: .jwks_uri,
  userinfo_endpoint: .userinfo_endpoint,
  end_session_endpoint: .end_session_endpoint
}'
```

This is the URL you give to any OIDC library — it auto-discovers everything else.

---

## Common Issues and Fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Invalid token: Invalid audience` | `aud` claim doesn't match | Add Audience mapper to client, set `included.client.audience` |
| `Invalid token: Invalid issuer` | `iss` URL mismatch | Check `KC_HOSTNAME` / `frontendUrl` matches what your API expects |
| `Invalid token: Token expired` | `exp` in past | Short access token lifespan + working refresh flow |
| `403 role required` | User doesn't have role | Check Roles tab on user, check composite roles, check group role assignment |
| SSO not working | Different realm for two apps | Both apps must be clients in the SAME realm |
| `redirect_uri_mismatch` | Redirect URI not in allowed list | Add exact URI to client's `Valid Redirect URIs` |
| `PKCE required` | Public client, PKCE not set in request | Add `code_challenge` and `code_challenge_method=S256` |

---

## What You've Built

```
✓ Keycloak realm with security settings (brute force, token lifetimes)
✓ Three users (alice, carol) with different roles and group membership
✓ Public client for SPA with PKCE enforced
✓ Confidential client for backend API
✓ Audience mapper so API can validate 'aud' claim
✓ Department attribute mapped into JWT
✓ FastAPI backend validating JWTs locally (zero Keycloak calls per request)
✓ Role-based endpoint protection
✓ APISIX gateway-level JWT validation (optional layer)
```

---

## Quick Reference: Token Exchange Flows

```bash
# Authorization Code (prod) — use your app's login redirect
# Direct Grant (dev/testing only):
curl -X POST $KEYCLOAK/realms/myrealm/protocol/openid-connect/token \
  -d "grant_type=password&client_id=frontend-spa&username=alice&password=password123&scope=openid"

# Client Credentials (service-to-service):
curl -X POST $KEYCLOAK/realms/myrealm/protocol/openid-connect/token \
  -d "grant_type=client_credentials&client_id=backend-api&client_secret=$BACKEND_SECRET"

# Refresh:
curl -X POST $KEYCLOAK/realms/myrealm/protocol/openid-connect/token \
  -d "grant_type=refresh_token&client_id=frontend-spa&refresh_token=$REFRESH_TOKEN"

# Introspect:
curl -X POST $KEYCLOAK/realms/myrealm/protocol/openid-connect/token/introspect \
  -d "client_id=backend-api&client_secret=$BACKEND_SECRET&token=$ACCESS_TOKEN"

# Logout (back-channel):
curl -X POST $KEYCLOAK/realms/myrealm/protocol/openid-connect/logout \
  -d "client_id=frontend-spa&refresh_token=$REFRESH_TOKEN"
```
