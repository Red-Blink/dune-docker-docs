# Exchange and Market Bot

The Exchange page includes three related views.

## Exchange

The read-only CHOAM Market Board shows one row per item, with its grades, best price, stock and listing count. The **Player vs. Bot** comparison uses prices for the same grade. Choose **All Items**, **Sold by Players**, **Sold by Bots** or **Players Below Bot Price**, and use search, category, tier and grade filters. Select an item to see its individual sellers, recorded sale prices for the last 30 days, bot pricing and related transactions. **Seller Filters** controls how owners are classified and hidden.

## Transactions

The transaction history records completed market activity from the time capture is installed. View sale, unit, value and average-sale totals, period comparisons, a sales chart and top-selling items. Click a chart column or top item to filter the table. Filter by item or owner, period, party type, and Exchange ID, open a row for order references, or use **Export CSV** for the filtered history (up to 10,000 rows). Historical orders from before installation are not backfilled because the game tables do not retain a trustworthy event time for every aggregated row.

## Market Bot

The Market Bot follows the game's Exchange exclusions. Processed Ice and Solari are excluded from listings and buybacks. The item picker, saved overrides and imported CSV plans use the same rules. Review the import warning for omitted items. You can clear an existing override for an excluded item.

The status strip above the Exchange tabs shows the next reseed and buyback, and whether safety backups are enabled. Authorized administrators can start these runs or open **Market Bot Settings**. Market Bot can reseed NPC listings from the bundled or an imported CSV plan, remove its own listings, configure category multipliers and commodity stacks, schedule reseeds, run buyback sweeps, and inspect sweep results. Market Bot writes create a labeled backup unless **Safety Backups** has been explicitly disabled with its confirmation. Keep this protection enabled unless you have a deliberate alternative backup policy. Player listings are not removed by reseeding or unseeding.

**Bot Items** provides per-item enable, price and listing-count overrides, bulk changes to selected filtered items, and carefully validated additions from the Console catalog. Compare the plan price, actual in-game reseed price and live player price, and keep edits while switching tabs. If the active plan or saved overrides change while you edit, the Console keeps your draft and pauses saving until you reload and review the current plan. Listings use the game's categories. The bundled seed plan includes Blood and Ice items on supported servers.

The bundled Polar Cap plan includes Thermo-cap, Potent Thermo-cap, and Thermal Stabilizer. Some schematics are sold by the game's vendors for Processed Ice or House Scrip. For the supported schematics, enable Polar Cap content and set your own Solari prices in **Bot Items**. Run **Reseed → Run Reseed Now** to refresh existing bot listings after updating.

On game versions 1.6.0.1, 1.6.0.2 and 1.6.05.0, all buyback pricing modes stay below the lowest reference Solari vendor price for the same item and grade when a reference exists. Version 1.6.0.2 carries forward the verified 1.6.0.1 prices, assuming those purchase offers are unchanged. You still control what the bot charges for its listings.

On 1.6.05.0, the two additional grade-zero mural patents have a vendor price of 10,000 Solari each. If you add either patent to a custom plan, buyback is capped at 9,999 Solari. Default listings are unchanged.

**Download CSV** and **Save as New Plan** include the selected plan's item price, quantity, enabled settings, and custom additions. The bot skips disabled grades during buyback.

After a successful Market Bot action, the Console refreshes Exchange counts automatically.

{% hint style="warning" %}
The game database cannot identify every external bot perfectly. Review owner classification settings before relying on bot/player filters for moderation decisions.
{% endhint %}

See [Market Board Internals](../technical/console/exchange.md) for data-model and safety details.
