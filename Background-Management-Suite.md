# Silent Background Management Suite (`v2.7.0`)

Vitrine RMM enables technicians to troubleshoot and remediate endpoints silently in the background without interrupting the logged-in user or starting a remote screen session, with feature parity across **Windows**, **Linux**, and **macOS**.

<p align="center">
  <img src="images/background-tools-terminal.png" alt="Live MS2 ConPTY Background Management Suite Terminal" width="90%" />
</p>

---

## 1. Interactive Live ConPTY Terminals (`/ws/terminal`)

*   **Dynamic Execution Context Toggle (`runAs=system|user`)**: Switch live between elevated **`NT AUTHORITY\SYSTEM` / `root`** context and the **`Logged-In User`** context (`SYSTEM` Service Token vs console session UID).
*   **Multi-Shell Selection (`shell=powershell|cmd|bash|sh|zsh`)**: Choose `PowerShell 7/5.1` or `CMD.exe` on Windows, `bash` or `sh` on Linux, and `zsh` or `bash` on macOS.
*   **Bulletproof Windows PowerShell Dispatch (`v2.7.0`)**: Single-line probes execute cleanly inline via MeshAgent `type: 2`, while multi-line scripts, scripts with `#` comments, or explicit `exit N` codes automatically stream with UTF-8 BOM staging and exact `__VITRINE_RC` exit-code propagation.

---

## 2. Silent Process & Services / Daemons Manager

*   **Process Tree (`GET /api/devices/:id/processes`)**: Live listing of top running processes with PID, user context, CPU %, RAM MB, and thread count, plus remote termination (`POST /api/devices/:id/processes/:pid/kill`).
*   **Services & Daemons Controller (`GET /api/devices/:id/services`)**: Inspect and manage Windows SCM Services (`Get-Service`), Linux `systemd` units, and macOS `launchd` daemons (`Start`, `Stop`, `Restart` via `POST /api/devices/:id/services/:name/:action`).

---

## 3. Stateful Registry, `sysctl` & `.plist` Editor

*   **Browse & Mutate (`GET`, `POST`, `DELETE /api/devices/:id/registry`)**:
    *   **Windows**: Navigate registry hives (`HKLM`, `HKCU`), inspect values, and create/update/delete `REG_SZ`, `REG_DWORD`, `REG_BINARY`, and `REG_MULTI_SZ` entries.
    *   **Linux**: Inspect and modify `/etc/sysctl.d` kernel parameters and `/etc/ssh/sshd_config` settings.
    *   **macOS**: Inspect and modify `/Library/Preferences/*.plist` and `defaults` domains.

---

## 4. Dual-Pane Remote File Manager

*   **Filesystem Operations (`GET` / `POST /api/devices/:id/files` & `GET /api/devices/:id/files/download`)**: Browse Windows NTFS, Linux FHS, and macOS APFS paths, upload files, download remote files, create folders (`mkdir`), and delete files (`delete`) directly over the encrypted background channel.

---

## 5. Event Logs, Scheduled Tasks & Two-Way Tray Chat

*   **Unified Event Log Viewer (`GET /api/devices/:id/eventlogs`)**: Query Windows Event Logs (`System`, `Application`, `Security`), Linux `journald`, and macOS Unified Logs.
*   **Scheduled Tasks, Cron & Launchd (`GET` & `POST /api/devices/:id/tasks`)**: View non-noise Windows Task Scheduler tasks, Linux timers/cron, and macOS `launchd` jobs, and trigger `run`, `enable`, or `disable`.
*   **Two-Way Endpoint Tray Chat (`GET`/`POST /api/devices/:id/chat` & `POST /api/agent/chat`)**: Technician messages sent from Device Detail queue into `tray_notify` / `unreadChats` for atomic balloon/desktop notification delivery across both **Windows** (`vitrine-companion.exe` -> `vitrine-tray.exe`) and **Linux** (`vitrine-companion.py` -> `vitrine-tray.py`), while end-users can message technicians back directly from their themed system tray (`Message IT Support`).
