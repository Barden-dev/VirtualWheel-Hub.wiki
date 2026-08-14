# 📡 Telemetry Helpers (ABS, TC & Speed Sensitivity)

> 🌐 **Language / Язык:** **English** | [[Русский|Telemetry-Helpers-RU]]

In modern sim racing titles, telemetry provides a high-speed data stream representing individual tire rotational speeds, suspension travel, vehicle speed, and wheel slip angles.

**vWheel Hub Pro** leverages live game telemetry to drive intelligent driver assist algorithms: **Telemetry ABS**, **Traction Control (TC)**, and **Speed-Sensitive Steering**.

---

> 📸 **Screenshot Placeholder:**
> *Telemetry Helpers configuration cards showing ABS Helper, TC Helper, and Speed-Sensitive Steering sliders.*

---

## 🛑 Telemetry ABS Helper (Anti-Lock Braking)

When braking on mouse/keyboard without physical pedal feel, it is easy to accidentally lock the front or rear tires, resulting in flat spots, understeer, and loss of control.

The **ABS Helper** monitors the rotational speeds of all 4 tires in real time:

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

| Parameter | Function & Mechanics |
| :--- | :--- |
| **Enable ABS Helper** | Toggles the active telemetry ABS algorithm. *(Note: Mutually exclusive with Synthetic Trail Braking).* |
| **ABS Slip Threshold** | The tire slip ratio percentage where ABS intervention triggers (e.g. `0.10` = activates when wheel rotational lock exceeds 10% slip). |
| **ABS Min Scale** | The lowest allowable brake pressure multiplier floor during active intervention (prevents ABS from dumping 100% of your brake pressure). |
| **ABS Min Speed** | Vehicle speed threshold (in km/h) below which the ABS helper is deactivated, preventing interference when stopped on pit road or grid starts. |

---

## ⚡ Telemetry TC Helper (Traction Control)

The **TC Helper** continuously compares the rotational velocity of the driven wheels against the car's ground velocity.

When you apply throttle too aggressively on corner exits or low-grip surfaces, the TC Helper smoothly scales down the throttle axis to restore grip without inducing severe power slides.

### TC Helper Parameters

| Parameter | Function & Mechanics |
| :--- | :--- |
| **Enable TC Helper** | Toggles telemetry-based traction control modulation. |
| **TC Slip Threshold** | Amount of wheelspin tolerated before intervention begins (e.g. `0.05` = 5% wheelspin). |
| **TC Min Scale** | The lowest throttle floor percentage during active intervention, preventing the engine from cutting out completely. |
| **TC Min Speed** | Speed threshold below which launch wheelspin is permitted. |

---

## 🏎️ Speed-Sensitive Steering

At high speeds (e.g. 250 km/h down long straights), small mouse twitches could unsettle the car. At slow hairpin speeds (30 km/h), you need full lock rotation.

**Speed-Sensitive Steering** dynamically scales your mouse sensitivity according to current vehicle telemetry speed:

```mermaid
graph LR
    Zero[Low Speed: 100% Sensitivity] --> Ramp[Intermediate: Linear Scaling] --> High[High Speed: Min Multiplier Floor]
```

### Parameters

* **Speed Sens Min Speed:** Speed where sensitivity reduction begins.
* **Speed Sens Max Speed:** Speed where maximum sensitivity reduction is reached.
* **Speed Sens Min Multiplier:** Lowest sensitivity multiplier ratio applied at top speed.

---

> [!TIP]
> **Pro Tip:** If your car already has built-in electronic ABS / TC in the simulator setup (e.g. GT3 cars in ACC or LMU), you can use either the in-game electronics, vWheel Hub's telemetry helpers, or combine them for maximum stability!
