# Native WSS Agents, Remote Control, Ghost Sessions & Migrations (`v3.4.0`)

Vitrine RMM **v3.4.0** operates **100% natively over persistent WebSockets (`/ws/agent` & `/ws/media/:sessionId`) with zero MeshCentral 2 dependency** across Windows, Linux, and macOS (authenticating endpoints via O(1) HMAC-SHA256 indexed `agent_token_hash`, Wire Protocol `v1`/`v2`/`v3`). MeshCentral 2 remains strictly optional for legacy migrations via the built-in **Agent Migration Hub**.

<p align="center">
  <img src="images/windows-agent-live.png" alt="Native Signed Windows Agent Installer Running Live on Windows 11" width="75%" />
</p>

---

## 1. Native Interactive Remote Control, Ghost Sessions & Server-Side Recording

<p align="center">
  <img src="images/remote-control-amt-ghost.png" alt="Native WSS Remote Control, Ghost Sessions, Intel AMT RFB KVM and SOL Console" width="90%" />
</p>

*   **Shared Media Hub & Resolution-Safe `ffmpeg` VP8 Recorder (`/ws/media/:sessionId`, `mediaHub.ts`, Session Recordings)**:
    *   Streams compressed JPEG video frames (`VMF1` framing) and mouse/keyboard/clipboard/control events directly between browser HTML5 `<canvas>` viewers (or standalone `/popout/remote/:deviceId` & `/popout/ghost/:deviceId` windows) and native endpoint agents over `/ws/agent`.
    *   **Admin Auto-Record & Technician Ad-Hoc Server-Side `.webm` Recording (`session_recordings`)**: Pipes relayed video frames directly into server-side `ffmpeg` (`libvpx` `.webm` in `data/recordings/` with SHA-256 verification and zero browser `getDisplayMedia` prompt). Uses resolution-safe video scaling & padding (`scale=w=min(iw\,W):h=min(ih\,H):force_original_aspect_ratio=decrease:force_divisible_by=2,pad=...`) so mid-session monitor or resolution changes never crash `ffmpeg`.
        *   **Admin Auto-Record (`session_recording_enabled = 1`)** automatically starts recording on session creation, governed by `session_recording_quality` (`480p_compact`, `720p_balanced`, `1080p_high`) and `session_recording_visual_indicator`.
        *   **Technician Ad-Hoc Recording (`Start`/`Pause`/`Resume`/`Stop`)**: Controlled live via `/ws/media/:sessionId` or `POST /api/remote-sessions/:sessionId/recording` even when Admin Auto-Record is OFF — unless hidden/locked by **Compliance Stealth Recording** (`session_recording_stealth_for_techs = 1`, which hides technician controls/indicator and returns `403` on pause/stop attempts).

<p align="center">
  <img src="images/session-recordings.png" alt="Session Recordings Archive Across Multi-OS Endpoints" width="88%" />
</p>

