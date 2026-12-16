<p align="center">
  <img src="assets/banner.webp" alt="Arnage: race overlay, telemetry and voice chat for Le Mans Ultimate" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Spidey-y/Arnage/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%20installer-e3101f?style=for-the-badge&labelColor=131317"></a>
  <a href="https://ko-fi.com/spidey_y"><img alt="Support me on Ko-fi" src="https://img.shields.io/badge/Support%20me-Ko--fi-ff5e5b?style=for-the-badge&labelColor=131317&logo=kofi&logoColor=white"></a>
  <img alt="MIT licence" src="https://img.shields.io/badge/Licence-MIT-24242b?style=for-the-badge&labelColor=131317">
</p>

# Arnage

**A Le Mans Ultimate overlay that you can talk to.** Arnage is a fork of the open-source overlay and telemetry app [Mulsanne](https://github.com/fstabber/mulsanne). It adds **voice-to-chat** (say it, hear it read back, confirm, and it lands in the game's chat), **steering-wheel button input**, and **yellow-flag sectors painted on the track map**.

> **Credit where it is due.** The overlay, telemetry, lap recording and results are the work of [Szymon Polny](https://github.com/fstabber/mulsanne) and the Mulsanne contributors. Arnage is an unofficial fork under the same MIT licence. The new work is listed in [What I added](#what-i-added). This repository is the showcase and the download page.

https://github.com/user-attachments/assets/4a721eb8-2cdf-4a82-ac39-00e3b6adb477

<p align="center"><sub>73 s in Le Mans Ultimate: press a wheel button, speak, hear the read-back, confirm. The message appears in the game chat.</sub></p>

## Download

**[Arnage_1.3.0_x64-setup.exe](https://github.com/Spidey-y/Arnage/releases/latest)** (Windows 10/11, x64, about 5 MB)

- Needs Le Mans Ultimate. The overlay reads the game's built-in shared memory, so there is no game plugin.
- Voice chat needs a microphone and a CPU with AVX2 and BMI2 (any mainstream CPU from about 2015 on). It downloads a speech model once, about 470 MB, then runs fully offline.
- The installer is not code-signed, so Windows SmartScreen may warn you. SHA-256: `f396f4492a74b98f2c0278de323d4127a7fed6f37dfdbac1776ffc897ded67af`
- It installs next to an existing Mulsanne and, on first launch, copies its settings, laps and speech model across. The original is left untouched.

## What I added

| | |
|---|---|
| **Voice to chat** | Press a key or wheel button, speak, press again. Arnage transcribes it on your PC, reads it back and sends it to the in-game chat once you confirm. [Details below.](#voice-to-chat) |
| **Wheel and button-box input** | Bind any button on a wheel, e.g. a Moza R5 base, as the push-to-talk trigger. It works while the game has focus and does not disturb force feedback. |
| **Yellow sectors on the map** | A local yellow paints its stretch of the track map yellow, a full course yellow paints the whole lap. The sector lines are learned from cars crossing them. |
| **Reworked widgets** | Fuel and energy planner, MFD-accurate tyres and brakes, multiclass standings, a richer input trace and lap timing. [See the widgets.](#widgets-and-customisation) |
| **More to customise** | The 14 HUD widgets went from 42 settings to 88. |
| **Local-only** | Update checking and the online features (rankings, schedule, uploads) are removed. Nothing leaves your PC except the one-time model download. |

![Yellow sectors on the track map, shown with demo data: normal, sector 2 yellow, full course yellow](assets/screenshots/track-map-sectors.png)

## Widgets and customisation

The HUD is 14 widgets (dashboard, input trace, electronics, lap timing, delta, session, standings, relative, flags, fuel and energy, tyres, damage, track map, weather). Everything is movable, scalable and optional, and the Overlays page shows each widget live while you tune it.

![All 14 widgets on demo data, here under a full course yellow](assets/screenshots/hud-full.png)

**Customising it.** Pick a widget on the Overlays page and you get a live preview, its size, opacity and position, and its own options. You can keep several profiles, set a global scale and opacity, and drag everything into place with the on-screen layout editor. The layout editor and profiles come from Mulsanne. I took the settings from 42 to 88 across the 14 widgets.

![Standings settings, with a live preview and every option](assets/screenshots/overlays-standings.png)

**What changed in the widgets:**

| Widget | Changes |
|---|---|
| **Fuel and energy** | Rebuilt as three bars (fuel, virtual energy, hybrid) with a pit row: *Add*, *+1 lap* and *Pit by*. *Add* matches the in-game MFD's "fuel required" for the race distance, capped by the room in the tank. Usage history is seeded from the last 24 hours of laps on the same track and car, so the planner has data right after a restart. |
| **Tyres and brakes** | Tyre temperatures match the MFD (inner layer and carcass), with a core / surface / both option. Colours centre on a per-car optimum that you can override. Brake temperatures were read as Celsius but the game reports Kelvin; fixed, with class-aware colour ranges (carbon vs cast iron). Adds a **compact mode**: heat, wear and brakes only. |
| **Damage** | A **compact mode** that narrows it to a car diagram with aero, body and suspension percentages. Off by default; switch it on in the Overlays page. |
| **Standings** | Grouped per class with each class's leader lap and expected laps, a virtual-energy column that only shows for classes that have it, places gained or lost since the start, and your row in your class colour. Choose how many leaders, cars in front and cars behind to show. 14 settings became 21. |
| **Input trace** | Throttle, brake, clutch and steering lines and bars toggle separately, with a rev bar that starts at a percentage you choose, gear and speed readouts, and full control of spacing and size. 5 settings became 23. |
| **Lap timing and delta** | A delta bar with a choice of reference (all-time personal best, best lap this session, or the game's session best), its range, and separate font sizes. |
| **Track map** | Class colours, class position in the dots, leader ring, dimming of cars a lap down, track colour and width, and the yellow sectors. 2 settings became 12. |
| **Shared** | A status strip (lights, wipers, limiter) used by Fuel and Dashboard, and new car brand logos. |

![Input trace settings](assets/screenshots/overlays-input-trace.png)

**Compact modes.** Tyres and Damage each have a compact layout for a crowded screen: the full widgets on top, the compact ones below.

![Tyres and Damage in full and compact mode](assets/screenshots/tyres-damage-modes.png)

## Voice to chat

The feature I put the most into. You never take your hands off the wheel.

**Where the idea came from.** I was already using a separate open-source tool, [lmu-chat-radio](https://github.com/ani3dgr/lmu-chat-radio) by ani3dgr, to talk to the Le Mans Ultimate chat from a wheel button, and wanted that inside the overlay so there is one app to run instead of two. I read how it works, including how it talks to the game's chat, and wrote Arnage's version from scratch. It is a reimplementation of the behaviour: **no code was copied**, which matters because lmu-chat-radio is GPL-3.0 and this project is MIT. Arnage's version lives inside the overlay, transcribes on your PC with an embedded model, reads every message back and only sends after you confirm, and can address a car by number, position, or who is in front, behind or just passed you.


![The Voice chat page](assets/screenshots/voice-chat-page.png)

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

## The hard parts

For anyone reading this as a portfolio piece, the problems that were not obvious:

- **Offline speech recognition that is fast enough.** Runs [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (the `small.en` model) in-process through Rust bindings. Whisper encodes a fixed 30 s window however short the clip, so a 5 s phrase took about 7 s. Sizing the encoder to the clip took it to about 1.8 s with identical transcripts, measured on the same machine with a repeatable test clip. The stop beep also plays while transcription runs instead of before it.
- **Wheel buttons the game does not fight over.** Many wheels are DirectInput-only, so XInput libraries never see them. The watcher opens devices through DirectInput non-exclusively, so force feedback is untouched. Windows only delivers background input to a window owned by the process, and a desktop window fails silently, so the watcher creates its own hidden, never-shown window. I found that by probing a real Moza R5 until presses arrived.
- **Confirming while it is still talking.** The read-back runs on its own thread while the worker listens for the confirm press and can cut the speech short. Presses are ignored in the phases where they would queue a second turn.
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
