# LeafPulse changelog

Every LeafPulse release, newest first. Each build adds its own entry here automatically.
Downloads for recent versions are on the [Releases](https://github.com/Aprexer/LeafPulse/releases) page.

<!-- new entries go below this line -->

## 1.1.8 — 2026-11-29
- Charging card now reads your charger over the local OCPP connection.
- The Charging card uses LeafPulse's local charger sensors in Home Assistant (sensor.leaf_charger_*) when they exist, so it keeps working without the Wallbox cloud. Setups using the Wallbox cloud integration still work as before.

## 1.1.7 — 2026-11-28
- LeafPulse now wakes up by itself. With location set to **Always**, iOS wakes the app when you leave home, when you get within 2 miles of home, and while you drive, so it's ready to record as soon as the car is on, without opening the app. Home comes from Home Assistant.
- The app checks its own settings and warns you (in the app, and once a day by notification) if Live Activities, location, notifications, Bluetooth or Background App Refresh get switched off.

## 1.1.6 — 2026-11-28
- Charging card: a locked Wallbox now shows as not plugged in, instead of as plugged in.

## 1.1.5 — 2026-11-22
- New **Charging** card: shows when a charge has finished and the estimated battery %, with the car off (Charging, Charging complete, Waiting for off-peak, Stopped early, Not plugged in). Uses Home Assistant's estimate from the energy the charger added.

## 1.1.4 — 2026-11-22
- LeafPulse naming everywhere: Home Assistant sensors are named "LeafPulse …" (entity IDs unchanged, so dashboards and automations keep working), and the widget is listed as LeafPulse.

## 1.1.3 — 2026-11-21
- Maintenance build, no app changes.

## 1.1.2 — 2026-11-21
- New app ID `com.aprexer.leafpulse` (widget `com.aprexer.leafpulse.widgets`). iOS treats this as a new app: delete older installs first, then re-enter your Home Assistant details and tap Find my vLinker.
- First version built from the private source repository by GitHub Actions.

## 1.0.10 — 2026-11-21
- Live Activity on the Lock Screen while driving, and a LeafPulse widget for the Home Screen, Lock Screen and CarPlay.

## 1.0.9 — 2026-11-20
- Cell balancing is hidden until its layout on 2018-and-later LEAFs is confirmed.

## 1.0.8 — 2026-11-20
- Fixed readings showing stale times, the VIN appearing in logs, and stuck Home Assistant uploads.
- Home Assistant charge-limit package and a battery pack override for swapped or upgraded packs.

## 1.0.7 — 2026-11-19
- Read and clear fault codes (with confirmation before clearing).
- Home Assistant dashboard card: Vehicle section (12V battery, charge counts).

## 1.0.6 — 2026-11-19
- Cell balancing, quick/normal charge counts, 12V battery and VIN; support for older LEAFs.

## 1.0.5 — 2026-11-19
- Licence and open-source notice in the app.

## 1.0.4 — 2026-11-19
- The app tells you when a new version is out.

## 1.0.3 — 2026-11-19
- Credits: made by Aprexer.

## 1.0.2 — 2026-11-19
- Battery capacity shown as kWh out of 62.

## 1.0.1 — 2026-11-19
- First release: live battery health, state of charge, cell voltages and temperatures from a vLinker MC+, sent to Home Assistant, installable from Flekstore/AltStore.