*   **Native Interactive Remote Control (Ninja / MeshCentral Feature Parity)**:
    *   **High-DPI Native Resolution & Live Quality Controls**: Backend media hub defaults to `12 FPS`, `75` JPEG quality, and `1920px` ceiling (`set_quality` supports `640px–3840px`, `2–24 FPS`, `30–95` JPEG quality; browser `Display / Quality` popover allows native endpoint resolution up to `4K / 3840px` width, `1920px`, `1280px`, `4–30 FPS`, `55–90` quality).
    *   **Viewport, Multi-Monitor, Clipboard & Special Keys**:
        *   **Fit Screen vs. `1:1` Pixels** scaling toggle, **Fullscreen** toggle, **View-Only** input-pause toggle, and **Lock Screen Now** (`POST /api/devices/:id/lock-screen`).
        *   **Multi-Monitor Enumeration & Switching (`select_monitor`)**: Switch between individual physical displays or `All Displays` across Windows, Linux X11/`Xrandr` + Wayland, and macOS `CGDisplay`.
        *   **Autotype Clipboard (`text_input`) & Clipboard Sync (`media_clipboard`)**: Type passwords/snippets directly as native keystrokes (working inside UAC & lock/login screens) or push/read remote clipboard text.
        *   **Special Keys Menu**: `Ctrl+Alt+Del` (Windows Session-0 `sas.dll` `SendSAS`), `Win / Super`, `Alt+Tab`, `Alt+F4`, `Ctrl+Shift+Esc`, `Ctrl+Alt+Backspace`, and `Print Screen`.
    *   **Windows (`win_media.hpp`)**: `vitrine-companion.exe` (`LocalSystem` Service in Session 0) spawns an interactive console helper (`--media-helper`) across dual unidirectional `FILE_FLAG_OVERLAPPED` Named Pipes (`_up`/`_dn`) with fail-closed DACL, clean cancellation/thread teardown (`hStopEvent` / `CancelIo`), DPI awareness, and **`TokenUIAccess = 1`**, capturing `winsta0\default` and `winsta0\winlogon` (UAC & lock/login screens) and injecting `SendInput` + `SendSAS` (`Ctrl+Alt+Del`).
    *   **Linux (`posix_media.hpp`)**: Runtime `dlopen` `libX11`/`libXtst`/`libXrandr` multi-monitor capture & shifted-key synthesis (`XKeycodeToKeysym`) with `4:2:0` chroma-subsampled JPEG encoding (`posix_jpeg.hpp`) on X11 sessions, plus native **Wayland Desktop Capture & Input Injection** across both **GNOME Wayland (`xdg-desktop-portal-gnome`)** and **KDE Plasma 6 (`xdg-desktop-portal-kde`)** via `org.freedesktop.portal.RemoteDesktop` + `ScreenCast`, GStreamer `pipewiresrc`, and persistent `0600` `restore_token` caching (`/home/<user>/.cache/vitrine-wayland-restore.token`), plus atomic `.new.$$` -> `mv -f` agent binary upgrades preventing `ETXTBSY` downtime/fallback.
    *   **macOS (`posix_media.hpp` + `VitrineHelper.swift`)**: `VitrineHelper` (`com.vitrine.<brand>.helper` user LaunchAgent) binds a peer-credential-verified (`getpeereid` UID check) local UNIX domain socket (`tray/outbox/capture-*.sock`) inside the active console Aqua session so **`ScreenCaptureKit`** (with CPU-backed `CGContext` JPEG encoding + automatic `CGDisplayCreateImage` / `CGWindowListCreateImage` software fallback on non-Metal / virtualized GPUs) streams continuous desktop frames smoothly alongside **`CGEventPost`** mouse/wheel/keyboard injection, `media_clipboard` pasteboard sync (`pbcopy`), and `--check-permissions` diagnostics (`CGPreflightScreenCaptureAccess` + `AXIsProcessTrusted`).
*   **Interactive Ghost Hidden GUI Sessions (`mode: 'ghost'`) — Zero Physical Screen Disturbance**:
    *   **Windows (`CreateDesktopW`, `1920x1080`)**: Creates an isolated Win32 desktop (`CreateDesktopW`) inside the active session (`1920x1080` default capture, `1280x720` when capped), composited offscreen via `PrintWindow` with recursive child-window/popup hit-testing (`RealChildWindowFromPoint` / `ChildWindowFromPointEx`), `WM_NCHITTEST` window dragging/close/min/max/menu interaction, and `WM_MOUSEWHEEL` scrolling — supporting real Control Panel (`control.exe`), Programs & Features (`appwiz.cpl`), `.msc` snap-ins (`services.msc`, `devmgmt.msc`, `diskmgmt.msc`, `compmgmt.msc`, `eventvwr.msc`), Task Manager (`taskmgr.exe`), Regedit (`regedit.exe`), `.msi`/`.exe` installers (`msiexec.exe`), Explorer, PowerShell, CMD, and the expanded `ALLOWED_GHOST_LAUNCH_APPS` allowlist while leaving the end-user's screen untouched.
    *   **Linux (`Xvfb` `1920x1080x24` + Isolated `dbus-daemon`)**: Spawns an isolated `Xvfb` virtual display (`1920x1080x24`, or `1280x720x24` when capped) with private `Xauthority` cookies, an isolated **`dbus-daemon --session`** bus for modern GTK4/Qt/Chromium GUI apps, window manager (`openbox`/`fluxbox`/`xfwm4`/`metacity`/`kwin_x11`), and Ghost app launcher (including built-in **`Gtk 3.0` / `Vte.Terminal`** fallback on minimal systems) with process-group cleanup (`0` orphaned `Xvfb` processes on close).
    *   **macOS**: Creates an interactive `forkpty` Ghost console (with clean ANSI CSI/OSC state-machine parsing) rendered into an offscreen JPEG framebuffer (`VMF1` frames) alongside full Backstage PTY terminals (`posix_pty.hpp` on `/ws/terminal`) with zero disruption to the physical Cocoa desktop.
