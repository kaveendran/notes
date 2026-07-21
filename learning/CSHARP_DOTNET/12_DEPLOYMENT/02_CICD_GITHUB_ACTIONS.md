# CI/CD with GitHub Actions

## What is CI/CD?

Imagine a car factory. Every car goes through a fixed assembly line: chassis → engine → paint → quality check → safety check → shipped. This process is consistent, repeatable, and fast. No car leaves the factory without passing every checkpoint.

CI/CD is the software assembly line.

- **CI (Continuous Integration)**: every time a developer pushes code, the pipeline automatically builds it, runs tests, and checks for problems. Catch issues in minutes, not days.
- **CD (Continuous Delivery)**: after CI passes, the pipeline automatically packages the application and makes it ready to deploy.
- **CD (Continuous Deployment)**: goes one step further — automatically deploys to production after passing all checks, with no human approval needed.

### Without CI/CD

1. Developer writes code for two weeks
2. Merges to main — conflicts with three other developers' changes
3. Tests fail — nobody knows which change caused it
4. Manually deploy — wrong configuration on production
5. Rollback takes two hours

### With CI/CD

1. Developer pushes a small change
2. Pipeline runs in 3 minutes: build → test → package
3. If tests fail, developer gets notified immediately
4. If tests pass, a container image is built and pushed to registry
5. Deployment happens automatically or with one click

---

## GitHub Actions Concepts

| Concept | Meaning | Example |
|---|---|---|
| Workflow | A YAML file that defines automation | `.github/workflows/ci.yml` |
| Trigger | What starts the workflow | Push to main, pull request, schedule |
| Job | A unit of work that runs on one machine | `build`, `test`, `deploy` |
| Step | One command or action within a job | `dotnet build`, `docker push` |
| Action | A reusable step (from marketplace) | `actions/checkout`, `actions/setup-dotnet` |
| Runner | The machine that executes the job | `ubuntu-latest`, `windows-latest` |
| Secret | Encrypted variable for sensitive values | API keys, passwords |
| Artifact | Files saved between jobs | Published output |

---

## Directory Structure

```
.github/
└── workflows/
    ├── ci.yml           # Build and test on every push
    ├── release.yml      # Build Docker image and push on tags
    └── deploy.yml       # Deploy to Azure on release
```

---

## Workflow 1: Basic CI (Build and Test)

```yaml
# .github/workflows/ci.yml
name: CI

# Trigger: run on push to any branch, and on pull requests targeting main
on:
  push:
    branches: ["**"]           # every branch
  pull_request:
    branches: [main]           # PRs targeting main

# Environment variable available to all jobs
env:
  DOTNET_VERSION: "9.0.x"
  DOTNET_NOLOGO: true          # suppress .NET startup logo in logs
  DOTNET_CLI_TELEMETRY_OPTOUT: true  # no telemetry in CI

jobs:
  # Job 1: Build and test
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest     # free tier runner on Ubuntu

    steps:
      # Step 1: Check out the source code
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2: Set up .NET SDK
      - name: Setup .NET ${{ env.DOTNET_VERSION }}
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}

      # Step 3: Cache NuGet packages — speeds up subsequent runs
      - name: Cache NuGet packages
        uses: actions/cache@v4
        with:
          path: ~/.nuget/packages
          key: ${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj') }}
          restore-keys: |
            ${{ runner.os }}-nuget-

      # Step 4: Restore dependencies
      - name: Restore dependencies
        run: dotnet restore

      # Step 5: Build in Release mode
      - name: Build
        run: dotnet build --no-restore -c Release

      # Step 6: Run tests
      # --logger trx generates a test results file
      - name: Test
        run: |
          dotnet test \
            --no-build \
            -c Release \
            --collect:"XPlat Code Coverage" \
            --results-directory ./TestResults \
            --logger "trx;LogFileName=test-results.trx"

      # Step 7: Upload test results as an artifact (viewable in Actions UI)
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()           # run even if tests fail
        with:
          name: test-results
          path: ./TestResults/**/*.trx

      # Step 8: Upload coverage report
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage-report
          path: ./TestResults/**/coverage.cobertura.xml
```

---

## Workflow 2: Matrix Builds

Test against multiple .NET versions simultaneously to ensure compatibility.

