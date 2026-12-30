# Dune: Awakening Console API Reference

**Status:** Current | **Last Updated:** December 2026

Complete reference for all HTTP API endpoints in the Dune Docker Console. All endpoints require authentication unless otherwise noted — either a browser session (session cookie + CSRF token) or a scoped API key sent as `Authorization: Bearer <key>`. See [api-keys.md](api-keys.md) for how key scopes are granted and what they can never reach. For the database these endpoints read and write — the encryption view layer, the notify channels that decide whether a write reaches a running map server, and the capability probes that make an endpoint report a feature as unsupported rather than fail — see [DATABASE.md](../architecture/DATABASE.md).

**Format:** HTTP Method | Route | Description | Parameters

---

## Table of Contents

- [Authentication & Setup](#authentication--setup)
- [Server Operations](#server-operations)
- [Updates](#updates)
- [Backups](#backups)
- [Players](#players)
- [Guilds](#guilds)
- [Bases & Storage](#bases--storage)
- [Vehicles](#vehicles)
- [Blueprints](#blueprints)
- [Maps & World](#maps--world)
- [Live Map](#live-map)
- [Database](#database)
- [Admin Tools](#admin-tools)
- [Care Package System](#care-package-system)
- [Addons](#addons)
- [Logs & Monitoring](#logs--monitoring)
- [Settings & Public Directory](#settings--public-directory)
- [Languages and Translation Suggestions](#languages-and-translation-suggestions)
- [Realtime Data](#realtime-data)
- [API Keys](#api-keys)
- [Discord Adapter (Experimental)](#discord-adapter-experimental)
- [Implementation Details](#implementation-details)

---

## Authentication & Setup

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/auth/state` | Get authentication state and CSRF token | None |
| POST | `/api/auth/login` | Login with password | `password` (string) |
| POST | `/api/auth/logout` | Logout current session | None |
| GET | `/api/health` | Health check | None |
| GET | `/api/setup/state` | Get setup completion state | None |
| POST | `/api/setup/preflight` | Run preflight checks | None |
| POST | `/api/setup/write-config` | Write setup config | `SERVER_IP`, `SERVER_TITLE`, etc. |
| POST | `/api/setup/save-token` | Save Funcom token | `token` (string) |
| POST | `/api/setup/init` | Initialize setup | None |
| GET | `/api/setup/tasks` | List background tasks | None |
| GET | `/api/setup/tasks/{id}` | Get task status | `id` (string) |
| GET | `/api/setup/tasks/{id}/stream` | Stream task output (SSE) | `id` (string) |

---

## Server Operations

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/server/status` | Structured server status and command diagnostics | `raw?` (`0` omits legacy command output), `fresh?` (`1` waits for a current reading) |
| GET | `/api/server/performance` | Performance snapshot (CPU, memory, disk) | None |
| GET | `/api/server/readiness` | Service readiness check | `fresh?` (`1` waits for a current reading) |
| GET | `/api/server/restart-history` | Recorded restart history and summary; entries are evidence of recorded operations, not a complete host audit | None |
| GET | `/api/server/ports` | List service ports | None |
| GET | `/api/server/services` | List services and status | None |
| GET | `/api/server/doctor` | Run diagnostic check | None |
| POST | `/api/server/network-bind/fix` | Fix network binding issue | None |
| POST | `/api/server/storage/cleanup-images` | Clean obsolete Docker images | `confirmation: "CLEAN OBSOLETE DUNE IMAGES"` |
| POST | `/api/server/storage/cleanup-build-cache` | Clean Docker build cache | `confirmation: "CLEAN DOCKER BUILD CACHE"` |
| POST | `/api/server/start` | Start server | None |
| POST | `/api/server/stop` | Stop server | None |
| POST | `/api/server/restart` | Restart all services | None |
| POST | `/api/server/restart-service` | Restart specific service | `service` (`postgres`, `rmq-admin`, `rmq-game`, `text-router`/`tr`, `director`/`bgd`, `gateway`/`sgw`, `survival`, `survival-1`, `overmap`, `orchestrator`, `autoscaler`, `coriolis`, or a `dune-server-<name>` container name; 400 otherwise) |
| POST | `/api/server/title` | Set server title | `title` (1-80 characters, no line breaks) |
| POST | `/api/server/config` | Set server config | `title?` (as `/api/server/title`), `mode?` (`public` \| `local`). At least one is required. With `mode: "local"`, `localIp` accepts `"auto"` (default) or an assigned address from the list above. A title-only save preserves the selection. |
| POST | `/api/server/funcom-token` | Save Funcom token and restart all services (returns 202 with a task) | `token` (string, at least 20 characters) |
| GET | `/api/server/funcom-token/check` | Check Funcom token validity | `since?` (query: log window such as `10m` or `2h`, or an ISO-8601 UTC timestamp; default `5m`, also used for invalid values) |
| GET | `/api/server/local-ips` | List active LAN and VPN IPv4 choices and saved selection. Requires `server:write-config`. | Returns `selected` (`auto` or IPv4) and `addresses` with `address` and `interface` |
| GET | `/api/server/private-network` | Read Tailscale state, game ports, saved address and game bindings. A managed identity can include an opaque `removalProof` and a `serverToken` availability flag. | Authenticated owner session with `server:write-config` only. No Console API keys. |
| POST | `/api/server/private-network` | Manage the optional Tailscale container. Owner and CSRF checks apply. | `action` accepts `install`, `start`, `connect`, `disconnect`, `remove` or `remove-device`. Local `remove` returns `removedIp` (last observed IP or null) in that response only. On HTTP finish manually in Tailscale. HTTPS-only `remove-device` takes the current `removalProof` and either `apiToken` or `useServerToken: true`. The server derives the device ID. Only `connect` can return a private login link. Never store or log request or response bodies. See [Private Network](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.81/docs/console/private-network.md). |
| GET | `/api/server/restart-schedule` | Get restart schedule status | None |
| POST | `/api/server/restart-schedule` | Save restart schedule | `enabled`, `time`, `notifyMinutes?` |
| GET | `/api/server/ip-change-restart` | Get IP change restart status | None |
| POST | `/api/server/ip-change-restart` | Save IP change restart config | `enabled`, `intervalMinutes?`, `notifyMinutes?` |
| POST | `/api/server/ip-change-restart/check` | Check for IP changes now | None |
| GET | `/api/server/restart-queue` | Get restart-queue settings, defaults, active state and battlegroup online count | None |
| POST | `/api/server/restart-queue` | Save restart-queue settings (partial; merges onto the current settings) | `enabled?`, `defaultCountdownMinutes?`, `broadcastCheckpoints?`, `broadcastDurationSec?`, `recoveryGraceMinutes?`, `messages?` |
| POST | `/api/server/restart-queue/cancel` | Cancel one active countdown | `id` |
| POST | `/api/server/restart-queue/restart-now` | Execute one queued restart immediately | `id` |
| GET | `/api/server/shutdown-protection` | Get shutdown protection status | None |
| POST | `/api/server/shutdown-protection` | Enable/disable shutdown protection | `enabled` (boolean) |
| POST | `/api/server/shutdown-protection/remove` | Remove shutdown protection | None |

When the Restart Queue is enabled, the restart routes above (`/api/server/restart`,
`/api/server/restart-service`, and the map/sietch restart paths) return
**`202 { queued: true, ... }`** when a restart is queued behind a countdown and
**`409 { queued: false, error }`** on a concurrency conflict; append
`?restartQueue=immediate` to force an immediate restart. See
[restart-queue.md](restart-queue.md).

### Structured Server Status

`GET /api/server/status` returns a stable, versioned object for integrations. Use `data` instead of parsing command output:

```json
{
  "schemaVersion": 1,
  "ok": true,
  "data": {
    "summary": {
      "overall": "READY",
      "title": "My Dune Server",
      "region": "Europe",
      "mode": "public",
      "serverIp": "203.0.113.10",
      "battlegroup": "sh-example",
      "population": { "current": 4, "capacity": 60 }
    },
    "containers": [{ "name": "dune-postgres", "status": "Up 2 hours" }],
    "listeners": [{ "name": "Postgres localhost", "port": 15432, "protocol": "TCP", "status": "OK" }],
    "database": { "worldPartitions": 36 },
    "gameServers": [{ "map": "Survival_1", "status": "READY", "uptime": "Up 2 hours" }],
    "automation": { "autoscaler": "RUNNING", "autoUpdates": "DISABLED" },
    "rabbitmq": { "directorConnections": 1, "gameServerConnections": 2, "textRouterConnections": 1, "details": null },
    "fls": { "directorHeartbeat": "OK", "populationDeclaration": "OK", "maxCapacityDeclaration": "OK", "gatewayDbMonitoring": "OK" }
  }
}
```

Unavailable numeric and boolean values are `null`, and unavailable collections are empty arrays. `ok` reports whether the underlying status command completed successfully; health is reported separately in `data.summary.overall`. The legacy `operation`, `stdout`, `stderr`, and `exitCode` fields remain available for command diagnostics and backward compatibility. Add `?raw=0` to omit those legacy fields and return only the compact structured response. Status snapshots are cached briefly and refreshed in the background so frequent integration polling does not repeatedly block on the same host checks. Add `?fresh=1` to wait for a current reading. `sampledAt` identifies when the command actually ran, and `fromCache` distinguishes cached results; failed commands omit both. Starting, stopping, or restarting the Battlegroup invalidates cached readings. Readiness supports the same `fresh` option and metadata.

---

## Updates

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/updates/check-game` | Check for game updates | `fresh?` (boolean) |
| POST | `/api/updates/apply-game` | Apply game updates | None |
| POST | `/api/updates/fix-steamcmd` | Fix SteamCMD issues | None |
| POST | `/api/updates/install-assets` | Install game files and images only, without touching the database | None |
| POST | `/api/console/reload` | Recreate the Console container so it reads a changed `.env` (no image rebuild) | None |
| POST | `/api/updates/check-stack` | Check for stack updates | None |
| POST | `/api/updates/apply-stack` | Apply stack updates | None |
| GET | `/api/updates/auto-game` | Get auto-update status | None |
| POST | `/api/updates/auto-game` | Save auto-update config | `enabled`, `intervalMinutes`, `applyEnabled`, `notifyEnabled`, `notifyMinutes`, `waitUntilEmpty`, `maxWaitMinutes`, `updateConsole`, `manageTanks`, `confirmation` |
| POST | `/api/updates/repair-runtime` | Repair runtime installation | None |

Successful game checks are cached for 30 minutes in
`runtime/generated/game-update-check.json`, including across Console restarts.
Authenticated browser requests may pass `fresh: true` to force a live Steam
query; API keys always use the shared cached path.

---

## Backups

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/backups` | List all backups | None |
| POST | `/api/backups/create` | Create new backup | None |
| POST | `/api/backups/restore` | Owner session only. A populated database is backed up before replacement. | `confirmRestore` (must be true), `backup` (string, filename), `identityMode?` (`adopt-backup` or `keep-current`) |
| GET | `/api/backups/{backup}/download` | Download backup archive (dump + metadata). API keys require explicit `backups:download-database`. Delegated browser users also need `backups:read` and an explicit download grant. | `backup` (string) |
| DELETE | `/api/backups/{backup}` | Delete backup | `backup` (string) |
| POST | `/api/backups/delete-all` | Delete all backups | None |
| POST | `/api/backups/import-external` | Import external backup (owner session only) | multipart form: `backup`, `metadata` |
| GET | `/api/backups/system` | List encrypted system backups (archive + non-secret sidecar fields) | None |
| POST | `/api/backups/system/create` | Create an encrypted system backup (database + `.env` + `runtime/generated` + `runtime/secrets`). Requires `backups:create-system` | `passphrase` (string, 12-1024 chars, at least 5 different characters, no line breaks), **or** `useSavedPassphrase: true` to encrypt with the saved scheduled-backup passphrase (400 if none is saved). Set `includeDiagnosticLogs: true` to include archived game and container logs |
| POST | `/api/backups/system/import` | Owner session only. Upload a system backup including the `.tar` the download produces, or a bare `.tar.gz.enc`. Body is the file itself, streamed to disk. Requires `backups:import-system` | `filename?` (query; a name is minted if absent or invalid), `onConflict?` (query: `overwrite` or `rename`; without it an existing name returns 409 with `conflict`); the body is the raw file |
| GET | `/api/backups/system/{name}/download` | Download a system backup as one uncompressed `.tar` holding the encrypted archive and its `.yaml` sidecar. Add `?raw=1` for the bare archive, or name the sidecar directly to fetch it alone. Streamed, never buffered. Requires `backups:download-system` | `name` (string), `raw` (optional) |
| DELETE | `/api/backups/system/{name}` | Delete a system backup and its `.yaml` sidecar. Requires `backups:delete-system` | `name` (string) |
| POST | `/api/backups/system/delete-selected` | Delete the named system backups. Requires `backups:delete-system` | `backups` (string array) |
| POST | `/api/backups/system/delete-all` | Delete every system backup. Requires `backups:delete-system` | None |
| POST | `/api/backups/system/{name}/restore` | Owner session only. Restore a system backup including database, `.env`, `runtime/generated`, `runtime/secrets`. Dry run unless `apply` is set. **An apply is refused with 409 unless the same caller has successfully previewed this archive** (see below). Does not restart the stack. Requires `backups:restore-system` | `name` (string), `passphrase` (12-1024 chars), `apply` (optional), `identityMode` (optional: `adopt-backup` or `keep-current`), `auditLogMode` (optional: `adopt-backup` or `keep-current`) |
| GET | `/api/backups/auto` | Get auto-backup status | None |
| POST | `/api/backups/auto` | Save auto-backup config | `enabled`, `time`, `retentionDays`, `intervalHours` |

See [database-backups.md](database-backups.md) for the difference between a plain
backup and a system backup, the passphrase and Battlegroup-identity rules the
`system/*` and `restore` routes above enforce, and how to move an archive to a
new host.

### Preview before apply is enforced by the API

A system restore replaces `.env`, `runtime/secrets/`, `runtime/generated/` and the
database. `apply` is therefore refused with **409** unless the *same* caller has
already run a preview of that archive that **succeeded**:

- Send the restore with `apply` omitted (or false) and wait for the task to
  finish. A preview that fails authorizes nothing.
- Then send it again with `apply: true`.

The preview is remembered against the calling session or API key, the archive's
name, and a hash of the archive's bytes. An apply is refused when the archive
changed after the preview (409, "changed after it was previewed"), when the
preview has expired (409, "expired"), or when it was another caller who
previewed. A successful restore consumes the preview, so a repeated apply needs
a fresh one; a *failed* restore does not, so a retry does not need one.

`identityMode` and `auditLogMode` may be chosen at apply time even when the
preview did not carry them — the preview is what reveals that a choice is
needed. Changing an answer the preview already carried is refused.

The window is `ADMIN_RESTORE_PREVIEW_TTL_MS` (default 15 minutes, floor 1 minute,
ceiling 2 hours). Previews are held in memory, so restarting the console clears
them.

---

## Players

**Inventory changes.** Grant grades must be integers from 0 to 5. A grant ignores an unsupported grade and stores 0. The inventory editor refuses a new unsupported grade or durability value. Inventory rows expose `takes_grade` and `takes_durability`. A null value indicates an unknown rule. Items crafted above 100 retain their stored durability limit.

**Player grants.** The Console checks total slot and volume demand before delivery. A nonpositive limit disables that limit. For online players, capacity can change between the check and delivery. Check the response before retrying.

### Listing & Search

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/players` | List players (paginated). Set `recentOnly=1` to keep online players and hide offline players beyond the configured inactivity threshold. `statusCounts` (`all`, `online`, `offline`, `banned`) is how many players each `status` lists with the same `q` and `recentOnly`. it is absent when the database cannot filter by status. | `q?`, `page?`, `pageSize?` (1-200, default 50), `status?` (`all`, `online`, `offline`, or `banned`), `sortColumn?`, `sortDirection?`, `recentOnly?` (`1`) |
| GET | `/api/players/list-settings` | Read the Active Players visibility threshold (`null`/Never by default) and whether the current session may change it | None |
| POST | `/api/players/list-settings` | Change the inactivity threshold; `null` means Never | `inactiveWeeks` (whole number from 1 to 8, or `null`) |
| GET | `/api/players/online` | List currently online players | `page?`, `pageSize?` |
| GET | `/api/players/search` | Search players by name/ID | `q` (required, query param) |
| GET | `/api/players/deleted-characters` | List deleted characters holding bases or vehicles, plus unattributed orphaned assets. See [deleted-characters.md](deleted-characters.md) | None |

Player rows include `total_playtime_seconds`. The console samples `player_state.online_status` every 10 seconds and persists completed session time in `dune.console_player_playtime`; the currently active session is included from `last_login_time`. Tracking begins when this console version first runs, so time from older completed sessions cannot be reconstructed.

### Player Profile & Data

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/players/{playerId}` | Get player profile summary | `playerId` |
| GET | `/api/players/{playerId}/inventory` | Get player inventory items — backpack, character gear, loadout, and unique-gear schematics (emote containers excluded), each row tagged with `inventory_type` | `playerId` |
| GET | `/api/players/{playerId}/vehicles` | Get vehicles owned by or shared with the player, including access relationship; at most 200 rows | `playerId`, `access?` (`owner`, `coowner`, otherwise all roster ranks) |
| GET | `/api/players/{playerId}/bases` | Get bases where the player holds a roster rank, including access relationship; at most 5,000 rows | `playerId`, `access?` (`owner`, `coowner`, otherwise all roster ranks), `q?`, `sortColumn?`, `sortDirection?` |
| GET | `/api/players/{playerId}/currency` | Get player currency totals | `playerId` |
| GET | `/api/players/{playerId}/solaris-coin` | Get Solaris Coin total | `playerId` |
| GET | `/api/players/{playerId}/factions` | Get faction reputation | `playerId` |
| GET | `/api/players/{playerId}/intel` | Get intel data | `playerId` |
| GET | `/api/players/{playerId}/specs` | Get skill specializations. Each `skillModules` row carries the raw `skill_points_spent` (the game stores a cumulative point *cost*, not a rank) plus `max_level` from the catalog and the `level` resolved against that module's `pointLadder` in `runtime/data/admin-skill-modules.json` — read `level` for the rank | `playerId` |
| GET | `/api/players/{playerId}/position` | Get player position on map | `playerId` |
| GET | `/api/players/{playerId}/progression` | Get level and progression | `playerId` |
| GET | `/api/players/{playerId}/vitals` | Get health/hydration/addiction | `playerId` |
| GET | `/api/players/{playerId}/crafting-recipes` | Get unlocked recipes | `playerId` |
| GET | `/api/players/{playerId}/research-items` | Get research progress | `playerId` |
| GET | `/api/players/{playerId}/journey` | Get journey node completion | `playerId` |
| GET | `/api/players/{playerId}/events` | Get player events | `playerId` (unsupported) |
| GET | `/api/players/{playerId}/stats` | Get player stats | `playerId` (unsupported) |
| GET | `/api/players/{playerId}/history` | Get player history | `playerId` (unsupported) |

### Player Mutations (Item/XP/Skills)

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/{playerId}/give-item` | Give item by name | `itemName`, `quantity`, `durability?`, `quality?`, `grade?`, `augments?`, `augmentQuality?` |
| POST | `/api/players/{playerId}/give-items` | Give multiple items | `items[]` (1-25 entries, each as give-item or give-item-id), `historyScope?` (`admin-tools` records Admin Tools history), `historyFriendly?` (history label). Without `items` the legacy bundle grant runs, taking `template?` (only `scout-ornithopter-mk6`). A capacity refusal returns 400 with an empty results array. An invalid entry also identifies its index. Database-only sets roll back together. Live command failures can return 207 with individual results |
| POST | `/api/players/{playerId}/give-item-id` | Give item by template ID | `itemId`, `quantity?` (integer 1-1000000, default 1), `quality?` or `grade?` (integer 0-5), `augments?` (array, max 20; player must be offline), `augmentQuality?` (integer 1-5, default 1) |
| POST | `/api/players/{playerId}/add-xp` | Add XP | `amount` (integer 1-100000000) |
| POST | `/api/players/{playerId}/set-skill-points` | Set skill points | `points` (integer 0-100000; player must be online, else 409) |
| POST | `/api/players/{playerId}/set-skill-module` | Set skill module | `module` (slug-like value `[A-Za-z0-9_./:-]` up to 200 characters, or free text up to 120 characters), `level` (integer 0-100); player must be online, else 409 |
| POST | `/api/players/{playerId}/refill-water` | Refill hydration | `amount?` (integer 1-1000000000, default 1000000) |
| GET | `/api/players/{playerId}/customizations` | Cosmetic catalog and current status. Exclude `readOnly` rows and groups from grant actions. A row is `Unlocked` when the character's customization library holds every id the cosmetic unlocks (unlocked in this character, not an account entitlement); the answer also carries `libraryAvailable` (false when the character has no library or none of its entries can be read) and `libraryCount` (distinct lower-cased ids), and `capabilities.customizationOwnership` stays false (see [customization-unlocks.md](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.81/docs/console/customization-unlocks.md)). Errors: `400` for a malformed player id, `404` for a player that does not exist, `5xx` for a database or server fault | `playerId` |
| POST | `/api/players/{playerId}/customizations/grant` | Grant a cosmetic or set. The `december-2026` group requires world build 2205802 or later and all 38 mappings. Use the IDs from the Customizations response. A cosmetic with a pending token is always skipped (`status: "Pending"`, `skipped: true`); a group grant also skips a cosmetic the character's library already holds (`status: "Unlocked"`, `skipped: true`); a grant by `itemId` still delivers an Unlocked one that has no pending token (API only: the Customizations tab does not offer it) | `itemId` or `groupId` (`all` grants every group), `confirmation: "GRANT CUSTOMIZATIONS"` |

The Halloween 2026 suit, two plague doctor masks, and swatch unlock directly
in the character's customization list and require the player fully offline.
Repeated requests skip existing unlocks. Other sets retain token-delivery and
entitlement requirements. Results distinguish `unlocked`, `delivered`, and
`requested`; per-entry `ownershipVerified` applies to direct event unlocks.
These direct customization IDs are excluded from the general inventory catalog.

The player-specific base and vehicle `access` filters narrow list results,
not authorization. Guild/public piece access does not create a per-player
roster entry. The browser initially selects owned assets; the API's omitted
filter returns all roster relationships.

### Player Actions (Kick/Teleport/Vehicles)

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/{playerId}/kick` | Kick player from server | None |
| GET | `/api/players/{playerId}/ban` | Get persistent account-ban status | None |
| POST | `/api/players/{playerId}/ban` | Persistently ban and enforce removal of a player's FLS account | `confirmation: "BAN PLAYER"`, `reason?` |
| DELETE | `/api/players/{playerId}/ban` | Remove a persistent account ban | None |
| POST | `/api/players/{playerId}/repair-login-queue` | Fix login queue issues | `confirmation: "REPAIR LOGIN QUEUE"` |
| POST | `/api/players/{playerId}/teleport` | Teleport to coordinates | `x`, `y`, `z`, `yaw`, `online?`, `partitionId?` |
| POST | `/api/players/{playerId}/spawn-vehicle` | Spawn vehicle | `vehicleId`, `template`, `offset` |

### Player Reset/Clean Operations

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/{playerId}/clean-inventory` | Remove invalid items | `confirmation: "CLEAN INVENTORY"` |
| POST | `/api/players/{playerId}/reset-progression` | Reset character level | `confirmation: "RESET PROGRESSION"` |

### Player Resources & Progression

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/{playerId}/add-currency` | Adjust an offline wallet. Negative amounts subtract. Returns HTTP 409 (`CURRENCY_REQUIRES_OFFLINE`) until logout is confirmed. | `currencyId` (0 for Solari by default, 1 for House Credit), `amount` (nonzero integer up to 10^12 in magnitude), `confirmation: "ADD CURRENCY"` |
| GET | `/api/players/{playerId}/welcome-back` | Read a failed Welcome Back claim and any recovery options. Requires a browser session with both `players:repair` and `players:give-item`. | Player pawn ID |
| POST | `/api/players/{playerId}/welcome-back` | Queue recovery for an offline character with a claim in `review`. Same access as the GET. | `id`, `tier` (1 to 6), `emptyConfirmed: true`, `confirmation: "RECOVER WELCOME BACK"` |
| POST | `/api/players/{playerId}/add-faction-reputation` | Add faction reputation | `factionId`, `amount`, `confirmation` |
| POST | `/api/players/{playerId}/faction` | Assign Atreides, Harkonnen, or Neutral | `factionId` (`1`, `2`, or `3`), `confirmation` |
| POST | `/api/players/{playerId}/add-intel` | Add intel | `amount`, `confirmation` |
| POST | `/api/players/{playerId}/specializations/add-xp` | Add spec XP | `trackType`, `amount`, `confirmation` |
| POST | `/api/players/{playerId}/specializations/grant-max` | Max out specialization | `trackType`, `confirmation` |
| POST | `/api/players/{playerId}/specializations/reset` | Reset specialization | `trackType`, `confirmation` |
| POST | `/api/players/{playerId}/specializations/keystones/grant-all` | Grant all keystones | `confirmation` |
| POST | `/api/players/{playerId}/specializations/keystones/reset-all` | Reset all keystones | `confirmation` |
| POST | `/api/players/{playerId}/crafting-recipes/unlock` | Unlock recipe | `recipeId`, `confirmation` |
| POST | `/api/players/{playerId}/research-items/unlock` | Unlock research | `itemKey`, `confirmation` |
| POST | `/api/players/{playerId}/journey/complete` | Complete journey node | `nodeId`, `confirmation` |
| POST | `/api/players/{playerId}/journey/reset` | Reset journey node | `nodeId`, `confirmation` |
| POST | `/api/players/{playerId}/tutorials/complete` | Complete tutorial | `tutorialId`, `confirmation` |
| POST | `/api/players/{playerId}/tutorials/reset` | Reset tutorial | `tutorialId`, `confirmation` |

### Player Equipment & Maintenance

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/{playerId}/repair-gear` | Repair all equipment | `confirmation` |
| GET | `/api/players/{playerId}/repair-items` | Preview unsupported grades and durability for this offline character. Returns `previewId`, item names and counts. Requires a signed-in Console session with `players:repair` and player read access. |
| POST | `/api/players/{playerId}/repair-items` | Send the matching `previewId` and `confirmation` set to `REPAIR ITEMS`. Requires a Console session with `players:repair`. Creates a safety backup before changes, rechecks the offline player and inventory, and updates only this character in one transaction. A clean scan requires no backup. |
| POST | `/api/players/{playerId}/repair-third-ability-slot` | Check the offline character's Fourth Trial altar and restore only a missing Spice unlock. Requires `players:repair`. Backs up before writing. Returns `backupCreated` and `result.repairCount` (0 or 1). | `confirmation: "REPAIR THIRD ABILITY SLOT"` |
| POST | `/api/players/{playerId}/repair-vehicle-decay` | Repair vehicle decay | `thresholdPercent`, `confirmation` |
| POST | `/api/players/{playerId}/refuel-vehicle` | Refuel vehicle | `vehicleId`, `confirmation` |
| POST | `/api/players/{playerId}/augment-item` | Apply augments to item | `itemId`, `augments[]`, `augmentQuality`, `confirmation` |

### Inventory Editing

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| DELETE | `/api/players/{playerId}/inventory/{itemId}` | Delete inventory item | `confirmation: "DELETE ITEM"` |
| PATCH | `/api/players/{playerId}/inventory/{itemId}` | Modify inventory item | `confirmation: "SAVE ITEM"`, `values` (object with changes) |

### Bulk Actions

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/players/kick-all-online` | Kick all online players | `confirmation` |

---

## Guilds

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/guilds` | List guilds (paginated) | `q?`, `page?`, `pageSize?`, `sortColumn?`, `sortDirection?` |
| GET | `/api/guilds/{guildId}/members` | Get guild member list | `guildId` |

---

## Bases & Storage

### Bases

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/bases` | List bases (paginated) | `q?`, `page?`, `pageSize?`, `sortColumn?`, `sortDirection?` |
| GET | `/api/bases/{baseId}/export` | Export base as blueprint | `baseId` |
| GET | `/api/bases/{baseId}/export-backup` | Export a live (not picked-up) base as a base backup file, importable with `POST /api/base-backups/import` (`bases:export-backup`; rate limited, audited). Read-only; 409 `no_owner` for an ownerless base, 409 `picked_up` for a picked-up one. See [base-backups.md](base-backups.md#downloading-a-live-base-as-a-base-backup) | `baseId`; 400 bad id, 404 unknown base or no totem, 501 unsupported, 503 timeout |
| POST | `/api/bases/{baseId}/refill-generators` | Refill all base generators and windtrap filters (queued instead if the map isn't safely writable right now). Windtrap filters keep their current tier, capped at 5. Returns "No generators, wind turbines or windtraps were found at this base" if none exist | `baseId` |
| GET | `/api/bases/pending-refills` | List queued generator refills, grouped by restart target | None |
| DELETE | `/api/bases/{baseId}/queued-refill` | Cancel a base's queued generator refill | `baseId` |
| GET | `/api/bases/auto-refill` | Get per-base auto-refill enrollment state | None |
| POST | `/api/bases/{baseId}/auto-refill` | Enable/disable auto-refill for a base | `baseId`, `enabled` |
| GET | `/api/bases/auto-refill/settings` | Get the threshold and scan interval for both auto-refill subsystems, with the source (`console`/`env`/`default`), reset value, and range of each | None |
| POST | `/api/bases/auto-refill/settings` | Save auto-refill thresholds/intervals. A number sets, `null` resets to the env/default layer, an omitted key is unchanged. Rate limited; requires `bases:write-config`, not `bases:mutate` | `thresholdPercent?`, `windtrapThresholdPercent?`, `intervalHours?`, `waterThresholdPercent?`, `waterIntervalHours?` |
| GET | `/api/bases/{baseId}/water` | Get built water holders. Unknown types return stored water, `capacityKnown: false` and capacity 0. Both Ice Refinery variants have 5,000 mL capacity and are read-only | `baseId` |
| POST | `/api/bases/{baseId}/refill-water` | Refill eligible built water storage, queued if the map is busy. Skips holograms, refineries and unknown holders. Leaves blood unchanged | `baseId` |
| GET | `/api/bases/pending-water-refills` | List queued water refills, grouped by restart target | None |
| DELETE | `/api/bases/{baseId}/queued-water-refill` | Cancel a base's queued water refill | `baseId` |
| GET | `/api/bases/auto-refill-water` | Get per-base water auto-refill enrollment state | None |
| POST | `/api/bases/{baseId}/auto-refill-water` | Enable/disable water auto-refill for a base | `baseId`, `enabled` |
| GET | `/api/bases/{baseId}/inventory` | Get a base's stored items, rolled up by item template and by container (storage, refining, crafting, other). Merged per template, not per slot. Each container entry includes `acceptedItemIds` with the allowed IDs for specialized storage or `null` for other containers | `baseId` |
| GET | `/api/bases/{baseId}/containers/{placeableId}` | Get one container's inventories and their individual slots (item id, slot number, quantity, quality, durability, applied augments with their own per-augment quality), plus `deleteSafety` and `addSafety`. Answers `found: false` when that container is not at the base | `baseId`, `placeableId` |
| DELETE | `/api/bases/{baseId}/containers/{placeableId}/items/{itemId}` | Delete an item from a plain Storage container, or part of its stack with `count`. Refused unless the owning map is verifiably and safely stopped; Crafting and Refining contents are read-only. Requires `{ confirmation: "DELETE ITEM" }` | `baseId`, `placeableId`, `itemId`, `count?` |
| POST | `/api/bases/{baseId}/containers/{placeableId}/items` | Add a new item to a plain Storage container. Creates a separate row at the highest free position in a fixed grid. The caller cannot choose a slot. Refused unless the owning map is verifiably and safely stopped; Crafting and Refining contents are read-only. Requires `{ confirmation: "ADD ITEM TO CONTAINER" }`. The six type-restricted 1.6.0 containers (Schematic Archive, Mineral Vault, Sand Silo, Salvage Locker, Medical Storage Bin, Ammunition Chest) skip an item that is not on their allowed list (`runtime/data/typed-container-rules.json`): nothing is written for it, and it is named in `skippedNotAccepted` (`[{ templateId, name, reason }]`). Tags are resolved to catalog item ids in that file; an item id outside the item catalog is refused on those containers unless their own list names it. | `baseId`, `placeableId`, `itemId`\|`itemName`, `quantity?` (1-1000000, default 1; clamped to the item's stack limit), `quality?` (0-5, default 0), `augments?`, `augmentQuality?`, `confirmation: "ADD ITEM TO CONTAINER"` |
| POST | `/api/bases/{baseId}/containers/{placeableId}/give-item` | Add one item to a plain Storage container. Ordinary storage accepts all grantable catalog items, including gear and schematics. A missing stack limit uses one unit per slot. Specialized storage takes only members of its own list. In a volume-capped container an item with no catalogued volume is refused (as on Add Item); an id the catalog does not carry is refused unless a type-restricted container's own list names it. Does not need a stopped map. The six type-restricted 1.6.0 containers (Schematic Archive, Mineral Vault, Sand Silo, Salvage Locker, Medical Storage Bin, Ammunition Chest) skip an item that is not on their allowed list (`runtime/data/typed-container-rules.json`): nothing is written for it, and it is named in `skippedNotAccepted` (`[{ templateId, name, reason }]`). Tags are resolved to catalog item ids in that file; an item id outside the item catalog is refused on those containers unless their own list names it. | `itemName`\|`itemId`, `quantity?` (1), `quality?`, `augments?`, `augmentQuality?`, `confirmation: "GIVE ITEM TO STORAGE"` |
| POST | `/api/bases/{baseId}/containers/{placeableId}/give-items` | Give 1–50 entries in one transaction using the same destination and volume rules as Give. An item a type-restricted container does not accept (the container's own list only) or insufficient slots, volume or remaining stack rows (1,000 total) returns HTTP 400 identifying the first failing entry (an id outside the item catalog is refused on a type-restricted container unless its own list names it). Nothing is written. Success gives every entry in full. Older versions could partially deliver or return `skippedNotAccepted`. | `items[]` (each as give-item), `confirmation: "GIVE ITEMS TO STORAGE"` |
| POST | `/api/bases/{baseId}/containers/{placeableId}/fill-item` | Fill using the same destination rules as Give. Use `quantity: 0` to fill to capacity. Clamped by free slots, volume and per-item stack size. Capacity requires a known stack size or positive unit volume and a slot limit or applicable volume limit. Otherwise supply an explicit quantity. The six type-restricted 1.6.0 containers (Schematic Archive, Mineral Vault, Sand Silo, Salvage Locker, Medical Storage Bin, Ammunition Chest) skip an item that is not on their allowed list (`runtime/data/typed-container-rules.json`): nothing is written for it, and it is named in `skippedNotAccepted` (`[{ templateId, name, reason }]`). Tags are resolved to catalog item ids in that file; an item id outside the item catalog is refused on those containers unless their own list names it. | same fields as give-item, `confirmation: "FILL ITEM TO STORAGE"` |
| GET | `/api/bases/{baseId}/permissions` | Get a base's permission roster (Owner, Co-Owners, Associates) | `baseId` |
| POST | `/api/bases/{baseId}/system-custodian` | Transfer ownership to the Server or detected GM system custodian while preserving the roster; provisions Server when no custodian exists | `baseId` |
| PUT | `/api/bases/{baseId}/permissions` | Replace a base's permission roster | `baseId`, `entries[]` (`playerId`, `rank`) |
| GET | `/api/bases/permission-candidates` | Search players eligible to be added to a roster | `q?`, `limit?` |
| GET | `/api/bases/{baseId}/child-access` | Every child piece (door, device) on a base plus its own root totem (`is_child=false`), each with its access level — a different 5-tier scale from the roster rank above; Sub-Fief is Associate (3) | `baseId` |
| POST | `/api/bases/{baseId}/child-access` | Set specific pieces to specific access levels (1-5); queued for the next map restart instead if the base's map is live (`result.queued`). Requires `{ updates: [{ actorId, accessLevel }], confirmation: "SET CHILD ACCESS" }` | `baseId`, `updates[]` |
| GET | `/api/bases/pending-child-access` | List queued permission changes, grouped by restart target. Each entry carries its own `updates[]` payload | None |
| DELETE | `/api/bases/{baseId}/queued-child-access` | Discard a base's queued permission changes | `baseId` |
| DELETE | `/api/bases/{baseId}` | Permanently delete a base and everything on it (queued instead if the map isn't safely writable right now). takes a full-database safety backup first. Waits for a Give, Fill or Add already running on the base, and answers 409 if one is still running after 30 seconds (409 too if the base was picked up into a backup meanwhile, 503 if its state cannot be read). Requires `{ confirmation: "DELETE BASE" }` | `baseId` |
| GET | `/api/bases/pending-deletes` | List queued base deletes, grouped by restart target | None |
| DELETE | `/api/bases/{baseId}/queued-delete` | Cancel a base's queued delete | `baseId` |
| GET | `/api/base-backups` | List the game's base backups (picked-up bases) optionally for one player; includes a `supported` flag, `missing[]` when schema support is incomplete, and `maps[]` (maps a backup can be moved to) | `playerId?` (player pawn id, to list one player's backups); returns 404 if playerId is not a player |
| GET | `/api/base-backups/{backupId}/export` | Download one base backup as a JSON file (attachment named `<owner>_<backup>_base-backup_<id>.json`; `bases:export-backup`; rate limited, audited) | `backupId`; 400 bad id, 404 unknown backup, 501 unsupported, 503 timeout |
| PUT | `/api/base-backups/{backupId}` | Reassign a picked-up base to another player, rename it and/or move it to another map (`bases:edit-backup`). The current owner must be offline | JSON `{ ownerPlayerId?, name?, map? }` (`ownerPlayerId` is a player pawn id; `name` 1-23 characters, not starting with `##`; `map` one of the list response's `maps`); 400 invalid_name / invalid_map / no_change, 404 backup or player not found, 409 owner_online or invalid_target, 501 unsupported, 503 timeout |
| DELETE | `/api/base-backups/{backupId}` | Permanently delete a picked-up base and everything stored in it (`bases:delete-backup`). Takes a full-database safety backup first; the current owner must be offline | JSON `{ confirmation: "DELETE BACKUP" }`; 400 confirmation_required, 404 not_found, 409 owner_online, 501 unsupported (no `dune.base_backup_delete`), 503 timeout |
| POST | `/api/base-backups/import` | Import a base backup file as a new backup for a player | Multipart form: `player_id` (pawn id), `file`, optional `allow_version_mismatch=1`; 400 invalid_file / invalid player_id / unsupported_version, 404 player not found, 409 version_mismatch or invalid_target (player has no controller), 501 unsupported, 503 timeout |

Base backups are the backups created when a player picks up a base with the
game's own tool. See [Base backups](base-backups.md#export-and-import) for
import/export details.

`GET /api/bases` excludes a base that has been picked up via the game's own
base-backup tool (unclaimed and registered in `dune.base_backup_linked_actors`
— see [base-backups.md](base-backups.md)), and every mutation route below
rejects one with **409** for the same reason.

A base that is unclaimed for any *other* reason still lists, and `GET
/api/bases/{baseId}/permissions` still reads it, reporting `claimed: false`. The
two permission mutation routes reject it with **400** rather than letting the
write fail `permission_actor_rank`'s foreign key — see
[base-permissions.md](base-permissions.md).

Each `GET /api/bases` row carries `partitionMap` and `dimensionIndex` alongside
`map` and `partition_id`. `map` is the game's own name (`HaggaBasin`) and cannot
distinguish two instances of one map; `partitionMap` is the name the rest of the
console uses (`Survival_1`), and `partition_id` identifies the single running
instance. Both are empty on a schema without `dune.world_partition`.

`GET /api/bases` reports `capabilities.basePermissions`; the permission routes are
unavailable when it is false (the schema lacks the required tables or the game's
`permission_set_player_rank` / `permission_remove_player_rank` procedures).

`GET /api/bases` also reports `capabilities.baseDelete` (the schema has the tables
and the game's `permission_actor_destroy` / `delete_actors` procedures) and
`capabilities.baseDeleteQueue` (additionally has `dune.world_partition`, so a
delete against a live map can be queued instead of written immediately). The
delete route is unavailable when `baseDelete` is false; without `baseDeleteQueue`
a delete against a live map is written straight away rather than queued, matching
the refill routes' behavior on a schema without `world_partition`. See
[Base deletion](base-deletion.md).

`GET /api/bases` also reports `capabilities.baseChildAccessQueue` (child access
plus `dune.world_partition`). Without it a child-access write against a live map
is applied straight away rather than queued, matching how the refill and delete
queues degrade on an older schema. Unlike those queues this one is not about an
autosave race — the write would stick — but a running map never applies an
access level change, so queuing keeps the console from showing a level the game
does not enforce. See
[base-child-permissions.md](base-child-permissions.md).

`PUT` takes the whole roster rather than a delta — the server diffs it against
current state and applies only the difference. `rank` is `1` Owner, `2` Co-Owner,
`3` Associate, and exactly one entry must be rank 1. `playerId` must be a player's
`player_state.player_controller_id`; any other actor id belonging to the same
account is rejected, because the game would ignore such a row. The roster size
limit comes from live server config, not a constant.

Changes reach a running map immediately — there is no restart queue, unlike the
generator refill routes above. See [base-permissions.md](base-permissions.md).

`GET /api/bases/{baseId}/inventory` covers storage containers plus refinery,
fabricator, and other inventories (recycler, repair station, the base's own
Sub-Fief console); generator fuel and windtrap filters belong to the refill route
above, and stored water belongs to the water route. Its `containers[].items[]` is merged per item template, not per
slot — `GET /api/bases/{baseId}/containers/{placeableId}` is the per-slot view,
fetched one container at a time because slots roughly triple the response.

`POST …/containers/{placeableId}/items` (Add Item to Container, upstream's own
route) is refused unless `baseRefillTarget` can verify that the owning map is
safely stopped — an unknown state fails closed, and the route repeats the
check immediately before the write. It needs `bases:add-item`, not
`bases:mutate`. The add never merges into an existing stack and always
uses the highest free slot in a bounded inventory. An uncapped inventory uses `max(position_index) + 1`.

`DELETE …/containers/{placeableId}/items/{itemId}` (and the bulk
`DELETE …/items` / `DELETE …/all-items` routes), plus
`POST …/containers/{placeableId}/give-item`, `give-items`, and `fill-item`
(this fork's own #347 work), do **not** require the owning map to be
stopped — these are pure database writes with no live-sync path to a running
map (see [base-inventory.md](base-inventory.md)'s "Deletion does not require
a stopped map" section for the live-tested evidence this rests on). They need
`bases:delete-item`/`bases:bulk-delete-items`/`bases:give-item`/
`bases:fill-item` respectively, not `bases:mutate`.

Across all of the above, only plain Storage contents are mutable; Crafting
and Refining remain read-only because active jobs can reference their item
rows. The same allowlist that keeps fuel inventories out of the read keeps
them out of every write. This tab shipped read-only, so a `bases:mutate`
grant cannot be read as consent to destroy or fabricate items in any of these
routes. See [base-inventory.md](base-inventory.md).

Both `GET /api/bases/{baseId}/water` and `GET /api/bases/{baseId}/inventory`
answer **200 with `supported: false` and a `reason`** when the detected schema
lacks a table they need, rather than an error status — the same capability shape
`/api/bases` uses. An error status from either means a genuine failure, so the
tab can offer a retry only where retrying could actually help.

### Storage

Give and Fill verify a built, owned Storage container linked to a base or a vehicle. A refused target receives no items.

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/storage` | List all storage containers | None |
| GET | `/api/storage/{storageId}` | Get storage details | `storageId` |
| GET | `/api/storage/{storageId}/items` | Get storage inventory | `storageId` |
| POST | `/api/storage/{storageId}/give-item` | Add item to storage. The six type-restricted 1.6.0 containers (Schematic Archive, Mineral Vault, Sand Silo, Salvage Locker, Medical Storage Bin, Ammunition Chest) skip an item that is not on their allowed list (`runtime/data/typed-container-rules.json`). The response lists skipped items in `skippedNotAccepted` (`[{ templateId, name, reason }]`). Tags are resolved to catalog item ids in that file. An item id outside the item catalog is refused on those containers unless their own list names it. | `itemName`\|`itemId`, `quantity?` (1-1000000, default 1), `quality?`, `augments?`, `augmentQuality?`, `confirmation: "GIVE ITEM TO STORAGE"` |
| GET | `/api/storage/{storageId}/export` | Export storage as JSON | `storageId` |

---

## Vehicles

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/vehicles` | List all player vehicles (paginated), each with owner, shared-with roster, lowest-component condition %, fuel %, map/partition, coordinates, and per-component durability. `status` narrows the list: `owned` (has an owner or is in `Travel`, not put away), `recovery` (Stored for Recovery), `backup` (Vehicle Backup), `unowned` (no owner, not put away or in `Travel`), or `all` (default) | `q?`, `page?`, `pageSize?`, `sortColumn?`, `sortDirection?`, `status?` |
| GET | `/api/players/{playerId}/vehicles` | List the selected player's owned and shared vehicles using the same details; at most 200 rows | `playerId`, `access?` (`owner`, `coowner`, otherwise all roster ranks) |
| GET | `/api/vehicles/{vehicleId}/permissions` | Get a vehicle's permission roster (Owner, Co-Owners, Associates) plus the detected system custodian | `vehicleId` |
| PUT | `/api/vehicles/{vehicleId}/permissions` | Replace a vehicle's permission roster | `vehicleId`, `entries[]` (`playerId`, `rank`) |
| PUT | `/api/vehicles/{vehicleId}/modules/{moduleId}/augments` | Update the augments on a compatible deployed power supply. Requires an offline owner, the explicit `vehicles:augment` action, and `{ confirmation: "EDIT VEHICLE AUGMENTS" }`. The Console takes a database backup and restarts the map if it was running. | `vehicleId`, `moduleId`, `augments[]`, `expectedAugments[]` (currently installed IDs), `augmentQuality?` |
| POST | `/api/vehicles/{vehicleId}/system-custodian` | Transfer ownership to the Server or detected GM system custodian while preserving the roster; provisions Server when no custodian exists | `vehicleId` |
| GET | `/api/vehicles/permission-candidates` | Search players eligible to be added to a vehicle roster | `q?`, `limit?` |
| GET | `/api/vehicles/{vehicleId}/storage` | Read a vehicle's cargo hold slot by slot (read-only): capacity, per-slot item, quantity, grade, durability and augments | `vehicleId` |
| DELETE | `/api/vehicles/{vehicleId}/storage/items/{itemId}` | Delete one stack from a vehicle's cargo hold, or part of it with `count`. Requires `{ confirmation: "DELETE ITEM" }` | `vehicleId`, `itemId`, `count?` |
| DELETE | `/api/vehicles/{vehicleId}/storage/items` | Delete a chosen set of whole stacks (max 200). Requires `{ confirmation: "DELETE ITEMS" }` | `vehicleId`, `itemIds[]` |
| DELETE | `/api/vehicles/{vehicleId}/storage/all-items` | Empty a vehicle's cargo hold. Requires `{ confirmation: "DELETE ALL ITEMS" }` | `vehicleId` |
| DELETE | `/api/vehicles/{vehicleId}` | Permanently delete a vehicle and everything on it (queued instead if the map isn't safely writable right now); takes a full-database safety backup first. Requires `{ confirmation: "DELETE VEHICLE" }` | `vehicleId` |
| DELETE | `/api/vehicles/{vehicleId}/stored` | Permanently delete a vehicle that is Stored for Recovery; refused for any other state and while its owner is online. Takes a full-database safety backup first. Requires `{ confirmation: "DELETE STORED VEHICLE" }` and the `vehicles:stored-delete` action | `vehicleId` |
| GET | `/api/vehicles/pending-deletes` | List queued vehicle deletes, grouped by restart target | None |
| DELETE | `/api/vehicles/{vehicleId}/queued-delete` | Cancel a vehicle's queued delete | `vehicleId` |

`GET /api/vehicles` and the player-scoped list are read-only; the permission
routes share their implementation with the base permission routes -- see
[vehicle-permissions.md](vehicle-permissions.md). The system-custodian route
mirrors the base one exactly, minus the backed-up guard: a vehicle's stored
states (`VehicleBackup`, `VehicleRecovery`) are actor lifecycle states rather
than an unclaimed base. The delete route mirrors `DELETE /api/bases/{baseId}`
and refuses those states and `Travel`; `DELETE /api/vehicles/{vehicleId}/stored`
is the separate, separately-permissioned delete for a `VehicleRecovery` vehicle --
see [vehicle-deletion.md](vehicle-deletion.md). The storage routes read and
delete the vehicle's single cargo hold -- reached through
`dune.inventories.actor_id`, not `vehicle_module_id`, which is empty in
production. Deletion needs no stopped map but refuses while the vehicle is in
`Travel`/`VehicleBackup`/`VehicleRecovery`, and is gated on `vehicles:delete-item`
/ `vehicles:bulk-delete-items` rather than `vehicles:mutate` -- see
[vehicle-storage.md](vehicle-storage.md).

`GET /api/vehicles` reports `capabilities.vehicles`; it is false (with a
`reason`) when the schema lacks the required tables (`vehicles`, `vehicle_modules`,
`actors`, `permission_actor`, `permission_actor_rank`, `player_state`,
`actor_fgl_entities`, `fgl_entities`). It also reports
`capabilities.vehicleStorage` (the schema additionally has `dune.inventories`
and `dune.items`, which is what gates the Components tab's View Contents
button), and `capabilities.vehiclePermissions` (the schema additionally has `dune.map_names`
and the game's `permission_set_player_rank` / `permission_remove_player_rank`
procedures) -- the permission routes and the Permissions tab are unavailable
when it is false. `capabilities.vehicleDelete` similarly gates the Delete
Vehicle action (`dune.vehicles`/`vehicle_modules`/`actors` plus
`permission_actor_destroy`/`delete_actors`), and `capabilities.vehicleDeleteQueue`
additionally requires `dune.world_partition` -- without it, deletes are
always immediate rather than queued when the map is live.
`capabilities.vehicleStoredDelete` gates the Delete Stored Vehicle action; it
needs `vehicleDelete` plus `dune.actors.state`, `dune.recovered_vehicles`
(`vehicle_id`, `character_id`, `time_stored`, `reason`) and `dune.player_state`
(`id`, `account_id`, `character_name`, `online_status`). See
[vehicle-deletion.md](vehicle-deletion.md). Sortable `sortColumn` values: `id`, `name`,
`type`, `owner`, `condition_percent`, `fuel_percent`, `map`; `q` matches vehicle
name, type, owner, map, and exact id. Response fields mirror the paginated-list
convention (`rows`, `totalCount`, unfiltered `totalVehicles`). Owner resolves from
the rank-1 permission holder, falling back to the actor's account owner and then,
for a stored vehicle, to the character on its `dune.recovered_vehicles` or
`dune.backup_vehicles` record (the game clears the roster when it stores one). Each
row carries `lifecycle_state`; a `VehicleRecovery` row also carries `stored_at` and
`stored_reason` (`Normal`, `Migrated`, `RecoveredFromLostState`), which are null
otherwise. The
`shared_with` roster is the rank 2/3 holders. A component's maximum durability uses
a verified game-data override when one is available, then its own stats blob
(`MaxDurability`, else the decayed cap). If no known or stored maximum exists, it
is inferred only when at least two non-null current-durability observations exist
for the same template; inferred rows set `maxInferred: true`.
Missing current durability remains null and is never treated as 0% or 100%.
`condition_percent` is the lowest comparable component and
`condition_estimated` reports whether an inferred maximum contributed. Fuel
capacity is likewise the highest observed current fuel for a generator template;
`fuel_percent` is null with fewer than two non-null samples, while `current_fuel`
remains available for raw display.

The player-scoped route is also read-only. Its rows include `relationship`, derived
from account ownership and permission rank: `Owner`, `Co-Owner`, `Associate`, or
`Rank N` for a future/unknown nonstandard rank.

Each row also carries a `region` sub-region name where the map has a region table
(`runtime/data/hagga-regions.json`, extracted from the game paks; Hagga Basin is
covered). It is resolved from the nearest `dune.markers.area_id` and is best-effort
— absent when marker data is unavailable. Deep Desert instead exposes its A–I/1–9
sector grid as the `sector` field, derived from each row's coordinates.
`partition_id` remains null when Funcom has not deployed the vehicle into a
current world partition; it is never rewritten as the nonexistent partition 0.
When available, `lifecycle_state` explains these records (`Travel`,
`VehicleBackup`, or `VehicleRecovery`) so clients can label them as in transit
or stored rather than spawned.

The separate `/api/admin/vehicles*` routes under [Admin Tools](#admin-tools) are a
different, CLI-backed surface (blueprint catalog and spawning), not this Postgres
read.

---

## Market Board

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/exchange/items` | List active CHOAM exchange sell orders aggregated by item + grade (paginated): lowest price, total stock, listing count | `q?`, `page?`, `pageSize?`, `sortColumn?`, `sortDirection?`, `owner?`, `category?` |
| GET | `/api/exchange/board` | Market Board rows: one per item with its grades, player and bot prices, and the choices for the filters (paginated) | `q?`, `templateId?`, `page?`, `pageSize?`, `sortColumn?` (`display_name`\|`lowest_price`\|`delta`\|`total_stock`\|`listing_count`), `sortDirection?`, `view?` (`all`\|`player`\|`bot`\|`below`), `category?`, `tier?` (`0` includes items without a tier), `quality?` |
| GET | `/api/exchange/listings` | List the individual sell orders for one item, each with a resolved seller | `templateId`, `quality?`, `owner?` |
| GET | `/api/exchange/stats` | Aggregate totals (total, bot, player listings; unique items) | None |
| GET | `/api/exchange/transactions` | Paginated completed-order activity captured from this Console release forward, plus filtered event/unit/value totals | `q?`, `page?`, `pageSize?`, `hours?` (`0`\|`24`\|`168`\|`720`\|`2160`), `party?` (`all`\|`player`\|`bot`\|`npc`), `exchangeId?`, `templateId?`, `ownerId?`, `quality?`, `since?`, `until?` (ISO times within `hours`), `export?=1` (one bounded snapshot of up to 10,000 filtered rows; normal paging remains capped at 200 rows) |
| GET | `/api/exchange/transactions/overview` | Sales over time, the previous period, the five best-selling items, and party counts for the same filters | `q?`, `hours?`, `party?`, `exchangeId?`, `templateId?`, `ownerId?`, `since?`, `until?`, `timeZone?` (IANA name, default `UTC`) |
| GET | `/api/exchange/config` | Read the console-local bot/blacklist filter config | None |
| POST | `/api/exchange/config` | Save the bot/blacklist filter config (audited, rate-limited) | body: `includeNpcBroker?` (default true), `botOwnerIds?[]`, `blacklistedOwnerIds?[]` (numeric id strings, max 1000 each; an omitted list is saved as empty) |

The board endpoints are read-only over the game's own exchange rows (the game
writes them; the console never mutates them). `GET /api/exchange/items` reports `capabilities.exchange`; it
is false (with a `reason`) when the schema lacks the required tables
(`dune_exchange_orders`, `dune_exchange_sell_orders`, `items`, `actors`,
`player_state`).

The `owner` filter selects `all` (default for `/items`), `player`, or `bot`, where
**bot** = the in-game NPC broker (unless excluded via `includeNpcBroker: false`) OR a
configured `botOwnerIds` entry, **player** = the complement, and **all** = no owner
predicate. Blacklisted owner ids are excluded on every `owner` value. `includeNpcBroker`
(default true) is the built-in broker toggle: set it false to stop classifying the
in-game broker's orders as bot. Sortable `sortColumn` values: `display_name`, `template_id`,
`category`, `quality_level`, `tier`, `lowest_price`, `total_stock`, `listing_count`;
`q` matches `display_name`, `category`, and `template_id`. `category` filters to an
exact catalog category; the response also returns `categories` — the distinct
categories present in the current owner scope (computed before the category/search
filters, so the list is stable for populating a dropdown). The response mirrors the
paginated-list convention (`rows`, `totalCount` filtered, `totalItems` unfiltered).
The exchange `tier` is read from a leading `T6_`-style prefix of the template id (`null` when there is none); it is not
the game's own tier that `/api/admin/items/catalog` can carry. Because `display_name` and `category` come from the local
`admin-items.json` catalog rather than the database, search and sort run in the service after
enrichment (a short-TTL cache of the enriched aggregate keeps interactive paging
cheap).

`GET /api/exchange/board` folds the same orders into one row per item. `delta` is the
lowest player price relative to the bot price (`-0.2` = 20% below the bot) and never
compares different grades; `delta_quality` names the grade it belongs to. `counts` holds
the number of items in each `view` for the current filters. `categories`, `tiers`, and
`qualities` list every choice with its item count, independent of the active filters.
Unlike `/items`, `tier` is the catalog's own tier, with the id prefix as fallback.

`GET /api/exchange/listings` requires `templateId`; `quality` and `owner` are
optional. Each row carries `owner_type` (`player`|`bot`) and a resolved `owner_name`
(`owner_id` is the id used by the filter config; the name comes via `actors.owner_account_id → player_state.character_name`, falling back to the
actor class; NPC/broker orders show the in-game broker), plus `price`, `stock`, and
`quality`.

`GET /api/exchange/transactions` reads the Console-owned
`console_market_history.transactions` table. Its installation trigger snapshots
new fulfilled rows and positive `stack_size` update deltas without changing the
game row; ordinary recorder errors are handled inside the trigger. Quantities,
prices, values, and ids that originate as PostgreSQL `bigint` are returned as
decimal strings. `capabilities.exchangeHistory` reports schema support.

`GET /api/exchange/transactions/overview` returns `buckets` per hour (`hours=24`), day,
week, or month in `timeZone`, including empty ones. `since` and `until` of a bucket can be
passed back to the list to show its sales; in the overview they narrow only `topItems`.
`previous` is null until recording covers the whole period before the current one.

`POST /api/exchange/config` is the only user-triggered write in the board surface
and persists **only** the console-local `runtime/generated/exchange-config.json`
(no game-row writes). Ids are validated as numeric owner-id strings, deduped, and length-capped.
See [exchange.md](exchange.md) for how bot listings are identified and how the
blacklist behaves.

### Market Bot (console-managed seeding / buyback)

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/exchange/market` | Market Bot status: seed-plan availability, named seed-plan list (`plans`), both schedules, and the commodity-stack catalog | None |
| GET | `/api/exchange/market/exchanges` | Discover exchanges (BIGINT ids as strings; access-pointed exchanges first) | None |
| POST | `/api/exchange/market/buyback/probe` | Read-only buyback diagnostics: total, recognized, eligible, above-threshold, unknown-template, and invalid price/stack listing counts (no backup taken) | body: `exchangeId?`, `priceMultiplier?`, `augmentMultiplier?`, `rankedArmorMultiplier?`, `rankedWeaponMultiplier?`, `buybackPercent?`, `buybackPriceBasis?`, `maxBuys?` |
| GET | `/api/exchange/market/buyback/log` | Stored Buyback Sweep Log batches (purchased and skipped listings with reasons). Batches older than 5 days are omitted; the scheduler deletes them from disk at most hourly. | None |
| POST | `/api/exchange/market/buyback/log` | Read-only dry-run classify of player sell listings (eligible first, then skip reasons; capped at 1000 stored rows with leftovers reserved); appends a log batch (no backup taken). Rate-limited. | body: same optional overrides as the probe |
| POST | `/api/exchange/market/buyback/log/clear` | Clear stored Buyback Sweep Log batches. Requires `exchange:market-write`. Rate-limited. | None |
| POST | `/api/exchange/market/buyback/schedule` | Save the buyback schedule (audited, rate-limited) | body (all optional, merged over the saved schedule; may be wrapped as `{ schedule: {...} }`): `enabled?`, `intervalMinutes?` (10-1440, default 30), `exchangeId?` (required before `enabled: true`), `priceMultiplier?` (integer 1-100, default 5), `augmentMultiplier?`, `rankedArmorMultiplier?`, `rankedWeaponMultiplier?` (1-5), `buybackPercent?` (integer 1-500, default 60), `buybackPriceBasis?` (`seeded`\|`average`\|`lowest`, default `seeded`), `maxBuys?` (integer 1-5000, default 500) |
| POST | `/api/exchange/market/seed/schedule` | Save the market reseed schedule (audited, rate-limited) | body (all optional, merged over the saved schedule; may be wrapped as `{ schedule: {...} }`): `enabled?`, `intervalMinutes?` (10-1440, default 15), `exchangeId?` (required before `enabled: true`), `priceMultiplier?` (integer 1-100, default 5), `augmentMultiplier?`, `rankedArmorMultiplier?`, `rankedWeaponMultiplier?` (1-5), `augmentPricing?` (`discounted`\|`original`, default `discounted`), `commodityStacks?` (object of templateId → integer 1-20 for allowlisted commodities; unknown ids ignored) |
| POST | `/api/exchange/market/buyback/run` | Run a buyback sweep now with the saved schedule (probe → backup → sweep) | None |
| POST | `/api/exchange/market/seed/run` | Run a market reseed now with the saved schedule (backup → clear bot listings → seed) | None |
| POST | `/api/exchange/market/seed/clear` | Remove the bot's NPC listings from one exchange without reseeding (probe → backup → clear; no backup when the bot has none). Player listings and pending seller payments are never touched. Requires `exchange:market-write`. Rate-limited. | body: `exchangeId?` (defaults to the saved seed schedule's exchange) |
| POST | `/api/exchange/market/settings` | Save bot-wide Market Bot settings. `safetyBackups: false` skips the pre-write backup for buyback, reseed, and clear runs (scheduled and manual) and requires `confirmation: "DISABLE MARKET BOT BACKUPS"`; re-enabling needs no phrase. `contentPacks` lists the optional content packs to include (default none). `vendorOnlyBuyback: true` lets buyback take vendor-only Polar Cap schematics whose rows are switched on (default off). Current settings are returned as `settings` by `GET /api/exchange/market`, which also lists the packs as `contentPacks` (`id`, `label`, `items`, `enabled`). Requires `exchange:market-write`. Audited, rate-limited. | body: `safetyBackups?` (boolean; omitted keeps the current value), `contentPacks?` (array of known pack ids, currently `1.6.0`; replaces the list, omitted keeps it), `vendorOnlyBuyback?` (boolean; omitted keeps the current value), `confirmation?` (`DISABLE MARKET BOT BACKUPS`, required only when turning backups off) |
| GET | `/api/exchange/market/exchanges` | Discover exchanges (BIGINT ids as strings. access-pointed exchanges first) with the game's `name` and the open `playerListings` | None |
| GET | `/api/exchange/market/instant-buyback` | Instant Buyback settings with display data per item (`displayName`, `icon`, `blocked`, `vendorOnly`, `vendorCap`, `botPrice`), a `revision`, the state of the spending record (`ledger`: `ready`, `missing` or `unavailable`), `paused` (`at`, `reason`), `elsewhere` (`exchangeId`, `listings`: matching listings on an exchange the bot does not watch, or null), today's totals (UTC, null while unknown), the last error, and the last 50 purchases | None |
| GET | `/api/exchange/market/instant-buyback/catalog` | Item picker for Instant Buyback: catalog items players can trade on the Exchange | query: `q?` |
| GET | `/api/exchange/market/instant-buyback/purchases` | Recorded instant purchases, newest first, at most 10,000 (`truncated`) | query: `days?` (1-366, default 7) |
| POST | `/api/exchange/market/instant-buyback` | Replace the Instant Buyback settings (audited, rate-limited). Turning it on takes a safety backup first when Safety Backups are on. Requires `exchange:market-write`. Returns 409 when `revision` is given and no longer current. | body: `enabled`, `exchangeId`, `dailyLimit` (0-999999999999 Solari per UTC day, above 0 while enabled), `hourlyPurchases?` (1-10000, default 100), `items` (up to 500 of `{templateId, qualityLevel? (0-5), price (1-999999999), enabled?}`), `revision?` |
| POST | `/api/exchange/market/instant-buyback/pause` | Stop instant purchases at once, after a purchase that is already running. Requires `exchange:market-write` | None |
| POST | `/api/exchange/market/instant-buyback/resume` | Continue after a pause and restart the hourly purchase count. Requires `exchange:market-write` | None |
| GET | `/api/exchange/market/plans/csv` | Download the selected (or active) seed plan as CSV, with the Items editor's price/listings/enabled edits and added items applied (`enabled` column) | query: `planId?` |
| POST | `/api/exchange/market/plans/csv` | Upload a UTF-8 CSV as the current seeding list: creates or replaces a named custom plan and makes it active. Only the documented seed-plan columns (names and numbers) are accepted; extra columns, SQL/JSON/HTML, formulas, and non-numeric cells are rejected. The bundled plan is never overwritten. Requires `exchange:market-write`. Rate-limited. | multipart: `file` (`.csv`), `name?` (friendly name; required when creating a plan), `planId?` (existing custom plan to replace) |
| POST | `/api/exchange/market/plans/active` | Set the active seed plan used by reseed and buyback | body: `planId` (`bundled` or a custom plan id) |
| POST | `/api/exchange/market/plans/name` | Rename a custom seed plan | body: `planId`, `name` |
| POST | `/api/exchange/market/plans/save-as` | Save a plan (including `bundled`) plus the Items editor's edits as a new named custom plan. Does not change the active plan. Rejects a name already in use. Requires `exchange:market-write`. Rate-limited. | body: `planId`, `name` |
| GET | `/api/exchange/market/items` | Merged, display-ready bot item catalog (bundled plan rows + admin-added new items), annotated with `overridden`/`isNew`/`unsafe`/`content`/`vendorOnly` per row, the plan's own values (`planPrice`, `planListings`, `planEnabled`), `inGamePrice` (what the next reseed would ask), `priceFactor` (in-game price per unit of `price`; null when the price follows the item's schematic), and `playerPrice` (lowest live player price or null), plus `contentPacks` and an editor `revision` | None |
| GET | `/api/exchange/market/items/catalog` | Item picker for "add item": `admin-items.json` filtered to allowed categories and unsafe-id-free | query: `q?`, `category?` |
| POST | `/api/exchange/market/items` | Save per-item overrides/new items/removals in one batch (audited, rate-limited). Requires `exchange:market-write`. | body: `overrides?` (object of templateId → qualityLevel `0`-`5` → `{enabled?, price? (1-999999999), listings? (integer 1-99)}`; an empty patch removes the override), `newItems?` (object of templateId → `{name?, price (1-999999999), listings (integer 1-99), enabled?, qualityLevel? (0-5), stackSize?}`; ids already in the bundled plan are rejected), `removedNewItems?` (array of templateId), `revision?` (from the catalog response; stale revisions return HTTP 409 without saving) |

The three category multipliers (`augmentMultiplier`, `rankedArmorMultiplier`,
`rankedWeaponMultiplier`) accept 1–5 (up to two decimals, default 1 = no change)
and scale prices on top of the base `priceMultiplier` for augments & augment
schematics, ranked (grade 1–5) armor including stillsuits, and ranked weapons
respectively. On the seed schedule they raise the seeded sell prices; on the
buyback schedule they reprice the reconstructed "seeded" price basis. Ready-made
augment item caps also follow the reseed schedule's `augmentPricing`
(`discounted` vs `original`) so `buybackPercent` is a percentage of what the bot
actually lists, even when the two schedules use different augment multipliers.

The seed schedule's `commodityStacks` map overrides how many full stacks of
allowlisted commodities a reseed lists (1–20, default 2). Unknown template ids
are ignored. Units per stack stay at the plan `stack_size`. The catalog of
editable items is returned on `GET /api/exchange/market` as
`commodityStackCatalog` / `commodityStackGroups`.

The `/api/exchange/market/items*` routes are a separate, per-item override layer
on top of the bundled seed plan (`runtime/generated/market-bot/items.json`, never
written back into `market-seed-plan.json`). They are merged in at read time for
both the seed run and the buyback price caps, so a disabled or repriced item
behaves the same in both jobs. New items may only reference a template id already
present in `runtime/data/admin-items.json` (never free text); `buildings`,
`contracts`, and `emotes` categories and any id in the seed plan's
`unsafe_template_ids` are rejected outright. See
[exchange.md](exchange.md#bot-items-catalog-overrides) for the full behavior.

Unlike the board above, these routes **do write the game database** through the
native Market Bot engine (`addonJobs.js` / `addonSeedJob.js`). Reads and the probe
require `exchange:market`; the dry-run log refresh, schedule saves, run-now, and
log clear require `exchange:market-write` (the admin tier's `exchange:*` covers both).
Schedules saved here are marked `source: "console"`, run unattended inside the
console API process, and do not require an addon; the seed plan is the **active**
named plan (the bundled `runtime/data/market-seed-plan.json` until the operator
imports a CSV-backed list and sets it active). `buybackPercent` is an integer
from 1 to 500. Safety Backups cover market sweeps that make changes and activation of Instant Buyback. Individual instant purchases do not trigger a backup. See [exchange.md](exchange.md#market-bot) for behavior
details.

---

## Blueprints

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/blueprints` | List all blueprints | None |
| GET | `/api/blueprints/{blueprintId}/export` | Export single blueprint | `blueprintId` |
| POST | `/api/blueprints/export` | Bulk export blueprints | `ids[]` (array, max 500) |
| POST | `/api/blueprints/import` | Import blueprint file | multipart form: `player_id`, `file` |
| DELETE | `/api/blueprints/{blueprintId}` | Delete blueprint | `blueprintId` |

See [blueprints.md](blueprints.md) for the full import/export design.

---

## Maps & World

### Map Management

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps` | List all maps | `raw?` (`0` omits legacy command output) |
| GET | `/api/map/status` | Get structured status of all maps | `raw?` (`0` omits legacy command output) |
| GET | `/api/maps/mode` | Get map mode (static/dynamic) | `map?` (query param) |
| POST | `/api/maps/mode` | Set map mode | `map`, `mode`, `confirmation: "SET MAP MODE"` |
| POST | `/api/maps/settings` | Save map settings | `map`, `partitionId?`, `mode?`, `memory?`, `modeChanged`, `memoryChanged`, `confirmation: "SAVE MAP SETTINGS"` |
| GET | `/api/maps/runtime-settings` | Get runtime configuration | None |
| POST | `/api/maps/runtime-settings` | Save runtime configuration | `alwaysOnStartupParallelism` |
| POST | `/api/maps/reconcile` | Reconcile map state | `confirmation: "RECONCILE MAPS"` |
| POST | `/api/maps/spawn` | Spawn map server | `target`, `confirmation: "SPAWN MAP"` |
| POST | `/api/maps/despawn` | Despawn map server | `target`, `confirmation: "DESPAWN MAP"` |
| POST | `/api/maps/respawn` | Restart a map with no managed service (despawn then respawn its partition) | `target`, `confirmation: "RESTART MAP"` |

### Structured Map Status

`GET /api/map/status` returns `schemaVersion`, `ok`, and a `data` object with these integration-ready fields:

- `data.maps`: map configuration rows with `map`, `mode`, numeric `partitions`, and numeric `assigned` values.
- `data.partitions`: partition rows with numeric IDs and ports, nullable booleans for `ready` and `alive`, and a derived `status`.
- `data.readiness`: overall readiness plus a `checks` array of `{ section, status, label }` objects.
- `data.autoscaler`: the Autoscaler state, container name, and container status.

The existing `maps`, `services`, `readiness`, and `autoscaler` command result objects remain available for backward compatibility. Each contains its raw `stdout`, `stderr`, and `exitCode`; new integrations should consume `data` instead and use `?raw=0` for a smaller response. `GET /api/maps` follows the same contract: typed map rows are available under `data.maps`, while its legacy command fields remain present unless `?raw=0` is supplied.

### Memory Management

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps/memory` | Get memory status | None |
| POST | `/api/maps/memory` | Set/unset map memory | `map`, `memory`, `action`, `confirmation` |
| GET | `/api/maps/memory/balancer` | Get memory balancer state | None |
| POST | `/api/maps/memory/balancer` | Enable/disable memory balancer | `enabled` |
| GET | `/api/maps/memory/swap` | Get memory swap status | None |
| POST | `/api/maps/memory/swap` | Enable/disable memory swap | `enabled`, `perServerGiB?`, `poolGiB?`, `swappiness?` (0-100, default 10), `confirmation` |
| GET | `/api/maps/memory/live` | Get live per-map RAM usage and, when enabled/supported, current swap usage and allowance | None |

### Autoscaler

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps/autoscaler` | Get autoscaler status | None |
| POST | `/api/maps/autoscaler` | Autoscaler action | `action`, `confirmation: "AUTOSCALER CHANGE"` |

### Spicefields & Trade

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps/spicefields` | List spicefields | None |
| PATCH | `/api/maps/spicefields/{typeId}` | Update spicefield config | `max_globally_active`, `max_globally_primed`, `is_spawning_active`, `global_spawn_weight` |
| GET | `/api/maps/choam-terminals` | Get CHOAM terminal overview | None |
| POST | `/api/maps/choam-terminals` | Install CHOAM terminals | `tradeCenterKey` |
| DELETE | `/api/maps/choam-terminals` | Remove CHOAM terminals | `tradeCenterKey` |
| GET | `/api/maps/choam-terminals/capture` | Preview where a terminal would sit if placed at a character's position (saves nothing). Polled — see below | `tradeCenterKey`, `playerId`, and on follow-up polls `afterSerial`, `afterX`, `afterY`, `afterZ`, `afterYaw` (query params) |
| POST | `/api/maps/choam-terminals/position` | Save a custom terminal position for a trade post | `tradeCenterKey`, `x`, `y`, `z`, `yaw`, `sourcePlayerId?`, `applyNow?` |
| DELETE | `/api/maps/choam-terminals/position` | Clear a custom position and fall back to the shipped default | `tradeCenterKey` |

A custom position is bounded to its trade post: `CHOAM_POSITION_RADIUS_UU` (default 5000 uu / 50 m)
horizontally and `CHOAM_POSITION_VERTICAL_UU` (default 2000 uu) vertically, measured from the
shipped default rather than from any previously saved override. Saving only changes what the next
install writes — an already-installed terminal must be removed and reinstalled to move.

`capture` derives the placement from a standing character: the terminal root sits 15 uu below the
character's `z` (the Blueprint's mesh-component offset; a pawn's stored `z` is at ground level),
and the terminal's yaw is the character's facing minus 90° (the console mesh fronts on local +Y
while a pawn faces local +X). It requires `players:read`, not `maps:read`, because it returns a
live player position.

**`capture` is polled, not awaited.** `dune.actors` lags live movement, and repeated reads inside
that lag return identical *stale* values — so a position that has stopped changing is not
necessarily current. Freshness is established from `dune.actors.serial`, a periodic row heartbeat
(~60 s) that rewrites the row with the live position even when the character has not moved. The
first call returns `{ ready: false, serial }`; the client passes that `serial` and position back as
`afterSerial`/`afterX`/`afterY`/`afterZ`/`afterYaw` and keeps polling. Once `serial` advances the
row is current by construction: if the position it wrote matches the baseline the response is
`ready` (the character held still across the write), otherwise `state: "moving"` and the caller
re-baselines. Expect up to ~2 minutes.

`applyNow: true` on a save also moves any already-installed terminals for that post, removing and
reinstalling them **in a single transaction** so a failed install cannot leave the post with no
terminal. Without it the save only changes what the next install writes, and the response carries
`reinstallRequired: true`. A restart of that terminal's map is still required for either to appear in-game.

### Combat & User Settings

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps/combat-state` | Get combat state by partition | `map` (query param) |
| GET | `/api/maps/user-settings/schema` | Get user settings schema | None |
| GET | `/api/maps/user-settings/restart-pending` | Check if a Landsraad-field restart is pending | None |
| GET | `/api/maps/user-settings/deferred-pending` | Check if a "Restart later" deferred save is pending (any UserEngine/UserGame save) | None |
| GET | `/api/maps/user-settings/values` | Get settings values | `scope`, `map?`, `partitionId?` |
| GET | `/api/maps/user-settings/raw` | Get raw settings file | `kind`, `map?`, `partitionId?` |
| POST | `/api/maps/user-settings/save` | Save user settings | `scope`, `map?`, `partitionId?`, `values`, `restart?`, `deferRestart?` |
| POST | `/api/maps/user-settings/reset` | Reset to defaults | `scope`, `map?`, `partitionId?`, `confirmation: "RESTORE MAP DEFAULTS"`, `deferRestart?` |
| POST | `/api/maps/user-settings/raw` | Save raw settings | `scope`, `map?`, `partitionId?`, `content`, `deferRestart?` |
| POST | `/api/maps/user-settings/materialize` | Refresh settings | `confirmation: "REFRESH MAP SETTINGS"` |

### Engine & Game Settings

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/maps/userengine` | Get UserEngine configuration | None |
| GET | `/api/maps/usergame` | Get UserGame configuration | `map?`, `partitionId?` |

### Sietches & Deep Desert

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/sietches` | List sietches | None |
| GET | `/api/sietches/dimensions` | Get sietch dimensions | `map?`, `ids?` |
| POST | `/api/sietches/update` | Update sietch config | Various options (set-max, set-active, set-display, etc.) |
| GET | `/api/deepdesert` | Get Deep Desert status | None |
| POST | `/api/deepdesert/update` | Update Deep Desert | `action`, `confirmation: "UPDATE DEEP DESERT"` |

---

## Live Map

See [live-map.md](live-map.md) for how the panel uses these endpoints --
partition display-name resolution, the spice/POI data model, the
Layers legend's default-settings mechanism, and what `coriolisLayout`
drives: the WebGL renderer that draws the Deep Desert's own cartography
meshes, and the conditions under which it falls back to the flat image.

Coordinate-bearing Deep Desert marker rows include a `sector` field such as
`"F6"`. It is `null` when a coordinate lies outside the A1–I9 grid. This applies
to the combined marker response and the dedicated player, base, storage, spice,
and POI responses, so announcement tools and bots do not need to duplicate the
coordinate conversion.

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/map/capabilities` | Get map feature capabilities | None |
| GET | `/api/map/markers` | Get map markers & configuration (actors, merged with spice/POI rows; response also includes `coriolisSeed`, `coriolisNextCycleAt`, `coriolisSeedStaleSince`, and `coriolisLayout`) | `map?`, `partitionId?`, `static?` (`0` omits static archive/POI rows for lightweight live refreshes) |
| GET | `/api/map/spice` | Get spice/flour-sand layers (static pool, active blows, flour sand) for a map/partition | `map?`, `partitionId?` (query params) |
| GET | `/api/map/shipwrecks` | Read active Hagga Basin wrecks for a ready sietch with `maps:read`. Returns `status` (`ready`, `unsupported` or `unavailable`) and `rows` of `shipwreck_active` markers. Only `ready` with empty rows means zero wrecks. | `partitionId` (required) |
| GET | `/api/map/poi` | Get registry-driven POI layers (ore, scrap, flora, poi, house_representative, trainer, fortress, hazard, enemy) for a map | `map?` (query param) |
| POST | `/api/map/teleport-player` | Teleport a player to coordinates in the player's current ready partition; this never starts a dynamic map or crosses partitions | `playerId`, `x`, `y`, `z`, `yaw?`, `partitionId?`, `online?` |
| GET | `/api/map/partitions` | List live-map partitions, including `alive` and `ready` runtime state for stopped dynamic maps | None |
| GET | `/api/map/players` | Get player positions | `map?` (query param) |
| GET | `/api/map/bases` | Get base locations | `map?` (query param) |
| GET | `/api/map/storage` | Get storage locations | `map?` (query param) |
| GET | `/api/map/services` | Get service locations | `map?` (query param) |

---

## Database

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/database/status` | Database status | None |
| GET | `/api/database/schemas` | List database schemas | None |
| GET | `/api/database/tables` | List tables in schema | `schema?` (default: "dune") |
| GET | `/api/database/tables/{schema}/{table}/columns` | Get column information | `schema`, `table` |
| GET | `/api/database/tables/{schema}/{table}/preview` | Preview table data | `schema`, `table`, `limit?`, `offset?`, `filter?` |
| GET | `/api/database/tables/{schema}/{table}/count` | Get row count | `schema`, `table`, `filter?` |
| PATCH | `/api/database/tables/{schema}/{table}/row` | Update table row | `rowId`, `values` (object) |
| GET | `/api/database/search` | Search database | `q` or `term` (query param) |
| POST | `/api/database/query` | Run a query. Returns `409` if another write is in progress in this Console process. | `query` (read or write) — see note below |
| POST | `/api/database/export` | Export query results | `query` (read-only SELECT/WITH/SHOW/EXPLAIN) |
| POST | `/api/database/password` | Change database password | `password` |
| GET | `/api/database/table/{table}` | Preview table | `table`, `limit?`, `offset?` |

Only one SQL write can run in each Console process, including its pre-write backup. A second simultaneous write receives HTTP 409.

**`/api/database/query` authorizes on the SQL, not just the route.** The route
resolves to `database:query`, which covers read-only SQL (`SELECT`, `WITH`,
`SHOW`, `EXPLAIN`). SQL the classifier reads as a write additionally requires
`database:execute`, checked inside the handler once the body is parsed; a caller
without it gets `403` before the rate-limit tick and before the pre-write backup.

**The permission is not the enforcement.** `database:execute` is selected by a
classifier that a mutating `select dune.<fn>(...)` passes — so a write can be
routed down the read path. That path executes inside a `set transaction read
only` transaction, and Postgres refuses the write whatever the classifier
concluded. The transaction is the guarantee; the action decides which path is
taken and whether a backup is made.

The default `admin` policy grants `database:query` and denies `database:execute`;
`owner` holds both. Use `/api/database/export` for read-only result export.

A body with nothing to execute — empty, whitespace, `;`, or entirely
commented-out SQL — returns `400` first. Such input does not start with a read
keyword, so without that check it classifies as a write and triggers a full
pre-write backup before the query is rejected.

---

## Admin Tools

### Item & Vehicle Catalogs

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/admin/items/catalog` | Item catalog with search | `q?`, `limit?` |
| GET | `/api/admin/items/search` | Search items | `q` (query param) |
| GET | `/api/admin/items` | List items by category | `category?` (query param) |
| GET | `/api/admin/vehicles/structured` | Get structured vehicle list | None |
| GET | `/api/admin/vehicles` | List or search vehicles | `q?` (query param) |
| GET | `/api/admin/skill-modules` | List or search skill modules | `q?` (query param) |

### History & Settings

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/admin/history` | Get admin command history | None |
| POST | `/api/admin/history/clear` | Clear admin history | `scope?` ("all" or "admin-tools") |
| GET | `/api/admin/character-transfer-settings` | Get character transfer settings | None |
| POST | `/api/admin/character-transfer-settings` | Save/restore character transfer settings | `settings?` or `restoreDefaults: true` |

Transfer settings are persisted and applied through Director's live settings
interface without restarting services. POST returns `200` with `applied: true`
after verifying the effective settings; it does not create a restart task.
If persistence succeeds but live application cannot be confirmed, POST returns
`503` explaining that settings remain saved. GET includes `applied`: `true`
when confirmed, `false` when values differ, or `null` when Director cannot be
checked.
| GET | `/api/admin/message-of-the-day` | Get MOTD settings | None |
| POST | `/api/admin/message-of-the-day` | Save/restore MOTD | `settings?` or `restoreDefaults: true` |
| GET | `/api/admin/player-announcements` | Get announcement settings | None |
| POST | `/api/admin/player-announcements` | Save/restore announcements | `settings?` or `restoreDefaults: true` |

### Landsraad

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/admin/landsraad` | Get Landsraad overview | None |
| GET | `/api/admin/landsraad/milestone-preset` | Get milestone preset | None |
| POST | `/api/admin/landsraad/milestone-preset` | Save milestone preset | `enabled`, `goalAmount`, `thresholds[]` |
| POST | `/api/admin/landsraad/task-goal` | Update task goal | `taskId`, `goalAmount` |
| POST | `/api/admin/landsraad/term-task-goals` | Update term task goals | `termId`, `goalAmount` |
| POST | `/api/admin/landsraad/reward-tier` | Update reward tier | `rowLocator`, `taskId`, `threshold`, `newThreshold`, `templateId`, `amount` |
| POST | `/api/admin/landsraad/player-contribution` | Set player contribution | `playerId`, `taskId`, `amount` |

### Broadcasts & Messages

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| POST | `/api/admin/broadcast` | Broadcast message to all | `title`, `body`, `durationSec` |
| POST | `/api/admin/map-chat` | Send map chat message | `mapName`, `dimension`, `body` |
| POST | `/api/admin/broadcast-shutdown` | Broadcast shutdown notice | `shutdownType`, `delayMinutes`, `confirmation: "SHUTDOWN BROADCAST"` |

---

## Care Package System

Manual grants resolve the supplied player ID against the roster. Verify the resolved character before confirming.

Automatic scans return skipped-player results without adding routine skips to grant history. When history reaches 8 MiB, background maintenance compacts it to the latest 500 non-skip records within a 4 MiB budget. Existing oversized files are streamed rather than loaded into memory in full. Older display records are removed, not rotated into additional archives.

Successful and partially delivered grants are preserved as compact eligibility receipts independently of display history. These receipts and first-online claims are included in self-update backups; history cleanup does not reset eligibility or authorize duplicate rewards.

The Console checks backpack slots and volume before sending each Care Package item to the game. It reserves space for earlier commands until matching quantity increases appear in the backpack. Database items keep their transaction checks and account for pending commands. The live check is best effort. The game may have newer inventory data, and simultaneous changes to the same item can be indistinguishable from delivery. If the backpack cannot be read, live commands can still proceed.

An item that does not fit has its own failed result. Other items and XP can still be delivered. If capacity blocks every item before any delivery attempt, the player receives no welcome whisper and automatic scans can try again. Once any content succeeds the first-online claim is kept. **Retrying a partial package can duplicate delivered items.** Give only the missing items separately.

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/care-package/capabilities` | Get care package capabilities | None |
| GET | `/api/care-package/config` | Get care package configuration | None |
| POST | `/api/care-package/config` | Save care package config | Config object + `confirmation: "SAVE CARE PACKAGE"` |
| GET | `/api/care-package/grants` | Get grant history | `limit?` |
| GET | `/api/care-package/history` | Get grant history (alias) | `limit?` |
| POST | `/api/care-package/history/clear` | Clear grant history | `confirmation: "CLEAR GRANT HISTORY"` |
| GET | `/api/care-package/eligible` | Get eligible players | `ruleId?`, `onlyEligible?` |
| POST | `/api/care-package/grant-eligible` | Grant to eligible players | `confirmation` |
| POST | `/api/care-package/run` | Run care package scan | `confirmation: "RUN CARE PACKAGE SCAN"` |
| POST | `/api/care-package/grant/{playerId}` | Grant to specific player | `playerId`, `confirmation`, `kitId?` |
| POST | `/api/care-package/retry/{grantId}` | Retry failed grant | `grantId`, `confirmation` |
| POST | `/api/care-package/enable` | Enable care package | `confirmation: "ENABLE CARE PACKAGE"` |
| POST | `/api/care-package/disable` | Disable care package | `confirmation: "DISABLE CARE PACKAGE"` |

---

## Addons

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/addons/community` | Get community addon catalog | None |
| GET | `/api/addons/installed` | Get installed addons | None |
| POST | `/api/addons/community/install` | Install community addon | `id`, `approvedPermissions[]` |
| POST | `/api/addons/community/update` | Update community addon | `id`, `approvedPermissions[]` |
| POST | `/api/addons/installed/{id}/enable` | Enable addon | `id` |
| POST | `/api/addons/installed/{id}/disable` | Disable addon | `id` |
| DELETE | `/api/addons/installed/{id}` | Remove addon | `id` |
| POST | `/api/addons/installed/{id}/bridge` | Addon bridge API | `id`, `action`, payload varies |
| GET | `/api/addons/installed/{id}/content/{path}` | Get addon content file | `id`, `path` |

### Player Identity Bridge

`players.identity.list` requires an approved `players:read` addon permission. It returns the minimal player identity data needed to correlate addon events: `name`, `actorId`, `controllerId`, `accountId`, `funcomId`, `flsId`, `platformId`, `platformName`, `status`, and `map`. Addons do not need direct access to the Console player REST endpoints.

### Addon Runtime Bridge

`players.summary.list` and `players.progression.get` provide typed player and
supported progression data under `players:read`. `addon.storage.*` provides
versioned addon-scoped JSON storage under `files:addon-data`.
`rewards.deliver`, `rewards.status`, and `rewards.list` provide persistent,
idempotent reward delivery under `rewards:grant`. `players.message.*` provides
queued private messages under `players:message`. See
[Addon Runtime API](../addons/addon-runtime-api.md) for payloads and delivery
semantics.

### Hardware Status Bridge

`server.hardware.status` requires approved `server:status` addon permission and returns the core-owned hardware snapshot documented in [Addon Hardware Status Bridge](../addons/hardware-status.md). Addon packages are never permitted to execute their own telemetry scripts.

---

## Logs & Monitoring

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/logs/services` | List available services | None |
| GET | `/api/logs/{service}` | Get service logs | `service` |
| GET | `/api/logs/{service}/stream` | Stream service logs (SSE) | `service` |
| GET | `/api/logs/{service}/download` | Download service logs | `service` |

---

## Server Activity

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/server-activity` | Read a saved arrival comparison. Requires an owner or admin browser session with `admin:activity:read` and `players:read`. | `view=arrival` and `id` (snapshot ID) |

## Settings & Public Directory

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/settings/webhooks` | Read notification settings, limits and last delivery status. Requires `settings:read`. Saved URLs and secrets are omitted. | None |
| POST | `/api/settings/webhooks` | Replace webhook settings. Requires `settings:write`. A destination can opt into `dailyReport` and set `dailyReportTime` and `dailyReportTimezone`. | `updateCheckMinutes`, `webhooks` |
| POST | `/api/settings/webhooks/test` | Send a test to a saved destination. Requires `settings:write`. | `id` |
| POST | `/api/settings/admin-password` | Change admin password | `currentPassword`, `newPassword` |
| POST | `/api/settings/web-port` | Change web console port | `port` (number 1-65535) |
| POST | `/api/settings/server-startup` | Save whether the Battlegroup starts automatically after host boot; does not immediately start or stop it | `autoStartBattlegroup` (boolean) |
| GET | `/api/settings/experimental-tanks` | Read experimental tank state and compatibility | None |
| POST | `/api/settings/experimental-tanks` | Start a task enabling or disabling the supported Hagga tank patch | `enabled` (boolean), `confirmRestart: true` |
| POST | `/api/settings` | Write config | Config object |
| GET | `/api/settings` | Get setup state | None |
| GET | `/api/public-directory/status` | Get public directory status | None |
| POST | `/api/settings/public-directory` | Save public directory and anonymous-count settings | `enabled?`, `anonymousCountEnabled?`, `discordInvite?` |
| POST | `/api/settings/public-directory/claim` | Claim server listing | `code` |

Settings routes require the appropriate browser-session permissions. Scoped API keys cannot use the Settings namespace. Experimental Tank changes restart affected running Hagga Sietches. Disabling restores the original images and can remove existing Tanks. For version-specific game update behavior, see [Regis Tanks](../../how-to/regis-tanks.md).

---

## Languages and Translation Suggestions

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/i18n/languages` | Public read-only language catalog and coverage | None |
| GET | `/api/i18n/translations` | Public read-only dictionary of reviewed phrases | `lang?` (defaults to `EN`) |
| POST | `/api/i18n/suggestions` | Submit a correction for project review; returns `201` with a tracking receipt | `lang`, `source`, `translation`, `credit?` |

The public dictionary endpoints never trigger external translation-provider
work or mutate local data. Suggestions require the supported browser session,
CSRF, and permission checks; scoped API keys cannot submit them. Invalid
corrections return `400`; an upstream submission failure returns `502`.
Acceptance is separate from distribution in a later project update. See
[Languages and Translation Corrections](../../console/languages.md).

Advanced provider/settings and enrolled peer-sync routes remain separate from
the normal language picker; they are not needed to select a bundled language
or propose a correction.

## Realtime Data

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/realtime/healthz` | Health of the configured position agent | None |
| GET | `/api/realtime/objects` | Filtered position snapshot | None |
| GET | `/api/realtime/stream` | Server-sent position events | None |

These routes require `realtime:read`. Player positions additionally require
`players:read`; a Realtime Data grant alone does not disclose them. The open
stream rechecks authorization, so revoking a key or removing a scope affects
an existing connection. If the configured agent is unavailable, the Console
returns an availability error rather than treating an empty result as live
data. Enabling the API scope does not install the companion agent.

## IAM Policies


Per-tier Allow/Deny documents for the action catalog. Architecture and evaluation order: [../console-iam.md](../console-iam.md).

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/settings/iam/policies` | Active policy store, plus `actions`: the full sorted catalog of valid action names | None |
| PUT | `/api/settings/iam/policy` | Validate and atomically save the complete policy store | Policy store object (every tier) |
| POST | `/api/settings/iam/policy/test` | Evaluate one action for one tier without changing policy | `action`, `tier` |

`PUT` refuses two kinds of bad action name, each with its own `400` payload:

- **`unknownActions`** — the name matches nothing in the catalog. The test is
  whether a pattern matches at least one catalogued action, so wildcards remain
  legal (`players:*`, `bases:delete-*`) while near-misses that match nothing
  (`player:*`, `players:reset-*`) are rejected. This matters because the failure
  is asymmetric: a misspelled action in an `Allow` grants nothing, but in a
  `Deny` it withholds nothing while reading exactly like a restriction.
- **`deprecatedActions`** — the name is one the catalog used to have
  (`players:mutate`, `guilds:mutate`, `blueprints:mutate`, `addons:mutate`). Each
  entry carries `successors`, so the edit is mechanical. These still evaluate
  with their original meaning, so a stored policy keeps working; only saving is
  refused. See [../console-iam.md](../console-iam.md#upgrading-a-policy-that-names-a-removed-action).

`POST .../test` returns `known` alongside `allowed`. A misspelled action answers
`allowed: false`, which reads as a working `Deny`; `known: false` is what separates a
real denial from a typo.

---

## API Keys

API keys are named, revocable access keys Review [item creation and vehicle spawning permissions](api-keys.md#who-can-create-items-and-vehicles) before granting Read+Write on Players or Bases.

| Method | Route | Description | Parameters |
|--------|-------|-------------|------------|
| GET | `/api/settings/api-keys` | List API keys, without any secret or hash | None |
| GET | `/api/settings/api-keys/catalog` | List the namespaces a key can be scoped to, and whether each supports writes | None |
| POST | `/api/settings/api-keys` | Create a key. Returns the full key once, in `secret` | `name`, `scopes?` (map of namespace to `"read"` \| `"write"`), `expiresAt?` (ISO date or null), `rateLimitPerMinute?` (1-10000, default 60) |
| PUT | `/api/settings/api-keys/{id}` | Update a key. `scopes` replaces wholesale | `id`, `name?`, `scopes?`, `enabled?`, `expiresAt?`, `rateLimitPerMinute?` |
| DELETE | `/api/settings/api-keys/{id}` | Revoke a key permanently | `id` |

These five routes map to `settings:read` and `settings:write`, and the `settings` namespace is permanently denied to API keys — so a key can never list, create, or revoke keys, including itself. Key management is a browser-session operation only.

`POST` returns `{ key, secret }`. `secret` is the only time the full key exists outside the server; only its SHA-256 hash is stored, so a lost key must be revoked and replaced rather than recovered.

A key omitting `scopes` is created with no access at all. Unrecognised namespaces, unrecognised levels, and the permanently denied `settings`, `database` and `setup` namespaces are dropped rather than coerced — nothing falls back to `"read"`. A `"write"` level on `updates` or `addons`, whose writes are denied to keys, is stored as `"read"`.

Invalid input to the create and update routes — a blank or over-long name, or an expiry that is not a future date string — returns `400` with the reason.

Requests authenticated by a key return `401` when the credential is invalid, disabled or expired, `403` when the key's scopes do not cover the route's action, and `429` with a `retry-after` header when the key exceeds its per-minute limit. A request carrying no `Authorization` header is unaffected and uses the browser session as before.

---

## Discord Adapter (Experimental)

All Discord adapter endpoints require bearer token authentication (`DUNE_DISCORD_ADAPTER_TOKEN`) and support role-based capability checks. The adapter is disabled by default; enable with `DUNE_DISCORD_ADAPTER_ENABLED=true`.

See [../integrations/discord-integration/README.md](../integrations/discord-integration/README.md) for setup and configuration, or [../integrations/discord-control-bot/api-adapter-contract.md](../integrations/discord-control-bot/api-adapter-contract.md) for the full adapter contract.

### Health & Status

| Method | Route | Description | Capability |
|--------|-------|-------------|-----------|
| GET | `/api/integrations/discord/health` | Adapter health status | None |
| GET | `/api/integrations/discord/status` | Server status | `status:read` |
| GET | `/api/integrations/discord/readiness` | Service readiness | `readiness:read` |
| GET | `/api/integrations/discord/services` | Services list | `services:read` |
| GET | `/api/integrations/discord/population` | Player population | `population:read` |
| GET | `/api/integrations/discord/version` | Adapter version | None |
| GET | `/api/integrations/discord/servers` | Servers list | None |
| GET | `/api/integrations/discord/ports` | Ports list | None |
| GET | `/api/integrations/discord/catalog` | Command catalog (names/descriptions/capabilities/min tiers for every live route below, machine-readable) | None -- bearer token only, same as `/health`. Deliberately no per-capability check: this is read-only metadata about route/command shape, not game or player data (see `commandCatalog.js`). |

### Logs & Monitoring

| Method | Route | Description | Capability |
|--------|-------|-------------|-----------|
| GET | `/api/integrations/discord/logs` | Service logs | `logs:read` |
| GET | `/api/integrations/discord/ops/activity` | Ops activity | `ops:read` |
| GET | `/api/integrations/discord/ops/combat` | Ops combat stats | `ops:read` |
| GET | `/api/integrations/discord/ops/resources` | Ops resources | `ops:read` |
| GET | `/api/integrations/discord/ops/economy` | Ops economy | `ops:read` |

### World State (Planned)

| Method | Route | Description | Capability |
|--------|-------|-------------|-----------|
| GET | `/api/integrations/discord/map-state` | Map state | `map-state:read` |
| POST | `/api/integrations/discord/maintenance` | Maintenance mode | `maintenance:write` |
| GET | `/api/integrations/discord/backups/list` | Backup list | `backups:read` |
| POST | `/api/integrations/discord/broadcast` | Send broadcast | `broadcast:write` |
| POST | `/api/integrations/discord/announcements` | Send announcements | `announcements:write` |

### Inventory & Players

| Method | Route | Description | Capability |
|--------|-------|-------------|------------|
| POST | `/api/integrations/discord/players/link` | Link Discord to player | `player-link:write` |
| POST | `/api/integrations/discord/players/link/verify` | Verify player link | `player-link:write` |
| POST | `/api/integrations/discord/players/unlink` | Unlink Discord from player | `player-link:write` |
| GET | `/api/integrations/discord/players/me` | Get current player | `inventory:read` |
| GET | `/api/integrations/discord/players/inventory` | Get player inventory | `inventory:read` |
| GET | `/api/integrations/discord/players/storage` | Get player storage | `inventory:read` |
| GET | `/api/integrations/discord/players/find` | Find player | `players:read` |
| GET | `/api/integrations/discord/players/inventory-search` | Search inventory | `inventory:read` |

### Guilds & Data

| Method | Route | Description | Capability |
|--------|-------|-------------|------------|
| GET | `/api/integrations/discord/guilds/storage` | Get guild storage | `guilds:read` |
| GET | `/api/integrations/discord/guilds/find` | Find guild | `guilds:read` |
| POST | `/api/integrations/discord/db` | Database query (planned) | `database:read` / `database:write` |

---

## Implementation Details

### Rate Limiting
- Most mutation endpoints are rate-limited per user session and IP address
- Limits are typically 20 requests/minute per session+IP combination
- Exceeding limits returns `429 Too Many Requests`

### Confirmation Phrases
Destructive/dangerous operations require exact confirmation phrases in the request body:
- Examples: `"DELETE ITEM"`, `"SAVE ITEM"`, `"SET MAP MODE"`, `"CLEAN INVENTORY"`
- This is independent of any client-side dialog and provides server-side protection
- All required confirmations are listed in the endpoint tables above

### Error Responses
Failed requests return error objects:
```json
{
  "error": "...",
  "reason": "...",
  "details": { ... }
}
```

### Pagination
List endpoints with paginated results use these query parameters:
- `q` — search query (optional)
- `page` — page number (default: 0)
- `pageSize` — results per page (default: 20)
- `sortColumn` — column to sort by
- `sortDirection` — "asc" or "desc"

Results include:
- `totalCount` — filtered result count
- `totalXxx` — unfiltered total (e.g., `totalPlayers`, `totalBases`)

### Task Tracking
Long-running operations return task objects:
```json
{
  "task": {
    "id": "task-uuid",
    "type": "...",
    "operation": "...",
    "status": "running|completed|failed",
    ...
  }
}
```

Poll status with `GET /api/setup/tasks/{id}` or stream with `GET /api/setup/tasks/{id}/stream` (Server-Sent Events).

### Database Mutations
- Read-only: queries starting with `SELECT`, `WITH`, `SHOW`, `EXPLAIN`
- Write-capable: `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`
- Write operations do not create automatic backups; responses always report `backupCreated: false`. Take a manual backup first if you want a rollback point before a destructive query.

### Authentication
- All endpoints except `/api/health`, `/api/auth/login`, and `/api/auth/state` require:
  - Session cookie: `asc_session`
  - CSRF token header: `x-csrf-token`
- Obtain CSRF token from `GET /api/auth/state`

### Discord Adapter Auth
- The Console trusts the Discord user and roles supplied by the token holder. Keep this credential on the bot backend and follow the [actor verification requirements](../integrations/discord-control-bot/api-adapter-contract.md#required-actor-context).
- Send the configured adapter value in the header `Authorization: Bearer <DUNE_DISCORD_ADAPTER_TOKEN>`.
- The Console checks `DUNE_DISCORD_ADAPTER_TOKEN` first, then the token file specified by `DUNE_DISCORD_ADAPTER_TOKEN_FILE` or `DUNE_BOT_API_TOKEN_FILE`. The [stock Compose setup](../integrations/discord-integration/README.md) forwards the direct token and `DUNE_BOT_API_TOKEN_FILE`.
- Enforces role-based capabilities per actor; game-data writes are disabled, and the only writes are `players/link`, `players/link/verify`, `players/unlink` (adapter-local) and `broadcast` (needs `DUNE_DISCORD_WRITES_ENABLED`, not forwarded by the stock compose file)

---

## Notes

- **Last generated:** 2026-07-29
- **Source:** Comprehensive scan of `console/api/src/server.js`, Discord adapter routes, and frontend API clients
- **Status:** This reference covers all currently implemented endpoints. Some Discord adapter endpoints are marked "Planned" and return stubs.
