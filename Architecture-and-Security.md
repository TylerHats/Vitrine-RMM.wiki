# Architecture & Security Specification (`v3.2.0`)

Vitrine RMM (`Schema v21`) enforces zero-trust MSP multi-tenancy, HKDF-isolated cryptographic secret vaulting, canonical JSON hash-chained audit logging (`v2:`), OpenID Connect (`S256 PKCE`) SSO, and strict **22-permission RBAC** across REST and WebSocket endpoints.

---

## 1. Multi-Tenancy & Role-Based Access Control (22-Permission Matrix)

Vitrine isolates endpoints, sites, policies, vault secrets, recordings, and audit logs strictly by **Client Tenant** (`tenant_id`) with four built-in base roles plus custom role templates:

| Role | Tenant Scope | Remote Desktop &amp; Ghost | Background Tools &amp; PTY | Policy &amp; Scripts | LAPS &amp; Recovery Secrets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MSP Super Admin** (`msp_super_admin`) | Global (All Tenants) | Full + Consent Bypass (`remote:unattended`) | Full `SYSTEM` / `root` PTY | Create &amp; Manage Global | Full Reveal &amp; Rotate (Step-Up MFA) |
| **Technician** (`technician`) | Assigned Tenants | Configurable via Custom RBAC | Configurable via RBAC | Execute Allowed Runbooks | Step-Up MFA Gated |
| **Client Admin** (`client_admin`) | Assigned Tenant Only | Optional within tenant | Read-Only / Scoped | Tenant Portal &amp; Alerts | Restricted by Policy |
| **Auditor / Read-Only** (`auditor`) | Global or Tenant | Denied | Denied | Read-Only | Denied |

Super Admins can create **Custom Roles** across all **22** permissions (`ALL_GRANULAR_PERMISSIONS`, explicitly gating sensitive operations such as `laps:reveal`, `remote:elevate`, `devices:manage`, `remote:unattended`, plus distinct `alerts:read`/`alerts:triage` and `docs:read`/`docs:write` scopes), issue **Scoped REST API Keys (`vrmm_live_...`)**, and control **Feature Modules** (`Settings -> Feature Modules`, returning HTTP `403` for non-admin requests when a module is disabled).

---

## 2. Cryptographic HMAC-SHA256 Hash-Chained Audit Logs

<p align="center">
  <img src="images/audit-global-search.png" alt="HMAC-SHA256 Audit Chain Explorer and Global Search" width="90%" />
</p>

*   **Tamper-Evident Ledger (`audit_logs`, `v2:` Canonical Framing)**: Every audit entry stores sequential `seq_num`, `prev_hash`, and `row_hash` computed inside an immediate SQLite transaction using HKDF-derived `HMAC-SHA256` with `v2:` canonical JSON array framing (preventing delimiter ambiguity while verifying historical `v1` records seamlessly).
*   **Live Chain Verification (`GET /api/audit-logs/verify`)**: Walks the entire audit log returning `{ valid, totalChecked, brokenAtSeq, headHash }`. **Audit Explorer** displays a live Chain Integrity badge, **Verify Chain Now** button, and signed JSON / CSV exports.

---

## 3. Authentication, OIDC PKCE SSO & Session Hardening (`v3.2.0`)

