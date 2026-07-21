# Zero Trust Architecture

> **The perimeter model assumption:** "If you're inside the network, you can be trusted." This assumption is wrong. Breaches happen from inside (insider threats), laterally (an attacker who compromised one machine pivots to others), and through VPN (VPN = trust everything the VPN user accesses). Zero Trust replaces this assumption with: **verify everything, trust nothing, always.**

---

## Why the Perimeter Failed

### The Moat Model

```
Internet (untrusted)
        │
    ┌───▼────────────────────────────────────────────┐
    │  FIREWALL / VPN                                │
    │         ↓                                      │
    │  ┌──── Inside Network (trusted) ─────────────┐ │
    │  │  App Server ←──────────────────────────── │ │
    │  │  DB Server  (no auth between them)        │ │
    │  │  Admin Box  (all services trust each other│ │
    │  └───────────────────────────────────────────┘ │
    └────────────────────────────────────────────────┘
```

**Failure modes:**
1. **Insider threat:** Malicious employee inside the perimeter has implicit trust to all internal services
2. **Lateral movement:** Attacker compromises one server → pivots to all others (no internal authentication)
3. **VPN sprawl:** Remote workers get full network access — a compromised VPN credential = full inside access
4. **Cloud:** No meaningful perimeter — services are in AWS/Azure/GCP across multiple regions and accounts
5. **SaaS:** Your data is in external systems — there is no "inside" that contains it

### The Breach Assumption

Zero Trust treats every breach as inevitable and designs for it:
- Assume the attacker is already inside your network
- Design so a single compromised machine cannot access everything
- Every lateral move requires fresh authentication and authorization

---

## Zero Trust Principles

**1. Never trust, always verify**
Every request — whether from a public user, an internal service, or a trusted partner — must be authenticated and authorized. Network location grants no implicit trust. Being "on the VPN" grants nothing.

**2. Least privilege access**
- Minimum permissions required for the task
- Just-in-time access: permissions granted when needed, revoked when done
- Just-enough access: no standing admin privileges — escalate for specific tasks
- Scope access tokens: each service gets tokens scoped only to what it needs

**3. Assume breach**
- Segment everything — breach containment by design
- End-to-end encryption for all traffic (even internal)
- Comprehensive audit logging: every access decision recorded
- Automated response: detect anomalies, revoke access automatically

**4. Verify explicitly**
Use all available signals for every access decision:
- Identity: who is making the request? (JWT from Keycloak)
- Device: is the device compliant? (certificate, MDM attestation)
- Location: is the IP/ASN expected? (risk scoring)
- Behavior: is this a normal access pattern? (UEBA)
- Time: is this within normal working hours?

---

## BeyondCorp — Google's Zero Trust Model

Google published BeyondCorp in 2011. After the Aurora breach (2010), they replaced VPN-based access with a Zero Trust model.

**Key insight:** Employees work from untrusted networks (cafes, airports, home) constantly. Access should be based on identity + device state, not network location.

**BeyondCorp architecture:**

```
Employee (anywhere)
      │
      ▼
Access Proxy (publicly accessible)
  │ Checks:
  │   1. Is this user authenticated? (identity)
  │   2. Is their device enrolled and compliant? (device cert)
  │   3. Are they authorized for this resource? (ACL)
  │
  ├── YES → Forward request to internal service
  └── NO  → Reject (403) or redirect to auth
```

No VPN. The access proxy is the single enforcement point. Internal services are not exposed to the internet — all traffic goes through the proxy.

**Device enrollment:**
- Every corporate device is enrolled in an inventory
- Device gets a certificate from a corporate CA (Managed PKI)
- BeyondCorp checks: Is this device in inventory? Is its OS patched? Is disk encrypted? Is antivirus running?
- Device posture score determines what the employee can access

---

## Zero Trust Architecture Components

### Identity Provider (Keycloak)

Keycloak authenticates users and issues JWTs. In ZT:
- Short token lifetime (5-15 min) forces frequent re-verification
- Device posture can be pushed as a claim (MDM integration)
- Continuous Access Evaluation (CAE) pushes revocation events in real-time

### Policy Decision Point (PDP)

