# ⚡ Pedal Dynamics (Gas & Brake)

> 🌐 **Language / Язык:** **English** | [[Русский|Pedal-Dynamics-RU]]

In real race cars, throttle and brake pedals are progressive analog mechanisms with springs, dampers, and hydraulic load cells. On a keyboard, keys are binary (either 100% pressed or 0% released).

**vWheel Hub's Pedal Dynamics Engine** simulates realistic pedal inertia and modulation with multi-stage attack curves, decay rates, instant cutoffs, and non-linear gamma curves.

---

> 📸 **Screenshot Placeholder:**
> *Gas Logic and Brake Logic configuration tabs showing Attack, Decay, Threshold, and Gamma sliders.*

---

## 🟢 Gas (Throttle) Dynamics

When you press the Gas key on your keyboard, the throttle does not jump instantly to 100% (which would cause severe wheelspin). Instead, it travels through customizable stages:

```mermaid
flowchart LR
    A[Key Pressed] --> B[Fast Attack: 0% ➔ Threshold]
    B --> C[Slow Attack: Threshold ➔ 100%]
    D[Key Released] --> E[Decay Rate ➔ 0%]
    F[Brake Pressed] --> G[Instant Throttle Cutoff]
```

### Gas Configuration Parameters

| Parameter | Function & Mechanics |
| :--- | :--- |
| **Gas Threshold** | The split point percentage where throttle progression transitions from Fast Attack to Slow Attack (e.g. `0.40` = 40% throttle). |
| **Fast Attack** | Rate of initial throttle buildup up to the Threshold. Provides snappy initial engine response out of slow corners. |
| **Slow Attack** | Slower progressive climb rate after passing the Threshold. Allows smooth throttle feathering at the limit of rear traction to prevent snap power-oversteer. |
| **Turbo Attack** | Maximum acceleration climb rate used when the dedicated Turbo Gas modifier key is held. |
| **Gas Decay** | Speed at which throttle returns to 0% when you release the key (simulates mechanical throttle return spring tension). |
| **Instant Cut** | Fast throttle reduction triggered immediately when the Brake key is pressed while gas was applied (safety cutoff). |
| **Gas Gamma** | Non-linear throttle response curve exponent. Values greater than `1.0` provide finer precision in low throttle ranges. |

---

## 🔴 Brake Dynamics

Braking is crucial for competitive lap times. vWheel Hub's progressive brake model delivers initial bite for heavy straight-line braking, while smoothing the final percentage to help prevent tire lockup.

### Brake Configuration Parameters

| Parameter | Function & Mechanics |
| :--- | :--- |
| **Brake Threshold** | Percentage threshold where initial heavy braking transitions into fine modulation (e.g. `0.60` = 60% braking force). |
| **Fast Attack** | Initial brake application speed to quickly reach braking pressure. |
| **Slow Attack** | Slower buildup rate past the Threshold to give you time to manage deceleration before tires lock up. |
| **Brake Decay** | Rate at which brake pressure is released when you let go of the brake key. |
| **Brake Gamma** | Non-linear brake curve exponent. Values greater than `1.0` make pedal travel progressively firmer. |
