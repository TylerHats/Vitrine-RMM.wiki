# MeshCentral 2 Federation, Native Win32 PE Agents & Signing Pipeline (`v2.7.0`)

Vitrine RMM pairs **MeshCentral 2**'s battle-tested low-level agent transport, WebRTC KVM, and Intel AMT CIRA with Vitrine's native 64-bit UCRT Windows PE binaries, **QuickSupport Client Portal (`/remote`)**, multi-instance federation, and 3-stage Authenticode EV signing pipeline.

<p align="center">
  <img src="images/windows-agent-live.png" alt="Native Signed Windows Agent Installer Running Live on Windows 11" width="75%" />
</p>

---

## 1. Multi-Instance MeshCentral 2 Federation & Bidirectional Sync

*   **3-Option Primary Engine Onboarding**: Connect via Web UI Login Keys, the built-in WebSocket token generator (supporting 2FA/TOTP without saving passwords), or `meshctrl.js` CLI (`POST /api/mesh-servers/generate-token`).
*   **Federated Multi-Server Discovery (`GET` / `POST /api/mesh-servers`)**: Federate multiple MeshCentral 2 clusters under one pane of glass (`POST /api/mesh-servers/test-discover`, `POST /api/mesh-servers/import`).
*   **Bi-Directional Group Sync (`POST /api/meshcentral/sync`)**: Mirrors MeshCentral device groups with Vitrine client tenants cleanly and surfaces conflict alerts.

---

## 2. Native 64-Bit UCRT Windows PE Agents & Clean 6-Section Pipeline

Rather than serving `.ps1` downloaders to end-users or technicians, Vitrine v2.7.0 compiles **5 clean, statically C++ standalone 64-bit Windows PE executables** using **Clang + LLD + MinGW-w64 UCRT** (`ucrtbase.dll`, **exact 6 PE sections** `[.text, .rdata, .data, .pdata, .rsrc, .reloc]`, zero `msvcrt.dll`, zero `VirtualProtect`/`VirtualQuery` imports, custom per-policy multi-DPI icon & `VERSIONINFO` resources injected by `windowsPeBuilder.ts`):

| Native Executable Template | Purpose &amp; Execution Privilege |
| :--- | :--- |
| **`Install-VitrineAgent.exe`** (`vitrine-installer-template.exe`) | **Modern Fleet Agent Installer** (`requireAdministrator`) — Stops any prior service entry cleanly for zero-lock in-place upgrades, downloads EV-signed MeshCentral core binary + `vitrine-companion.exe` + `vitrine-tray.exe`, configures LAPS, enrolls hardware, and registers `VitrineAgent-Companion`. |
| **`VitrineCompanionSetup.exe`** (`vitrine-companion-setup-template.exe`) | **Companion-Only Setup** (`requireAdministrator`) — Adds Vitrine telemetry, chat, reboot snooze, and self-healing companion components onto endpoints already running MeshAgent. |
| **`VitrineQuickSupport.exe`** (`vitrine-quicksupport-template.exe`) | **On-Demand QuickSupport App** (`asInvoker`, no admin required) — Launches temporary support access from `/remote` using custom QuickSupport portal branding/icons and clean user-level tray/companion cleanup on exit. |
| **`vitrine-companion.exe`** (`vitrine-companion-template.exe`) | **Background Windows Service** — Collects SMBIOS system/BIOS/DIMMs, Registry CPU, fixed volumes, NICs, BitLocker state, `Uninstall` software inventory (`300` deduplicated entries), runs offline queued tasks, and bridges two-way `unreadChats` / `tray_notify` items atomically to the desktop tray. |
| **`vitrine-tray.exe`** (`vitrine-tray-template.exe`) | **Desktop System Tray Helper** — Tracks Windows Light/Dark system theme automatically (or enforces policy `light`/`dark` override) across tray menus and modals, renders a crisp circular **Online / Connecting / Offline** status dot alongside custom client/tier icons, handles live end-user support chat notifications/replies (`POST /api/agent/chat`), and displays policy-governed reboot snooze & countdown HUDs. |

All executables embed per-client / per-site / per-role / QuickSupport branding config (`companion-config.json` and `PE RT_RCDATA`) and multi-resolution `.ico` resources cropped cleanly with `IconCropModal`.

---

## 3. Cross-Distro Linux Companion & Theme-Aware Tray Parity (`v2.7.0`)

