## Problem Statement

In an agent registry structure with multiple Temporal workers, each worker expects a different subset of secrets. Currently all workers share a single `.env` file, creating three compounding problems: no isolation (every worker sees secrets it shouldn't), no contract (nothing declares what a worker actually needs), and hard rotation (changing a secret requires restarting the process to re-read `.env`).

## Context

- **Deployment**: Local / dev environment
- **Current state**: Single shared `.env` file consumed by all workers as a blob
- **Worker type**: Temporal workers — each registers activity/workflow functions that need secrets at both initialization (connecting to external services) and activity execution (API calls)
- **Primary pain**: Rotation/lifecycle — secrets must be rotatable without restarting workers or interrupting in-flight workflows

## Goals

- **Isolation**: Each worker can only access secrets declared in its own manifest — not the full env blob
- **Live rotation**: Rotating a secret on disk is picked up by running workers without a restart; in-flight activities finish with old credentials, new ones are used on the next execution
- **Explicit contracts**: Each worker class declares exactly which secrets it `required` and which are `optional` — startup fails loudly if a required key is missing
- **Backend portability**: Local `.env` files today; design allows swapping to an open-source secret store later (Infisical, OpenBao, or HashiCorp Vault OSS) with zero changes to worker code

## Non-Goals

- Proprietary/managed secret stores (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager)
- Encryption at rest for local `.env` files
- Cross-environment promotion (dev → staging → prod secret pipelines)
- Audit logging of secret access

## Constraints

- Must work with existing Temporal worker structure without requiring a full rewrite
- Workers must never capture a raw secret string at startup — they must hold a live `SecretContext` reference so rotation is transparent
- File watching must be polling-based (no OS-level inotify dependency) to stay portable across dev machines
- Secret store backend must be open-source — target stores are **Infisical** (MIT), **OpenBao** (MPL-2.0, true OSS fork of Vault), or **HashiCorp Vault OSS** (BSL, self-hosted)

## Design

Three-layer architecture:

```
SecretManifest  — declares what a worker needs (required, optional, refresh_interval)
SecretStore     — reads + watches the source files, emits rotation events
SecretContext   — per-worker live view; always returns the current value of a key
```

**File layout:**
```
secrets/
  .env.global           # shared keys (logging endpoints, etc.)
  .env.payment-worker   # payment worker only
  .env.fraud-worker     # fraud worker only
```

**Rotation flow:**
```
File changes on disk
  → SecretStore detects diff (polling watcher)
  → Validates new values against manifest
  → Pushes new snapshot to SecretContext
  → Fires on_rotate callbacks per worker
  → Temporal worker: completes in-flight activities, re-inits connections
```

**Worker usage pattern:**
```python
# Workers declare their contract via decorator
@worker_secrets(required=["OPENAI_API_KEY", "DB_URL"], optional=["RATE_LIMIT_OVERRIDE"])
class PaymentWorker(TemporalWorker): ...

# Workers never hold a raw string — always read through context
api_key = self.secrets.get("OPENAI_API_KEY")  # always returns current value
```

## Open Questions

- Should `refresh_interval` be per-worker or global to the `SecretStore`?
- On rotation failure (new value fails validation), should the worker keep the old value or halt?
- Should the manifest schema support typed secrets (e.g. `url`, `api_key`, `jwt`) for richer validation beyond just "key is present"?
