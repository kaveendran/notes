# Lab 10: Keycloak Production Hardening

**Series:** Keycloak Mastery — BioVault Platform  
**Prerequisite:** Labs 01–09  
**Time:** 120 minutes  
**Difficulty:** Advanced

---

## Objective

Harden a Keycloak deployment for production. Move from the `start-dev` H2 in-memory database to PostgreSQL, add HTTPS, configure a two-node active/active cluster, apply security hardening to all token and session settings, set up backup/restore automation, and add Prometheus + Grafana monitoring.

---

## Why start-dev is NOT for Production

Every lab so far has used `start-dev`. Here is what `start-dev` actually does:

| Feature               | start-dev                      | start (production)                  |
|-----------------------|-------------------------------|-------------------------------------|
| Database              | H2 in-memory (lost on restart) | PostgreSQL/MySQL/etc (required)     |
| HTTPS                 | Not required                  | Required (enforced)                 |
| Clustering            | Disabled                       | Configurable (Infinispan)           |
| Theme caching         | Disabled                       | Enabled                             |
| Admin console         | On by default                  | Explicitly configured               |
| Proxy headers         | Ignored                        | Processed (X-Forwarded-For)         |
| Configuration         | Environment variables only     | keycloak.conf + env vars            |

Running `start-dev` in production is a security and reliability incident waiting to happen.

---

## Part 1: PostgreSQL Backend

### 1.1 Database Setup

```sql
-- Run this as a PostgreSQL superuser before starting Keycloak:
CREATE USER keycloak WITH PASSWORD 'keycloak_secure_password';
CREATE DATABASE keycloak OWNER keycloak;
GRANT ALL PRIVILEGES ON DATABASE keycloak TO keycloak;

-- Keycloak creates its own schema (400+ tables) on first startup.
-- You do not need to create any tables manually.
```

### 1.2 Keycloak Configuration for PostgreSQL

Keycloak is configured via `/opt/keycloak/conf/keycloak.conf`:

```properties
# keycloak/keycloak.conf

# Database
db=postgres
db-url=jdbc:postgresql://postgres-keycloak:5432/keycloak
db-username=keycloak
db-password=${KC_DB_PASSWORD}

# Connection pool — tune based on your workload
db-pool-initial-size=5
db-pool-min-size=5
db-pool-max-size=20

# HTTP / HTTPS
http-enabled=false
https-certificate-file=/opt/keycloak/conf/tls.crt
https-certificate-key-file=/opt/keycloak/conf/tls.key
https-port=8443

# Hostname
hostname=biovault.example.com
hostname-strict=true
hostname-strict-https=true

# Proxy: if behind nginx/ALB, tell Keycloak to trust forwarded headers
proxy=edge          # edge = Keycloak behind TLS-terminating proxy
                    # passthrough = Keycloak handles TLS itself
                    # reencrypt = both sides encrypted

# Clustering
cache=ispn
cache-stack=tcp     # Use UDP in bare-metal, TCP in containerized environments

# Logging
log-level=INFO
log=console
log-format=%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n

# Metrics
metrics-enabled=true
health-enabled=true
```

### 1.3 Docker Compose with PostgreSQL

