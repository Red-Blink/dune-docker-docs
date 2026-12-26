---
description: Inspect Dune Awakening bases and land claims, manage ownership and permissions, and review safe base maintenance actions in the Console.
---

# Bases and Land Claims

The global Bases page lists all detected claims. Expand a base to work with power, water, inventory, permissions, blueprints, and land-claim data. The player-scoped Bases tab uses the same tools but shows only bases owned by or shared with that player.

## Common Actions

- Inspect building-piece and placeable counts and compare held generator fuel with capacity.
- Refill generators or water manually, or configure automatic refill.
- Tune generator and water auto-refill thresholds and scan intervals from the Bases settings control. These policies are separate from enrolling an individual base.
- Use **Water** to manage supported Water Towers and any **Carrier Ornithopter Water Container** parked inside its owner's claim. Vehicle cargo has a separate water level and refills.
- Inspect storage and supported container contents. Give, Fill, and Add respect the item restrictions on specialized storage containers.
- Manage owner, co-owner, and associate permissions.
- Set Public, Guild, Associate, Co-Owner, or Owner access on individual doors and devices. Changes for a running map are queued until restart so the Console does not show permissions the game has not loaded.
- Transfer an unclaimed base to the Server custodian before assigning access.
- Open a base from its marker on the Live Map.
- Permanently delete a base with confirmation and a safety backup.

## Storage and Water

Open **Bases**, expand a base and select **Inventory**. Select a container before searching for an item. **Give** and **Fill** keep the selected item when you switch modes. Check the quantity again after switching.

- In ordinary storage, **Add Item**, **Give** and **Fill** use the eligible catalog. Each action still respects the destination’s slot and volume limits.
- In specialized storage, all three pickers follow the destination’s item list. For example, a Schematic Archive offers its accepted schematics. A Mineral Vault offers its accepted minerals and metals.

**Give Multiple Items** checks the entire list before changing the container. If any entry breaks a container rule or exceeds the available slots or volume, nothing is added. Correct the named entry or reduce the quantity and submit the list again.

Give, Fill and Add check the destination before writing. If the Console cannot identify a single valid inventory, check the selected container before retrying. A base queued for deletion blocks new storage writes. Deletion waits for a storage change already in progress.

**Add Item** still requires the owning map to be stopped. It creates a separate stack in the highest free slot of a fixed grid. Mineral Vaults now accept the additional metal resources listed by the game.

**Water** displays liters and excludes unbuilt devices. Ice Refineries show their 5 L capacity. A holder with an unknown capacity shows only its current volume. Neither is a refill target.

## Vehicle Water Cargo

A deployed Carrier Ornithopter Water Container holds up to **3,000 L**. Its owner's nearest containing claim lists it under **Vehicle Water Cargo**. **Fill Cargo** refills it when the map can be written safely or queues the fill for the next stop or restart. **Auto-Refill Cargo** enrolls that container in the existing water auto-refill schedule. The controls require vehicle mutation permission.

## Picked-Up Bases

Picked-up bases are managed through the base-backup tools, separately from live claims. Supported actions include exporting a live base or existing backup, importing a backup for a player, and changing a picked-up base's owner, name, or destination map. Follow owner-offline and confirmation requirements. These files are not full database backups. See [Base Backup Actors](../technical/console/base-backups.md).

## Land Claim Editor

The Land Claim Editor displays the horizontal staking-unit grid and vertical expansion around the selected Sub-Fief. It can add or remove claim segments and set vertical expansion within the game's effective limit. Changes create a **Restore Safety Backup**. Restart the affected world so the game loads the edited claim.

On Polar Sink, the original Sub-Fief counts toward the map's claim limits. The Console displays the supported number of expansions for that map.

{% hint style="danger" %}
Database-level claim editing can place a claim across a region where the game still independently prohibits construction. Claim ownership does not guarantee every world blocker becomes buildable.
{% endhint %}

Detailed behavior: [Base Inventory](../technical/console/base-inventory.md), [Sub-Fief Permissions](../technical/console/base-permissions.md), [Per-Piece Base Permissions](../technical/console/base-child-permissions.md), and [Base Deletion](../technical/console/base-deletion.md).
