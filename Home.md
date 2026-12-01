# Vitrine RMM Documentation (`v3.1.0`)

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, modular, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform running **100% natively over WSS (`/ws/agent`, `/ws/media`, `/ws/terminal`) with zero MeshCentral dependency** — featuring native Interactive Remote Control with server-enforced Two-Way Consent, Win32/Xvfb/macOS Ghost Sessions with server-side WebM recording, encrypted OEM Hardware Warranty APIs with manual overrides, multi-OS C++17 & Swift agents, per-site Relay Agents, Redfish OOB, and built-in Agent Migration tooling.

<p align="center">
  <img src="images/fleet-dashboard.png" alt="Vitrine RMM Fleet Dashboard" width="90%" />
</p>

---

## 📚 Documentation Index

### 1. Getting Started & Security Architecture
*   [**Installation & Setup**](Installation-and-Setup) — Node.js 20+ (22 recommended), automated bare-metal `ffmpeg`/`openssl`/`ca-certificates` setup, Clang + LLD + MinGW-w64 UCRT Windows PE & Linux `x86_64`/`arm64` C++17 toolchains, multi-arch Docker Compose deployment, **MeshCentral-free OOBE**, live **Reverse Proxy Self-Test Suite**, **Feature Modules** toggles, **OEM Hardware Warranty APIs**, **Upgrading to v3.1.0**, and selective data-retention **`uninstall.sh`** options.
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, async `scrypt` & `authEpoch` session revocation, OpenID Connect (`S256 PKCE`) SSO, 20-permission RBAC & scoped API keys, **HMAC-SHA256 Hash-Chained Audit Logs**, High-Priority Direct SMTP Routing & Health Digests, RFC 6238 Step-Up MFA (including security-weakening policy gates), AES-256-GCM Secret Vault, SSRF & TLS hardening, modular Guest Access Portal, and Cyber Isolation.
*   [**Offboarding & Data Archive Vault**](Offboarding-and-Archive-Vault) — Clean endpoint/client offboarding, **Per-Site Relay `409` Offboarding Protection Guard**, Data Archive Vault retention, deleted-tenant tombstone quarantine, and permanent MFA-gated purge controls.

### 2. Governance, Native WSS Agents, Remote Control & Infrastructure
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — 4-tier cascading policy engine (`Global → Client → Site → Device Role`), **Server-Enforced Two-Way Remote Consent** controls (timeout, allow/deny timeout action, lock/sign-in detection, configurable device role skips, Ghost Session exemption), **Visual Tray Menu Editor** with Light/Dark preview, **Visual Dynamic Notice & Reboot Snooze Banner Designer**, **Windows Event ID Alerting**, Script-to-Custom-Field conditions, and stateful alerts with **PSA Ticket Auto-Close**.
*   [**Native WSS Agents, Remote Control, Ghost Sessions & Migrations**](Native-WSS-Agents-and-Remote-Control) — Zero-MeshCentral **Native Interactive Remote Control** (Windows Session-0 -> Console Session `TokenUIAccess` bridge, Linux X11/Wayland, macOS `ScreenCaptureKit` + `CGEventPost` + clipboard), **Native Ghost Sessions** (Win32 `CreateDesktopW` / Linux `Xvfb` / macOS `forkpty` Ghost canvas), automatic server-side **`ffmpeg` VP8 `.webm` recording**, QuickSupport self-elevation & atomic `409` claim defense, server-enforced two-way Allow/Deny consent + login/lock-screen detection, GitHub Actions **macOS Universal CI + Linux `.pkg` builder** (with automatic FileVault PRK escrow), Auto Re-Sign & OTA self-updates, and **Agent Migration Hub**.
*   [**Network Discovery, Relays, Redfish OOB & Virtualization**](Network-Discovery-and-Topology) — Per-Site Primary/Fallback Relay Agents with automatic failover, relay-routed **SNMPv2c/v3 L2 LLDP/CDP/VLAN Topology**, relay-routed **DMTF Redfish (iDRAC/iLO/BMC)** inspection & power actions, **Proxmox VE / VMware vSphere / Hyper-V** management, and opt-in **Native Intel vPro / AMT CIRA MPS (`:4433`)** with browser **RFB 3.8/4.0 `<canvas>` KVMR**, **`@xterm/xterm` Serial-Over-LAN (`SOL`)**, and `boot_sol` BIOS redirect.
*   [**Backups, Updates & Maintenance**](Backups-Updates-and-Maintenance) — AES-256-GCM `.vrmm-backup.gz` (`VRMMENC1`, Schema `v20`) control-plane backups, **Modular Endpoint Restic Backups** (Local Host Path, auto-mounted SMB/NFS shares, append-only `rest:` REST server, S3/B2 with auto-`restic` setup, **Granular Snapshot File Browser (`restic ls --json`)** & selective `--include` restore), Step-Up MFA key escrow, Maintenance Windows, and Docker / bare-metal upgrades.

### 3. Operations, Background Tools, Telemetry & Integrations
*   [**Silent Background Management Suite**](Background-Management-Suite) — Multi-tab `@xterm/xterm` **ConPTY / `forkpty` PTY terminals** + standalone **Pop-Out Windows**, 2 MiB reverse-proxy-safe **chunked file transfers + ACL editor**, Process Tree & Kill Tree, Service Startup Type editor, Recursive Windows Registry search & CRUD / Linux `sysctl` / macOS `defaults`, Rich Scheduled Task CRUD, Cross-OS Startup Items, and **Mobile PWA mode** with persistent Desktop View toggle.
*   [**Patch Management, OEM Warranty/Drivers & Shadow IT**](Patch-Management-and-Deployments) — **OEM Hardware Warranty Lookup APIs** (`Dell TechDirect`, `Lenovo`, `HP` + **Edit Manually** override & honest `Unknown` fallback), Vault-encrypted Windows OS Product Key reveal, real **NVMe/SATA SMART** disk health, **Native OEM Driver & Firmware Platforms** (Dell `dcu-cli.exe`, Lenovo `LSUClient`, HP `HPIA`/`HPCMSL`, Linux LVFS `fwupdmgr`), Linux `apt`/`dnf`/`pacman`/`snap`/`flatpak` inventory, `kb_blacklist`-enforced 3rd-party auto-patching (`winget`/`brew`/`apt`/`dnf`), **1-click silent software uninstall**, Pending Reboot triggers, Defender + 3rd-party AV/EDR, NVD CVE tracking, and modular **Shadow IT** detection.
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
    API --> DB[("SQLite WAL Database (Schema v20)")]
    API --> Vault[("AES-256-GCM Vault & HMAC Audit Chain")]
    API --> Media["WSS Media Relay + ffmpeg WebM Recorder"]
    API --> Policy["4-Tier Policy, Visual Tray/Banner & Event ID Engine"]
    API --> Ops["Modules: Restic Backups, Shadow IT, QBR PDFs & Migrations Hub"]
    API -->|EV Authenticode| Signer["Auto Re-Sign OTA & Win32/.deb/.rpm/.pkg Builder"]
    API <-->|Bidirectional Assets, Tickets, Replies & Auto-Close| PSA["ITFlow / HaloPSA / CW / Autotask / Syncro / Zammad"]
```
