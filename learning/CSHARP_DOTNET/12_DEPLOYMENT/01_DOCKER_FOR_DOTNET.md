# Docker for .NET

## What is Docker?

Imagine you are shipping furniture from a factory in Germany to a shop in Tokyo. Before shipping containers existed, every ship had to be redesigned to fit whatever cargo came along — pianos, motorcycles, timber. It was chaotic, slow, and expensive.

In 1956, the standardised metal shipping container was invented. Now every ship, crane, truck, and warehouse uses the same standard box. It does not matter what is inside. The logistics industry became predictable and global.

Docker is the shipping container for software. Your application, its dependencies, its configuration, and its runtime are all packed into a standard container image. It does not matter whether you run it on your laptop (Mac, Windows, Linux), a CI server, or a Kubernetes cluster in the cloud. The container runs identically everywhere.

### Without Docker

```
Developer machine:   .NET 8, SQLite, Windows
CI server:           .NET 7, PostgreSQL, Ubuntu
Production server:   .NET 9, SQL Server, Rocky Linux
"Works on my machine" → broken in production
```

### With Docker

```
Container image contains: .NET 9, app code, all dependencies
Same image runs on:        any machine with Docker installed
Same behaviour everywhere: "ship the entire environment"
```

---

## Key Docker Concepts

| Term | Meaning |
|---|---|
| Image | A read-only blueprint — like a class in C# |
| Container | A running instance of an image — like an object |
| Dockerfile | Instructions for building an image |
| Registry | Where images are stored (Docker Hub, GitHub Container Registry, ACR) |
| Docker Compose | Tool to run multiple containers together |
| Volume | Persistent storage that survives container restarts |
| Network | Private communication channel between containers |

---

## Installing Docker

```bash
# macOS / Windows: install Docker Desktop
# https://www.docker.com/products/docker-desktop/

# Linux: install Docker Engine
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER  # add yourself to docker group

# Verify installation
docker --version        # Docker version 24.x
docker compose version  # Docker Compose version 2.x

# Hello world test
docker run hello-world
```

---

## Your First .NET Dockerfile

The simplest possible Dockerfile for a .NET app:

```dockerfile
# Single-stage build (simple but large image — avoid in production)
FROM mcr.microsoft.com/dotnet/sdk:9.0

WORKDIR /app
COPY . .
RUN dotnet publish -c Release -o /publish

ENTRYPOINT ["dotnet", "/publish/BookStore.Api.dll"]
```

This works but the resulting image is ~800MB because it includes the full SDK (compiler, etc.).

---

## Multi-Stage Build (Production Approach)

Use two stages:
1. **Build stage**: uses the full SDK image (large) to compile your app
2. **Runtime stage**: uses a smaller runtime-only image to run your app

The runtime image does not contain the compiler — much smaller and more secure.

```dockerfile
# BookStore.Api/Dockerfile

# Stage 1: Build — uses the full SDK (compiler, tools)
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# Copy only project files first — allows Docker to cache the restore step
# If only code files change (not .csproj), Docker skips the restore
COPY ["BookStore.Api/BookStore.Api.csproj", "BookStore.Api/"]

# Restore NuGet packages (this layer is cached if .csproj hasn't changed)
RUN dotnet restore "BookStore.Api/BookStore.Api.csproj"

# Copy all remaining source files
COPY . .

# Change into the project directory
WORKDIR "/src/BookStore.Api"

# Publish in Release mode — compiled, optimised output
RUN dotnet publish "BookStore.Api.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore

# Stage 2: Runtime — only the runtime, not the SDK
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final

# Security: run as non-root user
WORKDIR /app

# Expose the port the app listens on (documentation — does not actually publish the port)
EXPOSE 8080

# Copy only the published output from the build stage — no source code, no compiler
COPY --from=build /app/publish .

# Health check — Docker monitors this and marks container unhealthy if it fails
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# The command to run when the container starts
ENTRYPOINT ["dotnet", "BookStore.Api.dll"]
```

### Image Size Comparison

```
Single-stage (SDK image):     ~900MB
Multi-stage (runtime image):  ~200MB
Native AOT:                   ~50MB (covered later)
```

---

## .dockerignore

