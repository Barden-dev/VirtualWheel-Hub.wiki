# Games, connection and telemetry

**English** | [[Русский|RU-Game-Compatibility-and-Plugins]]

Controls and telemetry are separate capabilities. You can bind the virtual controller in a compatible game without telemetry. Detecting a process or checking configuration files does not prove vehicle data is arriving.

## PRO telemetry

| Game | Windows | Linux |
| --- | --- | --- |
| Assetto Corsa, ACC, AC EVO | Shared memory | Automatic preparation and common Proton helper; real acceptance pending |
| Le Mans Ultimate | Shared-memory plugin; in-app preparation | Plugin preparation and automatic Proton helper; real-desktop acceptance pending |
| AMS2 full/demo | Profiles, calibrated ABS/TC, TC audio, menu state and speed steering | Same through Proton helper; [[setup\|AMS2-Setup]] |
| Forza Motorsport | Experimental UDP Data Out; last profile while waiting for car data | Process detection only |
| BeamNG.drive | vWheel Hub mod; OutGauge fallback | Manual mod/UDP setup |
| WRC Generations | Manual UDP configuration | Manual UDP configuration |
| iRacing | Live SDK telemetry (car detection, speed-sensitive steering, menu state; no ABS/TC) | Automatic preparation and common Proton helper (no ABS/TC; real acceptance pending) |
| Dirt Rally 2.0, EA WRC, RBR, Forza Horizon 4/5 | Process detection only | Process detection only |

rFactor 2 has no dedicated runtime telemetry integration in this version. LMU using the rFactor plugin format does not imply support for rFactor 2 itself. Free includes basic controls and process detection, without telemetry helpers.

## Check a connection

Open **Settings → Game connection**, select the simulator and press **Check configuration**. This selection targets configuration files; it does not identify the running game. The live connection card below shows the detected game, data freshness, speed and assist states. Stale data before loading a car is expected.

![Configuration target above, live game telemetry below; these are independent checks.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/game-connection-en.png)

*Configuration target above, live game telemetry below; these are independent checks.*

## LMU — Windows

Select an LMU profile and prepare it on Dashboard. When needed, the hub installs `rFactor2SharedMemoryMapPlugin64.dll` into the game's `Plugins` directory and enables it in `UserData/player/CustomPluginVariables.JSON`. Changes are tracked for rollback.

The input compatibility fix enables `DirectInput Fallback` in an existing `UserData/player/current controls.json`. It can help high-frequency virtual-input issues; verify results and your chosen update rate in-game. It does not guarantee zero latency on every PC.

## LMU — Linux / Proton

Install LMU in normal Steam. If it has never run, launch and close it once to create its profile and Proton environment. Open the hub and prepare the LMU profile.

If needed, the hub offers to install Protontricks from the system APT/DNF repository, explaining the change and requesting permission. Preparation installs/enables the plugin and enables automatic helper startup. No manual Steam launch-option changes are required. If `current controls.json` already exists, the input compatibility fix is applied too.

Then launch LMU normally from Steam. The hub selects the running game's environment; the helper reads shared memory there and forwards data to `127.0.0.1:4446`. It stops when the game or hub stops. Load a car and check fresh data to verify the real connection.

This flow is implemented and covered by automated tests and WSL build checks, but a real LMU/Proton session still needs tester acceptance. Flatpak Steam and SteamOS are not confirmed.

## Other Linux games

AC/ACC/EVO use the same automatic bridge. After detection, choose **Prepare Game** and confirm. The hub remembers preparation separately for each title and launches `bridge/vWheelBridge.exe` in that game’s Proton environment. These games need no additional plugin, game-file changes or game closure for bridge preparation. Rolling back one game disables only its helper. See `bridge/README.md` in the PRO archive for details and manual diagnostics. Each title still needs real Steam/Proton acceptance testing.

BeamNG: the full mod stream uses UDP `4445`; OutGauge on `4444` supplies basic speed and cannot replace wheel data for ABS/TC. WRC Generations requires its UDP configuration; see the hub's connection instructions.

Telemetry options are unavailable for unsupported game/platform combinations. For supported integrations without fresh data, old packets must not be treated as the current session.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.
