# Silent Background Management Suite

Vitrine RMM allows administrators to perform comprehensive troubleshooting and remediation completely in the background without disturbing the logged-in end user or initiating a screen sharing session.

---

## 1. Interactive Background Shells

*   **Elevated Execution**: Shells execute under `NT AUTHORITY\SYSTEM` on Windows or `root` on Linux/macOS.
*   **WebSockets Streaming**: Bi-directional interactive PTY consoles powered by WebSockets.
*   **Multi-Tab Architecture**: Open multiple simultaneous terminal tabs across different directories or endpoints.
*   **Quick Snippet Library**: Built-in 1-click execution for standard administrative diagnostic commands:
    *   `Get-Process` / `ps` — List active process tree and resource consumption.
    *   `Get-BitLockerVolume` — Query volume status and extract recovery keys.
    *   `Get-Service` — Check status of Windows background services.
    *   `whoami` — Validate security context.

---

## 2. Silent Process & Task Manager

*   **Process Tree Inspection**: Real-time listing of all running processes with PID, Username, CPU percentage, Memory usage (MB), and thread count.
*   **Silent Termination**: One-click process termination (`kill`) without spawning console windows on the target endpoint.
*   **Audit Logging**: Every process kill action is stamped with the technician's identity in the immutable audit log.

---

## 3. Windows Services Manager

*   **Service Enumeration**: Full table of all installed services with Display Name, Service Name, Current State (Running / Stopped), and Startup Type (Automatic / Manual / Disabled).
*   **Interactive Control**: One-click Start, Stop, and Restart actions for critical services like `Spooler`, `wuauserv`, `TermService`, and `WinDefend`.

---

## 4. Remote Registry Browser & Editor

*   **Hive Traversal**: Browse standard registry hives (`HKLM`, `HKCU`, `HKCR`, `HKU`, `HKCC`) in a tree view.
*   **Value Management**: Inspect, add, edit, or delete `REG_SZ`, `REG_DWORD`, `REG_MULTI_SZ`, and `REG_BINARY` values silently.

---

## 5. Dual-Pane Remote File Manager

*   **Filesystem Traversal**: Fast navigation with breadcrumb paths and permissions inspection.
*   **Chunked Transfers**: Upload and download large diagnostic logs, patches, and binaries over chunked WebSocket channels.
*   **Remote Execution**: Trigger background executions directly from the file manager.

---

## 6. Task Scheduler Manager

*   **Inspect Tasks**: View scheduled Windows tasks, state (Ready / Running / Disabled), last run time, next run time, and last exit code.
*   **Trigger & Modify**: Manually trigger runs or disable unwanted tasks without interrupting the active user.