```yaml
# docker-compose.prod.yml
version: "3.9"

services:
  postgres-keycloak:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KC_DB_PASSWORD}
    volumes:
      - postgres_keycloak_data:/var/lib/postgresql/data
    networks:
      - keycloak-internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak -d keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    restart: unless-stopped
    # Security: don't expose postgres port externally
    # ports: NOT LISTED — internal network only

  keycloak-1:
    image: quay.io/keycloak/keycloak:24.0
    command: >
      start
      --import-realm
    environment:
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
      KEYCLOAK_ADMIN: ${KC_ADMIN_USER}
      KEYCLOAK_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_HOSTNAME: ${KC_HOSTNAME}
      # Clustering: each node needs a unique jgroups bind address
      JAVA_OPTS_APPEND: >-
        -Djgroups.tcp.address=keycloak-1
        -Djgroups.tcp.port=7800
    volumes:
      - ./keycloak/keycloak.conf:/opt/keycloak/conf/keycloak.conf:ro
      - ./certs/tls.crt:/opt/keycloak/conf/tls.crt:ro
      - ./certs/tls.key:/opt/keycloak/conf/tls.key:ro
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    networks:
      - keycloak-internal
      - proxy-network
    depends_on:
      postgres-keycloak:
        condition: service_healthy
    healthcheck:
      test: >
        curl -f https://localhost:8443/health/ready
        --cacert /opt/keycloak/conf/tls.crt || exit 1
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 90s
    restart: unless-stopped

  keycloak-2:
    image: quay.io/keycloak/keycloak:24.0
    command: start
    environment:
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
      KEYCLOAK_ADMIN: ${KC_ADMIN_USER}
      KEYCLOAK_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_HOSTNAME: ${KC_HOSTNAME}
      JAVA_OPTS_APPEND: >-
        -Djgroups.tcp.address=keycloak-2
        -Djgroups.tcp.port=7800
    volumes:
      - ./keycloak/keycloak.conf:/opt/keycloak/conf/keycloak.conf:ro
      - ./certs/tls.crt:/opt/keycloak/conf/tls.crt:ro
      - ./certs/tls.key:/opt/keycloak/conf/tls.key:ro
    networks:
      - keycloak-internal
      - proxy-network
    depends_on:
      postgres-keycloak:
        condition: service_healthy
      keycloak-1:
        condition: service_healthy
    healthcheck:
      test: >
        curl -f https://localhost:8443/health/ready
        --cacert /opt/keycloak/conf/tls.crt || exit 1
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 90s
    restart: unless-stopped

volumes:
  postgres_keycloak_data:
    driver: local

networks:
  keycloak-internal:
    internal: true   # No external access to postgres or keycloak directly
  proxy-network:
    external: true   # Shared with nginx
```

---

## Part 2: HTTPS with Self-Signed Certificates (Local Dev)

### 2.1 Generate Certificates

```bash
#!/bin/bash
# scripts/gen-certs.sh

DOMAIN=${1:-localhost}
CERT_DIR="./certs"
mkdir -p "$CERT_DIR"

# Generate CA key and certificate
openssl genrsa -out "$CERT_DIR/ca.key" 4096
openssl req -new -x509 -days 1825 -key "$CERT_DIR/ca.key" \
  -out "$CERT_DIR/ca.crt" \
  -subj "/C=US/ST=Dev/L=Local/O=BioVault CA/CN=BioVault Dev CA"

# Generate server key
openssl genrsa -out "$CERT_DIR/tls.key" 2048

# Generate CSR
openssl req -new -key "$CERT_DIR/tls.key" \
  -out "$CERT_DIR/tls.csr" \
  -subj "/C=US/ST=Dev/L=Local/O=BioVault/CN=$DOMAIN"

# Create SAN extension file
cat > "$CERT_DIR/san.ext" << EOF
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names
[alt_names]
DNS.1 = $DOMAIN
DNS.2 = localhost
DNS.3 = keycloak
DNS.4 = keycloak-1
DNS.5 = keycloak-2
IP.1 = 127.0.0.1
EOF

# Sign the certificate with our CA
openssl x509 -req -days 825 \
  -in "$CERT_DIR/tls.csr" \
  -CA "$CERT_DIR/ca.crt" \
  -CAkey "$CERT_DIR/ca.key" \
  -CAcreateserial \
  -out "$CERT_DIR/tls.crt" \
  -extfile "$CERT_DIR/san.ext"

echo "Certificates generated in $CERT_DIR/"
echo "TLS cert:  $CERT_DIR/tls.crt"
echo "TLS key:   $CERT_DIR/tls.key"
echo "CA cert:   $CERT_DIR/ca.crt"
echo ""
echo "To trust the CA:"
echo "  macOS:   sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain $CERT_DIR/ca.crt"
echo "  Ubuntu:  sudo cp $CERT_DIR/ca.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates"
```

### 2.2 Update All Callback URLs to HTTPS

After switching to HTTPS, update all Keycloak client redirect URIs:
- `http://localhost:3000/auth/callback` → `https://localhost:3000/auth/callback`

Via REST:
```bash
# Update biovault-frontend client redirect URIs
CLIENT_UUID=$(curl -s "http://localhost:8080/admin/realms/biovault/clients?clientId=biovault-frontend" \
  -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.[0].id')

curl -X PUT "http://localhost:8080/admin/realms/biovault/clients/$CLIENT_UUID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "redirectUris": ["https://localhost:3000/auth/callback", "https://biovault.local:3000/auth/callback"],
    "webOrigins": ["https://localhost:3000", "https://biovault.local:3000"]
  }'
```

