# Server Control, Logs, and Health

## Home and Server Control

Use **Home** for Battlegroup-level Start, Stop, and Restart actions and a summarized readiness view. **Server Control** exposes individual services and map processes when a narrower restart is appropriate.

Open **Manage** for battlegroup controls, individual services, and server settings. **Health** shows readiness, service status, and network checks. **Doctor Diagnostics** contains the diagnostic report and Docker cleanup.

The Restart Queue can delay a restart, announce checkpoints in game, and avoid unexpectedly disconnecting active players. A deferred restart leaves the current process running and applies the change at the next restart.

## Changing Server Mode or Title

In **Server Control → Manage → Server Settings**, switching between **Local** and **Public** applies a new network address. Director, Gateway, Survival_1, and Overmap restart if running. Players on affected maps disconnect, and startup can take several minutes. A title change restarts the running Director and Gateway. When Director restarts, a running Survival_1 also restarts to register again.

From v1.4.70, **Save Settings** names the current restart step. You can navigate elsewhere in the Console and return to Server Control to see progress or the final result. Wait for readiness before inviting players to reconnect.

## Private Network

Under **Manage**, Local mode defaults to **Automatic**. Choose a specific LAN or VPN address if players need a different address from the one the game advertises.

Open **Private Network** to set up Tailscale on the machine running Dune, including a Linux VM. Sign in, check the connection, then use **Apply and Restart** when players can disconnect. Share the game server device with your friends and check that a player outside your LAN can join. For removal, switch the game back to Automatic first. HTTP users can finish device removal in Tailscale. HTTPS users can optionally remove the verified device from the Console. See the [Tailscale setup and removal guide](https://github.com/Red-Blink/dune-awakening-selfhost-docker/blob/v1.4.83/docs/console/private-network.md).

## Logs

The Logs page streams allowlisted service logs. Game and infrastructure logs are stored in UTC by design. Enable **Show in Local Time** to convert recognized timestamps for display without changing the original log text.

Common targets include Gateway, Director, Survival, Overland, PostgreSQL, RabbitMQ, Text Router, Autoscaler, and dynamic map containers.

## Health Checks

- **Status** shows service/container state.
- **Readiness** checks whether the Battlegroup is actually ready to serve players.
- **Doctor** gathers safe diagnostics for common installation and runtime problems.
- **Ports/Ping** help separate local service health from external connectivity.

If Funcom reports an inactive Battlegroup, review **Status**, **Readiness** and **Doctor** together. A running container alone cannot confirm that players can join.

Readiness totals count the checks that are currently ready. For example, a Funcom/FLS token mismatch must reduce a previously complete total rather than leave **4 of 4** while that service reports an error. Performance warnings such as **Critical** describe resource pressure; they are not proof that a service has failed.

Status and readiness are refreshed independently of slower diagnostics, so the main controls can become usable while Doctor is still loading. During a Start, Stop, or Restart, the Console requests fresh readings rather than treating an older ready snapshot as completion.

See [Restart Queue](../technical/console/restart-queue.md) for the precise countdown and recovery behavior.

## Startup and Restart History

[Server Startup](../how-to/server-startup.md) controls whether the Battlegroup automatically starts after the host boots. It is separate from starting or stopping it now.

Open **Server Control → Restart History** to inspect recorded restart activity and affected targets. Filter the table by battlegroup, map, or service. **Last Battlegroup Restart** shows the most recent successful recorded battlegroup restart. Authorized administrators can clear the history after confirming the action.

## Disk Cleanup

Open **Server Control → Doctor Diagnostics → Docker Cleanup** for manual cleanup or to turn on **Automatic Cleanup**. Automatic cleanup is off by default. Once enabled, it runs every seven days while the Console is running. The panel displays the next scheduled run and the last result.

Automatic cleanup removes unused images and build cache across the Docker host. Images used by running or stopped containers and configured startup images are kept. Future builds may need to download or rebuild removed layers. Manual cleanup progress and its result remain visible when you leave the page and return within the same Console session.

Image/cache cleanup does not expand a filesystem or replace backup management. See [Memory and Map Capacity](../operations/memory-and-capacity.md#disk-space-and-host-storage) when the host's available space is smaller than its virtual disk.