```yaml
# .github/workflows/matrix.yml
name: Matrix CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Test on .NET ${{ matrix.dotnet-version }} / ${{ matrix.os }}
    runs-on: ${{ matrix.os }}

    # Matrix: creates one job per combination
    strategy:
      matrix:
        dotnet-version: ["8.0.x", "9.0.x"]
        os: [ubuntu-latest, windows-latest]
      fail-fast: false  # don't cancel other matrix jobs if one fails

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET ${{ matrix.dotnet-version }}
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ matrix.dotnet-version }}

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore -c Release

      - name: Test
        run: dotnet test --no-build -c Release
```

---

## Workflow 3: Docker Build and Push

Triggered when a new version tag is pushed (e.g., `v1.2.0`).

```yaml
# .github/workflows/release.yml
name: Build and Push Docker Image

on:
  push:
    tags:
      - "v*"               # triggers on tags like v1.0.0, v2.1.3

env:
  REGISTRY: ghcr.io       # GitHub Container Registry
  IMAGE_NAME: ${{ github.repository }}  # yourusername/bookstore-api

jobs:
  build-and-push:
    name: Build and Push
    runs-on: ubuntu-latest

    # Required permissions to push to GHCR
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "9.0.x"

      # Run tests before building the image — fail fast
      - name: Run tests
        run: dotnet test -c Release

      # Extract version from git tag (strips the 'v' prefix)
      - name: Extract version
        id: version
        run: echo "VERSION=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT

      # Log in to GitHub Container Registry
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}  # automatic token, no setup needed

      # Extract metadata for Docker tags and labels
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}      # e.g., 1.2.3
            type=semver,pattern={{major}}.{{minor}}  # e.g., 1.2
            type=raw,value=latest                # always update :latest

      # Set up BuildKit for faster, more efficient builds
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Build and push the image
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: BookStore.Api/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha            # use GitHub Actions cache for Docker layers
          cache-to: type=gha,mode=max
```

---

## Secrets Management

GitHub Secrets store sensitive values that should never appear in code or logs.

```yaml
# Reference secrets with ${{ secrets.SECRET_NAME }}
# GitHub automatically masks these values in logs

# Configure secrets in GitHub:
# Repository → Settings → Secrets and variables → Actions → New repository secret

# Common secrets for .NET deployments:
# AZURE_CREDENTIALS         — Azure service principal JSON
# DOCKER_HUB_USERNAME       — Docker Hub login
# DOCKER_HUB_TOKEN          — Docker Hub access token
# AZURE_WEBAPP_PUBLISH_PROFILE — Azure Web App deployment profile
# DATABASE_CONNECTION_STRING — Production database connection string
```

```yaml
# Using secrets in a workflow
jobs:
  deploy:
    steps:
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}
          # These values are masked in logs: ***

      - name: Deploy to Azure
        uses: azure/webapps-deploy@v3
        with:
          app-name: my-bookstore-api
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
```

---

## Workflow 4: Deploy to Azure App Service

```yaml
# .github/workflows/deploy.yml
name: Deploy to Azure

on:
  push:
    branches: [main]    # deploy every time main is updated

jobs:
  # Job 1: Build and publish
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "9.0.x"

      - name: Restore and build
        run: |
          dotnet restore
          dotnet build --no-restore -c Release

      - name: Test
        run: dotnet test --no-build -c Release

      # Publish produces a self-contained deployment package
      - name: Publish
        run: dotnet publish BookStore.Api/BookStore.Api.csproj \
          -c Release \
          -o ./publish \
          --no-build

      # Save the published output for the deploy job
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: published-app
          path: ./publish

  # Job 2: Deploy (depends on build succeeding)
  deploy:
    runs-on: ubuntu-latest
    needs: build   # only runs if build job succeeded
    environment:
      name: production
      url: https://my-bookstore.azurewebsites.net

    steps:
      # Download the artifact from the build job
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: published-app
          path: ./publish

      # Deploy to Azure App Service
      - name: Deploy to Azure Web App
        uses: azure/webapps-deploy@v3
        with:
          app-name: my-bookstore-api
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: ./publish
```

---

## Environment Protection (Approvals)

Some deployments should require manual approval before proceeding — especially production.

```yaml
# Configure environments in GitHub:
# Repository → Settings → Environments → New environment → "production"
# Add "Required reviewers" — specific people must approve before the job runs

jobs:
  deploy-production:
    runs-on: ubuntu-latest
    environment:
      name: production          # this triggers the protection rules
      url: https://myapp.com    # shown in the deployment status

    steps:
      - name: Deploy
        run: echo "Deploying to production..."
        # This step only runs after a reviewer approves in GitHub UI
```

