# 📁 Profile System & Sharing

> 🌐 **Language / Язык:** **English** | [[Русский|Profile-System-RU]]

**vWheel Hub** features an intuitive 3-tier profile inheritance hierarchy (`Game` ➔ `Class` ➔ `Car`), a standalone `Universal` profile, full real-time **Undo / Redo** history, and an ultra-compact **Share Code** codec.

---

> 📸 **Screenshot Placeholder:**
> *Context Selector bar (Game ➔ Class ➔ Car) and the Profile Export/Import Dialog with Share Code field.*

---

## 🌳 3-Tier Profile Inheritance (Game ➔ Class ➔ Car)

Different games, car classes, and individual models require tailored setups. For example, a **Ferrari 499P (Hypercar)** in *Le Mans Ultimate* demands different steering lock and pedal curves compared to a **Porsche 911 GT3 R** in *Assetto Corsa Competizione*.

vWheel Hub organizes game settings into a clean **3-tier inheritance chain**:

```mermaid
graph TD
    G["1. Game Context (e.g. Le Mans Ultimate)"]
    C["2. Car Class (e.g. Hypercar / GT3 / LMP2)"]
    M["3. Car Model (e.g. Ferrari 499P)"]

    G --> C --> M
```

### How Cascading Overrides Work:
1. **Car Model Level:** When you drive a specific car, vWheel Hub first checks if you customized a setting for that specific car model.
2. **Class Level Fallback:** If that setting is untouched, it automatically inherits the value from the **Car Class** profile.
3. **Game Level Fallback:** If the class has no override, it falls back to the main **Game Context** profile.

### 🌐 Standalone Universal Profile
The **Universal** profile exists as a standalone global profile for general driving games, unlisted simulators, or when no specific game context is selected. It lets you maintain a universal keyboard/mouse preset that works across any title.

> [!TIP]
> You only need to configure base sensitivities once at the Game or Class level. Then, simply override specific values (like Steering Lock or Traction Control) for individual cars!

---

## ↩️ Real-Time Undo & Redo

Never worry about accidentally losing your fine-tuned settings:
* **Undo (`Ctrl + Z`):** Instantly reverts your last parameter modification.
* **Redo (`Ctrl + Y`):** Restores reverted changes.
* Every slider tweak, toggle change, and keybinding is tracked in an in-memory transactional history stack.

---

## 📤 Sharing Profiles (Share Codes & Files)

vWheel Hub makes sharing your setups with the sim racing community effortless.

### 1. Compact Share Codes (`VWH1-...`)
vWheel Hub features an internal compression codec:
1. Click **"Export Profile"** in the top navigation bar.
2. The app compresses the JSON profile data using **Deflate** and encodes it into a compact `VWH1-` alphanumeric string.
3. Click **"Copy Share Code"** and paste it into Discord, Reddit, or YouTube comments!

```
Example Share Code:
VWH1-eJxz9vf31TMAAQ0B/w==
```

### 2. Exporting `.vwh` Files
You can also save setup packages as `.vwh` files to backup on your PC or send directly to friends.

### 3. Importing a Profile
1. Click **"Import Profile"**.
2. Paste the `VWH1-` share code or browse for a `.vwh` file.
3. The interactive Import Dialog lets you preview the author, description, and choose whether to apply the settings to your current car, class, or a new profile!
