# Steering configuration

**English** | [[Русский|RU-Steering-Configuration]]

Open **Controls → Axis controls → Steering**. Steering, throttle and brake share one axis-controls section.

## Sensitivity and linearity

Sensitivity sets how far mouse movement turns the virtual wheel. Keyboard Steering Mode uses separate turn and return rates.

**Linearity** is the same response-curve setting for steering and pedals:

- `1.00`: linear response.
- Above `1.00`: gentler response near steering center or initial pedal travel.
- Below `1.00`: stronger initial response.

Use the slider or numeric box. The graph shows normalized response and the current point on that curve. Output-axis range, inversion and offset do not change it; see the bottom monitor for actual device output. The point is an indicator, not a drag handle for tuning. Center offset has its own numeric setting.

![Steering: sensitivity above, linearity and response graph below.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/steering-en.png)

*Steering: sensitivity above, linearity and response graph below.*

## Range and speed

Steering lock clamping relates the global range to the current car's lock. Output-axis calibration lives in **Controls → Output Devices**. Avoid applying additional in-game nonlinearity on top of your hub curve unintentionally.

Speed-sensitive steering requires supported telemetry and PRO. It does not replace baseline sensitivity when speed data is unavailable. Start linear and change one setting at a time, checking both monitor and game.

Changes belong to the selected profile. Returning a setting to its saved value should clear its unsaved-change marker. See [[profiles|Profile-System]] for revert arrows and inheritance.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.
