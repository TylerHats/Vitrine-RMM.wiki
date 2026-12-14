# Encrypted Backups, Self-Updater, Agent Rollouts & Maintenance (`v3.3.0`)

Vitrine RMM (`Schema v22`) provides **Streaming V3 AES-256-GCM control-plane snapshots (`VRMMENC2`, backward-compatible with `VRMMENC1`)**, **modular Endpoint Restic Backups** (`backups` module), Step-Up MFA recovery key escrow & Dual-Control restore gating, S3 offsite replication, a **Dual-Channel Self-Updater with Auto-Rollback Watchdogs**, and a **Hierarchical Agent Rollout & Protocol Compatibility Engine**.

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

## 3. Dual-Channel System Self-Updater & Rollback Watchdog (`v3.3.0`)

<p align="center">
  <img src="images/settings-updates-channels.png" alt="Vitrine RMM Dual-Channel Updater with Commit Parity and Auto-Rollback Watchdog" width="90%" />
</p>

*   **Stable vs. Alpha Channels with Commit Parity (`GET /api/updater/status`, `POST /api/updater/channel`)**:
    *   **Stable Channel**: Tracks named GitHub Releases (`VITRINE_GITHUB_REPO`, e.g., `v3.3.0`) paired with numbered multi-arch Docker Hub tags (`tylerhats/vitrine-rmm:3.3.0`, `:latest`) and compares release tag commit hashes (`commitSha`) directly against `main`. When a Stable release points to the same commit as `main`, switching between Stable and Alpha accurately reports **Up to Date** with no false downgrade warning.
    *   **Alpha Channel**: Tracks the latest commits on GitHub `main` (`pendingAlphaCommits`) for bare-metal rebuild testing, while guarding against unsafe Alpha -> Stable switches if an installed Alpha build introduces a newer database schema than the latest Stable release (`canSwitchAlphaToStable`). *(Note: CI publishes container images only for GitHub Releases, never a rolling `:alpha` Docker tag.)*
*   **Container vs. Bare-Metal Upgrade Execution (`POST /api/updater/execute`)**:
    *   In **Docker (`VITRINE_DOCKER=true`)**, creates a pre-upgrade encrypted `.vrmm-backup.gz` archive and presents exact `docker compose pull && docker compose up -d` commands on Stable (or `docker compose build && docker compose up -d` from source on Alpha).
    *   On **Bare-Metal `systemd`**, `install.sh` sets `VITRINE_DISABLE_GIT_SELF_PULL=true` by default because `ProtectSystem=strict` mounts the code tree read-only under non-root `vitrine`; host admins upgrade via `git pull && ./install.sh` (or enable `VITRINE_ENABLE_GIT_SELF_PULL=true` explicitly for in-app pre-update backup -> git fetch/checkout -> clean rebuild -> auto Authenticode re-signing -> `systemctl restart`).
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
    *   Server builds/re-signs Windows PE binaries (`win-agent` via Authenticode webhook + PE integrity checks), Linux POSIX binaries + `vitrine-tray.py` (`x86_64`/`arm64`), and macOS Universal binaries (`vitrine-agent-macos-universal` + `VitrineHelper`, signed via Apple Developer ID Hardened Runtime `codesign --force --options runtime --timestamp` in `.github/workflows/macos-agent.yml` when configured, or ad-hoc fallback) with SHA-256 verification.
    *   On endpoints, Windows (`win_ota.hpp`) and POSIX (`posix_tasks.hpp`) agents preserve the previous executable as `.ota.prev`, mark updates pending until the new binary passes post-restart WSS handshake verification, and automatically self-restore `.ota.prev` on startup failure. On systemd Linux desktops, `KillMode=process` + `systemd-run --user` ensures the desktop tray icon stays alive across background daemon OTA restarts.

---

## 5. Maintenance Windows & Selective Uninstallation Retention

*   **Maintenance Windows (`GET`/`POST`/`PUT`/`DELETE /api/maintenance-windows`)**: Suppress alert storms per Client, Site, Role, or Device during planned maintenance.
*   **Clean Uninstall Retention (`./uninstall.sh`)**: Supports `--keep-vault` (independent of `--keep-db`), mutual-exclusion flag safety, removes `/usr/local/bin/vitrine-setup-code`, dispatches pre-shutdown `--remove-agents` (`self_uninstall` tasks waited up to `65s` before stopping `vitrine-rmm.service`), and supports pre-removal `--export-backup` (`0600` unencrypted `.tar.gz` tarball safeguard warning).
