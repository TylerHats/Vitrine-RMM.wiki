# Patch Management & Silent Deployments

Vitrine RMM provides automated scanning, approval staging, and mass installation for both operating system updates and third-party software packages.

---

## 1. Windows OS & OEM Driver Patching

*   **Automated Scanning**: Endpoints scan against Microsoft Update APIs and OEM driver catalogs (Dell, HP, Lenovo) according to their active policy schedule.
*   **Approval Workflows**: Updates can be configured for automatic approval based on severity (Critical, Important, Moderate) or staged for manual technician review.
*   **Installation Windows**: Deployments are constrained to configured maintenance windows to avoid workday network congestion.

---

## 2. Third-Party Application Patching (Winget & Chocolatey)

Vitrine RMM leverages **Windows Package Manager (Winget)** and **Chocolatey** repositories for third-party patching:
*   **Application Inventory**: Automatically catalogues installed third-party executables (Chrome, Firefox, Zoom, 7-Zip, Notepad++, Teams).
*   **Silent Upgrades**: Dispatches silent upgrade commands in the background (`winget upgrade --all --silent --accept-package-agreements`).
*   **Custom Repositories**: Supports internal private MSI/EXE repositories for proprietary line-of-business software.

---

## 3. Reboot Orchestration & Maintenance Windows

Reboots represent a significant source of user friction. Vitrine RMM implements context-aware reboot orchestration:

### Pending Reboot Detection
The agent checks three key registry indicators:
1. `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` (CBS Flags)
2. `HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\PendingFileRenameOperations`
3. `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired`

### Enforcement Actions:
*   **Workstations**: End-users receive a customizable system toast prompting them to restart now or postpone by 1, 2, or 4 hours. Once the postponement window expires, a forced restart timer begins.
*   **Servers & Critical Roles**: Reboots are strictly confined to scheduled maintenance windows (e.g. Sunday 03:00 AM) or flagged for manual administrator execution.
