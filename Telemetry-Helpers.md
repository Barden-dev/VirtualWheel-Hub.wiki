# 📡 Telemetry Helpers (ABS, TC & Speed Sensitivity)

> 🌐 **Language / Язык:** **English** | [[Русский|Telemetry-Helpers-RU]]

In modern professional sim racing, telemetry provides a high-speed data stream representing physical tire velocities, suspension travel, vehicle speed, and wheel slip angles.

**vWheel Hub Pro** leverages live game telemetry to run real-time driver assist algorithms: **Telemetry ABS**, **Traction Control (TC)**, and **Speed-Sensitive Steering**.

---

> 📸 **Screenshot Placeholder:**
> *Telemetry Helpers configuration cards showing ABS Helper, TC Helper, and Speed-Sensitive Steering sliders.*

---

## 🛑 Telemetry ABS Helper (Anti-Lock Braking)

When braking on mouse/keyboard without physical pedal feel, it is easy to accidentally lock the front or rear tires, resulting in flat spots, understeer, and loss of control.

The **ABS Helper** monitors the individual rotational speeds of all 4 tires in real time:

```mermaid
flowchart LR
    A[Brake Input Applied] --> B[Telemetry Engine]
    B -->|Check Tire Slip Ratio| C{Slip > Threshold?}
    C -->|Yes: Locking Up| D[Dynamically Scale Brake Pressure Down]
    C -->|No: Full Grip| E[Pass 100% Brake Pressure]
    D --> F[vJoy Brake Axis]
    E --> F
```

### ABS Helper Parameters

| Parameter | Recommended Value | Explanation |
| :--- | :--- | :--- |
| **Enable ABS Helper** | `On` / `Off` | Toggles the active telemetry ABS algorithm. *(Note: Mutually exclusive with Synthetic Trail Braking).* |
| **ABS Slip Threshold** | `0.08` – `0.14` | The slip percentage before the ABS cuts in. `0.10` means ABS activates when tire lock exceeds 10% rotational slip. |
| **ABS Min Scale** | `0.20` – `0.40` | The minimum floor percentage that brake pressure can be reduced to during active intervention (e.g., `0.25` = 25% floor). |
| **ABS Min Speed** | `10.0 km/h` | Minimum car speed for ABS to operate. Prevents ABS interference when holding the brake at a standstill in pits or starting grids. |

---

## ⚡ Telemetry TC Helper (Traction Control)

The **TC Helper** continuously compares the rotational velocity of the driven wheels against the car's true ground speed.

When you apply throttle too aggressively on corner exits or wet surfaces, the TC Helper instantly scales down the throttle axis to restore grip without inducing massive power slides.

### TC Helper Parameters

| Parameter | Recommended Value | Explanation |
| :--- | :--- | :--- |
| **Enable TC Helper** | `On` / `Off` | Toggles telemetry-based traction control. |
| **TC Slip Threshold** | `0.04` – `0.08` | How much wheelspin is tolerated before intervention begins (e.g. `0.05` = 5% wheelspin). |
| **TC Min Scale** | `0.30` – `0.50` | The minimum throttle percentage during intervention. Prevents the engine from bogging down completely. |
| **TC Min Speed** | `5.0 km/h` | Speed threshold below which launch wheelspin is permitted. |

---

## 🏎️ Speed-Sensitive Steering

At high speeds (e.g. 250 km/h down the Mulsanne straight or Kemmel straight), small mouse twitches could unsettle the car. At slow hairpin speeds (30 km/h), you need full lock rotation.

**Speed-Sensitive Steering** dynamically scales your mouse sensitivity according to current vehicle telemetry speed:

```mermaid
graph LR
    Zero[0 - 30 km/h: 100% Sensitivity] --> Ramp[30 - 200 km/h: Linear Scaling] --> High[200+ km/h: Min Multiplier e.g. 50%]
```

### Parameters

* **Speed Sens Min Speed:** Speed where scaling begins (e.g. `30 km/h`).
* **Speed Sens Max Speed:** Speed where maximum reduction is reached (e.g. `200 km/h`).
* **Speed Sens Min Multiplier:** Minimum sensitivity ratio at top speed (e.g. `0.50` = 50% sensitivity).

---

> [!TIP]
> **Pro Tip:** If your car already has built-in electronic ABS / TC in the simulator setup (e.g. GT3 cars in ACC or LMU), you can use either the in-game electronics, vWheel Hub's telemetry helpers, or combine them for maximum stability!
