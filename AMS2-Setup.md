# Automobilista 2 — vWheelHub 2.0

[[Русский|RU-AMS2-Setup]]

Launch AMS2 once to create its profile. In PRO use Dashboard → Prepare Game;
review the proposed changes. Manual fallback: Options → System → Shared Memory
→ Project CARS 2. No manual UDP setup is needed. On Linux preparation also
starts the Proton helper. Native Steam is the initial target; Flatpak and
SteamOS are unverified.

Start the hub and assign steering, throttle, brake and gears to a custom wheel
inside the game. Calibrate the wheel in the game. Telemetry reception does not
confirm correct input assignments.

Enable ABS in brake settings and TC in throttle settings. Drive straight above
30 km/h, release both pedals and coast steadily for about one second. Learned
wheel data is remembered per car/class/game build. Another car/build may relearn.
The header, Dashboard and telemetry page show learning, readiness, unavailable
data, input suspension and actual reduction. Enabled does not mean intervening.
No usable calibrated wheels, menus, reverse and low speed prevent intervention.

TC audio is supported. Front/rear lateral slip audio is unavailable for AMS2.
This rolling calibration is separate from adaptive grip learning in other
providers. ABS and synthetic trail braking are mutually exclusive.

The owner tested controls and reports working ABS/TC in Linux AMS2 Demo. Full
game, other desktops and audible TC acceptance are separate. If an old helper
requests an update, repeat Prepare Game from the matching new PRO package.
