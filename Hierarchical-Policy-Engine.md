# Hierarchical Policy Engine, Live Tray Push & Two-Way Consent (`v3.5.0`)

Vitrine RMM features a 4-tier cascading policy engine (plus a dedicated QuickSupport On-Demand profile) designed to balance MSP-wide standards with granular client, branch, and server role overrides. Note: Active MDM profile management remains removed while preserving passive read-only OS MDM enrollment inventory (`mdm_compliance_status`, `mdm_provider`).

<p align="center">
  <img src="images/policies-consent-settings.png" alt="Server-Enforced Two-Way Remote Consent Policy Controls" width="84%" />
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

### Live WSS Post-Install Tray Menu Editor, Icon Override & Square Cropper

<p align="center">
  <img src="images/policies-tray-editor.png" alt="Live Companion Agent Tray Branding, Icon Override & Interactive Popup Menu Editor" width="84%" />
</p>

*   **Live Post-Install Push Over WSS (`PoliciesView` -> `POST /api/policies/:id/tray-icon` & `PUT /api/policies/:id`)**: Saving any policy change or uploading a custom icon automatically pushes the updated icon PNG, brand label, tooltip, theme mode (`inherit`/`dark`/`light`/`system`, mapped to `theme_mode` / `tray_theme_mode` / `ThemeMode` where explicit `dark` or `light` admin policies always override local OS preference), support URL, and canonical popup menu items (`message_support`, `open_url`, `endpoint_status`, `copy_hostname_ip`, `custom_info`, `separator`) immediately to all connected online endpoints via WebSockets (`tray_config_push`) across Windows Win32 (`vitrine-tray.exe`, honoring `AppsUseLightTheme` / `SystemUsesLightTheme` + `uxtheme.dll` + dark `COMBOBOX`), Linux GNOME & KDE Plasma (`vitrine-tray.py` via Gio D-Bus XDG Portal + `kdeglobals`), and macOS (`VitrineHelper` `NSApp.appearance` + dynamic AppKit materials).
*   **Square Icon Cropper (`IconCropModal`)**: Upload and crop PNG, JPEG, WebP, or ICO branding cleanly into multi-DPI Windows executable icons (`16px / 32px / 48px`) and Linux/macOS tray icons.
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

## 3. Server-Enforced Two-Way Remote Consent (`v3.5.0`)

Interactive Remote Desktop connections (`POST /api/devices/:id/remote-session`) enforce single-use (`consumed_at`, `consumed_by`) user privacy consent directly on the Vitrine control plane via `/api/devices/:id/consent-status`, `/api/devices/:id/remote-consent/request`, `/api/agent/consent-response`, and WSS/task-queue signaling:

| Control | Policy Field | Default Global | Behavior |
| :--- | :--- | :--- | :--- |
| **End-User Consent Prompt** | `require_remote_consent` | `Enabled (1)` | Blocks interactive sessions until approved or explicitly exempt |
| **Consent Prompt Timeout** | `consent_timeout_sec` | `30s` (`5s–300s`) | Maximum wait time for the local user to click **Allow** or **Deny** |
| **Action If Consent Times Out** | `consent_timeout_action` | `deny` (`allow`/`deny`) | Automatically permits or cancels the request when the timer expires |
| **When Locked or at Sign-In Screen** | `consent_skip_when_locked` | `Enabled (1)` | Skips prompting when real OS lock/greeter state reports no active unlocked user session |
| **Skip Consent Prompt by Device Role** | `consent_skip_roles` | `["Server","Domain Controller"]` | Exempts unattended infrastructure roles (configurable per tier with parent-inherit toggles) |
| **Ghost Session Exemption** | `mode === 'ghost'` | Always Exempt | **Ghost Sessions** run silently in an isolated background session without prompting |

---

## 4. Governed Policy Attributes, Event IDs & PSA Auto-Close

| Attribute | Description | Default Global | Role Example (Server) |
| :--- | :--- | :--- | :--- |
| **Telemetry Interval** | Frequency of CPU, RAM, and disk reporting | `30s` | `10s` (High frequency) |
| **Remote Consent & Lock Check** | Two-Way Allow/Deny prompt, timeout action, lock/login screen check & role skips | `Yes (30s / deny)` | Exempt (`Server` role) |
| **Max Tray Snooze & Countdown** | Max cumulative reboot snooze hours and forced countdown HUD timer | `8h / 300s` | `24h / Disabled` |
| **Automated LAPS Rotation** | Rotation cadence, password length/mode, custom local admin username & built-in admin hardening | `30d / Random` | `14d / High Entropy` |
| **Step-Up MFA for Secrets** | Require RFC 6238 TOTP before revealing secrets or saving weakening policy overrides | `Enabled` | `Enabled` |
| **Event ID & Custom Field Alerts** | Trigger alerts on Windows Event Logs (`Log`, `EventID`, `Source`, `Level`) or custom field thresholds | Inherit | Security / Disk Event IDs |
| **Direct SMTP & PSA Auto-Close** | High-priority direct email recipients + automatic PSA ticket resolve/close on recovery | Inherit | On-Call Direct Alert + Auto-Close |

*   **Live Effective Policy Inspector (`GET /api/policies/effective/:deviceId`)**: Inspects the resolved inheritance chain and simulated consent resolution for any endpoint directly inside **Policies**.
*   **Hierarchical Screen Hold Themes (`blank_screen_theme_json`, `Global > Role > Client > Site`)**:
    *   Configure what local users see when a technician enables **Blank User Screen** during a remote session: **`black`** (solid blank blackout), **`branded_message`** (customizable dark/light card with accent color, title, and message), or **`video`** (upload MP4/WebM clips up to `25 MB` via `POST /api/policies/:id/hold-theme-video` with SHA-256 verification, local agent cache, loop/audio toggles, and optional banner overlay).
    *   Rendered behind `WDA_EXCLUDEFROMCAPTURE` (Windows) and `NSWindow.sharingType = .none` (macOS) so technicians continue viewing the live desktop while end users see only the Hold Theme until disconnected.

<p align="center">
  <img src="images/policies-icon-cropper.png" alt="Interactive Square EXE and Tray Icon Cropper Modal" width="78%" />
</p>
