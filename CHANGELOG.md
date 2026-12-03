# Changelog

## 1.2.10

- Blocked Hypothermia damage from custom Smoke Grenade clouds.

## 1.2.9

- Fixed NVG light flickering by including the wearer parent in its initial client spawn.

## 1.2.8

- Enforced the configured two-minute Smoke Grenade cloud lifetime.

## 1.2.7

- Blocked SCP-244 cold and movement effects inside custom Smoke Grenade clouds.

## 1.2.6

- Reduced NVG client-light update traffic to prevent flickering.

## 1.2.5

- Changed the NVG light to use continuous owner-only position updates, ensuring it follows the wearer.

## 1.2.4

- Improved the Night Vision Goggles light attachment so it continues following the wearer.
- Changed the Night Vision Goggles model to SCP-1344.

## 1.2.3

- Added Night Vision Goggles with a wearer-only green client-side light.

## 1.2.2

- Smoke clouds now last two minutes by default.

## 1.4.1

- Fixed Smoke Grenade tracking so thrown smoke grenades create their smoke cloud correctly.

## 1.4.0

- Added the Smoke Grenade. It uses the flashbang model and creates a harmless SCP-244-style smoke cloud.
- The Chaos Hacking Tool can now close open doors as well as open closed ones.
- The Chaos Hacking Tool can open locked locker chambers.
- Hacking now cancels if the player moves away during the countdown.
- Added `hacking_move_cancel_distance` to the configuration.

## 1.3.2

- Added the Chaos Hacking Tool.
- Added the Shank using the SCP-1509 model.
- Updated the Tazer, Defibrillator, and Bandage behaviour.
