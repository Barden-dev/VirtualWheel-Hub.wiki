# Game compatibility

**English** | [[Русский|RU-Game-Compatibility-and-Plugins]]

Basic steering, pedals and buttons work in games that accept a virtual controller. Telemetry helpers are PRO features.

| Game | PRO telemetry |
| --- | --- |
| Assetto Corsa | Shared memory |
| Assetto Corsa Competizione | Shared memory |
| Assetto Corsa EVO | Shared memory |
| Le Mans Ultimate | Shared-memory plugin |
| Automobilista 2 | Shared memory |
| BeamNG.drive | vWheel Hub mod |
| Forza Motorsport | Data Out (experimental) |
| WRC Generations | UDP |
| iRacing, Dirt Rally 2.0, EA WRC, RBR, Forza Horizon 4/5 | Game detection only |

rFactor 2 has no dedicated telemetry integration in this version. Basic controls remain available.

## Connect a game

1. Launch the game once, then select its profile in the hub.
2. In PRO, use **Prepare game** on Dashboard when offered. Review and confirm the changes.
3. Open **Settings → Game connection** to check the configuration and incoming data.
4. Assign the virtual steering, pedals and buttons in the game's control settings.

![Game connection](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/game-connection-en.png)

## Game-specific settings

- **LMU:** preparation installs and enables the shared-memory plugin. The input compatibility fix is available for high-frequency input issues.
- **AMS2:** select **Options → System → Shared Memory → Project CARS 2**, or use in-app preparation. See [[AMS2 setup|AMS2-Setup]].
- **BeamNG.drive:** use the full vWheel Hub mod for ABS/TC. OutGauge supplies basic speed data.
- **Forza Motorsport / WRC Generations:** enable the game's UDP/Data Out using the instructions on the connection page.
- **Linux / Proton:** keep the hub open and launch the game through Steam normally after preparation. See [[Getting started|Getting-Started]].
