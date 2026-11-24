# Vitrine RMM Documentation (`v2.8.0`)

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform engineered for **NinjaRMM feature parity and beyond**, combining native **WSS (`/ws/agent`) + HTTP fallback** agents with optional MeshCentral 2 remote KVM & tunneling.

<p align="center">
  <img src="images/fleet-dashboard.png" alt="Vitrine RMM v2.8.0 Fleet Dashboard" width="90%" />
</p>

---

## 📚 Documentation Index

### 1. Getting Started & Architecture
*   [**Installation & Setup**](Installation-and-Setup) — Node.js 20+, Clang + LLD + MinGW-w64 UCRT Windows PE + Linux `x86_64`/`aarch64` C++17 cross-compiler toolchains, bare-metal `systemd` setup, multi-arch (`linux/amd64` & `linux/arm64`) Docker Compose deployment, and First-Run Super Admin TOTP onboarding.
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, OpenID Connect (`S256 PKCE`) SSO, 20-permission RBAC & scoped API keys, RFC 6238 Step-Up MFA, AES-256-GCM Vault, LAPS & BitLocker escrow, Scoped Vendor Guest Portal, and Cyber Isolation.
*   [**Offboarding & Data Archive Vault**](Offboarding-and-Archive-Vault) — Company/endpoint offboarding workflows, Data Archive Vault retention (preserving BitLocker/LAPS secrets), deleted-tenant tombstone protection, and permanent purge controls.

### 2. Core Governance & Engine Integration
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — 4-tier cascading policy engine ($\text{Global} \rightarrow \text{Client} \rightarrow \text{Site} \rightarrow \text{Device Role}$), tray Light/Dark auto-theme & explicit override, reboot snooze limits, custom per-tier/QuickSupport square icon embedding (`IconCropModal`), cross-platform Device Role auto-detection + manual lock, and Condition Alert rules (including per-rule ITFlow/PSA update notes).
*   [**Native Agents, Linux Packages, WSS Transport & MeshCentral 2**](MeshCentral-Engine-Integration) — Dedicated **Devices Inventory** (`DevicesView`) with sortable columns & searchable NinjaRMM-style **`+ More Filters`**, compiled C++17 Windows (WinHTTP WSS) & unified POSIX (`x86_64`/`arm64`) `/ws/agent` agents with HTTP fallback, click-to-run `.deb`/`.rpm` GUI packages (GTK3 install confirmation), Headless Linux Server `.sh`, OS-auto-detecting QuickSupport (`/remote`), MeshCentral 2 federation, Intel AMT/vPro, and WoL.
*   [**Network Discovery & Topology**](Network-Discovery-and-Topology) — Managed agent SNMPv2c/v3 & ICMP probes, subnet ARP/IP sweeps, LLDP/CDP Layer-2 switch port mapping, and agentless hypervisor & vendor-native specialty appliance adapters.
*   [**Backups, Updates & Maintenance**](Backups-Updates-and-Maintenance) — AES-256-GCM `.vrmm-backup.gz` (`VRMMENC1`, Schema `v19`) encrypted self-backups, Step-Up MFA Recovery Key escrow, S3 SigV4 offsite sync, Maintenance Windows, and Docker / bare-metal upgrade workflows.

### 3. Operations, Background Tools & PSA
*   [**Silent Background Management Suite**](Background-Management-Suite) — Interactive `@xterm/xterm` live PTY shells, direct WSS `rpc_exec` task execution without MeshCentral, Process & Services controller, Registry / `sysctl` / `.plist` editor, Dual-Pane File Manager, Event Logs, Task Scheduler, Device Detail **ITFlow Asset Sync** card, and two-way Tray Chat.
*   [**Patch Management & Deployments**](Patch-Management-and-Deployments) — OS patching, NVD CVE / CVSS v3.1 vulnerability scoring, Software Package Catalog (`winget`, `choco`, `apt`, `dnf`, `brew`, MSI/DEB), KB Blacklist, and Tray reboot HUDs.
*   [**Self-Healing & Script Orchestration**](Self-Healing-and-Automations) — Condition watchdogs with circuit-breaker flap protection, Scheduled Cron Automations, MSP Documentation/SOPs & Runbooks, and typed `VITRINE_PARAM_<NAME>` runtime parameters.
*   [**Two-Way PSA, Bidirectional ITFlow & REST API**](Two-Way-PSA-and-REST-API) — **ITFlow Guided Setup Wizard** (fuzzy auto-matching, review gate, many-to-one mapping, Move vs Duplicate assets, rich asset sync, and two-way ticket/note/reply pull & webhook sync), multi-PSA connectors (**HaloPSA**, **ConnectWise**, **Autotask**, **Syncro**, **Zammad**), billable time entries, HMAC webhooks, `/api/devices/query`, scoped `vrmm_live_...` API reference, and Executive QBR reporting.

---

## 💡 High-Level Architecture Overview

```mermaid
graph TD
    Client["Managed Endpoints<br/>(Windows WinHTTP PE + Unified C++17 Linux/macOS)"] -->|Native WSS /ws/agent & HTTP Fallback| API["Vitrine RMM Fastify API"]
    Client -->|Optional KVM & Tunnel Relay| MC["MeshCentral 2 Federation"]
    Appliances["Appliances & Hypervisors<br/>(Proxmox / ESXi / Hyper-V / UniFi / SNMP)"] -->|Agent Probes & REST| API
    IdP["Enterprise OIDC IdP<br/>(Authentik / Okta / Entra ID)"] <-->|Auth Code + S256 PKCE| API
    UI["Glassmorphic React 18 SPA<br/>(Devices, Dashboard, /remote & /guest)"] -->|REST & /ws/terminal ConPTY| API
    API -->|Control Channel / RPC| MC
    API --> DB[("SQLite WAL Database (Schema v19)")]
    API --> Vault[("AES-256-GCM Vault & Archive")]
    API --> Policy["4-Tier Policy & Icon Cropper Engine"]
    API -->|VRMMENC1 Archives| Backup["Atomic Backups & S3 Offsite Sync"]
    API -->|EV Authenticode| Signer["3-Stage Signing & Win32/.deb/.rpm/.sh Builder"]
    API <-->|Bidirectional Assets, Tickets, Replies & Webhooks| PSA["ITFlow / HaloPSA / CW / Autotask / Syncro / Zammad"]
```
