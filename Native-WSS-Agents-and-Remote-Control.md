# Native WSS Agents, Remote Control, Ghost Sessions & Migrations (`v3.0.0`)

Vitrine RMM **v3.0.0** operates **100% natively over persistent WebSockets (`/ws/agent` & `/ws/media/:sessionId`) with zero MeshCentral 2 dependency** across Windows, Linux, and macOS. MeshCentral 2 remains strictly optional for legacy migrations via the built-in **Agent Migration Hub**.

<p align="center">
  <img src="images/windows-agent-live.png" alt="Native Signed Windows Agent Installer Running Live on Windows 11" width="75%" />
</p>

---

## 1. Native Interactive Remote Control, Ghost Sessions & Server-Side Recording

*   **Shared Media Hub & `ffmpeg` VP8 Recorder (`/ws/media/:sessionId`, `mediaHub.ts`)**:
    *   Streams compressed JPEG video frames (`VMF1` framing) and mouse/keyboard/clipboard/control events directly between browser HTML5 `<canvas>` viewers (or standalone `/popout/remote/:deviceId` & `/popout/ghost/:deviceId` windows) and native endpoint agents over `/ws/agent`.
    *   **Automatic Server-Side `.webm` Recording (`session_recordings`)**: Pipes relayed video frames directly into server-side `ffmpeg` to produce playable VP8 `.webm` files in `data/recordings/` with SHA-256 checksums (zero browser `getDisplayMedia` prompt).
*   **Native Interactive Remote Control**:
    *   **Windows (`win_media.hpp`)**: `vitrine-companion.exe` (`LocalSystem` Service in Session 0) spawns an interactive console helper (`--media-helper`) across dual unidirectional Named Pipes (`_up`/`_dn`) with DPI awareness and **`TokenUIAccess = 1`**, capturing `winsta0\default` and `winsta0\winlogon` (UAC & lock/login screens) and injecting `SendInput` mouse/keyboard/SAS (`Ctrl+Alt+Del`).
    *   **Linux (`posix_media.hpp`)**: Runtime `dlopen` `libX11`/`libXtst` capture & scaled input on X11 sessions, plus fast Wayland detection reporting clear status (`unavailable` with instant fallback guidance to Ghost Session or PTY without blocking).
    *   **macOS (`posix_media.hpp` + `VitrineHelper.swift`)**: C++ `posix_media.hpp` streams view-only frames via `screencapture -x -t jpg -C` (interactive `CGEventPost` input injection and `ScreenCaptureKit` capture are not yet implemented), while `VitrineHelper` inspects Screen Recording permissions via `--check-permissions` (`CGPreflightScreenCaptureAccess`).
*   **Native Ghost Sessions (`mode: 'ghost'`) — Zero Physical Screen Disturbance**:
    *   **Windows**: Creates an isolated Win32 desktop (`CreateDesktopW`) inside the active session, launching `conhost.exe` (`cmd.exe` / `powershell.exe`) and GUI apps (`notepad.exe`, `taskmgr.exe`, `regedit.exe`, `control.exe`, `services.msc`) composited offscreen via `PrintWindow` while leaving the end-user's screen completely untouched.
    *   **Linux**: Spawns an isolated `Xvfb` virtual display + Ghost app launcher captured via `libX11`/`libXtst` with process-group cleanup (`0` orphaned `Xvfb` processes on close).
    *   **macOS**: Runs as a backstage PTY/shell multiplexer session over native WSS with zero disruption to the physical GUI desktop.
*   **Login-Screen Detection & Consent Timeout Handling**:
    *   Windows (`WTSSessionInfoEx` + `OpenInputDesktop`), Linux (`loginctl` `LockedHint`/`greeter`), and macOS (`ioreg` `CGSSessionScreenIsLocked`) report real lock/login screen state so unattended/locked endpoints apply policy-approved auto-allow rules cleanly and normalize consent timeout actions (`allow` / `autoconnect`).

---

## 2. Native 64-Bit UCRT Windows PE Agents & EV Code Signing Pipeline

Vitrine compiles **5 standalone 64-bit Windows PE executables** via **Clang + LLD + MinGW-w64 UCRT** (`ucrtbase.dll`, **6 PE sections** `[.text, .rdata, .data, .pdata, .rsrc, .reloc]`, zero `msvcrt.dll`, `LegalCopyright` PE key = `"GNU GPL v3"`):