---

## Workflow 5: Full Pipeline (CI + Docker + Deploy)

```yaml
# .github/workflows/pipeline.yml
name: Full CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ===== CI: Build and Test =====
  ci:
    name: Build & Test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "9.0.x"

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build -c Release --no-restore

      - name: Test
        run: dotnet test -c Release --no-build \
          --collect:"XPlat Code Coverage" \
          --results-directory ./TestResults

      - name: Publish test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: ./TestResults

  # ===== Docker: Build and Push =====
  docker:
    name: Build & Push Image
    runs-on: ubuntu-latest
    needs: ci               # only run if CI passes
    if: github.ref == 'refs/heads/main'  # only on main branch

    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/setup-buildx-action@v3

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          file: BookStore.Api/Dockerfile
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ===== Deploy: Staging =====
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: docker
    environment:
      name: staging
      url: https://staging.my-bookstore.com

    steps:
      - name: Deploy to staging
        run: echo "Deploying ${{ github.sha }} to staging"
        # In real use: SSH to server, kubectl apply, az webapp deploy, etc.

  # ===== Deploy: Production (with manual approval) =====
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment:
      name: production        # requires manual approval (configured in GitHub settings)
      url: https://my-bookstore.com

    steps:
      - name: Deploy to production
        run: echo "Deploying ${{ github.sha }} to production"
```

---

## Useful Conditional Expressions

```yaml
# Run only on main branch
if: github.ref == 'refs/heads/main'

# Run only on pull requests
if: github.event_name == 'pull_request'

# Run even if a previous step failed (for cleanup, notifications)
if: always()

# Run only if the previous step failed
if: failure()

# Run only on tag pushes
if: startsWith(github.ref, 'refs/tags/')

# Skip on [skip ci] in commit message
if: "!contains(github.event.head_commit.message, '[skip ci]')"

# Only on pushes (not PR previews)
if: github.event_name == 'push'
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Secrets in workflow files

```yaml
# BAD: never put real secrets in workflow files — they are public!
- name: Deploy
  run: az login --service-principal -u "real-client-id" -p "real-secret" --tenant "real-tenant"

# GOOD: use GitHub Secrets
- name: Deploy
  run: az login --service-principal \
    -u "${{ secrets.AZURE_CLIENT_ID }}" \
    -p "${{ secrets.AZURE_CLIENT_SECRET }}" \
    --tenant "${{ secrets.AZURE_TENANT_ID }}"
```

### Mistake 2: Not caching NuGet packages

```yaml
# Without caching: every run downloads all NuGet packages (1–3 minutes)
# With caching: first run downloads, subsequent runs use cache (~10 seconds)

