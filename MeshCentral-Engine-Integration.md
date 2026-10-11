# MeshCentral 2 Remote Engine Integration

Vitrine RMM is purpose-built to leverage **MeshCentral 2** as its underlying remote execution and transport engine, replacing the legacy MeshCentral web interface with a modern, glassmorphic orchestration portal.

---

## 1. Division of Responsibilities

```mermaid
graph LR
    subgraph MeshCentral["MeshCentral 2 Engine"]
        M1[C/C++ & Node Micro-Agent]
        M2[TLS WebSocket Transport]
        M3[Raw KVM Frame Scraper]
        M4[Intel AMT / vPro KVM]
    end

    subgraph Vitrine["Vitrine RMM Frontend & API"]
        V1[Glassmorphic Web Portal]
        V2[Hierarchical Policy Engine]
        V3[LAPS & Vault Security]
        V4[Patching & Self-Healing]
        V5[ITFlow PSA Two-Way Sync]
    end

    MeshCentral <== "WebSockets / WebRTC" ==> Vitrine
```

---

## 2. Interactive Screen Control (KVM)

Vitrine RMM connects directly to MeshCentral's low-latency screen streaming pipeline:
*   **WebRTC Media Pipeline**: Low-latency hardware-accelerated video streaming (VP8 / H.264) with sub-30ms responsiveness.
*   **Multi-Monitor Switching**: One-click switching between active monitors (e.g. 4K Primary Display vs 1080p Secondary Display).
*   **Remote Audio Pass-Through**: Bi-directional audio pass-through allows listening to target endpoint alerts.
*   **Clipboard Synchronization**: Bidirectional clipboard sync with encrypted text and file buffers.
*   **System Action Injection**: Hardware-level Ctrl+Alt+Del injection via MeshCentral SAS API.

---

## 3. "Ghost Session" (Headless / Background Remote Desktop)

A primary differentiator of Vitrine RMM is the **Ghost Session** capability (Feature 8):
*   **Concept**: When technicians need visual GUI administration (e.g., interacting with legacy win32 utilities or software that cannot be scripted silently), they can spawn a secondary headless graphical session.
*   **Mechanism**: Operates via virtual display driver injection or headless RDP tunnel forwarding.
*   **Outcome**: The physical user's screen does not flicker, lock, or show mouse movements, allowing visual administration without interrupting the active user.

---

## 4. Intel AMT / vPro Out-of-Band Hardware Control

For enterprise endpoints equipped with Intel AMT / vPro:
*   **Hardware-Level KVM**: Remote screen control even when the operating system is blue-screened (BSOD), unbootable, or stuck at the BIOS prompt.
*   **Remote Power Cycling**: Send hardware power commands:
    *   Power On (via Wake-on-LAN or AMT network packet)
    *   Hard Power Off
    *   Power Cycle / Reset
    *   Boot to BIOS / UEFI Setup Menu
    *   Boot to Network (PXE)

---

## 5. Branded Agent Engine & Code-Signing Pipeline

Vitrine RMM abstracts upstream MeshCentral agent binaries:
*   **Single Unified Executable**: Endpoints receive `VitrineAgent.exe`, a single branded binary that orchestrates both the background service and MeshCentral daemon.
*   **System Tray Companion**: Optional diagnostic tray tool displaying IP, hostname, CPU/RAM stats, technician contact info, and direct PSA ticket links.
*   **Automated Code-Signing Pipeline**: On-demand agent builder signs binaries using internal or remote Authenticode code-signing certificates before deployment links are generated.
