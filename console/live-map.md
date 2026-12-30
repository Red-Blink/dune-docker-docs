# Live Map

The Live Map renders selected Hagga Basin, Deep Desert, and Polar Sink partitions with live and static layers, coordinates, map bounds, and linked administration actions. Deep Desert also shows Coriolis information and uses the game's cartography terrain when matching assets are available.

Hagga Basin has high-resolution terrain, region outlines, and hazard areas. Point-of-interest tooltips show available resource or activity details. The Console also shows native exploration locations and heat sources when the server reports them.

Polar Sink includes its own terrain, regions, points of interest, enemy camps, and heat sources. Pick a world from the partition selector. See [Polar Sink and The Facility](maps-and-sietches.md#polar-sink-and-the-facility) if the map has not appeared after updating.

## Layers

Available layers can include online players, bases, vehicles, spice/resource fields, static resources, caves, ecological labs, POIs, trainers, vendors, fortresses, hazards, and other marker types present in the game data. Empty categories are hidden. Save browser-specific default visibility through the Layers settings.

Regis Tanks use their own icon in the vehicle layers and on the map. Expand or collapse a layer group with its **+ / −** control; changing a layer's visibility does not enable or spawn a vehicle.

### Save a preset for each map

Open the gear beside **Layers**. **All Maps** starts with the defaults already saved in this browser. Choose **Hagga Basin**, **Deep Desert**, or **Polar Sink**, expand a category to select specific vehicles, resources or points of interest, then choose **Save Changes**. All partitions of that map share the preset.

To keep what you see on the current map, choose **Save Current View as Default**. This saves layer visibility and filters. Your camera position, search and selected partition stay separate. Choose **Use Global Defaults** and **Save Changes** to make one map follow **All Maps** again.

### Find active shipwrecks

Select a running Hagga Basin Sietch or Deep Desert partition and turn on **Active Shipwrecks**. Select an orange **LIVE** marker to see its coordinates. **Scrap & Wrecks** shows static locations separately. With **Auto-Refresh** on, the Console checks every 20 seconds while the map is visible.

In the Deep Desert, the pin follows the wreck's recorded position. A sandworm can remove a wreck before the encounter ends. Spice markers near the map boundary now use the corrected sector when the recorded coordinates wrap.

A count of zero means the check succeeded and found no active wrecks. An offline map, unsupported game build or unavailable reading clears old markers and shows a status instead.

Deep Desert coordinates include their A1–I9 sector where applicable. Vehicles that are traveling, backed up, or awaiting recovery are labeled from their recorded lifecycle state instead of being presented as spawned in a nonexistent partition.

## Actions

When the Deep Desert terrain and layout are available, use **Tilt** or right-drag to tilt and rotate the terrain. **Top-Down** resets the view. **Elevation Lines** is available in the layer controls. This changes the Console map view, not the player's in-game camera.

**Flat Map (Layout Unknown)** means the current layout could not be established; it is not a missing slider that can be enabled independently. Offline partitions can still show saved data, but teleporting requires an eligible running destination. Do not start a map just to interpret saved markers as live positions.

- Click a player, base, vehicle, resource, or POI marker for details.
- Open a base directly in the Bases page.
- Drag an online player marker to teleport that player.
- Teleport an eligible online player to another marker.
- Use **Clear** to remove selected coordinates.

The map resolves the user-defined Sietch/partition display name. Coriolis seed and countdown are read from current game-server evidence rather than guessed from the browser clock.

See [Live Map Internals](../technical/console/live-map.md) for marker sources and coordinate behavior.
