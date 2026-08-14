# 📁 Profile System & Sharing

> 🌐 **Language / Язык:** **English** | [[Русский|Profile-System-RU]]

**vWheel Hub** features a modern 4-tier hierarchical profile inheritance architecture, full real-time **Undo / Redo** history, and an ultra-compact **Share Code** codec.

---

> 📸 **Screenshot Placeholder:**
> *Context Selector bar (Game ➔ Class ➔ Car) and the Profile Export/Import Dialog with Share Code field.*

---

## 🌳 4-Tier Hierarchical Inheritance

Different games, car classes, and individual models require tailored setups. For example, a **Ferrari 499P (Hypercar)** in *Le Mans Ultimate* demands different steering lock and pedal curves compared to a **Porsche 911 GT3 R** in *Assetto Corsa Competizione*.

Instead of duplicating entire configuration files, vWheel Hub resolves settings hierarchically:

```mermaid
graph TD
    U["1. Universal Profile (Base fallback for all sims)"]
    G["2. Game Context (e.g. Le Mans Ultimate)"]
    C["3. Car Class (e.g. Hypercar / GT3 / LMP2)"]
    M["4. Car Model (e.g. Ferrari 499P)"]

    U --> G --> C --> M
```

### How Cascading Overrides Work:
1. **Fallback Resolution:** When you drive a specific car, vWheel Hub first checks if you customized a setting for that **Car Model**.
2. If that value is untouched, it seamlessly inherits the setting from the **Car Class**.
3. If the class has no override, it falls back to the **Game Context**.
4. If the game has no override, it uses your global **Universal Profile**.

> [!TIP]
> You only need to configure base sensitivities once in **Universal**. Then, simply override specific values (like Steering Lock or Traction Control) for individual cars!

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
