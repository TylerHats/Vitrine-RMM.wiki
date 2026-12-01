# Self-Healing Watchdogs, Script Versioning & Automations (`v3.1.0`)

Vitrine RMM automates remediation, script change governance, custom-field ingestion, and recurring fleet maintenance with zero code-interpolation injection risks.

---

## 1. Self-Healing Watchdogs & Circuit-Breaker Flap Protection

*   **Condition Monitors (`GET`, `POST`, `PUT`, `DELETE /api/self-healing`)**: Watch stopped services, disk pressure, sustained CPU/RAM load, SMART disk warnings, or **Windows Event ID Alerting** (`event_log_match` rules matching Log, Event IDs, Source, and Level from native Windows Event Log collection via `ReadEventLogW`) and pair with automated remediation runbooks.
*   **Cooldown, Post-Verify & Failure Escalation**: Enforces remediation cooldowns, max retries per hour, post-run verification checks, automatic escalation alerts on failure, and **PSA Ticket Auto-Close** when conditions clear cleanly.

---

## 2. Script Library, Version History, Native Batch & Custom-Field Ingestion

*   **Script Version History & Rollback (`GET /api/scripts/:id/versions`, `POST /api/scripts/:id/rollback/:versionId`)**:
    *   Every save automatically records an immutable snapshot (`script_versions`) with version number, author, timestamp, and change note — allowing side-by-side diff inspection and 1-click rollback in **Script Library**.
*   **Native `cmd.exe` Batch & Typed Runtime Parameters (`VITRINE_PARAM_<NAME>`)**:
    *   Windows `batch` / `cmd` scripts execute natively via `cmd.exe /d /c <temp.cmd>` without PowerShell wrapping alongside **PowerShell**, **Bash**, and **Python**.
    *   Inputs pass strictly via validated environment variables (`$env:VITRINE_PARAM_TAG` / `$VITRINE_PARAM_TAG`).
*   **Expanded Script-to-Custom-Fields**: Supports multi-field `VITRINE_CF_SET:key=value` directives, JSON stdout object mapping, and regex capture with strict type validation (`text`, `number`, `boolean`, `date`, `json`) — indexed immediately in Global Search, Devices `+ More Filters`, and Policy condition rules.
*   **EV Authenticode Script Signing**: When enabled, PowerShell runbooks are signed at runtime via `POST /sign` and executed cleanly over native `/ws/agent` `rpc_exec`.

---

## 3. Scheduled Cron Automations & Modular Runbook Documentation

*   **Scheduled Automations**: Run maintenance scripts, deep scans, backup jobs, or compliance reports on cron schedules targeting Devices, Sites, Tenants, or dynamic **Smart Groups**.
*   **Modular Runbooks & Knowledge Base (`documentation` Module — OFF by Default)**: Markdown SOPs with embedded AES-256-GCM **vault secret blocks** (Step-Up MFA gated) and one-click linked script execution.
