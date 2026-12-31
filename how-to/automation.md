# Set Up Automatic Restarts and Updates

Daily restarts and game updates are separate schedules. Enabling one does not enable the other.

## Daily Restart

Open **Admin Tools → Restart Schedule → Daily Restart**. Enable the service, choose **Daily Restart Time**, set **In-Game Notice Before (Min)**, and save.

The displayed schedule uses **local server time**, not necessarily your browser's timezone. Check the status and time shown after saving. Use the Restart Queue for supported changes you want to collect for a later restart rather than applying each immediately.

From v1.4.69, a scheduled restart skips a Battlegroup you manually stopped. Start it explicitly when you want it online again.

## Automatic Game Updates

Open **Updates** and configure automatic game updates. Review all of these choices:

- Whether update checking is enabled and how often it runs.
- Whether available updates should actually be applied.
- Whether players should be notified and the warning times.
- Whether to wait for an empty server, and the maximum wait.
- **Update the Console after a game update**: check for and install a newer official Dune Docker release after updating the game.

Select **Save Auto Updates** to apply the settings together. Use **Install Timer** or **Repair Timer** when prompted, then check the timer status.

To receive restart and update notifications in Discord or another service, configure [Webhooks](../console/settings.md#webhook-notifications).

Checking for updates alone does not install them. A busy server can delay installation according to the wait policy. On v1.4.69, **Disable before, restore after the update** opts into the older Tank management workflow. From v1.4.70, automatic updates use the same Tank compatibility check as manual updates. A compatible update keeps Tanks enabled. An unverified update pauses before shutdown. [Regis Tanks](regis-tanks.md)

During the automatic update countdown, the updater waits up to 30 seconds between player count checks. It skips the remaining warnings as soon as a check confirms zero players. The initial update announcement can still appear.

If a count check fails, the player count is unknown. The countdown keeps its original deadline. If you configured the updater to wait for an empty server, an unknown count delays the start until a check confirms zero players or the maximum wait expires.

Automatic Console updating is optional; checking for game updates does not by itself enable it.

## Automatic System Backups

Encrypted system backups have their own schedule under **Backups → System Backups → Automatic System Backups**. Save a passphrase before turning it on. Follow [Schedule System Backups](../console/backups-and-restore.md#schedule-system-backups).

## If a Schedule Does Not Run

From your project directory, collect:

```bash
runtime/scripts/dune restart-schedule status
runtime/scripts/dune update auto status
```

If the status reports a host systemd timer, inspect that timer and its service:

```bash
sudo systemctl status dune-awakening-scheduled-restart.timer dune-awakening-scheduled-restart.service --no-pager -l
sudo systemctl status dune-awakening-auto-update.timer dune-awakening-auto-update.service --no-pager -l
```

For a coordinator-managed installation, collect the coordinator logs through the Console instead. Not every installation has host timers or `runtime/generated/restart-schedule.log`. Missing that file alone is not evidence of failure.

Report the configured time, server timezone, Console version, schedule status, and logs around the missed run. An enabled timer without a next trigger needs investigation; “enabled” alone is not proof that it is scheduling work.
