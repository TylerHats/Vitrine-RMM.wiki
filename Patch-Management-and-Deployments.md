# Patch Management, Deep Telemetry, Software Catalog & CVE Tracking (`v2.8.0`)

Vitrine RMM unifies live endpoint hardware telemetry, OS patch orchestration, NVD CVE vulnerability correlation, centralized package deployment, and OEM firmware alignment.

<p align="center">
  <img src="images/device-detail-telemetry.png" alt="Device Detail Hardware Specs and Software CVE Inventory" width="90%" />
</p>

---

## 1. Deep Native Hardware & Software Inventory

*   **Windows & Linux Native Inventory Parity (`v2.8.0`)**: `vitrine-companion.exe` (Windows C++) and `vitrine-agent` C++17 `posix-desktop` / `posix-headless` (Debian/Ubuntu, RHEL/Fedora/Rocky/Alma, Arch/Manjaro) collect SMBIOS system/board/BIOS/TPM/DIMMs, CPU frequency/core data, `lsblk`/fixed volumes, `lspci`/GPUs, NIC IPv4/MAC addresses, BitLocker/LUKS encryption state, and OS software/package inventories (`Uninstall` registry, `dpkg-query`, `rpm`, `pacman`) — queryable across the dedicated `Devices` `+ More Filters` builder (`/api/devices/query`) and synchronized to ITFlow assets from `DeviceDetailView` — alongside **range-aware `1H / 6H / 24H / 7D / 30D` historical telemetry charts** (`TelemetryCharts`) with adaptive date+time axes and a streamlined `More Actions` Device Detail toolbar.
*   **On-Demand Sync (`Sync Inventory` & `Deep Hardware Scan`)**: Capture hardware drift events (SMBIOS UUID, RAM, disk, NIC changes) cleanly in **Audit & Drift History**.

---

## 2. OS Patch Management & KB Blacklist

*   **Fleet Patch Scan (`POST /api/patches/scan`)**: Triggers immediate update discovery across online endpoints.
*   **Single & Bulk Approvals (`POST /api/patches/:id/approve`, `POST /api/patches/approve-bulk`)**: Approve pending KBs individually or in bulk respecting maintenance windows and canary deferral rings.
*   **KB Blacklist & Rollback**: Suppress problematic KBs globally/per-tenant (`/api/patches/blacklist`) or trigger remote `DISM` / `WUSA` uninstallation (`POST /api/patches/:id/rollback`).

---

## 3. Software Inventory, Package Catalog & CVE Remediation

*   **NVD CVE Correlation (`GET /api/devices/:id/software`)**: Maps discovered software against vulnerability metadata with CVSS severity badges and one-click upgrades (`POST /api/devices/:id/software/:softId/upgrade`).
*   **Software Package Catalog**: Deploy **Winget**, **Chocolatey**, **Apt**, **DNF**, **Pacman**, **Homebrew**, or uploaded **MSI / DEB / EXE** installers under `data/packages/` across tenants and Smart Groups.

---

## 4. OEM Catalogs & Tray Reboot Governance

*   **OEM Driver & BIOS Alignment**: Integrates with **Dell Command | Update (DCU)**, **Lenovo Commercial Vantage**, and **HP Image Assistant (HPIA)**.
*   **Tray Snooze & Forced Countdown HUD**: Enforces each endpoint's effective `max_snooze_hours` and `final_countdown_sec` natively inside both **Windows (`vitrine-tray.exe`)** and **Linux (`vitrine-tray.py` GTK3 reboot prompt)** while automatically falling back silently on headless Linux servers.
