# Settings and Access

Settings contains installation-wide choices such as Console access, public directory participation, Player Portal behavior, performance and memory options, Discord integration, server hostname and datacenter identity, and other server configuration.

## Webhook Notifications

To receive notifications when a Battlegroup restart finishes or a game or Console update becomes available, open **Settings → Notifications → Webhooks → Add Webhook**. Choose **Discord** or **Generic JSON**, paste the public HTTPS webhook URL, and select the events you want. Select **Save Webhooks**, then **Send Test** to confirm delivery.

You can configure up to five destinations. Select map instance events to receive alerts when a world starts, stops, or crashes. Use the event filters to narrow which alerts a destination receives and configure optional role mentions for Discord. Update checks default to once an hour. Each destination shows its last delivery result. Saved URLs and optional signing secrets stay hidden. [Delivery behavior and JSON payload reference](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.84/docs/integrations/webhooks/README.md)

### Schedule a Daily Report

Open the destination, enable **Daily Report**, set **Time** and **Timezone**, then choose **Save Webhooks**. This optional report summarizes the past 24 hours of map starts, restarts, failures and the most frequently started maps. It starts off disabled. The selected time zone follows daylight saving changes.

Discord updates a single card during a Battlegroup restart and groups nearby map starts. Failures get a separate alert.

## Privacy Controls

All external community services are optional. Public listing, anonymous project usage reporting, Player Portal, and character-level publication are controlled independently according to the settings shown in the Console.

When Player Portal is disabled, character membership and levels are not read or uploaded for directory character matching. A server can remain publicly listed without exposing Player Portal data.

## Console Access

- Change the shared administrator password from Settings.
- Give integrations scoped API keys rather than sharing the administrator password.
- Create named, revocable API keys with only the Read or Read + Write namespaces an external tool needs. Keys cannot reach setup, Console settings, or raw database operations.
- **Settings → API Keys** shows a key's latest access refusal. Review the requested action before changing the key's permissions.
- For tools that connect over the internet, turn on [Encrypted API Access](../how-to/encrypted-api-access.md).
- To give a tool live sandworm, NPC, vehicle and storm positions, follow [Share Live Positions with External Tools](../how-to/realtime-data.md).
- Keep port `8088` private to trusted administrators or protect it through a secure private network/reverse proxy.
- Never paste tokens into chat, issue reports, screenshots, or public logs.

Use [Private Console Access with Tailscale](../getting-started/private-console-access.md) when trusted administrators need secure remote browser access without exposing the Console port publicly.

If you cannot sign in, follow [Recover the Admin Web Password](recover-admin-password.md).

## Language Preference

Use the header's **Console Language** icon beside **Join Discord**. This is a
browser preference, not a Battlegroup setting. Included translations and
correction submissions need no provider key. See
[Languages and Translation Corrections](languages.md).

## Patch 1.5 Configuration Files

The current dedicated server stores its official difficulty controls in each map server's:

```text
Saved/Config/LinuxServer/ServerCustomSettings.ini
```

Use **Maps → Modifiers → Interactive Modifiers → Gameplay Modifiers** for the supported controls. The Console supplies dropdowns and validates numeric values. Some documented maxima are recommendations rather than hard limits; supported overrides can exceed them. The managed source is `runtime/generated/gameplay-profile.ini`, applied to map configuration on startup. Do not change a managed setting by editing only a map's generated file.

Retail client overrides now use `Saved/Config/Windows/Game.ini` and `Saved/Config/Windows/Engine.ini`. Do not install them under `WindowsClient`.

See [Server Custom Settings](../technical/console/server-custom-settings.md) for the exact behavior.

## Common Settings Tasks

- [Control automatic Battlegroup startup](../how-to/server-startup.md).
- [Change the Console browser port](../how-to/change-game-ports.md#change-only-the-browser-console-port).
- [Enable experimental Regis Tanks](../how-to/regis-tanks.md).
- Claim your public listing through **Public Listing Profile**: generate a claim code on the website, paste it into the Console, and verify it.

A Sietch's game password is changed under **Maps**, not Login Password. Follow [Set a Sietch Password](../how-to/sietch-password.md).
