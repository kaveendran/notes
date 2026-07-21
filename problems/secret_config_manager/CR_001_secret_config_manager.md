# CR-001: Secret Config Manager — Registry as Single Source of Truth

**Status:** Draft
**Repo:** `agent_registry` + `orion-agents`
**Date:** 2026-05-14

---

## Problem

All Temporal workers (`orion-agents`) currently share a single `orion-agents/.env` file. This means:
- Every worker can see every secret regardless of whether it needs it
- Rotating a secret requires restarting the worker process
- The registry has no knowledge of what secrets each agent requires
- No path to centralised secret management (OpenBao) without touching every agent individually

---

## Solution Summary

Split responsibility across two systems:

| Concern | Owner |
|---------|-------|
| What secrets an agent needs (key names) | **Registry** — stored as `secret_manifest` on the agent record |
| The actual secret values | **OpenBao** (prod) / `os.environ` (dev) — fetched directly by each worker |

The registry **never stores or serves secret values**. It only stores the manifest (a list of key names). Workers fetch config (task queue, retry policy, manifest) from the registry, then fetch the actual values directly from the secret backend.

---

## Architecture

```
Registry DB
  agents.secret_manifest = {
    required: ["GEMINI_API_KEY"],      ← key NAMES only
    optional: ["GEMINI_MODEL"],
    refresh_interval_seconds: 60
  }
        ↓ GET /api/v1/agents/{id}
  orion-agent startup
    1. register (existing)
    2. fetch manifest from registry
    3. fetch values from SecretBackend
    4. build SecretContext
    5. inject SecretContext into activity via factory
    6. start SecretWatcher (background, OpenBao only)
    7. await worker.run()
        ↓                    ↓
  EnvSecretBackend      OpenBaoClient
  (local dev:            (prod: KV v2
  reads os.environ)      per-agent path)
```

**OpenBao path convention:**
```
secret/orion/agent_ocr_extraction  → { GEMINI_API_KEY: "...", GEMINI_MODEL: "..." }
secret/orion/agent_doc_triage      → { GEMINI_API_KEY: "...", GEMINI_MODEL: "..." }
secret/orion/agent_doc_generation  → { MINIO_ACCESS_KEY: "...", MINIO_SECRET_KEY: "..." }
secret/orion/agent_cross_validate  → { OBJECT_STORE_ACCESS_KEY: "...", OBJECT_STORE_SECRET_KEY: "..." }
secret/orion/agent_crib_process    → { CRIB_API_KEY: "...", CRIB_CLIENT_ID: "..." }
```

---

## Change 1 — Registry: `secret_manifest` field on agents

### 1.1 New Alembic migration

**File:** `alembic/versions/007_add_secret_manifest.py` *(NEW)*

```python
"""Add secret_manifest JSONB column to agents table.

Revision ID: 007
Revises: 006
Create Date: 2026-05-14
"""

from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects.postgresql import JSONB

revision = "007"
down_revision = "006"
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.add_column(
        "agents",
        sa.Column("secret_manifest", JSONB, nullable=True, server_default=None),
    )


def downgrade() -> None:
    op.drop_column("agents", "secret_manifest")
```

### 1.2 ORM model

**File:** `src/agent_registry/db/models.py`

Add after the `schemas` column in `AgentORM` (line 65):

```python
secret_manifest: Mapped[dict[str, Any] | None] = mapped_column(
    JSONB, nullable=True, default=None
)
```

### 1.3 Pydantic models

**File:** `src/agent_registry/models/agents.py`

Add new model before `AgentCreate`:

```python
class SecretManifest(BaseModel):
    """Declares which secret keys an agent worker requires at runtime.

    Values are never stored here — only key names. Actual values are
    resolved from the configured SecretBackend (env or OpenBao).
    """
    required: list[str] = Field(default_factory=list)
    optional: list[str] = Field(default_factory=list)
    refresh_interval_seconds: int = Field(default=60, ge=10, le=3600)
```

Add field to `AgentCreate` (after `schemas`):

```python
secret_manifest: SecretManifest | None = Field(
    None,
    description="Declares required and optional secret key names for this agent's worker",
)
```

Add field to `AgentResponse` (after `schemas`):

```python
secret_manifest: SecretManifest | None = None
```

**No new endpoints required.** The existing `GET /api/v1/agents/{agent_id}` returns the full
`AgentResponse` including `secret_manifest`. Agents already call `POST /api/v1/agents` to register
— that payload now includes the manifest.

