# Hierarchical Policy Inheritance Engine

Vitrine RMM features a multi-tiered rules engine designed to balance global consistency with granular endpoint customization.

---

## 1. The 4-Tier Inheritance Hierarchy

Settings cascade downward from the MSP level down to individual device roles:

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

### Inheritance Cascade Rules:
1. **Base Configuration**: Every device starts by inheriting all attributes from the **Global MSP Baseline**.
2. **Client Override**: If the device's tenant has a defined policy, any explicitly set attributes override the Global baseline.
3. **Site Override**: If the device's physical branch/site has a policy, those values take precedence over both Global and Client tiers.
4. **Role Override**: The **Device Role** is the most specific tier. Role policies (e.g. *Mission Critical Servers* or *POS Terminals*) have final authority over patch reboot enforcement and remote privacy consent.

---

## 2. Governed Policy Attributes

| Attribute | Description | Default Global | Role Example (Server) |
| :--- | :--- | :--- | :--- |
| **Telemetry Interval** | Frequency of CPU, RAM, and disk reporting | `30s` | `10s` (High frequency) |
| **Require Remote Consent** | End-user approval prompt prior to screen share | `Yes (True)` | `No (False)` (Servers unattended) |
| **Consent Timeout** | Countdown duration before default action | `30s` | `0s` (Instant connect) |
| **Consent Timeout Action** | Action taken if unattended (`cancel` or `autoconnect`) | `cancel` | `autoconnect` |
| **Auto-Lock on Disconnect** | Force Windows lock screen when tech disconnects | `True` | `False` |
| **Patch Window Schedule** | Allowed window for downloading and staging updates | `Tuesdays @ 02:00 AM` | `Sundays @ 03:00 AM` |
| **Reboot Enforcement** | Action taken when pending reboots are detected | `Prompt 4h, then force` | `Maintenance window only (manual)` |
| **Self-Healing Watchdogs** | Automatic execution of condition runbooks | `Enabled` | `Enabled` |

---

## 3. Real-Time Inheritance Conflict Resolution

Vitrine RMM provides a visual **Effective Policy Inspector** under the *Policy Hierarchy* navigation tab:
*   Technicians can select any device across any tenant to view the resolved effective policy.
*   The inspector renders the **Active Inheritance Chain**, displaying exactly which tier contributed each active rule.
