# Encrypted Backups, Self-Updater, Agent Rollouts & Maintenance (`v3.4.2`)

Vitrine RMM (`Schema v23`) provides **Streaming V3 AES-256-GCM control-plane snapshots (`VRMMENC2`, backward-compatible with `VRMMENC1`)**, **modular Endpoint Restic Backups** (`backups` module), Step-Up MFA recovery key escrow & Dual-Control restore gating, S3 offsite replication, a **Split Control Plane vs. Per-OS Agent Binary Slot Updater (`Windows`, `Linux`, `macOS` under `$DATA_DIR/agent-slots/`) with Pre-Update Compatibility Warning Modals & Watchdogs**, and a **Hierarchical Agent Rollout & Protocol Compatibility Engine**.

---

## 1. Streaming V3 AES-256-GCM Control-Plane Backups (`VRMMENC2` + `VRMMENC1`)

*   **Streaming Chunked Snapshots (`GET` / `POST /api/backups`, `GET /api/backups/:id/download`)**:
    *   Uses SQLite hot online backup (`VACUUM INTO` staged inside isolated `data/tmp/` with `0700` permissions — compatible with Docker `read_only: true`) streamed via USTAR tar + gzip + **`VRMMENC2` chunked 64 KiB AES-256-GCM AEAD** (with monotonic chunk indexing and final-flag truncation rejection) into encrypted **`.vrmm-backup.gz`** archives under `data/backups/`, avoiding large-buffer RAM/V8 string ceilings while retaining full read/restore compatibility with legacy `VRMMENC1` backups.
*   **Step-Up MFA Recovery Key Escrow & Atomic Restore Ordering (`POST /api/backups/recovery-key`, `POST /api/backups/acknowledge-key`)**:
    *   Vault/DR encryption supports **`VITRINE_MASTER_KEY_FILE`** (Docker Secrets/file path), **`VITRINE_MASTER_KEY`** / **`LAPS_MASTER_SECRET`** (with deterministic DR key derivation + legacy salt fallback), or auto-generated `0600` `.vault-key.json`. Super Admins can reveal or download an offline backup encryption recovery key after passing **RFC 6238 Step-Up MFA**. Restoring from file (`POST /api/backups/upload`, `POST /api/backups/:id/restore`, gated by Dual-Control when `backup_restore` rule is enabled) validates the passphrase, extracts & restores `.vault-key.json` **before** calling `reopenDatabase()` and `runDatabaseMigrations()`, and reloads live vault keys (`reloadVaultMasterKey()`) seamlessly.
*   **Offsite S3 SigV4 Sync (`POST /api/backups/sync-offsite`, `GET /api/backups/offsite`, `POST /api/backups/offsite/pull`)**:
    *   Pushes encrypted `.vrmm-backup.gz` archives to AWS S3, Backblaze B2, Cloudflare R2, MinIO, or Wasabi using native AWS Signature Version 4.

---

## 2. Modular Endpoint Backup & Recovery (`backups` Module — OFF by Default)

<p align="center">
  <img src="images/endpoint-backups-restic.png" alt="Restic REST/S3 Storage Targets and Granular File Recovery Browser" width="90%" />
</p>

*   **Storage Targets (`GET`/`POST`/`DELETE /api/backup-storage-targets`)**: Configure **`local`** (Local Host Path), **`smb` / `nfs`** (with automatic OS mount/unmount wrappers — Windows `net use` and Linux/macOS `mount -t cifs` / `mount_smbfs` / `mount -t nfs`), **`rest`** (append-only `rest:https://...` Restic REST Server targets), or **`s3`** (AWS S3 / Backblaze B2 / Wasabi / MinIO with encrypted keys injected via environment variables).
*   **Automated Restic Setup, Snapshots, File Browser & Selective Restore**:
    *   `POST /api/devices/:id/backup/restic-run`: Automatically detects/installs `restic` on Windows/Linux/macOS endpoints (`winget`, `apt`, `dnf`, `brew`), mounts network targets automatically if needed, initializes an encrypted repository, runs an incremental snapshot, and prunes retention (`--keep-daily`, `--keep-weekly`).
    *   `GET /api/devices/:id/backup/snapshots`, `GET .../snapshots/:snapshotId/files`, & `POST .../restore`: List encrypted snapshots, inspect directory/file trees live via `restic ls --json`, and restore either entire snapshots or checked paths cleanly via `--include` directly from **Endpoint Backups** or **Device Detail** — enforced by **`assertSafeRestoreTargetPath()`** path hardening blocking UNC/device namespace paths, `..` traversal segments, bare Windows drive roots, and protected OS directories (`/`, `/bin`, `/etc`, `/usr`, `/System`, `C:\Windows`, `C:\Program Files`, etc.).