- name: Cache NuGet
  uses: actions/cache@v4
  with:
    path: ~/.nuget/packages
    key: ${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj') }}
    restore-keys: |
      ${{ runner.os }}-nuget-
```

### Mistake 3: Building twice (CI job builds, then deploy job rebuilds)

```yaml
# BAD: build stage 1 builds, then deploy stage rebuilds the same code
# (wastes time and builds different binary — source may have changed!)

# GOOD: build once, save as artifact, deploy the artifact
jobs:
  build:
    steps:
      - run: dotnet publish -o ./publish
      - uses: actions/upload-artifact@v4
        with:
          name: app
          path: ./publish

  deploy:
    needs: build
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app
          path: ./publish
      # deploy ./publish — same binary built by the build job
```

### Mistake 4: No test step before deployment

```yaml
# BAD: deploy without testing — broken code goes to production
jobs:
  deploy:
    steps:
      - run: dotnet publish
      - run: az webapp deploy...

# GOOD: test first, deploy only if tests pass
jobs:
  test:
    steps:
      - run: dotnet test

  deploy:
    needs: test  # blocked until test passes
    steps:
      - run: dotnet publish
      - run: az webapp deploy...
```

---

## Exercises

---

**Exercise 1 — First workflow**
Create `.github/workflows/ci.yml`. Trigger on push to any branch. Steps: checkout, setup .NET 9, restore, build, test. Commit and push to GitHub. Watch it run in the Actions tab.

```yaml
# Solution (simplified version of the workflow above)
name: CI
on: [push]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "9.0.x"
      - run: dotnet restore
      - run: dotnet build -c Release --no-restore
      - run: dotnet test --no-build -c Release
```

---

**Exercise 2 — Add NuGet caching**
Add the NuGet caching step to the workflow from Exercise 1. Compare run times with and without the cache.

```yaml
# Solution — add before restore step
- name: Cache NuGet
  uses: actions/cache@v4
  with:
    path: ~/.nuget/packages
    key: ${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj') }}
    restore-keys: |
      ${{ runner.os }}-nuget-
```

---

**Exercise 3 — Matrix build**
Modify the CI workflow to use a matrix build for .NET 8.0.x and 9.0.x on ubuntu-latest and windows-latest. Expect 4 parallel runs.

```yaml
# Solution
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    dotnet: ["8.0.x", "9.0.x"]
  fail-fast: false

runs-on: ${{ matrix.os }}
# Use ${{ matrix.dotnet }} in setup-dotnet action
```

---

**Exercise 4 — Docker build job**
Add a second job to the CI workflow that builds a Docker image (but does not push it). This verifies the Dockerfile is correct on every push.

```yaml
# Solution
docker-build:
  runs-on: ubuntu-latest
  needs: build-test
  steps:
    - uses: actions/checkout@v4
    - uses: docker/setup-buildx-action@v3
    - name: Build Docker image (no push)
      uses: docker/build-push-action@v5
      with:
        context: .
        file: BookStore.Api/Dockerfile
        push: false   # just build, don't push
        tags: bookstore-api:ci-check
```

---

**Exercise 5 — Add a secret**
Add `MY_SECRET` as a GitHub repository secret with value `hello-secret`. Use it in a workflow step that prints `Secret is set: ***` to the log (GitHub automatically masks the value).

```yaml
# Solution
- name: Use secret
  env:
    MY_SECRET: ${{ secrets.MY_SECRET }}
  run: |
    if [ -z "$MY_SECRET" ]; then
      echo "Secret is NOT set"
    else
      echo "Secret is set: ***"
    fi
```

---

**Exercise 6 — Upload test results**
Add artifact upload for test results (`.trx` files) and coverage reports. Run a failing test and verify the artifact appears in GitHub Actions.

```yaml
# Solution
- name: Test
  run: dotnet test --logger "trx;LogFileName=results.trx" --results-directory ./TestResults
  continue-on-error: true

- name: Upload test results
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: test-results
    path: ./TestResults/**/*.trx
```

---

**Exercise 7 — Two-job pipeline with artifact**
Split the CI workflow into two jobs: `build` (restore + build + publish + upload artifact) and `test` (download artifact + run tests against the published output). Ensure test runs against the actual published binary.

```yaml
# Solution sketch
jobs:
  build:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: "9.0.x" }
      - run: dotnet publish -c Release -o ./publish
      - uses: actions/upload-artifact@v4
        with: { name: app, path: ./publish }

  test:
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: "9.0.x" }
      - run: dotnet test -c Release
```

---

**Exercise 8 — Conditional deployment**
Create a workflow that deploys only when pushing to the `main` branch (not feature branches or PRs). Use `if: github.ref == 'refs/heads/main'` on the deploy job.

```yaml
# Solution
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: "9.0.x" }
      - run: dotnet test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - run: echo "Deploying to production..."
```

---

## Key Takeaways

- CI/CD is the automated assembly line: every code change triggers build, test, package, and (optionally) deploy — automatically.
- GitHub Actions workflows are YAML files in `.github/workflows/`. Each push triggers the matching workflows.
- Three essential actions: `actions/checkout` (get code), `actions/setup-dotnet` (install SDK), `actions/cache` (speed up NuGet restore).
- Always run tests before deployment: use `needs: ci-job` to block deployment until CI passes.
- Store secrets in GitHub repository settings, never in YAML files. Reference them as `${{ secrets.SECRET_NAME }}`.
- Matrix builds test compatibility across multiple .NET versions and operating systems in parallel.
- Use environment protection rules in GitHub for production deployments: require manual approval from designated reviewers.
- Build artefacts once and pass them between jobs using `upload-artifact` and `download-artifact` — this guarantees deploy uses the same binary that was tested.
- Cache NuGet packages with `actions/cache` to cut restore time from minutes to seconds on repeat runs.
- `if: always()` on artifact upload steps ensures test results are captured even when tests fail — critical for debugging CI failures.
