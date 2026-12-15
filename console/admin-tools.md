# Admin Tools and Care Packages

Admin Tools collects actions that operate on players, maps, inventory, progression, vehicles, and messages.

## Common Tools

- Search and grant catalog items, schematics, augments, variants, and swatch sets.
- Award XP, specialization progression, skill points, and supported unlocks.
- Teleport online players to coordinates, another player, or a base.
- Send a message to one map or broadcast server-wide.
- Schedule daily or weekly map messages in a chosen timezone.
- Configure restart warnings and other operational announcements.

## Live Tools

**Player Actions** stays at the top of Live Tools while you switch between Private Messages, Broadcasts, and Announcements.

To leave a private message, open **Private Messages → Message on Next Login**. Start typing a character name or player ID, select one or more matches, and remove any recipient you added by mistake. Enter the message and select **Queue Message**. Each recipient gets a private in-game message on their next login. You can review or cancel pending messages in the queue.

Use **Broadcasts** for server-wide and map messages. Use **Announcements** to configure the message of the day and join or leave messages.

## Care Packages

For a manual grant, check the resolved recipient in the confirmation before sending. If you typed an ID, verify the displayed character against the roster. Correct an unmatched ID and try again.

Care Packages bundle grants for manual delivery or automatic rules such as first seen. Delivery history is tied to the player's Funcom identity, not merely a character name, so deleting and recreating a character does not normally qualify the same account again.

Enabling an automatic rule also enables its parent Care Package so the rule cannot appear configured while delivery is globally disabled. If every rule is turned off, the parent toggle keeps its previous state.

**Grant History** shows the completion time, player, package, and succeeded/failed results. Open **Details** to inspect each action and its error without expanding the whole page. A partially successful package is not a complete failure; review which actions succeeded before retrying. Older records without per-action results can show **Unknown** rather than invented counts.

{% hint style="info" %}
Grant requirements differ by item type. Live grants may require the player online; database-backed schematics, augments, or repair actions may require the player offline. The Console labels the required state.
{% endhint %}

## Scheduling and Transfer Rules

Use [Automatic Restarts and Updates](../how-to/automation.md) to configure the daily restart in local server time. Use [Character Transfer Rules](../how-to/character-transfers.md) for incoming/outgoing acceptance and free-transfer options.