---

## 3. Split Control Plane vs. Per-OS Agent Binary Slots & Rollback Watchdog

<p align="center">
  <img src="images/settings-updates-channels.png" alt="Vitrine RMM Dual-Channel Updater with Commit Parity and Auto-Rollback Watchdog" width="90%" />
</p>

Vitrine separates **Control Plane (Server & Web UI)** updates from **Per-OS Endpoint Agent Binary Slots (`Windows`, `Linux`, `macOS`)** so server upgrades, macOS GitHub runner delays, and single-OS hotfixes never block one another:

*   **Control Plane Channels (`GET /api/updater/status`, `POST /api/updater/channel`)**:
    *   **Stable Channel**: Tracks named GitHub Releases (`VITRINE_GITHUB_REPO`, e.g., `v3.4.2`) paired with numbered multi-arch Docker Hub tags (`tylerhats/vitrine-rmm:3.4.2`, `:latest`) and compares release tag commit hashes (`commitSha`) directly against `main`. When a Stable release points to the same commit as `main`, switching between Stable and Alpha accurately reports **Up to Date** with no false downgrade warning.
    *   **Alpha Channel**: Tracks the latest commits on GitHub `main` (`pendingAlphaCommits`) for bare-metal rebuild testing, while guarding against unsafe Alpha -> Stable switches if an installed Alpha build introduces a newer database schema than the latest Stable release (`canSwitchAlphaToStable`). *(Note: CI publishes server container images only for GitHub Releases, never a rolling `:alpha` Docker tag.)*
*   **Container vs. Bare-Metal Server Upgrade Execution (`POST /api/updater/execute`)**:
    *   In **Docker (`VITRINE_DOCKER=true`)**, creates a pre-upgrade encrypted `.vrmm-backup.gz` archive and presents exact `docker compose pull && docker compose up -d` commands on Stable (or `docker compose build && docker compose up -d` from source on Alpha) for the server container — **while endpoint agent updates happen directly inside the UI below without rebuilding the container**.
    *   On **Bare-Metal `systemd`**, `install.sh` sets `VITRINE_DISABLE_GIT_SELF_PULL=true` by default because `ProtectSystem=strict` mounts the code tree read-only under non-root `vitrine`; host admins upgrade via `git pull && ./install.sh` (or enable `VITRINE_ENABLE_GIT_SELF_PULL=true` explicitly for in-app pre-update backup -> git fetch/checkout -> clean rebuild -> auto Authenticode re-signing -> `systemctl restart`).
*   **Per-OS Endpoint Agent Binary Slots (`GET /api/updater/agent-slots`, `$DATA_DIR/agent-slots/<family>/`)**:
    *   **Independent Storage & Channels (Docker & Bare-Metal Ready)**: Windows (`vitrine-*-template.exe`), Linux (`x86_64`/`arm64` desktop & headless), and macOS (`vitrine-agent-macos-universal` + `VitrineHelper`) agent artifacts persist inside `$DATA_DIR/agent-slots/` (`/app/data/agent-slots/` in Docker) with per-OS **Stable Releases** (`v*` or targeted `agent-windows-v*` / `agent-linux-v*` / `agent-macos-v*`) vs. **Alpha Agents** (`alpha-agents` prerelease + `agent-manifest.json`) selection (`POST /api/updater/agent-slots/:family/channel`, `POST /api/updater/agent-slots/:family/update`).
    *   **Resilient macOS Runner Handling (`pendingCiBuild`)**: Working `macos-cache` / `agent-slots/macos` binaries remain active across control-plane updates whenever GitHub's `macos-15` runner queues or fails past capacity — displaying a non-blocking *CI build pending/queued* notice while `buildOtaManifestPayload()` and agent check-ins advertise truthful per-OS slot versions without false macOS OTA loops.
    *   **Manual `.tar.gz` Upload & Atomic `.prev` Rollback**: Upload CI artifacts or local builds via `POST /api/updater/agent-slots/:family/upload` (flat tar-entry check, no symlink/path traversal, PE `MZ`/ELF/Mach-O magic validation, automatic Windows Authenticode re-signing) and roll back immediately via `POST /api/updater/agent-slots/:family/rollback` (`mode: 'previous' | 'bundled'`).
    *   **Pre-Update Compatibility Warning Modal (`GET /api/updater/agent-slots/:family/preflight`)**: Before updating any agent slot, pushing fleet updates, or upgrading the control plane, Vitrine inspects active enrolled endpoints and displays a modal listing every endpoint below `MIN_SUPPORTED_AGENT_VERSION` (`2.4.0`), with missing/unparseable version, or running legacy protocol `v1` that may fail automated OTA self-updates and risk losing connection.
