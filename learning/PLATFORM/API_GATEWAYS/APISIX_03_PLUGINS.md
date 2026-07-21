# Apache APISIX — Plugins: Complete Reference

> **Goal:** Every plugin category, how the plugin lifecycle works, and complete config for the most important plugins.

---

## The Plugin System

APISIX has ~100 built-in plugins. You **enable** them by including them in a route/service/consumer object. Empty object `{}` means "use defaults."

```json
"plugins": {
  "jwt-auth": {},             // enable with all defaults
  "limit-count": {            // enable with custom config
    "count": 100,
    "time_window": 60
  }
}
```

Plugins execute in **phase order** with each plugin having a fixed **priority number** within its phase. Lower priority number = runs last within the phase.

---

## Plugin Execution Phases

```
Phase 1: rewrite        → Modify request before any auth check
Phase 2: access         → Auth, rate limit, IP check (can abort with 4xx)
Phase 3: before_proxy   → Final request modifications before forwarding
         ── UPSTREAM CALLED ──
Phase 4: header_filter  → Modify response headers
Phase 5: body_filter    → Modify response body
Phase 6: log            → Async after response sent (don't abort)
```

**`_meta.disable: true`** — disable any plugin without removing it from config:
```json
"limit-count": {
  "count": 100,
  "time_window": 60,
  "_meta": { "disable": true }
}
```

---

## Authentication Plugins

### jwt-auth

Full config reference (from APISIX docs):

**On Consumer Credential:**
```json
{
  "plugins": {
    "jwt-auth": {
      "key": "my-consumer-key",          // unique identifier, matches 'iss' in JWT payload
      "secret": "my-hmac-secret",        // for HS256/HS512
      "public_key": "-----BEGIN...",     // for RS256/ES256
      "algorithm": "HS256",              // HS256 | HS512 | RS256 | ES256
      "exp": 86400,                      // default token lifetime (seconds)
      "base64_secret": false,
      "lifetime_grace_period": 0         // clock skew tolerance (seconds)
    }
  }
}
```

**On Route:**
```json
{
  "plugins": {
    "jwt-auth": {
      "header": "authorization",          // where to look for token
      "query": "jwt",                     // or query param: ?jwt=<token>
      "cookie": "jwt",                    // or cookie
      "hide_credentials": true,           // strip token before forwarding to upstream
      "key_claim_name": "key",            // which JWT claim contains the consumer key
      "store_in_ctx": false,              // store decoded payload in APISIX context
      "anonymous_consumer": "anon"        // fallback consumer if no token (optional)
    }
  }
}
```

**Generate token (Python):**
```python
import jwt, time

token = jwt.encode(
    {"key": "my-consumer-key", "exp": int(time.time()) + 3600},
    "my-hmac-secret",
    algorithm="HS256"
)

# Use via APISIX's built-in token generator endpoint (if enabled):
# POST /apisix/plugin/jwt/sign?key=my-consumer-key
```

**Token can be in header, query, or cookie — checked in that order.**

---

### key-auth

Simplest auth. Client sends a static API key.

**On Consumer Credential:**
```json
{
  "plugins": {
    "key-auth": {
      "key": "my-unique-api-key-abc123"
    }
  }
}
```

**On Route:**
```json
{
  "plugins": {
    "key-auth": {
      "header": "apikey",          // look in this header
      "query": "apikey",           // or this query param
      "hide_credentials": true     // strip before forwarding
    }
  }
}
```

**Client usage:**
```bash
curl http://gateway:9080/api/orders \
  -H "apikey: my-unique-api-key-abc123"
# or
curl "http://gateway:9080/api/orders?apikey=my-unique-api-key-abc123"
```

---

### basic-auth

Username/password in `Authorization: Basic base64(user:pass)` header.

**On Consumer Credential:**
```json
{
  "plugins": {
    "basic-auth": {
      "username": "alice",
      "password": "hunter2"
    }
  }
}
```

