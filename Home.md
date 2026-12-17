# Vitrine RMM Documentation (`v3.5.0`)

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, modular, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform running **100% natively over WSS (`/ws/agent`, `/ws/media`, `/ws/terminal`) with zero MeshCentral dependency** — featuring **Passkeys (WebAuthn/FIDO2)** & **SCIM 2.0** identity lifecycle, **CIS Level 1 Benchmarks + QBR compliance scorecards**, offline-safe **Just-in-Time (JIT) Admin Elevation**, **H.264 + WebCodecs** Interactive Remote Control with **Block User Input**, **Blank User Screens**, & **Hierarchical Screen Hold Themes**, Win32/Xvfb/macOS Ghost Sessions with server-side WebM recording, encrypted OEM Hardware Warranty APIs with manual overrides, multi-OS C++17 & Swift agents, per-site Relay Agents, Redfish OOB, and built-in Agent Migration tooling.

<p align="center">
  <img src="images/fleet-dashboard.png" alt="Vitrine RMM Fleet Dashboard" width="90%" />
</p>

---

## 📚 Documentation Index

### 1. Getting Started & Security Architecture
*   [**Installation & Setup**](Installation-and-Setup) — Node.js `>=20.19.0` (22 LTS recommended), automated bare-metal `ffmpeg`/`openssl`/`ca-certificates` setup, hardened `vitrine` system user + `systemd` sandboxing (`ProtectSystem=strict`, `VITRINE_DISABLE_GIT_SELF_PULL=true`), `/usr/local/bin/vitrine-setup-code` & `VITRINE_SETUP_CODE` first-run admin bootstrap, Clang + LLD + MinGW-w64 UCRT Windows PE & Linux `x86_64`/`arm64` C++17 toolchains, hardened multi-arch Docker Compose deployment (`read_only: true`, `cap_drop: [ALL]`, Docker Secrets `VITRINE_MASTER_KEY_FILE`, persistent `/app/data/agent-slots/` for UI agent updates), **MeshCentral-free OOBE**, live **Reverse Proxy Self-Test Suite**, **Feature Modules** toggles, **OEM Hardware Warranty APIs**, **Upgrading to v3.5.0** (`Schema v24`), and selective data-retention **`uninstall.sh`** (`--keep-vault`, `--export-backup` `.tar.gz`, & pre-teardown `--remove-agents`).
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, async `crypto.scrypt` & `authEpoch` + DB metadata generation caching, **Passkeys (WebAuthn / FIDO2)**, **SCIM 2.0 (`/scim/v2/*`) User/Group Provisioning**, OpenID Connect (`S256 PKCE`) SSO, **22-permission RBAC** (incl. `laps:reveal`, `remote:elevate`, `devices:manage`) & scoped API keys, **Super-Admin-Configurable Dual-Control (Four-Eyes) Approval Workflows** (per-action & per-script rules, self-protecting `dual_control_config`, 3-layer anti-lockout + break-glass), **CIS Level 1 Benchmarks** (`cis-windows-l1`, `cis-linux-l1`, `cis-macos-l1`) & QBR integration, offline-safe **Just-in-Time (JIT) Admin Elevation** with MFA step-up & auto-rollback, **HMAC-SHA256 Hash-Chained Audit Logs (`v2:`) + WORM SIEM (`json`/`cef`/`splunk_hec`) & External Chain Anchoring**, `sessionTokenHash`-bound ephemeral `?ticket=` / `amtToken` WebSocket auth, Windows `CreateProcessAsUserW` `runAs=user` ACL sandboxing + `%ProgramFiles%` protection, POSIX FD-safe `openVerifiedDirFd()` tray IPC + atomic upgrades, QuickSupport `t-quicksupport` isolation, High-Priority Direct SMTP Routing, RFC 6238 Step-Up MFA + `hmac:` recovery codes, AES-256-GCM Secret Vault (HKDF subkeys + `VITRINE_MASTER_KEY_FILE`), Authenticode PKCS#7 checks, SSRF & TLS hardening, modular Guest Access Portal, and Cyber Isolation.
*   [**Offboarding & Data Archive Vault**](Offboarding-and-Archive-Vault) — Clean endpoint/client offboarding (optionally Dual-Control gated via `device_offboard`), **Per-Site Relay `409` Offboarding Protection Guard**, Data Archive Vault retention, deleted-tenant tombstone quarantine, and permanent MFA-gated purge controls.

