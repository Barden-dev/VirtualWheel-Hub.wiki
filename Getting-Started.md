# Getting started

**English** | [[Русский|RU-Getting-Started]]

## Requirements

- Windows 10/11 x64 or Linux x64. Linux builds are experimental; Flatpak Steam and SteamOS compatibility is not confirmed.
- Mouse and keyboard. Downloadable archives already include .NET (no separate runtime installation is needed; building from source requires the .NET 10 SDK).
- Windows requires [vJoy](https://github.com/jshafer817/vJoy/releases). Linux requires access to `/dev/uinput` and input devices.

## 1. Extract and launch

Extract the entire archive. Keep the `app` folder beside the launcher.

**Windows:** run `vWheelHub.exe`.

**Linux:** open a terminal in the extracted folder and run without `sudo`:

```bash
chmod +x ./vWheelHub ./app/vWheelHub
./vWheelHub
```

## 2. Set up controls

Choose a profile in **Profiles**. Use **Universal** for a game without a dedicated profile.

- **Controls → Input devices:** choose your mouse and keyboard.
- **Controls → Axis controls:** tune steering, throttle and brake.
- **Controls → Key bindings:** assign gears, cursor locking and extra buttons.
- **Dashboard → Open device diagnostics:** check the virtual wheel and follow the offered setup steps.

![Dashboard](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/dashboard-en.png)

## 3. Connect the game

Start the hub and assign the virtual axes and buttons in the game's control settings. Check steering, throttle, brake and gears.

PRO offers **Prepare game** on Dashboard for supported games. Then check incoming data in **Settings → Game connection**. On Linux, keep the hub open after preparation and launch the game from Steam normally.

[[Game compatibility and setup|Game-Compatibility-and-Plugins]]

## Window and cursor

Dashboard contains cursor-unlock and window-switching behavior. **Settings → General** contains language, application startup and tray options.

![General settings](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/settings-en.png)
