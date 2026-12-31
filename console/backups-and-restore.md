# Backups and Restore

The Backups page manages full PostgreSQL backups and clearly labels why each backup was created.

| Type | Meaning |
|---|---|
| Manual Backup | Created directly by an administrator. |
| Automatic Backup | Created by the scheduled backup service. |
| Restore Safety Backup | Created before a risky repair/editor action so that change can be reversed. |
| Market Bot Backup | Created before Market Bot mutates exchange data. |

## Backup access and off-host copies

For an external copy job, open **Settings → API & Integrations → API Keys → Create Key → Backups → Custom**. Select **Download Database Backup** (`backups:download-database`) for game database archives, or the separate `backups:download-system` action for encrypted system archives. Include the list or create actions the job uses. Broad Backups Read or Read+Write keys can still list archives. Verify a real download using the new key, then retire the old one after checking its other consumers.

Review delegated Console roles separately. Database downloads require backup read access and the explicit database download grant. Admin or wildcard access alone is insufficient, and existing denials still apply.

Use a signed-in Console owner account for database and system imports or restores. API keys cannot perform these operations. Confirm database restores and leave room for a safety copy of the populated database. If the safety copy fails, correct the problem before retrying.

## Restore Identity

If a backup's Battlegroup ID differs from the current deployment, choose deliberately:

- **Adopt Backup ID** when moving the same server to replacement hardware.
- **Keep Current ID** when importing data into a different server identity.

The Console refuses to guess because characters and server identity are related.

During a restore, Console and addon database activity pauses automatically until PostgreSQL has finished replaying the backup and restoring project-owned triggers. This prevents background tasks from recreating a trigger in the middle of `pg_restore`; no market-history or addon data needs to be deleted manually.

{% hint style="danger" %}
A restore replaces the active database state. Download or preserve important backups before cleanup, and read the identity warning carefully.
{% endhint %}

See [Database Backup Identity](../technical/console/database-backups.md) for the full decision matrix.

To move an existing Funcom Hyper-V server, follow [Migrate a Hyper-V Database](../getting-started/migrate-hyper-v-database.md) to export, transfer, import, and restore both required backup files safely.

## Encrypted System Backups

A database backup contains game data but not the host configuration. Use **System Backups (Encrypted)** when moving or rebuilding an entire Dune Docker installation. A system backup contains a fresh database dump together with `.env`, `runtime/generated`, and `runtime/secrets`, including the Funcom token and Console credentials.

Archive sizes vary with world and player data and the files under `runtime/generated`. Archived game and container diagnostics are optional. Select **Include Diagnostic Logs** for a manual System Backup or its automatic schedule when you want those logs in the archive. Console settings and the administration audit log are included with the standard backup.

If **Saved Passphrase** shows **Not Saved** after upgrading from a Console older than v1.4.75, save your original passphrase again under **Backups → System Backups**. Existing encrypted backups still use the passphrase they were created with. Subsequent updates preserve the saved passphrase.

This is not a full VPS or disk image. It does not archive the downloaded game images/files, Docker image and build caches, operating system, arbitrary host files or every existing backup archive. Install the required game files on the destination and restore the installation state through the supported restore flow. Keep separate copies of any unrelated host data you need.

Choose a strong passphrase and keep it somewhere separate from the archive. The passphrase cannot be recovered by the project. The Console can create, download, import, preview, and restore these archives without buffering a multi-gigabyte upload in memory.

On a new host, the first-run wizard can install the required game files and restore a system backup before the Battlegroup is started. A restore previews its effects first, preserves the replaced local state in a safety copy, restores the database and configuration, starts the restored Battlegroup, and reloads the Console. A restore launched later from the Backups page instead leaves Dune services stopped for you to start from Server Control after reviewing the result.

{% hint style="warning" %}
The safety copy is not encrypted. It stays on the host under `runtime/backups/restore-<timestamp>/` and contains the replaced `.env` and every secret, including the previous Funcom token and Console credentials. The five newest copies are kept by default. Do not share or sync that folder, and delete copies you no longer need.
{% endhint %}

See [Database and System Backups](../technical/console/database-backups.md) for migration steps, identity choices, retention, security, and command-line equivalents.

## Schedule System Backups

The Console can create encrypted system backups on a timer. This is separate from the automatic database backups. It is off by default, and you need to sign in with the administrator password to save its passphrase.

1. Open **Backups → System Backups** and find **Automatic System Backups**.
2. Under **Saved Passphrase**, enter a passphrase twice and select **Save Passphrase**. It needs at least 12 characters and 5 different characters. Keep your own copy somewhere other than the server, because the Console cannot show it again.
3. Set **First Backup Time**, which uses the server's local time, and **Repeat Every**, from 1 to 168 hours. The defaults are `04:30` and 24 hours.
4. Set **Keep Newest** to the number of automatic archives to keep. The default is 7.
5. Leave **Include Diagnostic Logs** off unless you need archived game and container logs. They can make backups much larger.
6. Turn on the **Automatic System Backups** switch. If you change the settings later, select **Save Settings**.

Check that **Current Status** is **Enabled**, **Timer** is **Active**, and **Next Run** shows the time you expect. After the first run, confirm that **Last Run** reports success.

- **Retention:** each scheduled run removes automatic archives beyond the number you keep. It never removes manual or imported archives.
- **Changing the passphrase:** older archives still need the passphrase they were created with, so keep the old one for as long as you keep those archives.
- **After moving to a new host:** archives do not contain the saved passphrase. Save it again on the new host and turn the schedule back on.

{% hint style="warning" %}
Scheduled archives are stored on the same server, under `runtime/backups/system/`. Copy them to another machine regularly, or a failed drive can take the backups with it.
{% endhint %}

If a run fails, read **Last Message** first, then check the service log on the host:

```bash
journalctl -u dune-awakening-system-backup.service
```

See [Scheduled system backups](../technical/console/database-backups.md#scheduled-system-backups) for command-line setup and details about how each run works.

## Server Transfer Import

Use [Server Transfer Import](../how-to/import-server-transfer.md) to migrate players or bases from a compatible self-hosted database, including CubeCoders AMP.