Just like `.gitignore`, `.dockerignore` tells Docker which files to exclude from the build context. This speeds up builds and prevents sensitive files from entering the image.

```
# .dockerignore (place in the same folder as Dockerfile)

# Build artefacts
bin/
obj/

# IDE files
.vs/
.vscode/
*.user
*.suo

# Test projects
**/*Tests*/
**/*.Tests.csproj

# Development database
*.db
*.sqlite

# Secrets and environment files
.env
*.env
**/*secrets.json
**/appsettings.Development.json

# Git
.git
.gitignore

# Docker itself
Dockerfile
.dockerignore
docker-compose*.yml

# NuGet cache
.nuget/

# Coverage reports
coveragereport/
TestResults/
```

---

## Build and Run Commands

```bash
# Build the image
# -t gives it a name and tag (name:tag format)
# . means "use the current directory as the build context"
docker build -t bookstore-api:latest .

# Or specify the Dockerfile path (if not in current directory)
docker build -f BookStore.Api/Dockerfile -t bookstore-api:latest .

# Run the container
# -p 8080:8080 maps host port 8080 to container port 8080
# --rm removes the container when it stops
# -d runs in background (detached)
# --name gives the container a friendly name
docker run -p 8080:8080 --rm -d --name bookstore-api bookstore-api:latest

# Check running containers
docker ps

# View logs
docker logs bookstore-api
docker logs -f bookstore-api  # follow (tail -f equivalent)

# Stop the container
docker stop bookstore-api

# Run with environment variables
docker run -p 8080:8080 --rm -d \
    -e "ConnectionStrings__DefaultConnection=Data Source=/data/bookstore.db" \
    -e "ASPNETCORE_ENVIRONMENT=Production" \
    --name bookstore-api \
    bookstore-api:latest

# Inspect a running container
docker exec -it bookstore-api bash   # open a shell inside the container
docker exec -it bookstore-api sh     # if bash is not available, use sh

# Remove all stopped containers (cleanup)
docker container prune

# Remove an image
docker rmi bookstore-api:latest
```

---

## Docker Compose — Multiple Services

A real application typically needs multiple containers: the API, a database, maybe a cache. Docker Compose defines and manages all of them with one file.

```yaml
# docker-compose.yml
# Defines three services: the API, PostgreSQL, and Redis

version: "3.9"

services:
  # Service 1: Our .NET API
  api:
    build:
      context: .                          # Docker build context (current directory)
      dockerfile: BookStore.Api/Dockerfile  # path to Dockerfile
    container_name: bookstore-api
    ports:
      - "8080:8080"                        # host:container port mapping
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Host=postgres;Database=bookstore;Username=bookstore;Password=secret
      - Redis__ConnectionString=redis:6379  # 'redis' is the service name below
    depends_on:
      postgres:
        condition: service_healthy          # wait for postgres health check to pass
      redis:
        condition: service_started
    volumes:
      - ./logs:/app/logs                    # mount local logs directory
    networks:
      - bookstore-network                   # custom network for service isolation
    restart: unless-stopped                 # restart on crash, not on manual stop

  # Service 2: PostgreSQL database
  postgres:
    image: postgres:16-alpine               # use official image, no Dockerfile needed
    container_name: bookstore-postgres
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres-data:/var/lib/postgresql/data  # named volume for persistence
    ports:
      - "5432:5432"                             # expose to host for development tools
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookstore -d bookstore"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - bookstore-network
    restart: unless-stopped

  # Service 3: Redis cache
  redis:
    image: redis:7-alpine
    container_name: bookstore-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data                         # persist Redis data
    networks:
      - bookstore-network
    restart: unless-stopped

# Named volumes: Docker manages these, they persist even when containers are removed
volumes:
  postgres-data:
  redis-data:

# Custom bridge network: services can communicate by name (e.g., "postgres", "redis")
networks:
  bookstore-network:
    driver: bridge
```

### Docker Compose Commands

