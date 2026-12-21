# Public Server Directory

The [Community Server Directory](https://dunedocker.app/servers.html) helps players discover community servers and lets owners present live, useful information about their Battlegroup.

## Listing Features

- Online state, current player count, region, capacity, and Sietches.
- Personalized latency checks where the server opts into the public probe, with a direct path when available and automatic relay fallback.
- Community description, rules, Discord invite, and active gameplay modifiers.
- Modifier values grouped by Global, each Sietch, and each Deep Desert instance.
- Character-level badges for Steam-linked users when that server enables Player Portal data.

Claim the listing from Console **Settings** to verify ownership. Sign in with a Discord account that belongs to the Dune Awakening Docker community. From the website, open **Dashboard → My Servers** to [manage your listings](https://dunedocker.app/dashboard.html#servers). Local/LAN-only servers are not listed publicly.

## Choosing Visible Modifiers

On your claimed listing, open **Listing Manager → Edit Public Profile → Edit Visible Modifiers**. Clear a checkbox such as **Building Cost** and select **Save Profile**. The choice applies wherever that modifier appears, including Sietch and Deep Desert groups. Its value in game stays active.

New modifiers are visible by default. The website remembers a hidden modifier even when its value changes or it temporarily returns to default. If every active modifier is hidden, the public profile omits **Active Modifiers**. To show one again, check it and save.

## Personalized Latency

The directory tests latency from the visitor's browser to participating servers. A direct result uses the server's dedicated UDP `32000–32015` probe range. Permit or forward that range through the host firewall and any upstream internet-to-DMZ firewall or router for the fastest measurement.

Opening this optional range is not required for listing or joining a server. If the direct path is unavailable, the check automatically uses the Dune Docker relay and may report higher latency.

## Character View

On the directory, **My Characters** keeps the full server list visible but moves servers containing the signed-in user's characters to the top. The LVL column shows a highlighted level badge where a matching character exists and `-` otherwise.

{% hint style="info" %}
The Home page displays the **Top 5 Community Servers** from the public ranking. To qualify, a server must be online and have at least seven accumulated days of public listing. The score gives 50% weight to playable uptime over 30 days, 20% to playable uptime over seven days, and up to 30% to average player activity over seven days. Activity earns its full weight after a full week of public tracking in that window.
{% endhint %}

## Public Gameplay and Transfer Information

The listing can display reported gameplay settings, including official Custom Settings, and incoming/outgoing transfer rules. These are reported configuration, not independent proof of what the game enforces.

See [Character Transfers](../how-to/character-transfers.md) for the In/Out labels. **Not Reported** means the information was not supplied, often by an older Console; it does not mean the feature is disabled. Free-transfer labels are hidden for blocked directions.
