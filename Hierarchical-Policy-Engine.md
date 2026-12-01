# Hierarchical Policy Engine, Visual Tray & Dynamic Banners (`v3.0.0`)

Vitrine RMM features a 4-tier cascading policy engine (plus a dedicated QuickSupport On-Demand profile) designed to balance MSP-wide standards with granular client, branch, and server role overrides. Note: In **v3.0.0**, active MDM profile management was removed while preserving passive read-only OS MDM enrollment inventory (`mdm_enrolled`, `mdm_provider`).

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
  └─ Governs /remote branding, square EXE/tray icon, elevation & session consent defaults
```

### Visual Tray Menu Editor, Theme Tracking & Square Icon Cropper
*   **Interactive Visual Tray Preview (`PoliciesView`)**: Configure `tray_brand_name`, `tray_theme` (`auto` OS tracking, `light`, or `dark`), accent color, custom menu item labels/order/actions, and preview the live tray popup side-by-side in Light and Dark themes before syncing to Windows (`vitrine-tray.exe`), Linux GTK3 tray, and macOS `VitrineHelper`.
*   **Square Icon Cropper (`IconCropModal`)**: Upload and crop PNG, JPEG, WebP, or ICO branding cleanly into multi-DPI Windows executable icons (`16px / 32px / 48px / 64px`) and Linux/macOS tray icons.
*   **Cross-Platform Device Role Lock**: Auto-detects chassis, DMI, battery, and server roles while letting technicians manually lock an endpoint's role in **Device Detail**.

---

## 2. Dynamic Notice & Reboot Snooze Banner Designer

<p align="center">
  <img src="images/visual-banner-designer.png" alt="Visual Dynamic Notice and Reboot Snooze Banner Designer" width="82%" />
</p>

*   **Visual Banner & Reboot Prompt Editor (`PoliciesView` & `POST /api/devices/:id/send-notice`)**:
    *   Design custom glassmorphic desktop banners with live preview, scope targeting (**Global / Client / Site / Role / Device**), custom header labels, accent colors, `Open URL`, `Acknowledge`, and `Dismiss` buttons.
    *   **Reboot Banner Mode**: Adds `Reboot Now`, configurable **Snooze interval dropdown** (`15m`, `30m`, `60m`, `120m`, `240m`), max cumulative snooze cap, live countdown timer, and optional force-reboot expiry.
    *   **Cross-OS Native Delivery & Telemetry (`POST /api/agent/banner-ack`, `GET /api/devices/:id/banner-acks`)**: Delivered live over WSS `/ws/agent` (with HTTP check-in fallback) and rendered natively via Win32 custom-painted dialogs (`vitrine-tray.exe` with `banner-ack-outbox.json` handoff), Linux desktop notification/dialog helpers (`zenity`/`kdialog`/`notify-send`), and macOS `VitrineHelper` floating glassmorphic `NSPanel` banners — recording `acknowledge`, `dismiss`, `snooze`, `open_url`, and `reboot_now` events back to Vitrine.

---

## 3. Governed Policy Attributes, Event IDs & PSA Auto-Close

| Attribute | Description | Default Global | Role Example (Server) |
| :--- | :--- | :--- | :--- |
| **Telemetry Interval** | Frequency of CPU, RAM, and disk reporting | `30s` | `10s` (High frequency) |
| **Remote Consent & Lock Check** | Require user consent; auto-detect lock/login screens and timeout action | `Yes (True)` | `No (False)` (Unattended) |
| **Max Tray Snooze & Countdown** | Max cumulative reboot snooze hours and forced countdown HUD timer | `8h / 300s` | `24h / Disabled` |
| **Automated LAPS Rotation** | Rotation cadence, password length/mode, custom local admin username | `30d / Random` | `14d / High Entropy` |
| **Step-Up MFA for Secrets** | Require RFC 6238 TOTP before revealing LAPS/OS Keys/BitLocker | `Enabled` | `Enabled` |
| **Event ID & Custom Field Alerts** | Trigger alerts on Windows Event Logs (`Log`, `EventID`, `Source`, `Level`) or custom field thresholds | Inherit | Security / Disk Event IDs |
| **Direct SMTP & PSA Auto-Close** | High-priority direct email recipients + automatic PSA ticket resolve/close on recovery | Inherit | On-Call Direct Alert + Auto-Close |

*   **Live Effective Policy Inspector (`GET /api/policies/effective/:deviceId`)**: Inspect the resolved inheritance chain for any endpoint directly inside **Policies**.
