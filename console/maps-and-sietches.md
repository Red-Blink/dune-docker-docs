# Maps, Sietches, and Deep Desert

The Maps page controls how each game map is hosted and displays the effective Sietch or instance name.

The overview groups maps and their worlds and shows each row's running status, player count, and memory. Review staged mode changes before saving. Select **Memory & Startup** for shared memory protection and startup settings.

The Overview expands groups with running maps and collapses idle groups by default. The group header shows the running count, for example **2 Running**.

## Map Modes

- **Dynamic** starts and stops a map according to demand.
- **Always On** keeps a map available continuously.
- **Overmap Active** follows Overland-driven activation behavior where supported.
- **Disabled** prevents normal activation.

Existing per-map settings are retained when changing unrelated maps. The Console reports the exact services affected before applying a change.

Eligible maps expose **Idle Unload Delay** in their **Edit** panels. Choose a delay from 30 to 3,600 seconds, or leave the field blank to use the server default. For Polar Sink in Always On mode, this delay applies to extra worlds. The overview shows a countdown for instances eligible to unload and running counts in the map group headers.

The default UDP ranges support 64 port pairs, including the core maps. If an Always On map stays queued because no free UDP ports are available, open **Server Control → Health** and compare **Ports / Listeners** with [the game port ranges](../how-to/change-game-ports.md). Custom starting ports can reduce capacity. Memory and CPU still limit how many maps can run together.

### When a Map Stays Queued

A map can wait while another map starts. The Autoscaler now remembers when a running instance became ready, even after its startup message leaves the recent logs. It can reclaim an inactive assignment once it verifies that the slot is safe to reuse. A manual start also rechecks the selected partition before launch.

If the queue stops moving, note the map, time and whether travel or **Start Map** triggered the request. Open **Logs** and save the relevant **Autoscaler** and **Director** entries before restarting. Remove player identifiers and private details before sharing.

## Polar Sink and The Facility

{% hint style="warning" %}
After installing Console v1.4.71 and the Blood and Ice Game Update, restart the Battlegroup once and wait for it to return to Ready. This registers the new maps. Players still need to unlock Polar Sink through the in-game Journey.
{% endhint %}

Open **Maps → Polar Sink → Edit** to set **Maximum Worlds** and **Memory per World**. In **Always On** mode, **Always On Worlds** sets how many worlds stay up. Additional worlds can start on demand within the maximum. In **Dynamic** mode, worlds start when players need them and stop when idle.

Each world has its own status, memory usage, and edit controls. Changing **Memory per World** updates running worlds that inherit the default. A world with its own limit keeps it until you edit it or select **Use Default Memory**. The parent row shows combined memory for running worlds.

In the Polar Sink edit dialog, set an individual world's combat mode to **PvE** or **PvP**. The Console reads existing settings and shows the configured mode beside each world. If a change requires a restart, follow the Console confirmation.

**Restart All Worlds** waits for each running world to become ready before restarting the next. **Force Despawn All Worlds** disconnects players in the affected worlds. Always On worlds will start again automatically. Choose a world’s **Edit** button when you only want to manage that world.

Raising **Maximum Worlds** registers additional worlds through the coordinated restart described in the Console confirmation. Lowering the cap preserves existing partitions and saved bases. **The Facility** is an on-demand dungeon that admits one party of up to four players per copy.

## Sietches

For step-by-step instructions, see [Set a Sietch Password](../how-to/sietch-password.md), [Rename or Add Sietches](../how-to/manage-sietches.md), and [Change Game Ports](../how-to/change-game-ports.md). Name/password edits restart the affected running Sietch; changing the active count has additional registration effects described in the guide.

Hagga Basin (`Survival_1`) can have multiple Sietch dimensions. Each partition may have a user-facing display name and password. Overland remains **Overland**; Sietch naming applies to Hagga Basin instances, not every map.

## Party-Isolated Activity Maps

Maps configured by the Director for one party per instance can scale to multiple dimensions when unrelated parties request them. This includes Smugglers Run, Ruins of Tsimpo, and Wind Pass in the current defaults. The Autoscaler counts starting instances as capacity, creates only the dimensions needed for demand, respects the configured maximum, and retires transient instances after use.

Cleanup for these activity maps runs after shutdown. A cleanup problem is reported without blocking the next map start.

## CHOAM Terminal Positions

For ordinary difficulty controls, start with [Change Gameplay Settings](../how-to/gameplay-settings.md). Custom Settings, legacy UserGame/UserEngine controls, Spice Fields, and CHOAM Terminals serve different purposes; they are not interchangeable editors.

Interactive Modifiers can place a CHOAM terminal at a trade post's shipped position or capture a custom position from a standing player. The Console waits for a fresh game position update, validates that the result remains close to the selected trade post, and lets you save or apply it. An installed terminal must be reinstalled to move, and its map must restart before the new position appears in game.

Select **Polar Cap Trade Post** to install the terminal in selected active Polar Sink worlds.

## Instanced Map Return Grace Period

On Funcom 1.6.0.1 and later, **Maps → Modifiers → Interactive Modifiers → Gameplay Modifiers** exposes **Instanced Map Return Grace Period (Seconds)**. It controls how long a player's slot is held after they leave an instanced world through supported travel. The stock value is 30 minutes. The Facility has a separate grace period. Apply this setting globally and restart the Battlegroup to load it.

## Current Story Maps

The Halloween activity appears as **Wreck of the Hieronymus**
(`CB_Halloween_Event_Shipwreck_01`). Its Director configuration preserves the
native event contract of one party with up to four players; it is not a
one-player-only instance. If a party member is sent back to Overland, collect
the exact timestamp, Director request/refusal, map readiness, installed Console
version, and game build before changing configuration. The native capacity
settings alone do not prove an in-game co-op attempt succeeded.

Patch 1.5 introduced the connected story maps **Arrakeen Spaceport & Zanovar** (`CB_Story_DestroyedZanovar`) and **Sardaukar Orbital Monitor** (`CB_Story_OrbitalMonitor`). The first internal map contains both the Spaceport and Zanovar portions of the story; progression transfers the player to the Orbital Monitor map.

## Deep Desert Layouts

Choose one, two, or three Deep Desert instances. For **Single**, open **Deep Desert → Edit → Deep Desert Layout**, choose PvE or PvP and select **Save Role**. Review the restart prompt to choose when to apply it to the running map.

Shifting Sands and the Deep Desert database wipe are separate settings. Disabling the wipe does not establish a protected sector boundary. Coriolis warnings, storm damage and Shifting Sands use the dedicated server’s native controls.

In a mixed layout:

- The first instance keeps its existing PvE/PvP role.
- The second receives the opposite role.
- The third is explicitly selectable as PvE or PvP.

Layout changes are incremental. Adding an instance configures only the new partition; removing one despawns only the removed partition; unchanged Deep Desert instances stay online. A role change affects only that instance. Overland restarts to load the updated Kanly selection, while Hagga Basin stays online.

{% hint style="warning" %}
Deep Desert layout changes are blocked while players are connected to an affected Deep Desert. Read the confirmation because players in Overland can be disconnected when Overland reloads.
{% endhint %}
