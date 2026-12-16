# Two-Way PSA, Bidirectional ITFlow, Global Search, QBR PDFs & REST API (`v3.4.0`)

Vitrine RMM connects operational alerts, self-healing incidents, technician notes, billable time entries, and full endpoint hardware inventories cleanly with **ITFlow** (`itflow_allow_self_signed` strict TLS default `false`), major PSA platforms (with automatic ticket resolution on recovery), **NinjaRMM-style Global Search**, and server-side **PDF Executive QBRs**.

---

## 1. Guided Bidirectional ITFlow & Multi-PSA Auto-Close

*   **4-Step ITFlow Setup Wizard (`ItflowSetupWizardModal`)**: Connect & Verify (`POST /api/itflow/test`), Fuzzy Auto-Match Review (`POST /api/itflow/discover`), Many-to-One / Create New Client / Disable Sync (`PUT /api/itflow/mappings`), and Move vs Duplicate Asset Remapping (`GET /api/itflow/remapping-impact`).
*   **Rich Periodic & Per-Device Asset Sync (`POST /api/itflow/sync-assets`, `POST /api/devices/:id/itflow-sync`)**: Populates OS, make/model, serial, LAN & public IPs, MAC, logged-in user, notes, and status in ITFlow with payload-hash diffing.
*   **Two-Way Tickets, Notes, Time & Auto-Close (`psa_ticketing` Module for Built-In Queue, OFF by Default)**:
    *   Connect **ITFlow**, **HaloPSA**, **ConnectWise Manage**, **Autotask**, **Syncro**, and **Zammad** with AES-256-GCM encrypted credentials.
    *   Tracks `external_ticket_id` & `external_provider` per alert incident, automatically appending resolution notes and **closing/resolving linked external PSA tickets** when conditions clear or self-healing succeeds.

---

## 2. NinjaRMM-Style Deep Global Search (`Ctrl+K` / `GET /api/search`)

*   **FTS5-Accelerated Exact vs. Similar Matches + Matched Field Badges**: Uses standalone SQLite **FTS5 (`devices_fts` with `unicode61` tokenizer)** plus fuzzy LIKE+Levenshtein fallback to search endpoints across hostname, LAN/public IP, MAC, serial number, manufacturer, model, CPU, OS version/build, BIOS, device role, logged-in user, client/site, tags, notes, non-secret custom fields, and installed software (plus enabled module entities like Appliances, VMs, Tickets, and Docs).
*   Groups hits into **Exact Matches** vs **Similar Matches** (prefix / substring / Levenshtein fuzzy) with explicit **Matched Field** pills (`Matched User: ...`, `Matched Serial: ...`, `Matched Software: ...`).

---

## 3. Server-Side PDF Executive QBR Reports (`QbrReportModal`)

*   **Server-Side `pdfkit` PDF Generator (`GET /api/reports/qbr.pdf?tenant_id=...`)**: Generates branded multi-page PDF reports (Fleet Health Index, Patch Compliance, CVE Exposure, Hardware Lifecycle, SLA/Tickets, Security & Backups — clean white-label branding footer).
*   **Scheduled Monthly / Quarterly Delivery (`GET`/`POST`/`DELETE /api/reports/qbr/schedules`, `POST /api/reports/qbr/send-now`)**: Automatically emails client PDF QBRs via SMTP on recurring schedules.

---

## 4. Core REST & WebSocket API Reference (`v3.4.0`)

Authenticate REST integrations using **Scoped API Keys (`Authorization: Bearer vrmm_live_...`)** bound to explicit tenant scopes and **22 granular RBAC permissions** (including `laps:reveal`, `remote:elevate`, `devices:manage`, `remote:unattended`, plus separate `alerts:read`/`alerts:triage` and `docs:read`/`docs:write`). Browser cookie sessions enforce immediate **`authEpoch` revocation** across REST & WebSockets (`sessionTokenHash`-bound ephemeral `?ticket=` grants — raw `?token=` parameters are rejected on `/ws/*` routes) and require `X-Vitrine-CSRF: 1` on mutating requests. *(Note: active `/api/mdm-profiles` routes remain removed; passive MDM fields are exposed read-only via `mdm_compliance_status` and `mdm_provider`.)*

