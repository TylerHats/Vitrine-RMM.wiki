# Legacy MeshCentral 2 Transition Guide (`v3.4.2`)

> **Notice:** In **Vitrine RMM v3.4.2**, MeshCentral 2 is **no longer required**. All agent transport, multi-tab PTY terminals, background management tools, interactive remote control, Two-Way Remote Consent, Ghost Sessions, and server-side WebM recordings run **100% natively** over Vitrine's built-in WSS control plane (`/ws/agent`, `/ws/media/:sessionId`, `/ws/terminal`).

This page has moved to the primary agent and remote-control documentation:
👉 **[Native WSS Agents, Remote Control, Ghost Sessions & Migrations](Native-WSS-Agents-and-Remote-Control)**

---

## Migrating an Existing Fleet from MeshCentral 2

If you are upgrading from an earlier Vitrine release or bringing an existing MeshCentral 2 deployment across:

1. **Docker Users (`docker-compose.yml`)**: Run `docker compose --profile full-stack up -d` only if you want an optional isolated `vitrine-meshcentral` container alongside Vitrine during transition.
2. **Configure Legacy Connection**: Enter your MeshCentral server URL and Login Token under **Settings -> Code Signing, Proxy & Remote Engine** (or directly in **Agent Migrations**).
3. **Run the 4-Step Migration Hub (`Agent Migrations`)**:
   * **Scan & Map** legacy MeshCentral groups to Vitrine Clients & Sites
   * **Batch Deploy** native EV-signed Vitrine WSS agents
   * **Verify Health Gate** (`/ws/agent` WSS connection, `rpc_exec`, and fresh telemetry)
   * **Clean Uninstall** legacy `MeshAgent` through the verified native Vitrine agent
