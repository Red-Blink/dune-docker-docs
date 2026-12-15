# Import Players and Bases from Another Server

Open **Backups → Server Transfer Import** as the Console owner. The importer can read a compatible self-hosted Dune database, including CubeCoders AMP.

## Prepare Both Servers

- Update both servers to matching game database versions and ask the affected players to sign out.
- Take a backup before transferring. For a merge into an existing account, use a fresh, blank destination character. Merge can replace progression and add items to the destination inventory.
- Connect to the source locally or use the built-in SSH tunnel for a remote source. A directly connected database needs to be reachable from the Console host.

As of v1.4.76, self-hosted operators can set the source form defaults in `.env` using `ADMIN_TRANSFER_SOURCE_HOST`, `ADMIN_TRANSFER_SOURCE_PORT`, `ADMIN_TRANSFER_SOURCE_DATABASE`, and `ADMIN_TRANSFER_SOURCE_USER`. Leave these blank to use the AMP defaults. Enter a source password in the form when required. The import statement timeout defaults to five minutes and can be configured with `ADMIN_SERVER_TRANSFER_TIMEOUT_MS` from one second to one hour.

## Analyze and Import

1. Analyze the source and review which accounts already exist at the destination.
2. Select the players and bases you want to import. For an existing player, review the default **Sync** action. Sync compares saved progress and can copy missing or older entries in supported categories. Alternatively, choose the individual items and progression to merge. Some manually selected progression replaces the destination values.
3. For each base, choose world placement or a base backup. Check any overlap warnings before accepting a suggested position.
4. Select **Start Dry Run**. Review imported rows, conflicts, and skipped items before choosing **Run Import**.
5. Let the Console take its safety backup and finish the import. Restart affected map servers if you placed bases in the world. Players can deploy imported base backups in game.

Guild membership, Landsraad state, and exchange history stay with the source server. The [technical guide](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.79/docs/console/server-transfer.md) covers AMP ports, connection options, sync categories, and transfer limits.