**On Route:** `"basic-auth": {}`  — no config needed on route.

**Client:**
```bash
curl -u alice:hunter2 http://gateway:9080/api/orders
```

---

### openid-connect

Delegate auth to an external OIDC provider (Keycloak, Auth0, Google, Okta).

```json
"openid-connect": {
  "client_id": "apisix-gateway",
  "client_secret": "your-client-secret",
  "discovery": "https://auth.example.com/.well-known/openid-configuration",
  "scope": "openid profile email",
  "redirect_uri": "https://api.example.com/auth/callback",
  "bearer_only": true,              // true = only accept Bearer tokens (no redirect)
  "introspection_endpoint": "https://auth.example.com/oauth/introspect",
  "introspection_endpoint_auth_method": "client_secret_post",
  "token_signing_alg_values_expected": ["RS256"],
  "set_userinfo_header": true,      // inject userinfo as header to upstream
  "set_id_token_header": true
}
```

`bearer_only: true` = API mode. Token introspection per request. 
`bearer_only: false` = browser mode. Redirects to OIDC login if no token.

---

## Traffic Management Plugins

### limit-count (Fixed/Sliding Window)

```json
"limit-count": {
  "count": 100,
  "time_window": 60,
  "rejected_code": 429,
  "rejected_msg": "Too many requests",
  "key_type": "var",
  "key": "consumer_name",             // consumer_name | remote_addr | any NGINX var
  "policy": "local",                  // local | redis | redis-cluster
  "redis_host": "redis.internal",
  "redis_port": 6379,
  "redis_password": "secret",
  "redis_database": 0,
  "redis_timeout": 1001,
  "allow_degradation": false,         // if redis down: false = reject, true = allow all
  "show_limit_quota_header": true,    // return X-RateLimit-* headers
  "group": "shared-counter"           // multiple routes share same counter if same group
}
```

**Rate limit by different dimensions:**
```json
// By consumer (per user):
"key": "consumer_name"

// By IP:
"key": "remote_addr",
"key_type": "var"

// By custom header (e.g., X-Tenant-Id):
"key": "http_x_tenant_id",
"key_type": "var"

// By query param:
"key": "arg_api_key",
"key_type": "var"
```

