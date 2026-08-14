# 🏎️ Welcome to the vWheel Hub Wiki

> 🌐 **Language / Язык:** **English** | [[Русский|Home-RU]]

Welcome to the official documentation for **vWheel Hub** — a high-performance Windows utility that turns your standard **Mouse and Keyboard** into a precise, responsive, and competitive virtual steering wheel for PC Sim Racing.

Whether you race in *Assetto Corsa*, *Le Mans Ultimate*, *rFactor 2*, *iRacing*, *Assetto Corsa Competizione*, *BeamNG.drive*, or *Rally* titles, **vWheel Hub** provides ultra-low latency mouse steering (with fully customizable polling rates), customizable progressive pedal curves, a 3-tier profile hierarchy (`Game` ➔ `Class` ➔ `Car`), and advanced real-time telemetry helpers.

---

> 📸 **Screenshot Placeholder:**
> *Main Dashboard of vWheel Hub showing the live steering/pedal gauges, vJoy diagnostic card, and active context selector.*

---

## 🎯 What is vWheel Hub & How Does It Work?

Sim racing titles typically expect physical steering wheel hardware (such as Logitech, Thrustmaster, or Direct Drive bases) connected via USB. 

**vWheel Hub bridges the gap** by utilizing the **vJoy** virtual joystick driver:
1. **Mouse Steering:** When you move your mouse horizontally, vWheel Hub captures high-resolution movement data via Windows **RawInput** and translates it into a virtual steering axis angle.
2. **Keyboard Pedals:** Pressing throttle and brake keys on your keyboard simulates realistic mechanical pedals using multi-stage physics (Fast/Slow Attack curves, Decay, and Gamma).
3. **Telemetry Processing:** In supported simulators, vWheel Hub reads live vehicle telemetry (tire slip, velocity, lockup) to offer intelligent assists like **ABS Intervention**, **Traction Control**, **Synthetic Trail Braking**, and **Audio Slip Cues**.

```mermaid
flowchart LR
    A[Mouse & Keyboard] -->|RawInput| B(vWheel Hub Engine)
    T[Game Telemetry] -.->|Live Data| B
    B -->|Physics & Assists| C[vJoy Virtual Device #1]
    C -->|DirectInput / XInput| D[Sim Racing Game]
```

---

## 📚 Table of Contents

Explore the documentation guides below:

| Guide | Description |
| :--- | :--- |
| **[[🚀 Getting Started & vJoy Setup\|Getting-Started]]** | Step-by-step setup guide, 1-Click vJoy configuration, and first game launch. |
| **[[🎮 Steering Configuration\|Steering-Configuration]]** | Mouse sensitivity, customizable polling rates, gamma curves, lock clamping, and keyboard steering. |
| **[[⚡ Pedal Dynamics\|Pedal-Dynamics]]** | Gas and Brake dynamics: Fast/Slow Attack, Thresholds, Decay, and Gamma. |
| **[[📡 Telemetry Helpers\|Telemetry-Helpers]]** | Real-time ABS Wheel Lockup Prevention, TC Throttle Control, and Speed-Sensitive Steering. |
| **[[🏎️ Trail Braking & Audio Cues\|Trail-Braking-and-Audio]]** | Corner-entry Synthetic Trail Braking and Slip/Tire audio cues. |
| **[[📁 Profile Hierarchy & Sharing\|Profile-System]]** | 3-tier profile inheritance (`Game` ➔ `Class` ➔ `Car`), standalone Universal profile, Undo/Redo, and Share Codes. |
| **[[🕹️ Game Compatibility & Plugins\|Game-Compatibility-and-Plugins]]** | Universal game compatibility, auto-detection, and game plugin setups. |
| **[[⌨️ Hotkeys & Axis Mapping\|Keybindings-and-vJoy-Mapping]]** | Dual keybinding assignments, shifting buttons, and custom vJoy axis routing. |
| **[[⭐ Free vs Pro Comparison\|Free-vs-Pro]]** | Breakdown of Open Source vs Pro (Boosty) features. |
| **[[🔧 Troubleshooting & FAQ\|Troubleshooting-and-FAQ]]** | Resolving vJoy issues, tuning polling rates, axis calibration ranges, anti-cheat compatibility, and FAQs. |

---

## 💡 Quick Tips for Beginners

* **Universal Compatibility:** You can play **ANY racing title** right out of the box using basic mouse steering and keyboard controls, even without game telemetry plugins.
* **1-Click Diagnostic:** Check the **vJoy Diagnostic Card** on the Dashboard. If vJoy isn't set up yet, click **"Auto-Configure vJoy"** for an automatic 1-click setup.
* **Context Profiles:** Easily organize your settings using the 3-tier hierarchy (`Game` ➔ `Class` ➔ `Car`) or use the standalone `Universal` profile for general gaming.

---

## 🤝 Community & Support

* 🧡 **Boosty (Pro Version & Support):** [https://boosty.to/barden_dev](https://boosty.to/barden_dev)
* 💬 **Discord Community:** [https://discord.gg/YQn5eh2vfc](https://discord.gg/YQn5eh2vfc)
* 💻 **GitHub Repository:** [https://github.com/Barden-dev/vWheel-Hub](https://github.com/Barden-dev/vWheel-Hub)
