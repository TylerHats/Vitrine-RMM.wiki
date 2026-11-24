# Hierarchical Policy Inheritance Engine (`v2.8.0`)

Vitrine RMM features a 4-tier cascading policy engine (plus a dedicated QuickSupport On-Demand profile) designed to balance MSP-wide standards with granular client, branch, and server role overrides.

<p align="center">
  <img src="images/policies-icon-cropper.png" alt="Interactive Square EXE and Tray Icon Cropper Modal" width="82%" />
</p>

---

## 1. The 4-Tier Inheritance Hierarchy

```
[Tier 1: Global MSP Baseline]
       │
       ▼ (Overridden by)
[Tier 2: Client / Tenant Level]
       │
       ▼ (Overridden by)
[Tier 3: Site / Subnet Level]
       │
       ▼ (Overridden by)
[Tier 4: Device Role (Domain Controller, Server, POS, Workstation)]

[Dedicated Tier: QuickSupport On-Demand Profile]
  └─ Governs /remote branding, square EXE/tray icon, and session consent defaults
```

### Managing Tier Policies, Tray Theme Overrides & Custom Icons
Administrators can create Client, Site, or Role tier policies (`POST /api/policies`), edit rules (`PUT /api/policies/:id`), remove overrides (`DELETE /api/policies/:id`), set **`tray_theme`** (`auto` to follow each endpoint's System Light/Dark preference, or explicit `light`/`dark` override across both Windows and Linux), and open the interactive **`IconCropModal`** (`Crop & Upload Icon`) to frame PNG, JPEG, WebP, or ICO uploads cleanly into square multi-DPI Windows executable icons and PNG/ICO system tray icons (`16px / 32px / 48px / 64px`) inherited down the hierarchy.

Vitrine also performs **cross-platform Device Role auto-detection** (SMBIOS chassis types, hypervisor CPUID/DMI product strings, battery/AC presence, and Windows Server OS roles across **Workstation**, **Laptop**, **Server**, **Virtual Machine**, and **Linux Server / Workstation**) while letting technicians **manually lock** an endpoint's role in **Device Detail** so subsequent telemetry check-ins never overwrite an explicit classification.

---

## 2. Governed Policy Attributes

| Attribute | Description | Default Global | Role Example (Server) |
| :--- | :--- | :--- | :--- |
| **Telemetry Interval** | Frequency of CPU, RAM, and disk reporting | `30s` | `10s` (High frequency) |
| **Require Remote Consent** | End-user approval prompt prior to screen share | `Yes (True)` | `No (False)` (Unattended) |
| **Max Tray Snooze Hours** | Maximum cumulative hours a user can snooze a patch reboot | `8 Hours` | `24 Hours` |
| **Forced Reboot HUD Timer** | Transparent countdown HUD timer after snooze expires | `300s (5m)` | `Disabled` |
| **Automated LAPS Rotation** | Rotation cadence, password length/mode, SID `-500` disablement | `30d / Random` | `14d / High Entropy` |
| **Step-Up MFA for Secrets** | Require RFC 6238 TOTP code before revealing LAPS/BitLocker | `Enabled` | `Enabled` |
| **Hardware &amp; Network Drift** | Track SMBIOS/PCI changes and rogue subnet transitions | `Enabled` | `Enabled` |
| **Self-Healing Flap Limit** | Max remediation runs per hour before tripping circuit breaker | `3 runs/hr` | `1 run/hr` |
| **Branding &amp; Icon Override** | Custom PNG/ICO embedded into generated `.exe`s, native Linux `.deb`/`.rpm` + GTK3 confirm dialogs, `vitrine-tray.exe` &amp; Linux tray | Inherit Parent | Client / Role / QuickSupport |
| **Tray Theme Mode (`tray_theme`)** | `auto` (follow OS Light/Dark preference) or explicit `light` / `dark` override across Windows &amp; Linux | `auto` | `dark` (or `light`) |

---

## 3. Condition Alert Matrix & Effective Policy Inspector

*   **Policy Condition Alerts & ITFlow / PSA Ticket Notes (`v2.8.0`)**: Define per-tier threshold rules (sustained CPU, memory, disk usage, offline grace, pending reboot age) dispatched cleanly to Slack, Microsoft Teams, Discord, PagerDuty, webhooks, or SMTP — plus automated PSA/ITFlow ticket creation with configurable recurring **ITFlow Update Notes** (`Add PSA Update Notes` + `Note: Internal` / `Note: Public`) suppressed cleanly during maintenance windows.
*   **Live Effective Policy Inspector (`GET /api/policies/effective/:deviceId`)**: Selecting any device in **Policies** displays the **Active Inheritance Chain** and final resolved settings applied to that endpoint.
