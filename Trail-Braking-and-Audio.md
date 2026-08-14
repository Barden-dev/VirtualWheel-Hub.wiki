# 🏎️ Trail Braking & Slip Audio Cues

> 🌐 **Language / Язык:** **English** | [[Русский|Trail-Braking-and-Audio-RU]]

Two of the most innovative features in **vWheel Hub Pro** are **Synthetic Trail Braking** (automated progressive brake release on corner entry) and **Audio Slip Feedback** (auditory force feedback for mouse drivers).

---

> 📸 **Screenshot Placeholder:**
> *Trail Braking and Slip Audio configuration tabs with tone test buttons and threshold sliders.*

---

## 🛑 Synthetic Trail Braking

### What is Trail Braking?
In real-world motorsport, **Trail Braking** is the advanced driving technique where a driver begins heavy braking in a straight line, but as they turn the steering wheel into the corner, they progressively bleed off brake pressure. This keeps weight on the front tires to generate front grip and rotate the car into the apex without overloading the tire contact patch.

```mermaid
flowchart LR
    A[Hard Straight-line Braking: 100%] --> B[Turn Wheel into Corner Apex]
    B --> C[Synthetic Engine Calculates Steering Angle %]
    C --> D[Automatically Bleeds Off Brake to 30% ➔ 15% ➔ 0%]
    D --> E[Perfect Corner Rotation Without Lockup]
```

### Trail Braking Math & Settings

| Parameter | Recommended Value | Explanation |
| :--- | :--- | :--- |
| **Enable Trail Braking** | `On` / `Off` | Toggles synthetic trail braking. *(Mutually exclusive with ABS Helper).* |
| **TB Intensity** | `0.60` – `0.90` | How aggressively the brake pressure limit decreases as you steer deeper into the turn. |
| **TB Min Limit** | `0.10` – `0.25` | The minimum brake floor percentage allowed at maximum steering lock (e.g. `0.15` = 15% minimum trail). |
| **TB Decay** | `1500` – `3000` | Smooth transition speed at which excess brake pressure is drained as you turn in. |

---

## 🔊 Audio Slip Feedback (Auditory Force Feedback)

When racing with a high-end Direct Drive wheel, drivers feel understeer and oversteer through motor vibrations and wheel resistance. **When driving on a mouse, there is no physical Force Feedback (FFB) motor.**

**Slip Audio Feedback** solves this by providing instant, non-intrusive auditory cues whenever your tires lose grip:

```mermaid
graph TD
    A[Telemetry Tire Slip Data] --> B{Grip Status}
    B -->|Front Tires Scrubbing| C[High Tone Beep: Understeer Cue 650 Hz]
    B -->|Rear Tires Sliding| D[Low Tone Beep: Oversteer Cue 280 Hz]
    B -->|Driven Tires Spinning| E[TC Audio Beep: 500 Hz]
```

### Slip Audio Parameters

* **Understeer Tone:** High-pitch frequency (default: `650 Hz`, duration: `80 ms`). Indicates front tires are scrubbing and losing steering grip.
* **Oversteer Tone:** Low-pitch frequency (default: `280 Hz`, duration: `100 ms`). Alerts you that the rear end is stepping out into a power slide.
* **TC Tone:** Distinct mid-range beep (default: `500 Hz`, duration: `60 ms`). Notifies you that traction control has kicked in.
* **Audio Slip Min Speed:** Minimum car speed (default: `50 km/h`) before audio cues trigger.

> [!TIP]
> You can click the **"Test Tone"** button on the Slip Audio page inside vWheel Hub to preview and customize the pitch and duration to your personal preference!
