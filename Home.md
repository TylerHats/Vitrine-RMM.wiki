# Vitrine RMM Documentation (`v3.0.0`)

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, modular, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform running **100% natively over WSS (`/ws/agent`, `/ws/media`, `/ws/terminal`) with zero MeshCentral dependency** — featuring native Interactive Remote Control, Win32/Xvfb Ghost Sessions with server-side WebM recording, multi-OS C++17 & Swift agents, per-site Relay Agents, Redfish OOB, and built-in MeshCentral 2 migration tooling.

<p align="center">
  <img src="images/fleet-dashboard.png" alt="Vitrine RMM v3.0.0 Fleet Dashboard" width="90%" />
</p>

---

## 📚 Documentation Index

### 1. Getting Started & Security Architecture
*   [**Installation & Setup**](Installation-and-Setup) — Node.js 20+ (22 recommended), Clang + LLD + MinGW-w64 UCRT Windows PE & Linux `x86_64`/`arm64` C++17 toolchains, `ffmpeg`/`openssl` runtime setup, multi-arch Docker Compose deployment, **MeshCentral-free OOBE**, live **Reverse Proxy Self-Test Suite**, **Feature Modules** (`Settings -> Feature Modules`), and EV Signing API configuration.
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, OpenID Connect (`S256 PKCE`) SSO, 20-permission RBAC & scoped API keys, **HMAC-SHA256 Hash-Chained Audit Logs**, High-Priority Direct SMTP Routing & Health Digests, RFC 6238 Step-Up MFA, AES-256-GCM Secret Vault, modular Guest Access Portal, and Cyber Isolation.
*   [**Offboarding & Data Archive Vault**](Offboarding-and-Archive-Vault) — Clean endpoint/client offboarding, **Per-Site Relay `409` Offboarding Protection Guard**, Data Archive Vault retention, deleted-tenant tombstone quarantine, and permanent MFA-gated purge controls.

### 2. Governance, Native WSS Agents, Remote Control & Infrastructure
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — 4-tier cascading policy engine ($\text{Global} \rightarrow \text{Client} \rightarrow \text{Site} \rightarrow \text{Device Role}$), **Visual Tray Menu Editor** with Light/Dark preview, **Visual Dynamic Notice & Reboot Snooze Banner Designer** (Windows/Linux/macOS dialogs + ack telemetry), **Windows Event ID Alerting**, Script-to-Custom-Field conditions, and stateful alerts with **PSA Ticket Auto-Close**.
*   [**Native WSS Agents, Remote Control, Ghost Sessions & Migrations**](MeshCentral-Engine-Integration) — Zero-MeshCentral **Native Interactive Remote Control** (Windows Session-0 -> Console Session `TokenUIAccess` bridge, Linux X11 + Wayland status, macOS `ScreenCaptureKit`), **Native Ghost Sessions** (Win32 `CreateDesktopW` / Linux `Xvfb`), automatic server-side **`ffmpeg` VP8 `.webm` recording**, QuickSupport self-elevation (`#10`), login/lock-screen consent detection (`#9`), GitHub Actions **macOS Universal CI + Linux `.pkg` builder**, Auto Re-Sign & OTA self-updates, and **Agent Migration Hub**.
*   [**Network Discovery, Relays, Redfish OOB & Virtualization**](Network-Discovery-and-Topology) — Per-Site Primary/Fallback Relay Agents with automatic failover, relay-routed **SNMPv2c/v3 L2 LLDP/CDP/VLAN Topology**, relay-routed **DMTF Redfish (iDRAC/iLO/BMC)** inspection & power actions, **Proxmox VE / VMware vSphere / Hyper-V** management, and opt-in **Native Intel vPro / AMT CIRA MPS (`:4433`)**.
*   [**Backups, Updates & Maintenance**](Backups-Updates-and-Maintenance) — AES-256-GCM `.vrmm-backup.gz` (`VRMMENC1`, Schema `v19`) control-plane backups, **Modular Endpoint Restic Backups** (Host Path, SMB/NFS, S3/B2/REST with auto-`restic` setup, snapshot browse & file restore), Step-Up MFA key escrow, Maintenance Windows, and Docker / bare-metal upgrades.

