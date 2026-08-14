# 🔧 Troubleshooting & FAQ

> 🌐 **Language / Язык:** **English** | [[Русский|RU-Troubleshooting-and-FAQ]]

Common questions, troubleshooting steps, and fixes for **vWheel Hub** and the **vJoy driver**.

---

## 🛠️ vJoy Driver Issues

### 1. "vJoy driver is not installed or disabled in Windows"
**Cause:** The vJoy virtual joystick device driver is not installed or was disabled in Windows Device Manager.

**How to fix:**
1. Download and install the latest vJoy installer from [GitHub Releases](https://github.com/jshafer817/vJoy/releases).
2. Open **Windows Device Manager** (`devmgmt.msc`).
3. Expand **Human Interface Devices (HID)**.
4. Locate **vJoy Device**, right-click it, and ensure it is **Enabled**.

### 2. "vJoyInterface.dll was not found"
**How to fix:** Click **Auto-Configure vJoy** on the Dashboard. vWheel Hub will automatically locate the system DLL from `C:\Program Files\vJoy\x64\vJoyInterface.dll` and sync it into the application directory.

### 3. "vJoy Device is BUSY / Owned by another application"
**Cause:** Another software utility (such as *UCR*, *JoyToKey*, *FreePIE*, or a second instance of vWheel Hub) currently has exclusive control over vJoy Device #1.

**How to fix:** Close any other joystick mapping software and restart vWheel Hub.

---

## 🎮 Steering & Pedal Control Issues

### 1. "Steering feels jittery, not smooth, or stutters"
* **Game Physics Engine Tick Rate vs Polling Rate:** Sim racing physics engines process inputs on an internal physics update loop (for example, *Le Mans Ultimate* and *rFactor 2* operate around `200 Hz` – `400 Hz`). If vWheel Hub's **Polling Rate** is set higher than what the game's internal physics engine can process (e.g. setting 1000 Hz in LMU), input packets can queue up and cause choppy, stuttering wheel rotation. **We recommend finding out the game engine's physics tick rate and setting vWheel Hub's Polling Rate to match it (for example, `200 Hz` in LMU).**
* **Mouse Sensor DPI:** Ensure your physical mouse hardware sensor is set to a solid DPI (e.g. **1600–3200 DPI**). Very low DPI (such as 400 DPI) sends sparse coordinate packets per millimeter.
* **Framerate & VSync:** Ensure the game is running at a consistent framerate without heavy GPU micro-stutter.

### 2. "The car holds 100% Brake/Gas when NOT pressing keys, or pedals only reach 50%"
**Cause:** Different games and physics engines calibrate joystick axes across different numerical ranges (not all games use `-32768` to `+32768`).
* **Example (Standard / Universal):** `-32768` to `+32768`.
* **Example (Le Mans Ultimate):** Gas `16384` to `32768`, Brake `0` to `16384` with *Invert Brake* checked.
* **Example (Assetto Corsa Competizione):** Gas `-16384` to `+32768`, Brake `-16384` to `+16384`.

**How to fix:**
1. In vWheel Hub, navigate to the **vJoy Axes** tab.
2. If the pedal is reversed in-game, check the **"Invert Brake"** or **"Invert Gas"** checkbox.
3. Adjust the **OutGasMin / OutGasMax** or **OutBrakeMin / OutBrakeMax** values to match the calibration required by your game.

### 3. "The game doesn't detect my steering or pedal inputs"
**How to fix:**
1. Press `Win + R`, type `joy.cpl`, and press **Enter** to open Windows Game Controllers.
2. Verify that `vJoy Device` is listed and responds when you move your mouse or press keys in vWheel Hub.
3. Ensure vWheel Hub has the **"Is Active"** toggle switched **ON**.

---

## 📡 Telemetry Issues

### 1. "Telemetry status remains disconnected / red in Le Mans Ultimate or rFactor 2"
**How to fix:**
1. Open your game directory: `...\Le Mans Ultimate\UserData\player\CustomPluginVariables.JSON`.
2. Confirm that `"rFactor2SharedMemoryMapPlugin64.dll"` has `"Enabled": 1`.
3. Ensure you have loaded into a session and driven out of the pit garage (telemetry starts transmitting once the car engine turns on and tires roll).

---

## ❓ Frequently Asked Questions (FAQ)

### Is vWheel Hub safe to use in online multiplayer / leagues?
**Yes.** vWheel Hub interacts with games through the standard Windows DirectInput API (via vJoy) and official game Shared Memory telemetry interfaces. It **does NOT inject code into game processes** or alter game memory, making it completely compliant with anti-cheat engines (such as Easy Anti-Cheat, BattlEye, and proprietary sim racing league anti-cheats).

### Can I play games that aren't on the auto-detection list?
**Yes!** Select the **Universal** profile context. Mouse steering and keyboard pedals work in any driving or flight game that supports USB controllers.

### How do I report a bug or request a feature?
Join our **[Discord Community](https://discord.gg/YQn5eh2vfc)** or open an issue on the **[GitHub Repository](https://github.com/Barden-dev/vWheel-Hub/issues)**!
