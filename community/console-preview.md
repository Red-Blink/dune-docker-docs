---
description: Explore Dune Docker Console in your browser with sample data, without installing or managing a server.
---

# Explore the Console

Take the controls and explore your command center at [try.dunedocker.app](https://try.dunedocker.app/). No installation, server token, or Console sign-in is needed.

Browse the dashboard, Server Control, players and inventories, guilds, bases, vehicles, Exchange, Landsraad, maps, Care Packages, addons, backups, settings, and other pages. You can open tabs, search sample records, explore map layers, and switch languages.

The preview uses fictional sample data. Some values and details are simplified or not fully populated, and its displayed version identifies the interface being demonstrated. It is not a live community server, and it does not connect to your installation.

Open **Server Control → Private Network** to see a fictional connected Tailscale server. The preview cannot sign in, connect a device or change a game server.

The preview follows **v1.4.84**. Open **Server Activity → Transfers** and choose **Inspect Arrival** to compare a fictional character's first snapshot with their current profile. Select a Deep Desert partition in **Live Map** to see active wrecks. In **Settings → Notifications**, explore the daily report schedule without sending a webhook.

Explore **Exchange → Instant Buyback** to see sample purchases. On **Live Map**, choose Hagga Basin to see **Active Shipwrecks**. Open the gear beside **Layers** to try a separate preset for each map in your browser. Search **Players** for the fictional FLS ID `C0FFEE79`. Open Aster Vale and select **Customizations → December 2026** to browse 38 cosmetic tokens with grants disabled in the public preview. Search for **Manta** to see the matching items. Open Aster Vale's **Combat** tab to see an example NPC death. Expand Dawnspire Outpost under **Bases** and open **Water** to see an Ice Refinery, a holder with unknown capacity and vehicle water cargo. See the [v1.4.84 release notes](https://github.com/Red-Blink/dune-awakening-selfhost-docker/releases/tag/v1.4.84).

Server management actions are disabled. You cannot restart services, change a real player's inventory, initialize a database, install an addon, upload a backup, or submit a real translation correction from the preview. An enabled-looking control is not permission to carry out an operation against a real server.

The preview's web server blocks management API requests as well as disabling controls in the interface. Language, map-layer, and navigation preferences may be saved in your browser; they do not change a server. Do not enter real credentials or paste private server data into the preview.

Ready to host your own world? Follow [Requirements](../getting-started/requirements.md) and [Installation](../getting-started/installation.md).