---

## Part 3: Clustering (Active/Active with HAProxy)

### 3.1 Architecture

```
                    ┌─────────────────────┐
                    │      HAProxy        │
                    │  :443 → :8443       │
                    │  Health-based LB    │
                    └────────┬────────────┘
                    ┌────────┴────────┐
                    ▼                 ▼
           ┌──────────────┐  ┌──────────────┐
           │  Keycloak-1  │  │  Keycloak-2  │
           │  :8443       │  │  :8443       │
           │              │◄─►              │
           │  Infinispan  │  │  Infinispan  │
           │  cluster     │  │  cluster     │
           └──────┬───────┘  └──────┬───────┘
                  └────────┬─────────┘
                           ▼
                  ┌─────────────────┐
                  │   PostgreSQL    │
                  │  (shared DB)    │
                  └─────────────────┘
```

Infinispan is Keycloak's distributed cache. In a cluster:
- **Sessions** are stored in Infinispan and replicated across nodes
- **User sessions** are accessible from either node
- If Keycloak-1 goes down, users logged in there are still authenticated via Keycloak-2

### 3.2 HAProxy Configuration

```haproxy
# haproxy/haproxy.cfg

global
    maxconn 4000
    log stdout format raw local0

defaults
    log global
    mode http
    timeout connect 10s
    timeout client 30s
    timeout server 30s
    option httplog

frontend keycloak-frontend
    bind *:443 ssl crt /etc/haproxy/tls/combined.pem
    default_backend keycloak-nodes
    
    # Pass client IP to Keycloak
    option forwardfor
    http-request set-header X-Forwarded-Proto https

backend keycloak-nodes
    balance roundrobin
    option httpchk GET /health/ready
    http-check expect status 200
    
    server keycloak-1 keycloak-1:8443 check ssl verify none
    server keycloak-2 keycloak-2:8443 check ssl verify none backup

# Stats page (internal only)
frontend stats
    bind *:9000
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:${HAPROXY_STATS_PASSWORD}
```

> Note on sticky sessions vs replication: With Infinispan replication enabled, you do NOT need sticky sessions. Any node can serve any request. If you must use sticky sessions (e.g., due to a proxy limitation), use `balance source` and `cookie SERVERID insert indirect nocache`.

### 3.3 Health Endpoints

Keycloak exposes health endpoints when `health-enabled=true` in keycloak.conf:

```bash
# Check if node is ready to serve requests
curl https://keycloak-1:8443/health/ready

# Check if node is live (started but may not be ready)
curl https://keycloak-1:8443/health/live

# Full health check (includes DB connectivity)
curl https://keycloak-1:8443/health
```

Response when healthy:
```json
{
  "status": "UP",
  "checks": [
    {"name": "Keycloak database connections health check", "status": "UP"},
    {"name": "Keycloak cluster health check", "status": "UP"}
  ]
}
```

---

## Part 4: Token Settings Hardening

These settings are configured per-realm in **Realm Settings** → **Tokens** tab.

### 4.1 Access Token Settings

| Setting                      | Lab Default | Production Value | Reason                                          |
|------------------------------|-------------|------------------|-------------------------------------------------|
| Access Token Lifespan        | 5 min       | **2 min**        | Short-lived = smaller blast radius if stolen    |
| Access Token Lifespan (implicit) | 15 min | **5 min**        | Implicit flow deprecated, but limit if used     |
| Client Session Idle          | 30 min      | **15 min**       | Idle client sessions expire sooner              |
| Client Session Max           | 10 hours    | **8 hours**      | Hard cap on client session length               |

### 4.2 Refresh Token Settings

| Setting                      | Lab Default | Production Value | Reason                                          |
|------------------------------|-------------|------------------|-------------------------------------------------|
| SSO Session Idle             | 30 min      | **30 min**       | Session expires after 30 min of inactivity      |
| SSO Session Max              | 10 hours    | **8 hours**      | Maximum session regardless of activity          |
| Refresh Token Max Reuse      | 0           | **0**            | Each refresh token is single-use (rotation)     |
| Revoke Refresh Token         | OFF         | **ON**           | Required for refresh token rotation             |
| Offline Session Idle         | 30 days     | **7 days**       | Reduce window for offline token abuse           |

