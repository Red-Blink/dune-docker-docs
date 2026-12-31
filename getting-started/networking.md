# Networking and Ports

For public hosting, forward the game-facing ports to the server running Dune Docker.

| Port | Protocol | Purpose |
|---|---|---|
| `8088` | TCP | Web Console. Restrict this to trusted administrators. |
| `8797` | TCP | Optional [HTTPS access for API tools](../how-to/encrypted-api-access.md). Off by default. |
| `31982` | TCP | RabbitMQ game messaging endpoint. |
| `31983` | TCP | RabbitMQ game HTTP endpoint. |
| `7777–7840` | UDP | Default client traffic for the core maps, Sietches and dynamic maps. |
| `32000–32015` | UDP | Optional direct public-directory latency checks. Relay fallback remains available when closed. |

The exact UDP assignments and Console port can be changed. Use `dune ports` to inspect the effective profile rather than relying on memory.

For public servers on the default ports, extend existing game forwarding and firewall rules through UDP `7840` before starting additional maps. Keep the internal IGW range `7888–7951` off the public internet. Check custom ranges under **Server Control → Health → Ports / Listeners**.

## Public IP and NAT

- Forward the configured ports through the router or cloud firewall.
- For the fastest public-directory latency result, permit or forward UDP `32000–32015` through both the host firewall and any upstream internet-to-DMZ firewall or router. This range is optional.
- Make sure the server advertises the public address players can reach.
- NAT loopback behavior differs by router; test from outside your home network.
- Do not publish PostgreSQL or Docker socket access.

If remote players can connect but computers on the server's local network cannot, the router may not support hairpin NAT. Follow the [Local Network NAT Loopback Alternative](nat-loopback.md) to configure a persistent Linux rule and a route on each affected Windows gaming computer.

If the server works on your LAN and outside players time out, check whether your ISP uses carrier-grade NAT or DS-Lite. See [LAN Players Can Join but Players Outside Cannot](../how-to/connection-problems.md#lan-players-can-join-but-players-outside-cannot).

Use `dune ping`, `dune ports`, and the Console health checks when diagnosing connectivity. For multiple Battlegroups behind one public IPv4 address, follow [Multiple Servers on One IP](../operations/multiple-servers.md).

{% hint style="info" %}
Closing UDP `32000–32015` does not remove a server from the directory. Personalized latency automatically uses the Dune Docker relay when a direct measurement is unavailable.
{% endhint %}

## Change Existing Ports

Use [Change Game Ports](../how-to/change-game-ports.md) for the exact Console steps, non-overlapping range examples, router changes, and verification. To change only the browser address, use the Web Console Port setting instead.
