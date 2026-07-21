# Apache APISIX — Core Objects: Routes, Services, Upstreams, Consumers

> **Goal:** Know every field of every core object. This is your reference when configuring APISIX.

---

## Admin API Basics

All config goes through the Admin API at port `9180`.

```bash
# Set your admin key once
export ADMIN_KEY="edd1c9f034335f136f87ad84b625c8f1"   # change in production

# Base URL
ADMIN="http://127.0.0.1:9180/apisix/admin"

# All requests need:
-H "X-API-KEY: $ADMIN_KEY"
```

**HTTP methods per operation:**
- `PUT /{resource}/{id}` — create or replace with known ID
- `POST /{resource}` — create with auto-generated ID
- `GET /{resource}` — list all
- `GET /{resource}/{id}` — get one
- `PATCH /{resource}/{id}` — partial update (only fields you send are changed)
- `DELETE /{resource}/{id}` — delete

---

## Object 1: Upstream

Define this first — routes and services reference it.

**Full upstream object:**
```bash
curl "$ADMIN/upstreams/1" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "name": "order-service-upstream",
    "desc": "Order microservice backends",

    "type": "roundrobin",
    "nodes": {
      "order-svc-1:8080": 1,
      "order-svc-2:8080": 1,
      "order-svc-3:8080": 2
    },

    "scheme": "http",
    "timeout": {
      "connect": 3,
      "send": 10,
      "read": 30
    },
    "retries": 3,
    "retry_timeout": 10,
    "keepalive_pool": {
      "size": 320,
      "idle_timeout": 60,
      "requests": 1000
    },
    "pass_host": "rewrite",
    "upstream_host": "order-internal.svc",

    "checks": {
      "active": {
        "type": "http",
        "http_path": "/health",
        "timeout": 1,
        "http_request_headers": ["User-Agent: APISIX-HealthCheck"],
        "healthy": {
          "interval": 10,
          "successes": 2,
          "http_statuses": [200, 204]
        },
        "unhealthy": {
          "interval": 5,
          "http_failures": 3,
          "tcp_failures": 3,
          "timeouts": 3,
          "http_statuses": [429, 500, 503]
        }
      },
      "passive": {
        "healthy": {
          "successes": 5,
          "http_statuses": [200, 201, 202]
        },
        "unhealthy": {
          "http_failures": 5,
          "tcp_failures": 2,
          "timeouts": 7,
          "http_statuses": [429, 500, 503, 504]
        }
      }
    }
  }'
```

**Load balancing types (`type` field):**
| Value | Algorithm |
|---|---|
| `roundrobin` | Weighted round-robin (default) |
| `chash` | Consistent hash — same key always hits same node |
| `ewma` | Exponentially Weighted Moving Average — routes to fastest node |
| `least_conn` | Fewest active connections |

**`chash` requires a `key` field:**
```json
"type": "chash",
"key": "remote_addr",        // hash on client IP → sticky sessions
// or: "uri", "consumer_name", any NGINX variable
"hash_on": "vars"            // vars | header | cookie | consumer | vars_combinations
```

**`pass_host` options:**
| Value | Behavior |
|---|---|
| `pass` | Forward original `Host` header from client |
| `node` | Set `Host` to the upstream node's host:port |
| `rewrite` | Set `Host` to `upstream_host` value |

---

## Object 2: Service

A reusable bundle of upstream + plugins. Multiple routes share one service.

```bash
curl "$ADMIN/services/1" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "name": "order-service",
    "desc": "All order-related routes share this service",
    "upstream_id": "1",
    "plugins": {
      "limit-count": {
        "count": 1000,
        "time_window": 60,
        "rejected_code": 429
      },
      "prometheus": {}
    },
    "enable_websocket": false,
    "labels": {
      "team": "commerce",
      "env": "production"
    }
  }'
```

**When to use Service vs inline Upstream on Route:**
- 5+ routes all go to the same backend → create a Service + Upstream, reference both
- 1-2 routes → inline the upstream on the route to keep config simple
- Routes that share plugins (rate limits, auth) → put plugins on the Service

---

## Object 3: Route

The core matching rule. A route can reference a Service, an Upstream, or define the upstream inline.

```bash
curl "$ADMIN/routes/orders-get" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "name": "orders-get-route",
    "desc": "GET requests to orders API",
    "status": 1,
    "priority": 0,

    "uri": "/api/orders/*",
    "methods": ["GET"],
    "host": "api.example.com",
    "hosts": ["api.example.com", "api-v2.example.com"],

    "vars": [
      ["http_x_version", "==", "v2"],
      ["arg_debug", "==", "true"]
    ],

    "service_id": "1",

    "plugins": {
      "jwt-auth": {},
      "response-rewrite": {
        "headers": {
          "set": {
            "X-Powered-By": ""
          }
        }
      }
    },

    "timeout": {
      "connect": 3,
      "send": 10,
      "read": 30
    },

    "enable_websocket": false,
    "labels": {
      "version": "v1"
    }
  }'
```

**Route matching fields:**

| Field | Type | What It Matches |
|---|---|---|
| `uri` | string | Single path with wildcards (`*`, `?`) |
| `uris` | array | Multiple paths (any of them) |
| `host` | string | Single Host header |
| `hosts` | array | Multiple Host headers |
| `methods` | array | HTTP methods: GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS, CONNECT, TRACE, PURGE |
| `remote_addr` | string | Client IP or CIDR: `192.168.0.0/16` |
| `remote_addrs` | array | Multiple CIDRs |
| `vars` | array | Match on any NGINX variable |

**`vars` matching — powerful:**
```json
"vars": [
  ["http_x_api_version", "==", "v2"],        // header X-Api-Version = v2
  ["arg_format", "==", "json"],              // query ?format=json
  ["uri", "~*", "^/api/orders/[0-9]+$"],    // regex match on path
  ["request_method", "==", "GET"]
]
```

