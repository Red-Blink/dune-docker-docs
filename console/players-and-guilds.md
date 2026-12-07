# Players and Guilds

The Players page combines identity, location, progression, inventories, vehicles, bases, blueprints, and administrative repair tools for each character.

## Player Views

**Specialization** lists each track's keystones and shows which ones the character owns. **Customizations** reports the character's cosmetic unlocks. On supported builds, the Summary's **Vitals** shows the persisted Frostbite stack count.

In the Player Summary, **Identity** beside **Teleport** opens the character and account identifiers. The guild badge appears for guild members. Administrators can open Teleport controls or confirm a kick for an online player from the summary.

On supported Blood and Ice builds, **Wallet** shows the character's **Processed Ice** inventory total, and **Vitals** reports **Sunstroke** and **Frostbite** when the game provides those values.

The **Water Discipline** tab in **Research** groups the Blood and Ice entries by section. Eligible groups can be unlocked together. Entries locked by the game still require the character to meet the in-game requirement.

**Players → Dungeon Runs** shows fastest clears by dungeon and difficulty, along with recorded runs. Filter by dungeon, difficulty, or player. Select a party member to open their summary and review personal bests and recent runs.

Under **Admin → Building Sets**, mission reward placeables include **Mural: Call to Adventure**. For manual Journey completion, review the rewards shown before confirming. The Console grants known unlocks. XP, Solaris, and inventory items are excluded. Unverified game builds require confirmation.

- Character and account identity, online state, map/Sietch, and actual character level.
- Inventory, crafting/research/building unlocks, and specialization progress.
- Skill and attribute ranks resolved from the game's cumulative point-cost ladders, including current multi-rank Patch 1.5 abilities.
- Owned and shared vehicles.
- Owned and shared bases, using the same expandable details as the global Bases page.
- Administrative history and actions allowed by the current role.

Inventory item IDs remain on one line. The information button beside an item name shows its template ID and supports hover, keyboard focus, and touch. Building Sets and Customizations use compact rows with separate Name, Item ID, requirement, and status columns; hover over a shortened Item ID to read the full value. Green **Available** means the entry is available for the action shown, not that every cosmetic is already owned.

The player's Bases and Vehicles tabs initially show owned assets. Use **Permission** to include co-owned or other shared assets; this filter changes the list, not the administrator's authorization.

The Halloween 2026 suit, two plague doctor masks, and swatch use the supported direct customization unlock flow and require the player fully offline. Other cosmetic entries can have inventory-token or entitlement requirements. Follow the per-entry result instead of treating a request as proof of ownership.

## PvP and Combat History

Use **Players → PvP** for the leaderboard and recent kills, or a character's **Combat** view for their own statistics. Choose **Top 10**, **Top 20**, **Top 50**, or **All** for leaderboard rows, and independently choose how many recent kills to display.

The history combines available events across the Battlegroup's Sietches and Deep Desert. It identifies the attacker and victim when the game records a usable player-death event. Downing a player alone is not counted as a confirmed death. Self-deaths are separate and do not affect PvP K/D; unavailable or already removed game events cannot be reconstructed.

The PvP view is hidden when every partition is confirmed PvE and no recorded PvP history exists. A PvP partition, retained history, unknown configuration, or a pending mode change keeps it available rather than hiding potentially relevant records.

## Repairs and Recovery

Targeted repair actions address known inconsistent game records without blindly resetting unrelated progression. These include faction/progression repairs, gear checks, Landsraad **Repair Quests**, and deleted-character recovery when recoverable database data still exists.

Character recovery restores a locally deleted character record; it is not a cross-server transfer rollback and does not recreate data that has already been purged by the game.

## Movement

An online character can be teleported live to coordinates, another online player, their own base, or a shared/selected base. Base teleport uses the Sub-Fief console position so the destination is anchored to the claim instead of guessing a floor height.

## Guilds

The Guilds page shows guild membership and relevant server-side guild configuration. Guild limits come from effective game settings; duplicated raw settings are normalized in the Console presentation.

See [Blueprints](../technical/console/blueprints.md) for import/export and repair details.

## Finding Old and Deleted Characters

[Hide Inactive Players](../how-to/inactive-players.md) explains the automatic visibility filter, including its Never default. It does not delete data.

**Players → Deleted Characters** lists deleted characters and abandoned assets. It is separate from restoring a deleted character onto an account's current character. Review [Deleted Characters](../technical/console/deleted-characters.md) before changing ownership or deleting remaining assets.