| Native Executable Template | Purpose &amp; Execution Privilege |
| :--- | :--- |
| **`Install-VitrineAgent.exe`** | **Fleet Agent Installer** (`requireAdministrator`) — Safely stops/upgrades prior service entries, installs `vitrine-companion.exe` + `vitrine-tray.exe`, configures LAPS, and registers `VitrineAgent-Companion`. |
| **`VitrineCompanionSetup.exe`** | **Companion-Only Setup** (`requireAdministrator`) — Adds Vitrine WSS telemetry, remote media, and tray components without touching legacy agents. |
| **`VitrineQuickSupport.exe`** | **QuickSupport On-Demand App** (`asInvoker`) — Supports live **Ad-Hoc Elevation** over WSS via either **UAC Prompt (`ShellExecuteExW("runas")`)** or **Tech-Supplied Admin Credentials (`CreateProcessWithLogonW`)** with live privilege badges (`Standard User` vs `Elevated Admin`). |
| **`vitrine-companion.exe`** | **Background Windows Service** — Persistent WinHTTP WSS (`/ws/agent`) + HTTP fallback, multi-tab ConPTY shells, `--media-helper` interactive/Ghost capture, Event Log alerts, native `cmd.exe` batch, OTA self-update, and tray outbox/inbox bridging. |
| **`vitrine-tray.exe`** | **Desktop System Tray Helper** — Tracks Light/Dark theme, renders Visual Policy custom menu items, delivers chat & **Interactive Notice / Reboot Snooze Modals**, and queues `banner-ack-outbox.json` acknowledgements cleanly. |

*   **Expanded Code Signing Pipeline (`signing/index.ts`)**: Supports `none`, `bearer`, `x_api_key`, and custom header auth modes, configurable timeout (`30000ms` default), self-signed TLS toggle, `POST /api/signing/test-sign` live test verification, and **Auto Re-Sign + OTA Self-Update** (`GET /api/agent/ota-manifest`, `GET /api/agent/ota-binary/:platform`, `POST /api/devices/:id/ota-update`) with SHA-256 & `WinVerifyTrust` verification.

---

## 3. Unified C++17 POSIX Agents (`x86_64` / `arm64`), `.deb`/`.rpm` & macOS Universal CI + `.pkg`

<p align="center">
  <img src="images/linux-agent-live.png" alt="Vitrine Linux Theme-Aware Tray and GTK3 Support Menu Running on Ubuntu Desktop" width="80%" />
</p>

*   **Linux (`x86_64` & `arm64`, Desktop & Headless)**: Unified C++17 POSIX agent with runtime `dlopen` OpenSSL WSS, `forkpty` multi-tab terminals, X11/Xvfb Ghost media, `apt`/`dnf`/`pacman`/`snap`/`flatpak` inventory & 1-click uninstall, click-to-run **`.deb` / `.rpm` GUI packages** with GTK3 confirmation dialog, and headless `.sh` installers.
*   **macOS Universal CI & Linux-Native `.pkg` Builder (`macosPackageBuilder.ts`)**:
    *   GitHub Actions workflow (`.github/workflows/macos-agent.yml`) compiles universal (`arm64` + `x86_64`) C++ `vitrine-agent-macos-universal` (`screencapture` view streaming + PTY/shell Ghost) and Swift `VitrineHelper` (`NSStatusBar` tray, `NSAlert` dynamic/reboot banners reporting to `/api/agent/banner-ack`, `--check-permissions`) on `macos-latest` and attaches `vitrine-macos-universal.tar.gz` + `.sha256` to GitHub Releases.
    *   Vitrine caches this bundle in `data/macos-cache/` and dynamically generates tenant-branded `.pkg` (`xar!`) installers directly on Linux. A server-side `POST /api/agent/filevault-escrow` endpoint is also ready to store encrypted FileVault Personal Recovery Keys pushed by enrollment/remediation scripts.

---

## 4. Built-In Agent Migration Hub (`MigrationsHubView`)

*   **Cleanly Leave Legacy MeshCentral 2 Behind**: Structured around an extensible `MigrationProvider` interface (`GET /api/migrations/providers`, starting with `meshcentral2`):
    1. **Scan & Map** (`/api/migrations/meshcentral2/scan`): Connect to legacy MeshCentral 2 groups/devices and align Clients & Sites.
    2. **Batch Deploy** (`/api/migrations/meshcentral2/deploy`): Push EV-signed native Vitrine WSS agents over MeshCentral.
    3. **Live Health Gate** (`/api/migrations/meshcentral2/verify`): Confirms native `/ws/agent` WSS connection, `rpc_exec` response, and fresh telemetry before allowing removal.
    4. **Safe One-Click Uninstall** (`/api/migrations/meshcentral2/uninstall`): Executes silent `MeshAgent` teardown *through the verified native Vitrine WSS agent*, clearing `mesh_node_id` and marking endpoints `Native Vitrine`.
