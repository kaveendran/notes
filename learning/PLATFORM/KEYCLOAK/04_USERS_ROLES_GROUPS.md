# Keycloak — Users, Roles, and Groups

> **Goal:** Master the identity model — who users are, what they can do, and how to organise them.

---

## Users

### Creating a User

Admin Console → Users → Add user

```json
{
  "username": "alice",
  "email": "alice@example.com",
  "firstName": "Alice",
  "lastName": "Smith",
  "enabled": true,
  "emailVerified": true,
  "attributes": {
    "department": ["engineering"],
    "tenantId": ["tenant-123"],
    "slack_handle": ["@alice"]
  }
}
```

**Via Admin API:**
```bash
curl -X POST http://keycloak:8080/admin/realms/myrealm/users \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "alice",
    "email": "alice@example.com",
    "firstName": "Alice",
    "lastName": "Smith",
    "enabled": true,
    "emailVerified": true,
    "attributes": {
      "department": ["engineering"]
    },
    "credentials": [{
      "type": "password",
      "value": "SecurePass123!",
      "temporary": false
    }]
  }'
```

---

### User Attributes — Custom Data in Tokens

Attributes are key-value pairs on the user. Any attribute can be mapped into the JWT.

**Set attribute:**
```bash
curl -X PUT http://keycloak:8080/admin/realms/myrealm/users/{user-id} \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "attributes": { "tenantId": ["tenant-xyz"], "plan": ["pro"] } }'
```

**Map to token** via Protocol Mapper (on the client):
```
Mapper Type: User Attribute
User Attribute: tenantId
Token Claim Name: tenant_id
Claim JSON Type: String
Multivalued: false
Add to access token: ON
```

Token now contains:
```json
{ "sub": "...", "tenant_id": "tenant-xyz", "plan": "pro" }
```

---

### Required Actions

Actions a user **must complete before accessing anything**. Set them at user creation or force them later.

| Required Action | What It Forces |
|---|---|
| `UPDATE_PASSWORD` | Must change password on next login |
| `VERIFY_EMAIL` | Must click email verification link |
| `CONFIGURE_TOTP` | Must set up OTP app (MFA enrollment) |
| `UPDATE_PROFILE` | Must fill in profile fields |
| `TERMS_AND_CONDITIONS` | Must accept T&C |
| `WEBAUTHN_REGISTER` | Must register a passkey/security key |

```bash
# Force password change at next login
curl -X PUT http://keycloak:8080/admin/realms/myrealm/users/{user-id} \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "requiredActions": ["UPDATE_PASSWORD", "VERIFY_EMAIL"] }'
```

---

### User Sessions

View and terminate active sessions:
```bash
# Get user's active sessions
curl http://keycloak:8080/admin/realms/myrealm/users/{user-id}/sessions \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Terminate all sessions for a user (force re-login)
curl -X DELETE http://keycloak:8080/admin/realms/myrealm/users/{user-id}/sessions \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

Use case: User reports account compromise → terminate all sessions immediately.

---

## Roles

### Realm Roles

Available to all clients in the realm. Use for organisation-wide permissions.

```bash
# Create realm role
curl -X POST http://keycloak:8080/admin/realms/myrealm/roles \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "name": "admin", "description": "Full administrative access" }'

# List realm roles
curl http://keycloak:8080/admin/realms/myrealm/roles \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Assign realm role to user
curl -X POST http://keycloak:8080/admin/realms/myrealm/users/{user-id}/role-mappings/realm \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '[{"id": "{role-id}", "name": "admin"}]'
```

In the token, realm roles appear under:
```json
"realm_access": {
  "roles": ["admin", "user", "offline_access"]
}
```

---

### Client Roles

Scoped to a specific client. Use when different apps have different permission models.

```bash
# Create client role
curl -X POST http://keycloak:8080/admin/realms/myrealm/clients/{client-uuid}/roles \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "name": "order-manager", "description": "Can create and edit orders" }'

# Assign client role to user
curl -X POST http://keycloak:8080/admin/realms/myrealm/users/{user-id}/role-mappings/clients/{client-uuid} \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '[{"id": "{role-id}", "name": "order-manager"}]'
```

In the token, client roles appear under:
```json
"resource_access": {
  "my-app": {
    "roles": ["order-manager", "viewer"]
  }
}
```

**Pattern:** Use realm roles for cross-cutting concerns (`admin`, `active-user`). Use client roles for app-specific permissions (`order-manager`, `report-viewer`).

---

### Composite Roles

A role that contains other roles. User gets the composite → gets all constituent roles automatically.

```bash
# Create composite role
curl -X POST http://keycloak:8080/admin/realms/myrealm/roles \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "name": "superadmin", "composite": true }'

