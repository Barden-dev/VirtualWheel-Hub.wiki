# 🏎️ Welcome to the vWheel Hub Wiki

> 🌐 **Language / Язык:** **English** | [[Русский|RU-Home]]

Welcome to the official documentation for **vWheel Hub** — a high-performance Windows desktop application built with .NET 10 and WPF that turns your standard **Mouse and Keyboard** into a precise, responsive, and competitive virtual steering wheel for PC Sim Racing.

Whether you race in *Assetto Corsa Competizione (ACC)*, *Assetto Corsa EVO (AC EVO)*, *Le Mans Ultimate (LMU)*, *rFactor 2*, *BeamNG.drive*, *iRacing*, *Assetto Corsa*, or *Rally* titles (*EA Sports WRC*, *Dirt Rally 2.0*, *Richard Burns Rally*), **vWheel Hub** provides ultra-low latency mouse steering (at polling rates up to **1000 Hz**), Schema V2 delta-time ($dt$) progressive pedal physics, a 3-tier profile hierarchy (`Game` ➔ `Class` ➔ `Car`), and intelligent real-time telemetry helpers powered by self-learning grip algorithms.

---

## 🎯 What is vWheel Hub & How Does It Work?

Sim racing titles typically expect physical steering wheel hardware (such as Logitech, Thrustmaster, Fanatec, or Direct Drive bases) connected via USB. 

**vWheel Hub bridges the gap** by utilizing the open-source **vJoy** virtual joystick driver:

1. **Mouse Steering:** When you move your mouse horizontally, vWheel Hub captures high-resolution movement data via the Windows **RawInput API** (`WM_INPUT` on a dedicated message-only window thread) and translates it into a silky-smooth virtual steering axis angle with configurable non-linear gamma curves and dynamic steering lock clamping.
2. **Keyboard Pedals:** Pressing throttle and brake keys on your keyboard simulates realistic mechanical pedals using **Schema V2 $dt$-based physics** (Fast Attack, Slow Attack, Decay, Instant Cut, Gamma, and dual-key Turbo attack) — ensuring identical pedal speed regardless of your configured polling rate.
3. **Telemetry & Assists:** In supported simulators, vWheel Hub reads live vehicle telemetry (tire slip, angular wheel speeds, vehicle velocity, and track conditions) to provide intelligent assists: **Adaptive Grid Cache Telemetry ABS**, **Smart Traction Control (TC)**, **Synthetic Trail Braking**, **Auditory Slip Cues**, **Speed-Sensitive Steering**, and **In-Menu Control Suspension / Cursor Auto-Unlocking**.

```mermaid
flowchart LR
    A[Mouse & Keyboard] -->|RawInput API| B(vWheel Hub Engine)
    T[Game Telemetry: ACC, AC EVO, LMU, rF2, BeamNG] -.->|Live Telemetry / Shared Memory| B
    B -->|Schema V2 Physics & Telemetry Assists| C[vJoy Virtual Device #1]
    C -->|DirectInput Virtual Controller| D[Sim Racing Game]
```

---

## 📚 Table of Contents

Explore the comprehensive documentation guides below:

| Guide | Description |
| :--- | :--- |
| **[[🚀 Getting Started & vJoy Setup\|Getting-Started]]** | Step-by-step setup guide, system prerequisites (.NET 10 x64), 1-Click vJoy configuration, and first game launch. |
| **[[🕹️ Game Compatibility & Plugins\|Game-Compatibility-and-Plugins]]** | Full telemetry matrix for ACC, AC EVO, LMU (1000 Hz DirectInput fix), BeamNG.drive (Lua mod), rFactor 2, and universal auto-detection. |
| **[[🎮 Steering Configuration\|Steering-Configuration]]** | Mouse sensitivity, polling rate (50–1000 Hz), gamma curves, Dynamic Steering Clamp, Keyboard Steering Mode, and LMU 1000 Hz optimization. |
| **[[⚡ Pedal Dynamics (Gas & Brake)\|Pedal-Dynamics]]** | Schema V2 seconds-based pedal physics, segment tuning, Hub Rate independence, Turbo pedal attack, and full press times. |
| **[[📡 Telemetry Helpers (ABS & TC)\|Telemetry-Helpers]]** | Telemetry ABS & Smart TC (CutRate, RecoverRate, DropAmount), adaptive grip learning, dry/wet conditions, and in-menu control suspension. |
| **[[🏎️ Trail Braking & Audio Cues\|Trail-Braking-and-Audio]]** | Corner-entry Synthetic Trail Braking and auditory force-feedback (Understeer, Oversteer, and Traction Loss sound cues). |
| **[[📁 Profile Hierarchy & Sharing\|Profile-System]]** | 3-tier cascade inheritance (`Game` ➔ `Class` ➔ `Car` ➔ `Universal`), transactional Undo/Redo, and compact `VWH1-` share codes / `.vwh` packages. |
| **[[⌨️ Hotkeys & vJoy Axis Mapping\|Keybindings-and-vJoy-Mapping]]** | Dual keybinding assignments, Turbo attack combos, Center Steer, Hold-to-Unlock cursor, cursor locking behaviors, and vJoy axis calibration. |
| **[[⭐ Free vs Pro Comparison\|Free-vs-Pro]]** | Feature breakdown between Free (Open Source core) and Pro (Boosty) telemetry assistants and automated tooling. |
| **[[🔧 Troubleshooting & FAQ\|Troubleshooting-and-FAQ]]** | Fixing LMU input stuttering (DirectInput Fallback fix), cursor locking behaviors, in-menu control pause, axis ranges, and .NET 10 runtime setup. |

---

## 💡 Quick Highlights & Capabilities

* **Full ACC & AC EVO Telemetry:** Native zero-setup Shared Memory telemetry support for Assetto Corsa Competizione and Assetto Corsa EVO.
* **LMU 1000 Hz Capability:** 1-Click DirectInput Fallback fix in vWheel Hub eliminates LMU input stuttering, allowing full **1000 Hz** polling rate.
* **BeamNG.drive Integration:** Automated Lua mod installation with OutGauge fallback.
* **Self-Learning Grip Engine:** Adaptive grip learning automatically adapts to safe tire grip limits across speeds and steering angles for dry and wet tracks.
* **Smart Cursor & In-Menu Suspension:** Automatically mutes throttle/brake inputs and releases your mouse cursor when navigating game menus or setups.
* **Universal Compatibility:** Drive in **ANY** racing title right out of the box using high-resolution mouse steering and keyboard controls.

---

## 🤝 Community & Support

* 🧡 **Boosty (Pro Version & Development Support):** [https://boosty.to/barden_dev](https://boosty.to/barden_dev)
* 💬 **Discord Community:** [https://discord.gg/YQn5eh2vfc](https://discord.gg/YQn5eh2vfc)
* 💻 **GitHub Repository:** [https://github.com/Barden-dev/vWheel-Hub](https://github.com/Barden-dev/vWheel-Hub)