Evaluates access requests against policies using all context signals. Options:
- **Keycloak Authorization Services**: good for Keycloak-native stacks
- **OPA (Open Policy Agent)**: language-agnostic, policies as code, CNCF project
- **Custom middleware**: for simple rule sets

### Policy Enforcement Point (PEP)

Enforces the PDP decision. In your stack:
- API Gateway (Kong, NGINX, Envoy) — macro-level enforcement
- Service mesh sidecar (Istio/Envoy) — micro-level, per-pod enforcement
- FastAPI middleware — application-level enforcement

### Policy Information Point (PIP)

Provides contextual attributes that policies evaluate:
- User attributes from Keycloak (roles, IRB status, institution)
- Device posture from MDM (Jamf, Intune)
- Threat intelligence (IP reputation, known bad ASNs)
- Environmental data (time, location)

---

## mTLS — Mutual TLS for Service Identity

Regular TLS: server proves its identity to the client (certificate).
mTLS: both server and client present certificates — bidirectional authentication.

```
Service A → Service B:
  TLS handshake:
    Server (B): presents certificate signed by corporate CA
    Client (A): presents certificate signed by corporate CA
    Both: verify each other's certificates
  Result: A knows it's talking to B, and B knows it's talking to A
```

**Why this matters for Zero Trust:**
- Eliminates implicit trust between services
- Even if an attacker compromises Service C, they cannot impersonate Service A to Service B (no certificate)
- No API keys or secrets required — the certificate IS the credential

**Certificate management:**
- Corporate CA issues certificates to each service
- Short-lived certificates (24h or less) — compromise window is minimal
- Automatic rotation via cert-manager (Kubernetes) or Vault PKI

---

## SPIFFE and SPIRE

**SPIFFE (Secure Production Identity Framework For Everyone):** A standard for issuing cryptographic identities to workloads (services, pods, VMs).

**SPIFFE Verifiable Identity Document (SVID):** An X.509 certificate where the `Subject Alternative Name` contains a SPIFFE ID:
```
spiffe://biovault.io/ns/production/sa/genomics-pipeline
```

This says: "This is the genomics-pipeline service account in the production namespace of the biovault.io trust domain."

**SPIRE (SPIFFE Runtime Environment):** The implementation of SPIFFE. Runs as an agent on each node, issues SVIDs to workloads automatically.

```
┌─────────────────────────────────────────────────────────────────┐
│  SPIRE Server (control plane)                                   │
│  • Maintains trust bundle                                       │
│  • Issues SVIDs to SPIRE Agents                                 │
│  • Validates node attestation                                   │
└────────────────────────┬────────────────────────────────────────┘
                         │ SVID rotation
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  SPIRE Agent (on each node)                                     │
│  • Attests to SPIRE Server (hardware TPM, cloud identity)       │
│  • Issues SVIDs to workloads via Unix socket                    │
└────────────────────────┬────────────────────────────────────────┘
                         │ SVID via socket
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  Workload (genomics-pipeline)                                   │
│  • Gets SVID from SPIRE Agent                                   │
│  • Uses SVID for mTLS to other services                         │
│  • SVID rotated automatically (e.g., every 1 hour)             │
└─────────────────────────────────────────────────────────────────┘
```

**SPIFFE + Keycloak:** SPIFFE handles service-to-service identity. Keycloak handles user identity. Both are needed in a complete Zero Trust system.

---

## Service Mesh and Zero Trust

A service mesh (Istio, Linkerd) runs sidecar proxies alongside every service. The sidecar handles mTLS automatically — your application code doesn't need to know about it.

**Istio Zero Trust configuration:**

```yaml
# Enforce mTLS between all services
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: biovault
spec:
  mtls:
    mode: STRICT   # Reject all non-mTLS traffic

---
# Require JWT validation on all requests
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: jwt-validation
  namespace: biovault
spec:
  jwtRules:
  - issuer: "http://keycloak:8080/realms/biovault"
    jwksUri: "http://keycloak:8080/realms/biovault/protocol/openid-connect/certs"

---
# Authorization policy: only genomics-pipeline can call analysis endpoints
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: analysis-endpoint-policy
  namespace: biovault
spec:
  selector:
    matchLabels:
      app: biovault-api
  rules:
  - from:
    - source:
        principals: ["spiffe://biovault.io/ns/production/sa/genomics-pipeline"]
    to:
    - operation:
        paths: ["/pipelines/*"]
        methods: ["POST"]
```

