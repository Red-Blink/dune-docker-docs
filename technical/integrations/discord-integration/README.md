# Discord Adapter — Setup and Configuration

**Status:** Current | **Last Updated:** December 2026

> **Which Discord docs do I want?** This folder (`discord-integration/`) is the
> **operator-facing** set — start here if you are setting up Discord on your server.
> The sibling folder [`discord-control-bot/`](../discord-control-bot/setup-guide.md) is
> the **internal** set: the adapter contract, command surface, and bot-side reference.
> The two overlap; where they disagree, this folder is the newer one.

The Dune Docker Console includes a built-in Discord adapter that lets you
connect a companion Discord bot for server monitoring and management.

## What the Adapter Does

The adapter exposes a set of API routes that a Discord bot (or any bearer-token
authenticated client) can call to get server status and data. It is:

- **Disabled by default** — must be explicitly enabled
- **Read-only** — all routes provide data, none modify the server
- **Bearer-token protected** — every request requires a shared secret token
- **Role-gated** — you can restrict which Discord roles can access which data

## Who can act through the adapter?

The adapter token authenticates the calling service. On routes that require a Discord
user, the Console trusts the user and role IDs the service sends. It checks those
roles against your configured IDs without asking Discord to confirm membership.
Anyone with the token can supply those IDs and claim a matching role.

- Keep the token on the Console and trusted bot backend. Use a separate secret for
  each installation. Keep it out of browser code, chat, logs and support bundles.
- Map only the Discord roles you intend to authorize. Use distinct role IDs for each tier.
  The highest matching tier wins. A read-only monitoring setup can leave the
  Admin and Owner mappings empty.
- If the token leaks, replace it on both ends and reload the services that read it.
  Changing the Console password does not rotate this token.

## Quick Enable (3 Steps)

### 1. Add Environment Variables

Add these to the console's `docker-compose.web.yml`:

```bash
DUNE_DISCORD_ADAPTER_ENABLED=true
DUNE_BOT_API_TOKEN_FILE=/repo/runtime/secrets/bot-api-token.txt
DISCORD_OBSERVER_ROLE_IDS=observer-role-id
DISCORD_MODERATOR_ROLE_IDS=
DISCORD_ADMIN_ROLE_IDS=
DISCORD_OWNER_ROLE_IDS=
```

This example gives the monitoring role Observer access. Replace `observer-role-id`
with your server's role ID. If you already use the adapter, review your existing
role mappings before changing them.

The stock Compose file forwards both `DUNE_BOT_API_TOKEN_FILE` and
`DUNE_DISCORD_ADAPTER_TOKEN`. A nonempty direct token takes precedence over the file.

### 2. Create the Token File

For a new installation, run this from the project root with OpenSSL installed.
The command creates a private file and refuses to overwrite an existing token.

```bash
mkdir -p runtime/secrets
(umask 077 && set -C && openssl rand -hex 32 > runtime/secrets/bot-api-token.txt)
```

Provide the same token to the bot through its secret configuration. Keep it
separate from the bot's Discord login token.

### 3. Rebuild the Console

```bash
docker compose -f docker-compose.web.yml up -d --build redblink-dune-docker-console
```

## Verify It's Working

For the file-based setup above, check the adapter on the Console host.

```bash
printf 'Authorization: Bearer %s\n' "$(cat runtime/secrets/bot-api-token.txt)" | curl -fsS -H @- http://localhost:8088/api/integrations/discord/health
```

Expected response:
```json
{
  "ok": true,
  "enabled": true,
  "readOnly": true,
  "writesEnabled": false,
  "routes": ["/api/integrations/discord/health", ...]
}
```

## Routes

| Route | Method | Description | Access |
|-------|--------|-------------|--------|
| `/api/integrations/discord/health` | GET | Adapter health and route listing | Public |
| `/api/integrations/discord/status` | POST | Server status with maps, containers, listeners | Observer |
| `/api/integrations/discord/readiness` | POST | Readiness checks (containers, ports, DB) | Observer |
| `/api/integrations/discord/services` | POST | Service container state | Observer |
| `/api/integrations/discord/population` | POST | Player count (aggregate only) | Observer |
| `/api/integrations/discord/version` | GET | Dune stack version | Observer |
| `/api/integrations/discord/servers` | POST | Game server partitions | Observer |
| `/api/integrations/discord/ports` | POST | Network port status | Observer |
| `/api/integrations/discord/db` | POST | Database health | Observer |

## RBAC Configuration

The adapter supports tiered role-based access. Configure these env vars:

| Variable | Description |
|----------|-------------|
| `DISCORD_OBSERVER_ROLE_IDS` | Can access all read-only routes |
| `DISCORD_ADMIN_ROLE_IDS` | Can access diagnostic mode on status/readiness |
| `DISCORD_MODERATOR_ROLE_IDS` | Can access population and map data |

Role IDs are comma-separated Discord role IDs (18-digit numbers). These must
match the roles configured on the Discord bot side.

## Security

- **Adapter is disabled by default** — no routes exposed until enabled
- **Bearer token required** — every request must include `Authorization: Bearer <token>`
- **Token comparison** — uses a timing-safe comparison for equal-length tokens
- **Output sanitization** — removes internal IPs, credentials, connection strings
- **No write access** — all routes are read-only

## Companion Bot Integration

This adapter supports companion Discord bots that implement the protected
[Discord API Adapter Contract](../discord-control-bot/api-adapter-contract.md).
The reference command surface contains 25 slash commands organized into 6 groups:

| Group | Commands |
|-------|----------|
| `core` | about, ping, help |
| `server` | health, status, summary, readiness, services |
| `data` | population, backups, maps |
| `ops` | activity, combat, resources, economy, inventory, location, soc, prometheus, dashboard |
| `admin` | doctor, cooldowns, latency, events, broadcast |
| `infra` | version, servers, ports, db |

For local setup and validation, follow the
[Discord Companion Bot Setup](../discord-control-bot/setup-guide.md).

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Adapter returns 404 | `DUNE_DISCORD_ADAPTER_ENABLED` not set to `true` |
| Adapter returns 401 | Token mismatch between console and bot |
| Adapter returns 503 | Token file not found or empty |
| Status returns empty | Console can't reach Docker (check socket mount) |
| "not authorized" | Role IDs don't match between console and bot config |

## Related Documentation

- [Adapter Contract](../discord-control-bot/api-adapter-contract.md)
- [Companion Bot Setup](../discord-control-bot/setup-guide.md)
- [Discord Developer Portal](https://discord.com/developers/applications)

