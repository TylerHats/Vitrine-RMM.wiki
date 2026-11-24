# MeshCentral 2, Native Win32 PE & C++17 POSIX Agents, WSS Transport & QuickSupport (`v2.8.0`)

Vitrine RMM combines native **WSS (`/ws/agent`) + HTTP fallback** agents (specialized C++17 WinHTTP PEs on Windows; unified C++17 `x86_64`/`arm64` Desktop & Headless binaries on Linux/macOS), click-to-run **`.deb` / `.rpm` GUI installers**, **QuickSupport (`/remote`)** OS auto-detection, 3-stage Authenticode signing, and optional **MeshCentral 2** federation for WebRTC KVM & Intel AMT CIRA.

<p align="center">
  <img src="images/windows-agent-live.png" alt="Native Signed Windows Agent Installer Running Live on Windows 11" width="75%" />
</p>

---

## 1. Persistent WSS `/ws/agent` Control Plane & Automatic HTTP Fallback

*   **Bi-Directional Agent WebSockets (`socketHub.ts`)**: Both Windows (`vitrine-companion.exe` via dynamic `WinHttpWebSocket*`) and POSIX C++17 native agents (`vitrine-agent` via runtime `dlopen` OpenSSL TLS/WSS) maintain persistent authenticated `/ws/agent` connections (`ws_connected = 1`, `agent_transport = 'wss'`) for instant telemetry pushes, `rpc_exec` script execution, and tray notifications **even when MeshCentral is offline or absent**.
*   **Automatic HTTP Check-In Fallback**: Whenever a proxy or firewall blocks WebSocket upgrades, agents fall back automatically to encrypted HTTP `POST /api/agent/checkin` + task polling (`agent_transport = 'http'`) and seamlessly resume WSS when available.

---

## 2. Native 64-Bit UCRT Windows PE Agents & Clean 6-Section Pipeline

Rather than serving `.ps1` downloaders to end-users or technicians, Vitrine v2.8.0 compiles **5 clean standalone 64-bit Windows PE executables** using **Clang + LLD + MinGW-w64 UCRT** (`ucrtbase.dll`, **exact 6 PE sections** `[.text, .rdata, .data, .pdata, .rsrc, .reloc]`, zero `msvcrt.dll`, zero `VirtualProtect`/`VirtualQuery` imports, custom per-policy multi-DPI icon & `VERSIONINFO` resources injected by `windowsPeBuilder.ts`):

| Native Executable Template | Purpose &amp; Execution Privilege |
| :--- | :--- |
| **`Install-VitrineAgent.exe`** (`vitrine-installer-template.exe`) | **Modern Fleet Agent Installer** (`requireAdministrator`) — Stops any prior service entry cleanly for zero-lock in-place upgrades, optionally installs MeshAgent (non-fatal if unavailable), deploys `vitrine-companion.exe` + `vitrine-tray.exe`, configures LAPS, enrolls hardware, and registers `VitrineAgent-Companion`. |
| **`VitrineCompanionSetup.exe`** (`vitrine-companion-setup-template.exe`) | **Companion-Only Setup** (`requireAdministrator`) — Adds Vitrine telemetry, WSS transport, chat, reboot snooze, and self-healing companion components onto endpoints. |
| **`VitrineQuickSupport.exe`** (`vitrine-quicksupport-template.exe`) | **On-Demand QuickSupport App** (`asInvoker`, no admin required) — Launches temporary support access from `/remote` using custom QuickSupport portal branding/icons and clean user-level tray/companion cleanup on exit. |
| **`vitrine-companion.exe`** (`vitrine-companion-template.exe`) | **Background Windows Service** — Maintains persistent **WinHTTP WSS (`/ws/agent`)** + HTTP fallback, executes live `rpc_exec` PowerShell tasks, collects SMBIOS/DIMM/CPU/volume/NIC/BitLocker/`Uninstall` software (`300` entries), and bridges two-way `unreadChats` / `tray_notify` items atomically to the desktop tray. |
| **`vitrine-tray.exe`** (`vitrine-tray-template.exe`) | **Desktop System Tray Helper** — Tracks Windows Light/Dark system theme automatically (or enforces policy `light`/`dark` override), renders a circular **Online / Connecting / Offline** status dot alongside custom client icons, and delivers live chat + reboot snooze HUDs. |

