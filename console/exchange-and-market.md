# Exchange and Market Bot

The Exchange page includes three related views.

## Exchange

A read-only CHOAM market board aggregates listings by item and grade, showing current price, stock, listing count, seller/party classification, and drill-down orders. Filters can separate player, NPC broker, and configured bot activity.

## Transactions

The transaction history records completed market activity from the time capture is installed. Filter by item or owner, period, party type, and Exchange ID. Historical orders from before installation are not backfilled because the game tables do not retain a trustworthy event time for every aggregated row.

## Market Bot

Market Bot can reseed NPC listings from the bundled or an imported CSV plan, remove its own listings, configure category multipliers and commodity stacks, schedule reseeds, run buyback sweeps, and inspect sweep results. Market Bot writes create a labeled backup unless **Safety Backups** has been explicitly disabled with its confirmation. Keep this protection enabled unless you have a deliberate alternative backup policy. Player listings are not removed by reseeding or unseeding.

Bot Items provides per-item enable, price, and listing-count overrides, plus carefully validated additions from the Console catalog. Listings use the game's categories. The bundled seed plan includes Blood and Ice items on supported servers.

The bundled plan skips 33 Polar Cap schematics that native vendors sell only for Processed Ice or House Scrip. Enable Polar Cap content and set your own Solari prices in a custom seed plan if you want the bot to list them. Run **Reseed → Run Reseed Now** to refresh existing bot listings after updating to v1.4.76.

On game version 1.6.0.1, all buyback pricing modes stay below the lowest recorded Solari vendor price for the same item and grade when the Console has a reference price. This ceiling affects buyback only. You still control what the bot charges for its listings.

After a successful Market Bot action, the Console refreshes Exchange counts automatically.

{% hint style="warning" %}
The game database cannot identify every external bot perfectly. Review owner classification settings before relying on bot/player filters for moderation decisions.
{% endhint %}

See [Market Board Internals](../technical/console/exchange.md) for data-model and safety details.
