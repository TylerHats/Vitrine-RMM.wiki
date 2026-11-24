# Broadened Bidirectional ITFlow, Multi-PSA & REST API (`v2.8.0`)

Vitrine RMM connects operational alerts, self-healing incidents, technician notes, billable time entries, and full endpoint hardware inventories cleanly with **ITFlow** (via guided setup + two-way sync), major PSA platforms, and automated REST workflows.

---

## 1. Guided Bidirectional ITFlow Integration (`v2.8.0`)

*   **4-Step Handheld Setup Wizard (`ItflowSetupWizardModal`)**:
    1. **Connect & Verify (`POST /api/itflow/test`)**: Validates ITFlow URL, vaulted API key (`enc:v1:...`), and TLS preferences without altering remote records.
    2. **Fuzzy Auto-Match Review (`POST /api/itflow/discover`)**: Scans existing ITFlow clients (`clients/read.php`) and fuzzily auto-matches them against Vitrine organizations with confidence scores. Requires explicit administrator review before making any changes.
    3. **Flexible Per-Tenant Assignments (`PUT /api/itflow/mappings`)**: Map any Vitrine client to an existing ITFlow client (**many-to-one** supported for consolidated MSP billing), **Create New Client** (populating contact & primary location so clients aren't blank stubs), or **Disable Sync**.
    4. **Move vs. Duplicate Asset Remapping (`GET /api/itflow/remapping-impact`)**: Reassigning or disabling a synced organization afterward checks linked assets and prompts whether to **Move** (delete from prior ITFlow client and recreate in new client) or **Duplicate** (leave prior assets intact).
*   **Rich Periodic & Per-Device Asset Synchronization (`POST /api/itflow/sync-assets`, `POST /api/devices/:id/itflow-sync`)**:
    *   Automatically populates OS, make/model, serial, LAN & public IPs, MAC, logged-in user, notes, and status in ITFlow on schedule (`itflow_sync_interval_min`) using payload-hash diffing to avoid redundant writes.
    *   **Device Detail ITFlow Card**: `GET /api/devices/:id` attaches real-time link status (`itflowAssetId`, `assetUrl`, `lastSyncedAt`, `lastError`) and exposes a one-click **Sync Asset to ITFlow** button and **Open in ITFlow** link.
*   **Two-Way Tickets, Notes, Time Entries & Webhooks**:
    *   Create/edit tickets (`tickets/create.php`, `tickets/update.php`), push **Internal**/**Public** notes & formatted `HH:MM:SS` time worked (`ticket_replies/create.php`), and configure per-policy condition alert PSA notes (`psaNoteOnUpdate`, `psaNoteType`).
    *   **Pull ITFlow Ticket Updates (`POST /api/itflow/sync-tickets`)**: Polls `tickets/read.php` and `ticket_replies/read.php` manually from **Tickets & Time** or every 5 minutes via scheduler, deduplicating by `external_reply_id`.
    *   **Upgraded Webhook Ingestion (`POST /api/psa/webhook`)**: Authenticates via `x-vitrine-webhook-secret`, matches tickets by `ticket_number` or `external_ticket_id`, maps ITFlow numeric/string statuses, and appends deduplicated reply notes.

---

## 2. Multi-PSA Synchronization & Outbound Channels

*   **Additional PSA Connectors**: **HaloPSA**, **ConnectWise Manage**, **Autotask**, **Syncro**, and **Zammad** with encrypted credential vaulting (`enc:v1:...`), ticket triage (`GET` / `POST` / `PUT /api/psa/tickets`), and billable time tracking.
*   **Outbound Notification Channels**: Route alerts & tickets to Slack, Microsoft Teams, Discord, PagerDuty, TLS SMTP relays, and HMAC-SHA256 signed webhooks.

---

## 3. Core REST & WebSocket API Reference

Authenticate REST integrations using **Scoped API Keys (`Authorization: Bearer vrmm_live_...`)** bound to explicit tenant scopes and RBAC permissions (`audit:read`, `devices:read`, `scripts:run`, etc.). Browser cookie sessions also require `X-Vitrine-CSRF: 1` on mutating requests.

*   **Fleet, Search/Sort Filtering & Smart Groups**:
    *   `GET /api/devices`, `GET /api/devices/:id` — Endpoint inventory, telemetry, hardware/OS metadata, and `itflow` asset sync status.
    *   `POST /api/devices/query`, `GET /api/devices/filter-options` — Server-side asc/desc sorting, NinjaRMM-style multi-condition filter queries (Last Logged-On User, Private/Public IP, Installed Programs, non-secret Custom Attributes; secret custom fields excluded), and live filter autocomplete values.
    *   `GET /api/smart-groups`, `POST /api/smart-groups`, `DELETE /api/smart-groups/:id` — Dynamic rule-based fleet grouping.
*   **Silent Background Tools & Chat**:
    *   `GET /api/devices/:id/processes`, `GET /api/devices/:id/services`, `GET /api/devices/:id/eventlogs`, `GET /api/devices/:id/tasks`
    *   `GET`/`POST`/`DELETE /api/devices/:id/registry`
    *   `GET`/`POST /api/devices/:id/files` & `GET /api/devices/:id/files/download`
    *   `GET`/`POST /api/devices/:id/chat` & `POST /api/agent/chat` (authenticated with `x-vitrine-agent-token`)
*   **ITFlow Bidirectional Sync**:
    *   `POST /api/itflow/test`, `POST /api/itflow/discover`, `PUT /api/itflow/config`, `GET /api/itflow/status`
    *   `PUT /api/itflow/mappings`, `GET /api/itflow/remapping-impact`
    *   `POST /api/itflow/sync-assets`, `POST /api/itflow/sync-tickets`, `POST /api/devices/:id/itflow-sync`
*   **Power, Remote Control & Provisioning**:
    *   `POST /api/devices/:id/remote-session` (`mode: 'interactive' | 'view_only' | 'ghost' | 'amt_kvm'`)
    *   `POST /api/devices/:id/wake-on-lan`, `POST /api/devices/:id/enable-wol`, `POST /api/devices/:id/provision-amt`
    *   `POST /api/installers/generate`, `GET /api/agent/download` (serves signed Win32 PE EXEs, Linux `.deb`/`.rpm`/`.sh`, macOS launchers), `POST /api/agent/enroll`, `POST /api/agent/checkin`
*   **Security, LAPS & Cleanup**:
    *   `POST /api/auth/verify-mfa` — Verify RFC 6238 Step-Up MFA code.
    *   `GET /api/devices/:id/laps?reveal=true` & `POST /api/devices/:id/laps/rotate`
    *   `POST /api/guest-grants`, `DELETE /api/guest-grants/:id`
    *   `POST /api/system/cleanup-vitrine-companions` — Remove Vitrine companions safely (`meshAgentTouched: false`).
*   **WebSockets**:
    *   `/ws/agent` — Native persistent WSS agent control plane (Windows WinHTTP + POSIX OpenSSL) for real-time telemetry, `rpc_exec`, and tray push with automatic HTTP fallback.
    *   `/ws/telemetry` — Real-time Web UI CPU, RAM, and Network streams.
    *   `/ws/terminal` — Live ConPTY/shell relay (`{ type: 'data', data }`).

---

## 4. Executive QBR & Compliance Reports

*   **Executive QBR (`QbrReportModal`)**: Computes client Fleet Health Index, BitLocker/FileVault/LUKS compliance, EDR health, patch coverage, and self-healing time saved with clean HTML/PDF export.
