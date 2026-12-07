# Import Players and Bases from Another Server

Open **Backups → Server Transfer Import** as the Console owner. The importer can read a compatible self-hosted Dune database, including CubeCoders AMP.

## Prepare Both Servers

- Update both servers to matching game database versions and ask the affected players to sign out.
- Take a backup before transferring. For a merge into an existing account, use a fresh, blank destination character. Merge can replace progression and add items to the destination inventory.
- Connect to the source locally or use the built-in SSH tunnel for a remote source. A directly connected database needs to be reachable from the Console host.

## Analyze and Import

1. Analyze the source and review which accounts already exist at the destination.
2. Select the players and bases you want to import. For an existing player, select which items or progression to merge.
3. For each base, choose world placement or a base backup. Check any overlap warnings before accepting a suggested position.
4. Select **Start Dry Run**. Review imported rows, conflicts, and skipped items before choosing **Run Import**.
5. Let the Console take its safety backup and finish the import. Restart affected map servers if you placed bases in the world. Players can deploy imported base backups in game.

Guild membership, Landsraad state, and exchange history stay with the source server. The [technical guide](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.75/docs/console/server-transfer.md) covers AMP ports, connection options, and transfer limits.
