# Installation & Setup Guide (`v3.2.0`)

This guide covers deploying **Vitrine RMM v3.2.0** cleanly on bare-metal Debian/Ubuntu (`systemd`) or via hardened multi-architecture Docker Compose (`linux/amd64` & `linux/arm64`) — with **zero MeshCentral dependency**.

---

## 1. System Requirements

### Hardware & Toolchain Prerequisites
*   **CPU**: 2 Cores minimum (4 Cores recommended for fleets > 500 endpoints).
*   **RAM**: 2 GB minimum (4 GB+ recommended; 4 GB swap/RAM recommended when compiling native Windows PE & Linux POSIX C++17 templates from source).
*   **Disk**: 20 GB free storage (NVMe SSD recommended for SQLite WAL, WebM recordings, and telemetry caching).
*   **Runtime & Media Tools**:
    *   **Node.js `>=20.19.0`** (Node 22 LTS recommended) and `npm`
    *   **`ffmpeg`** and **`openssl`** (pre-installed inside Docker images via static `ffmpeg`; install via `sudo apt-get install -y ffmpeg openssl` on bare-metal hosts) for automatic server-side VP8 `.webm` session recording and TLS certificate generation (Intel AMT CIRA / proxy tests).
*   **Native Agent Build Toolchains** (bare-metal only — pre-baked in Docker images):
    *   **`clang`**, **`lld`**, and **`mingw-w64`** (`g++-mingw-w64-x86-64`, `binutils-mingw-w64-x86-64`) to compile all 5 native 64-bit UCRT Windows PE templates in `backend/windows-agent/build.sh`.
    *   **`g++`** plus cross-compiler **`g++-aarch64-linux-gnu`** (on `x86_64`) or **`g++-x86-64-linux-gnu`** (on `arm64`) to compile desktop & headless C++17 Linux native binaries (`vitrine-agent-linux-{x86_64,arm64}` and `-headless-*`) in `backend/posix-agent/build.sh`.
    *   **macOS Universal Builds**: `.github/workflows/macos-agent.yml` compiles universal (`arm64` + `x86_64`, `-mmacosx-version-min=12.0`) `vitrine-agent-macos-universal` and Swift `VitrineHelper` on `macos-15`, signs with Apple Developer ID Hardened Runtime (`codesign --force --options runtime --timestamp` when Apple secrets are configured, gated by `REQUIRE_APPLE_SIGNING=true` on tagged releases, or ad-hoc fallback), and publishes `vitrine-macos-universal.tar.gz` + `.sha256` to GitHub Releases. Vitrine fetches/caches this archive into `data/macos-cache/` (optionally pinned via `VITRINE_MACOS_PINNED_SHA256`) at runtime and builds tenant-branded `.pkg` installers natively on Linux with zero Xcode dependency.
*   **Network Ports**:
    *   `8080/tcp` — Vitrine RMM Web UI, REST API, `/ws/agent`, `/ws/media/:sessionId`, `/ws/terminal`, `/ws/telemetry`, `/ws/proxy-selftest`, `/ws/amt-kvm/:deviceId`, and `/ws/amt-sol/:deviceId` (place behind Nginx, Caddy, Traefik, or Cloudflare Tunnel with TLS termination).
    *   `4433/tcp` — *(Optional)* Native Intel vPro / AMT CIRA MPS TLS listener (started **only** when the opt-in `intel_amt` Feature Module is enabled and configured).

---

## 2. Automated Bare-Metal Installation (`systemd`)

```bash
git clone https://github.com/TylerHats/Vitrine-RMM.git
cd Vitrine-RMM
chmod +x install.sh
./install.sh
```

### What `install.sh` Performs
1. Verifies/installs **Node.js `>=20.19.0`**, **`npm`**, **`ffmpeg`**, **`openssl`**, **`ca-certificates`**, `clang`, `lld`, `mingw-w64`, and the POSIX cross-compiler (`g++-aarch64-linux-gnu` / `g++-x86-64-linux-gnu`) cleanly (`DEBIAN_FRONTEND=noninteractive`).
2. Installs dependencies cleanly across `frontend/` and `backend/` (`npm ci`).
3. Builds the React 18 frontend (`frontend/dist`) and TypeScript backend + 5 native Windows UCRT PE templates (`backend/dist/windows-agents/*.exe`) + 4 Linux x86_64/ARM64 C++17 native agents (`backend/dist/posix-agents/`).
4. Creates/assigns a dedicated locked `vitrine` system user (`VITRINE_SERVICE_USER`), locks `./data` subdirectories (`backups/`, `packages/`, `signed-agents/`, `signing-staging/`, `recordings/`, `macos-cache/`, `tmp/`) down with `chmod 700` while preserving `.env` (`0600`) secrets across upgrades.
5. Safely installs and starts a non-root sandboxed `/etc/systemd/system/vitrine-rmm.service` (`ProtectSystem=strict`, `ReadWritePaths=<data> <branding>`, `NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectKernelTunables=true`, `ProtectKernelModules=true`, `ProtectControlGroups=true`, `RestrictNamespaces=true`, `RestrictSUIDSGID=true`, `LockPersonality=true`, `UMask=0077`, and **`VITRINE_DISABLE_GIT_SELF_PULL=true`** by default so in-app `git pull` stays disabled on read-only service deployments — upgrade via `./install.sh` or override explicitly with `VITRINE_ENABLE_GIT_SELF_PULL=true`) without interfering with any neighboring MeshCentral 2 installation. Supported flags: `--systemd`, `--no-systemd`, `--non-interactive`.

