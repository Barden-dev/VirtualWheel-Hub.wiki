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

| Action | Purpose | Default / Suggested |
| :--- | :--- | :--- |
| **Gas (Throttle)** | Main throttle key with physical Attack & Decay dynamics. | `W` or `Up Arrow` |
| **Brake** | Progressive brake pedal key. | `S` or `Down Arrow` |
| **Shift Up** | Triggers virtual vJoy Button 1 to upshift gears in-game. | `E` or `Right Mouse Button` |
| **Shift Down** | Triggers virtual vJoy Button 2 to downshift gears in-game. | `Q` or `Left Mouse Button` |
| **Steer Left / Right** | Steers the wheel in Keyboard-Only mode. | `A` / `D` |
| **Center Steering** | Instantly resets the steering angle back to 0° dead-center. | `Space` |
| **Toggle Hub Active** | Global system hotkey to enable or pause the vWheel Hub processing engine. | `F8` or `Pause Break` |
| **Toggle Mouse Lock** | Locks or releases the mouse cursor inside the active game window. | `F7` or `Middle Mouse Click` |

### How to Rebind Keys:
1. Navigate to the **Key Bindings** tab.
2. Click on the button for the slot you wish to change.
3. Press any key on your keyboard.
4. To clear a keybinding, press `Escape` or click the clear icon.

---

## 🕹️ vJoy Axis Mapping & Inversion

On the **vJoy Axes** tab, you can inspect and customize how raw mathematical calculations are mapped to the virtual joystick's output ranges:

```mermaid
flowchart LR
    A[Engine Math Output: -32768 to +32768] --> B[Linear Remapper]
    B --> C[Axis Inversion Check]
    C --> D[vJoy Virtual Device #1 DirectInput Stream]
```

### Axis Customization:

* **Steering Axis (X):**
  * Output Range: `OutSteerMin` to `OutSteerMax` (default: `-32768` to `+32768`).
  * **Invert Steering:** Inverts direction if your game expects reversed axes.
* **Gas Axis (Y):**
  * Output Range: `OutGasMin` to `OutGasMax` (default: `-32768` to `+32768`).
  * **Invert Gas:** Inverts throttle polarity.
* **Brake Axis (Z / Rz):**
  * Output Range: `OutBrakeMin` to `OutBrakeMax` (default: `-32768` to `+32768`).
  * **Invert Brake:** Inverts brake polarity (crucial for games that expect 100% resting brake axes).

> [!TIP]
> If a game shows full brake or gas when you are not pressing any keys, simply toggle the corresponding **Invert Gas** or **Invert Brake** checkbox!
