# MeshCentral 2 Remote Engine Integration

Vitrine RMM leverages **MeshCentral 2** as its underlying remote execution and transport engine, pairing MeshCentral's battle-tested C/Node agent transport with Vitrine's glassmorphic orchestration portal.

---

## 1. Division of Responsibilities

```mermaid
graph LR
    subgraph MeshCentral["MeshCentral 2 Engine"]
        M1[C/C++ & Node Micro-Agent]
        M2[TLS WebSocket Transport]
        M3[Raw KVM Frame Scraper]
        M4[Intel AMT / vPro CIRA]
    end

    subgraph Vitrine["Vitrine RMM Frontend & API"]
        V1[Glassmorphic Web Portal]
        V2[Hierarchical Policy Engine]
        V3[LAPS & BitLocker Vault]
        V4[Tiered WoL & vPro Provisioner]
        V5[Bi-Directional Group Sync]
    end

    MeshCentral <== "WebSockets / WebRTC / RPC" ==> Vitrine
```

---

## 2. Interactive Screen Control (KVM) & Session Recording

*   **WebRTC Media Pipeline**: Low-latency hardware-accelerated video streaming (VP8 / H.264) with multi-monitor switching and hardware `Ctrl+Alt+Del` SAS injection.
*   **Server-Side Compliance Recording**: Sessions can be recorded automatically (or paused/resumed mid-session) into the **Session Recording Audit Vault** with SHA-256 integrity hashes and configurable stealth modes.
*   **"Ghost Session" (Headless Remote Desktop)**: Spawns a secondary graphical admin session via virtual display driver / headless RDP so technicians can administer GUI tools without disturbing the physical user's screen.

---

## 3. Tiered Wake-on-LAN (WoL) & Remote BIOS Enabler

Vitrine RMM solves cross-subnet Wake-on-LAN challenges with a 3-part architecture:
1.  **Tiered Peer Relay Election (`POST /api/devices/:id/wol`)**: When waking an offline device, Vitrine automatically identifies online peer agents on the same client site/subnet and instructs them to broadcast UDP port 9 magic packets locally, falling back to direct broadcast if no peers are online.
2.  **Remote OS & WMI BIOS Enabler (`POST /api/devices/:id/enable-wol`)**: On online endpoints, technicians can remotely enable NIC `*WakeOnMagicPacket` properties, disable Windows Fast Startup (`HiberbootEnabled=0`), and execute Dell (`DellSmbios`), HP (`HP_BIOSSettingInterface`), or Lenovo (`Lenovo_SetBiosSetting`) WMI BIOS commands without requiring a manual BIOS visit.

---

## 4. Zero-Touch Intel vPro / AMT CIRA Provisioning (Deduplicated)

*   **Host-Based Provisioning (`POST /api/devices/:id/amt-provision`)**: Queries the Intel Management Engine Interface (MEI) driver and activates Client Initiated Remote Access (CIRA) to the MeshCentral server.
*   **Unified Node Deduplication**: Binds the Intel AMT management controller directly to the existing OS agent device record in Vitrine (`intel_amt_enabled = 1`), preventing duplicate device entries in the fleet inventory.

---

## 5. Bi-Directional MeshCentral Group Synchronization

*   **Sync Engine (`POST /api/meshcentral/sync`)**: Continuously mirrors MeshCentral Device Groups with Vitrine Client Tenants, importing new groups, aligning endpoint memberships by hostname/MAC, and raising actionable notifications on group conflicts.

---

## 6. Tokenized & Authenticode-Signed Agent Installers

*   **One-Liner Deployment (`GET /api/agent/deploy` & `GET /api/agent/download`)**: Generates tenant- and site-bound PowerShell, Linux Bash, and macOS installer scripts using a 24-hour cryptographic deployment token.
*   **Automated Code Signing**: When Code Signing is enabled in Settings, Windows PowerShell deployment scripts are automatically signed via the configured Cloud HSM / SignPath webhook (with Authenticode signature blocks) and logged against the required PSA ticket number.
