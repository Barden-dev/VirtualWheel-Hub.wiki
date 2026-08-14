# ⌨️ Keybindings & vJoy Axis Mapping

> 🌐 **Language / Язык:** **English** | [[Русский|Keybindings-and-vJoy-Mapping-RU]]

**vWheel Hub** provides an intuitive dual-slot keybinding system and granular control over vJoy axis output ranges and inversions.

---

> 📸 **Screenshot Placeholder:**
> *Keybindings configuration page showing primary and secondary key slots, and vJoy Axes page with Min/Max limit boxes.*

---

## ⌨️ Dual-Slot Keybinding System

Every control action in vWheel Hub supports **two simultaneous keybindings** (Key 1 and Key 2), allowing you to assign both keyboard keys and mouse buttons to the same action.

### Available Keybindings:

| Action | Function | Example Bindings |
| :--- | :--- | :--- |
| **Gas (Throttle)** | Main throttle key with physical Attack & Decay dynamics. | `W` or `Left Mouse Button` |
| **Brake** | Progressive brake pedal key. | `S` or `Right Mouse Button` |
| **Shift Up** | Triggers virtual vJoy Button 1 to upshift gears in-game. | `E` or `Mouse Forward / XButton2` |
| **Shift Down** | Triggers virtual vJoy Button 2 to downshift gears in-game. | `Q` or `Mouse Back / XButton1` |
| **Steer Left / Right** | Steers the wheel in Keyboard-Only mode. | `A` / `D` or Arrow Keys |
| **Center Steering** | Instantly resets the steering angle back to 0° dead-center. | `Space` or `Delete` |
| **Toggle Hub Active** | Global system hotkey to enable or pause the vWheel Hub processing engine. | Custom Hotkey or UI Toggle |
| **Toggle Mouse Lock** | Locks or releases the mouse cursor inside the active game window. | `End` or `Backspace` |

### How to Rebind Keys:
1. Navigate to the **Key Bindings** tab.
2. Click on the button for the slot you wish to change.
3. Press any key on your keyboard or mouse button.
4. To clear a keybinding, press `Escape` or click the clear icon.

---

## 🕹️ vJoy Axis Mapping & Inversion

On the **vJoy Axes** tab, you can inspect and customize how mathematical calculations are mapped to the virtual joystick's output ranges.

Different racing titles and game engines interpret joystick axis ranges differently:
* **Standard DirectInput Range:** `-32768` to `+32768` (used in most universal games).
* **0 to 32768 Range:** Some games (like *Le Mans Ultimate*) calibrate steering from `0` to `32768`.
* **Split Pedal Ranges:** For example, in *Assetto Corsa Competizione*, gas and brake may use ranges like `-16384` to `+32768` or `-16384` to `+16384`. In *LMU*, throttle may use `16384` to `32768` with brake using `0` to `16384` (Inverted).

### Axis Settings:

* **Steering Axis (X):**
  * `OutSteerMin` & `OutSteerMax`: Minimum and maximum axis limits.
  * **Invert Steering:** Inverts steering direction if your game expects reversed input.
* **Gas Axis (Y):**
  * `OutGasMin` & `OutGasMax`: Output range limits.
  * **Invert Gas:** Inverts throttle polarity.
* **Brake Axis (Z / Rz):**
  * `OutBrakeMin` & `OutBrakeMax`: Output range limits.
  * **Invert Brake:** Inverts brake polarity (essential for games that register resting pedals as full brake).

> [!TIP]
> If a car is stuck braking or accelerating when you are not touching any keys, check the **Invert Brake** or **Invert Gas** checkbox, or adjust the Min/Max bounds to match your game's input calibration.