*   **Platform Modules, Search & Proxy Self-Tests**:
    *   `GET /api/modules`, `PUT /api/modules` (and `POST /api/modules`) — Read and update Global Admin Feature Modules.
    *   `GET /api/search?q=...&tenantId=...` — Deep Exact/Similar Global Search with matched-field badges.
    *   `POST /api/proxy-tls/test`, `/upload-probe`, `GET /download-probe`, `/timeout-probe`, `WS /ws/proxy-selftest`
    *   `POST /api/signing/test-sign` — Live end-to-end Authenticode signing verification test.
*   **Audit Integrity, WORM SIEM, Dual-Control & Scripts**:
    *   `GET /api/audit-logs/verify`, `POST /api/settings/siem/test`, `GET /api/audit/anchors`, `POST /api/audit/anchor-now` — Verify HMAC-SHA256 hash chain (`v2:`), test SIEM delivery (`json`/`cef`/`splunk_hec`), and inspect or create external audit chain anchors.
    *   `GET /api/approvals/rules`, `PUT /api/approvals/rules/:actionKey`, `POST /api/approvals/rules/bulk`, `GET /api/approvals/requests`, `GET /api/approvals/requests/:id`, `POST .../vote`, `POST .../cancel` — Configure Dual-Control workflows (`403` for non-Super-Admins/API keys, self-protecting `dual_control_config`, 3-layer anti-lockout) and approve/execute `202` queued high-risk actions.
    *   `GET /api/scripts/:id/versions`, `POST /api/scripts/:id/rollback/:versionId`
*   **Fleet, OEM Warranty, Telemetry, Patching, Files & Background Tools**:
    *   `GET /api/devices?limit=500&offset=0`, `GET /api/devices/:id`, `POST /api/devices/query`, `GET /api/devices/filter-options`
    *   `GET /api/devices/:id/warranty`, `POST /api/devices/:id/warranty/lookup`, `PUT /api/devices/:id/warranty` — Encrypted Dell/Lenovo/HP API verification, manual entry/override (`source`, `notes`), and honest `Unknown` fallback.
    *   `POST /api/devices/:id/telemetry/deep-scan`, `GET .../telemetry/extended`, `POST .../reveal-os-key`, `POST .../software/:softId/uninstall`, `POST .../software/cve-check`, `GET .../software/cve-status`, `GET`/`PUT /api/settings/vulnerability-checks`, `POST .../defender/apply`
    *   `GET /api/devices/:id/oem-drivers/updates`, `POST .../oem-drivers/scan`, `POST .../oem-drivers/apply`
    *   `POST /api/patches/blacklist`, `POST /api/patches/:id/rollback`, `POST /api/patches/third-party-auto`
    *   `GET /api/devices/:id/processes-tree`, `POST .../processes/:pid/kill-tree`, `POST .../services/:name/startup-type`
    *   `POST /api/devices/:id/registry/search`, `POST .../value-full`, `DELETE .../key`, `GET .../os-config`
    *   `POST /api/devices/:id/tasks/create`, `PUT .../tasks/update`, `DELETE .../tasks/:name`, `GET`/`POST`/`DELETE /api/devices/:id/startup-items`
    *   `POST /api/devices/:id/files/chunked-upload/init|chunk|finalize`, `GET .../files/chunked-upload/status`, `GET .../files/transfer-status/:uploadId`, `GET .../files/chunked-download` *(authenticated HTTP `Range` streaming, up to `2 GiB` via `2 MiB` browser chunks & `256 KiB` `VFT1` WSS frames)*, `GET`/`POST .../files/permissions`
    *   `POST /api/devices/:id/send-notice`, `GET /api/devices/:id/banner-acks`, `POST /api/agent/banner-ack`, `POST /api/agent/filevault-escrow`