Via REST:
```bash
curl -X PUT \
  "http://localhost:8080/admin/realms/biovault" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "accessTokenLifespan": 120,
    "ssoSessionIdleTimeout": 1800,
    "ssoSessionMaxLifespan": 28800,
    "refreshTokenMaxReuse": 0,
    "revokeRefreshToken": true,
    "offlineSessionIdleTimeout": 604800
  }'
```

---

## Part 5: Security Hardening Checklist

### 5.1 Disable Master Realm Admin Login

The master realm is the superuser realm. Its `admin` user can manage ALL realms. Never use it in production.

**Instead:**
1. Create a dedicated realm: `biovault-ops`
2. Create admin user: `biovault-admin` in that realm
3. Assign realm admin roles explicitly
4. Disable password login for the master realm admin or remove that user entirely

```bash
# Disable master realm's admin user password-based login:
# Set admin user's required action to update password → then lock it
# Or simply: change the admin password to a 256-character random string and store in vault only
openssl rand -base64 192
```

### 5.2 Brute Force Protection

**Realm Settings** → **Security Defenses** → **Brute Force Detection**:

| Setting                     | Recommended Value |
|-----------------------------|-------------------|
| Enabled                     | ON                |
| Permanent Lockout           | OFF (avoid DoS against your own users) |
| Max Login Failures          | 5                 |
| Wait Increment              | 10 seconds        |
| Max Wait                    | 600 seconds (10 min) |
| Failure Reset Time          | 12 hours          |
| Quick Login Check Millis    | 1000 (rate-limit rapid attempts) |

Via REST:
```bash
curl -X PUT \
  "http://localhost:8080/admin/realms/biovault" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "bruteForceProtected": true,
    "permanentLockout": false,
    "maxFailureWaitSeconds": 600,
    "minimumQuickLoginWaitSeconds": 60,
    "waitIncrementSeconds": 10,
    "quickLoginCheckMilliSeconds": 1000,
    "maxDeltaTimeSeconds": 43200,
    "failureFactor": 5
  }'
```

### 5.3 Password Policy

**Realm Settings** → **Authentication** → **Password Policy**:

Add these policies (in order):

