# Self-Healing Watchdogs, Cron Automations & Script Library (`v2.8.0`)

Vitrine RMM automates remediation, recurring fleet maintenance, and MSP runbook execution with zero code-interpolation injection risks.

---

## 1. Self-Healing Watchdogs & Circuit-Breaker Flap Protection

*   **Condition Monitors (`GET`, `POST`, `PUT`, `DELETE /api/self-healing`)**: Watch stopped services, disk pressure, sustained CPU load, or memory thresholds and pair them with automated remediation runbooks.
*   **Fleet Evaluation & History (`POST /api/self-healing/evaluate`, `GET /api/self-healing/logs`)**: Evaluates watchdogs continuously and records live remediation output.
*   **Circuit-Breaker Safeguards**: If remediation triggers more times per hour than permitted by `self_healing_max_hourly_runs`, Vitrine trips the circuit breaker, halts repetitive restarts, and dispatches a High-Priority PSA ticket + alert incident (and appends recurring ITFlow ticket notes when enabled on the condition rule).

---

## 2. Script Library & Typed Runtime Parameters (`VITRINE_PARAM_<NAME>`)

*   **Multi-Language & RBAC-Scoped (`GET` / `POST` / `PUT` / `DELETE /api/scripts`, `POST /api/scripts/:id/run`)**: Store **PowerShell**, **Bash**, **CMD**, and **Python** scripts scoped globally or per Client Tenant with role requirements (`technician`, `super_admin`).
*   **Zero Code Interpolation (`VITRINE_PARAM_*`)**: Script inputs are passed exclusively via validated environment variables (`$env:VITRINE_PARAM_TAG` / `$VITRINE_PARAM_TAG`) rather than substituting raw strings into script code.
*   **Native WSS Dispatch, EV Authenticode Script Signing & Clean Exit Capture (`v2.8.0`)**: When script signing is enabled (`code_signing_enabled` + `code_signing_sign_scripts`), PowerShell runbooks are signed at runtime via `POST /sign`, verified with `Get-AuthenticodeSignature` when `strict_verify` is active, and executed cleanly over native `/ws/agent` `rpc_exec` (or single-line MeshCentral `runcommands` fallback) with exact numeric `exit_code` reporting across Windows and POSIX agents.

---

## 3. Scheduled Cron Automations & Runbook Documentation

*   **Scheduled Automations**: Run maintenance scripts, patch scans, or compliance reports on cron schedules targeting explicit Devices, Sites, Tenants, or dynamic **Smart Groups**.
*   **MSP Documentation, SOPs & Runbooks (`DocumentationView`)**: Write Markdown SOPs with embedded AES-256-GCM **vault secret blocks** (requiring Step-Up MFA to reveal) and one-click linked script execution against endpoints.
