# Encrypted Backups, Maintenance Windows & System Updates (`v2.8.0`)

Vitrine RMM includes native encrypted control-plane snapshots, Step-Up MFA recovery key escrow, S3 offsite replication, quiet maintenance scheduling, and Docker/systemd upgrade automation.

---

## 1. AES-256-GCM Encrypted System Backups (`VRMMENC1`)

*   **Atomic Full-State Snapshots (`GET` / `POST /api/backups`, `GET /api/backups/:id/download`)**:
    *   Uses SQLite hot online backup (`VACUUM INTO` / WAL checkpoint) bundled cleanly with custom white-label logos (`branding/`) and vault key material into encrypted **`.vrmm-backup.gz`** (`VRMMENC1` header) archives under `data/backups/`.
*   **Step-Up MFA Recovery Key Escrow (`POST /api/backups/recovery-key`, `POST /api/backups/acknowledge-key`)**:
    *   Super Admins can reveal or download an offline backup encryption recovery key after passing **RFC 6238 Step-Up MFA**. Restoring onto a fresh host (`POST /api/backups/upload`, `POST /api/backups/:id/restore`) validates the recovery key and automatically reloads the vault master key (`reloadVaultMasterKey()`) live without breaking existing encrypted LAPS/BitLocker rows.
*   **Offsite S3 SigV4 Sync (`POST /api/backups/sync-offsite`, `GET /api/backups/offsite`, `POST /api/backups/offsite/pull`)**:
    *   Pushes encrypted `.vrmm-backup.gz` archives to AWS S3, Backblaze B2, Cloudflare R2, MinIO, or Wasabi using native AWS Signature Version 4.

---

## 2. Maintenance Windows (`GET` / `POST` / `PUT` / `DELETE /api/maintenance-windows`)

*   **Suppress Alert Storms During Planned Work**: Schedule recurring or one-time maintenance windows per Client Tenant, Site, Device Role, or individual endpoint to pause non-critical watchdog triggers and coordinate reboot approvals cleanly.

---

## 3. Docker & Bare-Metal System Updates (`v2.8.0`)

*   **Update Detection (`GET /api/updater/status`, `POST /api/updater/channel`, `POST /api/updater/notify`)**: Checks GitHub Releases (`VITRINE_GITHUB_REPO`) against the running instance version (`v2.8.0`, SQLite Schema `v19`).
*   **Bare-Metal Self-Update (`POST /api/updater/execute`)**: Under native Linux `systemd` installs (when `VITRINE_DOCKER` is `false` and `VITRINE_DISABLE_GIT_SELF_PULL` is not `true`), creates an automatic pre-upgrade backup, fetches the target release commit, builds `frontend/` & `backend/` (including native 6-section Windows UCRT PE templates and Linux `x86_64`/`arm64` C++17 POSIX agents), and restarts `vitrine-rmm.service` with automatic rollback on failure.
*   **Immutable Container Upgrades (`VITRINE_DOCKER=true`)**: Surfaces exact pull/recreate commands (`docker compose pull && docker compose up -d`) while preserving `/app/data` and `/app/branding` volumes cleanly.