1. **Minimum Length** → 12
2. **Uppercase Characters** → 1
3. **Lowercase Characters** → 1
4. **Digits** → 1
5. **Special Characters** → 1
6. **Not Username** → ON
7. **Not Email** → ON
8. **Password History** → 5 (can't reuse last 5 passwords)
9. **Regex Pattern** → `^(?!.*(.)\1{2}).*$` (no character repeated 3+ times in a row)

Via REST:
```bash
curl -X PUT \
  "http://localhost:8080/admin/realms/biovault" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "passwordPolicy": "length(12) and upperCase(1) and lowerCase(1) and digits(1) and specialChars(1) and notUsername and notEmail and passwordHistory(5)"
  }'
```

### 5.4 Disable Insecure Flows

For every client, disable all flows you don't use:

```bash
# For biovault-frontend: only PKCE auth code flow
CLIENT_UUID=<your-client-uuid>

curl -X PUT "http://localhost:8080/admin/realms/biovault/clients/$CLIENT_UUID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "standardFlowEnabled": true,
    "implicitFlowEnabled": false,
    "directAccessGrantsEnabled": false,
    "serviceAccountsEnabled": false,
    "publicClient": true,
    "attributes": {
      "pkce.code.challenge.method": "S256",
      "use.refresh.tokens": "true",
      "token.response.type.bearer.lower-case": "true"
    }
  }'
```

Checklist per client type:

| Client            | Standard Flow | Implicit | Direct Grant | Service Account |
|-------------------|:-------------:|:--------:|:------------:|:---------------:|
| biovault-frontend | YES (PKCE)    | NO       | NO           | NO              |
| biovault-api      | NO            | NO       | NO           | NO              |
| pipeline-service  | NO            | NO       | NO           | YES             |

### 5.5 Content Security Policy

**Realm Settings** → **Security Defenses** → **Headers** tab:

```
Content-Security-Policy:
  frame-src 'self';
  frame-ancestors 'self';
  object-src 'none';
  default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data:;
  font-src 'self';
  connect-src 'self' https://biovault.example.com;
```

Also set:
- **X-Frame-Options:** SAMEORIGIN
- **X-Content-Type-Options:** nosniff
- **X-XSS-Protection:** 1; mode=block
- **Strict-Transport-Security:** max-age=31536000; includeSubDomains

### 5.6 SMTP Configuration

**Realm Settings** → **Email** tab:

Required for: email verification, password reset, admin alerts.

```
Host: smtp.mailgun.org
Port: 587
Encryption: STARTTLS
From: noreply@biovault.example.com
Auth: Yes
Username: postmaster@mg.biovault.example.com
Password: <mailgun-api-key>
```

Test it: Realm Settings → Email → **Test connection** button.

### 5.7 Admin Console Access Restriction

In the `master` realm, restrict admin console access via Keycloak's IP restriction:

In `keycloak.conf`:
```properties
# Only allow admin console from specific IPs
# (This requires a custom Keycloak extension or proxy-level restriction)

# Proxy-level: in nginx, restrict /admin/* to internal IPs:
# location /admin/ {
#   allow 10.0.0.0/8;
#   allow 192.168.0.0/16;
#   deny all;
#   proxy_pass https://keycloak-backend;
# }
```

---

## Part 6: Backup and Restore

### 6.1 Export Realm Configuration

Keycloak can export realm configuration to JSON. This captures:
- Clients, their settings, and mappers
- Realm roles and client roles
- Authentication flows
- Identity providers
- User federation config

**Does NOT export:** Passwords (hashed), client secrets, existing tokens, session state.

```bash
# Export a single realm (run inside the Keycloak container):
docker exec -it biovault-keycloak-1 \
  /opt/keycloak/bin/kc.sh export \
  --realm biovault \
  --dir /tmp/exports \
  --users realm_file

# Copy the export out:
docker cp biovault-keycloak-1:/tmp/exports/biovault-realm.json ./backups/

# Export all realms:
docker exec -it biovault-keycloak-1 \
  /opt/keycloak/bin/kc.sh export \
  --dir /tmp/exports \
  --users realm_file
```

The `--users realm_file` option exports users into the realm JSON. Without it, users are not exported. For large user directories (thousands), use `--users different_files` to create separate user files.

### 6.2 Import Realm Configuration

```bash
# Import on startup (preferred — safer than runtime import):
# Mount the realm JSON and use --import-realm in the start command
# (This is what we already do in docker-compose)

# Import at runtime (when Keycloak is running):
docker exec -it biovault-keycloak-1 \
  /opt/keycloak/bin/kc.sh import \
  --file /opt/keycloak/data/import/biovault-realm.json \
  --override false    # false = don't overwrite existing realm
```

### 6.3 Automated Backup Script

```bash
#!/bin/bash
# scripts/backup-realm.sh

set -euo pipefail

BACKUP_DIR="./backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
CONTAINER="biovault-keycloak-1"
REALMS=("biovault" "mayo-clinic" "mit-genomics" "who-research")

mkdir -p "$BACKUP_DIR/$TIMESTAMP"

for REALM in "${REALMS[@]}"; do
  echo "Exporting realm: $REALM"
  
  docker exec "$CONTAINER" \
    /opt/keycloak/bin/kc.sh export \
    --realm "$REALM" \
    --file "/tmp/${REALM}-export.json" \
    --users realm_file
  
  docker cp "$CONTAINER:/tmp/${REALM}-export.json" \
    "$BACKUP_DIR/$TIMESTAMP/${REALM}-realm.json"
  
  echo "Exported: $BACKUP_DIR/$TIMESTAMP/${REALM}-realm.json"
done

# Commit to git (realm config as code)
cd "$BACKUP_DIR"
git add "$TIMESTAMP/"
git commit -m "chore: automated realm backup $TIMESTAMP"

echo "Backup complete: $BACKUP_DIR/$TIMESTAMP/"
```

### 6.4 PostgreSQL Backup

The database contains sessions, user data, and realm state that the realm export doesn't capture:

```bash
#!/bin/bash
# scripts/backup-postgres.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="./backups/postgres/keycloak_db_$TIMESTAMP.sql.gz"
mkdir -p ./backups/postgres

docker exec postgres-keycloak \
  pg_dump -U keycloak keycloak \
  | gzip > "$BACKUP_FILE"

echo "Database backup: $BACKUP_FILE"
echo "Size: $(du -sh $BACKUP_FILE | cut -f1)"
```

---

## Part 7: Monitoring

### 7.1 Enable Keycloak Metrics

In `keycloak.conf`:
```properties
metrics-enabled=true
```

Keycloak exposes Prometheus metrics at `/metrics`:

```bash
curl http://localhost:8080/metrics | head -50
```

Key metrics to monitor:

| Metric                                           | Alert Threshold              |
|--------------------------------------------------|------------------------------|
| `keycloak_logins_total`                          | Baseline + 3σ spike          |
| `keycloak_failed_login_attempts_total`           | > 10/min sustained           |
| `keycloak_registrations_total`                   | Unexpected spike             |
| `keycloak_client_login_total`                    | Baseline + 3σ                |
| `jvm_memory_used_bytes`                          | > 85% of JVM heap            |
| `http_server_requests_seconds_p99`               | > 2 seconds                  |
| `keycloak_sessions`                              | Abnormal growth              |

### 7.2 Docker Compose: Prometheus + Grafana

Add to `docker-compose.prod.yml`:

```yaml
  prometheus:
    image: prom/prometheus:v2.52.0
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - keycloak-internal
      - proxy-network
    restart: unless-stopped

  grafana:
    image: grafana/grafana:10.4.2
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - ./monitoring/grafana/dashboards:/var/lib/grafana/dashboards:ro
    ports:
      - "3001:3000"
    networks:
      - proxy-network
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

### 7.3 Prometheus Configuration

```yaml
# monitoring/prometheus.yml

global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: []  # add alertmanager here in production

rule_files:
  - "alerts/*.yml"

scrape_configs:
  - job_name: "keycloak"
    static_configs:
      - targets: ["keycloak-1:9000", "keycloak-2:9000"]
    metrics_path: "/metrics"
    scheme: https
    tls_config:
      insecure_skip_verify: true  # for self-signed certs in dev
    basic_auth:
      username: "admin"
      password: "${KC_ADMIN_PASSWORD}"
```

### 7.4 Alert Rules

```yaml
# monitoring/alerts/keycloak.yml

groups:
  - name: keycloak_security
    rules:
    
    - alert: HighLoginFailureRate
      expr: |
        rate(keycloak_failed_login_attempts_total[5m]) > 0.5
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: "High login failure rate in realm {{ $labels.realm }}"
        description: >
          {{ $value }} failed logins/second in realm {{ $labels.realm }}.
          This may indicate a brute force attack.
    
    - alert: KeycloakNodeDown
      expr: up{job="keycloak"} == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "Keycloak node {{ $labels.instance }} is down"
    
    - alert: KeycloakHighMemory
      expr: |
        jvm_memory_used_bytes{area="heap", job="keycloak"} /
        jvm_memory_max_bytes{area="heap", job="keycloak"} > 0.85
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Keycloak heap usage above 85%"
    
    - alert: KeycloakSlowResponses
      expr: |
        histogram_quantile(0.99, 
          rate(http_server_requests_seconds_bucket{job="keycloak"}[5m])
        ) > 2
      for: 3m
      labels:
        severity: warning
      annotations:
        summary: "Keycloak p99 latency above 2 seconds"
```

---

## Part 8: Complete Production Docker Compose

This is the unified production-like setup with all components.

```yaml
# docker-compose.full.yml
# Start with: docker compose -f docker-compose.full.yml up -d

version: "3.9"

services:
  # ─── Databases ────────────────────────────────────────────────────────────
  
  postgres-keycloak:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KC_DB_PASSWORD}
    volumes:
      - postgres_keycloak_data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  postgres-biovault:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: biovault
      POSTGRES_USER: biovault
      POSTGRES_PASSWORD: ${BIOVAULT_DB_PASSWORD}
    volumes:
      - postgres_biovault_data:/var/lib/postgresql/data
      - ./biovault-api/migrations/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U biovault"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─── Keycloak Cluster ─────────────────────────────────────────────────────

  keycloak-1:
    image: quay.io/keycloak/keycloak:24.0
    command: start --import-realm
    environment:
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
      KC_DB_URL: jdbc:postgresql://postgres-keycloak:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_POOL_MIN_SIZE: 5
      KC_DB_POOL_MAX_SIZE: 20
      KEYCLOAK_ADMIN: ${KC_ADMIN_USER}
      KEYCLOAK_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_HOSTNAME: ${KC_HOSTNAME:-localhost}
      KC_HTTPS_CERTIFICATE_FILE: /opt/keycloak/conf/tls.crt
      KC_HTTPS_CERTIFICATE_KEY_FILE: /opt/keycloak/conf/tls.key
      KC_HTTP_ENABLED: "false"
      KC_PROXY: edge
      KC_CACHE: ispn
      KC_CACHE_STACK: tcp
      KC_METRICS_ENABLED: "true"
      KC_HEALTH_ENABLED: "true"
      KC_LOG_LEVEL: INFO
      JAVA_OPTS_APPEND: -Djgroups.tcp.address=keycloak-1
    volumes:
      - ./certs/tls.crt:/opt/keycloak/conf/tls.crt:ro
      - ./certs/tls.key:/opt/keycloak/conf/tls.key:ro
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    networks:
      - backend
      - frontend
    depends_on:
      postgres-keycloak:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -sf https://localhost:8443/health/ready --cacert /opt/keycloak/conf/tls.crt || exit 1"]
      interval: 20s
      timeout: 10s
      retries: 10
      start_period: 120s
    restart: unless-stopped

  keycloak-2:
    image: quay.io/keycloak/keycloak:24.0
    command: start
    environment:
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
      KC_DB_URL: jdbc:postgresql://postgres-keycloak:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_POOL_MIN_SIZE: 5
      KC_DB_POOL_MAX_SIZE: 20
      KEYCLOAK_ADMIN: ${KC_ADMIN_USER}
      KEYCLOAK_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_HOSTNAME: ${KC_HOSTNAME:-localhost}
      KC_HTTPS_CERTIFICATE_FILE: /opt/keycloak/conf/tls.crt
      KC_HTTPS_CERTIFICATE_KEY_FILE: /opt/keycloak/conf/tls.key
      KC_HTTP_ENABLED: "false"
      KC_PROXY: edge
      KC_CACHE: ispn
      KC_CACHE_STACK: tcp
      KC_METRICS_ENABLED: "true"
      KC_HEALTH_ENABLED: "true"
      JAVA_OPTS_APPEND: -Djgroups.tcp.address=keycloak-2
    volumes:
      - ./certs/tls.crt:/opt/keycloak/conf/tls.crt:ro
      - ./certs/tls.key:/opt/keycloak/conf/tls.key:ro
    networks:
      - backend
      - frontend
    depends_on:
      postgres-keycloak:
        condition: service_healthy
      keycloak-1:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -sf https://localhost:8443/health/ready --cacert /opt/keycloak/conf/tls.crt || exit 1"]
      interval: 20s
      timeout: 10s
      retries: 10
      start_period: 120s
    restart: unless-stopped

  # ─── HAProxy Load Balancer ────────────────────────────────────────────────

  haproxy:
    image: haproxy:2.9-alpine
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./certs:/etc/haproxy/tls:ro
    ports:
      - "443:443"
      - "9000:9000"    # stats
    networks:
      - backend
      - frontend
    depends_on:
      keycloak-1:
        condition: service_healthy
    restart: unless-stopped

  # ─── BioVault API ─────────────────────────────────────────────────────────

  biovault-api:
    build:
      context: ./biovault-api
      target: production
    environment:
      KEYCLOAK_URL: https://haproxy:443
      KEYCLOAK_REALM: biovault
      KEYCLOAK_CLIENT_ID: biovault-api
      DATABASE_URL: postgresql://biovault:${BIOVAULT_DB_PASSWORD}@postgres-biovault:5432/biovault
      ALLOWED_REALMS: biovault,mayo-clinic,mit-genomics,who-research
      ENVIRONMENT: production
    networks:
      - backend
      - frontend
    depends_on:
      postgres-biovault:
        condition: service_healthy
      keycloak-1:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─── Pipeline Services ────────────────────────────────────────────────────

  genomics-analysis-service:
    build: ./pipeline-client
    environment:
      KEYCLOAK_URL: https://haproxy:443
      KEYCLOAK_REALM: biovault
      PIPELINE_CLIENT_ID: genomics-analysis-service
      PIPELINE_CLIENT_SECRET: ${ANALYSIS_CLIENT_SECRET}
      BIOVAULT_API_URL: http://biovault-api:8000
    networks:
      - backend
    depends_on:
      biovault-api:
        condition: service_healthy
    restart: unless-stopped

  # ─── Nginx Reverse Proxy ─────────────────────────────────────────────────

  nginx:
    image: nginx:1.26-alpine
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    ports:
      - "80:80"
      - "8443:8443"    # Expose to frontend clients
    networks:
      - frontend
    restart: unless-stopped

  # ─── Monitoring ──────────────────────────────────────────────────────────

  prometheus:
    image: prom/prometheus:v2.52.0
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./monitoring/alerts:/etc/prometheus/alerts:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'
    networks:
      - backend
    restart: unless-stopped

  grafana:
    image: grafana/grafana:10.4.2
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_SERVER_DOMAIN: ${KC_HOSTNAME:-localhost}
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
    ports:
      - "3001:3000"
    networks:
      - backend
      - frontend
    restart: unless-stopped

