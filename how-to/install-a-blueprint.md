# Install a Blueprint

Bring a design from the [Blueprint Gallery](https://blueprints.dunedocker.app/#gallery) or [Blueprint Studio](https://blueprints.dunedocker.app/studio) into your character's inventory using the Dune Docker Console. You do not need the Windows Blueprint Installer for a Dune Docker server.

## Before You Begin

- You need administrator access to the server's Console. If you are a player, send the blueprint to your server administrator.
- Keep a recent [server backup](backups.md).
- Leave a free backpack slot for each blueprint you import.

An import adds a blueprint item, not a completed base. You still place and build the design in game. Terrain, building limits, stability rules, and DLC ownership can affect what you can build.

## Download and Import

1. Open a shared design in the [Blueprint Gallery](https://blueprints.dunedocker.app/#gallery) and choose **Download**. For your own design in [Studio](https://blueprints.dunedocker.app/studio), choose **Export**. Connect Discord and join the project Discord community if prompted. Keep the downloaded JSON file.
2. Open your server's Dune Docker Console and go to **Players**.
3. Select the character who should receive the blueprint, then open their **Blueprints** tab.
4. In **Player Blueprints**, select the downloaded JSON file in the import section and confirm the import. You can import up to ten files at once if the character has enough free backpack slots.
5. Wait for the success message, then log the character out and back in. The blueprint appears in their backpack.
6. Use the blueprint item in game to preview and place the design in a suitable location.

The Blueprints tab also offers a community browser for installing shared designs directly. A manual JSON download is useful for private designs or files someone sends you.

## If a Shield Link Fails

Each shield scale needs its own matching surface. The Console repairs older numbering mismatches when every link has a unique match. If a link remains ambiguous, the import stops before creating a backpack item. Export a fresh copy of the original design in Studio and try again.

## If Equipment Projects at an Angle

Console v1.4.68 corrected equipment rotation for file imports and Community Blueprint installs. If the walls appear correct but the equipment in an older Solido projects tilted or floating, reimport the original JSON or reinstall the community design to obtain a corrected Solido.

## If It Does Not Appear

Check that the import succeeded for the correct character, that their backpack has space, and that they logged out and back in after the import. If it failed, read the Console's result message before trying again. Do not restore a whole server backup just because a blueprint is not visible yet.

## Playing Solo Instead?

Open [Blueprint Studio](https://blueprints.dunedocker.app/studio) and select **Blueprint Installer** for the current Windows installer for Retail Solo saves. Close the game, wait for Steam Cloud to finish, and keep a separate copy of your save before importing. The installer does not require Dune Docker or a game server.
