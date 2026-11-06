# Silent Background Management Suite

Vitrine RMM enables technicians to troubleshoot and remediate endpoints silently in the background without interrupting the logged-in user or starting a remote screen session.

---

## 1. Interactive Background Shells (`/ws/terminal`)

*   **Elevated Execution**: Runs under `NT AUTHORITY\SYSTEM` on Windows or `root` on Linux/macOS.
*   **Multi-Tab WebSocket Console**: Supports `whoami`, `hostname`, `Get-Process` / `ps`, `Get-Service`, `Get-BitLockerVolume`, `ipconfig` / `Get-NetIPConfiguration`, `systeminfo`, `gpupdate /force`, and `winget` commands with instant output streaming.

---

## 2. Silent Process & Services Manager

*   **Process Tree (`GET /api/devices/:id/processes`)**: Live listing of running processes with PID, user context, CPU %, RAM MB, and thread count, plus one-click process termination (`POST /api/devices/:id/processes/:pid/kill`).
*   **Services Controller (`GET /api/devices/:id/services`)**: Inspect and toggle Windows/systemd services (`Start`, `Stop`, `Restart` via `POST /api/devices/:id/services/:name/action`).

---

## 3. Stateful Remote Registry Editor

*   **Browse & Mutate (`GET`, `POST`, `DELETE /api/devices/:id/registry`)**: Navigate registry hives (`HKLM`, `HKCU`), inspect values, create or update `REG_SZ`, `REG_DWORD`, and `REG_EXPAND_SZ` entries, or delete keys in real time.

---

## 4. Dual-Pane Remote File Manager

*   **Filesystem Operations (`GET` & `POST /api/devices/:id/files`)**: Browse remote directories, create new folders (`mkdir`), and delete files (`delete`) directly over the background management channel.

---

## 5. Windows Event Log Viewer & Task Scheduler

*   **Event Log Viewer (`GET /api/devices/:id/events`)**: Filter System, Application, and Security event logs by severity (`Critical`, `Error`, `Warning`, `Information`).
*   **Scheduled Tasks (`GET` & `POST /api/devices/:id/tasks`)**: Inspect scheduled tasks and trigger immediate execution (`run`), `enable`, or `disable` tasks silently.