### 3. Operations, Background Tools, Telemetry & Integrations
*   [**Silent Background Management Suite**](Background-Management-Suite) — Multi-tab `@xterm/xterm` **ConPTY / `forkpty` PTY terminals** + standalone **Pop-Out Windows**, 2 MiB reverse-proxy-safe **chunked file transfers + ACL editor**, Process Tree & Kill Tree, Service Startup Type editor, Recursive Windows Registry search & CRUD / Linux `sysctl` / macOS `defaults`, Rich Scheduled Task CRUD, Cross-OS Startup Items, and **Mobile PWA mode** with persistent Desktop View toggle.
*   [**Patch Management, Deep Telemetry & Shadow IT**](Patch-Management-and-Deployments) — Vault-encrypted Windows OS Product Key reveal, real **NVMe/SATA SMART** disk health, OEM driver catalogs, Linux `apt`/`dnf`/`pacman`/`snap`/`flatpak` inventory, **1-click silent software uninstall**, Pending Reboot triggers, Defender + 3rd-party AV/EDR, NVD CVE tracking, and modular **Shadow IT** detection.
*   [**Self-Healing, Script Versioning & Automations**](Self-Healing-and-Automations) — Condition watchdogs with circuit-breaker flap protection, **Script Version History, Diff & Rollback**, native `cmd.exe /d /c` batch execution, expanded **Script-to-Custom-Fields** (`VITRINE_CF_SET`, JSON stdout, regex), Scheduled Cron Automations, and modular Runbooks/SOPs.
*   [**Two-Way PSA, Bidirectional ITFlow, QBR PDFs & REST API**](Two-Way-PSA-and-REST-API) — **Bidirectional ITFlow** setup wizard & asset/ticket sync, HaloPSA/ConnectWise/Autotask/Syncro/Zammad adapters with **PSA auto-close**, **NinjaRMM-style Global Search (`Ctrl+K`)**, server-side **`pdfkit` Executive QBR PDFs** with scheduled delivery, and REST/WebSocket reference.

---

## 💡 High-Level Architecture Overview

```mermaid
graph TD
    Client["Managed Endpoints<br/>(Win32 UCRT PE / Linux C++17 .deb,.rpm,.sh / macOS Universal .pkg)"] -->|Native WSS /ws/agent & /ws/media| API["Vitrine RMM Fastify API"]
    Relay["Per-Site Primary & Fallback Relay Agents"] -->|LAN SNMP L2, Redfish & Subnet Probes| API
    Appliances["Hypervisors & OOB<br/>(Proxmox / ESXi / Hyper-V / Redfish / Optional AMT :4433)"] -->|Direct, Relay & CIRA MPS| API
    IdP["Enterprise OIDC IdP (Authentik / Okta / Entra ID)"] <-->|Auth Code + S256 PKCE| API
    UI["Modular React 18 SPA & Mobile PWA<br/>(Pop-Out PTY/Remote/Ghost, /remote, /guest)"] -->|REST, /ws/media & /ws/terminal| API
    API --> DB[("SQLite WAL Database (Schema v19)")]
    API --> Vault[("AES-256-GCM Vault & HMAC Audit Chain")]
    API --> Media["WSS Media Relay + ffmpeg WebM Recorder"]
    API --> Policy["4-Tier Policy, Visual Tray/Banner & Event ID Engine"]
    API --> Ops["Modules: Restic Backups, Shadow IT, QBR PDFs & Migrations Hub"]
    API -->|EV Authenticode| Signer["Auto Re-Sign OTA & Win32/.deb/.rpm/.pkg Builder"]
    API <-->|Bidirectional Assets, Tickets, Replies & Auto-Close| PSA["ITFlow / HaloPSA / CW / Autotask / Syncro / Zammad"]
```
