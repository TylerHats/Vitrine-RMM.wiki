# Offboarding Lifecycle, Relay Protection Guard & Data Archive Vault (`v3.2.0`)

Vitrine RMM separates active operational endpoints from offboarded devices and departing clients so critical recovery secrets (**BitLocker/FileVault/LUKS keys**, **OS Product Keys**, **LAPS passwords**, **audit logs**, and **hardware history**) are never lost during offboarding — while protecting site infrastructure from accidental relay removal.

---

## 1. Per-Site Relay Offboarding Protection Guard (`409 Conflict`)

*   **Strict Relay Guard**: Before offboarding, archiving, or purging an endpoint (`POST /api/devices/:id/offboard`, `POST /api/devices/:id/force-archive`, `DELETE /api/devices/:id/archive-purge`), Vitrine checks whether the endpoint is currently assigned as the **Primary** or **Fallback Relay Agent** (`GET /api/devices/:id/relay-assignments`) for any Client Tenant or Site.
*   **Actionable Block Modal**: If active relay bindings exist, the backend refuses teardown with **`409 Conflict`** and the Web UI opens an explicit warning modal naming every dependent Client/Site that must be reassigned before offboarding can proceed.

---

## 2. Endpoint & Client Offboarding Workflows

*   **Offboard Single Endpoint (`POST /api/devices/:id/offboard`)**:
    *   Transitions the device from `active` to `pending_offboard` (or directly into `archived` once agent teardown completes).
    *   Performs a final verified **LAPS secret snapshot** into `laps_vault` before uninstalling or locking agent access, preventing unrecoverable orphaned credentials if the machine returns from the field.
    *   Removes live companion services, trays, and scheduled tasks cleanly over native WSS (or queues teardown on offline machines).
*   **Offboard Full Client Tenant (`POST /api/tenants/:id/offboard`)**:
    *   Offboards all endpoints under a departing client organization in one auditable step, escrows final credentials, disables active monitoring/self-healing alerts, and preserves client records in the **Data Archive Vault**.
*   **Reactivate Offboarded Tenant (`POST /api/tenants/:id/reactivate`)**:
    *   Restores a returning client tenant out of archive state with intact policies, site definitions, and device metadata.

---

## 3. Data Archive Vault vs. Permanent Destruction

*   **Fleet Lifecycle Tabs (`Devices`)**: Technicians can switch cleanly on the dedicated `Devices` page between:
    *   `Active Fleet` — Normal online/offline monitored machines
    *   `Pending Offboard Queue` — Endpoints mid-teardown awaiting final decommissioning
    *   `Data Archive Vault` — Read-only archived records preserving AES-256-GCM encrypted LAPS, OS Product Keys & BitLocker recovery keys
*   **Strict Step-Up MFA Purge (`DELETE /api/devices/:id/archive-purge`)**:
    *   Permanently erases archived endpoints and escrowed secrets only when requested by an **MSP Super Admin** with an active **RFC 6238 Step-Up MFA** verification (`POST /api/auth/verify-mfa`).

---

## 4. Deleted-Tenant Tombstone Quarantine

*   **Automatic Re-Enrollment Blocking (`deleted_tenants_tombstones` / `deleted_tenant_device_tombstones`)**:
    *   If an offboarded machine still has an old provisioning token cached and attempts `POST /api/agent/enroll`, Vitrine recognizes the deleted tenant tombstone and instructs the agent to perform an immediate quiet self-uninstall rather than silently re-creating an abandoned client tenant.
