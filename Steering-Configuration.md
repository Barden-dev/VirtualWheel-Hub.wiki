# 🎮 Steering Configuration

> 🌐 **Language / Язык:** **English** | [[Русский|RU-Steering-Configuration]]

The **Steering Configuration** page gives you complete control over how mouse movements and keyboard keys translate into high-fidelity virtual steering angles.

## 🖱️ Mouse Steering Engine

vWheel Hub captures raw mouse motion directly via the **Windows RawInput API**, bypassing Windows desktop acceleration and pointer precision modifiers.

### Key Steering Parameters

| Setting | Function & Impact |
| :--- | :--- |
| **Mouse Sensitivity** | Global multiplier for horizontal mouse movement. Higher values translate a smaller physical mouse stroke into larger steering wheel angle. |
| **Steering Gamma** | Adjusts steering curve non-linearity. At `1.0`, response is 100% linear. Values above `1.0` make the center range calmer and less twitchy for fine micro-corrections on straights, while still allowing fast full-lock turns. |
| **Steering Offset** | Shifts the physical zero-center position if your car's alignment or virtual steering requires a constant offset. |
| **Polling Rate** | Refresh rate (in Hz) of the input worker loop. Fully configurable (e.g. `125 Hz`, `200 Hz`, `400 Hz`, `500 Hz`, `1000 Hz`, or custom) to match the game engine's physics tick rate and your CPU preferences. |
| **Invert Steering** | Reverses the steering axis direction (moving the mouse left steers the virtual wheel to the right). |

---

## 📐 Steering Lock Clamping (Car Lock vs Global Range)

Different racing cars use different steering lock angles (for example: **Formula = 360°–450°**, **GT3 / GT4 = 540°–720°**, **Road / Drift Cars = 900°–1080°**).

Instead of recalibrating your steering range in Windows or inside every game menu for each car:

```mermaid
flowchart TD
    A[Raw Mouse Input] --> B[Global Range: e.g. 900°]
    B --> C{Lock Clamp Enabled?}
    C -->|Yes| D[Clamp Output to Car Lock: e.g. 540°]
    C -->|No| E[Full 100% Output Axis]
    D --> F[vJoy Output Axis]
    E --> F
```

1. **Enable Steering Lock Clamp:** Toggle switch on.
2. **Global Steering Range:** Set this to the maximum steering degree configured in your game (e.g. `900°` or `1080°`).
3. **Car Steering Lock:** Set the actual physical steering lock of your current car (e.g. `540°` for GT3).
4. **Result:** vWheel Hub automatically restricts the virtual joystick axis limit to exactly match the real car's ratio (`CarLock / GlobalRange`), ensuring 1:1 fidelity with the in-cockpit animation!

---

## ⌨️ Keyboard-Only Steering Mode

For players who prefer or need to steer using keyboard buttons (e.g. `A`/`D` or Arrow Keys) rather than a mouse:

1. Enable **"Use Keyboard Only Mode"**.
2. **Key Steer Ramp-Up Time (`ms`):** Duration in milliseconds for the steering angle to ramp smoothly from center (`0%`) to maximum lock (`100%`) while holding the steer key.
3. **Key Steer Ramp-Down Time (`ms`):** Speed at which the wheel returns to center when releasing the steer key.
4. **Snap to Full Lock:** If enabled, skips smooth ramping and immediately sets the wheel to full lock on keypress.

---

## 🎯 Tips for Precision Steering

* **Match Polling Rate to Game Physics:** If you notice jitter or stuttering in steering in specific games (like *Le Mans Ultimate* or *rFactor 2*), find out the game's internal physics tick rate and match vWheel Hub's **Polling Rate** to it (e.g. `200 Hz` for LMU). Setting too high of a polling rate when the game engine cannot process it causes queued input lag.
* **Mouse Sensor DPI:** Setting your hardware mouse sensor to **1600–3200 DPI** provides high-density input packets, delivering smooth steering response.
* **Centering the Wheel:** If you lose alignment, press your assigned **Center Steering Hotkey** (e.g. `Space` or custom key) to instantly reset the wheel dead-center.
