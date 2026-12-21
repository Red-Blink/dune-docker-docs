# Player Portal and Privacy

The optional Player Portal lets a server owner offer private, Steam-linked character information through [DuneDocker.app](https://dunedocker.app/) without exposing the Console itself. Open [Dashboard → My Characters](https://dunedocker.app/dashboard.html#characters), then sign in with the Steam account you use to play. The Dashboard lists your characters on servers whose administrators have enabled Player Portal. Select a character to open its server-specific Player Portal. Discord membership is optional for this feature.

Depending on enabled features, a player can see character and Sietch information, server-scoped market/buyback status, a private Live Map view limited to data the server publishes for that authenticated player, and other private portal views supported by the current release.

## Opt-In Boundary

- Disabling Player Portal prevents the Console from reading or uploading character membership for directory matching.
- Enabling the public server listing does not automatically enable Player Portal data.
- Steam/account identifiers are used only for the requested private match and are not displayed in the public directory.
- Character levels in the public directory are available only from updated servers that have the relevant portal option enabled.
- Private Live Map publication is independently controlled and must not expose another player's private location or activity.

This distinction allows an owner to publish a server listing while keeping all player data local.

The private **Wallet** shows **Processed Ice** when an updated Console publishes that inventory total.

## Personal Storage

With an updated Console, the Portal storage snapshot lists containers from active worlds and bases personally owned by the linked character. Base names and container information help you find items by location. The Portal indicates when the server capped the snapshot, so its totals can represent only the items received.

## Map Freshness

The world selector includes **Polar Sink** when the Console reports it. **PvE** and **PvP** labels follow the server's configured combat mode and appear after the Console sends a fresh snapshot.

World layers must come from a recent server snapshot. When the snapshot is missing, older than three minutes, or belongs to an expired Deep Desert cycle, the portal shows **Awaiting Server Sync** and withholds stale world markers, seed and countdown. It checks more frequently while waiting for a fresh upload.

The countdown clears the old world layers at cycle rollover. Static spice spawn locations indicate possible locations, not proof that a large spice blow is currently active. Decoded positions are approximate. The portal's map and the Console's terrain renderer are separate interfaces; a fresh snapshot does not turn the portal into the Console's 3D terrain view.
