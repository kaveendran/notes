# Keycloak — Authorization Services

> **Goal:** Understand fine-grained authorization — protecting individual resources with policies, not just checking roles.

---

## RBAC vs Fine-Grained Authorization

**RBAC (what you've been doing):**
```python
roles = token["realm_access"]["roles"]
if "admin" in roles:
    allow()
```
Simple. Works for most cases. But it can't answer: "Can Alice edit *this specific document* she owns?"

**Fine-grained authorization (what this chapter covers):**
```
"Alice can READ document:123 (she's the owner)"
"Bob can EDIT document:123 only between 9am–5pm"
"Service account X can CALL /api/payments/process if its scope includes payments:write"
```

Keycloak Authorization Services implement the **UMA 2.0** (User-Managed Access) standard on top of OAuth2.

---

## The 4 Core Concepts

### 1. Resource
The thing being protected. Can be a URL, a file, a specific row in a DB, a UI element.

```json
{
  "name": "document:123",
  "type": "document",
  "uris": ["/api/documents/123"],
  "scopes": ["document:read", "document:edit", "document:delete"],
  "owner": "alice"           // optional — resource-level ownership
}
```

Resources can be **server-managed** (admins define them) or **user-managed** (users own them via UMA).

### 2. Scope
A bounded action on a resource. Examples: `read`, `write`, `delete`, `approve`.

A scope is not a role. It represents what can be done TO a resource.

### 3. Policy
A reusable condition that answers: "should access be granted?" Policies are independent of resources.

### 4. Permission
The link: "Policy P applies when accessing Resource R with Scope S."

```
Permission = Resource + Scope + Policy
"Alice can EDIT document:123 IF she is the owner AND it's business hours"
```

---

## Enabling Authorization on a Client

Authorization Services are enabled per-client (the resource server — your API).

```
Admin Console → Clients → my-api → Settings
  Client authentication: ON   (must be confidential)
  Authorization: ON           (enables the Authorization tab)
```

A new **Authorization** tab appears on the client.

---

## Resources — Defining What to Protect

**Admin Console → Clients → my-api → Authorization → Resources → Create**

```json
{
  "name": "Premium Report",
  "type": "report",
  "uris": ["/api/reports/premium/*"],
  "scopes": ["report:view", "report:export", "report:delete"],
  "attributes": {
    "classification": "confidential"
  }
}
```

**Via Protection API (resource server registers its own resources):**
```bash
# Resource server (your API) registers resources dynamically
curl -X POST http://keycloak:8080/realms/myrealm/authz/protection/resource_set \
  -H "Authorization: Bearer $SERVICE_ACCOUNT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "document:456",
    "type": "document",
    "resource_scopes": ["document:read", "document:edit"],
    "uris": ["/api/documents/456"]
  }'
```

---

## Policies — The Conditions

### Role-Based Policy
```json
{
  "name": "Admin Role Policy",
  "type": "role",
  "roles": [
    { "id": "admin", "required": true }
  ],
  "logic": "POSITIVE"   // POSITIVE = grant if condition true, NEGATIVE = invert
}
```

### User-Based Policy
```json
{
  "name": "Alice Only",
  "type": "user",
  "users": ["alice-uuid"]
}
```

### Group-Based Policy
```json
{
  "name": "Engineering Group Policy",
  "type": "group",
  "groups": [
    { "id": "engineering-group-uuid", "extendChildren": true }
  ]
}
```

`extendChildren: true` — policy also applies to all subgroups.

### JavaScript Policy (Maximum Flexibility)
```javascript
// name: "Business Hours Policy"
var context = $evaluation.getContext();
var time = new Date();
var hour = time.getHours();

// Allow only Mon-Fri, 9am-5pm
var day = time.getDay();  // 0=Sun, 6=Sat
if (day >= 1 && day <= 5 && hour >= 9 && hour < 17) {
  $evaluation.grant();
} else {
  $evaluation.deny();
}
```

```javascript
// name: "Owner Policy"
var identity = $evaluation.getContext().getIdentity();
var resource = $evaluation.getPermission().getResource();

// Grant if user is the resource owner
if (resource.getOwner() === identity.getId()) {
  $evaluation.grant();
}
```

### Aggregated Policy (Combine Policies)
```json
{
  "name": "Senior Engineer Access",
  "type": "aggregate",
  "policies": ["Engineering Group Policy", "Senior Role Policy"],
  "decisionStrategy": "UNANIMOUS"   // ALL policies must grant
                                     // AFFIRMATIVE = at least one must grant
}
```

### Client Scope Policy
```json
{
  "name": "Reports Scope Required",
  "type": "scope",
  "clientScopes": [
    { "id": "reports:view", "required": true }
  ]
}
```

Only allows access if the token contains the `reports:view` scope. The API can enforce that the calling app actually requested the right scope.

### Time-Based Policy
```json
{
  "name": "Business Hours",
  "type": "time",
  "notBefore": "2024-01-01 09:00:00",
  "notOnOrAfter": "2026-12-31 17:00:00",
  "dayMonth": 1,          // day of month
  "dayMonthEnd": 31,
  "month": 1,
  "monthEnd": 12,
  "hour": 9,              // allow from 9am
  "hourEnd": 17,          // to 5pm
  "minute": 0,
  "minuteEnd": 0
}
```

---

## Permissions — Linking Policies to Resources

### Resource-Based Permission
```json
{
  "name": "Premium Report Permission",
  "type": "resource",
  "resources": ["Premium Report"],
  "policies": ["Admin Role Policy", "Reports Scope Required"],
  "decisionStrategy": "UNANIMOUS"
}
```

### Scope-Based Permission
Controls which users can perform which actions on a resource:
```json
{
  "name": "Document Edit Permission",
  "type": "scope",
  "resources": ["document"],
  "scopes": ["document:edit"],
  "policies": ["Owner Policy", "Business Hours Policy"],
  "decisionStrategy": "UNANIMOUS"   // must own the document AND be in business hours
}
```

---

## Policy Decision Strategies

On each permission (and on the resource server as a whole):

| Strategy | Meaning |
|---|---|
| **AFFIRMATIVE** | At least one policy grants → access allowed (permissive) |
| **UNANIMOUS** | ALL policies must grant → access allowed (restrictive) |
| **CONSENSUS** | More policies grant than deny → access allowed |

---

## Policy Enforcement Mode (Resource Server Level)

```
Admin Console → Clients → my-api → Authorization → Settings

Policy Enforcement Mode:
  Enforcing  → default deny. Only explicit permissions can allow. (Secure default)
  Permissive → default allow. Policies only restrict.
  Disabled   → bypass all authorization checks.
```

**Always use `Enforcing` in production.** `Permissive` is useful when migrating to authorization services (add policies incrementally without breaking things).

---

## Getting Authorization (RPT Token)

Your app gets a regular access token. To access protected resources, it exchanges it for an **RPT (Requesting Party Token)** — an access token enriched with granted permissions.

```bash
# Exchange access token for RPT with requested permissions
curl -X POST http://keycloak:8080/realms/myrealm/protocol/openid-connect/token \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -d "grant_type=urn:ietf:params:oauth:grant-type:uma-ticket" \
  -d "audience=my-api" \
  -d "permission=Premium Report#report:view"  # resource#scope

# Response:
{
  "access_token": "eyJhbGci...",  // the RPT
  "token_type": "Bearer"
}
```

The RPT contains:
```json
{
  "authorization": {
    "permissions": [
      {
        "rsid": "premium-report-resource-id",
        "rsname": "Premium Report",
        "scopes": ["report:view"]
      }
    ]
  }
}
```

---

## Policy Enforcement Point (PEP) — Enforcing in Your API

Your API must check the RPT before allowing access.

**Option 1: Check permissions manually**
```python
import jwt

def check_permission(token: str, resource: str, scope: str):
    payload = jwt.decode(token, PUBLIC_KEY, algorithms=["RS256"])
    permissions = payload.get("authorization", {}).get("permissions", [])
    
    for perm in permissions:
        if perm["rsname"] == resource and scope in perm.get("scopes", []):
            return True
    
    raise HTTPException(403, f"Access denied to {resource}#{scope}")

# In your route:
@app.get("/api/reports/premium/{report_id}")
def get_report(report_id: str, token: str = Depends(get_token)):
    check_permission(token, "Premium Report", "report:view")
    return get_report_data(report_id)
```

**Option 2: Keycloak Policy Enforcer (Java/Spring Boot)**
The official Keycloak adapter can enforce policies automatically by config — no code in every endpoint.

---

## UMA — User-Managed Access (Delegation)

UMA extends authorization to let **users share resources with other users**.

```
Alice owns document:123
Alice wants to share it (read-only) with Bob

1. Bob requests access to document:123:
   POST /realms/myrealm/authz/protection/permission
   (Bob's token + resource ID)
   → Gets a permission ticket

2. Alice is notified (or manually approves in Account Console)

3. Keycloak issues Bob an RPT with document:read for document:123

4. Bob can now read document:123 (but not edit/delete)
```

Enable in resource server settings: `User-Managed Access: ON`

---

## Evaluating Policies (Debugging)

Admin Console → Clients → my-api → Authorization → Evaluate

```
Identity: alice
Client: my-frontend
Resources: Premium Report
Scopes: report:view

→ Shows exactly which policies ran, which granted, which denied, final decision
```

This is your debugging tool. When access is unexpectedly denied, run the evaluator to see exactly why.

---

## Check Your Understanding

1. What is the difference between a Policy and a Permission in Keycloak Authorization Services?
2. You want to allow access only if the user owns the resource AND it's a business day. Which policy types and what decision strategy?
3. What is the difference between an access token and an RPT?
4. Policy enforcement mode is set to `Enforcing`. No permissions are defined. What happens when any resource is accessed?
5. What is UMA and when would you use it?
