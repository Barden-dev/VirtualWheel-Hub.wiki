# ⚡ Pedal Dynamics (Gas & Brake)

> 🌐 **Language / Язык:** **English** | [[Русский|Pedal-Dynamics-RU]]

In real race cars, throttle and brake pedals are progressive mechanical devices with springs, dampers, and hydraulic load cells. On a keyboard, keys are binary (either 100% pressed or 0% released).

**vWheel Hub's Pedal Dynamics Engine** solves this problem by simulating physical pedal inertia with multi-stage attack curves, decay rates, instant cutoffs, and non-linear gamma curves.

---

> 📸 **Screenshot Placeholder:**
> *Gas Logic and Brake Logic configuration tabs showing Attack, Decay, Threshold, and Gamma sliders.*

---

## 🟢 Gas (Throttle) Dynamics

When you press the Gas key on your keyboard, the throttle does not snap instantly to 100% (which would cause severe wheelspin). Instead, it travels smoothly through customizable stages:

```mermaid
flowchart LR
    A[Key Pressed] --> B[Fast Attack: 0% ➔ Threshold]
    B --> C[Slow Attack: Threshold ➔ 100%]
    D[Key Released] --> E[Decay Rate ➔ 0%]
    F[Brake Pressed] --> G[Instant Throttle Cutoff]
```

### Gas Configuration Parameters

| Parameter | Meaning | Recommended Value |
| :--- | :--- | :--- |
| **Gas Threshold** | The percentage where throttle progression transitions from Fast Attack to Slow Attack. | `0.30` – `0.45` (30%–45%) |
| **Fast Attack** | How quickly throttle climbs in the initial phase (for fast response out of slow corners). | `1200` – `2200` |
| **Slow Attack** | Progressive climb rate after the threshold (allows fine throttle feathering on traction limits). | `400` – `800` |
| **Turbo Attack** | Maximum acceleration rate used when the dedicated Turbo Gas modifier key is pressed. | `5000`+ |
| **Gas Decay** | Rate at which throttle drops back to 0% when you release the key (simulates throttle return spring). | `1500` – `3000` |
| **Instant Cut** | Extremely fast throttle drop applied immediately when the Brake key is pressed (safety cutoff). | `10000`+ |
| **Gas Gamma** | Non-linearity exponent. Values >1.0 give more resolution at low throttle openings for precise car balance. | `1.0` (Linear) or `1.1` – `1.3` |

---

## 🔴 Brake Dynamics

Braking is crucial for setting fast lap times. vWheel Hub's progressive brake model gives you the initial fast bite needed for heavy straight-line braking, while smoothing the final percentage to prevent tire lockup.

### Brake Configuration Parameters

| Parameter | Meaning | Recommended Value |
| :--- | :--- | :--- |
| **Brake Threshold** | Percentage where initial hard braking transitions into fine modulation (e.g. `0.60` = 60%). | `0.55` – `0.70` (55%–70%) |
| **Fast Attack** | Initial bite speed to quickly reach braking pressure. | `1800` – `3000` |
| **Slow Attack** | Slower buildup past the threshold to prevent sudden lockups under heavy deceleration. | `600` – `1100` |
| **Brake Decay** | Rate at which brake pressure releases when you let go of the brake key. | `2000` – `4000` |
| **Brake Gamma** | Non-linear brake curve exponent. High values (>1.0) make brake application progressively firmer. | `1.0` – `1.2` |

---

## 🛠️ Tuning Profiles for Different Racing Disciplines

| Car Class | Recommended Gas Settings | Recommended Brake Settings | Why? |
| :--- | :--- | :--- | :--- |
| **GT3 / GT4** | Threshold `0.40`, Slow Attack `600` | Threshold `0.65`, Fast Attack `2400` | Strong initial braking with smooth corner exit traction. |
| **Formula / Prototypes** | Threshold `0.30`, Slow Attack `450` | Threshold `0.75`, Fast Attack `3200` | High downforce allows massive initial braking bite; high power requires careful throttle roll-on. |
| **Drift Cars** | Threshold `0.60`, Fast Attack `3000` | Threshold `0.50`, Fast Attack `2000` | Fast throttle response needed for initiating and maintaining slide angles. |
| **Rally / Gravel** | Threshold `0.50`, Fast Attack `2500` | Threshold `0.50`, Fast Attack `2500` | Quick pedal transitions for Scandinavian flicks and weight transfers. |
