---
title: OpenBao
date_added: 2026-05-14
tags: [secrets-management, security, devops, openbao, vault, hashicorp, pki, encryption, identity]
status: draft
source_paper: ["OpenBao Official Documentation (openbao.org/docs)", "OpenBao GitHub Project (github.com/openbao/openbao)", "GitLab Secrets Manager ADR-007: Use OpenBao", "Shamir, A. (1979). How to Share a Secret. CACM 22(11)"]
importance: high
---

## Summary

OpenBao is an open-source, community-driven secrets management system stewarded by the Linux Foundation's OpenSSF, forked from HashiCorp Vault at the point where Vault's license shifted from MPL 2.0 to BUSL in August 2023. It provides a centralised, encrypted, identity-aware service for storing, generating, and distributing sensitive material — static key-value secrets, dynamic database/cloud credentials, X.509 certificates via an internal CA, SSH credentials, and encryption-as-a-service — while enforcing fine-grained access policies and emitting an append-only audit trail of every operation. Its API and data model are wire-compatible with HashiCorp Vault, so existing Vault client libraries and tooling work largely unchanged; the CLI is renamed `bao` and environment variables use a `BAO_*` prefix. The defining design choice is that secrets are decoupled from long-lived static credentials wherever possible — applications authenticate as identities, receive short-lived leased credentials, and the system revokes them automatically at the upstream source when the lease expires.

## Key Ideas

