# Shifter and H-Gate

**English** | [[Русский|RU-Shifter-and-H-Gate]]

Open **Controls → Driving → Shifter** to configure sequential shifting, direct H-shifter keybindings, or Sequential → H-Gate stepping. Shifter configuration is available in both Free and PRO editions.

## Shifter modes

| Mode | How it works |
| --- | --- |
| Sequential | Uses your **Shift Up** and **Shift Down** keys from [[Key bindings\|Keybindings-and-vJoy-Mapping]] on reserved virtual buttons `B1` and `B2`. |
| H-Shifter | Maps individual keyboard or mouse keys directly to gear slots (`R`, `1–18`, plus an optional Neutral key) on dedicated virtual controller buttons. |
| Sequential → H-Gate | Steps through `R ↔ N ↔ forward gears` using your existing **Shift Up** and **Shift Down** keys while emitting the corresponding H-shifter output buttons, plus an optional Neutral shortcut key. |

## Templates and quick setup

- **Gearbox templates:** Choose a preset for 5/6/7/8-speed cars, Truck 12-speed (`6 + Range`), Truck 16/18-speed (`R, C, 1–6 + Range & Splitter`), or Direct 12/16/18-speed transmissions. Already-assigned keys are preserved when switching templates.
- **Numpad H-Gate preset:** In **H-Shifter** mode, click **Numpad H-Gate preset** to bind `Num 0` to Neutral, `Num 1` to Reverse, and `Num 7/4/8/5/9/6/3/2` to gears `1–8` in one click.
- **Automatic output buttons:** Enabled by default. Automatically assigns free virtual controller buttons starting at `B3`, skipping reserved `B1–B2` and existing custom virtual buttons to prevent conflicts.
- **Truck Range & Splitter:** Shown automatically when a truck template is selected or enabled. Supports **Toggle** or **Hold** behavior and optional automatic Range/Splitter stepping in **Sequential → H-Gate** mode.

## Live preview and in-game binding

The **Gate layout** diagram on the right responds to your assigned shift and gear keys both while driving and in local preview without starting the hub. It highlights the active gear, Neutral gap transitions (`N`), and Range/Splitter states.

- The active gear is also shown in the bottom output monitor.
- To bind gears inside a game, use **Controls → In-game binding**, which lists your assigned shifter buttons for one-click output tests.

## Advanced settings

Expand **Advanced settings** when you need fine-grained control:

- **Automatic output buttons (off):** Reveals the custom slot editor (up to 24 slots, custom labels, Reverse/Forward direction, reordering, and manual button numbers).
- **Gear activation:** **Latch** (stays in gear, with optional return to Neutral on repeat press), **Hold** (active while held), or **Pulse** (`20–1000 ms`).
- **Neutral gap between gears (`0–300 ms`):** Brief pause in Neutral when switching directly from one gear to another (`30–60 ms` helps games like BeamNG, AC, and ETS2 register direct gear changes).
- **Minimum shift pulse (`ms`)** and **Shift debounce (`ms`):** Ensures fast sequential clicks are not missed and prevents accidental double shifts.