### 2. Governance, Native WSS Agents, Remote Control & Infrastructure
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — 4-tier cascading policy engine (`Global → Client → Site → Device Role`), **Hierarchical Screen Hold Themes** (`black`, `branded_message`, or looping up-to-25MB MP4/WebM `video` clips for remote screen blanking), **Cross-OS Light/Dark Theme Parity** (admin `theme_mode` / `tray_theme_mode` / `themeMode` overriding OS preference across Win32, macOS `VitrineHelper`, Linux GNOME/KDE, and Web UI), **Server-Enforced Two-Way Remote Consent** controls (single-use approval, timeout, allow/deny timeout action, lock/sign-in detection, configurable device role skips, Ghost Session exemption), **Live WSS Post-Install Tray Branding & Menu Push** (syncing custom icons & canonical `TrayMenuItem` actions without reinstalling), **Visual Dynamic Notice & Reboot Snooze Banner Designer**, **Windows Event ID Alerting**, Script-to-Custom-Field conditions, and stateful alerts with **PSA Ticket Auto-Close**.
*   [**Native WSS Agents, Remote Control, Ghost Sessions & Migrations**](Native-WSS-Agents-and-Remote-Control) — Zero-MeshCentral **Native Interactive Remote Control** with **H.264 Over `/ws/media` + Browser WebCodecs (`Auto H.264 / JPEG` vs `Force JPEG`)**, **`30 FPS` cap & live FPS counter**, **Show Remote Endpoint Cursor** & persisted **Local Cursor Style** (`Crosshair`/`Arrow`/`Dot`/`Hidden`), **Block User Input & Blank User Screens** (with `WDA_EXCLUDEFROMCAPTURE` / `NSWindow.sharingType = .none` + Hold Theme video/card rendering + auto-release on disconnect), **Ninja/MeshCentral parity** (native resolution up to `3840px`, Fit-to-Screen vs `1:1` Pixels, Fullscreen, Multi-Monitor `select_monitor`, Autotype Clipboard + sync, Special Keys incl. Session-0 `SendSAS` `Ctrl+Alt+Del`, Lock Screen Now, View-Only; Windows Session-0 -> Console `TokenUIAccess`, Linux X11/`Xrandr` shifted-key & **Wayland XDG Desktop Portal `RemoteDesktop`/`ScreenCast` PipeWire**, macOS **`ScreenCaptureKit`**), **Interactive Ghost Hidden GUI Sessions** (Win32 `CreateDesktopW` `1920x1080` + `ChildWindowFromPointEx`/`WM_NCHITTEST`/`WM_MOUSEWHEEL` for `control.exe`/`appwiz.cpl`/`.msc`/`.msi`; Linux `Xvfb` `1920x1080x24` + isolated `dbus-daemon`; macOS Backstage PTY + `forkpty` Ghost canvas), **Admin Auto-Record + Tech Ad-Hoc `.webm` Recording** (`Start`/`Pause`/`Resume`/`Stop`, stealth mode, resolution-safe `ffmpeg`), **Native OS Theme Parity**, **single-binary QuickSupport (`QuickSupport-<ServiceName>.exe`)** with self-elevation & `409` claim defense, GitHub Actions **per-OS agent bundle CI** (`agent-bundles.yml` + `macos-agent.yml` with `macos-15`/`macos-14` runner dispatch, Apple Developer ID Hardened Runtime signing, `agent-<os>-v*` scoped releases & `alpha-agents`) + FileVault PRK escrow, and **Agent Migration Hub**.
*   [**Network Discovery, Relays, Redfish OOB & Virtualization**](Network-Discovery-and-Topology) — Per-Site Primary/Fallback Relay Agents with automatic failover, relay-routed **SNMPv2c/v3 L2 LLDP/CDP/VLAN Topology**, relay-routed **DMTF Redfish (iDRAC/iLO/BMC)** inspection & power actions, **Proxmox VE / VMware vSphere / Hyper-V** management, and opt-in **Native Intel vPro / AMT CIRA MPS (`:4433`)** with browser **RFB 3.8/4.0 `<canvas>` KVMR**, **`@xterm/xterm` Serial-Over-LAN (`SOL`)**, and `boot_sol` BIOS redirect.
*   [**Backups, Updates & Maintenance**](Backups-Updates-and-Maintenance) — **Streaming V3 AES-256-GCM `.vrmm-backup.gz` (`VRMMENC2` chunked AEAD + streaming USTAR tar + gzip + `VRMMENC1` compat, Schema `v23`, `.vault-key.json` + `agent-update-signing.key` atomic restore order)** control-plane backups with DR keys (`VITRINE_MASTER_KEY_FILE`), **Split Control Plane vs. Per-OS Agent Binary Slots (`Windows`, `Linux`, `macOS` under `$DATA_DIR/agent-slots/`, Docker UI agent updates, manual `.tar.gz` upload, `.prev` rollback & Pre-Update Compatibility Warning Modal `< v2.4.0`)**, **Pre-DB Boot Watchdog Rollback (`checkPendingBootWatchdogBeforeDb()`)** & endpoint `.ota.prev` recovery, **Per-Client/Site Agent Rollout Policies & Version Pinning**, Windows PE & macOS signing, **Modular Endpoint Restic Backups** with **Restore Path Hardening** & Granular File Browser (`restic ls --json`), Step-Up MFA key escrow, and Maintenance Windows.

