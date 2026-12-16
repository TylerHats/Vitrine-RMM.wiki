# Silent Background Management Suite & Mobile PWA (`v3.4.2`)

Vitrine RMM lets technicians troubleshoot and remediate endpoints silently in the background over native WSS (`/ws/agent`) with zero MeshCentral dependency and full feature parity across **Windows**, **Linux**, and **macOS**.

<p align="center">
  <img src="images/background-tools-terminal.png" alt="Live Native ConPTY Background Management Suite Terminal" width="90%" />
</p>

---

## 1. Multi-Tab Native ConPTY / POSIX PTY & Pop-Out Windows (`/ws/terminal`)

*   **Parallel Multi-Tab Shell Bar (`MultiTabTerminalPanel`)**: Open multiple simultaneous shell tabs (`+ PowerShell`, `+ CMD`, `+ Bash`, `+ Zsh`) inside `BackgroundToolsModal`, keeping live PTY sessions mounted across Background Tools tab switches and toggling cleanly between **`NT AUTHORITY\SYSTEM` / `root`** and **`Logged-In User`** context (`runAs=system|user` enforced via `CreateProcessAsUserW` on Windows and console-user sandboxed shells on POSIX) over native Windows **ConPTY** (`CreatePseudoConsole`) and POSIX **`openpty()` / `forkpty()`** (`posix_pty.hpp`).
*   **Standalone Pop-Out Windows**: Pop out **Terminal** (`/popout/terminal/:deviceId`), **Interactive Remote Control** (`/popout/remote/:deviceId`), or **Ghost Session** (`/popout/ghost/:deviceId`) into independent browser windows for multi-monitor workflows.

---

## 2. Fast Reliable Binary File Transfers (`VFT1`, up to 2 GiB) & ACL Editor

*   **Lazy `2 MiB` Chunked Browser Staging (up to `2 GiB`)**: Uses `file.slice()` **2 MiB** chunks (`POST /api/devices/:id/files/chunked-upload/init`, `/chunk`, `/finalize`, `GET .../chunked-upload/status`) with incremental **SHA-256** verification, per-chunk retries, resume & cancel (`AbortController`), and live Stage-1 (browser->server) + Stage-2 (server->endpoint `assembling` / `pushing` progress via `GET /api/devices/:id/files/transfer-status/:uploadId`) so large transfers pass cleanly through Nginx, Caddy, Traefik, and Cloudflare Tunnel without hitting HTTP `413` limits.
*   **WebSocket Binary `VFT1` Streaming Protocol (`socketHub.ts`)**: Streams file data between the Vitrine server and endpoint agents over `/ws/agent` using binary **`VFT1` frames** (`256 KiB` default chunks with credit-based flow control `ft_open_write`/`ft_ack`/`ft_credit`/`ft_finish`/`ft_complete` and `ft_open_read`/`ft_meta`/`ft_credit`), incremental SHA-256 verification, native **`fs_list` / `fs_op`** JSON operations bypassing shell-stdout size caps, and **dedicated Windows & POSIX worker threads** so multi-gigabyte file transfers never block agent heartbeats, `rpc_exec`, or interactive PTY shells.
*   **Authenticated HTTP `Range` Streaming Downloads (`GET /api/devices/:id/files/chunked-download`)**: Supports byte-range requests (`Accept-Ranges: bytes`, `206 Partial Content`, `416` validation) and unbuffered streaming (`Cache-Control: no-transform`, `X-Accel-Buffering: no`) directly from endpoint `VFT1` streams.
*   **Full File Operations & ACL Editor (`GET`/`POST /api/devices/:id/files/permissions`)**: Create folders, rename, move, copy, delete, zip/unzip, execute remote binaries, and inspect/modify NTFS `icacls` or POSIX `chmod`/`chown` permissions (with symlink/`O_NOFOLLOW` & reparse-point safety).

---

## 3. Process Tree, Service Startup Types, Recursive Registry / `sysctl` / `defaults`, Scheduled Tasks & Startup Items

*   **Process Tree & Kill Tree (`GET /api/devices/:id/processes-tree`, `POST .../kill-tree`)**: Inspect parent/child hierarchies (PPID, binary path, command line, user, CPU/RAM) and terminate full process trees.
*   **Service Startup Type Editor (`POST /api/devices/:id/services/:name/startup-type`)**: Start/stop/restart services AND change startup types (`Automatic`, `Automatic (Delayed)`, `Manual`, `Disabled` on Windows; `systemd` enable/disable/mask + `journalctl` on Linux; `launchctl` on macOS).
*   **Cross-OS Config Editor**:
    *   **Windows**: Recursive Registry search (`POST /api/devices/:id/registry/search`) + full CRUD (`POST /api/devices/:id/registry/value-full`, `DELETE .../key`) supporting `REG_SZ`, `REG_EXPAND_SZ`, `REG_MULTI_SZ`, `REG_DWORD`, `REG_QWORD`, and `REG_BINARY`.
    *   **Linux / macOS (`GET /api/devices/:id/os-config`)**: Auto-swaps tab to **Linux `sysctl` & `/etc` Config Editor** or **macOS `defaults` & `.plist` Editor**.
*   **Rich Scheduled Tasks & Cross-OS Startup Programs**:
    *   Create, edit, run, enable/disable, and delete Windows Task Scheduler jobs, Linux `systemd` timers/`cron`, and macOS `launchd` jobs (`POST /api/devices/:id/tasks/create`, `PUT .../update`, `DELETE .../:name`).
    *   Manage Windows `Run`/`RunOnce`/Startup folders/`StartupApproved`, Linux XDG autostart/`systemd`, and macOS `LaunchAgents`/Login Items via `/api/devices/:id/startup-items`.

---

## 4. Mobile-Optimized PWA Mode & Desktop View Override

*   **Responsive Mobile PWA (`< 768px`)**: Automatically presents a compact mobile navigation bar (`Fleet`, `Devices`, `Alerts`, `Search`, `More`), responsive device filter grids, and touch-friendly action sheets — paired with a persistent **`Desktop View` / `Mobile View`** toggle saved across reloads.
