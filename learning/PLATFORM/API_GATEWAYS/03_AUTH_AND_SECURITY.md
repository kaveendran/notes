# API Gateway — Auth and Security

> **Goal:** Know every auth mechanism a gateway can enforce, how each works mechanically, and when to use each.

---

## Why Auth at the Gateway

Without gateway-level auth, every service must implement auth logic. This means:
- Different services make different mistakes
- One service skips a check — you have an exploit
- Rotating an API key means updating every service

With gateway auth:
- Auth code lives in one place
- Service only receives requests the gateway already validated
- Service trusts `X-User-Id` header injected by gateway — it never sees credentials

This is called **auth offloading** or **perimeter auth**.

---

## Auth Mechanism 1: API Keys

**How it works:**
1. Client generates or receives a static key: `sk_live_abc123xyz`
2. Client sends it on every request: `Authorization: ApiKey sk_live_abc123xyz` or `?api_key=sk_live_abc123xyz`
3. Gateway looks up the key in its database (Redis or Postgres)
4. If key exists and is active → allow, inject `X-Consumer-Id` header
5. If key missing or revoked → 401

**When to use:** Machine-to-machine calls, developer APIs, simple integrations where you control both sides.

**Weakness:** Keys are static. Leaked key = full access until manually revoked. No expiry unless you implement it.

**Kong API Key plugin:**
```yaml
plugins:
  - name: key-auth
    service: order-service
    config:
      key_names:
        - apikey              # header name
        - api_key             # query param name
      hide_credentials: true  # strip the key before forwarding to service
```

To create a consumer and give them a key:
```bash
# Create consumer
curl -X POST http://kong:8001/consumers -d username=my-app

# Create key for that consumer
curl -X POST http://kong:8001/consumers/my-app/key-auth
# Returns: { "key": "abc123xyz..." }
```

---

## Auth Mechanism 2: JWT (JSON Web Tokens)

**How it works:**
1. Client authenticates with an auth server (your login service), gets a signed JWT
2. JWT = `header.payload.signature` — all base64-encoded, separated by dots
3. Client sends: `Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...`
4. Gateway validates the signature using the auth server's **public key**
5. If valid and not expired → allow, extract claims (`sub`, `role`, etc.)
6. Gateway injects claims as headers: `X-User-Id: 42`, `X-User-Role: admin`

**JWT structure:**
```json
// Header
{ "alg": "RS256", "typ": "JWT" }

// Payload (claims)
{
  "sub": "user:42",
  "iss": "https://auth.example.com",
  "exp": 1735689600,
  "roles": ["admin"]
}

// Signature = RS256(base64(header) + "." + base64(payload), private_key)
```

**The gateway only needs the public key** to verify the signature. It never needs the private key. This is the key security property.

**Validation the gateway must perform:**
```
1. signature valid?           → if not, 401
2. exp (expiry) > now?        → if not, 401
3. iss (issuer) = expected?   → if not, 401
4. aud (audience) matches?    → if configured, validate it
```

**Kong JWT plugin:**
```yaml
plugins:
  - name: jwt
    service: order-service
    config:
      claims_to_verify:
        - exp                 # validate expiry
      key_claim_name: kid     # header field that identifies which key to use
```

Register the public key with Kong:
```bash
curl -X POST http://kong:8001/consumers/my-app/jwt \
  --data "algorithm=RS256" \
  --data "rsa_public_key=-----BEGIN PUBLIC KEY-----..."
```

**When to use:** User-facing APIs, any scenario where tokens expire automatically, when you have an external identity provider (Auth0, Keycloak, Cognito).

---

## Auth Mechanism 3: OAuth 2.0 / Token Introspection

**The flow (client credentials — machine-to-machine):**
```
1. Client: POST /oauth/token  { client_id, client_secret, grant_type: "client_credentials" }
2. Auth server: returns { access_token: "opaque-token-xyz", expires_in: 3600 }
3. Client: GET /api/orders  Authorization: Bearer opaque-token-xyz
4. Gateway: POST /introspect  { token: "opaque-token-xyz" }
5. Auth server: { active: true, sub: "client:123", scope: "orders:read" }
6. Gateway: allow, inject X-Client-Id: 123
```

**Token introspection** = gateway asks auth server "is this token valid?" on every request. Slower (extra HTTP call) but allows **immediate revocation** — revoke at auth server, no waiting for JWT expiry.

**JWT vs Token Introspection tradeoff:**
| | JWT | Introspection |
|---|---|---|
| Revocation speed | Up to `exp` delay (minutes/hours) | Immediate |
| Latency added | 0 (local validation) | 1 extra HTTP call per request |
| Auth server load | Zero | Every request hits auth server |
| Use when | Low-security, short-lived tokens ok | Immediate revocation required |

**Hybrid approach:** Use JWTs with short expiry (5 min) + refresh tokens. Revocation window = 5 min max.

---