### Managing `vitrine-rmm.service`
```bash
sudo systemctl status vitrine-rmm
sudo journalctl -u vitrine-rmm -f
sudo systemctl restart vitrine-rmm
```

---

## 3. Multi-Arch Docker Compose Deployment (`linux/amd64` & `linux/arm64`)

Use **named Docker volumes** (`vitrine_data` and `vitrine_branding`) so Docker initializes `/app/data` and `/app/branding` with non-root `node:node` (`1000:1000`) ownership automatically:

```yaml
services:
  vitrine-rmm:
    image: tylerhats/vitrine-rmm:3.2.0
    container_name: vitrine-rmm
    ports:
      - "127.0.0.1:8080:8080"
      # Optional: add this mapping ONLY if enabling opt-in Intel AMT CIRA MPS (omitted in repo default docker-compose.yml)
      # - "4433:4433"
    volumes:
      - vitrine_data:/app/data
      - vitrine_branding:/app/branding
    environment:
      - PORT=8080
      - DATA_DIR=/app/data
      - BRANDING_DIR=/app/branding
      - NODE_ENV=production
      - VITRINE_DOCKER=true
      # - VITRINE_TRUST_PROXY=true
      # - VITRINE_PUBLIC_URL=https://rmm.example.com
      # - VITRINE_MASTER_KEY_FILE=/run/secrets/vitrine_master_key
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
    pids_limit: 256
    mem_limit: 2g
    restart: unless-stopped

# Image entrypoint already runs /usr/bin/tini -- node dist/server.js as PID 1.

volumes:
  vitrine_data:
  vitrine_branding:
```

To also launch an optional legacy MeshCentral 2 container alongside Vitrine for migrations (`Agent Migration Hub`):
```bash
docker compose --profile full-stack up -d
```

