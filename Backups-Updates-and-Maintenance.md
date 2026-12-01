# Encrypted Backups, Endpoint Restic Backups, Maintenance & Updates (`v3.1.0`)

Vitrine RMM includes AES-256-GCM control-plane snapshots, **modular Endpoint Restic Backups** (`backups` module), Step-Up MFA recovery key escrow, S3 offsite replication, quiet maintenance scheduling, and Docker/systemd upgrade automation.

---

## 1. AES-256-GCM Encrypted Control-Plane Backups (`VRMMENC1`)

*   **Atomic Full-State Snapshots (`GET` / `POST /api/backups`, `GET /api/backups/:id/download`)**:
    *   Uses SQLite hot online backup (`VACUUM INTO` / WAL checkpoint) bundled cleanly with custom white-label logos (`branding/`) and vault key material into encrypted **`.vrmm-backup.gz`** (`VRMMENC1` header) archives under `data/backups/`.
*   **Step-Up MFA Recovery Key Escrow (`POST /api/backups/recovery-key`, `POST /api/backups/acknowledge-key`)**:
    *   Super Admins can reveal or download an offline backup encryption recovery key after passing **RFC 6238 Step-Up MFA**. Restoring onto a fresh host (`POST /api/backups/upload`, `POST /api/backups/:id/restore`) validates the recovery key and automatically reloads the vault master key (`reloadVaultMasterKey()`) live without breaking encrypted secrets.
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
    *   `GET /api/devices/:id/backup/snapshots`, `GET .../snapshots/:snapshotId/files`, & `POST .../restore`: List encrypted snapshots, inspect directory/file trees live via `restic ls --json`, and restore either entire snapshots or checked paths cleanly via `--include` directly from **Endpoint Backups** or **Device Detail**.

---

## 3. Maintenance Windows & System Updates (`v3.1.0`)

*   **Maintenance Windows (`GET`/`POST`/`PUT`/`DELETE /api/maintenance-windows`)**: Suppress alert storms per Client, Site, Role, or Device during planned maintenance.
*   **Update Detection & Bare-Metal/Docker Upgrades (`GET /api/updater/status`)**: Checks GitHub Releases (`VITRINE_GITHUB_REPO`) against `v3.1.0` (Schema `v20`). Bare-metal `systemd` installs support pre-upgrade backup + Git fetch + rebuild (`frontend`, `backend`, Windows UCRT PEs, Linux POSIX agents) + auto-rollback, while `VITRINE_DOCKER=true` surfaces exact `docker compose pull && docker compose up -d` commands.
*   **Auto Agent Re-Sign & OTA Self-Update (`GET /api/agent/ota-manifest`, `POST /api/devices/:id/ota-update`)**: Automatically re-signs Windows PE templates on version updates when enabled and pushes atomic OTA updates (`SHA-256` + `WinVerifyTrust` verified) to connected endpoints over WSS.