### 3. Operations, Background Tools, Telemetry & Integrations
*   [**Silent Background Management Suite**](Background-Management-Suite) — Multi-tab `@xterm/xterm` **ConPTY / `forkpty` PTY terminals** + standalone **Pop-Out Windows**, **Fast Reliable Binary File Transfers (`VFT1` `256 KiB` WSS frames with credit flow control, SHA-256, `fs_list`/`fs_op`, dedicated worker threads, lazy `file.slice()` `2 MiB` chunked browser staging up to `2 GiB` with resume/retry/cancel + `/transfer-status/:uploadId`, and HTTP `Range` downloads)** + ACL editor, Process Tree & Kill Tree, Service Startup Type editor, Recursive Windows Registry search & CRUD / Linux `sysctl` / macOS `defaults`, Rich Scheduled Task CRUD, Cross-OS Startup Items, and **Mobile PWA mode** with persistent Desktop View toggle.
*   [**Patch Management, OEM Warranty/Drivers & Shadow IT**](Patch-Management-and-Deployments) — **OEM Hardware Warranty Lookup APIs** (`Dell TechDirect`, `Lenovo`, `HP` + **Edit Manually** override & honest `Unknown` fallback), Vault-encrypted Windows OS Product Key reveal, real **NVMe/SATA SMART** disk health, **Native OEM Driver & Firmware Platforms** (Dell `dcu-cli.exe`, Lenovo `LSUClient`, HP `HPIA`/`HPCMSL`, Linux LVFS `fwupdmgr`), Linux `apt`/`dnf`/`pacman`/`snap`/`flatpak` inventory, `kb_blacklist`-enforced 3rd-party auto-patching (`winget`/`brew`/`apt`/`dnf`), **1-click silent software uninstall**, Pending Reboot triggers, Defender + 3rd-party AV/EDR, **OSV.dev** Linux package CVE tracking (`VITRINE_OSV_ENABLED`), and modular **Shadow IT** detection.
*   [**Self-Healing, Script Versioning & Automations**](Self-Healing-and-Automations) — Condition watchdogs with circuit-breaker flap protection, **Script Version History, Diff & Rollback**, native `cmd.exe /d /c` batch execution, expanded **Script-to-Custom-Fields** (`VITRINE_CF_SET`, JSON stdout, regex), Scheduled Cron Automations, and modular Runbooks/SOPs.
*   [**Two-Way PSA, Bidirectional ITFlow, QBR PDFs & REST API**](Two-Way-PSA-and-REST-API) — **Bidirectional ITFlow** setup wizard & asset/ticket sync, HaloPSA/ConnectWise/Autotask/Syncro/Zammad adapters with **PSA auto-close**, **NinjaRMM-style Global Search (`Ctrl+K`)**, server-side **`pdfkit` Executive QBR PDFs** with scheduled delivery, and REST/WebSocket reference.