*   **Server-Enforced Two-Way Remote Consent & Lock-Screen Detection**:
    *   Windows (`WTSSessionInfoEx` + `OpenInputDesktop`), Linux (`loginctl` key-value session parsing across `LockedHint`/`greeter`), and macOS (`ioreg` `CGSSessionScreenIsLocked`) report real lock/login screen state.
    *   Before opening an interactive desktop session (`POST /api/devices/:id/remote-session`), Vitrine evaluates policy consent rules (`consent_skip_roles`, `consent_skip_when_locked`, `consent_timeout_sec`, `consent_timeout_action`) and enforces single-use (`consumed_at`/`consumed_by`) live **Allow / Deny** prompts over WSS + task queue (`/api/devices/:id/remote-consent/request`, `/api/agent/consent-response`), rendered in native Win32, Linux GTK3, and macOS `.screenSaver`-level `NSPanel` windows, while keeping **Ghost Sessions** completely exempt.

---

## 2. Native 64-Bit UCRT Windows PE Agents & EV Code Signing Pipeline

Vitrine compiles **5 standalone 64-bit Windows PE executables** via **Clang + LLD + MinGW-w64 UCRT** (`ucrtbase.dll`, **6 PE sections** `[.text, .rdata, .data, .pdata, .rsrc, .reloc]`, zero `msvcrt.dll`, `LegalCopyright` PE key = `"GNU GPL v3"`):

| Native Executable Template | Purpose &amp; Execution Privilege |
| :--- | :--- |
| **`Install-VitrineAgent.exe`** | **Fleet Agent Installer** (`requireAdministrator`) — Safely stops/upgrades prior service entries, promotes `vitrine-companion.exe` into `%ProgramFiles%\<ServiceName>` with `hardenAdminOnlyAcl()`, installs `vitrine-tray.exe`, configures LAPS, and registers `VitrineAgent-Companion`. |
| **`VitrineCompanionSetup.exe`** | **Companion-Only Setup** (`requireAdministrator`) — Adds Vitrine WSS telemetry, remote media, and tray components without touching legacy agents. |
| **`QuickSupport-<ServiceName>.exe`** | **Single-Binary QuickSupport On-Demand App** (`asInvoker`, built from `vitrine-quicksupport-template.exe`) — Combines the session toolbar, companion, and tray UI into one standalone executable. Claims atomic single-use session codes (`409` on replay) and supports live **Ad-Hoc Elevation** (`remote:elevate`) over WSS via **UAC Prompt (`ShellExecuteExW("runas")`)** or **Tech-Supplied Admin Credentials** (`CreateProcessWithLogonW` + locked `ProgramData` staging + consent-only UAC + `--qs-dir`), or promotes via `--install-service` by downloading the signed fleet installer into `%ProgramFiles%\<ServiceName>`. |
| **`vitrine-companion.exe`** | **Background Windows Service** — Persistent WinHTTP WSS (`/ws/agent`) + HTTP fallback, multi-tab ConPTY shells, dedicated worker threads for `VFT1` file transfers & `rpc_exec`, `--media-helper` interactive/Ghost capture, Event Log alerts, native `cmd.exe` batch, OTA self-update, and hardened **`tray\inbox` / `tray\outbox`** IPC separation. |
| **`vitrine-tray.exe`** | **Desktop System Tray Helper** — Native Win32 Light/Dark Theme Parity (`AppsUseLightTheme` / `SystemUsesLightTheme` + `uxtheme.dll` `SetPreferredAppMode`/`FlushMenuThemes`/`SetWindowTheme` + owner-drawn dark `COMBOBOX` + `WM_SETTINGCHANGE`), renders Visual Policy custom menu items, delivers chat & **Interactive Notice / Reboot Snooze Modals**, and writes acknowledgements safely to `tray\outbox`. |

