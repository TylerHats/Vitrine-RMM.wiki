# Architecture & Security Specification

Vitrine RMM is designed for zero-trust enterprise multi-tenancy and managed service provider (MSP) fleet governance.

---

## 1. Multi-Tenancy & Data Isolation

Vitrine RMM enforces strict boundaries across organizations:
*   **Tenants (Clients)**: Independent client companies with isolated device pools, sites, user permissions, and custom policies.
*   **Sites**: Physical offices, branches, or CIDR subnets within a tenant.
*   **Device Roles**: Functional classifications (e.g. Domain Controller, Database Server, Workstation, POS Endpoint, Hypervisor) that determine security and reboot strictness.

---

## 2. Granular Role-Based Access Control (RBAC)

Vitrine RMM defines five strict permission tiers managed under **System Settings &rarr; RBAC**:

| Role | Scope | Remote Control | Background Shells & Registry | Policy & Scripts | LAPS & BitLocker |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MSP Super Admin** (`msp_super_admin`) | Global | Full (Can bypass prompt) | Full `NT AUTHORITY\SYSTEM` | Create & Deploy Global | Full (Reveal & Rotate) |
| **Client Admin** (`client_admin`) | Single Tenant | Full within tenant | Read-Only | Manage Tenant Policies | Read-Only |
| **Senior Technician** (`senior_tech`) | Assigned Clients | Full (Enforce consent) | Full Execution | Execute Approved | Step-Up MFA Reveal |
| **Support Technician** (`support_tech`) | Assigned Clients | Consent Mandatory | Read-Only Tools | Execute Approved Runbooks | Denied |
| **Auditor / Read-Only** (`auditor`) | Global or Client | Denied | Denied | Read-Only | Denied |

---

## 3. RFC 6238 Step-Up TOTP MFA & Zero-Trust Secret Protection

Whenever a technician attempts to decrypt sensitive credentials — including **LAPS Local Admin Passwords**, **Escrowed BitLocker Recovery Keys**, or **Secret Custom Fields** — Vitrine RMM enforces a **Step-Up MFA Challenge** (`POST /api/auth/verify-mfa`):
*   Validates 6-digit RFC 6238 HMAC-SHA1 TOTP codes against the configured authenticator secret (with ±1 window drift tolerance and emergency recovery code support).
*   Every successful or failed MFA challenge is recorded in the immutable `audit_logs` table with a UUIDv4 identifier.

---

## 4. Automated LAPS Engine (Local Administrator Password Solution)

Vitrine RMM eliminates shared local administrator credentials:
*   **Unique Passwords**: Each managed endpoint generates a high-entropy password (configurable 16–32 characters) conforming to complexity requirements.
*   **Cryptographic Vault**: Passwords are encrypted at rest using **AES-256-GCM** with unique initialization vectors (IVs) and authentication tags.
*   **Post-Access Auto-Rotation**: Policies can enforce automatic password rotation within a configurable grace window (e.g., 2 hours) after any technician reveals a password.
*   **Tamper-Evident Audit Trail**: Every reveal and rotation generates a collision-free UUIDv4 entry in `audit_logs`.

---

## 5. Scoped Vendor / Guest Access Portal

For third-party contractors or specialized software vendors who need temporary access to specific servers without full RMM accounts:
*   **Scoped Grants (`POST /api/guest-grants`)**: Administrators select target endpoints, expiration duration (1 hour to 7 days), and granular permissions (`can_remote_screen`, `can_ghost_session`, `can_view_telemetry`, `can_view_hardware`, `can_run_scripts`).
*   **Isolated Portal (`/?guest_token=<grant_id>`)**: Vendors receive a dedicated portal link with a live expiration countdown timer and optional temporary username/password verification (`POST /api/guest-portal/:id/auth`).
*   **One-Click Revocation**: Grants can be revoked immediately at any time (`DELETE /api/guest-grants/:id`).

---

## 6. Endpoint Network Quarantine (Cyber Isolation)

During security incidents (such as active ransomware or malware outbreak), technicians can engage one-click **Cyber Isolation**:

```powershell
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_IN" -Direction Inbound -Action Block -Profile Any -Priority 1
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_OUT" -Direction Outbound -Action Block -Profile Any -Priority 1
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_ALLOW_RMM" -Direction Outbound -Action Allow -Protocol TCP -RemotePort 443, 8080 -Priority 0
```

*   All inbound and outbound LAN/Internet traffic is dropped immediately, while the TLS WebSocket tunnel back to Vitrine and MeshCentral remains open for forensic investigation and remediation.