---

## 🧩 Modular Feature Architecture (`Settings -> Feature Modules`)

Global Administrators can enable or disable optional platform subsystems dynamically without cluttering workflows (disabled modules hide UI tabs/routes and return HTTP `403` for non-admin API requests):

| Module Key | Feature Area | Default State | Notes |
| :--- | :--- | :--- | :--- |
| `virtualization` | Hypervisors & Virtualization | **ON** | Proxmox VE, VMware vSphere/ESXi, Microsoft Hyper-V |
| `network_topology` | Network, L2 Topology & Redfish OOB | **ON** | SNMP LLDP/CDP/VLANs, appliances, Dell iDRAC / HPE iLO / BMC |
| `backups` | Endpoint Backup & Recovery | **OFF** *(Opt-In)* | Restic-backed endpoint backups & restore |
| `documentation` | Runbooks & Knowledge Base | **OFF** *(Opt-In)* | Built-in technical wiki & vault secret blocks |
| `psa_ticketing` | Built-In PSA Tickets & Time Tracking | **OFF** *(Opt-In)* | Internal service desk queue (outside external PSA sync) |
| `guest_access` | Guest & Vendor Access Portal | **OFF** *(Opt-In)* | Time-limited `/guest` remote links with approval/MFA gates |
| `shadow_it` | Shadow IT & Rogue Tool Detection | **OFF** *(Opt-In)* | Portable binary & unauthorized remote-tool scanner |
| `intel_amt` | Intel vPro / AMT Out-of-Band Engine | **OFF** *(Opt-In)* | Requires explicit CIRA MPS FQDN, TLS cert & MEBx policy |

---

## 💡 High-Level Architecture Overview

```mermaid
graph TD
    Client["Managed Endpoints<br/>(Win32 UCRT PE / Linux C++17 .deb,.rpm,.sh / macOS Universal .pkg)"] -->|Native WSS /ws/agent & /ws/media| API["Vitrine RMM Fastify API"]
    Relay["Per-Site Primary & Fallback Relay Agents"] -->|LAN SNMP L2, Redfish & Subnet Probes| API
    Appliances["Hypervisors & OOB<br/>(Proxmox / ESXi / Hyper-V / Redfish / Optional AMT :4433)"] -->|Direct, Relay & CIRA MPS| API
    IdP["Enterprise OIDC IdP (Authentik / Okta / Entra ID)"] <-->|Auth Code + S256 PKCE| API
    UI["Modular React 18 SPA & Mobile PWA<br/>(Pop-Out PTY/Remote/Ghost, /remote, /guest)"] -->|REST, /ws/media & /ws/terminal| API
    API --> DB[("SQLite WAL Database (Schema v24 + FTS5)")]
    API --> Vault[("AES-256-GCM Vault, Audit Chain v2, SIEM & Dual-Control")]
    API --> Media["WSS Media Relay + ffmpeg WebM Recorder"]
    API --> Policy["4-Tier Policy, Live WSS Tray/Banner Push & Event ID Engine"]
    API --> Ops["Modules: Restic Backups, Shadow IT, QBR PDFs & Migrations Hub"]
    API -->|EV Authenticode| Signer["Auto Re-Sign, Channel Updater & Agent Rollout Engine"]
    API <-->|Bidirectional Assets, Tickets, Replies & Auto-Close| PSA["ITFlow / HaloPSA / CW / Autotask / Syncro / Zammad"]
```