*   **Cross-OS Native Theme Parity (Admin Policy Precedence)**: Across Windows Win32 (`AppsUseLightTheme`/`SystemUsesLightTheme` + `uxtheme.dll` + dark `COMBOBOX`), macOS (`VitrineHelper` `NSApp.appearance` / `NSWindow.appearance` + `ThemeAwareEffectView` dynamic AppKit materials), Linux GNOME & KDE Plasma (`vitrine-tray.py` & `vitrine-install-confirm.py` probing XDG Desktop Portal `org.freedesktop.appearance.color-scheme` over Gio D-Bus, `org.gnome.desktop.interface`, `~/.config/kdeglobals`, and GTK3 `settings.ini`), and the Web UI (`prefers-color-scheme`), explicit admin policy (`theme_mode` / `tray_theme_mode` / `themeMode` set to `dark` or `light`) always overrides local OS preference while `system` tracks OS changes live.
*   **Expanded Code Signing Pipeline (`signing/index.ts`)**: Supports `none`, `bearer`, `x_api_key`, and custom header auth modes, configurable timeout (`30000ms` default), self-signed TLS toggle, `POST /api/signing/test-sign` live test verification, and **Per-OS Agent Binary Slots + Bidirectional OTA Self-Update** (`GET /api/updater/agent-slots`, `GET /api/agent/ota-manifest`, `GET /api/agent/ota-binary/:platform`, `POST /api/updater/push-agents`) with SHA-256 verification, Ed25519 manifest signatures, `WinVerifyTrust`, `.ota.prev` automatic self-rollback, and pre-update **Compatibility Warning Modals** listing endpoints below `v2.4.0`.

---

## 3. Unified C++17 POSIX Agents (`x86_64` / `arm64`), GNOME & KDE Plasma Desktops, & macOS `.pkg`

| Linux GNOME &amp; KDE Plasma Live SNI Trays | macOS Sonoma ScreenCaptureKit &amp; `VitrineHelper` |
| :---: | :---: |
| ![Vitrine Linux KDE Plasma Live Tray](images/linux-kde-agent-live.png) | ![Vitrine macOS Live ScreenCaptureKit &amp; Menu Bar](images/macos-agent-live.png) |