```bash
# Start all services (builds images if needed)
docker compose up

# Start in background (detached)
docker compose up -d

# Start only specific services
docker compose up api postgres

# View logs for all services
docker compose logs

# Follow logs for the API service
docker compose logs -f api

# Stop all services (containers stop but are not removed)
docker compose stop

# Stop and remove containers, networks (volumes are kept)
docker compose down

# Stop and remove containers AND volumes (data is deleted)
docker compose down -v

# Rebuild images (after code changes)
docker compose build

# Rebuild and restart
docker compose up -d --build

# Execute a command in a running service
docker compose exec api sh
docker compose exec postgres psql -U bookstore bookstore

# Scale a service (run 3 API instances)
docker compose up --scale api=3
```

---

## Environment Variables in Docker

Never put secrets in your Dockerfile or docker-compose.yml. Use environment variables and `.env` files.

```bash
# .env file (never commit to git — add to .gitignore)
POSTGRES_PASSWORD=very-secret-password
JWT_SECRET_KEY=super-secret-jwt-key-change-in-production
SMTP_PASSWORD=email-password
```

```yaml
# docker-compose.yml — reference .env file variables
services:
  api:
    environment:
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}      # from .env file
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
    env_file:
      - .env  # load all variables from this file
```

```yaml
# docker-compose.override.yml — development overrides (safe to commit)
# Docker Compose automatically merges this with docker-compose.yml
services:
  api:
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
    volumes:
      - .:/src  # mount source code for hot reload
```

---

## Development vs Production Docker Setup

```yaml
# docker-compose.yml (base — works everywhere)
services:
  api:
    image: bookstore-api:latest
    ports:
      - "8080:8080"
    networks:
      - bookstore-network

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - bookstore-network

volumes:
  postgres-data:

networks:
  bookstore-network:
```

```yaml
# docker-compose.override.yml (development extras — merged automatically)
services:
  api:
    build:
      context: .
      dockerfile: BookStore.Api/Dockerfile
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    volumes:
      - ./logs:/app/logs
    depends_on:
      - postgres
```

```yaml
# docker-compose.prod.yml (production extras — use with -f flag)
# docker compose -f docker-compose.yml -f docker-compose.prod.yml up
services:
  api:
    restart: always
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
  postgres:
    restart: always
```

---

## Health Checks in .NET

```csharp
// Program.cs — add health checks so Docker (and Kubernetes) can monitor your app
builder.Services.AddHealthChecks()
    .AddDbContextCheck<BookStoreContext>("database")  // checks EF Core can connect
    .AddCheck("self", () => HealthCheckResult.Healthy("API is up"));

// For Redis health check:
// dotnet add package AspNetCore.HealthChecks.Redis
// builder.Services.AddHealthChecks()
//     .AddRedis(builder.Configuration["Redis:ConnectionString"]!);

// Map the endpoint
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        var result = System.Text.Json.JsonSerializer.Serialize(new
        {
            status  = report.Status.ToString(),
            checks  = report.Entries.Select(e => new
            {
                name    = e.Key,
                status  = e.Value.Status.ToString(),
                duration = e.Value.Duration.TotalMilliseconds
            })
        });
        await context.Response.WriteAsync(result);
    }
});

// Minimal health endpoint (no detailed info — for liveness probe)
app.MapHealthChecks("/health/live");
```

---

## Publishing to a Container Registry

```bash
# Docker Hub
docker login

# Tag image with your Docker Hub username
docker tag bookstore-api:latest yourusername/bookstore-api:latest
docker tag bookstore-api:latest yourusername/bookstore-api:v1.0.0

# Push to Docker Hub
docker push yourusername/bookstore-api:latest
docker push yourusername/bookstore-api:v1.0.0

# Pull from Docker Hub (on another machine)
docker pull yourusername/bookstore-api:latest

# GitHub Container Registry (ghcr.io)
echo $GITHUB_TOKEN | docker login ghcr.io -u yourusername --password-stdin
docker tag bookstore-api:latest ghcr.io/yourusername/bookstore-api:latest
docker push ghcr.io/yourusername/bookstore-api:latest

# Azure Container Registry
az acr login --name yourregistry
docker tag bookstore-api:latest yourregistry.azurecr.io/bookstore-api:latest
docker push yourregistry.azurecr.io/bookstore-api:latest
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Copying all files before restoring

```dockerfile
# BAD: every code change triggers a full NuGet restore (slow)
COPY . .
RUN dotnet restore

