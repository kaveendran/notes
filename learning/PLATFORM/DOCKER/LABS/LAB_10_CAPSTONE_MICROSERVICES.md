# Lab 10 — Capstone: Production Microservices Stack

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_09_DEBUGGING_CONTAINERS]]

---

## What You'll Build

A production-grade microservices stack applying EVERY concept from the curriculum:

- **4 services**: API gateway (nginx), Auth service (Go), Product service (Python), Database (Postgres)
- **Network isolation**: 3 segregated networks (public, internal-api, internal-db)
- **Secrets**: file-based secrets for DB creds and JWT key
- **Health checks**: all services with proper startup ordering
- **Security**: non-root, read-only rootfs, dropped capabilities
- **Logging**: json-file with rotation
- **Resource limits**: per-service CPU and memory
- **Compose profiles**: separate debug tools

---

## Architecture

```
Internet
    ↓
nginx:80 (public-net)
    ├── /auth/* → auth-service:8001 (public-net + internal-api)
    └── /api/*  → product-service:8000 (public-net + internal-api)

auth-service:8001
    └── reads JWT_SECRET from /run/secrets/jwt_secret

product-service:8000
    ├── validates JWT against auth-service
    └── queries postgres:5432 (internal-db)

postgres:5432 (internal-db only)
    └── credentials from /run/secrets/db_password
```

---

## Project Structure

```bash
mkdir -p docker-lab-10/{auth-service,product-service,nginx,init-db,secrets} && cd docker-lab-10
```

```
docker-lab-10/
├── compose.yaml
├── compose.override.yaml
├── .env.example
├── secrets/
│   ├── db_password.txt
│   └── jwt_secret.txt
├── nginx/
│   └── nginx.conf
├── auth-service/
│   ├── Dockerfile
│   ├── main.go
│   └── go.mod
├── product-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       └── main.py
└── init-db/
    └── 01_schema.sql
```

---

## Secrets Setup

```bash
# Generate secrets (never commit these)
echo "$(openssl rand -base64 32)" > secrets/db_password.txt
echo "$(openssl rand -base64 64)" > secrets/jwt_secret.txt
chmod 600 secrets/*.txt

echo "secrets/" >> .gitignore
```

---

## Auth Service (Go)

`auth-service/go.mod`:
```
module capstone/auth

go 1.22
```

`auth-service/main.go`:
```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "os"
    "strings"
    "time"
)

var jwtSecret []byte

func readSecret(name string) string {
    data, err := os.ReadFile(fmt.Sprintf("/run/secrets/%s", name))
    if err != nil {
        panic("cannot read secret: " + name)
    }
    return strings.TrimSpace(string(data))
}

func loginHandler(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
        return
    }
    var creds struct {
        Username string `json:"username"`
        Password string `json:"password"`
    }
    json.NewDecoder(r.Body).Decode(&creds)
    
    // Simplified: accept admin/admin for demo
    if creds.Username != "admin" || creds.Password != "admin" {
        http.Error(w, "invalid credentials", http.StatusUnauthorized)
        return
    }
    
    // Return a simple token (in real life: JWT)
    token := fmt.Sprintf("token-%s-%d", creds.Username, time.Now().Unix())
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"token": token})
}

func validateHandler(w http.ResponseWriter, r *http.Request) {
    token := r.Header.Get("Authorization")
    if !strings.HasPrefix(token, "Bearer token-") {
        http.Error(w, "invalid token", http.StatusUnauthorized)
        return
    }
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"status": "valid", "user": "admin"})
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, `{"status":"healthy"}`)
}

func main() {
    jwtSecret = []byte(readSecret("jwt_secret"))
    fmt.Println("Auth service started, secret loaded")
    
    mux := http.NewServeMux()
    mux.HandleFunc("/auth/login", loginHandler)
    mux.HandleFunc("/auth/validate", validateHandler)
    mux.HandleFunc("/auth/health", healthHandler)
    
    port := "8001"
    fmt.Println("Listening on :" + port)
    http.ListenAndServe(":"+port, mux)
}
```

