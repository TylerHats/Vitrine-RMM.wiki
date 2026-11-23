# Two-Way PSA Connectors, REST API & Executive QBR (`v2.7.0`)

Vitrine RMM connects operational alerts, self-healing incidents, billable technician time entries, and endpoint inventories cleanly with major PSA systems and automated REST tooling.

---

## 1. Multi-PSA Synchronization, Time Tracking & Webhooks

*   **Supported PSA Integrations**: **ITFlow**, **HaloPSA**, **ConnectWise Manage**, **Autotask**, **Syncro**, and **Zammad** with encrypted credential vaulting (`enc:v1:...`).
*   **Two-Way Tickets & Billable Time (`GET` / `POST` / `PUT /api/psa/tickets`)**: Create service tickets, auto-open high-priority incidents on self-healing circuit-breaker trips, sync status closures cleanly via HMAC-verified inbound webhooks (`POST /api/psa/webhook`), and log billable time entries tied to tickets and clients.
*   **Outbound Notification Channels**: Route alerts & tickets to Slack, Microsoft Teams, Discord, PagerDuty, TLS SMTP relays, and HMAC-SHA256 signed webhooks.

---

## 2. Core REST & WebSocket API Reference

Authenticate REST integrations using **Scoped API Keys (`Authorization: Bearer vrmm_live_...`)** bound to explicit tenant scopes and RBAC permissions (`audit:read`, `devices:read`, `scripts:run`, etc.). Browser cookie sessions also require `X-Vitrine-CSRF: 1` on mutating requests.

*   **Fleet, Telemetry & Smart Groups**:
    *   `GET /api/devices`, `GET /api/devices/:id` — Endpoint inventory, telemetry, and hardware/OS metadata.
    *   `GET /api/smart-groups`, `POST /api/smart-groups`, `DELETE /api/smart-groups/:id` — Dynamic rule-based fleet grouping.
*   **Silent Background Tools & Chat**:
    *   `GET /api/devices/:id/processes`, `GET /api/devices/:id/services`, `GET /api/devices/:id/eventlogs`, `GET /api/devices/:id/tasks`
    *   `GET`/`POST`/`DELETE /api/devices/:id/registry`
    *   `GET`/`POST /api/devices/:id/files` & `GET /api/devices/:id/files/download`
    *   `GET`/`POST /api/devices/:id/chat` & `POST /api/agent/chat` (authenticated with `x-vitrine-agent-token`)
*   **Power, Remote Control & Provisioning**:
    *   `POST /api/devices/:id/remote-session` (`mode: 'interactive' | 'view_only' | 'ghost' | 'amt_kvm'`)
    *   `POST /api/devices/:id/wake-on-lan`, `POST /api/devices/:id/enable-wol`, `POST /api/devices/:id/provision-amt`
    *   `POST /api/installers/generate`, `GET /api/agent/download` (serves signed Win32 PE EXEs, Linux/macOS installers), `POST /api/agent/enroll`, `POST /api/agent/checkin`
*   **Security, LAPS & Cleanup**:
    *   `POST /api/auth/verify-mfa` — Verify RFC 6238 Step-Up MFA code.
    *   `GET /api/devices/:id/laps?reveal=true` & `POST /api/devices/:id/laps/rotate`
    *   `POST /api/guest-grants`, `DELETE /api/guest-grants/:id`
    *   `POST /api/system/cleanup-vitrine-companions` — Remove Vitrine companions safely (`meshAgentTouched: false`).
*   **WebSockets**:
    *   `/ws/telemetry` — Real-time CPU, RAM, and Network streams.
    *   `/ws/terminal` — Live MeshCentral ConPTY/shell relay (`{ type: 'data', data }`).

---

## 3. Executive QBR & Compliance Reports

*   **Executive QBR (`QbrReportModal`)**: Computes client Fleet Health Index, BitLocker/FileVault/LUKS compliance, EDR health, patch coverage, and self-healing time saved with clean HTML/PDF export.
