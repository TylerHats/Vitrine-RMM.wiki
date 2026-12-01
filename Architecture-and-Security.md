# Architecture & Security Specification (`v3.1.0`)

Vitrine RMM enforces zero-trust MSP multi-tenancy, cryptographic secret vaulting, tamper-evident audit logging, OpenID Connect (`S256 PKCE`) SSO, and strict RBAC across REST and WebSocket endpoints.

---

## 1. Multi-Tenancy & Role-Based Access Control (20-Permission Matrix)

Vitrine isolates endpoints, sites, policies, vault secrets, recordings, and audit logs strictly by **Client Tenant** (`tenant_id`) with four built-in base roles plus custom role templates:

| Role | Tenant Scope | Remote Desktop &amp; Ghost | Background Tools &amp; PTY | Policy &amp; Scripts | LAPS &amp; Recovery Secrets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MSP Super Admin** (`msp_super_admin`) | Global (All Tenants) | Full + Consent Bypass (`remote:unattended`) | Full `SYSTEM` / `root` PTY | Create &amp; Manage Global | Full Reveal &amp; Rotate (Step-Up MFA) |
| **Technician** (`technician`) | Assigned Tenants | Configurable via Custom RBAC | Configurable via RBAC | Execute Allowed Runbooks | Step-Up MFA Gated |
| **Client Admin** (`client_admin`) | Assigned Tenant Only | Optional within tenant | Read-Only / Scoped | Tenant Portal &amp; Alerts | Restricted by Policy |
| **Auditor / Read-Only** (`auditor`) | Global or Tenant | Denied | Denied | Read-Only | Denied |

Super Admins can create **Custom Roles**, issue **Scoped REST API Keys (`vrmm_live_...`)**, and control **Feature Modules** (`Settings -> Feature Modules`, returning HTTP `403` for non-admin requests when a module is disabled).

---

## 2. Cryptographic HMAC-SHA256 Hash-Chained Audit Logs

<p align="center">
  <img src="images/audit-global-search.png" alt="HMAC-SHA256 Audit Chain Explorer and Global Search" width="90%" />
</p>

*   **Tamper-Evident Ledger (`audit_logs`)**: Every audit entry stores sequential `seq_num`, `prev_hash`, and `row_hash` computed inside an atomic database transaction using `HMAC-SHA256` with a derived vault audit key.
*   **Live Chain Verification (`GET /api/audit-logs/verify`)**: Walks the entire audit log returning `{ valid, totalChecked, brokenAtSeq, headHash }`. **Audit Explorer** displays a live Chain Integrity badge, **Verify Chain Now** button, and signed JSON / CSV exports.

---

## 3. Authentication, OIDC PKCE SSO & Session Hardening (`v3.1.0`)

