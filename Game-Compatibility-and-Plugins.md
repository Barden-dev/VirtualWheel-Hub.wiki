# Game compatibility

**English** | [[Русский|RU-Game-Compatibility-and-Plugins]]

Basic steering, pedals and buttons work in games that accept a virtual controller. Telemetry helpers are PRO features.

| Game | Windows | Linux |
| --- | --- | --- |
| Assetto Corsa, ACC, AC EVO | Shared memory | Automatic preparation and common Proton helper; real acceptance pending |
| Le Mans Ultimate | Shared-memory plugin; in-app preparation | Plugin preparation and automatic Proton helper; real LMU/Proton session still needs tester acceptance |
| AMS2 full/demo | Profiles, calibrated ABS/TC, TC audio, menu state and speed steering | Same through Proton helper; [[setup\|AMS2-Setup]] |
| Forza Motorsport | Experimental UDP Data Out; last profile while waiting for car data | Process detection only |
| BeamNG.drive | vWheel Hub mod (UDP 4445); OutGauge fallback (UDP 4444) | Manual mod/UDP setup |
| WRC Generations | Manual UDP configuration | Manual UDP configuration |
| iRacing | Live SDK telemetry (car detection, speed-sensitive steering, menu state; no ABS/TC) | Automatic preparation and common Proton helper (no ABS/TC; real acceptance pending) |
| Dirt Rally 2.0, EA WRC, RBR, Forza Horizon 4/5 | Process detection only | Process detection only |

rFactor 2 has no dedicated telemetry integration in this version. Basic controls remain available.

## Connect a game

1. Launch the game once, then select its profile in the hub.
2. In PRO, use **Prepare game** on Dashboard when offered. Review and confirm the changes.
3. Open **Settings → Game connection** to check the configuration and incoming data.
4. Assign the virtual steering, pedals and buttons in the game's control settings.

![Game connection](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/game-connection-en.png)

## Game-specific settings

- **LMU:** preparation installs and enables the shared-memory plugin. The input compatibility fix updates `DirectInput Fallback` in `current controls.json` for high-frequency input issues.
- **AMS2:** select **Options → System → Shared Memory → Project CARS 2**, or use in-app preparation. See [[AMS2 setup|AMS2-Setup]].
- **BeamNG.drive:** use the full vWheel Hub mod (UDP `4445`) for ABS/TC. OutGauge (`4444`) supplies basic speed data.
- **Forza Motorsport / WRC Generations:** enable the game's UDP/Data Out using the instructions on the connection page.
- **Linux / Proton:** keep the hub open and launch the game through Steam normally after preparation. See [[Getting started|Getting-Started]].