*   **Async Scrypt Auth + Mandatory MFA**: Passwords are hashed asynchronously with memory-hard `crypto.scrypt` (`N=16384`) so login traffic never stalls Node's event loop. Every user enrolls an RFC 6238 TOTP authenticator secret with 8 HKDF-derived `hmac:` single-use recovery codes.
*   **Immediate `authEpoch` & `?ticket=` WebSocket Auth (No `?token=` on `/ws/*`)**: Logging out (`POST /api/auth/logout`), resetting passwords, altering roles, or modifying MFA bumps `auth_epoch`, immediately invalidating active bearer tokens across all HTTP endpoints and live WebSocket frames. Browser/guest WebSocket endpoints (`/ws/terminal`, `/ws/telemetry`, `/ws/media/:sessionId`, `/ws/amt-kvm/:deviceId`, `/ws/amt-sol/:deviceId`) authenticate strictly via `HttpOnly` session cookies or short-lived `sessionTokenHash`-bound ephemeral `?ticket=` grants (`issueEphemeralWsTicket()`), never raw `?token=` query parameters (`/ws/telemetry` explicitly closes raw `?token=` with `1008`).
*   **OpenID Connect (`Auth Code + S256 PKCE`) SSO**: Supports `Authentik`, `Keycloak`, `Pocket ID`, `Okta`, and `Entra ID` with cookie-bound & server-verified `state`, `PKCE` verifier, `nonce`, asymmetric JWKS verification, immutable `(issuer, sub)` identity binding, and verified-email (`email_verified=true`) matching against pre-registered RBAC accounts (`VITRINE_ALLOW_PRIVATE_OIDC=true` optional for LAN HTTPS IdPs).
*   **QuickSupport Sandbox (`t-quicksupport`), Single-Use Consent & OOBE Lock**: Ad-hoc QuickSupport (`/remote`) sessions are sandboxed in tenant `t-quicksupport` (`is_system_sandbox = 1`, `device_scope = 'quicksupport'`) with optional technician verification codes (`quicksupport_require_tech_code`). `remote_consent_requests` enforces single-use approval consumption (`consumed_at`, `consumed_by`). Once OOBE finishes (`is_onboarded = 1`), `PUT /api/settings` rejects reverting `is_onboarded` to `0` (`403`). Development demo endpoints return `404` when `NODE_ENV=production`.
*   **O(1) HMAC Agent Auth, Endpoint Host Hardening & Non-Root Control Plane**: `/ws/agent` and agent API routes authenticate via O(1) HMAC-SHA256 indexed lookups (`agent_token_hash`), while Global Search (`/api/search`) and Devices queries (`/api/devices/query`) redact tokens, recovery keys, and `secret`-type Custom Attributes. On endpoints, Windows `%ProgramFiles%\<ServiceName>` elevation promotes `vitrine-companion.exe` with `hardenAdminOnlyAcl()` + reparse-point checks and enforces **`tray\inbox`** (service->tray) / **`tray\outbox`** (tray->service) IPC separation; POSIX agents isolate `0755` `tray/inbox` from `0700` console-user-owned `tray/outbox` and open IPC/file transfers with `O_CREAT|O_EXCL|O_NOFOLLOW` / `O_RDONLY|O_NOFOLLOW`. Bare-metal servers run under non-root `vitrine` with `systemd` `ProtectSystem=strict` and `VITRINE_DISABLE_GIT_SELF_PULL=true` by default.
*   **Strict CSP, TLS Defaults & SSRF Guards**: Enforces `script-src 'self'; object-src 'none'`, strict CA verification by default (`itflow_allow_self_signed = false`), and DNS-pinned, non-redirecting outbound fetch validation blocking cloud metadata (`169.254.169.254`, `metadata.google.internal`, `100.100.100.200`), loopback (`allowLoopback: false`), and unapproved private networks across ITFlow, Redfish, Hypervisors, OEM Warranty lookups, and direct LAN AMT connections.
*   **Compliance Stealth Recording Gate**: Enabling `session_recording_stealth_for_techs = 1` alongside `session_recording_enabled = 1` enforces mandatory uninterruptible `.webm` recording (returning HTTP `403` if a technician attempts to pause or stop via REST or `/ws/media`).

---

## 4. AES-256-GCM Secret Vault, Docker Secrets & High-Priority SMTP Routing

All sensitive credentials use **`AES-256-GCM`** authenticated encryption (`enc:v1:...`) with unique random IVs, HKDF domain separation (`deriveVaultSubkey`), and strict key precedence (**`VITRINE_MASTER_KEY_FILE`** Docker Secret -> **`VITRINE_MASTER_KEY`** / **`LAPS_MASTER_SECRET`** with deterministic DR derivation & legacy salt fallback -> auto-generated `0600` `.vault-key.json`):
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
