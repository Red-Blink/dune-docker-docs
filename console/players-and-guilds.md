# Players and Guilds

The Players page combines identity, location, progression, inventories, vehicles, bases, blueprints, and administrative repair tools for each character.

## Player Views

Search by character, account, actor or FLS ID. The roster also shows short FLS IDs when the server has one for that character.

Choose a roster filter to see matching players. The counts use the same search and activity filters as the list. Select a character for a full-page view, then choose a section or expand the section menu on a phone. Return to the roster to continue where you left off.

**Specialization** lists each track's keystones and shows which ones the character owns. **Customizations** reports the character's cosmetic unlocks. On supported builds, the Summary's **Vitals** shows the persisted Frostbite stack count.

In the Player Summary, **Identity** beside **Teleport** opens the character and account identifiers. The guild badge appears for guild members. Administrators can open Teleport controls or confirm a kick for an online player from the summary.

On supported Blood and Ice builds, **Wallet** shows the character's **Processed Ice** inventory total, and **Vitals** reports **Sunstroke** and **Frostbite** when the game provides those values.

The **Water Discipline** tab in **Research** groups the Blood and Ice entries by section. Eligible groups can be unlocked together. Entries locked by the game still require the character to meet the in-game requirement.

**Players → Dungeon Runs** shows fastest clears by dungeon and difficulty, along with recorded runs. Filter by dungeon, difficulty, or player. Select a party member to open their summary and review personal bests and recent runs.

Under **Admin → Building Sets**, mission reward placeables include **Mural: Call to Adventure**. For manual Journey completion, review the rewards shown before confirming. The Console grants known unlocks. XP, Solaris, and inventory items are excluded. Unverified game builds require confirmation.

In the Journey Browser, **Complete** reports how many recipes were granted and how many remain locked. **Contract Reset** clears completion while preserving learned skills, including skills shared with other contracts. A reset keeps existing rewards and cannot recreate a consumed contract item.

- Character and account identity, online state, map/Sietch, and actual character level.
- Inventory, crafting/research/building unlocks, and specialization progress.
- Skill and attribute ranks resolved from the game's cumulative point-cost ladders, including current multi-rank Patch 1.5 abilities.
- Owned and shared vehicles.
- Owned and shared bases, using the same expandable details as the global Bases page.
- Administrative history and actions allowed by the current role.

Inventory item IDs remain on one line. The information button beside an item name shows its template ID and supports hover, keyboard focus, and touch. Building Sets and Customizations use compact rows with separate Name, Item ID, requirement, and status columns; hover over a shortened Item ID to read the full value. Green **Available** means the entry is available for the action shown, not that every cosmetic is already owned.

The player's Bases and Vehicles tabs initially show owned assets. Use **Permission** to include co-owned or other shared assets; this filter changes the list, not the administrator's authorization.

In **Customizations → December 2026**, supported worlds can grant 38 tokens individually, by set or through **Grant All Sets**. Check the exact item ID for similarly named variants. Older worlds and worlds with an incomplete mapping show the collection as view-only. Token delivery cannot grant account or DLC entitlements. **Unknown** means the Console could not check the character library or mapping.

The Halloween 2026 suit, two plague doctor masks, and swatch use the supported direct customization unlock flow and require the player fully offline. Other cosmetic entries can have inventory-token or entitlement requirements. Follow the per-entry result instead of treating a request as proof of ownership.

## PvP and Combat History

Open a character's **Combat** tab for **Recent NPC Deaths**. The list shows when and where a recorded death occurred. These events are separate from player kills.

Use **Players → PvP** for the leaderboard and recent kills, or a character's **Combat** view for their own statistics. Choose **Top 10**, **Top 20**, **Top 50**, or **All** for leaderboard rows, and independently choose how many recent kills to display.

The history combines available events across the Battlegroup's Sietches and Deep Desert. It identifies the attacker and victim when the game records a usable player-death event. Downing a player alone is not counted as a confirmed death. Self-deaths are separate and do not affect PvP K/D; unavailable or already removed game events cannot be reconstructed.

The PvP view is hidden when every partition is confirmed PvE and no recorded PvP history exists. A PvP partition, retained history, unknown configuration, or a pending mode change keeps it available rather than hiding potentially relevant records.

## Repairs and Recovery

Select the affected character, open **Admin** and find **Repair**. Wait until the player is fully offline before using either action.

- **Repair Items** checks for grades or durability on items that cannot have them. Review the character name, items and counts, then choose **Back Up and Repair**. This affects only that character. Quantities, positions, supported grades and normal wear stay intact. A clean check needs no backup. Use **Repair Gear** for worn equipment.
- **Repair Slot** restores the missing Spice unlock for a character who completed the Fourth Trial in the Console but still has a locked third ability slot. First check that Spice Addiction is enabled. The Console verifies the final altar and backs up before making a change. Journey progress stays intact.

Ask the player to stay offline until the repair finishes. If the inventory changes or the player logs in, check the items again after logout.

Targeted repair actions address known inconsistent game records without blindly resetting unrelated progression. These include faction/progression repairs, gear checks, Landsraad **Repair Quests**, and deleted-character recovery when recoverable database data still exists.

Character recovery restores a locally deleted character record; it is not a cross-server transfer rollback and does not recreate data that has already been purged by the game.

### Recover a Welcome Back Package

A **Welcome Back** row appears under **Players → Admin → Repair** when the Console detects an eligible failed claim. Have the player check **Rewards** and their backpack first. If anything arrived, stop and review it before proceeding.

When the character is fully offline, select a **Research tier** from 1 to 6 and review the items. Choose **Recover Package**, confirm the player received nothing, then select **Confirm and Queue**. If space runs out, have the player clear backpack slots and log out again. The Console can deliver the remaining items on later logouts.

### Adjust Solari

Wait for a full logout before using **Quick Rewards**. Enter a positive amount to add Solari or a negative amount to subtract them. For example, `-500` removes 500 Solari. A character changing maps may still have an active session. The Console blocks the edit until it can confirm the character is offline.

## Giving Items

**Give Item** keeps the selected item, quantity and grade for the same player. For a large delivery, have the player store each batch before sending the next. **Add Item** queues a row and clears the form for the next item.

Grades range from 0 to 5. Items such as Salvaged Metal stay at grade 0 and have no durability. The picker explains when no compatible augment is available. The Console checks the entire list against the backpack's slots and volume before starting. An online player's inventory can change during delivery. Check the results before retrying.

Care Packages and add-on item grants check free backpack slots and volume and account for pending deliveries. Live delivery verification checks the receiving character’s active backpack. If the world has not confirmed delivery, check the character’s backpack before retrying.

## Movement

An online character can be teleported live to coordinates, another online player, their own base, or a shared/selected base. Base teleport uses the Sub-Fief console position so the destination is anchored to the claim instead of guessing a floor height.

## Guilds

The Guilds page shows guild membership and relevant server-side guild configuration. Guild limits come from effective game settings; duplicated raw settings are normalized in the Console presentation.

See [Blueprints](../technical/console/blueprints.md) for import/export and repair details.

## Finding Old and Deleted Characters

[Hide Inactive Players](../how-to/inactive-players.md) explains the automatic visibility filter, including its Never default. It does not delete data.

**Players → Deleted Characters** lists deleted characters and abandoned assets. It is separate from restoring a deleted character onto an account's current character. Review [Deleted Characters](../technical/console/deleted-characters.md) before changing ownership or deleting remaining assets.