# Add constituent roles to it
curl -X POST http://keycloak:8080/admin/realms/myrealm/roles/superadmin/composites \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '[
    {"id": "{admin-role-id}", "name": "admin"},
    {"id": "{billing-role-id}", "name": "billing-manager"},
    {"id": "{user-mgr-role-id}", "name": "user-manager"}
  ]'
```

A user with `superadmin` now has all three constituent roles in their token automatically.

**Default roles:** There is a special `default-roles-{realmname}` composite role. Every new user automatically gets this. Add roles to it that all users should have (`viewer`, `basic-access`).

---

## Groups

### Creating a Group Hierarchy

```bash
# Create top-level group
curl -X POST http://keycloak:8080/admin/realms/myrealm/groups \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "name": "engineering" }'

# Create subgroup
curl -X POST http://keycloak:8080/admin/realms/myrealm/groups/{parent-group-id}/children \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{ "name": "backend" }'
```

Result:
```
/engineering
  /backend
  /frontend
  /devops
```

---

### Assigning Roles to Groups

All users in the group inherit these roles:
```bash
# Assign realm role to group
curl -X POST http://keycloak:8080/admin/realms/myrealm/groups/{group-id}/role-mappings/realm \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '[{"id": "{developer-role-id}", "name": "developer"}]'

# Assign client role to group
curl -X POST http://keycloak:8080/admin/realms/myrealm/groups/{group-id}/role-mappings/clients/{client-uuid} \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '[{"id": "{role-id}", "name": "ci-access"}]'
```

---

### Group Attributes — Shared Attributes

Attributes on a group are inherited by all members. Useful for injecting tenant-level data:
```json
{
  "attributes": {
    "slack_workspace": ["engineering-slack"],
    "cost_center": ["CC-456"]
  }
}
```

Members get these attributes in their token via User Attribute mapper (set `Aggregate attribute values` ON to merge group + user attributes).

---

### Adding Users to Groups

```bash
# Add user to group
curl -X PUT http://keycloak:8080/admin/realms/myrealm/users/{user-id}/groups/{group-id} \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Default group — auto-assign new users to a group
# Admin Console → Groups → {group} → ⋮ → Set as default group
```

---

### Group Membership in Token

Add the Group Membership protocol mapper to include group paths in the token:
```
Mapper Type:     Group Membership
Token Claim Name: groups
Full group path:  ON    → includes /engineering/backend
Add to access token: ON
```

Token:
```json
{ "groups": ["/engineering/backend", "/engineering"] }
```

Your API can authorize by group membership:
```python
groups = token.get("groups", [])
if "/engineering/backend" not in groups:
    raise HTTPException(403, "Backend engineers only")
```

---

## Role vs Group — When to Use Which

| Use Roles When | Use Groups When |
|---|---|
| Granting specific permissions | Organising users by team/dept |
| Business-logic authorization (`can_edit`, `can_approve`) | Hierarchy matters (parent inherits to children) |
| Your app checks `token.roles` | Bulk attribute assignment |
| Cross-client permissions | Onboarding (add to group → gets all needed roles) |

**Real-world pattern:**
```
Groups (org structure):
  /sales-team
  /engineering/backend
  /engineering/devops

Roles (permissions):
  editor, viewer, admin, billing-access

Assignment:
  /sales-team          → gets: viewer, crm-user
  /engineering/backend → gets: developer, ci-access
  /engineering/devops  → gets: developer, ci-access, deploy-access

Users join groups → automatically get correct roles
No need to assign roles individually per user
```

---

## Scope Mapping — Controlling What Roles Appear in Tokens

By default, ALL roles a user has appear in the token. This exposes information about roles other clients don't need.

**Client Scope → Scope tab → Role Scope Mappings:**
Filter which roles can appear in a client's token.

```
my-frontend-client → can only include roles: viewer, editor
(admin role never appears in this client's tokens, even if user has it)
```

This is the principle of least privilege at the token level.

---

## Check Your Understanding

1. A user is in `/engineering/backend` group. The group has `developer` role. The user also has `viewer` role directly. What roles appear in their token?
2. You create a `superadmin` composite role containing `admin`, `billing`. A user has `superadmin` assigned. What does `realm_access.roles` contain in their token?
3. What is `default-roles-{realmname}` and how does it work?
4. You want all new users to automatically be in the `customers` group. How?
5. Why should you restrict which roles appear in a client's token via scope mappings?
