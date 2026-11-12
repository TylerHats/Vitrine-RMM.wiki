# Architecture & Security Specification (`v2.5.0`)

Vitrine RMM is architected around zero-trust authentication, cryptographic secret vaulting at rest, strict multi-tenant RBAC, and defense-in-depth input validation.

---

## 1. Authentication & Session Architecture

*   **Zero-Default Bootstrap**: Fresh installations contain no pre-seeded user accounts. The initial `super_admin` is created interactively on first boot (`POST /api/auth/setup-initial-admin`), after which bootstrap is permanently locked (`HTTP 409`).
*   **Memory-Hard Password Hashing (`scrypt`)**: User and guest portal passwords are salted with 16 CSPRNG bytes and hashed via `crypto.scryptSync` (`N=16384, r=8, p=1`, 64-byte key) and verified via `crypto.timingSafeEqual`.
*   **Revocable Sessions & `HttpOnly` Cookies**: Sign-in issues a 256-bit random session token stored only as a SHA-256 digest in `user_sessions`, delivered via an `HttpOnly; SameSite=Lax` cookie (`vitrine_session`, plus `Secure` over HTTPS) and/or `Authorization: Bearer` header.
*   **Brute-Force Rate Limiting**: Login, MFA verification, QuickSupport session creation, agent enrollment, and Guest Portal authentication enforce per-IP sliding-window rate limits (`HTTP 429`).

---

## 2. Server-Enforced Multi-Tenant RBAC

Every `/api/*` request and `/ws/*` WebSocket upgrade passes through a global authentication and authorization hook:

| Role | Tenant Scope | Capabilities |
| :--- | :--- | :--- |
| **MSP Super Admin** (`super_admin`) | Global (All Clients) | Full fleet control, user/RBAC management, system settings, code signing, MeshCentral federation, client permanent deletion/purge, encrypted backups & restores, and system updates. |
| **Technician** (`technician`) | Global or Assigned Clients | Remote KVM/Ghost/AMT sessions, background tools, patch & script execution, LAPS & BitLocker reveal (gated by Step-Up MFA), policy edits, and standard endpoint offboarding. |
| **Client Admin** (`client_admin`) | Strictly Bound `tenant_id` | Read-only visibility strictly isolated to their assigned `tenant_id`. Cross-tenant device queries, script mutations, background shells, vault reveals, and system settings return `HTTP 403 Forbidden`. |

---

## 3. AES-256-GCM At-Rest Vault (`vault/index.ts`)

Sensitive secrets are never stored in plaintext in SQLite or leaked in API list responses:
*   **Master Key Management**: Uses `VITRINE_MASTER_KEY` (when provided via environment/secret manager) or auto-generates `<DATA_DIR>/.vault-key.json` with `0600` file permissions.
*   **Authenticated Encryption (`enc:v1:<iv>:<tag>:<ciphertext>`)**: Encrypts LAPS passwords (current & historical), BitLocker/LUKS/FileVault recovery keys, user TOTP secrets, MeshCentral API tokens, SMTP passwords, ITFlow API keys, PSA webhook secrets, specialty device API credentials, S3 offsite secret keys, backup passphrases, and per-device agent heartbeat tokens.
*   **API Secret Stripping**: `GET /api/devices` strips `bitlocker_key` and `agent_auth_token`, returning only `has_bitlocker_key: boolean`. `GET /api/settings` masks all configured credentials (`••••••••••••`) and preserves existing encrypted secrets when masked placeholders are saved back.

---

## 4. RFC 6238 Step-Up TOTP MFA, Anti-Replay & Single-Use Recovery Codes

Accessing high-impact vault secrets (`GET /api/devices/:id/bitlocker`, `GET /api/devices/:id/laps?reveal=true`, and `POST /api/laps/break-glass-export`) requires Step-Up MFA (`POST /api/auth/verify-mfa`):
*   **RFC 6238 Verification**: Validates 6-digit HMAC-SHA1 TOTP codes (±1 window tolerance for clock skew).
*   **Time-Step Anti-Replay**: Records `last_totp_step` on the user record so an intercepted 6-digit TOTP code **cannot** be replayed in another session within the same 30-second window (`HTTP 401`).
*   **Single-Use Recovery Codes**: Users receive 8 high-entropy emergency recovery codes stored as SHA-256 digests (`recovery_codes_json`). Using a recovery code atomically removes its hash so it can never be reused.

---

## 5. Customizable LAPS Engine & Offline Lockout Protection

*   **Per-Tier Local Admin Username**: Customize the managed local admin account name (`laps_account_name`, default `LocalAdmin`) across Global, Client, Site, and Role policies.
*   **Offline Rotation Deferral**: If an endpoint is offline when its scheduled rotation window arrives, Vitrine **never** rotates its vaulted password prematurely. Instead, it marks `rotation_pending_online = 1` (or skips entirely if `lifecycle_state = 'pending_offboard'`) and rotates immediately once the agent checks back in online — preventing technicians from ever being locked out of an offline machine.
*   **Break-Glass Emergency Export**: Super Admins can generate a Step-Up MFA-gated Break-Glass LAPS export (`POST /api/laps/break-glass-export`), automatically recorded in `audit_logs`.

---

## 6. Scoped Vendor Guest Portal (`/guest/:id`) & Input Defenses

*   **Vendor Portal**: Issues time-boxed grants (`POST /api/guest-grants`) scoped to explicit `device_ids` and granular flags. Vendors authenticate at `POST /api/guest-portal/:id/auth` (`scrypt`) to receive an HMAC-signed `X-Guest-Token`, with all vault secrets stripped from responses.
*   **Injection, SSRF & Traversal Defenses**: Strict regex whitelisting on service names (`^[a-zA-Z0-9._@-]{1,128}$`), integer PID enforcement, `Content-Disposition` filename sanitization, backup path confinement inside `<DATA_DIR>/backups`, and link-local cloud metadata (`169.254.169.254`) SSRF blocking on network probes.
