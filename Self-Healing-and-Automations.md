# Self-Healing & Script Orchestration

Vitrine RMM is designed around proactive event-driven automation, fixing endpoint issues before end users submit tickets.

---

## 1. Condition Monitoring & Auto-Remediation (Self-Healing)

The Vitrine Watchdog engine continuously evaluates real-time telemetry and triggers predefined remediation scripts:

### Standard Watchdog Rules:
1. **Critical Service Stopped**: If a monitored service (e.g. `Spooler`, `WinDefend`, `LanmanServer`) stops unexpectedly, the agent attempts to restart the service and clear stuck queues.
2. **Low Storage Space (< 10%)**: Triggers automated cleanup of Windows Update `SoftwareDistribution\Download` caches, temporary directories, and crash dump files.
3. **Sustained High CPU Load (> 90% for 10 minutes)**: Identifies rogue processes and generates a diagnostic snapshot.
4. **Offline Heartbeat Watcher**: Triggers Wake-on-LAN (WoL) packets across local subnets if an endpoint drops offline unexpectedly.

### Flapping Safety Cooldown:
Each monitor enforces a configurable cooldown (e.g. 15 to 60 minutes) to prevent runbook flapping if an issue requires manual hardware intervention.

---

## 2. Centralized Scripting Library

Vitrine RMM features a version-controlled repository supporting multiple scripting languages:
*   **PowerShell (`.ps1`)**
*   **Batch (`.bat` / `.cmd`)**
*   **Bash (`.sh`)**
*   **Python (`.py`)**

### Mass Orchestration & Parameter Injection:
Technicians can dispatch scripts to:
*   All endpoints in an organization.
*   Specific Dynamic Smart Groups (e.g. *"Windows 11 Missing BitLocker"*).
*   Individual target devices.

Execution output, return codes, and timestamps are captured in the central database.

---

## 3. Script-to-Custom-Field Ingestion Engine

Background scripts can write structured JSON outputs directly back into device-level custom fields:
```powershell
$output = @{
    BatteryHealthPct = 94
    OEMWarrantyExpiry = "2027-04-15"
    PendingRebootReason = "CBS_PendingUpdate"
}
Write-Output ($output | ConvertTo-Json)
```
Vitrine RMM ingests these key-value pairs into custom device fields, enabling Dynamic Smart Groups and alerting rules to evaluate custom metric triggers.