# GOOD: copy .csproj first, restore, then copy code
# Docker caches each layer — if .csproj doesn't change, restore is skipped
COPY ["BookStore.Api/BookStore.Api.csproj", "BookStore.Api/"]
RUN dotnet restore "BookStore.Api/BookStore.Api.csproj"
COPY . .
```

### Mistake 2: Running as root

```dockerfile
# BAD: container runs as root — security risk
FROM mcr.microsoft.com/dotnet/aspnet:9.0
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "app.dll"]

# GOOD: create and use a non-root user
FROM mcr.microsoft.com/dotnet/aspnet:9.0
RUN adduser --disabled-password --gecos '' appuser
COPY --from=build /app/publish .
USER appuser  # switch to non-root user
ENTRYPOINT ["dotnet", "app.dll"]
```

### Mistake 3: Missing .dockerignore

```
# Without .dockerignore, Docker copies everything — including:
# - bin/ and obj/ directories (large, unnecessary)
# - .git directory (exposes source history)
# - node_modules (if you have any frontend)
# Fix: always create .dockerignore before building
```

### Mistake 4: Using :latest tag in production

```yaml
# BAD: :latest changes unpredictably — you don't know what version is running
image: bookstore-api:latest

# GOOD: pin to a specific version for reproducibility
image: bookstore-api:v1.2.3
# Or use a specific digest:
image: bookstore-api@sha256:abc123...
```

---

## Exercises

---

**Exercise 1 — First Dockerfile**
Write a multi-stage Dockerfile for the BookStore API from earlier chapters. Build it and run it on port 8080.

```bash
# Solution
docker build -t bookstore-api:v1 -f BookStore.Api/Dockerfile .
docker run -p 8080:8080 --rm -d --name bookstore bookstore-api:v1
curl http://localhost:8080/health
```

---

**Exercise 2 — .dockerignore**
Create a `.dockerignore` for the BookStore project. Verify the image size is smaller than without it by running `docker images`.

```
# Solution — .dockerignore
bin/
obj/
*.Tests/
.vs/
.git/
*.db
.env
appsettings.Development.json
```

```bash
# Check image sizes
docker images | grep bookstore-api
```

---

**Exercise 3 — Environment variables**
Run the BookStore API container with `ASPNETCORE_ENVIRONMENT=Production` and a custom connection string via `-e` flags. Verify the app starts correctly.

```bash
# Solution
docker run -p 8080:8080 --rm -d \
    -e "ASPNETCORE_ENVIRONMENT=Production" \
    -e "ConnectionStrings__DefaultConnection=Data Source=/app/data/bookstore.db" \
    -v $(pwd)/data:/app/data \
    --name bookstore \
    bookstore-api:v1
```

---

**Exercise 4 — Docker Compose with PostgreSQL**
Write a `docker-compose.yml` with the BookStore API and PostgreSQL. Ensure the API only starts after PostgreSQL is healthy (use `depends_on` with `condition: service_healthy`).

```yaml
# Solution
version: "3.9"
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      - ConnectionStrings__DefaultConnection=Host=postgres;Database=bookstore;Username=bookstore;Password=secret
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookstore"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

---

**Exercise 5 — Health check endpoint**
Add a health check endpoint to the BookStore API using `AddHealthChecks()`. Verify it returns 200 OK with a JSON body by running the container and calling `/health`.

```csharp
// Solution — in Program.cs
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy());

app.MapHealthChecks("/health");
```

```bash
docker build -t bookstore-health .
docker run -p 8080:8080 --rm -d bookstore-health
curl http://localhost:8080/health
# Should return: Healthy
```

---

**Exercise 6 — Volume for SQLite persistence**
Run the API with a Docker volume mounted at `/app/data`. Write a book via the API. Stop the container. Start a new container with the same volume. Verify the book persists.