**Headers returned to client:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 74
X-RateLimit-Reset: 1735690800
Retry-After: 32              (only on 429)
```

---

### limit-req (Token Bucket / Leaky Bucket)

Controls request rate (requests per second), not just count per window.

```json
"limit-req": {
  "rate": 10,              // sustained rate: 10 req/s
  "burst": 20,             // allow burst up to 20 req/s temporarily
  "rejected_code": 429,
  "key": "remote_addr",
  "key_type": "var",
  "nodelay": false         // false = delay burst requests; true = reject them
}
```

`nodelay: false` → requests above `rate` but below `rate+burst` are **delayed** (throttled), not rejected.
`nodelay: true` → requests above `rate` but below `rate+burst` are **immediately rejected**.

---

### limit-conn (Concurrent Connection Limit)

Limits concurrent connections, not rate.

```json
"limit-conn": {
  "conn": 50,              // max concurrent connections
  "burst": 10,             // allow up to 60 concurrent briefly
  "default_conn_delay": 0.1,  // delay time for burst connections (seconds)
  "rejected_code": 429,
  "key": "remote_addr",
  "key_type": "var"
}
```

Use for: WebSocket connections, long-polling, streaming endpoints.

---

### traffic-split

Route different percentages of traffic to different upstreams (canary/A-B testing).

```json
"traffic-split": {
  "rules": [
    {
      "match": [
        { "vars": [["http_x_canary", "==", "true"]] }
      ],
      "weighted_upstreams": [
        {
          "upstream": {
            "type": "roundrobin",
            "nodes": { "canary-svc:8080": 1 }
          },
          "weight": 100
        }
      ]
    }
  ],
  "weighted_upstreams": [
    {
      "upstream_id": "stable-upstream",
      "weight": 90
    },
    {
      "upstream": {
        "type": "roundrobin",
        "nodes": { "canary-svc:8080": 1 }
      },
      "weight": 10
    }
  ]
}
```

The `match` block runs first — if `X-Canary: true` header exists, 100% goes to canary. Otherwise: 90% stable, 10% canary.

---

## Transformation Plugins

### proxy-rewrite

Modify the request before it reaches upstream.

```json
"proxy-rewrite": {
  "scheme": "https",
  "host": "internal-order.svc",
  "uri": "/v2/orders",              // rewrite entire URI
  "regex_uri": ["^/api/v1/(.*)", "/internal/$1"],  // regex rewrite
  "headers": {
    "set": {
      "X-Real-IP": "$remote_addr",
      "X-Request-ID": "$request_id"
    },
    "remove": ["Authorization", "Cookie"]
  },
  "use_real_request_uri_unsafe": false
}
```

`regex_uri` format: `["pattern", "replacement"]`
```json
// /api/v1/orders/123 → /v2/orders/123
"regex_uri": ["^/api/v1/(.+)", "/v2/$1"]
```

---

### response-rewrite

Modify the response before returning to client.

```json
"response-rewrite": {
  "status_code": 200,             // override status code
  "body": "{\"ok\": true}",       // override entire body
  "body_base64": false,
  "headers": {
    "set": {
      "X-Content-Type-Options": "nosniff",
      "X-Frame-Options": "DENY",
      "Strict-Transport-Security": "max-age=31536000",
      "Cache-Control": "no-store"
    },
    "remove": ["X-Powered-By", "Server", "Via"]
  },
  "vars": [
    ["status", "==", "200"]       // only apply if response status = 200
  ]
}
```

---

### grpc-transcode

Translate HTTP/REST requests to gRPC calls upstream.

```json
"grpc-transcode": {
  "proto_id": "1",                        // references /apisix/admin/protos/1
  "service": "helloworld.Greeter",
  "method": "SayHello",
  "deadline": 60,
  "pb_option": ["int64_as_string"]
}
```

Register the `.proto` file first:
```bash
curl "$ADMIN/protos/1" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "content": "syntax = \"proto3\";\npackage helloworld;\nservice Greeter { rpc SayHello (HelloRequest) returns (HelloReply) {} }\nmessage HelloRequest { string name = 1; }\nmessage HelloReply { string message = 1; }"
  }'
```

Client sends: `POST /greet  { "name": "World" }`  
APISIX converts to: gRPC `Greeter.SayHello({ name: "World" })`

---

### fault-injection

Inject errors or delays for chaos testing. **Disable in production.**

```json
"fault-injection": {
  "abort": {
    "http_status": 500,
    "body": "Fault injected",
    "percentage": 10           // inject on 10% of requests
  },
  "delay": {
    "duration": 2000,          // add 2000ms delay
    "percentage": 50           // on 50% of requests
  }
}
```

---

## Security Plugins

### cors

```json
"cors": {
  "allow_origins": "https://app.example.com,https://staging.example.com",
  "allow_methods": "GET,POST,PUT,DELETE,PATCH,OPTIONS",
  "allow_headers": "Authorization,Content-Type,X-Request-ID",
  "expose_headers": "X-RateLimit-Limit,X-RateLimit-Remaining",
  "max_age": 3600,
  "allow_credential": true,
  "allow_origins_by_regex": ["https://.*\\.example\\.com$"]
}
```

---

### ip-restriction

```json
"ip-restriction": {
  "whitelist": [
    "10.0.0.0/8",
    "192.168.1.0/24",
    "203.0.113.5"
  ],
  "message": "Your IP is not allowed",
  "rejected_code": 403
}
```

`whitelist` OR `blacklist` — use one. Both defined = error.

---

### uri-blocker

Block requests matching specific patterns — common for blocking common attack paths.

```json
"uri-blocker": {
  "block_rules": [
    "/.git",
    "/.env",
    "/wp-admin",
    "\\.php$",
    "\\.\\./"
  ],
  "rejected_code": 403,
  "case_insensitive": true
}
```

---

## Observability Plugins

### prometheus

```json
"prometheus": {
  "prefer_name": true              // use route/service name in labels instead of ID
}
```

Metrics exposed at: `http://gateway:9091/apisix/prometheus/metrics`

