# Changelog

## 1.4.1

### Changed
- **Sector colours:** purple is now the best sector of the session and green is your personal best (yellow is still slower), matching timing screens elsewhere. This applies to the lap clock, the sector tiles and the qualifying track map.
- **Standings:** the time of day on track is labelled "Clock" and styled like the air and track temperatures, so it is not mistaken for the time left in the race.

### Added
- **Fuel:** a setting for the gap between the value, the bar and the laps left.

## 1.4.0

### Added
- **Lap timing:** the lap clock turns purple (your best), green (session best) or yellow (slower) for 1.5 s after you finish a sector. It can be switched off in the widget's settings.
- **Track map:** in qualifying, each sector is painted in the colour of your time for 1.5 s after you cross it. It has its own switch, and needs the sector lines learned first.
- **Fuel:** settings for the widget width and the thickness of the bars.
- **Flags:** the demo now cycles through a local yellow, a blue flag and a full course yellow so each banner can be set up without a real flag.
- **Standings:** the header shows the time of day on track, and the air and track temperatures are labelled.

### Fixed
- **Standings:** the interval to the car ahead showed "+1L" or "-" when a faster class lapped you. It is now measured on track, so it is right in multiclass.
- **Fuel:** *Add* and *Pit by* now follow a pit request or an entry into the pit lane, so pitting earlier than planned shows the right amount.
- **Flags:** the yellow banner leads with the sector (**S2**) instead of burying it on the right.
- **Standings:** the missing space in "6 drivers".
- **Tyres:** wear values are no longer bold.

## 1.3.0

First public release of Arnage, a Le Mans Ultimate overlay with voice-to-chat, forked from Mulsanne.

- Voice to chat with confirm, read-back and addressing by car number, position or who is in front, behind or just passed you.
- Wheel and button-box input for the push-to-talk trigger.
- Yellow-flag sectors painted on the track map.
- Reworked fuel and energy planner, MFD-accurate tyres and brakes, multiclass standings, richer input trace and lap timing, and compact modes for Tyres and Damage. 88 widget settings, up from 42.
- Update checking and online features removed.