*   **Relays, L2 Topology, Redfish, Backups, Shadow IT, Migrations & AMT**:
    *   `GET /api/relays`, `PUT /api/relays/tenant/:tenantId`, `PUT /api/relays/site/:siteId`, `GET /api/devices/:id/relay-assignments`
    *   `GET /api/discovery/links`, `POST /api/discovery/lldp-walk`, `POST /api/network-appliances/:id/redfish/inspect|action`
    *   `GET`/`POST`/`DELETE /api/backup-storage-targets`, `POST /api/devices/:id/backup/restic-run`, `GET .../snapshots`, `GET .../snapshots/:snapshotId/files`, `POST .../restore`
    *   `GET /api/shadow-it`, `POST /api/shadow-it/scan`, `PUT /api/shadow-it/:id/status`, `POST /api/shadow-it/:id/remediate`
    *   `GET /api/migrations/providers`, `POST /api/migrations/:providerId/scan|deploy|verify|uninstall`
    *   `GET /api/amt/status`, `POST /api/amt/generate-cert`, `POST /api/devices/:id/amt/provision-mebx|reveal-mebx|power` *(actions include `boot_bios` & `boot_sol`)*
*   **Two-Way Consent, Remote Control, Ghost Sessions, Recordings & OTA**:
    *   `GET /api/devices/:id/consent-status`, `POST /api/devices/:id/remote-consent/request`, `GET /api/devices/:id/remote-consent/:requestId`, `POST /api/agent/consent-response` — Server-enforced single-use (`consumed_at`/`consumed_by`) Two-Way Allow/Deny consent requests (`timeoutSec`, `timeoutAction`, lock/sign-in bypass, `consent_skip_roles`, Ghost Session exemption).
    *   `POST /api/devices/:id/remote-session` (`mode: 'interactive' | 'view_only' | 'ghost' | 'amt_kvm' | 'amt_sol'`), `POST /api/remote-sessions/:sessionId/recording` (`action: 'start' | 'pause' | 'resume' | 'stop'`), `POST /api/remote-sessions/:sessionId/stop`
    *   `POST /api/remote-sessions/:id/elevate`, `POST /api/devices/:id/lock-screen`
    *   `GET /api/updater/status`, `POST /api/updater/channel`, `POST /api/updater/execute`, `POST /api/updater/rollback`, `POST /api/updater/resign-agents`
    *   `GET /api/updater/agent-slots`, `GET /api/updater/agent-slots/:family/preflight`, `POST /api/updater/agent-slots/:family/{channel,update,upload,rollback}` — Persistent per-OS agent binary slots, `.tar.gz` bundle uploads, `.prev` rollbacks, and pre-update endpoint risk preflights (`server|windows|linux|macos`).
    *   `GET /api/updater/agent-policies`, `PUT /api/updater/agent-policies`, `DELETE /api/updater/agent-policies/:id`, `GET /api/updater/agent-fleet`, `POST /api/updater/push-agents`
    *   `GET /api/agent/ota-manifest`, `GET /api/agent/ota-binary/:platform`, `POST /api/devices/:id/ota-update`
*   **WebSockets**:
    *   `/ws/agent` — Native persistent WSS agent control plane (telemetry, `rpc_exec`, `fs_list`/`fs_op`, binary `VFT1` `256 KiB` file transfers, PTY multiplex, `VMF1` media stream, dynamic banners).
    *   `/ws/media/:sessionId` — Binary video frame (`VMF1`) + input/control (`set_quality`, `select_monitor`, `media_clipboard`, `text_input`, `start_recording`/`pause_recording`/`resume_recording`/`stop_recording`) relay with resolution-safe server-side `ffmpeg` VP8 `.webm` recording (`?ticket=` or HttpOnly cookie auth).
    *   `/ws/terminal` — Multi-tab ConPTY / `forkpty` interactive shells (`{ type: 'data', data }`).
    *   `/ws/telemetry` — Real-time Web UI CPU, RAM, and Network telemetry streams.
    *   `/ws/proxy-selftest` — Live reverse proxy WebSocket upgrade, ping/pong, and binary echo probe.
    *   `/ws/amt-kvm/:deviceId` — Intel AMT port `16994` Redirection (`0x10..0x14` Digest/Basic auth) -> RFB 3.8/4.0 hardware KVM WebSocket bridge.
    *   `/ws/amt-sol/:deviceId` — Intel AMT port `16994` Redirection -> Serial-Over-LAN (`SOL`, `0x20..0x2B`) `@xterm/xterm` console WebSocket bridge.
