# 🎮 Steering Configuration

> 🌐 **Language / Язык:** **English** | [[Русский|Steering-Configuration-RU]]

The **Steering Configuration** page gives you complete control over how mouse movements and keyboard keys translate into high-fidelity steering angles.

---

> 📸 **Screenshot Placeholder:**
> *Steering Configuration tab showing sliders for Mouse Sensitivity, Steering Gamma, Polling Rate, and Steering Lock Clamping.*

---

## 🖱️ Mouse Steering Engine

vWheel Hub captures raw mouse motion directly via the **Windows RawInput API**, bypassing Windows desktop acceleration and pointer precision modifiers.

### Key Steering Parameters

| Setting | Range | Description | Recommended Starting Value |
| :--- | :--- | :--- | :--- |
| **Mouse Sensitivity** | `0.1` – `10.0` | Global multiplier for mouse horizontal movement. Higher values mean faster wheel rotation with less hand movement. | `1.0` – `2.2` |
| **Steering Gamma** | `0.5` – `3.0` | Adjusts steering linearity. At `1.0`, response is 100% linear. Higher values (>1.0) make the center range calmer for micro-corrections while keeping full lock reachable. | `1.0` (Linear) or `1.2` – `1.4` |
| **Steering Offset** | `-5000` – `+5000` | Micro-aligns the physical zero-center if your car tends to pull slightly to one side. | `0` |
| **Polling Rate** | `125 Hz` – `1000 Hz` | Refresh frequency of the input worker loop. Set to 1000 Hz for maximum smoothness if your mouse supports high report rates. | `1000 Hz` |
| **Invert Steering** | Toggle | Inverts the steering axis direction (move mouse left to steer right). | `Off` |

---

## 📐 Steering Lock Clamping (Car Lock vs Global Range)

Different racing cars use different steering lock angles (for example: **Formula 1 = 360°–450°**, **GT3 / GT4 = 540°–720°**, **Road / Drift Cars = 900°–1080°**).

Instead of recalibrating your steering range in Windows or the game for every car:

```mermaid
flowchart TD
    A[Raw Mouse Input] --> B[Global Range: e.g. 900°]
    B --> C{Lock Clamp Enabled?}
    C -->|Yes| D[Clamp Output to Car Lock: e.g. 540°]
    C -->|No| E[Full 100% Output Axis]
    D --> F[vJoy Output Axis]
    E --> F
```

1. **Enable Steering Lock Clamp:** Toggle on.
2. **Global Steering Range:** Set this to the maximum steering degree configured in your game (e.g. `900°` or `1080°`).
3. **Car Steering Lock:** Set the actual physical steering lock of your current car (e.g. `540°` for GT3).
4. **Result:** vWheel Hub automatically restricts the virtual joystick axis limit to exactly match the real car's ratio (`CarLock / GlobalRange`), preventing over-rotation and ensuring 1:1 fidelity with the in-cockpit animation!

---

## ⌨️ Keyboard-Only Steering Mode

For players who prefer or need to steer using keyboard buttons (e.g. `A`/`D` or Arrow Keys) rather than a mouse:

1. Enable **"Use Keyboard Only Mode"**.
2. **Key Steer Ramp-Up Time (`ms`):** How many milliseconds it takes for the steering to ramp from center (`0%`) to maximum lock (`100%`). (Default: `200 ms`).
3. **Key Steer Ramp-Down Time (`ms`):** How quickly the wheel centers itself when you release the steer key. (Default: `150 ms`).
4. **Snap to Full Lock:** If enabled, skips smooth ramping and immediately sets the wheel to full lock on keypress.

---

## 🎯 Pro Tips for Precision Steering

> [!TIP]
> **Mouse DPI Recommendation:** We recommend setting your mouse hardware sensor to at least **1600–3200 DPI**. Higher mouse DPI provides more raw count packets per millimeter, making the virtual wheel rotation silky smooth at 1000 Hz.

> [!NOTE]
> **Centering the Wheel:** If you lose alignment or want to quickly reset your wheel straight ahead, press your assigned **Center Steering Hotkey** (default: `Space` or custom key).
