# 🚀 Getting Started & vJoy Setup

> 🌐 **Language / Язык:** **English** | [[Русский|Getting-Started-RU]]

This guide walks you through setting up **vWheel Hub** from scratch, configuring the **vJoy** virtual joystick driver, and setting up your first racing game.

---

## 📋 Prerequisites & System Requirements

* **Operating System:** Windows 10 or Windows 11 (64-bit).
* **Framework:** .NET 8.0 or .NET Framework (included with modern Windows updates).
* **Hardware:** Any standard Mouse and Keyboard.
* **Driver:** **vJoy Virtual Joystick Driver** (v2.1.9.1 or newer).

---

## 🛠️ Step 1: Install the vJoy Driver

### What is vJoy?
**vJoy** is an open-source Windows device driver that creates a virtual game controller in your system. Sim racing games will see this virtual device as a real USB racing wheel.

1. Download the latest installer from the official vJoy repository:
   👉 **[Download vJoy Driver (GitHub Releases)](https://github.com/jshafer817/vJoy/releases)**
2. Run the installer and follow the setup wizard.
3. If prompted by Windows SmartScreen or Windows Security regarding unsigned drivers, allow the installation.
4. Restart your PC if requested by the installer.

---

## ⚡ Step 2: Launch vWheel Hub & 1-Click vJoy Auto-Configuration

1. Extract and launch `vWheelHub.exe`.
2. Look at the **vJoy Diagnostic Card** located at the top of the **Dashboard** page.

> 📸 **Screenshot Placeholder:**
> *vJoy Diagnostic Card on Dashboard showing the "Auto-Configure vJoy" button when Device #1 is unconfigured or missing.*

### Diagnostic States:
* 🟢 **Green Status ("Valid / Ready"):** vJoy Device #1 is already detected and properly configured with 3 axes (Steering, Gas, Brake) and at least 2 buttons (Gear Shifting). You are ready to play!
* 🔴 **Red / Warning Status ("Needs Configuration"):** If Device #1 is missing or not configured yet, simply click the **"Auto-Configure vJoy"** button.

### What does "Auto-Configure vJoy" do?
vWheel Hub automatically executes the internal vJoy configuration utility to:
* Enable **Device #1**.
* Allocate axes: **X** (Steering), **Y** (Gas / Throttle), and **Z / Rz** (Brake).
* Configure virtual buttons for Up/Down gear shifting.
* Synchronize `vJoyInterface.dll` with your system library.

> [!TIP]
> You do **not** need to open the external `vJoyConf.exe` application manually — vWheel Hub handles everything automatically in 1 click!

---

## 🎮 Step 3: In-Game Controller Configuration

Once vJoy is ready, configure your racing game to recognize the virtual device:

1. Launch your sim racing game (e.g. *Assetto Corsa*, *Le Mans Ultimate*, *iRacing*, *BeamNG*, etc.).
2. Navigate to **Options ➔ Controls / Input Settings**.
3. Select **Wheel / Gamepad / DirectInput Device** (Choose `vJoy Device #1`).
4. Assign axes and buttons:
   * **Steering:** Turn the virtual wheel (move your mouse or assign axis `X`).
   * **Throttle / Gas:** Press your gas key or assign axis `Y`.
   * **Brake:** Press your brake key or assign axis `Z` (or `Rz`).
   * **Shift Up / Shift Down:** Assign virtual buttons (Button 1 & Button 2).
5. In game settings, set **Steering Deadzone to 0%** and **Steering Linearity / Gamma to 1.0 (Linear)**. *All smoothing, curves, and progression should be managed directly inside vWheel Hub for maximum fidelity.*

---

## 🏁 Step 4: Activating vWheel Hub

1. In vWheel Hub, click the **"Is Active"** toggle switch in the top bar (or press your assigned hotkey, default: `F8` / `Pause Break`).
2. Lock your mouse into the game screen (default toggle hotkey: `F7` or custom).
3. Jump into a practice session and test your steering and pedal response!

> [!NOTE]
> When the Hub is **Active**, horizontal mouse movement is converted into wheel turns. When you need your mouse pointer back to navigate menus, simply toggle the Hub off or unlock mouse capture.

---

## ⏭️ Next Steps

Now that your hub is operational, learn how to fine-tune your controls:
* **[[🎮 Configure Steering Sensitivity & Curves|Steering-Configuration]]**
* **[[⚡ Customize Gas & Brake Pedal Physics|Pedal-Dynamics]]**
* **[[📡 Enable Real-Time Telemetry Assists (Pro)|Telemetry-Helpers]]**