---

## Continuous Access Evaluation (CAE)

**The problem:** A user is granted a 15-minute access token at 9:00 AM. At 9:02 AM, an admin disables their account (suspicious behavior detected). The user's token remains valid until 9:15 AM — 13 minutes of continued access with a compromised/disabled account.

**CAE solution:** The authorization server pushes security events to resource servers in real-time. Resource servers subscribe to events and immediately reject tokens for affected users.

```
9:00 AM: Alice authenticates → access_token (valid until 9:15)
9:02 AM: Admin disables Alice's account
          Keycloak → BioVault API: POST /events
            { event: "session.revoked", sub: "alice-uuid" }
          BioVault API: adds alice-uuid to immediate-revocation-cache
9:05 AM: Alice makes a request with her token
          BioVault API: token is not expired, but alice-uuid is in revocation cache
          → 401 Unauthorized (even though token technically valid)
```

**Implementation:**
```python
# Revocation cache (Redis for production)
revocation_cache = set()

@app.post("/events")
async def receive_keycloak_event(event: KeycloakEvent):
    """Receive Keycloak CAEP/RISC events."""
    if event.type == "session.revoked":
        revocation_cache.add(event.sub)
    elif event.type == "user.disabled":
        revocation_cache.add(event.sub)
    return {"status": "accepted"}

async def get_current_user(token: str = Depends(oauth2_scheme)) -> TokenData:
    payload = validate_token(token)
    user_sub = payload["sub"]

    # CAE check: even if token is valid, check revocation cache
    if user_sub in revocation_cache:
        raise HTTPException(401, "Token revoked",
                          headers={"WWW-Authenticate": "Bearer error=invalid_token"})

    return TokenData(**payload)
```

---

## Zero Trust for BioVault — Practical Checklist

```
Identity Layer:
  ✓ Every request authenticated (Keycloak JWT — no anonymous internal calls)
  ✓ Tokens are short-lived (5 min access, 30 min refresh with rotation)
  ✓ MFA enforced for researchers and admins (WebAuthn preferred)
  ✓ CAE: Keycloak pushes revocation events to API

Service Layer:
  ✓ mTLS between all Docker services (or Istio in K8s)
  ✓ Services use client_credentials (Keycloak) with minimum required scopes
  ✓ No hardcoded secrets — env vars from Docker secrets or Vault
  ✓ Service accounts have no human login capability

Network Layer:
  ✓ Services not directly exposed — all external traffic via nginx
  ✓ Internal services only accessible from their network segment
  ✓ Database: only biovault-api can connect (network policy)
  ✓ Keycloak admin: only accessible from management network

Audit Layer:
  ✓ Every access decision logged: who, what, when, from where, result
  ✓ Token issuance logged in Keycloak
  ✓ Failed authorization attempts logged and alerted
  ✓ Logs shipped to centralized system (never rely on container logs)

Device Layer:
  ✓ Researcher devices: endpoint management (MDM)
  ✓ Device compliance checked at login (via Keycloak custom authenticator)
  ✓ Unmanaged devices → limited access only
```

---

## Check Your Understanding

1. An employee's laptop is stolen. In a perimeter model, they had VPN access to all internal systems. In a Zero Trust model, what protections are in place? What does the attacker gain from the stolen laptop?
2. Your FastAPI service validates JWTs from Keycloak. Another internal service calls your API without a JWT (it's "internal" and assumed trusted). Is this Zero Trust? What should you require?
3. Explain how mTLS prevents lateral movement after a service is compromised. If Service C is compromised, what stops the attacker from calling Service B using C's connection?
4. A researcher's Keycloak account is compromised. They have an active access_token (valid for 12 more minutes) and a valid refresh_token. With CAE implemented, what happens when the admin disables their account? Without CAE?
5. Your BioVault deployment has no service mesh. How do you implement Zero Trust between the `biovault-api` and `genomics-pipeline` services using only Keycloak?
