# Share Live Positions with External Tools

**Realtime Data** lets external tools show live sandworms, NPCs, vehicles and storms. The Console's own Live Map reads the database, which does not contain most of these.

The data comes from an optional container, the position agent, which reads the memory of the running game servers. It is part of [MapViewer3D](https://github.com/dev-prophet-code/MapViewer3D), a separate community project. Set it up only if you use a tool that needs it.

{% hint style="danger" %}
The agent is designed only to read positions, but it needs much broader access to your server. It runs as root and can see every process on the host, and nothing in the container forces it to only read. It also has no login, so any other program on the same server can connect to it. Install it only on a host where you trust everything that runs there.
{% endhint %}

## Set Up the Agent

You need to sign in with the administrator password.

1. Open **Settings → API & Integrations → API Keys** and start creating a key.
2. Set **Realtime Data** to **Read**. A notice appears if the agent is not installed.
3. Select **Set Up Agent**, read the warning, then select **Build and Start**. The first build usually takes a few minutes.
4. Wait for **The Realtime Data agent is set up and answering.**
5. Finish creating the key and enter it in your tool.

If the tool runs on another computer, use HTTPS so the key and positions are protected. [Connect Tools over HTTPS](encrypted-api-access.md) supports live streams.

## Include Player Positions

Player positions are off by default. To include them, you need both of these:

- An API key with **Players** set to **Read** as well as **Realtime Data**.
- An agent that was started with player reading turned on. Run this from the project directory:

```bash
DUNE_REALTIME_AGENT_PLAYERS=true runtime/scripts/realtime-agent.sh enable
```

Anyone with that key can follow your players in real time, so share it carefully. Because the agent has no login, other programs on the server can read these positions too.

The setting applies only to that start. Setting up or rebuilding the agent again without it turns player positions back off.

## Check or Remove the Agent

```bash
runtime/scripts/realtime-agent.sh status
```

To remove the agent, first take **Realtime Data** off every API key, or delete those keys. The API Keys section then shows **Remove Agent**. You can also remove it from the command line:

```bash
runtime/scripts/realtime-agent.sh disable
```

Your API keys are not changed, but tools stop receiving live data.

## If No Live Data Appears

- **The agent is installed and not answering:** select **Rebuild Agent**. If that fails, check its log with `docker logs dune-realtime-agent`.
- **The agent works but the tool shows nothing:** check that the key is enabled and has **Realtime Data** set to **Read**.
- **Only players are missing:** check both requirements under [Include Player Positions](#include-player-positions).
- **The connection is refused with error 429:** too many live streams are open. The limit is four for each key and 16 in total.

For the routes and data format, see the [Complete Endpoint Reference](../technical/console/API-REFERENCE.md#realtime-data).
