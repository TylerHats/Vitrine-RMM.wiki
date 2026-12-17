# Network Discovery, Per-Site Relays, Redfish OOB & Virtualization (`v3.5.0`)

Vitrine RMM (`v3.5.0`) organizes infrastructure monitoring under modular capabilities (`network_topology` and `virtualization`, both enabled by default, plus opt-in `intel_amt`) powered by dedicated **Per-Site Primary & Fallback Relay Agents**, strict per-tenant isolation across `topology_subnets` / `topology_ports` / `network_topology_links`, and resolved-IP SSRF/IMDS guards on Python & PowerShell relay probes.

<p align="center">
  <img src="images/network-topology-relays.png" alt="Relay-Routed Network Appliances, Redfish OOB and L2 Topology" width="90%" />
</p>

---

## 1. Per-Client & Per-Site Primary / Fallback Relay Agents (`relays/index.ts`)

*   **Dedicated Relay Assignment (`PUT /api/relays/tenant/:tenantId`, `PUT /api/relays/site/:siteId`)**:
    *   Assign a **Primary Relay** and **Fallback Relay** endpoint per Client Tenant or Site (Site overrides Client).
    *   LAN-scoped operations (subnet discovery, SNMP walks, Redfish OOB inspection/power, and local hypervisor polling) route natively over `/ws/agent` WSS through the Primary Relay and fail over automatically to the Fallback Relay if offline.
    *   Dispatches deduplicated Primary-Relay-Offline alerts, emails, and PSA tickets when configured, and enforces the **`409` Offboarding Protection Guard** so active relays cannot be accidentally offboarded or deleted without reassignment.

---

## 2. Relay-Routed SNMP Layer-2 Topology & DMTF Redfish OOB (`network_topology` Module)

*   **Automated SNMPv2c/v3 L2 Topology (`POST /api/discovery/lldp-walk`, `GET /api/discovery/links`)**:
    *   Executes `IF-MIB`, `BRIDGE-MIB`/`Q-BRIDGE-MIB`, and `LLDP-MIB`/`CDP` walks via the site Relay Agent, automatically mapping managed switch ports, VLANs, link speeds, uplinks, and CRC/error counters to Vitrine endpoints by MAC address.
*   **DMTF Redfish Out-of-Band (`POST /api/network-appliances/:id/redfish/inspect`, `.../redfish/action`)**:
    *   Routes Redfish REST calls through the site Relay Agent to monitor LAN-only **Dell iDRAC**, **HPE iLO**, and **Supermicro BMCs** — pulling thermal sensors, fan RPMs, PSU/RAID health, firmware, service tags, and System Event Logs, plus Step-Up MFA-gated OOB power actions (`On`, `GracefulShutdown`, `ForceOff`, `ForceRestart`, `PowerCycle`, `BootBIOS`/`PXE`).
*   **Vendor-Native Appliances**: Native polling for Ubiquiti UniFi OS, FortiOS, Synology DSM, APC Smart-UPS NMC3, VoIP PBXs, Printers/MFPs, and WAN TLS certificate expirations.

---

## 3. Complete Virtualization Monitoring (`virtualization` Module)

*   **Zero-Placeholder Hypervisor Orchestration (`GET`/`POST /api/virtualization/hosts`, `PUT /api/virtualization/hosts/:id`)**:
    *   Monitor **Proxmox VE**, **VMware vSphere / ESXi**, and **Microsoft Hyper-V** hosts either directly from the server or via a **Per-Site Relay Agent**, tracking cluster CPU/RAM pools, guest VM states, and aged/orphaned snapshots, and dispatching live VM `start`, `stop`, `reboot`, and `snapshot` actions.

---

## 4. Opt-In Native Intel vPro / AMT Out-of-Band Engine (`intel_amt` Module — OFF by Default)

*   **Strict Provisioning Guard**: Enabling the `intel_amt` module is blocked until explicit MPS FQDN/port, TLS certificate (`POST /api/amt/generate-cert`), and randomized per-device MEBx password vault policy (`POST /api/devices/:id/amt/provision-mebx`) are configured.
*   **Native CIRA / WS-MAN / RFB KVMR & Serial-Over-LAN Engine (`backend/src/services/amt/`)**:
    *   Runs a native TLS Intel APF/CIRA MPS listener (default port `4433`) and executes WS-MAN Digest power actions (`POST /api/devices/:id/amt/power`, including `boot_sol` `<UseSOL>true</UseSOL>`, enforcing outbound SSRF checks on direct LAN connections).
    *   Negotiates full Intel AMT Redirection sessions (`0x10..0x14` Digest/Basic authentication using vaulted per-device MEBx passwords) across CIRA or TCP `:16994` to render a low-overhead in-browser **RFB 3.8/4.0 `<canvas>` KVMR framebuffer** (`/ws/amt-kvm/:deviceId?amtToken=...`, `AmtKvmCanvas.tsx` supporting Raw, CopyRect, RRE, Hextile, DesktopSize, mouse/wheel, X11 keysyms & Ctrl+Alt+Del) alongside an interactive **`@xterm/xterm` Serial-Over-LAN (`SOL`) console** (`/ws/amt-sol/:deviceId?amtToken=...`, `AmtSolTerminal.tsx` with Boot BIOS SOL, Serial Break, and Ctrl+Alt+Del), both protected by remote consent & single-use `amtToken` gating.
