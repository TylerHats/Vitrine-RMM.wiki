# Hierarchical Policy Inheritance Engine

Vitrine RMM features a 4-tier cascading policy engine designed to balance MSP-wide standards with granular client, branch, and server role overrides.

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
```

### Creating & Managing Tier Policies
Administrators can create new Client, Site, or Role policies directly from the **Policies** view (`POST /api/policies`), edit existing policy parameters (`PUT /api/policies/:id`), or remove custom tier overrides (`DELETE /api/policies/:id`).

---

## 2. Governed Policy Attributes

| Attribute | Description | Default Global | Role Example (Server) |
| :--- | :--- | :--- | :--- |
| **Telemetry Interval** | Frequency of CPU, RAM, and disk reporting | `30s` | `10s` (High frequency) |
| **Require Remote Consent** | End-user approval prompt prior to screen share | `Yes (True)` | `No (False)` (Unattended) |
| **Max Tray Snooze Hours** | Maximum cumulative hours a user can snooze a patch reboot | `8 Hours` | `24 Hours` |
| **Forced Reboot HUD Timer** | Bottom-left transparent countdown timer after snooze expires | `300s (5m)` | `Disabled` |
| **Automated LAPS Rotation** | Rotation interval, password length, and rotate-on-access grace | `30d / 24 chars` | `14d / 32 chars` |
| **Step-Up MFA for Secrets** | Require RFC 6238 TOTP code before revealing LAPS/BitLocker | `Enabled` | `Enabled` |
| **Hardware & Network Drift** | Track PCI vendor changes and flag rogue subnet transitions | `Enabled` | `Enabled` |
| **Self-Healing Flap Limit** | Max remediation runs per hour before tripping circuit breaker | `3 runs/hr` | `1 run/hr` |

---

## 3. Live Effective Policy Inspector

Under the **Policies** view, selecting any endpoint queries `GET /api/policies/effective/:deviceId` and displays:
*   The **Active Inheritance Chain** showing every tier applied to that device.
*   The final resolved values for telemetry cadence, remote consent, reboot snooze limits, forced HUD countdowns, and Step-Up MFA enforcement.
