# Throttle and brake

**English** | [[Русский|RU-Pedal-Dynamics]]

Open **Controls → Axis controls → Throttle**, **Brake** or **Clutch**. Timing fields show seconds; percentage fields show `%` with the value. Screenshot values illustrate one profile, not universal recommendations.

## Pedal progression

A key is binary, while the hub changes axis output gradually. **Fast press boundary** splits travel into fast and slow segments. **Attack Fast** and **Attack Slow** set their durations; **Release Decay** controls release. Boundary and duration are distinct settings. Timing uses delta-time rather than the game's frame count. **Estimated Full Press Time** shows the combined duration of the normal fast and slow press segments in seconds; use it to compare pedal timing.

**Turbo Attack** controls accelerated pressing when both assigned pedal keys are held. Throttle's **Brake Cut Rate** controls its cut when braking. Read each field's own description for its meaning.

**Linearity** behaves consistently across throttle, brake and steering: `1.00` is linear, higher is gentler initially, lower is more responsive initially. Enable inversion if your chosen game binding requires the opposite direction. Inversion and range calibration affect actual output in the monitor; the graph shows only the 0–100% response.

![Throttle: linearity, segment timing and the output curve.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/throttle-en.png)

*Throttle: linearity, segment timing and the output curve.*

![Brake uses the same layout and units as throttle.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/brake-en.png)

*Brake uses the same layout and units as throttle.*

## Helpers

TC is below throttle settings; ABS is below brake settings. The note about ABS and Trail Braking appears beside ABS. These telemetry options are PRO features and unavailable for unsupported games. See [[telemetry helpers|Telemetry-Helpers]].

Watch the bottom monitor, then verify the actual game bindings. Changing a boundary should not create revert arrows on neighboring settings whose values have not changed.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.