For full container environment variables, see [`DOCKER_README.md`](https://github.com/TylerHats/Vitrine-RMM/blob/main/DOCKER_README.md).

---

## 4. First-Run Super Admin Bootstrap, MeshCentral-Free OOBE & Feature Modules

1. **Create Initial MSP Super Admin & Verify TOTP**: Fresh databases contain zero default/demo credentials. Enroll an RFC 6238 authenticator app, record your **8 single-use emergency recovery codes**, and verify a live 6-digit code before entering the Setup Wizard.
2. **MeshCentral-Free Setup Wizard (`OnboardingWizardModal`)**:
   *   **Branding, Theme Defaults & QuickSupport Portal**: Configure your brand name, crop a square logo/icon with `IconCropModal`, choose adaptive Web & Endpoint Tray theme defaults (`theme_mode` / `tray_theme_mode`: `system`, `dark`, or `light`), and customize `/remote` QuickSupport portal branding.
   *   **Live Reverse Proxy Self-Test Suite**: Run automated browser-driven tests directly from OOBE or Settings:
       *   `POST /api/proxy-tls/test` (forwarded headers, `VITRINE_TRUST_PROXY`, TLS certificate check)
       *   `GET /ws/proxy-selftest` (real WSS upgrade, ping/pong latency & binary frame echo)
       *   `POST /api/proxy-tls/upload-probe` (5 MB + optional 25 MB upload detecting HTTP `413` / body-size caps)
       *   `GET /api/proxy-tls/download-probe` (5 MB unbuffered stream with `X-Accel-Buffering: no`)
       *   `GET /api/proxy-tls/timeout-probe?seconds=10` (plus optional `65s` deep probe detecting 60s `proxy_read_timeout`)
       *   Displays Pass/Warn/Fail cards with copyable remediation configs for **Nginx**, **Nginx Proxy Manager**, **Caddy**, **Traefik**, **Apache**, and **Cloudflare Tunnel**.
   *   **Code Signing API, OEM Warranty APIs & Setup Guide**: Point to an Authenticode signing service (`POST /sign` with `None`, `Bearer`, `X-API-Key`, or custom header, `30000ms` default timeout, optional self-signed TLS, `auto_resign_on_update`), run **Live Test Sign** (`POST /api/signing/test-sign`), and configure encrypted **OEM Hardware Warranty Lookup APIs** (Dell TechDirect, Lenovo, HP) under **Settings -> SSO, PSA & SMTP**.
   *   **Global Admin Feature Modules (`Settings -> Feature Modules`)**: Enable/disable optional platform modules dynamically across the navigation, Device Detail tabs, Policies, Search, and backend APIs (disabled modules return `403` for non-admins):
       *   **Enabled by Default**: `virtualization` (`Hypervisors & Virtualization`), `network_topology` (`Network, L2 Topology & Out-of-Band Redfish`).
       *   **Disabled by Default (Opt-In)**: `backups` (`Endpoint Backup & Recovery`), `documentation` (`Runbooks & Knowledge Base`), `psa_ticketing` (`Built-In PSA Tickets & Time Tracking`), `guest_access` (`Guest & Vendor Access Portal`), `shadow_it` (`Shadow IT & Rogue Tool Detection`), `intel_amt` (`Intel vPro / AMT Out-of-Band Engine`).

<p align="center">
  <img src="images/settings-warranty-apis.png" alt="OEM Hardware Warranty Lookup APIs Configuration" width="90%" />
</p>

<p align="center">
  <img src="images/settings-overview.png" alt="Vitrine RMM Focused Settings" width="90%" />
</p>

<p align="center">
  <img src="images/feature-modules-settings.png" alt="Global Admin Feature Modules Toggles" width="90%" />
</p>

### `Settings` Navigation Tabs Reference
`SettingsView` organizes configuration into 9 focused views:
*   **`Users, Clients & Roles`** (`users`)
*   **`Feature Modules`** (`modules`)
*   **`Branding & Portal`** (`branding`)
*   **`Code Signing, Proxy & Remote Engine`** (`agents`)
*   **`MFA & API Keys`** (`security`)
*   **`Fields, Windows & Backup Policies`** (`policies`)
*   **`SSO, PSA & SMTP`** (`notifications`)
*   **`Updates & System Backups`** (`updates`)
*   **`All Sections`** (`all`)

---

## 5. Upgrading to `v3.2.0` & Removed Features

*   **Automatic Schema Migration (`v21`)**: Startup automatically upgrades SQLite WAL databases cleanly up to Schema `v21` (export an encrypted `.vrmm-backup.gz` archive before upgrading), adding single-use `consumed_at`/`consumed_by` tracking on `remote_consent_requests`, QuickSupport `t-quicksupport` sandbox tenant isolation (`quicksupport_require_tech_code`), hierarchical `agent_update_policies`, `v2:` canonical audit log framing, HKDF vault subkeys, `VITRINE_MASTER_KEY_FILE` Docker Secrets support, and **22** granular RBAC permissions.
*   **Removed Active MDM Profile Management**: MDM profile creation, CRUD tabs, policy bindings, and `/api/mdm-profiles` endpoints remain removed. Passive read-only OS MDM enrollment inventory (`mdm_compliance_status`, `mdm_provider`) remains preserved on devices.
*   **Opt-In Module Defaults**: `documentation`, `psa_ticketing`, and `guest_access` start **OFF** by default in **`Settings -> Feature Modules`** — re-enable any module used prior to upgrading.
*   **Bare-Metal Runtime Tools**: Re-running `./install.sh` automatically installs missing `ffmpeg`, `openssl`, and `ca-certificates` packages (or install manually via `apt`/`dnf`) so `.webm` session recording and TLS cert generation function out of the box.
*   **Optional MeshCentral Transition**: Existing MeshCentral-managed fleets can transition gradually via **Agent Migrations** without requiring MeshCentral during new installs.

---

## 6. Clean Uninstallation & Selective Data Retention (`uninstall.sh`)

```bash
# Interactive wizard (keep all data, pick datasets individually, or full wipe)
./uninstall.sh

# Non-interactive automated examples:
./uninstall.sh --non-interactive --export-backup ~/vitrine-final.vrmm-backup.gz --keep-backups --keep-env
./uninstall.sh --non-interactive --purge-all-data --remove-agents --remove-dir
```

`uninstall.sh` cleanly stops and removes `vitrine-rmm.service` (without touching any external MeshCentral 2 service or directory), supports exporting a final `0600` unencrypted snapshot (`--export-backup`), queues pre-shutdown `self_uninstall` tasks for up to 15s when `--remove-agents` is passed, rejects mutually exclusive flag combinations (`--purge-all-data` + `--keep-*`), and provides granular CLI retention flags including **`--keep-vault`**.
*   `--keep-db` *(keep `data/vitrine.db*`)*
*   `--keep-vault` *(keep `data/.vault-key.json`)*
*   `--keep-backups` *(keep `data/backups/`)*
*   `--keep-recordings` *(keep `data/recordings/`)*
*   `--keep-packages` *(keep `data/packages/`, `signed-agents/`, `signing-staging/`, `macos-cache/`)*
*   `--keep-branding` *(keep custom `branding/` logos)*
*   `--keep-env` *(keep `.env` secrets & host config)*
*   `--purge-all-data` + optional `--remove-dir` *(complete data and installation directory removal after confirmation / non-interactive flag)*
