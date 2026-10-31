# Troubleshooting and FAQ

**English** | [[Русский|RU-Troubleshooting-and-FAQ]]

## The application does not launch

Extract the entire current archive for your OS and x64. .NET is bundled; do not run the DLL through an unrelated installed `dotnet`. On Linux, open a terminal in the folder, run `chmod +x ./vWheelHub`, then `./vWheelHub`. A missing `.so` needs the corresponding distribution library. A display error requires launching from a graphical session rather than SSH without graphics. Send the complete error instead of installing packages at random.

## Linux device access is unavailable

Run as your normal user. In PRO, use preparation and confirm its explained changes; it may request polkit and a session re-login/reboot. Check the selected mouse and keyboard. If a saved device is disconnected or replaced, choose explicitly; silent substitution is not intended. Free requires prepared access to uinput and input events.

Do not use `chmod 777` to expose `/dev/input` to everyone: keyboard access includes password input. Built-in preparation uses access for the active local session.

## Windows driver or DLL is missing

Open **Controls → Output Devices**, run the probe and use the offered explicit repair/preparation action. Probing itself does not copy DLLs or install drivers. Confirm only the expected installation wizard. Complete a requested restart, then check again. Another application may hold a busy vJoy device; close it.

![Run the probe explicitly before choosing a repair.](https://raw.githubusercontent.com/wiki/Barden-dev/VirtualWheel-Hub/images/output-en.png)

*Run the probe explicitly before choosing a repair.*

## Preparation finished but telemetry is missing

Configuration checks and process state are distinct from live data. Load a car, inspect freshness in **Settings → Game connection** and check [[game support|Game-Compatibility-and-Plugins]]. For AC/ACC/EVO/LMU Linux, keep the hub open, launch through normal Steam and check Protontricks availability. Flatpak Steam is unconfirmed. A helper in another Proton prefix cannot see the game's shared memory.

## Saving is requested after returning a value

Check for other edits and explicit inheritance overrides. A numeric change and return alone should not leave unsaved state. If reproducible, report the profile, field and exact steps.

## Rollback refused to change a file

If a file changed after preparation, the hub preserves those edits instead of replacing them with an older copy. Keep backups until differences are understood. Shared packages and drivers are not automatically uninstalled by rollback.

## The monitor moves but the car does not

The monitor shows hub output. Select the virtual device and assign axes/buttons inside the game separately. Check inversion, ranges and the active profile.

## No audio or tray icon

Check master level, channel mode/volume and audition. Audition does not confirm live telemetry. Linux tray behavior requires a StatusNotifier host and `dbus-send`; without them the window should remain accessible on the taskbar.

## What to report

Include build version/edition, OS (on Linux: distribution, Wayland/X11, Steam installation type and Proton version), game/profile/output, reproduction steps, diagnostics and terminal error text. Do not include passwords or personal data. Check anti-cheat and league rules with the game/organizer; the hub cannot guarantee acceptance in every online mode.

---

Screenshots show the current PRO interface in preview mode, without connected devices or a running game. Values are examples, not evidence of hardware or game compatibility. Some features are absent in Free.

## Controls pause when switching windows

Dashboard → Switching windows independently configures pausing controls and releasing the cursor. Game menus is a separate PRO group that requires known menu telemetry. Turning off menu suspension does not disable the window-switching policy. After returning, release held bound keys when the status requests it.