Vitrine delivers full **Windows feature parity on Linux endpoints** across Debian/Red Hat/Arch root bases via modular Python services generated dynamically in [`installerGenerator.ts`](../Vitrine-RMM/blob/main/backend/src/services/agent/installerGenerator.ts) and [`linuxAgentTemplates.ts`](../Vitrine-RMM/blob/main/backend/src/services/agent/linuxAgentTemplates.ts):

<p align="center">
  <img src="images/linux-agent-live.png" alt="Vitrine Linux Theme-Aware Tray and GTK3 Support Menu Running on Ubuntu Desktop" width="80%" />
</p>

*   **Cross-Distro Installer & LAPS Support**: Detects **`Debian / Ubuntu`** (`apt`, `sudo` group), **`RHEL / Fedora / Rocky / Alma`** (`dnf`/`yum`, `wheel` group, `/var/run/reboot-required` / `needs-restarting` check), and **`Arch / Manjaro`** (`pacman`, `wheel` group, kernel version drift check). Uses pure-Python HTTP fallback automatically when `curl` is absent (`has_curl: false`).
*   **Systemd Companion Daemon (`vitrineagent-companion.service`)**: Collects atomic `/proc/stat` CPU usage, SMBIOS DMI/chassis/VM detection, `lsblk` / `lspci` / `ip` hardware inventories, software package lists (`dpkg-query` / `rpm` / `pacman`), pending OS reboot flags, and routes two-way `unreadChats` / `tray_notify` updates via `agent-status.json` + inbox/outbox IPC.
*   **Theme-Aware GTK3 Tray & Dialogs (`vitrine-tray.py`)**: Automatically picks **`AyatanaAppIndicator3` -> `AppIndicator3` -> native `Gio.DBus` `StatusNotifierItem` (`com.canonical.dbusmenu`) -> `Gtk.StatusIcon`** for Wayland GNOME, KDE Plasma, XFCE, and X11 trays. Tracks **XDG Desktop Portal `color-scheme`**, GNOME `gsettings`, KDE `kdeglobals`, and GTK3 theme settings in real time (or honors explicit policy `light`/`dark` overrides), draws smooth anti-aliased circular **Online / Connecting / Offline** status dots in pure Python, raises desktop notifications for incoming technician messages, and provides native GTK3 **Endpoint Status**, **Message IT Support**, **Custom Info**, **Reboot Prompt**, and **non-root QuickSupport** windows — while skipping tray launch cleanly on headless servers.

---

## 3. QuickSupport Portal (`/remote`) & 3-Stage EV Authenticode Pipeline

<p align="center">
  <img src="images/quicksupport-portal.png" alt="Vitrine QuickSupport On-Demand Portal" width="82%" />
</p>

*   **3-Stage Authenticode & RFC 3161 Pipeline (`POST /sign`)**:
    1. **Core Agent Binary Caching**: Signs and verifies the native MeshCentral core executable once under `data/signed-agents/` (`GET /api/agent/mesh-binary`).
    2. **Companion & Tray Signing**: Signs `vitrine-companion.exe` and `vitrine-tray.exe` with client/policy branding before delivery (`GET /api/agent/binary`).
    3. **Outer Installer / Script Signing**: Signs `Install-VitrineAgent.exe`, `VitrineQuickSupport.exe`, and dynamic PowerShell automation scripts before live execution (`wrapPowerShellExecutionIfSigningEnabled()`), enforcing `Get-AuthenticodeSignature -Status Valid` when `code_signing_strict_verify` is enabled.

---

## 4. Remote Control, Headless Ghost Sessions, Intel vPro/AMT & 5-Tier Peer WoL

*   **Interactive KVM, View-Only, Headless Ghost & vPro KVM (`POST /api/devices/:id/remote-session`)**: Launches isolated MS2 sharing links for `interactive` DXGI/PipeWire/ScreenCaptureKit desktop, `ghost` background sessions, `view_only`, and hardware `amt_kvm` (rejecting non-Intel AMD/ARM endpoints cleanly with HTTP `400`).
*   **Intel AMT / vPro CIRA (`POST /api/devices/:id/provision-amt`)**: Deduplicates AMT hardware controllers onto the OS endpoint record (`intel_amt_enabled = 1`).
*   **5-Tier Subnet-Peer Wake-on-LAN (`POST /api/devices/:id/wake-on-lan`, `POST /api/devices/:id/enable-wol`)**: Escalates from Direct Cloud CIRA -> Same-Tenant Peer AMT -> Directed Subnet Peer WoL Broadcast -> Historical Roaming Subnet Relay -> Peer ARP/ICMP handshake check.
