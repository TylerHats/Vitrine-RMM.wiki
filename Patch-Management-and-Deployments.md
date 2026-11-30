# Patch Management, Deep Telemetry, 1-Click Uninstall & Shadow IT (`v3.0.0`)

Vitrine RMM (`v3.0.0`) expands endpoint visibility with deep telemetry scans, encrypted OS Product Key escrow, real NVMe/SATA SMART health, cross-OS package managers with 1-click silent uninstall, Defender + 3rd-party AV/EDR status, and modular Shadow IT discovery.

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

*   **Full Package Manager Coverage**: Captures Windows `Uninstall` registry (`UninstallString` & `QuietUninstallString`), Linux **`apt`**, **`dnf`/`yum`**, **`pacman`**, **`snap`**, and **`flatpak`**, and macOS `softwareupdate`, `/Applications`, `pkgutil`, and `brew`.
*   **1-Click Silent Uninstall (`POST /api/devices/:id/software/:softId/uninstall`)**: Uninstalls Windows MSI/EXE packages silently or executes `apt`/`dnf`/`pacman`/`snap`/`flatpak` removal directly from **Device Detail** with live output and inventory refresh.
*   **OEM Driver Inventory & Automated OS/3rd-Party Patching**: Deep telemetry inventories signed OEM hardware drivers (`oem_drivers_json` via `Win32_PnPSignedDriver`), classifies OS updates (`Monitor`, `Approve`, `Install`, `Delay`, `Schedule`), correlates NVD CVEs, supports KB Blacklist + OS patch rollback (`POST /api/patches/:id/rollback`), and dispatches automated 3rd-party upgrades (`POST /api/patches/third-party-auto`) via `winget`, `brew`, or `apt`/`dnf` *(note: automated Dell DCU / Lenovo / HP CLI tools and per-package blacklist filtering inside `third-party-auto` are not yet implemented)*.

---

## 3. Modular Lightweight Shadow IT Discovery (`shadow_it` Module — OFF by Default)

*   **Unauthorized Remote Tools & Portable Executables (`GET /api/shadow-it`, `POST /api/shadow-it/scan`)**:
    *   Lightweight periodic scan of user-writable paths (`AppData`, `Downloads`, `Desktop`, `/tmp`, `~/.local/bin`) and running processes for portable executables and rogue remote-access tools (`AnyDesk`, `TeamViewer`, `RustDesk`, `ScreenConnect`, `LogMeIn`, `ngrok`, etc.).
    *   Supports MSP allowlists (`PUT /api/shadow-it/:id/status`), automated alerts, and one-click remediation (`POST /api/shadow-it/:id/remediate`).
