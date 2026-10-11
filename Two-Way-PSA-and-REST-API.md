# Two-Way PSA & ITFlow Synchronization

Vitrine RMM provides bidirectional integration with Professional Services Automation (PSA) tools, with turnkey support for **ITFlow** and open REST webhooks.

---

## 1. Bidirectional Ticket Synchronization

*   **Alert-to-Ticket Creation**: When critical events trigger (e.g. storage volume under 5%, ransomware detection, or failed backup), Vitrine automatically creates a ticket in ITFlow.
*   **Telemetry Appending**: Diagnostic system details (CPU model, RAM, IP address, BitLocker status, and recent Event Log warnings) are appended directly to the ticket notes.
*   **Self-Healing Auto-Close**: When an automated self-healing runbook successfully resolves the root issue (e.g. restarting a stopped service or clearing a full cache), the corresponding ticket is automatically updated and marked *Resolved*.

---

## 2. Webhook Event Bus & Developer REST API

Vitrine RMM exposes an open REST API and webhook bus for third-party integrations:

### Common API Endpoints:
*   `GET /api/devices` — Enumerate managed fleet with real-time status and health.
*   `GET /api/devices/:id/laps?reveal=true` — Retrieve or reveal local administrator password (audited).
*   `POST /api/devices/:id/quarantine` — Engage or revoke network cyber isolation.
*   `POST /api/scripts/:id/run` — Queue mass script execution across targeted endpoints.
*   `POST /api/psa/webhook` — Ingest external ticket status changes from ITFlow.

---

## 3. Executive QBR & Fleet Health Report Generator

The Executive QBR module generates branded, client-facing PDF health summaries and Quarterly Business Review packages:
*   **Fleet Health Index Score**: Out-of-100 composite index evaluating uptime, patch compliance, and vulnerability mitigations.
*   **Security Metrics**: BitLocker volume encryption coverage, EDR sensor freshness, and cyber isolation events.
*   **Proactive Value Highlighting**: Quantifies issues resolved by self-healing automations without downtime or billable tech hours.
*   **One-Click PDF Export**: Uses client branding and print styling for distribution to client stakeholders.
