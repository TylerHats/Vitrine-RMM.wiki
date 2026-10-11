# Vitrine RMM Documentation

Welcome to the official **Vitrine RMM** documentation wiki. Vitrine RMM is an enterprise-grade, glassmorphic self-hosted Remote Monitoring and Management (RMM) platform engineered to act as an orchestration frontend powered by MeshCentral 2 as its remote execution and communication engine.

---

## 📚 Documentation Index

### 1. Getting Started
*   [**Installation & Setup**](Installation-and-Setup) — Detailed system requirements, automated bare-metal systemd installation, Docker Compose deployments, and First-Run onboarding.
*   [**Architecture & Security**](Architecture-and-Security) — Multi-tenant isolation, OpenID Connect / Authentik SSO integration, AES-256-GCM LAPS credential vault, and cyber isolation firewalling.
*   [**MeshCentral 2 Engine Integration**](MeshCentral-Engine-Integration) — WebSockets & WebRTC relay bridge, Intel AMT / vPro out-of-band hardware control, and low-latency KVM display pipelines.

### 2. Fleet Governance & Administration
*   [**Hierarchical Policy Inheritance Engine**](Hierarchical-Policy-Engine) — Multi-tiered rules engine ($\text{Global} \rightarrow \text{Client} \rightarrow \text{Site} \rightarrow \text{Device Role}$) with real-time inheritance conflict resolution.
*   [**Silent Background Management Suite**](Background-Management-Suite) — Interactive background PowerShell/Bash shells, live Task Manager, Windows Services controller, Remote Registry browser, and Dual-Pane File Manager.
*   [**Patch Management & Deployments**](Patch-Management-and-Deployments) — Windows Update staging, OEM firmware drivers, Winget/Chocolatey third-party silent installers, and reboot orchestration.

### 3. Proactive Automation & Monitoring
*   [**Self-Healing & Script Orchestration**](Self-Healing-and-Automations) — Condition-based watchdogs (hung services, low disk, high CPU) with automated auto-remediation scripts and mass orchestration.
*   [**Network Discovery & Topology**](Network-Discovery-and-Topology) — Managed agent SNMP probes, subnet ARP/IP sweeps, LLDP/CDP Layer-2 switch port mapping, and hypervisor virtualization monitoring (Proxmox VE / Hyper-V).
*   [**Two-Way PSA & REST API**](Two-Way-PSA-and-REST-API) — Bidirectional ticketing synchronization with ITFlow, webhook event bus, and Executive QBR PDF reporting.

---

## 💡 System Architecture Overview

```mermaid
graph TD
    Client[Managed Endpoints<br/>Windows / Linux / macOS] -->|TLS WebSocket Tunnel| MC[MeshCentral 2 Engine]
    UI[Glassmorphic Web App<br/>React 18 + Vite] -->|REST & WebSockets| API[Vitrine Fastify Backend]
    API -->|Control Channel / RPC| MC
    API --> DB[(SQLite / PostgreSQL Database)]
    API --> Vault[(AES-256 LAPS Credential Vault)]
    API --> Policy[Hierarchical Policy Engine]
    API --> Watchdog[Self-Healing Watchdog Engine]
    API -->|Bi-Directional Sync| PSA[ITFlow PSA / Ticketing API]
    API -->|Outbound SMTP| Mail[SMTP Notification Relays]
```