All executables embed per-client / per-site / per-role / QuickSupport branding config (`companion-config.json` and `PE RT_RCDATA`) and multi-resolution `.ico` resources cropped cleanly with `IconCropModal`.

---

## 3. Unified C++17 POSIX Agents (`x86_64` / `arm64`) & Native `.deb` / `.rpm` GUI Packages (`v2.8.0`)

Vitrine replaces script-only Linux agents with a unified **C++17 native POSIX agent** (`backend/posix-agent/`) alongside pure-Node `.deb` (`dpkg-deb`) and RPMv3/CPIO `.rpm` builders (`linuxPackageBuilder.ts`) and cross-distro tray/service templates:

<p align="center">
  <img src="images/linux-agent-live.png" alt="Vitrine Linux Theme-Aware Tray and GTK3 Support Menu Running on Ubuntu Desktop" width="80%" />
</p>

*   **Desktop Workstation vs. Headless Linux Server Binaries**:
    *   **Desktop Binaries (`vitrine-agent-linux-x86_64`, `vitrine-agent-linux-arm64`)**: Paired with click-to-run **`.deb` and `.rpm` GUI installers** containing AppStream `metainfo.xml`, `.desktop` launchers, brand icons, systemd unit, GTK3/SNI tray, and a post-install **GTK3 "Installation Complete" confirmation window** (`vitrine-install-confirm.py`) whose desktop session is resolved via `SUDO_USER`, `loginctl list-sessions`, and `/run/user/*/wayland-*` / `bus` sockets (supporting Wayland GUI package managers without `SUDO_USER`).
    *   **Headless Server Binaries (`vitrine-agent-linux-headless-x86_64`, `vitrine-agent-linux-headless-arm64`)**: Compiled with `-DVITRINE_HEADLESS_ONLY` and zero desktop/GTK GUI footprint for server `.deb`, `.rpm`, and `.sh` installs.
    *   **macOS Universal (`vitrine-agent-macos-universal`)**: Compiles natively on macOS (`-arch arm64 -arch x86_64`) or on Linux via optional `osxcross` (`oa64-clang++`/`o64-clang++` + `lipo`) or `backend/posix-agent/prebuilt/` CI artifact passthrough (since Apple's proprietary `MacOSX.sdk` cannot be redistributed in public Linux Docker images).
*   **Cross-Distro Linux Inventory & Session Accuracy**: Resolves logged-in desktop usernames accurately via `loginctl list-sessions` / `id -nu` (avoiding raw UID strings like `"1000"` on Ubuntu 24+/26), collects SMBIOS DMI/chassis/VM metadata, `/proc/stat` CPU, RAM/disk/network rates, LUKS status, and OS packages (`dpkg-query` / `rpm` / `pacman`).
*   **Theme-Aware GTK3 Tray (`vitrine-tray.py`)**: Uses `AyatanaAppIndicator3 -> AppIndicator3 -> Gio.DBus StatusNotifierItem -> Gtk.StatusIcon` with XDG Portal/GNOME/KDE Light/Dark theme tracking, circular status dot, Endpoint Status, Message IT Support, and Reboot Prompt dialogs.

---

## 4. OS-Auto-Detecting QuickSupport Portal (`/remote`) & 3-Stage EV Authenticode Pipeline

<p align="center">
  <img src="images/quicksupport-portal.png" alt="Vitrine QuickSupport On-Demand Portal" width="82%" />
</p>

*   **Visitor OS Auto-Detection (`/remote`)**: `QuickSupportPortalView` detects Windows, macOS, or Linux automatically via `navigator.userAgent` and highlights the matching download workflow. For Linux & macOS, it provides both a direct **`.sh` download** and a **`curl` / `wget` fallback terminal one-liner** (`(command -v curl >/dev/null 2>&1 && curl -fsSL ... || wget -qO- ...) | bash`) alongside clear launch steps.
*   **Multi-Instance MeshCentral 2 Federation (`POST /api/mesh-servers`)**: Optional 3-option token onboarding, federated server discovery, bidirectional group sync (`POST /api/meshcentral/sync`), WebRTC KVM, Headless Ghost desktops, Intel AMT/vPro CIRA, and 5-tier peer WoL.
*   **3-Stage Authenticode & RFC 3161 Pipeline (`POST /sign`)**: Signs native core binaries (`data/signed-agents/`), companion/tray executables, outer installers, and dynamic PowerShell runbooks with strict verification when enabled.
