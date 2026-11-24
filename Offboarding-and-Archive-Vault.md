# Offboarding Lifecycle, Data Archive Vault & Compliance Purging (`v2.8.0`)

Vitrine RMM separates active operational endpoints from offboarded devices and departing clients so critical recovery secrets (**BitLocker/FileVault/LUKS keys**, **LAPS passwords**, **audit logs**, and **hardware history**) are never lost accidentally during offboarding.

---

## 1. Endpoint & Client Offboarding Workflows

*   **Offboard Single Endpoint (`POST /api/devices/:id/offboard`)**:
    *   Transitions the device from `active` to `pending_offboard` (or directly into `archived` once agent teardown completes).
    *   Performs a final verified **LAPS secret snapshot** into `laps_vault` before uninstalling or locking agent access, preventing unrecoverable orphaned credentials if the machine returns from the field.
    *   Removes live companion tasks/services on online machines cleanly.
*   **Offboard Full Client Tenant (`POST /api/tenants/:id/offboard`)**:
    *   Offboards all endpoints under a departing client organization in one auditable step, rotates/escrows final credentials, disables active monitoring/self-healing alerts, and preserves client records in the **Data Archive Vault**.
*   **Reactivate Offboarded Tenant (`POST /api/tenants/:id/reactivate`)**:
    *   Restores a returning client tenant out of archive state with intact policies, site definitions, and device metadata.

---

## 2. Data Archive Vault vs. Permanent Destruction

*   **Fleet Lifecycle Tabs (`Devices`)**: Technicians can toggle cleanly on the dedicated `Devices` page between:
    *   `Active Fleet` — Normal online/offline monitored machines
    *   `Pending Offboard Queue` — Endpoints mid-teardown awaiting final decommissioning
    *   `Data Archive Vault` — Read-only archived records preserving AES-256-GCM encrypted LAPS & BitLocker recovery keys
*   **Strict Step-Up MFA Purge (`DELETE /api/devices/:id/archive-purge`)**:
    *   Permanently erases archived endpoints and escrowed secrets only when requested by an **MSP Super Admin** with an active **RFC 6238 Step-Up MFA** verification (`POST /api/auth/verify-mfa`).

---

## 3. Deleted-Tenant Tombstone Quarantine

*   **Automatic Re-Enrollment Blocking (`deleted_tenants_tombstones` / `deleted_tenant_device_tombstones`)**:
    *   If an offboarded machine still has an old provisioning token cached and attempts `POST /api/agent/enroll`, Vitrine recognizes the deleted tenant tombstone and instructs the agent to perform an immediate quiet self-uninstall rather than silently re-creating an abandoned client tenant.

---

## 4. Companion-Only Remote Cleanup

*   **Remove Companions Without Touching MeshAgent (`POST /api/system/cleanup-vitrine-companions`)**:
    *   Designed for safe RMM migrations or uninstalling Vitrine while keeping your underlying MeshCentral 2 fleet online.
    *   Gated by **MSP Super Admin + Step-Up MFA**, this endpoint uninstalls `VitrineAgent-Companion` services, `vitrine-tray` executables, scheduled tasks, and optional LAPS accounts (`removeLapsAccount: false|true`) while leaving MeshCentral's core `VitrineAgent` / `MeshAgent` service untouched (`meshAgentTouched: false`).