*   **Linux (`x86_64` & `arm64`, Desktop & Headless)**: Unified C++17 POSIX agent with runtime `dlopen` OpenSSL WSS, `forkpty` multi-tab terminals, dedicated `VFT1` file-transfer worker threads + FD-safe `openVerifiedDirFd()` (`O_RDONLY|O_DIRECTORY|O_NOFOLLOW` + `fchown`/`fchmod`) tray IPC (`0755` `tray/inbox` vs `0700` user-owned `tray/outbox`) & atomic `.new.$$` -> `mv -f` binary upgrades, X11 (`4:2:0` JPEG, `Xrandr` multi-monitor + shifted keys) + **GNOME / KDE Plasma 6 Wayland** PipeWire desktop capture, `Xvfb` (`1920x1080x24`) + isolated `dbus-daemon` + `Vte.Terminal` Ghost GUI, `apt`/`dnf`/`pacman`/`snap`/`flatpak` inventory & 1-click uninstall, click-to-run **`.deb` / `.rpm` GUI packages** (async `zlib.gzip` build) with theme-aware GTK3 confirmation (`vitrine-install-confirm.py`), AppIndicator + **`StatusNotifierItem` / `com.canonical.dbusmenu`** tray (`vitrine-tray.py` with XDG Portal / GNOME / `kdeglobals` theme parity and live post-install WSS icon & menu pushes), and headless `.sh` installers. Systemd units use `KillMode=process` paired with `systemd-run --user` tray relaunch so desktop trays survive daemon OTA updates seamlessly.
*   **macOS Universal CI & Linux-Native `.pkg` Builder (`macosPackageBuilder.ts`, `agentSlots.ts`)**:
    *   GitHub Actions workflow (`.github/workflows/macos-agent.yml`) compiles universal (`arm64` + `x86_64`, `-mmacosx-version-min=12.0`, with `-fno-vectorize -fno-slp-vectorize` on Apple Clang `x86_64` and matched versioned LibreSSL dyld loading + CommonCrypto digests) C++ `vitrine-agent-macos-universal` and Swift `VitrineHelper` (`NSStatusBar` Cocoa menu bar, `NSApp.appearance` + `ThemeAwareEffectView` dynamic AppKit materials, `.common` RunLoop timer scheduling, UNIX socket `ScreenCaptureKit` capture helper, floating `.screenSaver`-level `NSPanel` notice/reboot countdowns, `--check-permissions`) on `macos-15` (with manual `workflow_dispatch` fallback to `macos-14` when runner capacity is saturated), signs with Apple Developer ID Hardened Runtime (`codesign --force --options runtime --timestamp`, gated by `REQUIRE_APPLE_SIGNING=true` on releases/`agent-macos-v*` tags, or ad-hoc fallback), and publishes `vitrine-macos-universal.tar.gz` + `.sha256` + `agent-manifest.json` to full releases, targeted `agent-macos-v*` releases, and the rolling `alpha-agents` prerelease. Windows & Linux tarballs are published independently by `.github/workflows/agent-bundles.yml`.
    *   Vitrine stores active OS slot overrides under `$DATA_DIR/agent-slots/macos/` (falling back cleanly to `data/macos-cache/`, supporting optional `VITRINE_MACOS_PINNED_SHA256`), keeps prior working binaries intact across control-plane updates if macOS CI is queued (`pendingCiBuild` status without false OTA loops), dynamically builds tenant-branded `.pkg` (`xar!`) installers with proper `'application/octet-stream'` TOC types directly on Linux (`GUI Installer.app` + silent `installer -pkg` compatible), reloads `VitrineHelper` cleanly via `launchctl bootout/bootstrap/kickstart`, pushes live menu/icon changes via `0700` console-user-owned `tray/outbox`, and stores encrypted FileVault PRKs via `POST /api/agent/filevault-escrow`.

---

## 4. Built-In Agent Migration Hub (`MigrationsHubView`)

*   **Cleanly Leave Legacy MeshCentral 2 Behind**: Structured around an extensible `MigrationProvider` interface (`GET /api/migrations/providers`, starting with `meshcentral2`):
    1. **Scan & Map** (`/api/migrations/meshcentral2/scan`): Connect to legacy MeshCentral 2 groups/devices and align Clients & Sites.
    2. **Batch Deploy** (`/api/migrations/meshcentral2/deploy`): Push EV-signed native Vitrine WSS agents over MeshCentral.
    3. **Live Health Gate** (`/api/migrations/meshcentral2/verify`): Confirms native `/ws/agent` WSS connection, `rpc_exec` response, and fresh telemetry before allowing removal.
    4. **Safe One-Click Uninstall** (`/api/migrations/meshcentral2/uninstall`): Executes silent `MeshAgent` teardown *through the verified native Vitrine WSS agent*, clearing `mesh_node_id` and marking endpoints `Native Vitrine`.
