# Keep the Battlegroup Stopped After a Reboot

You can keep the Console available without automatically starting the game servers.

1. Open **Settings → Server Startup**.
2. Turn off **Start Battlegroup Automatically** using the **Automatic Startup** switch.
3. Wait for the saved confirmation.
4. If the Battlegroup is currently running and you want it stopped now, stop it separately from the server controls.

After the Linux host boots, the Console can start, but you start the Battlegroup manually when you want to play. Turn the switch back on when you want automatic startup again.

v1.4.82 improves startup settings preparation and introduces optional parallel startup controls for capable hosts. Defaults keep core startup sequential and map startup concurrency at one. Advanced operators can use the documented `DUNE_PARALLEL_CORE_MAP_STARTUP`, `DUNE_ALWAYS_ON_STARTUP_PARALLELISM` and always-on reconcile settings in the installation environment. The shared startup pool limits concurrency according to CPU and available memory. Keep defaults on constrained hosts and verify readiness after a change.

During a scheduled restart, the startup script can proceed as soon as the Director reports ready. The fallback wait and core map readiness checks still apply. You do not need to enable parallel startup to use this behavior.

Do not change Docker restart policies or disable the orchestrator as a substitute. Those changes can conflict with the installation's managed lifecycle. Scheduled restarts and automatic updates are separate controls; review [Automation](automation.md) as well if you want no scheduled activity.
