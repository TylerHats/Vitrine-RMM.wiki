# Architecture & Security Specification

Vitrine RMM is designed for zero-trust enterprise multi-tenancy and managed service provider (MSP) fleet governance.

---

## 1. Multi-Tenancy & Data Isolation

Vitrine RMM enforces strict boundaries across organizations:
*   **Tenants (Clients)**: Independent client companies with isolated device pools, sites, user permissions, and custom policies.
*   **Sites**: Physical offices, branches, or subnets within a tenant.
*   **Device Roles**: Functional classifications (e.g. Domain Controller, Database Server, Workstation, POS Endpoint, Hypervisor) that determine security and reboot strictness.

A technician assigned to a specific client tenant cannot query devices, execute scripts, reveal LAPS passwords, or open remote sessions for any other tenant.

---

## 2. Granular Role-Based Access Control (RBAC)

Vitrine RMM defines five strict permission tiers:

| Role | Scope | Remote Control | Background Shells & Registry | Policy & Scripts | LAPS Access |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MSP Super Admin** | Global | Full (Can bypass prompt) | Full NT AUTHORITY\SYSTEM | Create & Deploy Global | Full (Reveal & Rotate) |
| **Client Admin** | Single Tenant | Full within tenant | Read-Only | Manage Tenant Policies | Read-Only |
| **Senior Technician** | Assigned Clients | Full (Enforce consent) | Full Execution | Execute Approved | Timed-Reveal (Logged) |
| **Support Technician** | Assigned Clients | Consent Mandatory | Read-Only Tools | Execute Approved Runbooks | Denied |
| **Auditor / Read-Only** | Global or Client | Denied | Denied | Read-Only | Denied |

---

## 3. OpenID Connect / Authentik Single Sign-On (SSO)

Vitrine RMM natively integrates with OpenID Connect (OIDC) identity providers such as **Authentik**, **Keycloak**, **Entra ID / Azure AD**, and **Google Workspace**.

### Setup Steps:
1. In Authentik, create an **OAuth2/OpenID Provider**:
   *   Client Type: Confidential
   *   Redirect URI: `https://rmm.yourdomain.com/api/auth/oidc/callback`
   *   Scopes: `openid`, `profile`, `email`, `groups`
2. Create an **Application** in Authentik binding the provider.
3. In Vitrine RMM Settings (or Setup Wizard), input:
   *   Issuer URL: `https://auth.yourdomain.com/application/o/vitrine/`
   *   Client ID & Client Secret
4. Role claims mapping:
   *   Groups named `vitrine-super-admins` automatically map to `msp_super_admin`.
   *   Groups named `vitrine-senior-techs` automatically map to `senior_tech`.

---

## 4. Automated LAPS Engine (Local Administrator Password Solution)

Vitrine RMM eliminates shared local administrator credentials:
*   **Unique Passwords**: Each managed Windows endpoint generates a high-entropy 20-character password conforming to Windows complexity requirements.
*   **Cryptographic Vault**: Passwords are encrypted at rest using **AES-256-GCM** with unique initialization vectors (IVs) and authentication tags.
*   **Timed-Reveal Permissions**: When a technician reveals a LAPS password, a 15-minute countdown starts. After expiry, the password is masked in the UI.
*   **Automatic Rotation**: Passwords rotate every 30 days or immediately following technician usage.
*   **Tamper-Evident Audit Trail**: Every password reveal and rotation generates an immutable entry in the system audit log.

---

## 5. Endpoint Network Quarantine (Cyber Isolation)

During security incidents (such as active ransomware or malware outbreak), technicians can engage one-click **Cyber Isolation**:

### Firewall Mechanics:
When engaged, Vitrine RMM injects the following host firewall rules:
```powershell
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_IN" -Direction Inbound -Action Block -Profile Any -Priority 1
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_OUT" -Direction Outbound -Action Block -Profile Any -Priority 1
New-NetFirewallRule -DisplayName "VITRINE_QUARANTINE_ALLOW_RMM" -Direction Outbound -Action Allow -Protocol TCP -RemotePort 443, 8080 -Priority 0
```

### Result:
*   All inbound and outbound traffic to local LAN and internet is dropped immediately, preventing lateral movement and command-and-control exfiltration.
*   The outbound TLS WebSocket tunnel back to Vitrine and MeshCentral is preserved, allowing technicians to inspect processes, pull event logs, and run remediation scripts.
