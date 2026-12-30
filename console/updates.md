# Updates and QA Builds

Open **Updates** to compare installed and available versions of the game server and Dune Docker Console. Choose **Check for Updates** to refresh both. Each card shows its own progress during installation.

## Game Update

Checks and installs Funcom's current dedicated-server content through SteamCMD. Automatic game-update checks can be enabled on a rolling interval. Read-only checks use short, bounded retries and cache a successful result, while an actual installation keeps the longer download retry policy.

An authorized check can repair missing DNS settings in the orchestrator when a fresh container can resolve Steam. See [Game and Console updates](../how-to/updates.md) for the conditions. If **Fix SteamCMD and Retry** appears after a failed update, review the prompt before continuing. Retrying a game update can disconnect players.

Automatic updates can optionally install a newer Console release after the game update. Tank handling depends on the installed Console version. See [Automatic Restarts and Updates](../how-to/automation.md) and [Regis Tanks](../how-to/regis-tanks.md).

After new game files are installed, Dune Docker runs Funcom's database migration before starting the Battlegroup. Project-owned addon schemas and triggers are detached safely for the migration and restored afterward. Do not interrupt this step or close the SSH session when updating from the command line.

If a migration fails, the update stops instead of starting newer game binaries against an older database. Run `runtime/scripts/update-db.sh` to retry it and keep the complete output if support is needed.

The updater checks that the live database has the required Funcom patches before it reports success. This check also covers updates where Funcom tests the patches in a temporary database first.

**Install Game Files** downloads the dedicated-server depot and loads its container images without creating, migrating, or resetting a database. It is intended for a fresh host that will immediately restore an encrypted system backup. It refuses to run while a world server is active.

After a scheduled or command-line update, the Console checks the installed build again so an old update notice can clear. If the notice persists, compare the installed and available builds before starting another update.

## Console Update

Checks the latest public GitHub release and installs a selected release. The update helper rebuilds and replaces the Console, then the page reconnects to the new build. If reconnection does not occur, **Refresh Now** becomes available. Finished, failed, and cancelled updates replace the temporary **Updating** state so the page does not remain stuck on stale progress.

Use **Reinstall Console Files** to recover from an interrupted update or reinstall the current public release. The **Patch Notes** link beside the Console Update status opens the release details.

Release notes may require a Battlegroup restart when an update changes a running service such as the Autoscaler. Rebuilding the Console alone does not reload those processes; follow the update note for the version you install.

For v1.4.71, [restart the Battlegroup once](maps-and-sietches.md#polar-sink-and-the-facility) after installing both the Console release and the Blood and Ice Game Update so the new maps can register.

After updating to **v1.4.72**, restart the **Director** once from **Server Control** to load the updated dungeon and instance settings. Schedule this during a quiet period and wait for the Battlegroup to return to **Ready**.

### Updating to v1.4.84

Check `ADMIN_DB_POOL_SIZE` before updating. The Console now honors this setting, including an old override of 5. Remove the override to use the default of 12 connections.

The map queue fixes run in the Autoscaler. If it was already running during the Console update, run `runtime/scripts/dune autoscaler restart` from the installation directory during a quiet moment to load the updated script. A later Battlegroup restart also loads it.

### Upgrading from v1.4.82

Install the Console update as usual. Public servers using the default ports should extend their game UDP firewall and forwarding rules to `7777–7840` before starting additional maps. Keep `7888–7951` internal. With custom ports, check **Server Control → Health → Ports / Listeners** and follow [Change Game Ports](../how-to/change-game-ports.md).

Your existing Live Map defaults become **All Maps**. Instant Buyback is optional. Review any existing listings before enabling it, since qualifying listings can sell immediately.

### Upgrading from v1.4.81

Use the usual Console updater. The redesigned Market Board and vehicle cargo fixes become available after the Console update. Startup improvements apply on subsequent game starts and map reconciliations. Keep the conservative startup settings unless you need to tune a capable host. Regis Tanks on Funcom 1.6.05.1 remain experimental. See [Regis Tanks](../how-to/regis-tanks.md) before enabling the patch.

### Upgrading from v1.4.80

Use the normal Console updater. Existing installations can keep their database, passwords and API keys. Built-in backup schedules continue to run.

Before upgrading, identify external jobs that copy archives or import backups. After upgrading, follow [Backup access and off-host copies](backups-and-restore.md#backup-access-and-off-host-copies). Test a real download before retiring a shared key.

Review custom settings files that use shell commands or variable expansion. Replace them with literal values in supported assignments. Send one statement per read-only SQL, export or add-on request. Send writes through the authorized write operation.

Changing the Console password signs out browser sessions. API keys stay active unless you choose **Revoke All API Keys**. If you revoke them, update each integration. Repeated sign-in failures can briefly delay another attempt. Correct saved credentials before retrying.

Read-only map access masks the game join password, and the Console redacts sensitive log entries. If a previously shared log or download may contain the password, rotate it and send the replacement privately. Generate fresh Discord confirmation codes for pending links. Established links keep working.

### If a Console update fails

Open **Update Details**. The percentage identifies the last stage reached. For example, **62%** means the update reached the installation stage. Several failures can happen at this stage.

1. Read the last completed step and the suggested check. If you see a storage or permission warning, resolve it before retrying.
2. Use **Copy Details** to share the stage, available events and log path with support. This summary excludes the raw build log and helper container ID.
3. For more context, inspect `runtime/generated/web-self-update.log` in the installation folder on the server. Redact credentials and private details from any excerpts.
4. If **Retry Console Update** is available, select it once you have addressed the cause.

## QA Tester Access

Approved community members can authorize with Discord. The authorization broker verifies an allowed role and grants access to **Apply Pre-Release**, which installs current GitHub `main` when it is newer than the local build. **Reinstall Latest Public Release** returns the installation to the clean released codebase.

The sidebar shows **QA Preview** when the installed Console is a QA build. The Updates page shows the installed version.

The recognized roles are managed by the project community. Authorization is per Console and stays signed in across Console restarts while the grant is valid. Complete authorization only from a Console you trust.

Need to return to an earlier release? Follow [Restore a Previous Version](restore-previous-version.md).

{% hint style="warning" %}
Pre-release builds are for testing. Back up first, expect unfinished behavior, and report results—including a clear follow-up—through the QA channel.
{% endhint %}

## Step-by-Step Help

See [Update the Console or the Game](../how-to/updates.md) for choosing the correct operation, checking the result, and collecting failure logs. See [Automatic Restarts and Updates](../how-to/automation.md) for scheduling and diagnosis.
