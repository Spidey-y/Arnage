# Changelog

## 1.5.3

### Fixed
- **Standings, race gaps:** gaps are now measured live. Arnage notes when every car passes 200 points around the lap, and the gap is how long ago the car ahead passed the point the car behind just reached. They used to come from the game's time behind the leader, which only changes at the timing lines and is measured against the overall leader, so they updated late and could be wrong when a faster class had lapped some cars but not others. Standings also get every overlay update again.
- **Standings, practice and qualifying:** the gap column shows each car's best lap against the class leader's, not against the car just ahead. Its header reads "Gap" outside races.
- **Lap timing:** the predicted lap is based on your best lap this session, not your all-time best. It stays blank until you set a clean lap in the session.
- **Laps the game refuses:** a lap that LMU does not count is no longer recorded as valid, so it can't become your best lap. Arnage now waits for the game to score each lap and follows its verdict.
- **Inputs, pit limiter:** the rev bar blinks again with the limiter on. It stayed solid when Windows animation effects were turned off.

## 1.5.2

### Fixed
- **Voice to chat:** the start of your message could be cut off, which led to wrong words. The microphone opened only after the start beep, about 0.35 seconds after you pressed the button. It now opens as you press, before the beep, so you can start talking straight away.

## 1.5.1

### Fixed
- **Voice to chat:** the wheel could stop responding, with no beep and no way to assign a button, when both a voice button and a dismiss button were bound to it. This started in 1.5.0.
- **Sector colours:** green is now your best sector of this session, not your all-time best. This applies to Lap timing and the track map. The Delta chips compare with your session best too, or with your class's best if that is the delta's reference.

### Performance
- **Memory:** the speech model, about 1.2 GB, is freed after 5 minutes without a voice message. It loads again while you speak.
- **CPU:** about 19% less than 1.5.0 with the overlay running, measured with demo data on one PC.
- **Update rates:** Standings, Damage and Track map now update up to 30 times a second, and Relative, Fuel and Weather up to 10. The other widgets still follow your update rate setting.
- **Main window:** it gets up to 10 updates a second, and none while minimised. The overlay slows down while it is hidden in the menus.

## 1.5.0

### Added
- **Voice confirm widget:** a new widget that shows the message you just dictated with a countdown, so you can check it on screen. Press the voice button again to send it. It has settings for the width, background opacity, title, font size and weight, timer size and weight, the countdown bar (toggle, height, opacity) and the hint.
- **Voice to chat:** "Confirm with" now offers *Read aloud*, *On-screen widget* or *Both*.
- **Voice to chat:** a dismiss key and wheel button. While a message waits for confirmation, pressing it drops the message at once instead of waiting for the countdown. Nothing is sent.
- **Delta:** three chips (S1, S2, S3) under the bar show the time you gained or lost in each sector against your reference.
- **Track map:** choose which sessions light up the sectors (practice, qualifying, race) and for how long. Your own car has a ring in your class colour, and class leaders wear a small crown.
- **Input trace:** the rev bar flashes blue or yellow while the pit limiter is on, or not at all. It is a setting.

### Changed
- **Sector colours:** purple is now the best sector of your class in the session, taken from every car's laps, not only yours. Green is still your personal best and yellow is slower.
- **Lap timing:** the sector tiles are the same size as the Delta chips.
- **Flags:** banners stack upward from the widget's position, so a new flag no longer covers what is below it.
- **Settings:** 108 widget settings in total.

### Fixed
- **Flags:** in a race the chequered flag waits for your own finish, instead of appearing a lap early when the leader finishes.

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
