# Dune Docker Base Builder

[Blueprint Studio](https://blueprints.dunedocker.app/studio) is a browser-based 3D planning and sharing tool for **Dune: Awakening** bases. Use it to experiment with a layout before committing time and materials in game.

## What You Can Do

- Browse a searchable catalog of structures and placeables.
- Place, snap, move, rotate, duplicate, and inspect pieces in 3D.
- Check collisions and plan coverage across multiple land claims.
- Preview a design from different angles, switch between day and night, and walk through the layout.
- Capture screenshots and import or export supported base layouts.
- Save public, unlisted, or private projects after signing in as a community member.
- Explore shared community designs and make an editable copy as a starting point.

Open **Blueprints** in the shared website navigation to browse the [Blueprint Gallery](https://blueprints.dunedocker.app/#gallery), or select **Studio** to start a design. The Base Builder link in the Console footer opens the same website. You can browse public designs and build a temporary draft in your browser. Sign in with Discord and join the project Discord community to save, clone, download, import or export blueprints. Members can find their designs under [My Blueprints](https://blueprints.dunedocker.app/my-blueprints) or in the [Dashboard](https://dunedocker.app/dashboard.html#designs).

{% hint style="warning" %}
The Base Builder is a planning aid. Game updates, missing assets, terrain, stability rules, and world restrictions can affect whether a design can be built exactly as shown. Keep a backup before importing or replacing game data.
{% endhint %}

[Open Blueprint Studio](https://blueprints.dunedocker.app/studio) · [Browse the Blueprint Gallery](https://blueprints.dunedocker.app/#gallery)

## Solo Blueprint Installer

Open **Blueprint Installer** inside [Studio](https://blueprints.dunedocker.app/studio) to download the current **Dune Blueprint Installer 0.2.12** for Windows 10/11 x64. Windows may show a security prompt while this version awaits its digital signature. It works with supported Retail Solo saves and needs Microsoft Edge WebView2 Runtime. Docker and administrator privileges are not required.

The installer checks the parts of the Solo save needed for the selected operation. Version 0.2.12 supports current Solo save exports. Changes to unrelated tables no longer block a compatible import or export. If a game update changes a required definition, the installer stops before changing the save.

For an import, download a **game-ready Blueprint JSON**, fully exit the game and wait for Steam Cloud synchronization, then select your Solo character and Blueprint. Import delivers the Blueprint to the character's backpack; it does not place the base in the world or grant DLC ownership. Keep a free inventory slot and a separate save backup.

If a newly created character is missing, enter Solo, save and exit normally, then refresh. **Browse Save** can select its `game.db` below `%LOCALAPPDATA%\DuneSandbox\Saved\Cloud\PlayerClientStorage\FLS_retail`.

To export, choose **Export Base** in the character card, select a base and choose **Export JSON**. The export contains supported building pieces and placeables, with relative positions and native rotations. It excludes stored inventory, player progress, ownership identifiers and global coordinates. Unsupported pieces or shield variants can prevent export rather than silently producing a broken layout. The source save is not replaced.

The installer checks for updates on startup and every six hours. **About → Check for Updates** checks manually; an available update opens the official download in your browser. It never replaces itself automatically. Versions older than the notification feature need a manual upgrade first. Previews require internet access for models, while local save operations do not upload the save or Blueprint.