`auth-service/Dockerfile`:
```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod ./
RUN go mod download 2>/dev/null || true
COPY . .
ARG TARGETOS TARGETARCH
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -ldflags="-s -w" -trimpath -o /bin/auth .

FROM gcr.io/distroless/static-debian12
COPY --from=builder /bin/auth /auth
USER nonroot:nonroot
EXPOSE 8001
HEALTHCHECK --interval=15s --timeout=5s --retries=3 \
    CMD ["/auth", "-health"]
ENTRYPOINT ["/auth"]
```

---

## Product Service (Python)

`product-service/requirements.txt`:
```
fastapi==0.110.0
uvicorn[standard]==0.29.0
asyncpg==0.29.0
httpx==0.27.0
```

`product-service/app/main.py`:
```python
from fastapi import FastAPI, Depends, HTTPException, Header
from contextlib import asynccontextmanager
import asyncpg, httpx, os

AUTH_SERVICE_URL = os.environ.get("AUTH_SERVICE_URL", "http://auth-service:8001")

def read_secret(name: str) -> str:
    with open(f"/run/secrets/{name}") as f:
        return f.read().strip()

DB_PASSWORD = read_secret("db_password")
DATABASE_URL = f"postgresql://appuser:{DB_PASSWORD}@postgres:5432/products"

pool = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global pool
    pool = await asyncpg.create_pool(DATABASE_URL)
    yield
    await pool.close()

app = FastAPI(title="Product Service", lifespan=lifespan)

async def require_auth(authorization: str = Header(None)):
    if not authorization:
        raise HTTPException(401, "No authorization header")
    async with httpx.AsyncClient() as client:
        r = await client.get(
            f"{AUTH_SERVICE_URL}/auth/validate",
            headers={"Authorization": authorization}
        )
    if r.status_code != 200:
        raise HTTPException(401, "Invalid token")
    return r.json()

@app.get("/api/health")
async def health():
    try:
        await pool.fetchval("SELECT 1")
        return {"status": "healthy", "db": "ok"}
    except Exception as e:
        return {"status": "degraded", "db": str(e)}

@app.get("/api/products")
async def list_products(user=Depends(require_auth)):
    rows = await pool.fetch("SELECT id, name, price, category FROM products ORDER BY id")
    return {"user": user, "products": [dict(r) for r in rows]}

@app.post("/api/products")
async def create_product(name: str, price: float, category: str, user=Depends(require_auth)):
    row = await pool.fetchrow(
        "INSERT INTO products (name, price, category) VALUES ($1, $2, $3) RETURNING *",
        name, price, category
    )
    return dict(row)
```

`product-service/Dockerfile`:
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 --no-create-home appuser

FROM base AS production
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir -r requirements.txt
COPY --chown=appuser:appgroup app/ ./app/
USER 1001
EXPOSE 8000
HEALTHCHECK --interval=15s --timeout=10s --start-period=20s --retries=3 \
    CMD curl -f http://localhost:8000/api/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

---

## Database Init

`init-db/01_schema.sql`:
```sql
CREATE TABLE IF NOT EXISTS products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    category VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO products (name, price, category) VALUES
    ('Widget Pro', 29.99, 'electronics'),
    ('Super Gadget', 149.99, 'electronics'),
    ('Cloud T-Shirt', 19.99, 'apparel'),
    ('Dev Mug', 12.99, 'accessories');
```

---

## Nginx Config

`nginx/nginx.conf`:
```nginx
events { worker_connections 512; }

http {
    upstream auth {
        server auth-service:8001;
        keepalive 10;
    }
    upstream products {
        server product-service:8000;
        keepalive 10;
    }

    log_format json '{"time":"$time_iso8601","method":"$request_method",'
                    '"path":"$request_uri","status":$status,'
                    '"response_time":$request_time,'
                    '"upstream":"$upstream_addr"}';
    access_log /dev/stdout json;
    error_log /dev/stderr;

    server {
        listen 80;
        
        location /auth/ {
            proxy_pass http://auth/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /api/ {
            proxy_pass http://products/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /health {
            return 200 '{"status":"ok"}';
            add_header Content-Type application/json;
        }
    }
}
```

---

## compose.yaml