*   **Async Scrypt Auth + Mandatory MFA**: Passwords are hashed asynchronously with memory-hard `crypto.scrypt` (`N=16384`) so login traffic never stalls Node's event loop. Every user enrolls an RFC 6238 TOTP authenticator secret with 8 hashed single-use recovery codes.
*   **Immediate `authEpoch` Revocation Across REST & WebSockets**: Logging out (`POST /api/auth/logout`), resetting passwords, altering roles, or modifying MFA bumps `auth_epoch`, immediately invalidating active bearer tokens across all HTTP endpoints and live WebSocket frames (`/ws/terminal`, `/ws/telemetry`, `/ws/amt-*`).
*   **OpenID Connect (`Auth Code + S256 PKCE`) SSO**: Supports `Authentik`, `Keycloak`, `Pocket ID`, `Okta`, and `Entra ID` with cookie-bound & server-verified `state`, `PKCE` verifier, `nonce`, asymmetric JWKS verification, immutable `(issuer, sub)` identity binding, and verified-email (`email_verified=true`) matching against pre-registered RBAC accounts.
*   **OOBE Lock, Atomic Claim Guards & Production Hygiene**: Once OOBE finishes (`is_onboarded = 1`), `PUT /api/settings` rejects reverting `is_onboarded` to `0` (`403`). Development demo endpoints return `404` when `NODE_ENV=production`, and QuickSupport claim codes enforce atomic conditional SQLite updates returning `409 Conflict` on replay.
*   **O(1) HMAC Agent Auth & Secret-Field Redaction**: `/ws/agent` and agent API routes authenticate via O(1) HMAC-SHA256 indexed lookups (`agent_token_hash`), while Global Search (`/api/search`) and Devices queries (`/api/devices/query`) redact tokens, recovery keys, and `secret`-type Custom Attributes.
*   **Strict CSP, TLS Defaults & SSRF Guards**: Enforces `script-src 'self'; object-src 'none'`, strict CA verification by default (`itflow_allow_self_signed = false`), and DNS-pinned, non-redirecting outbound fetch validation blocking cloud metadata (`169.254.169.254`, `metadata.google.internal`, `100.100.100.200`), loopback (`allowLoopback: false`), and unapproved private networks across ITFlow, Redfish, Hypervisors, OEM Warranty lookups, and direct LAN AMT connections.

---

## 4. AES-256-GCM Secret Vault, Step-Up TOTP MFA & High-Priority SMTP Routing

All sensitive credentials use **`AES-256-GCM`** authenticated encryption (`enc:v1:...`) with unique random IVs and master key derivation (`.vault-key.json` `0600` or `VITRINE_MASTER_KEY` / `LAPS_MASTER_SECRET`):
*   LAPS Local Administrator passwords (plus BitLocker, LUKS, FileVault PRK, and **Windows OS Product Keys**)
*   `secret`-type Custom Attributes &amp; Documentation Runbook vault blocks
*   **OEM Hardware Warranty API keys** (Dell TechDirect, Lenovo Support, HP Warranty), Hypervisor/Redfish/PSA/SMTP/OAuth/Backup SMB credentials, Intel AMT MEBx passwords, optional MeshCentral tokens, and signing credentials

Decrypting protected secrets, revealing OS Product Keys/recovery kits, purging archives, or **creating/updating policies that weaken security controls (`require_mfa_for_secrets = 0`, LAPS static passwords, or deleted-client LAPS retention changes)** requires an active **Step-Up TOTP MFA Challenge** (`POST /api/auth/verify-mfa`).

*   **Outbound SMTP High-Priority Direct Routing & Health Digests**: Alert rules support `directEmailRecipients` and `directEmailUserIds`, paired with global `high_priority_email_recipients` fallback for critical/warning alerts, to dispatch urgent emails via TLS SMTP while optionally scheduling Daily/Weekly Health Digests (`POST /api/smtp/digest-now`) and leaving lower-severity alerts in the Web UI / PSA queue.

---

## 5. Verified Automated LAPS, Modular Guest Portal & Cyber Isolation

*   **Live Endpoint Push Before Vault Commit**: When provisioning or rotating LAPS (`POST /api/devices/:id/laps/rotate`), Vitrine pushes and verifies password updates live over native `/ws/agent` WebSockets before committing encrypted secrets into `laps_vault` (deferring automatically when offline via `rotation_pending_online = 1`).
*   **Modular Guest & Vendor Access Portal (`guest_access` module, OFF by default)**: Once enabled by a Global Admin, time-bombed passes (`/guest?token=...` via `POST /api/guest-grants`) grant external vendors scoped permissions (`desktop`, `ghost`, `telemetry`, `hardware`, `scripts`) over native `/ws/media` with temporary password auth and instant revocation.
*   **One-Click Network Cyber Isolation (`POST /api/devices/:id/quarantine`)**: Drops inbound/outbound LAN and Internet traffic on the endpoint while permitting management traffic to Vitrine ports (`443`, `8080`, custom configured ports) for live incident response.