- **The barrier model**: All persisted state sits below a cryptographic barrier encrypted with an internal encryption key. The encryption key is itself encrypted by a root key that is **never written to disk** — it is reconstructed at startup via [[Shamir's Secret Sharing]] (the unseal flow) or unwrapped by an external KMS (auto-unseal). A stolen storage backend yields only ciphertext.
- **Dynamic > static secrets**: Engines like `database`, `aws`, `pki`, `ssh`, and `kubernetes` generate fresh credentials per request, tied to a lease. When the lease expires, OpenBao tells the upstream system to revoke the credential. This converts "leaked credential" from incident to non-event.
- **Identity-aware access, not shared tokens**: Auth methods (`userpass`, `approle`, `kubernetes`, `jwt/oidc`, cloud IAM, TLS cert, LDAP) issue a token bound to a policy set. The same human or workload can have multiple auth aliases that resolve to one entity in the [[Identity Engine]].
- **Path-and-capability ACL**: Every operation maps to a path (`secret/data/app/prod`, `pki/issue/web`, `auth/userpass/login/alice`); policies declare `read|create|update|delete|list|patch|sudo|deny` capabilities per path. Explicit `deny` always wins.
- **Leases as a control plane**: Every dynamic secret carries a `lease_id` + TTL. Operators can renew, revoke individually, or revoke whole subtrees during incident response (`bao lease revoke -prefix database/creds/readonly`).
- **Encryption as a service ([[Transit Engine]])**: Apps send plaintext, receive ciphertext, and never hold the key. Key rotation becomes a one-line operation; old ciphertexts remain decryptable until rewrapped.
- **Audit is mandatory and tamper-evident**: Append-only audit devices (file, syslog, socket) log every request and response with secrets HMAC-hashed. If *all* audit sinks fail to write, OpenBao fails the request — auditing cannot be silently bypassed.
- **OpenBao ≠ Vault, but mostly**: Same data model, same API paths, same HCL policy language. Differences: `bao`/`vault` binary names, `BAO_*`/`VAULT_*` env vars, MPL 2.0 vs BUSL license, vendor-neutral governance vs single-vendor.

## How It Connects

- [[Shamir's Secret Sharing]] — the (k, n) threshold scheme underlying the unseal flow
- [[PKI and X.509]] — what the `pki` engine issues and revokes
- [[Public Key Cryptography]] — foundation for Transit signing, PKI, and TLS listeners
- [[Symmetric Encryption (AES-GCM)]] — what the barrier uses to encrypt storage
- [[Kubernetes Secrets]] — what OpenBao replaces / augments in Kubernetes-native workloads
- [[Zero Trust Architecture]] — OpenBao operationalises "never trust, always verify" for credentials
- [[Identity and Access Management (IAM)]] — OpenBao is the credential-issuing counterpart to IAM
- [[HashiCorp Vault]] — the upstream project this was forked from
- [[Software Licensing (MPL vs BUSL)]] — the licensing change that motivated the fork
- [[Raft Consensus]] — the integrated storage backend (`raft`) for HA deployments
- [[Twelve-Factor App]] — vaults solve the "config in environment" anti-pattern at scale

## Research Gaps

- **Quantitative incident-reduction evidence**: How much does adopting dynamic secrets actually reduce breach blast radius in production environments? Public, controlled studies are scarce.
- **Performance ceiling under high cardinality**: With many [[Namespaces]] (e.g. one per project, as in GitLab's deployment) and PostgreSQL storage, what is the practical request-per-second ceiling? Vendor benchmarks exist but independent ones are rare.
- **Post-quantum readiness**: The barrier is AES-GCM (symmetric, considered safe under Grover) but Transit/PKI offer RSA and ECDSA. What is a clean migration path to PQC primitives, and when does that become urgent?
- **Lease-storm dynamics**: When thousands of short-TTL leases all renew or revoke simultaneously, what are the failure modes? Particularly for the `database` engine where revocation calls hit the upstream DB.
- **Formal verification of the ACL evaluator**: Are there subtle path-templating cases where policy evaluation behaves counter to operator intuition (`+`, `*`, glob-vs-prefix semantics)?
- **Drift from upstream**: As OpenBao and Vault diverge, what is the long-term compatibility contract for clients? Today they are wire-compatible, but for how long?

## Quotes Worth Keeping

> "OpenBao has built-in support for secret revocation. OpenBao can revoke not only single secrets, but a tree of secrets, for example all secrets read by a specific user, or all secrets of a particular type." — OpenBao project description

> "All secrets in OpenBao have a lease associated with them. At the end of the lease, OpenBao will automatically revoke that secret." — OpenBao Documentation

> "Vault does not store the generated root key. Without at least 3 keys to reconstruct the root key, Vault will remain permanently sealed!" — OpenBao init output (an operationally important warning, inherited from Vault)

> "How to share a secret: divide data D into n pieces D_1, ..., D_n in such a way that (1) knowledge of any k or more D_i pieces makes D easily computable; (2) knowledge of any k − 1 or fewer D_i pieces leaves D completely undetermined." — Shamir (1979), the foundation of the unseal mechanism

---

## Reference: Architecture

```
                       ┌─────────────────────────────────────────┐
                       │                Clients                  │
                       │  (apps, humans, CI/CD, K8s pods, etc.)  │
                       └──────────────────┬──────────────────────┘
                                          │ HTTPS (token in header)
                                          ▼
              ┌───────────────────────────────────────────────────────┐
              │                     OpenBao Server                    │
              │   ┌──────────────┐   ┌──────────────────────────┐     │
              │   │  Listeners   │──▶│         Core             │     │
              │   │ (HTTP / TLS) │   │  (router, ACL, leasing)  │     │
              │   └──────────────┘   └─────────────┬────────────┘     │
              │                                    │                  │
              │   ┌──────────────────────────────────────────────┐    │
              │   │             Auth Methods (login)             │    │
              │   │  userpass | approle | kubernetes | jwt | ... │    │
              │   └──────────────────────────────────────────────┘    │
              │   ┌──────────────────────────────────────────────┐    │
              │   │             Secrets Engines                  │    │
              │   │  kv-v2 | pki | transit | database | ssh |... │    │
              │   └──────────────────────────────────────────────┘    │
              │   ┌──────────────────────────────────────────────┐    │
              │   │           Audit Devices (append-only)        │    │
              │   └──────────────────────────────────────────────┘    │
              │   ╔══════════════════════════════════════════════╗    │
              │   ║       Barrier (AES-GCM encryption)           ║    │
              │   ╚══════════════════════════════════════════════╝    │
              │                       │                               │
              │                       ▼                               │
              │   ┌──────────────────────────────────────────────┐    │
              │   │           Storage Backend                    │    │
              │   │   file | postgres | raft | inmem | ...       │    │
              │   └──────────────────────────────────────────────┘    │
              └───────────────────────────────────────────────────────┘
```

The **Core** routes every request through (a) authentication resolution → (b) ACL policy evaluation → (c) the target secrets engine → (d) lease registration → (e) audit emission. The **Barrier** is the cryptographic boundary: anything written below is encrypted; the storage backend itself can be untrusted infrastructure.

---

## Reference: Secrets Engines

| Engine | Purpose | Static / Dynamic |
|---|---|---|
| `kv-v2` (and `kv-v1`) | Versioned key-value store | Static |
| `database` | Per-request DB credentials (Postgres, MySQL, MSSQL, Mongo, …) | **Dynamic** |
| `pki` | Issue X.509 certs; act as a CA; ACME (RFC 8555) support | **Dynamic** |
| `transit` | Encrypt / decrypt / sign / HMAC without storing the data | N/A |
| `ssh` | Signed SSH client certs; one-time SSH passwords | **Dynamic** |
| `aws` / `azure` / `gcp` | Short-lived cloud IAM credentials | **Dynamic** |
| `kubernetes` | ServiceAccount tokens on demand | **Dynamic** |
| `totp` | RFC 6238 TOTP codes | Generated |
| `cubbyhole` | Per-token scratch space; dies with the token | Static, token-scoped |
| `identity` | Entities, groups, aliases | Internal |

**Static vs dynamic** is the single most important distinction. Prefer dynamic engines whenever the upstream system supports them, because the upper bound on credential lifetime becomes the lease TTL rather than "until someone remembers to rotate".

---

## Reference: Authentication Methods

| Method | Used for |
|---|---|
| `token` | Always-on; direct token presentation |
| `userpass` | Username/password (humans, dev/test) |
| `approle` | Role ID + Secret ID — the standard machine auth |
| `kubernetes` | Pod authenticates via its ServiceAccount JWT |
| `jwt` / `oidc` | OIDC SSO (Okta, Google, Entra) and CI JWTs (GitHub Actions, GitLab) |
| `ldap` | LDAP / Active Directory |
| `cert` | TLS client certificate |
| `aws` / `azure` / `gcp` | Workload uses cloud-instance identity — no static secret |
| `radius` | RADIUS |

The login flow returns a token bound to one or more policies, with a TTL and max-TTL. Tokens may be **service** (tracked, renewable, revocable — the default), **batch** (stateless, ultra-light, non-renewable), or **periodic** (always renewable to the same TTL — appropriate for long-running services).

---

## Reference: Policies (ACL)

Policies are HCL (or JSON). Capabilities are evaluated per-path; the most-specific path wins, and explicit `deny` overrides any `allow`.

```hcl
path "secret/data/app/prod/*" {
  capabilities = ["read", "list"]
}

path "secret/data/app/prod/restricted/*" {
  capabilities = ["deny"]
}

path "database/creds/readonly" {
  capabilities = ["read"]
}
```

Capabilities: `create`, `read`, `update`, `delete`, `list`, `patch`, `sudo`, `deny`.

**KV v2 path quirk**: although the CLI lets you write `secret/app/db`, the underlying API path is `secret/data/app/db` for the secret itself, `secret/metadata/app/db` for metadata, `secret/delete/...`, `secret/destroy/...`. Policy paths must use these real paths, which is the single most common source of "permission denied" surprises.

---

## Reference: Tokens & Leases

- Every token has TTL, explicit max-TTL, policies, accessor, parent. Renewal extends TTL up to max-TTL.
- **Accessors** are handles that allow reference to a token without exposing its value — safe for logs and metrics.
- **Leases** are issued for dynamic secrets. The lease_id is the unit of revocation: `bao lease renew`, `bao lease revoke`, `bao lease revoke -prefix <mount>/...`.
- Token TTLs and lease TTLs are independent: a 24-hour token can mint dozens of 5-minute DB leases.

---

## Reference: Seal / Unseal

After process start, OpenBao is **sealed** — it has ciphertext but cannot read it. Unsealing reconstructs the root key, decrypts the encryption key, and opens the barrier.

- **Shamir (default)**: at `bao operator init -key-shares=N -key-threshold=K`, the root key is split into N shares; any K reconstruct it. Each share is held by a different operator. No single human can unseal alone.
- **Auto-unseal**: a cloud KMS, HSM (PKCS#11), or transit instance wraps the root key. The barrier opens automatically on startup, and Shamir shares become *recovery keys* for break-glass.
- **Re-seal**: `bao operator seal` is the panic button — refuses all operations except `unseal`, `status`, `init`. Useful during an active intrusion.

---

## Reference: Storage Backends

| Backend | HA? | Notes |
|---|---|---|
| `inmem` | No | Dev / test only |
| `file` | No | Local disk; fine for single-node and edge |
| `raft` (integrated) | **Yes** | Built-in Raft — no external deps; recommended default for self-hosted HA |
| `postgresql` | Yes (with HA) | Operationally familiar; used by GitLab Secrets Manager |
| `consul` | Yes | Legacy from the Vault era |
| `s3` / `gcs` / `azure` | Limited | Object storage; not HA |

---

## Reference: Audit Devices

Append-only, mandatory in production:

```bash
bao audit enable file file_path=/var/log/openbao/audit.log
bao audit enable syslog tag=openbao
bao audit enable socket address=10.0.0.5:9090 socket_type=tcp
```

Configure **at least two** audit sinks — if all of them fail to write, requests fail closed.

---

## Reference: Comparison with Other Secret Managers

| Tool | Type | Strengths | Weaknesses |
|---|---|---|---|
| **OpenBao** | Self-hosted, open source (MPL 2.0) | Full feature parity with Vault, dynamic secrets, Transit, vendor-neutral | Operational burden |
| HashiCorp Vault | Self-hosted, BUSL | Mature ecosystem | License restrictions; paid enterprise tier |
| AWS Secrets Manager | Managed (AWS) | Native IAM, rotation Lambdas | AWS-only, per-secret cost, fewer dynamic engines |
| AWS SSM Parameter Store | Managed (AWS) | Free tier, simple | Not a real vault — no leases, weaker model |
| Azure Key Vault | Managed (Azure) | Entra integration, HSM-backed | Azure-only |
| GCP Secret Manager | Managed (GCP) | Versioned KV, IAM-native | GCP-only, mostly KV |
| Doppler / Infisical / 1Password Secrets Automation | SaaS | DX, UI | SaaS lock-in, shallower than Vault model |
| Sealed Secrets / SOPS | Encrypt-at-rest | Git-friendly | No identity, no dynamic secrets, no audit |

---

## End-to-End Lab

Uses Docker; runs on a single machine; tear-down is one command. Estimated 60–90 minutes. All commands below assume `tls_disable=true` for clarity — **do not** copy this into production.

### Prerequisites

- Docker
- `bao` CLI on host ([install guide](https://openbao.org/docs/install/))
- ~ 2 GB RAM free

### Step 0 — Workspace

```bash
mkdir -p ~/openbao-lab && cd ~/openbao-lab
```

### Step 1 — Dev mode tour (5 min)

In-memory, auto-unsealed, fixed root token. Never for real data.

```bash
docker run -d --name bao-dev \
  --cap-add=IPC_LOCK \
  -p 8200:8200 \
  -e BAO_DEV_ROOT_TOKEN_ID=root \
  -e BAO_DEV_LISTEN_ADDRESS=0.0.0.0:8200 \
  openbao/openbao:latest server -dev

export BAO_ADDR=http://127.0.0.1:8200
export BAO_TOKEN=root
bao status

bao kv put -mount=secret hello/world greeting="hi" answer=42
bao kv get -mount=secret hello/world

# UI: http://127.0.0.1:8200/ui  (login with "root")

docker rm -f bao-dev
```

### Step 2 — Production-ish server with file storage

```bash
mkdir -p ~/openbao-lab/{config,file,logs}
cat > ~/openbao-lab/config/openbao.hcl <<'EOF'
ui = true
storage "file"  { path = "/openbao/file" }
listener "tcp"  { address = "0.0.0.0:8200"  tls_disable = "true" }
api_addr      = "http://127.0.0.1:8200"
cluster_addr  = "http://127.0.0.1:8201"
disable_mlock = true
EOF

docker run -d --name bao \
  --cap-add=IPC_LOCK \
  -p 8200:8200 \
  -v ~/openbao-lab/config:/openbao/config \
  -v ~/openbao-lab/file:/openbao/file \
  -v ~/openbao-lab/logs:/openbao/logs \
  openbao/openbao:latest server

export BAO_ADDR=http://127.0.0.1:8200
unset BAO_TOKEN
bao status                                            # uninitialized, sealed

bao operator init -key-shares=5 -key-threshold=3 \
  > ~/openbao-lab/init.txt
cat ~/openbao-lab/init.txt                            # SAVE THESE

bao operator unseal <Unseal Key 1>
bao operator unseal <Unseal Key 2>
bao operator unseal <Unseal Key 3>
export BAO_TOKEN=<Initial Root Token>
bao token lookup
```

Losing all unseal keys + root token with `file` storage = your data is gone forever. This is by design (see [[Shamir's Secret Sharing]]).

### Step 3 — Audit logging (always do this first)

```bash
bao audit enable file file_path=/openbao/logs/audit.log
tail -f ~/openbao-lab/logs/audit.log    # in another shell
```

Every subsequent request appears as JSON; secrets are HMAC-hashed.

### Step 4 — KV v2 with versioning

```bash
bao secrets enable -path=secret kv-v2

bao kv put     -mount=secret app/prod/db username=appuser password=p1
bao kv put     -mount=secret app/prod/db username=appuser password=p2
bao kv put     -mount=secret app/prod/db username=appuser password=p3
bao kv get     -mount=secret app/prod/db                # v3
bao kv get     -mount=secret -version=1 app/prod/db
bao kv delete  -mount=secret -versions=2 app/prod/db    # soft delete
bao kv undelete -mount=secret -versions=2 app/prod/db
bao kv destroy -mount=secret -versions=1 app/prod/db    # permanent
```

### Step 5 — Policies + userpass auth

```bash
cat > app-reader.hcl <<'EOF'
path "secret/data/app/prod/*"      { capabilities = ["read"] }
path "secret/metadata/app/prod/*"  { capabilities = ["read", "list"] }
EOF
bao policy write app-reader app-reader.hcl

bao auth enable userpass
bao write auth/userpass/users/alice password="alice-pw" policies="app-reader"

# In a fresh shell:
unset BAO_TOKEN
bao login -method=userpass username=alice
bao kv get  -mount=secret app/prod/db    # ✅
bao kv put  -mount=secret app/prod/db x=y   # ❌ permission denied
bao kv get  -mount=secret app/dev/db     # ❌ path mismatch
```

### Step 6 — Dynamic database secrets (the killer feature)

```bash
docker network create baolab 2>/dev/null || true
docker network connect baolab bao 2>/dev/null || true

docker run -d --name pg --network baolab \
  -e POSTGRES_PASSWORD=rootpass -e POSTGRES_DB=appdb \
  -p 5432:5432 postgres:16

bao secrets enable database

bao write database/config/appdb \
  plugin_name=postgresql-database-plugin \
  allowed_roles="readonly" \
  connection_url="postgresql://{{username}}:{{password}}@pg:5432/appdb?sslmode=disable" \
  username="postgres" password="rootpass"

bao write database/roles/readonly \
  db_name=appdb \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; \
    GRANT CONNECT ON DATABASE appdb TO \"{{name}}\"; \
    GRANT USAGE ON SCHEMA public TO \"{{name}}\"; \
    GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
  default_ttl="2m" max_ttl="10m"

bao read database/creds/readonly
docker exec -it pg psql -U postgres -d appdb -c "\du"    # see the auto-user
bao lease revoke database/creds/readonly/<lease-id>
docker exec -it pg psql -U postgres -d appdb -c "\du"    # gone
```

### Step 7 — Transit (encryption-as-a-service)

```bash
bao secrets enable transit
bao write -f transit/keys/customer-pii

CT=$(bao write -field=ciphertext transit/encrypt/customer-pii \
       plaintext=$(base64 <<< "Kaveendran SSN 123-45-6789"))
bao write -field=plaintext transit/decrypt/customer-pii ciphertext="$CT" | base64 --decode

bao write -f transit/keys/customer-pii/rotate
bao write transit/rewrap/customer-pii ciphertext="$CT"
```

App code never sees the key. Compromising the app cannot leak the key. Rotation is one line.

### Step 8 — PKI (be your own CA)

```bash
bao secrets enable pki
bao secrets tune -max-lease-ttl=87600h pki

bao write -field=certificate pki/root/generate/internal \
  common_name="lab.example.com" ttl=87600h > ca.crt

bao write pki/config/urls \
  issuing_certificates="http://127.0.0.1:8200/v1/pki/ca" \
  crl_distribution_points="http://127.0.0.1:8200/v1/pki/crl"

bao write pki/roles/lab-server \
  allowed_domains="lab.example.com" allow_subdomains=true max_ttl="72h"

bao write pki/issue/lab-server common_name="api.lab.example.com" ttl="24h"
```

### Step 9 — AppRole (machine auth) + response wrapping

```bash
bao auth enable approle
bao write auth/approle/role/ci-deployer \
  token_policies="app-reader" \
  token_ttl=20m token_max_ttl=1h \
  secret_id_ttl=10m secret_id_num_uses=5

ROLE_ID=$(bao read   -field=role_id   auth/approle/role/ci-deployer/role-id)
SECRET_ID=$(bao write -field=secret_id -f auth/approle/role/ci-deployer/secret-id)
bao write auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"

# Response wrapping — safe single-use handoff:
WRAP=$(bao write -field=wrapping_token -wrap-ttl=5m -f \
        auth/approle/role/ci-deployer/secret-id)
BAO_TOKEN="$WRAP" bao unwrap
```

### Step 10 — Lease management & bulk revocation

```bash
bao list sys/leases/lookup/database/creds/readonly/
bao lease renew  <lease_id>
bao lease revoke <lease_id>
bao lease revoke -prefix database/creds/readonly         # nuke ALL of them
```

### Step 11 — Incident drill: seal the vault

```bash
bao operator seal
bao status                                                # Sealed true
bao operator unseal <share1>
bao operator unseal <share2>
bao operator unseal <share3>
```

### Step 12 — Cleanup

```bash
docker rm -f bao pg
docker network rm baolab
rm -rf ~/openbao-lab
```

### What this lab covers

Dev vs production mode · Shamir init/unseal · audit · KV-v2 versioning · userpass + policies · **dynamic Postgres credentials with auto-revocation** · Transit encryption-as-a-service · PKI own-CA · AppRole + response wrapping · lease ops · emergency seal.

---

## Production Best Practices

1. **TLS everywhere.** Never `tls_disable=true`. Either CA-issued or self-issued from the `pki` engine.
2. **Use `raft` integrated storage** with 3 (preferably 5) nodes for HA — see [[Raft Consensus]].
3. **Auto-unseal with cloud KMS / HSM.** Manual Shamir unseal at every restart does not scale.
4. **Revoke the initial root token after bootstrap.** Use `sys/generate-root` for break-glass.
5. **At least two audit devices.** If audit fails, requests fail — redundancy matters.
6. **Telemetry**: ship Prometheus metrics; alert on sealed status, audit failures, lease counts, token TTL distributions.
7. **Backups**: `bao operator raft snapshot save` regularly; rehearse `restore`.
8. **Disable swap** or use encrypted swap. Keep `mlock` enabled in production (drop `disable_mlock`).
9. **Run as a dedicated unprivileged user** under a hardened systemd unit or non-root container.
10. **Network isolation**: OpenBao must not be reachable from the public internet.
11. **Identity-based auth**, never long-lived shared tokens. Prefer `kubernetes`, cloud IAM, OIDC.
12. **Prefer dynamic over static** wherever the engine exists.
13. **Short default TTLs.** A 7-day token is a liability, not a convenience.
14. **Policies as code.** Manage via OpenTofu/Terraform, code-reviewed.
15. **Document break-glass + rehearse quorum unseal.** 3 AM is not the time to learn it.

---

## Glossary

- **Barrier** — the cryptographic boundary; everything below is AES-GCM encrypted.
- **Lease** — `{lease_id, TTL}` tuple attached to a dynamic secret.
- **Mount** — path at which a secrets engine or auth method is attached.
- **Path** — URL-style identifier for every resource (`secret/data/...`, `auth/...`).
- **Policy** — HCL document mapping paths to capabilities.
- **Quorum** — minimum unseal shares needed (the *K* in Shamir's *K-of-N*).
- **Rekey** — regenerate fresh unseal shares (e.g. operator turnover).
- **Response wrapping** — single-use, short-TTL token wrapping a secret for safe handoff.
- **Root key** — encrypts the encryption key; never persisted in plain text.
- **Root token** — bootstrap superuser token; revoke after initial setup.
- **Seal / Unseal** — locked vs operational state.
- **Secrets engine** — plugin that stores or generates secrets.
- **TTL** — time-to-live for a token or lease.

---

## Self-test Checklist

- [ ] I can explain *why* a secret vault exists in one paragraph without using the word "vault".
- [ ] I can draw the architecture diagram from memory.
- [ ] I can explain seal/unseal and [[Shamir's Secret Sharing]] without notes.
- [ ] I can list ≥ 5 secrets engines and what each one does.
- [ ] I can list ≥ 5 auth methods and where each is appropriate.
- [ ] I can give one concrete example each of static and dynamic secrets.
- [ ] I can write a policy that grants read on `secret/app/prod/*` and nothing else (including the correct `data/` and `metadata/` paths).
- [ ] I can explain leases, renewal, accessors, and prefix revocation.
- [ ] I can explain why the [[Transit Engine]] is more secure than the app holding its own key.
- [ ] I can complete the lab without consulting the steps.

---

## Further Reading

- OpenBao docs — <https://openbao.org/docs/>
- OpenBao GitHub — <https://github.com/openbao/openbao>
- Developer quick start — <https://openbao.org/docs/get-started/developer-qs/>
- KV v2 secrets engine — <https://openbao.org/docs/secrets/kv/kv-v2/>
- OpenSSF project page — <https://openssf.org/projects/openbao/>
- GitLab Secrets Manager ADR-007 — <https://handbook.gitlab.com/handbook/engineering/architecture/design-documents/secret_manager/decisions/007_openbao/>
- Shamir, A. (1979) *How to Share a Secret*, CACM 22(11): 612–613