**Key metrics generated:**
```
apisix_http_requests_total{route,service,consumer,node,status}
apisix_http_latency{type="request"|"upstream",route,service}
apisix_bandwidth{type="ingress"|"egress",route,service}
apisix_upstream_status{upstream,ip,port}   → 0=down, 1=up
```

---

### opentelemetry

```json
"opentelemetry": {
  "sampler": {
    "name": "always_on"            // always_on | always_off | trace_id_ratio
  },
  "additional_attributes": {
    "env": "production"
  },
  "batch_span_processor": {
    "max_queue_size": 1024,
    "batch_timeout": 5
  }
}
```

Configure the exporter in `config.yaml`:
```yaml
plugin_attr:
  opentelemetry:
    resource:
      service.name: api-gateway
    collector:
      address: otel-collector:4317
      request_timeout: 3
```

---

### http-logger

Send access logs to any HTTP endpoint.

```json
"http-logger": {
  "uri": "http://log-aggregator:8080/logs",
  "batch_max_size": 100,
  "max_retry_count": 3,
  "retry_delay": 1,
  "include_req_body": false,
  "include_resp_body": false,
  "timeout": 5,
  "concat_method": "json"
}
```

Other log plugins: `kafka-logger`, `elasticsearch-logger`, `splunk-hec-logging`, `clickhouse-logger`, `loki-logger`.

---

## Plugin Categories Summary

| Category | Key Plugins |
|---|---|
| **Auth** | jwt-auth, key-auth, basic-auth, openid-connect, ldap-auth, casbin, opa |
| **Traffic** | limit-count, limit-req, limit-conn, traffic-split, proxy-mirror |
| **Transform** | proxy-rewrite, response-rewrite, grpc-transcode, body-transformer |
| **Security** | cors, ip-restriction, uri-blocker, ua-restriction, csrf, referer-restriction |
| **Observability** | prometheus, opentelemetry, zipkin, skywalking, http-logger, kafka-logger |
| **Reliability** | api-breaker (circuit breaker), proxy-cache, request-validation |
| **Serverless** | aws-lambda, azure-functions, openfunction |
| **General** | redirect, gzip, real-ip, echo, mocking, fault-injection |

---

## api-breaker (Circuit Breaker)

```json
"api-breaker": {
  "break_response_code": 502,
  "break_response_body": "Service temporarily unavailable",
  "max_breaker_sec": 300,         // max time circuit stays open (seconds)
  "unhealthy": {
    "http_statuses": [500, 502, 503, 504],
    "failures": 3                  // 3 consecutive failures → open circuit
  },
  "healthy": {
    "http_statuses": [200, 201],
    "successes": 1                 // 1 success in half-open → close circuit
  }
}
```

**State machine:**
```
CLOSED → (3 failures) → OPEN → (max_breaker_sec expires) → HALF-OPEN
HALF-OPEN → (1 success) → CLOSED
HALF-OPEN → (failure) → OPEN (doubles break time up to max_breaker_sec)
```

---

## Check Your Understanding

1. A plugin in the `access` phase returns 401. Does the `log` phase still run? Does the upstream get called?
2. You want to rate-limit per tenant (identified by `X-Tenant-Id` header). What `key` value do you set in `limit-count`?
3. What is the difference between `limit-count` and `limit-req`?
4. You need 90% stable / 10% canary traffic split. Which plugin? What config?
5. The circuit breaker is in OPEN state. What does the client receive? Does the upstream get called?
