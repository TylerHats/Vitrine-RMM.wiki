# Unified Encrypted Backups, Disaster Recovery & Self-Updater (`v2.5.0`)

Vitrine RMM includes a built-in encrypted backup engine (`backend/src/services/backup/index.ts`) and release channel self-updater (`backend/src/services/updater/index.ts`) managed under **Settings -> Backups & Updates**.

---

## 1. Unified AES-256-GCM Self-Backup Engine (`VRMMENC1`)

Every manual, scheduled, or pre-update backup (`POST /api/backups`) produces a self-contained, authenticated `.vrmm-backup.gz` archive:

1.  **Hot Atomic SQLite Snapshot**: Uses `better-sqlite3`'s native online SQLite Backup API (`db.backup(...)`) so WAL transactions are captured atomically without locking or corrupting live fleet telemetry.
2.  **Complete Recovery Bundle**: Packages `vitrine.db`, `.vault-key.json` (so AES-256-GCM LAPS & BitLocker secrets remain decryptable on a brand-new server), custom white-label `branding/` assets, and a JSON manifest (`appVersion`, `schemaVersion`, `sha256`, `createdAt`).
3.  **Authenticated `VRMMENC1` Envelope**: Compresses the bundle with `gzip` and encrypts it with **AES-256-GCM** using the 8-byte magic header `VRMMENC1`, random salt/IV, and 16-byte GCM authentication tag (keyed via a custom backup passphrase derived with `scrypt`, or the master vault key).
4.  **Retention Pruning**: Automatically prunes expired local archives beyond `backup_retention_count` while keeping `system_backups` metadata synchronized.

---

## 2. S3-Compatible Offsite Replication (AWS Signature V4)

Without requiring external CLI binaries, Vitrine RMM includes a pure Node `crypto` **AWS Signature V4 (`AWS4-HMAC-SHA256`)** client supporting:
*   **Amazon S3**
*   **Cloudflare R2**
*   **Backblaze B2 (S3 API)**
*   **MinIO / Self-Hosted S3 Gateways**

When enabled in **Settings -> Backups**, scheduled and manual `.vrmm-backup.gz` archives are automatically uploaded over HTTPS (`PUT`) with `x-amz-content-sha256` payload verification.

---

## 3. Schema-Aware Live Atomic Restore

Administrators can restore from a local snapshot (`POST /api/backups/:id/restore`) or upload an external `.vrmm-backup.gz` bundle (`POST /api/backups/upload-restore`):
1. Verifies the `VRMMENC1` header and GCM authentication tag (rejecting tampered or wrong-passphrase archives before touching disk).
2. Validates SQLite header magic (`SQLite format 3\0`) and checks `schemaVersion`:
   * **Older Schema Backups (`backupSchema < currentSchema`)**: Restores atomically and automatically runs forward idempotent schema migrations (`ensureSchemaUpgrades()`) so legacy backups upgrade seamlessly to `v2.5.0` (Schema v15).
   * **Newer Schema Backups (`backupSchema > currentSchema`)**: Safely blocks restore with an explicit instructions prompt to update Vitrine RMM first, preventing silent data loss.
3. Atomically swaps the live SQLite connection, restores `.vault-key.json` and `branding/`, and reloads the vault key in memory.

---

## 4. Stable vs. Alpha Self-Updater & Auto-Rollback

Under **Settings -> System Updates** (`GET /api/updater/status`, `POST /api/updater/check`, `POST /api/updater/apply`):
*   **Release Channels**: Choose **`stable`** (tagged production GitHub Releases only, recommended) or **`alpha`** (pre-release / preview tags).
*   **Bare-Metal Safe Update Workflow**:
    1. Automatically creates a **pre-update `VRMMENC1` encrypted backup** before pulling changes.
    2. Fetches the target GitHub release tag, runs `npm ci` + `npm run build` across `frontend` and `backend`.
    3. **Automatic Rollback**: If any build step fails, `updater/index.ts` immediately `git reset`s back to the prior working commit so the control plane is never left broken.
*   **Docker Container Detection**: When `VITRINE_DOCKER=true` (or `/.dockerenv` is present), Vitrine cleanly disables in-place `git` mutation and presents exact `docker compose pull && docker compose up -d` commands alongside version availability.
