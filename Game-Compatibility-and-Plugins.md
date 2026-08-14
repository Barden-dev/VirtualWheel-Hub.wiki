# 🕹️ Game Compatibility & Plugins

> 🌐 **Language / Язык:** **English** | [[Русский|Game-Compatibility-and-Plugins-RU]]

**vWheel Hub** is architected to work with virtually every PC sim racing and driving title on the market.

---

> 📸 **Screenshot Placeholder:**
> *Game Selection row with the Auto-Detect toggle switch active, showing automatic detection of running game processes.*

---

## 🏎️ Universal Compatibility Mode

Because vWheel Hub emulates a standard Windows DirectInput game controller (vJoy), **you can play ANY game with mouse steering and keyboard pedals**, even if the game does not provide telemetry:

* **Simulators:** Assetto Corsa, Le Mans Ultimate, rFactor 2, iRacing, Assetto Corsa Competizione, Automobilista 2, RaceRoom, Live for Speed.
* **Physics & Sandboxes:** BeamNG.drive, City Car Driving.
* **Rally / Off-road:** Dirt Rally 2.0, EA Sports WRC, Richard Burns Rally, Dakar Desert Rally.
* **Arcade & Sim-cades:** Forza Motorsport, Forza Horizon 5, F1 23 / 24, Wreckfest, Need for Speed.

---

## 🔍 Process-Based Auto-Detection & Telemetry Support

The built-in **Game Detection Service** periodically scans active Windows processes. When you launch a recognized sim racing game, vWheel Hub automatically switches to that game's context profile and restores your custom bindings.

### Pre-Configured Process Detection & Telemetry Status:

| Game Title | Process Name | Auto-Detect | Telemetry Support |
| :--- | :--- | :---: | :---: |
| **Le Mans Ultimate (LMU)** | `Le Mans Ultimate.exe` | ✅ Supported | ✅ Full Telemetry |
| **rFactor 2** | `rFactor2.exe` | ✅ Supported | ✅ Full Telemetry |
| **Assetto Corsa Competizione** | `acc.exe` | ✅ Supported | ❌ None |
| **Assetto Corsa** | `acs.exe` | ✅ Supported | ❌ None |
| **iRacing** | `iRacingSim64DX11.exe` | ✅ Supported | ❌ None |
| **Dirt Rally 2.0** | `dirtrally2.exe` | ✅ Supported | ❌ None |
| **EA Sports WRC** | `WRC.exe` | ✅ Supported | ❌ None |
| **Richard Burns Rally** | `RichardBurnsRally_SSE.exe`| ✅ Supported | ❌ None |

---

## 🔌 Telemetry Plugin Installation (LMU & rFactor 2)

To enable live telemetry data for **ABS Helper**, **TC Helper**, **Speed-Sensitive Steering**, and **Slip Audio Cues** in Le Mans Ultimate and rFactor 2:

### Automated 1-Click Installation (Pro Version)
In **vWheel Hub Pro**, the software scans your Steam Library paths automatically using `SteamLibraryLocator`. Click **"Install Telemetry Plugin"** to copy required shared memory DLLs and update `CustomPluginVariables.JSON` automatically.

### Manual Plugin Setup
1. Locate your game's plugin directory (e.g. `Steam\steamapps\common\Le Mans Ultimate\Plugins`).
2. Ensure the Shared Memory Telemetry plugin DLL is enabled.
3. In `UserData\player\CustomPluginVariables.JSON`, verify:
   ```json
   "rFactor2SharedMemoryMapPlugin64.dll": {
       "Enabled": 1
   }
   ```
4. Start vWheel Hub, launch the game, and drive onto the track. The telemetry status badge on the dashboard will turn **Green**!
