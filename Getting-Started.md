# Getting started — Windows and Linux

**English** | [[Русский|RU-Getting-Started]]

## Requirements

- Windows 10/11 x64 or a regular Linux x64 desktop. Ubuntu/Debian and Fedora are the primary Linux verification targets; other distributions depend on available capabilities.
- Mouse, keyboard and a graphical session. Steam Deck/SteamOS are outside the current acceptance target.
- Windows and Linux archives include .NET; no separate runtime installation is needed. Building from source requires the .NET 10 SDK.
- Windows: the driver for your selected virtual controller. Linux: access to `/dev/uinput`, mouse/keyboard event devices under `/dev/input`, and native graphics/font libraries. Bundled .NET does not replace those libraries.

## 1. Extract and launch

The interface includes English, Russian, German, Spanish, French and Brazilian Portuguese. Choose a language in the top-right menu or Settings → General.

Dashboard lets you choose whether unlocking the cursor keeps all controls active, pauses mouse steering, or pauses all controls. These choices are separate from window-switching and PRO game-menu behavior.

Extract the **entire** archive for your OS into a separate writable folder. Do not run from inside the ZIP or copy only the executable.

**Windows:** open `vWheelHub.exe` as your normal user.

**Linux:** open a terminal in the extracted folder:

```bash
chmod +x ./vWheelHub ./app/vWheelHub
./vWheelHub
```

Run without `sudo`. System changes request permission separately. For `Permission denied`, check the execute bit and whether the folder is on a `noexec` mount.

## 2. Select a profile and prepare the game (PRO)

Automatic detection is on by default: launch the game and the hub selects its context. With unsaved edits it offers a switch. You can also choose the game profile manually in **Profiles**. On **Dashboard**, **Prepare game** appears when preparation is available for the current context. You do not need to start controls first. The button can be absent if configuration is already complete.

The hub explains the required changes and asks for confirmation. On Windows it can download a verified installer for the selected driver and open its normal UAC installation flow. On Linux it can prepare uinput and access to selected input devices; ambiguous device lists require your choice. Another device must not silently replace a remembered selection.

If a game needs to close, the hub asks first. After waiting for normal closure it may force termination, so save your session beforehand. You can defer a restart or session re-login; preparation progress is saved.

![Prepare game is available before starting the hub; opening diagnostics is a separate action.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/dashboard-en.png)

*Prepare game is available before starting the hub; opening diagnostics is a separate action.*

## 3. Check the virtual device

**Open device diagnostics** only opens **Controls → Output Devices**. Press **Check device** to check. Probing does not install a driver or copy DLLs; repairs are separate, confirmed actions. The hub selects its configured vJoy output; do not assume device ID 1.

In Free, use the available diagnostics and explicit output configuration tools; unified game preparation and telemetry are PRO features. Free has a separate LMU input-compatibility setting.

![Device diagnostics: open the page, then run the probe explicitly.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/output-en.png)

*Device diagnostics: open the page, then run the probe explicitly.*

## 4. Launch the game and verify

Start hub controls and exercise steering, throttle and brake in the bottom monitor. Launch the game; **in-game axis and button assignments remain manual**. Select the virtual controller and bind steering, throttle, brake and gears. For an inverted axis, check both game and hub inversion settings.

For AC, ACC, EVO and LMU on Linux, prepare when prompted, then launch from Steam normally and keep the hub open. The telemetry helper starts automatically. Initial acceptance targets a normal Steam installation; Flatpak Steam is unverified. See [[games and plugins|Game-Compatibility-and-Plugins]].

Configured/waiting for game or data is normal before loading a car. Full readiness requires accessible controls, observed movement of all three axes and live telemetry from the same game. The monitor cannot prove your in-game assignments; verify them yourself.

## Rollback and window startup

**Rollback preparation** reverts tracked changes only when affected files have not changed since preparation. Later user edits are preserved; shared packages and drivers are not automatically uninstalled.

**Settings → General** contains language and window behavior. Starting controls on app launch, starting minimized and tray options are separate and off by default. Startup does not capture the cursor. Without a usable tray the window remains on the taskbar. These options do not register OS-login autostart.

![General settings: language and optional startup/window behavior.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/settings-en.png)

*General settings: language and optional startup/window behavior.*

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.
