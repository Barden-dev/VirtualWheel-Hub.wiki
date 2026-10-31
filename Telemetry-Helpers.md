# Telemetry helpers — ABS and TC

**English** | [[Русский|RU-Telemetry-Helpers]]

Telemetry helpers are PRO features and need a supported game integration. Unsupported simulators must not allow telemetry-dependent options to be enabled. A detected process alone does not supply wheel data.

## ABS — brake

Open **Controls → Axis controls → Brake** and scroll to ABS. The helper reduces braking when wheel lock is detected. Threshold, cut/recovery rates and minimum speed set its response. This is the hub's external assist, not the car's built-in ABS switch.

ABS and synthetic Trail Braking are mutually exclusive. Enabling Trail Braking disables ABS; the explanation sits beside the ABS toggle.

![ABS settings and the Trail Braking note are grouped together.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/brake-helper-en.png)

*ABS settings and the Trail Braking note are grouped together.*

## TC — throttle

Open **Controls → Axis controls → Throttle** and scroll to TC. Wheelspin threshold sets when intervention begins; maximum throttle reduction limits the cut relative to pedal input, rather than setting a target throttle position. Cut and recovery rates set smoothness.
![TC is grouped with throttle and uses the same numeric-field layout.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/throttle-helper-en.png)

*TC is grouped with throttle and uses the same numeric-field layout.*

## Menu behavior

On Dashboard, PRO can suspend controls and automatically release the cursor in game menus when the integration supplies the required game-state data. These options are separate from the hold-to-unlock shortcut.

## Verify data first

In **Settings → Game connection**, check telemetry freshness after loading a car. BeamNG OutGauge speed alone is insufficient for ABS/TC; use the full mod stream. Slip audio, speed-sensitive steering and menu behavior also depend on available data, but need different signals. Games do not all supply the same data.

Grip learning and its cache relate to a particular car and conditions. After changing tires or physics, do not assume previous learning still fits. In **Settings → General**, cache management can reset the current car (ABS and TC), all ABS data, all TC data or the entire learning cache. Folder buttons open ABS, TC or the common cache directory for inspection. Resets require confirmation and cannot be undone.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.

## AMS2 2.0

See [[AMS2-Setup]] for coasting calibration and live status. TC audio is supported; lateral axle-slip audio is unavailable. Rolling calibration is separate from adaptive grip learning.