*   **Pre-DB Boot Watchdog & Instant Rollback (`checkPendingBootWatchdogBeforeDb()`, `POST /api/updater/rollback`)**:
    *   Records a persistent boot-verification watchdog marker across restarts and evaluates **`checkPendingBootWatchdogBeforeDb()`** on startup *before* SQLite database initialization or migrations run. If an update fails consecutive boot attempts (`bootAttempts >= 2` with `update_auto_rollback = 1`), Vitrine rolls back the repository commit and pre-update SQLite backup snapshot before touching the live DB schema. Super Admins can also trigger manual rollback from **Settings -> Updates & System Backups**.

---

## 4. Hierarchical Agent Rollout Engine, Compatibility & Endpoint Self-Rollback

<p align="center">
  <img src="images/settings-updates-rollout.png" alt="Hierarchical Agent Rollout Policies and Live Multi-OS Agent Fleet Compatibility Table" width="90%" />
</p>

Configure exactly **when and whether endpoints update** across all four precedence tiers (`Device > Site > Client > Global`) under **Settings -> Updates & System Backups -> Agent Rollout & Compatibility**:

*   **Rollout Policy Controls (`GET` / `PUT /api/updater/agent-policies`, `DELETE /api/updater/agent-policies/:id`)**:
    *   **Modes**: `auto_immediate` (push right after server upgrades), `scheduled_window` (maintenance days & UTC hour range), `manual_only` (administrator push only via `POST /api/updater/push-agents`), or `pinned` (`pinned_version` version pinning).
    *   **Safety & Tray Options**: Toggle **`update_tray`** (update endpoint tray/helper companion alongside service binary), **`auto_rollback`** (endpoint `.ota.prev` watchdog roll-back), and **`allow_newer_agents`** (forward compatibility permitting newer test agents to remain connected without forced downgrade).
*   **Wire Protocol `v1` / `v2` Backward & Forward Compatibility (`GET /api/updater/agent-fleet`)**:
    *   Vitrine enforces `MIN_SUPPORTED_AGENT_VERSION = '2.4.0'` and negotiates wire protocol `v1` / `v2`, classifying every connected agent (`up_to_date`, `update_available`, `forward_compat`, `legacy_compat`, `unsupported`) cleanly in the Fleet Status table.
*   **Bidirectional Endpoint OTA Rollback & Signing (`GET /api/agent/ota-manifest`, `POST /api/updater/resign-agents`)**:
    *   `buildOtaManifestPayload()` (`familyVersions`) and `/api/agent/checkin` compare each endpoint against its OS slot's active version rather than blindly requiring all OSes to match the server package version. Server builds/re-signs Windows PE binaries (`win-agent` via Authenticode webhook + PE integrity checks), Linux POSIX binaries + `vitrine-tray.py` (`x86_64`/`arm64`), and macOS Universal binaries (`vitrine-agent-macos-universal` + `VitrineHelper`, signed via Apple Developer ID Hardened Runtime `codesign --force --options runtime --timestamp` in `.github/workflows/macos-agent.yml`, or ad-hoc fallback) with SHA-256 verification and Ed25519 update manifest signatures.
    *   On endpoints, Windows (`win_ota.hpp`) and POSIX (`posix_tasks.hpp`) agents preserve the previous executable as `.ota.prev`, mark updates pending until the new binary passes post-restart WSS handshake verification, and automatically self-restore `.ota.prev` on startup failure. On systemd Linux desktops, `KillMode=process` + `systemd-run --user` ensures the desktop tray icon stays alive across background daemon OTA restarts.

---

## 5. Maintenance Windows & Selective Uninstallation Retention

*   **Maintenance Windows (`GET`/`POST`/`PUT`/`DELETE /api/maintenance-windows`)**: Suppress alert storms per Client, Site, Role, or Device during planned maintenance.
*   **Clean Uninstall Retention (`./uninstall.sh`)**: Supports `--keep-vault` (independent of `--keep-db`), mutual-exclusion flag safety, removes `/usr/local/bin/vitrine-setup-code`, dispatches pre-shutdown `--remove-agents` (`self_uninstall` tasks waited up to `65s` before stopping `vitrine-rmm.service`), and supports pre-removal `--export-backup` (`0600` unencrypted `.tar.gz` tarball safeguard warning).