volumes:
  postgres_keycloak_data:
  postgres_biovault_data:
  prometheus_data:
  grafana_data:

networks:
  backend:
    internal: true     # No direct external access
  frontend:
    driver: bridge     # nginx, haproxy, grafana accessible externally
```

### .env.example for Production

```bash
# .env.example — copy to .env and fill in real values

# Keycloak admin
KC_ADMIN_USER=biovault-admin
KC_ADMIN_PASSWORD=change-me-strong-password

# Database passwords
KC_DB_PASSWORD=change-me-keycloak-db-password
BIOVAULT_DB_PASSWORD=change-me-biovault-db-password

# Hostname (must match TLS cert SAN)
KC_HOSTNAME=biovault.example.com

# Pipeline service secrets (rotate regularly)
ANALYSIS_CLIENT_SECRET=change-me-analysis-secret
REPORT_CLIENT_SECRET=change-me-report-secret
INGESTION_CLIENT_SECRET=change-me-ingestion-secret

# Monitoring
GRAFANA_ADMIN_PASSWORD=change-me-grafana-password
HAPROXY_STATS_PASSWORD=change-me-haproxy-stats-password
```

---

## Exercises

1. **PostgreSQL migration:** Stop the lab Keycloak (H2). Start the production compose with PostgreSQL. Export your realm from H2 first (`kc.sh export`), then import into the new PostgreSQL-backed Keycloak. Verify all clients and users are intact.

2. **Two-node cluster verification:** Start both keycloak-1 and keycloak-2. Log in through HAProxy (port 443). Kill keycloak-1 container. Verify your session is still valid via keycloak-2 (Infinispan session replication worked).

3. **Token lifespan test:** Set access token lifespan to 30 seconds. Fetch a token. Wait 35 seconds. Try to call the API. Confirm you get 401. Refresh the token (still valid). Get a new access token. Confirm the API call succeeds.

4. **Brute force protection:** Enable brute force protection. Try to log in with wrong password 6 times. Confirm your account is temporarily locked. Check the admin console — the user should be locked.

5. **Backup and restore:** Export all realm configs to JSON. Drop and recreate the Keycloak database. Import the realm configs from JSON. Verify everything is restored (clients, roles, flows).

6. **Metrics inspection:** Navigate to `http://localhost:9090` (Prometheus). Query: `keycloak_logins_total`. Log in 5 times. Refresh the query. Confirm the counter increments.

---

## Key Takeaways

- `start-dev` is for labs only — it uses in-memory H2 and disables critical production features
- PostgreSQL backend + Infinispan clustering = high availability
- Short token lifespans (2 min access token) minimize the damage from token theft
- Refresh token rotation (max reuse = 0) detects token theft via the rotation mechanism
- Brute force protection + password policy are baseline requirements, not nice-to-haves
- Realm export/import is your disaster recovery mechanism — automate it
- Metrics tell you about brute force attacks before users notice — set alerts on `keycloak_failed_login_attempts_total`
- Master realm admin should be locked down; use a dedicated admin realm with least-privilege roles

---

## References

- Keycloak Production Config Guide: https://www.keycloak.org/server/configuration-production
- Keycloak Clustering: https://www.keycloak.org/server/caching
- Infinispan Keycloak Integration: https://infinispan.org/docs/stable/titles/integrations/integrations.html
- NIST SP 800-63B: Authentication and Lifecycle Management
- CIS Benchmarks for PostgreSQL: https://www.cisecurity.org/benchmark/postgresql
