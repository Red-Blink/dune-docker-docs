# Database

The Database page provides schema/table discovery, column inspection, row previews, export, and a guarded raw SQL workspace.

**Database Status** stays above the tabs and shows the connection state, database name, and number of Dune tables. Select **Refresh Status** to recheck the connection or **Connection Details** to inspect the host, port, database user, and PostgreSQL version.

**Tables** opens by default, with **Refresh Tables** beside the table search. Use **Access** for database passwords and SSH tunnel setup, **Column Search** to find schema fields, and **SQL Console** for queries.

Read-only exploration is the safest use. Destructive SQL requires explicit authorization and can bypass game invariants that the guided Console normally protects.

Wait for the current SQL query to finish before starting another. Each Console process allows one SQL write at a time, including its safety backup. A second write receives HTTP 409. Wait for the first result and check the database state before retrying.

When editing inventory rows, use grades from 0 to 5 only on eligible items. The Console rejects unsupported wear, increases to stored maximum durability and current values above the stored maximum. For old invalid values, use the player's **Admin** tab and select **Repair Items** under **Repair**.

## Good Practice

1. Prefer a dedicated Console feature when one exists.
2. Take a manual backup before an unfamiliar write.
3. Stop the affected map when the feature or game data requires it.
4. Use a transaction and a narrow `WHERE` clause.
5. Verify the affected row count before committing.
6. Never paste commands from strangers without understanding the exact tables and records affected.

The `dune` schema belongs to the game and may change after Funcom updates. Console-owned history and state use separate structures where practical so game migrations do not own them.