## Auth Mechanism 4: mTLS (Mutual TLS)

**How it works:**
- Normal TLS: server proves its identity to client (certificate)
- **mTLS**: client also proves its identity to server (client certificate)
- Gateway checks the client certificate is signed by a trusted CA
- No passwords, no tokens — identity is the certificate itself

**When to use:** Service-to-service auth inside a network, high-security B2B integrations, when you control both sides of the connection.

**Not common for browser clients** — browser users can't easily manage certificates. Use JWTs for that.

---

## Security: IP Allowlisting / Denylisting

Block or allow specific IPs or CIDR ranges:

```yaml
# Kong IP Restriction plugin
plugins:
  - name: ip-restriction
    route: admin-route
    config:
      allow:
        - 10.0.0.0/8          # internal network only
        - 203.0.113.0/24      # specific office IP
```

Use for:
- Admin routes only accessible from internal network
- Blocking known malicious IP ranges
- Country-level blocking (use with GeoIP plugin)

**Caveat:** If your gateway is behind a load balancer, the source IP you see is the load balancer's IP. You need `proxy_set_header X-Forwarded-For` and configure the gateway to trust that header.

---

## Security: CORS

Cross-Origin Resource Sharing — browser's security mechanism. Browser blocks JS from `app.example.com` making requests to `api.example.com` unless the API explicitly allows it.

The gateway handles CORS centrally so no service needs to:

```yaml
# Kong CORS plugin
plugins:
  - name: cors
    service: order-service
    config:
      origins:
        - https://app.example.com
        - https://staging.example.com
      methods:
        - GET
        - POST
        - PUT
        - DELETE
      headers:
        - Authorization
        - Content-Type
      credentials: true         # allow cookies
      max_age: 3600             # cache preflight for 1 hour
```

**What happens without this:** Browser sends OPTIONS preflight, gets no CORS headers, blocks the actual request. Users get "CORS error" — confusing, not a code bug.

---

## Security: Request Validation

Reject malformed requests before they hit your service:

```yaml
# Kong Request Validator plugin
plugins:
  - name: request-validator
    service: order-service
    config:
      body_schema: |
        {
          "type": "object",
          "required": ["amount", "currency"],
          "properties": {
            "amount": { "type": "number", "minimum": 0.01 },
            "currency": { "type": "string", "enum": ["USD", "EUR", "GBP"] }
          }
        }
      parameter_schema:
        - name: order_id
          in: path
          required: true
          schema:
            type: integer
      verbose_response: false    # don't leak schema details to clients
```

Stops invalid inputs from ever reaching your service. Service can trust inputs have been pre-validated.

---

## Auth Header Injection (Downstream Trust)

After validating the token, the gateway should:
1. **Strip** the original `Authorization` header — service doesn't need the raw token
2. **Inject** extracted claims as headers the service trusts

```yaml
# Kong Request Transformer plugin (after JWT plugin runs)
plugins:
  - name: request-transformer
    config:
      remove:
        headers:
          - Authorization        # strip raw JWT
      add:
        headers:
          - X-User-Id:$(jwt.sub)
          - X-User-Role:$(jwt.roles)
```

Your service code:
```python
@app.get("/orders/{order_id}")
def get_order(order_id: int, x_user_id: str = Header(...)):
    # No JWT validation here — gateway already did it
    # Just trust x_user_id
    return db.get_order(order_id, owner_id=x_user_id)
```

**Security caveat:** If clients can bypass the gateway and call services directly (e.g., internal network), they could inject fake `X-User-Id` headers. Solutions:
1. Services only accept requests from gateway's IP
2. Use mTLS between gateway and services
3. Network policy blocks direct client access to service ports

---

## Complete Auth Flow (JWT Example)

```
1.  User logs in: POST /auth/login { email, password }
    Auth Service: validates, returns JWT (signed with RS256 private key)

2.  User calls API: GET /api/orders/123
    Headers: Authorization: Bearer eyJ...

3.  Gateway JWT plugin:
    a. Extract JWT from Authorization header
    b. Decode header → find kid (key ID)
    c. Look up public key for that kid (from JWKS endpoint or local config)
    d. Verify signature with public key
    e. Check exp not in past
    f. Check iss = "https://auth.example.com"
    → PASS

4.  Gateway Request Transformer:
    a. Remove Authorization header
    b. Add X-User-Id: 42
    c. Add X-User-Role: user

5.  Gateway routes to Order Service

6.  Order Service receives:
    GET /orders/123
    X-User-Id: 42
    X-User-Role: user
    (No JWT — never saw it)
```

---

## Check Your Understanding

1. What is the difference between API keys and JWTs in terms of revocation?
2. Why does the gateway only need the public key to validate a JWT?
3. What is the security risk of letting services receive raw `Authorization` headers?
4. When would you choose token introspection over JWT local validation?
5. Why can't CORS be enforced by the client-side JavaScript?
