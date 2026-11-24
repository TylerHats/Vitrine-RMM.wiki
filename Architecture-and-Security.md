# Architecture & Security Specification (`v2.8.0`)

Vitrine RMM enforces zero-trust MSP multi-tenancy, cryptographic secret vaulting, OpenID Connect (`S256 PKCE`) SSO, and granular RBAC across the entire control plane.

---

## 1. Multi-Tenancy & Role-Based Access Control (20-Permission Matrix)

Vitrine isolates endpoints, sites, policies, vault secrets, recordings, and audit logs strictly by **Client Tenant** (`tenant_id`) with four built-in base roles plus custom role templates:

| Role | Tenant Scope | Remote Desktop &amp; Ghost | Background Tools &amp; PTY | Policy &amp; Scripts | LAPS &amp; Recovery Secrets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MSP Super Admin** (`msp_super_admin`) | Global (All Tenants) | Full + Consent Bypass (`remote:unattended`) | Full `SYSTEM` / `root` PTY | Create &amp; Manage Global | Full Reveal &amp; Rotate (Step-Up MFA) |
| **Technician** (`technician`) | Assigned Tenants | Configurable via Custom RBAC | Configurable via RBAC | Execute Allowed Runbooks | Step-Up MFA Gated |
| **Client Admin** (`client_admin`) | Assigned Tenant Only | Optional within tenant | Read-Only / Scoped | Tenant Portal &amp; Alerts | Restricted by Policy |
| **Auditor / Read-Only** (`auditor`) | Global or Tenant | Denied | Denied | Read-Only | Denied |

Super Admins can create **Custom Roles** and issue **Scoped REST API Keys (`vrmm_live_...`)** bound to exact tenant lists and permission sets.

---

## 2. Authentication, OIDC PKCE SSO & Cross-Origin Hardening

*   **Local Scrypt Auth + Mandatory MFA**: Passwords are hashed with memory-hard `scrypt` (`N=16384`). Every user enrolls an RFC 6238 TOTP authenticator secret with 8 hashed single-use recovery codes.
*   **OpenID Connect (`Auth Code + S256 PKCE`) SSO**: Supports `Authentik`, `Keycloak`, `Pocket ID`, `Okta`, and `Entra ID` with cookie-bound & server-verified `state`, `PKCE` verifier, `nonce`, asymmetric JWKS verification, immutable `(issuer, sub)` identity binding, and verified-email (`email_verified=true`) matching against pre-registered RBAC accounts.
*   **Session-Verified WebSockets & CSRF Protection**: `/ws/*` upgrades validate allowed `Origin` headers, re-verify session revocation on every live terminal/telemetry frame, and enforce `X-Vitrine-CSRF: 1` on mutating cookie-authenticated requests.
*   **Native Agent WebSocket Auth & Filter Redaction (`v2.8.0`)**: Persistent `/ws/agent` upgrades authenticate endpoints using per-device tokens (`x-vitrine-agent-token` / `agentAuthToken`), while `Devices` advanced query filters (`/api/devices/query` & `/api/devices/filter-options`) automatically exclude `secret`-type Custom Attributes.
*   **Strict CSP & SSRF Guards**: Enforces `script-src 'self'; object-src 'none'` and DNS-pinned, non-redirecting outbound fetch validation blocking cloud metadata (`169.254.169.254`, `metadata.google.internal`, `100.100.100.200`), link-local, CGNAT, and unapproved private networks.

---

## 3. AES-256-GCM Secret Vault & Step-Up TOTP MFA

All sensitive credentials use **`AES-256-GCM`** authenticated encryption (`enc:v1:...`) with unique random IVs and master key derivation (`.vault-key.json` `0600` or `VITRINE_MASTER_KEY` / `LAPS_MASTER_SECRET`):
*   LAPS Local Administrator passwords (plus BitLocker, LUKS, FileVault recovery keys)
*   `secret`-type Custom Attributes &amp; Documentation Runbook vault blocks
*   MeshCentral 2 API tokens, hypervisor/PSA/SMTP/OAuth secrets, signing keys, and backup passphrases

Decrypting protected secrets, revealing recovery kits, or executing sensitive fleet cleanups requires an active **Step-Up TOTP MFA Challenge** (`POST /api/auth/verify-mfa`), logged with UUIDv4 audit records.

---

## 4. Verified Automated LAPS Engine

*   **Live Endpoint Push Before Vault Commit**: When provisioning or rotating LAPS (`POST /api/devices/:id/laps/rotate`), Vitrine pushes and verifies password updates live over native `/ws/agent` WebSockets or MeshCentral 2 before committing encrypted secrets into `laps_vault` (preventing lockout if an endpoint is unreachable).
*   **Policy Controls**: Configurable password length/mode, rotation cadence, rotate-after-reveal grace timers, SID `-500` built-in Administrator disablement, and old-account cleanup (`disable` / `delete` / `keep`).
*   **Offline Break-Glass Export**: Emergency LAPS + BitLocker inventory exports (`POST /api/laps/break-glass-export`) protected by Step-Up MFA.

---

## 5. Scoped Vendor / Guest Portal & Cyber Isolation

*   **Time-Bombed Guest Access (`/guest?token=...`)**: Issue scoped temporary passes (`POST /api/guest-grants`) restricting external vendors to explicit endpoints, expiration windows, and granular permissions (`desktop`, `ghost`, `telemetry`, `hardware`, `scripts`), protected by temporary password auth and HMAC cookies (`DELETE /api/guest-grants/:id` revokes immediately).
*   **One-Click Network Cyber Isolation (`POST /api/devices/:id/quarantine`)**: Drops all inbound and outbound LAN/Internet traffic on the endpoint while explicitly permitting management traffic to Vitrine and MeshCentral ports (`443`, `8080`, `4430`, `3099`, custom configured ports) for live incident response.
