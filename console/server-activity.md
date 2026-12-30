---
description: Review character transfers, Solari activity, play sessions, and native cheat flags in the Dune Docker Console.
---

# Server Activity

Open **Server Activity** in the sidebar with an owner or administrator Console session. This experimental page brings together activity observed by the Console and records available from the game database.

| Tab | What it shows |
| --- | --- |
| Transfers | Incoming characters, arrival snapshots, game transfer counts and Console import receipts |
| Economy | Sampled Solari balances and large wallet changes, with related Exchange activity, Console adjustments, or transfer context when available |
| Sessions | Observed logins, session lengths, daily peak activity, and saved progression samples |
| Cheat Flags | Native game flags with character, severity, and death context when available |

Open **Cheat Flags** and inspect a flag's death details. When available, the recorded NPC death count provides context for the affected character. **Partial History** means the available records cover only part of the history. Open the character's **Combat** tab to review recent events.

Use each tab's available filters and history controls. In **Economy → Wallet Alerts**, an authorized administrator can set the minimum change in Solari credits that appears in the alert list. Wallet movements and game flags are leads to review alongside the available context.

## Inspect an Arrival

Open **Transfers → Incoming Characters**. Choose **Inspect Arrival** to compare **First Observed** with **Current**. Check the level, wallet, carried coins, inventory, equipment, skills and research. Use **Previous Arrival** and **Next Arrival** when a character has several snapshots.

**Last Detected** shows when the Console saw a new or higher transfer count. Earlier counts can include other servers and show **Unknown** on the first scan. They cannot reconstruct a past inventory.

The Console listens for completed imports and checks again at startup and every five seconds. **Captured** tells you when it read the character. The player may already have made changes, especially after downtime. Snapshots expire after 90 days. Review any differences alongside the other activity records before taking action.

Samples accumulate while the Console is running. Detailed receipts are saved for compatible imports made through [Server Transfer Import](../how-to/import-server-transfer.md), while native transfer counts can include transfers that the game performed itself. Available detail varies with database support and when observation began.
