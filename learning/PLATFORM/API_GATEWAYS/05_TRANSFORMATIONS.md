# API Gateway — Request & Response Transformations

> **Goal:** Know how to modify requests and responses at the gateway layer without touching upstream services.

---

## Why Transform at the Gateway

Your public API contract and your internal service API are two different things. The gateway bridges them.

- Service returns snake_case, clients expect camelCase → transform at gateway
- Client sends `X-Api-Version: 2` header → gateway rewrites path to v2 service
- Service returns sensitive fields (internal IDs, debug info) → gateway strips them
- Merging two services' responses into one payload → gateway aggregation

The gateway lets you **evolve your internal architecture without breaking external clients**.

---

## Request Transformations

### Add Headers
Inject context from auth into service requests:
```yaml
# Kong request-transformer plugin
plugins:
  - name: request-transformer
    config:
      add:
        headers:
          - X-Request-Id:$(uuid)       # unique request ID for tracing
          - X-User-Id:$(consumer.id)   # from JWT/API key auth
          - X-Service-Name:gateway
```

### Remove Headers
Strip credentials before forwarding — service shouldn't see raw tokens:
```yaml
      remove:
        headers:
          - Authorization
          - Cookie
          - X-Internal-Debug
```

### Rename Headers
Client sends `X-Auth-Token`, service expects `Authorization`:
```yaml
      rename:
        headers:
          - X-Auth-Token:Authorization
```

### Add/Remove Query Parameters
```yaml
      add:
        querystring:
          - internal_caller:gateway
      remove:
        querystring:
          - debug               # strip debug=true before it reaches service
          - trace
```

### Rewrite JSON Body
Change field names, add fields, remove fields:
```yaml
plugins:
  - name: request-transformer
    config:
      replace:
        body:
          - user_id:$(consumer.custom_id)   # overwrite user_id with gateway-known ID
      add:
        body:
          - request_source:mobile_app
      remove:
        body:
          - client_secret              # NEVER forward secrets to service
```

---

## Response Transformations

### Add Response Headers
```yaml
plugins:
  - name: response-transformer
    config:
      add:
        headers:
          - X-Content-Type-Options:nosniff
          - X-Frame-Options:DENY
          - Strict-Transport-Security:max-age=31536000
          - Cache-Control:no-store
```
These security headers should be on every response. Add them once at the gateway, not in every service.

### Remove Sensitive Response Fields
Service returns internal debugging info or DB IDs you don't want public:
```yaml
      remove:
        headers:
          - X-Powered-By        # don't leak tech stack
          - Server              # don't leak nginx version
          - X-Debug-Info
```

---

## Request Body Transformation (JSON → JSON)

More complex transformations require a custom Lua plugin (Kong) or a dedicated transformer service. For basic cases, use the request-transformer plugin. For complex reshaping (renaming 20 fields, merging arrays), use a lightweight middleware service.

**Pattern: Versioned Gateway**
```
External:  POST /api/v2/orders  { "customerId": 123, "lineItems": [...] }
Internal:  POST /orders          { "customer_id": 123, "line_items": [...] }
```

The gateway transforms camelCase → snake_case. Your internal service never needs to know about the v2 naming convention.

---

## Path Rewriting (Covered in Routing, Repeated Here for Context)

```
Client:  GET /api/v1/orders/123
Gateway: strips /api/v1 → forwards GET /orders/123 to Order Service
```

Combine with versioning: `/api/v2/orders/123` → different service or same service with version header injected.

---

## Response Aggregation (API Composition)

Advanced pattern: the gateway calls multiple upstream services and merges the responses.

```
Client: GET /api/dashboard

Gateway:
  1. GET /api/users/me         → { name: "Alice", plan: "pro" }
  2. GET /api/orders?limit=5   → [{ id: 1, ... }, ...]
  3. GET /api/usage/today      → { api_calls: 842, limit: 10000 }

Gateway merges: { user: {...}, recent_orders: [...], usage: {...} }
Gateway returns merged response to client
```

**Not all gateways support this natively.** Kong doesn't. You'd use a **Backend for Frontend (BFF)** pattern — a thin aggregation service the gateway routes to, which then calls the individual services.

**Tools for aggregation gateways:** GraphQL (the resolver does the aggregation), AWS AppSync, custom Express/FastAPI BFF layer.

---

## Caching

The gateway can cache upstream responses, avoiding repeated calls for identical requests.

```yaml
# Kong proxy-cache plugin
plugins:
  - name: proxy-cache
    service: product-service
    config:
      response_code:
        - 200
        - 301
      request_method:
        - GET
        - HEAD
      content_type:
        - application/json
      cache_ttl: 300              # 5 minutes
      strategy: memory            # or: redis for distributed cache
      vary_headers:
        - Accept-Encoding
        - Accept-Language
```

**Response headers added:**
```
X-Cache-Status: Hit    # served from cache
X-Cache-Status: Miss   # cache miss, fetched from upstream
Age: 120               # seconds since cached
```

**What NOT to cache:**
- POST/PUT/DELETE requests — never
- Responses with `Authorization` or `Set-Cookie` unless you know what you're doing
- Per-user data without varying on User-ID (you'd serve Alice's data to Bob)

**Cache invalidation:** When data changes, purge the cache. Kong supports `DELETE /proxy-cache/{cache_key}` to purge specific entries.

---

## Protocol Translation

Gateways can translate between protocols:

| Client Protocol | Upstream Protocol | Use Case |
|---|---|---|
| HTTP/REST | gRPC | Client is HTTP-only, service is gRPC |
| HTTP/REST | GraphQL | Expose REST surface over internal GraphQL |
| WebSocket | HTTP long-poll | Protocol upgrade |

**gRPC transcoding example (with Envoy/Kong Enterprise):**
```
Client: POST /api/orders/create  { "amount": 99.99 }
Gateway: translates to gRPC call CreateOrder({ amount: 99.99 }) on Order Service
Service: returns gRPC response
Gateway: translates back to JSON { "orderId": "abc123" }
```

This lets REST clients consume gRPC services without changes to either side.

---

## SSL/TLS Termination

The gateway handles HTTPS from clients. Backend services communicate over plain HTTP within your trusted network.

```
Client → HTTPS (encrypted) → Gateway → HTTP (plain) → Service
```

**Why terminate at the gateway:**
- Certificates in one place (not every service)
- Services don't need TLS configuration
- Gateway can inspect request content (can't inspect encrypted traffic end-to-end)

**Config (NGINX):**
```nginx
server {
    listen 443 ssl;
    ssl_certificate     /certs/api.example.com.crt;
    ssl_certificate_key /certs/api.example.com.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_session_cache   shared:SSL:10m;

    location / {
        proxy_pass http://backend;    # plain HTTP internally
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    return 301 https://$host$request_uri;
}
```

**Kong (Cloudflare-issued cert with auto-renewal via cert-manager):**
```yaml
certificates:
  - cert: |
      -----BEGIN CERTIFICATE-----
      ...
    key: |
      -----BEGIN PRIVATE KEY-----
      ...
    snis:
      - api.example.com
      - staging.example.com
```

---

## Check Your Understanding

1. Why should `Authorization` headers be removed before forwarding to upstream services?
2. You need to add security headers (`X-Frame-Options`, `HSTS`) to every response. Where do you add them and why?
3. What is the risk of caching a GET endpoint that returns user-specific data without varying on the user's identity?
4. What is SSL termination and why is it done at the gateway rather than at each service?
5. A client sends camelCase JSON but your service expects snake_case. Where does the transformation happen?