Operators: `==`, `~=` (not equal), `>`, `<`, `>=`, `<=`, `~~` (regex match), `~*` (case-insensitive regex), `in`, `has`, `!in`, `!has`

**`priority` field:**
- Higher number = evaluated first
- Default is `0`
- When two routes match the same request, higher priority wins
- Negative values are valid

**Route with inline upstream (no service):**
```json
{
  "uri": "/api/users/*",
  "upstream": {
    "type": "roundrobin",
    "nodes": { "user-svc:8080": 1 },
    "scheme": "http"
  },
  "plugins": { "key-auth": {} }
}
```

---

## Object 4: Consumer

Represents an identity — a user, an application, an external system.

```bash
# Create consumer
curl "$ADMIN/consumers" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "username": "alice",
    "desc": "Mobile app user",
    "group_id": "free-tier",
    "labels": {
      "plan": "free",
      "region": "us-east"
    }
  }'
```

A consumer alone does nothing. You attach credentials and plugins to it.

---

## Object 5: Credentials (Auth attached to Consumer)

Credentials are separate from the consumer object. One consumer can have multiple credential types.

```bash
# Attach JWT credential
curl "$ADMIN/consumers/alice/credentials/cred-alice-jwt" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "jwt-auth": {
        "key": "alice-key",
        "secret": "alice-jwt-secret-must-be-long-enough",
        "algorithm": "HS256"
      }
    }
  }'

# Attach API key credential (same consumer, different auth method)
curl "$ADMIN/consumers/alice/credentials/cred-alice-apikey" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "key-auth": {
        "key": "alice-api-key-abc123"
      }
    }
  }'
```

Alice can now authenticate with either JWT or an API key. One consumer, two credentials.

---

## Object 6: Consumer Group

Shared plugin config for a group of consumers. Assign consumers to a group — they inherit the group's plugins.

```bash
# Create free-tier group with rate limit
curl "$ADMIN/consumer_groups/free-tier" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "limit-count": {
        "count": 100,
        "time_window": 60,
        "rejected_code": 429
      }
    }
  }'

# Create paid-tier group
curl "$ADMIN/consumer_groups/paid-tier" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "limit-count": {
        "count": 10000,
        "time_window": 60,
        "rejected_code": 429
      }
    }
  }'

# Assign consumer to group (via consumer creation)
curl "$ADMIN/consumers" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "username": "bob",
    "group_id": "paid-tier"
  }'
```

When Bob is upgraded to paid, change `group_id`. No route or plugin changes needed.

---

## Object 7: Plugin Config

Reusable plugin bundle you can attach to multiple routes. Avoids duplicating plugin config.

```bash
# Create a reusable plugin config
curl "$ADMIN/plugin_configs/standard-api-plugins" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "cors": {
        "allow_origins": "https://app.example.com",
        "allow_methods": "GET,POST,PUT,DELETE",
        "allow_headers": "Authorization,Content-Type",
        "max_age": 3600
      },
      "response-rewrite": {
        "headers": {
          "set": {
            "X-Content-Type-Options": "nosniff",
            "X-Frame-Options": "DENY"
          },
          "remove": ["X-Powered-By", "Server"]
        }
      }
    }
  }'

# Attach to a route
curl "$ADMIN/routes/orders-route" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{ "plugin_config_id": "standard-api-plugins" }'
```

Change the plugin_config once → affects every route referencing it instantly.

---

## Object 8: Global Rule

Plugins that execute on **every request** through the gateway, regardless of which route matches.

```bash
curl "$ADMIN/global_rules/1" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "prometheus": {},
      "real-ip": {
        "source": "http_x_forwarded_for",
        "trusted_addresses": ["10.0.0.0/8"]
      }
    }
  }'
```

Use global rules for:
- Metrics collection (every request should be measured)
- Real IP extraction (needed before any per-IP rate limiting)
- Global request logging

---

## Object 9: SSL Certificate

```bash
curl "$ADMIN/ssls/1" -X PUT \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "snis": ["api.example.com", "*.api.example.com"],
    "cert": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----",
    "key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----",
    "ssl_protocols": ["TLSv1.2", "TLSv1.3"],
    "status": 1
  }'
```

APISIX uses SNI to select the correct cert when multiple domains share the same gateway.

---

## Plugin Priority Execution Order

When multiple objects (global rule, route, service, consumer group, consumer) all define the same plugin, APISIX merges them with this priority:

```
Consumer plugins     (highest)
Consumer Group plugins
Route plugins
Plugin Config plugins
Service plugins
Global Rule plugins  (lowest — always runs, but overridable)
```

If a plugin appears at multiple levels, the **highest-priority level wins** for that plugin's config.

---

## PATCH vs PUT

**PUT** = full replacement. Missing fields are deleted.
**PATCH** = partial update. Only sent fields are changed.

```bash
# Add a plugin to existing route WITHOUT replacing other plugins:
curl "$ADMIN/routes/orders-route" -X PATCH \
  -H "X-API-KEY: $ADMIN_KEY" \
  -d '{
    "plugins": {
      "limit-count": {
        "count": 100,
        "time_window": 60
      }
    }
  }'
# Merges with existing plugins on the route
```

---

## Check Your Understanding

1. A route has `"priority": 10` and another has `"priority": 0`. Both match `/api/orders`. Which wins?
2. What is the difference between putting a plugin on a Route vs a Service? When do plugins on both apply?
3. Why are Credentials a separate resource from Consumers?
4. You want to add rate limiting to 50 routes with the same config. What APISIX object avoids repeating the config 50 times?
5. What does `pass_host: "rewrite"` do to the Host header?