```yaml
name: capstone

secrets:
  db_password:
    file: ./secrets/db_password.txt
  jwt_secret:
    file: ./secrets/jwt_secret.txt

services:
  # ---- Public Entry Point ----
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    networks:
      - public
    depends_on:
      auth-service:
        condition: service_healthy
      product-service:
        condition: service_healthy
    logging: &default-logging
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 64M
    restart: unless-stopped

  # ---- Auth Service ----
  auth-service:
    build: ./auth-service
    networks:
      - public
      - internal-api
    secrets:
      - jwt_secret
    read_only: true
    tmpfs:
      - /tmp:size=16m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 64M
    logging: *default-logging
    restart: unless-stopped

  # ---- Product Service ----
  product-service:
    build: ./product-service
    networks:
      - public
      - internal-api
      - internal-db
    secrets:
      - db_password
    depends_on:
      postgres:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 256M
    logging: *default-logging
    restart: unless-stopped
    environment:
      AUTH_SERVICE_URL: http://auth-service:8001

  # ---- Database ----
  postgres:
    image: postgres:16-alpine
    networks:
      - internal-db
    secrets:
      - db_password
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: products
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./init-db:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d products"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    logging: *default-logging
    restart: unless-stopped

  # ---- Debug Tools (profile: debug) ----
  netshoot:
    image: nicolaka/netshoot
    command: sleep infinity
    network_mode: "service:nginx"
    profiles: [debug]

networks:
  public:
    driver: bridge
  internal-api:
    driver: bridge
    internal: true
  internal-db:
    driver: bridge
    internal: true

volumes:
  db-data:
```

---

## Run and Test

```bash
# Start the stack
docker compose up -d --build

# Watch startup
docker compose ps

# Wait for healthy
watch docker compose ps

# Get a token
TOKEN=$(curl -s -X POST http://localhost/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

echo "Token: $TOKEN"

# List products (authenticated)
curl -H "Authorization: Bearer $TOKEN" http://localhost/api/products | python3 -m json.tool

# Create a product
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  "http://localhost/api/products?name=NewProduct&price=9.99&category=test" \
  | python3 -m json.tool

# Try without token (should 401)
curl -s http://localhost/api/products | python3 -m json.tool

# Test network isolation: product-service cannot reach internet via internal-db
docker compose exec product-service curl --max-time 3 http://example.com 2>&1 || echo "BLOCKED (correct)"

# Debug mode: attach netshoot to nginx's network
docker compose --profile debug up -d netshoot
docker compose exec netshoot ping auth-service
docker compose exec netshoot tcpdump -i eth0 -c 10
docker compose --profile debug down
```

---

## Verification Checklist

- [ ] All 4 services start in correct order (postgres healthy → product-service → nginx)
- [ ] `/auth/login` returns a token
- [ ] `/api/products` with token returns products
- [ ] `/api/products` without token returns 401
- [ ] Secrets are mounted at `/run/secrets/` (not in env): `docker inspect product-service | grep -i password` → no value visible
- [ ] `docker compose exec product-service id` → uid=1001 (non-root)
- [ ] `docker inspect <product-service-id> --format '{{.HostConfig.ReadonlyRootfs}}'` → wait, Python service doesn't have read_only in this example — add it as an exercise
- [ ] `internal-db` network has `Internal: true` → `docker network inspect capstone_internal-db | grep Internal`
- [ ] After `compose down` + `compose up`, product data persists
- [ ] `docker compose logs nginx` shows JSON-formatted access logs

---

## Graduated Challenges

Once the stack works, harden it further:

1. Add `read_only: true` to product-service (fix any tmpfs needed)
2. Add resource limits to nginx and monitor with `docker stats`
3. Add Prometheus + cAdvisor from Lab 08 to this stack
4. Add a `compose.prod.yaml` override with `image:` refs instead of `build:` 
5. Add cosign signing to the build pipeline
6. Write a smoke test script that runs the full login → CRUD flow and exits 0/1

---

**Congratulations — you've completed the Docker mastery curriculum.**

You now know:
- How containers work at the Linux kernel level
- How to build production-ready images with multi-stage builds
- How to compose multi-service stacks with proper health checks and startup ordering
- How to harden containers with security controls
- How to manage secrets safely
- How to build for multiple platforms
- How to ship via CI/CD with registry caching and image signing
- How to monitor and debug containers in production