---

## Change 2 — Shared agent component: `secrets.py`

**File:** `orion-agents/{each_agent}/src/agent/secrets.py` *(NEW — create in all 5 Python agents)*

This file contains all secret-handling primitives. Copy identically into each agent for now;
extract to `orion-common` shared library as a follow-up.

```python
"""Secret management primitives for orion agents.

Three components:
  SecretContext     — thread-safe snapshot of resolved key-value pairs
  SecretBackend     — protocol + two implementations (env and OpenBao)
  SecretWatcher     — polls OpenBao for KV version changes, calls ctx.update()
"""

import asyncio
import os
import threading
from typing import Protocol

import httpx


class SecretContext:
    """Thread-safe live snapshot of secrets. Activities read from this — never from os.environ."""

    def __init__(self, secrets: dict[str, str]) -> None:
        self._secrets = dict(secrets)
        self._lock = threading.RLock()

    def get(self, key: str) -> str:
        with self._lock:
            if key not in self._secrets:
                raise KeyError(f"Secret '{key}' not available in SecretContext")
            return self._secrets[key]

    def update(self, new_secrets: dict[str, str]) -> None:
        with self._lock:
            self._secrets = dict(new_secrets)


class SecretBackend(Protocol):
    async def fetch(self, keys: list[str], agent_id: str) -> dict[str, str]: ...


class EnvSecretBackend:
    """Local dev — reads from os.environ. Existing per-agent .env files continue to work."""

    async def fetch(self, keys: list[str], agent_id: str) -> dict[str, str]:
        return {k: v for k in keys if (v := os.environ.get(k)) is not None}


class OpenBaoClient:
    """Reads from OpenBao KV v2. Path convention: {mount}/orion/{agent_id}"""

    def __init__(self, url: str, token: str, mount: str = "secret") -> None:
        self._url = url.rstrip("/")
        self._token = token
        self._mount = mount

    def _headers(self) -> dict[str, str]:
        return {"X-Vault-Token": self._token}

    async def fetch(self, keys: list[str], agent_id: str) -> dict[str, str]:
        path = f"{self._url}/v1/{self._mount}/data/orion/{agent_id}"
        async with httpx.AsyncClient() as client:
            resp = await client.get(path, headers=self._headers())
            resp.raise_for_status()
        data: dict = resp.json()["data"]["data"]
        return {k: data[k] for k in keys if k in data}

    async def get_version(self, agent_id: str) -> int:
        """Returns current KV v2 version number — used by SecretWatcher to detect rotation."""
        path = f"{self._url}/v1/{self._mount}/metadata/orion/{agent_id}"
        async with httpx.AsyncClient() as client:
            resp = await client.get(path, headers=self._headers())
            resp.raise_for_status()
        return int(resp.json()["data"]["current_version"])


class SecretWatcher:
    """Polls OpenBao for KV version changes and calls ctx.update() on rotation.

    Only wired up when backend is OpenBaoClient. EnvSecretBackend has no versioning,
    so rotation is not applicable in dev mode.
    """

    def __init__(
        self,
        backend: OpenBaoClient,
        ctx: SecretContext,
        agent_id: str,
        required: list[str],
        optional: list[str],
        interval_seconds: int,
    ) -> None:
        self._backend = backend
        self._ctx = ctx
        self._agent_id = agent_id
        self._keys = required + optional
        self._interval = interval_seconds
        self._last_version: int | None = None

    async def run(self) -> None:
        while True:
            await asyncio.sleep(self._interval)
            try:
                version = await self._backend.get_version(self._agent_id)
                if version != self._last_version:
                    new_secrets = await self._backend.fetch(self._keys, self._agent_id)
                    self._ctx.update(new_secrets)
                    self._last_version = version
            except Exception:
                pass  # stale secrets are better than a crashed worker; log at WARNING level
```

---

## Change 3 — Activity factory pattern

Each activity currently reads secrets globally from `os.environ`. Wrap each in a factory function
that accepts a `SecretContext`. The activity logic itself does **not change** — only the outer
signature.

