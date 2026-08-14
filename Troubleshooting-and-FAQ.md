# 🔧 Troubleshooting & FAQ

> 🌐 **Language / Язык:** **English** | [[Русский|Troubleshooting-and-FAQ-RU]]

Common questions, troubleshooting steps, and fixes for **vWheel Hub** and the **vJoy driver**.

---

## 🛠️ vJoy Driver Issues

### 1. "vJoy driver is not installed or disabled in Windows"
* **Cause:** The vJoy virtual joystick device driver is not installed or was disabled in Windows Device Manager.
* **Fix:**
  1. Download and install the latest vJoy installer from [GitHub Releases](https://github.com/jshafer817/vJoy/releases).
  2. Open **Windows Device Manager** (`devmgmt.msc`).
  3. Expand **Human Interface Devices (HID)**.
  4. Locate **vJoy Device**, right-click it, and ensure it is **Enabled**.

### 2. "vJoyInterface.dll was not found"
* **Fix:** Click **Auto-Configure vJoy** on the Dashboard. vWheel Hub will automatically locate the system DLL from `C:\Program Files\vJoy\x64\vJoyInterface.dll` and sync it into the application directory.

### 3. "vJoy Device is BUSY / Owned by another application"
* **Cause:** Another software utility (such as *UCR*, *JoyToKey*, *FreePIE*, or a second instance of vWheel Hub) currently has exclusive control over vJoy Device #1.
* **Fix:** Close any other joystick mapping software and restart vWheel Hub.

---

## 🎮 Steering & Pedal Control Issues

### 1. "Steering feels jittery, not smooth, or stutters"
* **Mouse DPI:** Increase your physical mouse sensor DPI to at least **1600–3200 DPI**. Low DPI (like 400 DPI) sends fewer position updates per millimeter.
* **Polling Rate:** In vWheel Hub's Steering tab, set the **Polling Rate** to **1000 Hz**.
* **Framerate / VSync:** If your game experiences heavy frame drops, ensure your GPU is running smoothly. RawInput runs on an independent high-priority thread.

### 2. "The car holds 100% Brake or Gas when I am NOT touching any keys"
* **Cause:** The game expects an inverted pedal polarity.
* **Fix:** In vWheel Hub, navigate to the **vJoy Axes** tab and check **"Invert Brake"** or **"Invert Gas"**. Alternatively, invert the axis inside the game's control settings menu.

### 3. "The game doesn't detect my steering or pedal inputs"
* **Fix:**
  1. Press `Win + R`, type `joy.cpl`, and press **Enter** to open Windows Game Controllers.
  2. Verify that `vJoy Device` is listed and responds when you move your mouse or press keys in vWheel Hub.
  3. Ensure vWheel Hub has the **"Is Active"** toggle switched **ON**.

---

## 📡 Telemetry Issues

### 1. "Telemetry status remains disconnected / red in Le Mans Ultimate or rFactor 2"
* **Fix:**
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
