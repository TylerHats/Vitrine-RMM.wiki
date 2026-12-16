# Patch Management, OEM Warranty/Drivers, Telemetry & Shadow IT (`v3.4.2`)

Vitrine RMM (`v3.4.2`) expands endpoint visibility with encrypted OEM Hardware Warranty APIs + Manual Overrides, deep telemetry scans, encrypted OS Product Key escrow, real NVMe/SATA SMART health, cross-OS package managers with 1-click silent uninstall, Defender + 3rd-party AV/EDR status, and modular Shadow IT discovery.

<p align="center">
  <img src="images/device-detail-warranty.png" alt="Device Detail OEM Hardware Warranty and Manual Override Card" width="90%" />
</p>

---

## 0. OEM Hardware Warranty Lookup APIs, Manual Override & `Unknown` Fallback (`v3.4.2`)

*   **Admin API Credentials (`Settings -> SSO, PSA & SMTP`)**: Store AES-256-GCM encrypted credentials for **Dell TechDirect** (`Client ID + Secret`), **Lenovo Support** (`API Key`), and **HP Warranty** (`API Key + Secret`) with live `Configured` / `Not Configured` status pills.
*   **On-Demand Lookup (`POST /api/devices/:id/warranty/lookup`)**: Queries matching vendor APIs cleanly (preserving existing manual overrides when unconfigured or unmatched).
*   **Manual Entry & Honest `Unknown` Fallback (`PUT /api/devices/:id/warranty`)**: Unconfigured or unmatched devices show **`Unknown`** honestly without fabricated dates, while technicians can click **Edit Manually** inside **Device Detail** to edit or clear manufacturer, service tag, purchase date, expiration date, SLA tier, entitlement status, and notes.

<p align="center">
  <img src="images/device-detail-telemetry.png" alt="Device Detail Hardware Specs and Software CVE Inventory" width="90%" />
</p>

---

## 1. Deep Telemetry Scan, Encrypted OS Product Keys & Real SMART (`telemetryDeepScan.ts`)

*   **On-Demand & Scheduled Deep Scan (`POST /api/devices/:id/telemetry/deep-scan`, `GET /api/devices/:id/telemetry/extended`)**:
    *   **Windows OS Product Key Escrow (`POST /api/devices/:id/reveal-os-key`)**: Captures `SoftwareLicensingService.OA3xOriginalProductKey` (with `DigitalProductId` fallback), stores encrypted in AES-256-GCM Vault, and masks in **Device Detail** behind Step-Up MFA-gated audited reveal.
    *   **Real NVMe / SATA SMART Disk Health**: Polls `Get-StorageReliabilityCounter` / WMI on Windows and `smartctl --json` / `nvme` on Linux/macOS to surface wear %, temperature, bad sectors, and disk failure triggers.
    *   **Pending Reboot Detection**: Inspects `PendingFileRenameOperations`, CBS `RebootPending`, Windows Update `RebootRequired`, and `/var/run/reboot-required` (feeding into Dynamic Reboot Snooze Banners).
    *   **Defender + 3rd-Party AV/EDR**: Full Windows Defender (`Get-MpComputerStatus`/`Get-MpPreference`, scans, signature updates, tamper/real-time status via `POST /api/devices/:id/defender/apply`) plus `ROOT\SecurityCenter2` & Linux/macOS EDR detection.

---

## 2. Cross-OS Software Inventory, 1-Click Silent Uninstall & Automated Patching

<p align="center">
  <img src="images/oem-drivers-firmware.png" alt="Native OEM Driver and Firmware Platform" width="90%" />
</p>

*   **Full Package Manager Coverage**: Captures Windows `Uninstall` registry (`UninstallString` & `QuietUninstallString`), Linux **`apt`**, **`dnf`/`yum`**, **`pacman`**, **`snap`**, and **`flatpak`**, and macOS `softwareupdate`, `/Applications`, `pkgutil`, and `brew`.
*   **1-Click Silent Uninstall (`POST /api/devices/:id/software/:softId/uninstall`)**: Uninstalls Windows MSI/EXE packages silently or executes `apt`/`dnf`/`pacman`/`snap`/`flatpak` removal directly from **Device Detail** with live output and inventory refresh.
*   **Native OEM Driver & Firmware Platform (`oemDrivers.ts`)**: Auto-detects hardware OEM platform and scans/applies vendor-native drivers & UEFI/BIOS firmware updates over Vitrine WSS via **Dell Command | Update** (`dcu-cli.exe`), **Lenovo System Update** (`LSUClient`), **HP Image Assistant / HPCMSL**, and **Linux LVFS (`fwupdmgr`)** (`GET /api/devices/:id/oem-drivers/updates`, `POST .../oem-drivers/scan`, `POST .../oem-drivers/apply`) with persisted results on both **Device Detail** and **Patch & Software -> OEM Drivers & Firmware**.
*   **KB-Blocklist-Enforced OS, 3rd-Party Auto-Patching & OSV.dev CVE Scanning**: Classifies OS updates (`Monitor`, `Approve`, `Install`, `Delay`, `Schedule`), correlates Linux package inventories against **OSV.dev** CVEs (`GET`/`PUT /api/settings/vulnerability-checks`, `POST /api/devices/:id/software/cve-check`, `GET /api/devices/:id/software/cve-status`, server toggle `VITRINE_OSV_ENABLED`), supports OS patch rollback (`POST /api/patches/:id/rollback`), and dispatches one-click automated 3rd-party upgrades (`POST /api/patches/third-party-auto` / **Auto-Patch 3rd-Party** button) across `winget`, `brew`, `apt`, and `dnf` while strictly excluding tenant/OS-scoped **`kb_blacklist`** entries.

---

## 3. Modular Lightweight Shadow IT Discovery (`shadow_it` Module — OFF by Default)

*   **Unauthorized Remote Tools & Portable Executables (`GET /api/shadow-it`, `POST /api/shadow-it/scan`)**:
    *   Lightweight periodic scan of user-writable paths (`AppData`, `Downloads`, `Desktop`, `/tmp`, `~/.local/bin`) and running processes for portable executables and rogue remote-access tools (`AnyDesk`, `TeamViewer`, `RustDesk`, `ScreenConnect`, `LogMeIn`, `ngrok`, etc.).
    *   Supports MSP allowlists (`PUT /api/shadow-it/:id/status`), automated alerts, and one-click remediation (`POST /api/shadow-it/:id/remediate`).
