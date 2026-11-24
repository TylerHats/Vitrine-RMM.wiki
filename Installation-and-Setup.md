# Installation & Setup Guide (`v2.8.0`)

This guide covers deploying **Vitrine RMM v2.8.0** cleanly on bare-metal Debian/Ubuntu (`systemd`) or via multi-architecture Docker Compose (`linux/amd64` & `linux/arm64`).

---

## 1. System Requirements

### Hardware & Toolchain Prerequisites
*   **CPU**: 2 Cores minimum (4 Cores recommended for fleets > 500 endpoints).
*   **RAM**: 2 GB minimum (4 GB+ recommended; 4 GB swap/RAM recommended when compiling native Windows PE & Linux POSIX C++17 templates from source).
*   **Disk**: 20 GB free storage (NVMe SSD recommended for SQLite WAL & telemetry caching).
*   **Runtime & Native Agent Build Toolchains** (bare-metal only — pre-baked in Docker images):
    *   **Node.js 20+** and `npm`
    *   **`clang`**, **`lld`**, and **`mingw-w64`** (`g++-mingw-w64-x86-64`, `binutils-mingw-w64-x86-64`) to compile all 5 native 64-bit UCRT Windows PE templates in `backend/windows-agent/build.sh`.
    *   **`g++`** plus cross-compiler **`g++-aarch64-linux-gnu`** (on `x86_64`) or **`g++-x86-64-linux-gnu`** (on `arm64`) to compile desktop & headless C++17 Linux native binaries (`vitrine-agent-linux-{x86_64,arm64}` and `-headless-*`) in `backend/posix-agent/build.sh`.
    *   *(Optional macOS Universal builds)*: macOS binaries require Apple's proprietary `MacOSX.sdk` and therefore cannot bundle SDK headers inside public Linux Docker images. Build natively on a macOS runner/CI workflow (`backend/posix-agent/build.sh`), or supply `osxcross` (`oa64-clang++`/`o64-clang++` + `lipo`) or drop a prebuilt binary at `backend/posix-agent/prebuilt/vitrine-agent-macos-universal`.
*   **Network Ports**:
    *   `8080/tcp` — Vitrine RMM Web UI & REST/WebSocket control plane (place behind Nginx, Caddy, Traefik, or Cloudflare Tunnel with TLS termination).
    *   `443/tcp` (or `4430/tcp`) — MeshCentral 2 agent tunnel and WebRTC/relay traffic.

---

## 2. Automated Bare-Metal Installation (`systemd`)

```bash
git clone https://github.com/TylerHats/Vitrine-RMM.git
cd Vitrine-RMM
chmod +x install.sh
./install.sh
```

### What `install.sh` Performs
1. Verifies **Node.js 20+** & `npm` and checks/installs `clang`, `lld`, `mingw-w64`, and the POSIX cross-compiler (`g++-aarch64-linux-gnu` / `g++-x86-64-linux-gnu`).
2. Installs dependencies cleanly across root, `frontend/`, and `backend/` (`npm ci`).
3. Builds the React 18 frontend (`frontend/dist`) and TypeScript backend + 5 native Windows UCRT PE templates (`backend/dist/windows-agents/*.exe`) + 4 Linux x86_64/ARM64 C++17 native agents (`backend/dist/posix-agents/`).
4. Locks `./data`, `./data/signed-agents`, and `./data/signing-staging` down with `chmod 700` while preserving existing `.env` secrets across upgrades.
5. Safely installs and starts `/etc/systemd/system/vitrine-rmm.service` without interfering with any existing MeshCentral 2 installation on the same host.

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
    image: tylerhats/vitrine-rmm:latest
    container_name: vitrine-rmm
    ports:
      - "8080:8080"
    volumes:
      - vitrine_data:/app/data
      - vitrine_branding:/app/branding
    environment:
      - PORT=8080
      - DATA_DIR=/app/data
      - BRANDING_DIR=/app/branding
      - NODE_ENV=production
      - VITRINE_DOCKER=true
      # Set ONLY when running behind a trusted reverse proxy (Nginx/Caddy/Traefik/Cloudflare Tunnel)
      # - VITRINE_TRUST_PROXY=true
      # - VITRINE_PUBLIC_URL=https://rmm.example.com
    restart: unless-stopped

volumes:
  vitrine_data:
  vitrine_branding:
```

To also launch an isolated co-packaged MeshCentral 2 container:
```bash
docker compose --profile full-stack up -d
```

For full container environment variables, see [`DOCKER_README.md`](https://github.com/TylerHats/Vitrine-RMM/blob/main/DOCKER_README.md).

---

## 4. First-Run Super Admin Bootstrap & Setup Wizard

1. **Create Initial MSP Super Admin & Verify TOTP**: Fresh databases contain zero default/demo credentials. You must enroll an RFC 6238 authenticator app, record your **8 single-use emergency recovery codes**, and verify a live 6-digit code before unlocking the control plane.
2. **Guided Setup Wizard**:
   *   **Branding & QuickSupport Portal**: Configure your brand name, crop a custom logo/icon with `IconCropModal`, and customize the `/remote` QuickSupport portal route and domain.
   *   **3-Option MeshCentral 2 Integration**: Connect via (A) MeshCentral Web UI Login Key, (B) in-app WebSocket Login Token auto-generator (supports 2FA without storing passwords), or (C) `meshctrl.js` CLI.
   *   **Reverse Proxy, EV Signing, OIDC & Key Escrow**: Validate proxy forwarding & TLS, point to an optional Authenticode signing microservice (`POST /sign`), configure OIDC (`S256 PKCE`) SSO, and export your `.vrmm-backup.gz` recovery passphrase.

<p align="center">
  <img src="images/settings-overview.png" alt="Vitrine RMM Focused Settings & Branding" width="90%" />
</p>

> **Focused Settings, Dedicated Devices Inventory & Linux Onboarding (`v2.8.0`)**: **Fleet Dashboard** now focuses exclusively on fleet health cards/metrics while mass endpoint management lives on the dedicated **Devices** page (`DevicesView` with clickable column sorting and searchable `+ More Filters`). When onboarding **Linux** endpoints, Vitrine serves native click-to-run **`.deb` / `.rpm`** GUI installers with GTK3 confirmation dialogs alongside **Headless Linux Server** agents (`.sh` or packages) and OS-auto-detecting **`/remote` QuickSupport** downloads with `curl`/`wget` fallback one-liners.

---

## 5. Clean Uninstallation

```bash
./uninstall.sh
```
Optionally cleans only Vitrine companion agents across managed endpoints (leaving MeshAgent intact), exports a final backup, removes `vitrine-rmm.service`, and preserves any separate host MeshCentral installation.
