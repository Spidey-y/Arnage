<p align="center">
  <img src="assets/banner.webp" alt="Arnage: race overlay, telemetry and voice chat for Le Mans Ultimate" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Spidey-y/Arnage/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%20installer-e3101f?style=for-the-badge&labelColor=131317"></a>
  <a href="https://ko-fi.com/spidey_y"><img alt="Support me on Ko-fi" src="https://img.shields.io/badge/Support%20me-Ko--fi-ff5e5b?style=for-the-badge&labelColor=131317&logo=kofi&logoColor=white"></a>
  <img alt="MIT licence" src="https://img.shields.io/badge/Licence-MIT-24242b?style=for-the-badge&labelColor=131317">
</p>

# Arnage

**A Le Mans Ultimate overlay that you can talk to.** Press a wheel button, say what you want to tell another driver, hear it read back, confirm, and it lands in the game's chat. Around that sits a full race HUD: fuel and energy planning, multiclass standings, tyres and brakes, lap timing, flags and a live track map.

Arnage is a fork of the open-source overlay and telemetry app [Mulsanne](https://github.com/fstabber/mulsanne), with **voice-to-chat** as the headline addition. Everything else listed here is also new on top of it.

> **Credit where it is due.** The overlay, telemetry, lap recording and results are the work of [Szymon Polny](https://github.com/fstabber/mulsanne) and the Mulsanne contributors. Arnage is an unofficial fork under the same MIT licence. This repository is the showcase and the download page.

https://github.com/user-attachments/assets/4a721eb8-2cdf-4a82-ac39-00e3b6adb477

<p align="center"><sub>73 s in Le Mans Ultimate: press a wheel button, speak, hear the read-back, confirm. The message appears in the game chat.</sub></p>

## Download

**[Arnage_1.4.1_x64-setup.exe](https://github.com/Spidey-y/Arnage/releases/latest)** (Windows 10/11, x64, about 5 MB). What changed: see the [changelog](CHANGELOG.md).

- Needs Le Mans Ultimate. The overlay reads the game's built-in shared memory, so there is no game plugin.
- Voice chat needs a microphone and a CPU with AVX2 and BMI2 (any mainstream CPU from about 2015 on). It downloads a speech model once, about 470 MB, then runs fully offline.
- The installer is not code-signed, so Windows SmartScreen may warn you. SHA-256: `cebc823aeb8059e4419597a7f6deb410e8834237ab2842090107598efd5c6d5a`
- It installs next to an existing Mulsanne and, on first launch, copies its settings, laps and speech model across. The original is left untouched.

## At a glance

| | |
|---|---|
| **Voice to chat** | The main feature. Press a key or wheel button, speak, press again. Transcribed on your PC, read back, sent once you confirm. [Details.](#voice-to-chat) |
| **Wheel and button-box input** | Bind any wheel or button-box button, e.g. on a Moza R5 base, as push-to-talk. It works while the game has focus and does not disturb force feedback. |
| **Fuel and energy planner** | Fuel, virtual energy and hybrid bars with a pit row that works out what to add, including when you pit earlier than planned. [Details.](#fuel-and-energy) |
| **Multiclass standings** | Per-class groups with correct gaps even when a hypercar laps you. [Details.](#standings) |
| **Live timing feedback** | Sector colours on the lap clock, and on the track map in qualifying. [Details.](#lap-timing-flags-and-the-track-map) |
| **Customisable** | 14 HUD widgets, now 92 settings (up from 42 in Mulsanne), with live previews and profiles. |
| **Local-only** | Update checking and the online features (rankings, schedule, uploads) are removed. Nothing leaves your PC except the one-time model download. |

## Voice to chat

The feature I put the most into. You never take your hands off the wheel.

![The Voice chat page](assets/screenshots/voice-chat-page.png)

**Where the idea came from.** I was already using a separate open-source tool, [lmu-chat-radio](https://github.com/ani3dgr/lmu-chat-radio) by ani3dgr, to talk to the Le Mans Ultimate chat from a wheel button, and wanted that inside the overlay so there is one app to run instead of two. I read how it works, including how it talks to the game's chat, and wrote Arnage's version from scratch. It is a reimplementation of the behaviour: **no code was copied**, which matters because lmu-chat-radio is GPL-3.0 and this project is MIT. Arnage's version lives inside the overlay, transcribes on your PC with an embedded model, reads every message back and only sends after you confirm, and can address a car by number, position, or who is in front, behind or just passed you.

**What you can say.** Start with *Tell* or *Ask*, a target, then your message. No target means everyone.

| Say | Sent to the chat |
|---|---|
| "Good luck everyone" | `Good luck everyone` |
| "Tell car 33 sorry for the contact" | `@Name sorry for the contact` |
| "Tell car thirty three hello" / "zero zero seven" | numbers as digits or words |
| "Tell the car in front he is slow" | nearest car ahead on track (pit and garage cars skipped) |
| "Tell the car behind in LMP2 nice race" | nearest car behind, optionally in one class |
| "Tell who just overtook me nice pass" | the car that last passed you |
| "Tell the third overall nice job" | by race position: your class, overall, or a named class |
| "Ask car 12 are you OK" | `@Name Are you OK?`, a question mark is added |

The Voice page lists every form with the chat line it produces: [see it](assets/screenshots/voice-chat-examples.png).

![In game: a voice message in the chat](assets/screenshots/in-game-voice-message.jpg)

**Designed not to embarrass you:**

- Nothing is sent without a confirm press, and the read-back names the car and driver it found.
- If the target is not recognised, nothing is broadcast. A car that does not exist, is you, or has no number is refused out loud.
- A leading `/` is stripped so speech can never become a game command; messages are one line and capped at the game's 200 characters.
- Demo data, a closed game and a missing speech model each say so instead of sending.
- A **test mode** runs everything except the final send.

**Wheel and button-box input.** Many wheels are DirectInput-only, so Arnage reads them through DirectInput without taking exclusive control: force feedback is untouched and presses arrive while the game has focus.

## The HUD

14 widgets (dashboard, input trace, electronics, lap timing, delta, session, standings, relative, flags, fuel and energy, tyres, damage, track map, weather). Everything is movable, scalable and optional, and the Overlays page shows each widget live while you tune it. You can keep several profiles, set a global scale and opacity, and drag everything into place with the on-screen layout editor (from Mulsanne).

![All 14 widgets on demo data, here under a full course yellow](assets/screenshots/hud-full.png)

![Standings settings, with a live preview and every option](assets/screenshots/overlays-standings.png)

### Fuel and energy

Three bars (fuel, virtual energy, hybrid) with a pit row: **Add**, **+1 lap** and **Pit by**.

- *Add* matches the in-game MFD's "fuel required" for the race distance, capped by the room in the tank.
- It follows what you are doing. Request a stop and it works out what to add for the end of the lap; enter the pit lane and *Pit by* reads **Now**, so pitting earlier than planned shows the right amount instead of the planned one.
- Usage history is seeded from the last 24 hours of laps on the same track and car, so the planner has data right after a restart.
- Set the **width** of the widget, the **thickness** of the bars and the **gap** between the value, the bar and the laps left.

![Fuel and energy: three bars, the pit row, and the width and thickness settings](assets/screenshots/overlays-fuel.png)

### Standings

- Grouped per class with each class's leader lap and expected laps, a virtual-energy column that only shows for classes that have it, places gained or lost since the start, and your row in your class colour.
- **Correct intervals in multiclass.** The gap to the car ahead is measured on track, so being lapped by a hypercar no longer turns the gap to the car in front of you in your own class into "+1L" or "-".
- A header with the session time left, a labelled **clock** (time of day on track) beside the air and track temperatures, and the grip level.
- Choose how many leaders, cars in front and cars behind to show. 14 settings became 21.

![Input trace settings](assets/screenshots/overlays-input-trace.png)

### Input trace

Throttle, brake, clutch and steering lines and bars toggle separately, with a rev bar that starts at a percentage you choose, gear and speed readouts, and full control of spacing and size. 5 settings became 23.

### Tyres, brakes and damage

- Tyre temperatures match the MFD (inner layer and carcass), with a core / surface / both option. Colours centre on a per-car optimum that you can override.
- Brake temperatures were read as Celsius but the game reports Kelvin; fixed, with class-aware colour ranges (carbon vs cast iron).
- **Compact modes** for Tyres (heat, wear, brakes) and Damage (a car diagram with aero, body and suspension percentages) for a crowded screen.

![Tyres and Damage in full and compact mode](assets/screenshots/tyres-damage-modes.png)

### Lap timing, flags and the track map

- **Lap timing.** The lap clock turns purple (best of the session), green (your personal best) or yellow (slower) for a moment each time you finish a sector, and you can switch that off. A delta bar offers a choice of reference: all-time personal best, best lap this session, or the game's session best.

![Lap timing settings, with the sector-colour switch](assets/screenshots/overlays-lap-timing.png)
- **Flags.** The yellow-flag banner leads with the sector (**S2**) so it reads at a glance, with blue and full course banners alongside. The demo mode cycles through each of them so you can set the widget up without waiting for a real flag.

![The yellow-flag banner, leading with the sector](assets/screenshots/flags-yellow-sector.png)
- **Track map.** Class colours, class position in the dots, leader ring, dimming of cars a lap down, track colour and width. Yellow flags paint their sector, or the whole lap for a full course yellow. In qualifying, each sector lights up in the colour of your time (purple, green or yellow as above) for 1.5 s after you cross it. The sector lines are learned from cars crossing them. 2 settings became 13.

![Yellow sectors on the track map, shown with demo data: normal, sector 2 yellow, full course yellow](assets/screenshots/track-map-sectors.png)

### Shared

A status strip (lights, wipers, limiter) used by Fuel and Dashboard, and new car brand logos.

## The hard parts

For anyone reading this as a portfolio piece, the problems that were not obvious:

- **Offline speech recognition that is fast enough.** Runs [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (the `small.en` model) in-process through Rust bindings. Whisper encodes a fixed 30 s window however short the clip, so a 5 s phrase took about 7 s. Sizing the encoder to the clip took it to about 1.8 s with identical transcripts, measured on the same machine with a repeatable test clip. The stop beep also plays while transcription runs instead of before it.
- **Wheel buttons the game does not fight over.** Many wheels are DirectInput-only, so XInput libraries never see them. The watcher opens devices through DirectInput non-exclusively, so force feedback is untouched. Windows only delivers background input to a window owned by the process, and a desktop window fails silently, so the watcher creates its own hidden, never-shown window. I found that by probing a real Moza R5 until presses arrived.
- **Confirming while it is still talking.** The read-back runs on its own thread while the worker listens for the confirm press and can cut the speech short. Presses are ignored in the phases where they would queue a second turn.
- **Gaps that survive multiclass.** The game's laps-behind-the-leader counts are relative to the overall leader, so they are wrong for the car ahead in your own class. Intervals are computed from physical progress round the lap instead.
- **Sector lines the game never reports.** The map learns where each sector starts from cars crossing from one sector to the next, keeps the earliest position seen, rejects teleports and lap wraps, and saves it per track.
- **A fixed build target.** whisper.cpp is built for a fixed CPU baseline, and the app checks the CPU at runtime and says so rather than crashing on an unsupported one.
- **Testing a voice pipeline.** The turn logic is a state machine behind an `Io` trait, so the 150+ Rust tests drive whole turns with fakes, with no microphone, speaker or game.

## Built with

Rust · Tauri 2 · Svelte 5 · TypeScript · whisper.cpp · DirectInput (`windows` crate) · cpal · Windows SAPI · SQLite

## Screenshots

![In game: voice message sent to a car](assets/screenshots/in-game-chat.jpg)
![In game: yellow flag banner](assets/screenshots/in-game-yellow-flag.jpg)
![Voice chat page with every example](assets/screenshots/voice-chat-examples.png)

## Support

Arnage is free. If it helps your racing and you want to support more work like it, you can [buy me a coffee on Ko-fi](https://ko-fi.com/spidey_y).

## Credits and licence

Arnage is a fork of **[Mulsanne](https://github.com/fstabber/mulsanne)** by **Szymon Polny**, released under the [MIT licence](LICENSE), which keeps his copyright notice. The app icon and logo are still the original's. Le Mans Ultimate is a trademark of its owners; this project is not affiliated with or endorsed by them or by the Mulsanne author.

Voice chat was inspired by [lmu-chat-radio](https://github.com/ani3dgr/lmu-chat-radio) (GPL-3.0) by ani3dgr, and no code was taken from it. Speech recognition uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and OpenAI's Whisper `small.en` model.

Built by [Spidey-y](https://github.com/Spidey-y).
