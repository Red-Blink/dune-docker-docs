---
description: Manage Dune Awakening vehicles in the Dune Docker Console, including ownership, module repairs, storage, recovery records, and deletion.
---

# Vehicles

The Vehicles page lists player vehicles, ownership/sharing, location, fuel, and component condition. A player's Vehicles tab narrows the same information to vehicles they own or share.

## Administration

Use the lifecycle filters to distinguish spawned, backed-up, travelling, and **Stored for Recovery** vehicles. A stored vehicle is not sitting at an active map coordinate. Supported recovery records have a separate **Delete Stored Vehicle** action with confirmation and owner-offline checks; do not delete them as ordinary spawned vehicles.

The player-scoped **Vehicles** tab also lists vehicles stored by that character alongside their live vehicles.

- Review individual modules and their recorded current/maximum durability.
- Open a fitted storage module's cargo hold, inspect capacity and item details, and delete selected cargo with the required safeguards. From v1.4.82, **Storage Give** and **Fill** select the vehicle's actual cargo inventory. If the cargo hold cannot be identified or is ambiguous, the operation stops before writing. Ownership, capacity and item restrictions continue to apply.
- Repair modules below the chosen durability threshold.
- Manage Owner, Co-Owner, and Associate access.
- Transfer an unclaimed vehicle to the Server custodian or permanently delete a vehicle after reviewing its dependent records and confirmation.
- Focus a vehicle from related Console pages.

## Power Supply Augments

Expand a deployed vehicle and open **Components** to see the augments saved on its power supply. On a compatible installed power supply, operators with the augment permission can select **Edit Augments** to add, replace, or remove them. The owner's Crafting keystones determine which slots can receive new augments, and retained augments keep their grade and rolls.

The owner must be offline. The Console takes a database backup before editing. If the map is running, the operation stops and restarts that map and disconnects players there.

Vehicle durability is stored across multiple game representations. The Console repairs supported comparable components and reports anything whose maximum cannot be trusted rather than claiming a false repair.

{% hint style="info" %}
Repair is a database-backed operation for an offline player/vehicle state. Follow the action's offline instruction and verify in game after the player reconnects.
{% endhint %}

See [Vehicle Permissions](../technical/console/vehicle-permissions.md), [Vehicle Storage Contents](../technical/console/vehicle-storage.md), and [Vehicle Deletion](../technical/console/vehicle-deletion.md) for detailed behavior.

For experimental tank spawning and its limitations, use [Enable and Spawn Regis Tanks](../how-to/regis-tanks.md).