```bash
# Solution
docker volume create bookstore-data

docker run -p 8080:8080 --rm -d \
    -e "ConnectionStrings__DefaultConnection=Data Source=/app/data/bookstore.db" \
    -v bookstore-data:/app/data \
    --name bookstore1 bookstore-api:v1

# Create a book
curl -X POST http://localhost:8080/api/books \
    -H "Content-Type: application/json" \
    -d '{"title":"Persistent Book","author":"Test","price":9.99}'

docker stop bookstore1

# Start a new container with the same volume
docker run -p 8080:8080 --rm -d \
    -e "ConnectionStrings__DefaultConnection=Data Source=/app/data/bookstore.db" \
    -v bookstore-data:/app/data \
    --name bookstore2 bookstore-api:v1

curl http://localhost:8080/api/books
# Book from first container is still there
```

---

**Exercise 7 — Multi-service Compose**
Add a Redis service to the Compose file. Configure the API to use Redis for caching (using `IDistributedCache`).

```yaml
# Solution addition to docker-compose.yml
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    networks: [bookstore-network]

# In API environment:
  - Redis__ConnectionString=redis:6379
```

```csharp
// In Program.cs
builder.Services.AddStackExchangeRedisCache(options =>
    options.Configuration = builder.Configuration["Redis:ConnectionString"]
);
```

---

**Exercise 8 — Size comparison**
Build the same app with single-stage and multi-stage Dockerfiles. Run `docker images` and compare sizes.

```dockerfile
# single-stage.Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0
WORKDIR /app
COPY . .
RUN dotnet publish -c Release -o /publish
ENTRYPOINT ["dotnet", "/publish/BookStore.Api.dll"]
```

```bash
# Build both
docker build -f single-stage.Dockerfile  -t bookstore:single .
docker build -f BookStore.Api/Dockerfile -t bookstore:multi  .

# Compare
docker images | grep bookstore
# single: ~900MB
# multi:  ~200MB
```

---

**Exercise 9 — Graceful shutdown**
Add graceful shutdown handling in the app so it finishes in-flight requests before the container stops.

```csharp
// Solution — ASP.NET Core already supports graceful shutdown
// Add this to Program.cs to configure the timeout
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(10);
});

// SIGTERM is sent by Docker when stopping the container
// ASP.NET Core handles this automatically — it stops accepting new requests
// and waits for in-flight requests to complete before shutting down
// Make sure your Dockerfile ENTRYPOINT uses exec form (array) not shell form (string)

// Shell form (BAD — SIGTERM goes to shell, not dotnet):
# ENTRYPOINT dotnet BookStore.Api.dll

// Exec form (GOOD — SIGTERM goes directly to dotnet):
# ENTRYPOINT ["dotnet", "BookStore.Api.dll"]
```

---

**Exercise 10 — Tag and push**
Build an image, tag it with a version number and as latest, and push it to Docker Hub (or just simulate the commands).

```bash
# Solution
docker build -t bookstore-api:1.0.0 .

# Tag with latest alias
docker tag bookstore-api:1.0.0 yourusername/bookstore-api:1.0.0
docker tag bookstore-api:1.0.0 yourusername/bookstore-api:latest

# Push both tags
docker push yourusername/bookstore-api:1.0.0
docker push yourusername/bookstore-api:latest

# In production: always deploy using the version tag, not :latest
# The :latest tag should always point to the newest stable release
```

---

## Key Takeaways

- Docker packages your app and all its dependencies into a portable container image that runs identically on any machine.
- Always use multi-stage builds for .NET: build stage uses the full SDK, runtime stage uses only the smaller ASP.NET runtime (~200MB vs ~900MB).
- `.dockerignore` is essential: exclude `bin/`, `obj/`, `.git/`, test projects, and `.env` files from the build context.
- Copy `.csproj` files first and run `dotnet restore` before copying source code — this caches the restore layer and speeds up subsequent builds when only code changes.
- Docker Compose manages multi-container applications: `docker compose up` starts everything, `down` stops and removes containers.
- Use `depends_on` with `condition: service_healthy` to ensure the API does not start before the database is ready.
- Named volumes persist data beyond container lifecycles. Mount them to store database files or logs.
- Never store secrets in Dockerfiles or images. Use environment variables, `.env` files (never committed), or secret management tools.
- Run containers as non-root users for security: add a user in the Dockerfile and switch with `USER`.
- Health check endpoints (`/health`) allow Docker, Kubernetes, and load balancers to monitor your app's status.
