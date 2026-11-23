# Vitrine RMM Documentation (`v2.7.0`)

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform engineered for **NinjaRMM feature parity and beyond**, powered by MeshCentral 2 as its remote execution and communication engine.

<p align="center">
  <img src="images/fleet-dashboard.png" alt="Vitrine RMM v2.7.0 Fleet Dashboard" width="90%" />
</p>

---

## 📚 Documentation Index

### 1. Getting Started & Architecture
*   [**Installation & Setup**](Installation-and-Setup) — Node.js 20+, Clang + LLD + MinGW-w64 UCRT Windows PE toolchain, bare-metal `systemd` setup, multi-arch (`linux/amd64` & `linux/arm64`) Docker Compose deployment, and First-Run Super Admin TOTP onboarding.
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, OpenID Connect (`S256 PKCE`) SSO, 20-permission RBAC & scoped API keys, RFC 6238 Step-Up MFA, AES-256-GCM Vault, LAPS & BitLocker escrow, Scoped Vendor Guest Portal, and Cyber Isolation.
*   [**Offboarding & Data Archive Vault**](Offboarding-and-Archive-Vault) — Company/endpoint offboarding workflows, Data Archive Vault retention (preserving BitLocker/LAPS secrets), deleted-tenant tombstone protection, and permanent purge controls.

### 2. Core Governance & Engine Integration
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — 4-tier cascading policy engine ($\text{Global} \rightarrow \text{Client} \rightarrow \text{Site} \rightarrow \text{Device Role}$), tray Light/Dark auto-theme & explicit override, reboot snooze limits, custom per-tier/QuickSupport square icon embedding (`IconCropModal`), cross-platform Device Role auto-detection + manual lock, and Condition Alert rules.
*   [**MeshCentral 2 Engine Integration**](MeshCentral-Engine-Integration) — Multi-instance MeshCentral 2 federation, native 6-section UCRT Windows PE executables (Installer, Companion Setup, QuickSupport, Companion service, Desktop Tray), cross-distro Linux companion & GTK3/DBus-SNI theme-aware tray parity (`Debian/Ubuntu`, `RHEL/Fedora/Rocky/Alma`, `Arch/Manjaro`), 3-stage Authenticode EV signing pipeline, Intel AMT/vPro KVM, Ghost sessions, and 5-tier peer WoL.
*   [**Network Discovery & Topology**](Network-Discovery-and-Topology) — Managed agent SNMPv2c/v3 & ICMP probes, subnet ARP/IP sweeps, LLDP/CDP Layer-2 switch port mapping, and agentless hypervisor & vendor-native specialty appliance adapters.
*   [**Backups, Updates & Maintenance**](Backups-Updates-and-Maintenance) — AES-256-GCM `.vrmm-backup.gz` (`VRMMENC1`) encrypted self-backups, Step-Up MFA Recovery Key escrow, S3 SigV4 offsite sync, Maintenance Windows, and Docker / bare-metal upgrade workflows.

### 3. Operations, Background Tools & PSA
*   [**Silent Background Management Suite**](Background-Management-Suite) — Interactive `@xterm/xterm` live PTY shells, Process & Services controller, Registry / `sysctl` / `.plist` editor, Dual-Pane File Manager, Event Logs, Task Scheduler, and two-way Tray Chat.
*   [**Patch Management & Deployments**](Patch-Management-and-Deployments) — OS patching, NVD CVE / CVSS v3.1 vulnerability scoring, Software Package Catalog (`winget`, `choco`, `apt`, `dnf`, `brew`, MSI/DEB), KB Blacklist, and Tray reboot HUDs.
*   [**Self-Healing & Script Orchestration**](Self-Healing-and-Automations) — Condition watchdogs with circuit-breaker flap protection, Scheduled Cron Automations, MSP Documentation/SOPs & Runbooks, and typed `VITRINE_PARAM_<NAME>` runtime parameters.
*   [**Two-Way PSA & REST API**](Two-Way-PSA-and-REST-API) — Multi-PSA connectors (**ITFlow**, **HaloPSA**, **ConnectWise**, **Autotask**, **Syncro**, **Zammad**), billable time entries, HMAC-SHA256 webhooks, scoped `vrmm_live_...` API reference, and Executive QBR reporting.

---

## 💡 High-Level Architecture Overview

```mermaid
graph TD
    Client["Managed Endpoints<br/>(Windows Native PE + Cross-Distro Linux / macOS)"] -->|TLS WebSocket Tunnel & CIRA| MC["MeshCentral 2 Federation"]
    Appliances["Appliances & Hypervisors<br/>(Proxmox / ESXi / Hyper-V / UniFi / SNMP)"] -->|Agent Probes & REST| API["Vitrine RMM Fastify API"]
    IdP["Enterprise OIDC IdP<br/>(Authentik / Okta / Entra ID)"] <-->|Auth Code + S256 PKCE| API
    UI["Glassmorphic React 18 SPA<br/>+ /remote & /guest Portals"] -->|REST & /ws/terminal ConPTY| API
    API -->|Control Channel / RPC| MC
    API --> DB[("SQLite WAL Database")]
    API --> Vault[("AES-256-GCM Vault & Archive")]
    API --> Policy["4-Tier Policy & Icon Cropper Engine"]
    API -->|VRMMENC1 Archives| Backup["Atomic Backups & S3 Offsite Sync"]
    API -->|EV Authenticode| Signer["3-Stage Signing & Win32 PE Builder"]
    API <-->|Two-Way Sync| PSA["ITFlow / HaloPSA / CW / Autotask / Syncro / Zammad"]
```