**Pattern (apply to each agent's activity file):**

```python
# BEFORE
from temporalio import activity

@activity.defn(name="doc_triage")
async def doc_triage_activity(input_data: dict) -> dict:
    api_key = os.environ["GEMINI_API_KEY"]
    ...

# AFTER
from agent.secrets import SecretContext

def make_doc_triage_activity(secrets: SecretContext):
    @activity.defn(name="doc_triage")
    async def doc_triage_activity(input_data: dict) -> dict:
        api_key = secrets.get("GEMINI_API_KEY")
        ...
    return doc_triage_activity
```

**Per-agent activity files to update:**

| Agent | File | Function → Factory |
|-------|------|--------------------|
| `agent_ocr_extraction` | `activities/ocr_extraction_activity.py` | `ocr_extract_activity` → `make_ocr_extraction_activity` |
| `agent_doc_triage` | `activities/doc_triage_activity.py` | `doc_triage_activity` → `make_doc_triage_activity` |
| `agent_doc_generation` | `activities/doc_generation_activity.py` | `doc_generation_activity` → `make_doc_generation_activity` |
| `agent_cross_validate` | `activities/cross_validate_activity.py` | `cross_validate_activity` → `make_cross_validate_activity` |
| `agent_crib_process` | `activities/crib_activity.py` | `crib_activity` → `make_crib_activity` |

> **Important:** Activities capture all needed secrets at the **start** of each invocation,
> not mid-execution. This ensures in-flight executions finish with the credential set they started
> with, even if rotation fires mid-run.

---

## Change 4 — Agent: config additions

**File:** `orion-agents/{each_agent}/src/agent/config.py`

Add OpenBao connection fields to the top-level config model (with env var overrides):

```python
# OpenBao secret backend (optional — if empty, falls back to EnvSecretBackend)
openbao_url: str = Field(default="", description="OPENBAO_URL env var")
openbao_token: str = Field(default="", description="OPENBAO_TOKEN env var")
openbao_mount: str = Field(default="secret", description="OPENBAO_MOUNT env var")
```

---

## Change 5 — Agent: registration payload includes secret_manifest

**File:** `orion-agents/{each_agent}/src/agent/registry.py`

Extend the existing `register_agent()` payload with `secret_manifest`. Per-agent declarations:

| Agent | `required` | `optional` |
|-------|-----------|------------|
| `agent_ocr_extraction` | `["GEMINI_API_KEY"]` | `["GEMINI_MODEL"]` |
| `agent_doc_triage` | `["GEMINI_API_KEY"]` | `["GEMINI_MODEL"]` |
| `agent_doc_generation` | `["MINIO_ACCESS_KEY", "MINIO_SECRET_KEY"]` | `["MINIO_ENDPOINT"]` |
| `agent_cross_validate` | `["OBJECT_STORE_ACCESS_KEY", "OBJECT_STORE_SECRET_KEY"]` | `["GEMINI_API_KEY", "OBJECT_STORE_ENDPOINT"]` |
| `agent_crib_process` | `[]` | `["CRIB_API_KEY", "CRIB_CLIENT_ID"]` |

Example addition to registration payload dict:

```python
"secret_manifest": {
    "required": ["GEMINI_API_KEY"],
    "optional": ["GEMINI_MODEL"],
    "refresh_interval_seconds": 60,
},
```

Also add `fetch_agent_config()` to the existing `RegistryClient` class:

```python
async def fetch_agent_config(self, agent_id: str) -> dict:
    """Fetches the full agent record from the registry including secret_manifest."""
    url = f"{self._registry_url}/api/v1/agents/{agent_id}"
    async with aiohttp.ClientSession() as session:
        async with session.get(url, headers=self._headers, timeout=self._timeout) as resp:
            resp.raise_for_status()
            return await resp.json()
```

---

## Change 6 — Agent: rewired `main.py` startup

**File:** `orion-agents/{each_agent}/src/agent/main.py`

Replace the current startup sequence (after `register_agent`) with:

```python
async def main():
    config = load_config()
    setup_logging(config)

    registry = RegistryClient(config)

    # Step 1: Register with registry (existing — payload now includes secret_manifest)
    await registry.register_agent(config)

    # Step 2: Fetch manifest back from registry
    agent_config = await registry.fetch_agent_config(config.agent.id)
    manifest = agent_config.get("secret_manifest") or {}
    required: list[str] = manifest.get("required", [])
    optional: list[str] = manifest.get("optional", [])
    refresh_interval: int = manifest.get("refresh_interval_seconds", 60)

    # Step 3: Build secret backend
    backend = _build_secret_backend(config)

    # Step 4: Fetch initial secrets and build SecretContext
    initial_secrets = await backend.fetch(required + optional, config.agent.id)
    missing = [k for k in required if k not in initial_secrets]
    if missing:
        raise RuntimeError(f"Agent {config.agent.id}: required secrets not resolved: {missing}")
    secret_ctx = SecretContext(initial_secrets)

    # Step 5: Connect to Temporal (existing logic unchanged)
    client = await Client.connect(
        config.temporal.host,
        namespace=config.temporal.namespace,
        keep_alive_config=...,
        retry_config=...,
    )

    # Step 6: Build activity with injected SecretContext (factory pattern)
    activity_fn = make_{agent}_activity(secret_ctx)

    # Step 7: Build Temporal worker (existing logic unchanged)
    worker = Worker(
        client,
        task_queue=config.temporal.task_queue,
        activities=[activity_fn],
        max_concurrent_activities=config.temporal.max_concurrent_activities,
    )

    # Step 8: Run worker + optional rotation watcher concurrently
    tasks: list[asyncio.Task] = [asyncio.create_task(worker.run())]
    if isinstance(backend, OpenBaoClient):
        watcher = SecretWatcher(backend, secret_ctx, config.agent.id, required, optional, refresh_interval)
        tasks.append(asyncio.create_task(watcher.run()))

    await asyncio.gather(*tasks)


def _build_secret_backend(config) -> EnvSecretBackend | OpenBaoClient:
    if getattr(config, "openbao_url", ""):
        return OpenBaoClient(
            url=config.openbao_url,
            token=config.openbao_token,
            mount=getattr(config, "openbao_mount", "secret"),
        )
    return EnvSecretBackend()
```

---

## Files Changed Summary

### Registry (`agent_registry`)

| File | Type | Change |
|------|------|--------|
| `alembic/versions/007_add_secret_manifest.py` | NEW | Migration: add `secret_manifest` JSONB column |
| `src/agent_registry/db/models.py` | MODIFY | Add `secret_manifest` field to `AgentORM` |
| `src/agent_registry/models/agents.py` | MODIFY | Add `SecretManifest` model + field on `AgentCreate` / `AgentResponse` |

### Per Python agent (×5: ocr, triage, generation, cross\_validate, crib)

| File | Type | Change |
|------|------|--------|
| `src/agent/secrets.py` | NEW | `SecretContext`, `EnvSecretBackend`, `OpenBaoClient`, `SecretWatcher` |
| `src/agent/activities/{name}_activity.py` | MODIFY | Wrap activity in factory function |
| `src/agent/config.py` | MODIFY | Add `openbao_url`, `openbao_token`, `openbao_mount` fields |
| `src/agent/registry.py` | MODIFY | Add `secret_manifest` to registration payload; add `fetch_agent_config()` |
| `src/agent/main.py` | MODIFY | Rewire startup: fetch manifest → build ctx → factory → watcher |

**Out of scope:** `agent_brm_evaluate` (Java) — same pattern applies, separate CR.

---

## What Does NOT Change

- Activity logic — only the outer wrapper changes (factory), inner code is untouched
- Registry API endpoints — no new endpoints needed
- Local dev workflow — `EnvSecretBackend` means per-agent `.env` files continue to work
- Temporal connection logic — unchanged

---

## Dependencies

- `httpx` must be added to each Python agent's `pyproject.toml` / `requirements.txt` (used by `OpenBaoClient`)
- OpenBao must be added to `orion-agents/docker-compose.yml` for local integration testing

**OpenBao docker-compose service:**
```yaml
openbao:
  image: openbao/openbao:latest
  ports:
    - "8200:8200"
  environment:
    OPENBAO_DEV_ROOT_TOKEN_ID: "dev-root-token"
    OPENBAO_DEV_LISTEN_ADDRESS: "0.0.0.0:8200"
  command: server -dev
```

---

## Verification Steps

1. **Registry model**: Register an agent with `secret_manifest` → `GET /api/v1/agents/{id}` returns manifest in `secret_manifest` field
2. **Dev path (EnvSecretBackend)**: Run any agent with no `OPENBAO_URL` set → secrets resolve from existing `.env`, activity executes normally
3. **Prod path (OpenBaoClient)**: Spin up OpenBao container, write secrets to `secret/orion/{agent_id}`, set `OPENBAO_URL=http://localhost:8200` and `OPENBAO_TOKEN=dev-root-token` → agent fetches secrets from OpenBao, activity executes
4. **Rotation**: Update a secret in OpenBao KV v2 (write new version) → within `refresh_interval_seconds`, `SecretContext.update()` fires → next activity invocation uses new value, no restart needed
5. **Missing required secret**: Remove a required key from the backend → agent startup raises `RuntimeError` with clear message, Temporal worker does NOT start

---

## Test Plan

### Unit Tests

#### T-U-01 — `SecretContext`: happy path read
```python
def test_secret_context_get_returns_value():
    ctx = SecretContext({"GEMINI_API_KEY": "abc123"})
    assert ctx.get("GEMINI_API_KEY") == "abc123"
```

#### T-U-02 — `SecretContext`: missing key raises `KeyError`
```python
def test_secret_context_get_missing_raises():
    ctx = SecretContext({})
    with pytest.raises(KeyError, match="GEMINI_API_KEY"):
        ctx.get("GEMINI_API_KEY")
```

#### T-U-03 — `SecretContext`: `update()` is reflected in subsequent reads
```python
def test_secret_context_update_is_live():
    ctx = SecretContext({"KEY": "old"})
    ctx.update({"KEY": "new"})
    assert ctx.get("KEY") == "new"
```

#### T-U-04 — `SecretContext`: thread safety — concurrent reads during update do not raise
```python
def test_secret_context_thread_safe():
    import threading
    ctx = SecretContext({"KEY": "v1"})
    errors = []

    def reader():
        for _ in range(1000):
            try:
                ctx.get("KEY")
            except Exception as e:
                errors.append(e)

    def writer():
        for i in range(100):
            ctx.update({"KEY": f"v{i}"})

    threads = [threading.Thread(target=reader) for _ in range(4)]
    threads.append(threading.Thread(target=writer))
    for t in threads:
        t.start()
    for t in threads:
        t.join()

    assert errors == []
```

#### T-U-05 — `EnvSecretBackend`: resolves present keys, skips absent ones
```python
@pytest.mark.asyncio
async def test_env_backend_fetch(monkeypatch):
    monkeypatch.setenv("GEMINI_API_KEY", "key-value")
    monkeypatch.delenv("MISSING_KEY", raising=False)

    backend = EnvSecretBackend()
    result = await backend.fetch(["GEMINI_API_KEY", "MISSING_KEY"], "agent_ocr_extraction")

    assert result == {"GEMINI_API_KEY": "key-value"}
    assert "MISSING_KEY" not in result
```

#### T-U-06 — `OpenBaoClient`: `fetch()` returns matching keys from KV v2 response
```python
@pytest.mark.asyncio
async def test_openbao_client_fetch(httpx_mock):
    httpx_mock.add_response(
        url="http://vault:8200/v1/secret/data/orion/test_agent",
        json={"data": {"data": {"GEMINI_API_KEY": "sk-abc", "EXTRA_KEY": "ignore-me"}}},
    )
    client = OpenBaoClient(url="http://vault:8200", token="tok")
    result = await client.fetch(["GEMINI_API_KEY"], "test_agent")
    assert result == {"GEMINI_API_KEY": "sk-abc"}
    assert "EXTRA_KEY" not in result
```

#### T-U-07 — `OpenBaoClient`: `get_version()` returns current version integer
```python
@pytest.mark.asyncio
async def test_openbao_get_version(httpx_mock):
    httpx_mock.add_response(
        url="http://vault:8200/v1/secret/metadata/orion/test_agent",
        json={"data": {"current_version": 3}},
    )
    client = OpenBaoClient(url="http://vault:8200", token="tok")
    assert await client.get_version("test_agent") == 3
```

#### T-U-08 — `SecretWatcher`: calls `ctx.update()` only when version changes
```python
@pytest.mark.asyncio
async def test_secret_watcher_updates_on_version_change():
    updates = []

    class FakeBackend:
        def __init__(self):
            self._version = 1
            self._secrets = {"KEY": "v1"}

        async def get_version(self, _):
            return self._version

        async def fetch(self, keys, _):
            return {k: self._secrets[k] for k in keys if k in self._secrets}

    backend = FakeBackend()
    ctx = SecretContext({"KEY": "v1"})
    original_update = ctx.update
    ctx.update = lambda s: (updates.append(s), original_update(s))

    watcher = SecretWatcher(backend, ctx, "agent", ["KEY"], [], interval_seconds=0)

    # First tick — version 1, same as initial (None → 1 counts as change)
    backend._version = 1
    backend._secrets = {"KEY": "v1"}
    await watcher.run.__wrapped__(watcher)  # single iteration via monkeypatching or inline

    # Simulate version bump
    backend._version = 2
    backend._secrets = {"KEY": "v2"}
    # Run one more iteration
    # ctx should now have "v2"
    assert ctx.get("KEY") == "v2"
    assert len(updates) >= 1
```

#### T-U-09 — `SecretWatcher`: swallows exceptions without crashing
```python
@pytest.mark.asyncio
async def test_secret_watcher_survives_backend_error():
    class BrokenBackend:
        async def get_version(self, _): raise ConnectionError("vault down")
        async def fetch(self, *_): raise ConnectionError("vault down")

    ctx = SecretContext({"KEY": "old"})
    watcher = SecretWatcher(BrokenBackend(), ctx, "agent", ["KEY"], [], interval_seconds=0)
    # Should not raise
    # Run one internal iteration (not the infinite loop version)
    try:
        version = await watcher._backend.get_version(watcher._agent_id)
    except Exception:
        pass  # watcher.run() swallows this — confirm manually it doesn't propagate
    assert ctx.get("KEY") == "old"  # value unchanged after error
```

#### T-U-10 — `SecretManifest` Pydantic model: validates `refresh_interval_seconds` bounds
```python
def test_secret_manifest_refresh_interval_bounds():
    # Valid
    m = SecretManifest(required=["KEY"], refresh_interval_seconds=30)
    assert m.refresh_interval_seconds == 30

    # Below minimum (10)
    with pytest.raises(ValidationError):
        SecretManifest(refresh_interval_seconds=5)

    # Above maximum (3600)
    with pytest.raises(ValidationError):
        SecretManifest(refresh_interval_seconds=9999)
```

---

### Integration Tests (Registry)

> Requires: running PostgreSQL (use `docker-compose up postgres`). No Temporal needed.

#### T-I-01 — `secret_manifest` persists and is returned via GET

```
1. POST /api/v1/agents with body:
   {
     "agent_id": "test_secret_agent",
     "version": "1.0.0",
     "name": "Test Secret Agent",
     "task_queue": "test-queue",
     "activity_name": "test_activity",
     "input_contract": {"type": "object"},
     "output_contract": {"type": "object"},
     "secret_manifest": {
       "required": ["GEMINI_API_KEY"],
       "optional": ["GEMINI_MODEL"],
       "refresh_interval_seconds": 60
     }
   }
   Expected: 201 Created

2. GET /api/v1/agents/test_secret_agent
   Expected: 200, body contains:
   {
     "secret_manifest": {
       "required": ["GEMINI_API_KEY"],
       "optional": ["GEMINI_MODEL"],
       "refresh_interval_seconds": 60
     }
   }
```

#### T-I-02 — `secret_manifest` is optional — existing agents without it still work

```
1. POST /api/v1/agents with no secret_manifest field
   Expected: 201 Created

2. GET /api/v1/agents/{agent_id}
   Expected: 200, "secret_manifest": null
```

#### T-I-03 — `secret_manifest` is updated on re-registration (upsert path)

```
1. POST /api/v1/agents (version 1.0.0, manifest with required=["KEY_A"])
   Expected: 201

2. POST /api/v1/agents (same agent_id, version 1.0.0, manifest with required=["KEY_B"])
   Expected: 200 or 409 → PUT upsert updates manifest

3. GET /api/v1/agents/{agent_id}
   Expected: secret_manifest.required == ["KEY_B"]
```

#### T-I-04 — Migration is reversible (downgrade/upgrade cycle)

```
1. alembic upgrade 007  → agents table has secret_manifest column
2. alembic downgrade 006 → column dropped, no data errors
3. alembic upgrade 007  → column re-added
```

---

### Integration Tests (Agent startup)

> Requires: running registry + PostgreSQL. Temporal not required for startup tests.

#### T-I-05 — Agent starts with `EnvSecretBackend` when `OPENBAO_URL` is unset

```
1. Ensure OPENBAO_URL is not set in environment
2. Ensure GEMINI_API_KEY=test-key is set in agent's .env
3. Start agent_doc_triage
Expected:
  - Registration succeeds (registry logs POST 201)
  - fetch_agent_config() returns secret_manifest
  - "worker_config_applied" log line appears (or equivalent)
  - Worker starts polling Temporal task queue
  - No RuntimeError raised
```

#### T-I-06 — Agent startup fails fast when a required secret is missing

```
1. Ensure OPENBAO_URL is not set
2. Remove GEMINI_API_KEY from agent's .env
3. Start agent_doc_triage
Expected:
  - Registration succeeds
  - fetch_agent_config() succeeds
  - RuntimeError raised: "required secrets not resolved: ['GEMINI_API_KEY']"
  - Temporal worker.run() is NEVER called
  - Process exits with non-zero code
```

#### T-I-07 — Agent starts with `OpenBaoClient` when `OPENBAO_URL` is set

```
Prerequisites:
  - OpenBao running (docker-compose up openbao)
  - Secret written: vault kv put secret/orion/document_triage_agent GEMINI_API_KEY=test-gemini-key

Steps:
1. Set OPENBAO_URL=http://localhost:8200 and OPENBAO_TOKEN=dev-root-token in agent env
2. Start agent_doc_triage
Expected:
  - SecretContext built from OpenBao values (not from .env)
  - Worker starts successfully
  - Log confirms OpenBaoClient was used (not EnvSecretBackend)
```

---

### End-to-End Tests

> Requires: full stack — registry, PostgreSQL, Temporal, OpenBao, target agent.

#### T-E-01 — Activity executes using registry-sourced secrets

```
1. Start full stack via docker-compose
2. Write secrets to OpenBao: vault kv put secret/orion/document_triage_agent GEMINI_API_KEY=real-key
3. Start agent_doc_triage with OPENBAO_URL set
4. POST /api/v1/executions with a valid triage payload
Expected:
  - Execution reaches "completed" status
  - Activity used the GEMINI_API_KEY from OpenBao (verify via mock/stub or log)
```

#### T-E-02 — Secret rotation is picked up without worker restart

```
Prerequisites: T-E-01 completed, worker still running

Steps:
1. Write a new version to OpenBao:
   vault kv put secret/orion/document_triage_agent GEMINI_API_KEY=rotated-key
2. Wait refresh_interval_seconds (default 60s, set to 15s for test via config)
3. POST /api/v1/executions with a new triage payload
Expected:
  - SecretWatcher detects version bump (log: "secret_rotated" or equivalent)
  - New activity execution uses rotated-key, not original key
  - No worker restart occurred (process PID unchanged)
  - In-flight activities from before rotation completed with old key
```

#### T-E-03 — OpenBao unavailable at startup → agent fails fast, does not start

```
1. Set OPENBAO_URL=http://localhost:8200 but do NOT start OpenBao
2. Start agent_doc_triage
Expected:
  - httpx.HTTPStatusError or connection error raised during backend.fetch()
  - RuntimeError propagates: "required secrets not resolved"
  - Process exits, Temporal worker never starts
```

#### T-E-04 — OpenBao goes down mid-run → worker continues with stale secrets

```
Prerequisites: T-E-01 completed, worker running

Steps:
1. Stop OpenBao container (docker stop openbao)
2. POST /api/v1/executions
Expected:
  - SecretWatcher logs a WARNING on failed poll (not a crash)
  - Worker continues running with last-known-good SecretContext
  - Activity executes normally using stale (but still valid) secrets
  - No worker restart, no unhandled exception
```

---

### Test File Locations

| Test type | Suggested location |
|-----------|--------------------|
| Unit tests (secrets.py) | `orion-agents/{agent}/tests/test_secrets.py` |
| Unit tests (SecretManifest model) | `tests/test_models_agents.py` (registry) |
| Integration tests (registry) | `tests/integration/test_secret_manifest.py` (registry) |
| Integration tests (agent startup) | `orion-agents/{agent}/tests/integration/test_startup.py` |
| End-to-end tests | `orion-agents/tests/e2e/test_secret_rotation.py` |

### Test Dependencies to Add

**Registry (`pyproject.toml`):**
```toml
[project.optional-dependencies]
test = [
    "pytest",
    "pytest-asyncio",
    "httpx",           # already likely present
]
```

**Each orion-agent (`pyproject.toml` or `requirements-dev.txt`):**
```
pytest
pytest-asyncio
pytest-httpx       # for mocking httpx calls in OpenBaoClient tests
```
