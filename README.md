# FaceXPresser Game Lab

Three simple games (racing, shooting, platform) with **21 different one- and two-switch control methods**, for trying out which kind of access works best for a player who uses 1 or 2 switches.

It is a single web page with no installs and no internet needed once you have the file.

## Play it

**Quickest way:** download `index.html` and double-click it (Chrome or Edge work best).

**From GitHub Pages:** in the repository go to *Settings → Pages*, choose *Deploy from a branch*, pick `main` and `/ (root)`, and save. After a minute the game is at `https://<your-username>.github.io/<repository-name>/` and works on any computer with a browser.

## Controls

| Key | Meaning |
|---|---|
| **Space** | Switch 1 |
| **Enter** | Switch 2 |
| Esc | Stop / back to menu |
| P | Pause |
| F | Full screen |

In the 1-switch games either key works, so it does not matter which one a switch interface sends.

Set the player's switch interface to send **Space** and **Enter** (keyboard mode). Interfaces that send mouse clicks can be used by turning on *Mouse buttons as switches* (left click = Switch 1, right click = Switch 2).

In the menu, Space moves the highlight and Enter chooses. Turn on *Auto-scan menu* and the highlight moves by itself so either switch chooses.

## The games and methods

**Racing** (driver's-eye 3D view): alternating hold, lane hop, lane scanning, and two 2-switch layouts.

**Shooting:** auto-aim, column scanning, hold to move with auto-fire, and two 2-switch layouts.

**Platform:** prompted jump (the game waits), tap to jump, hold for a higher jump, tap jump / hold duck, jump + duck, jump + shoot.

Every game starts with a short explanation of the method and what it checks (timing, scanning, holding, cause and effect).

## Settings

- **Per-game ⚙ Settings panel** (above each game's column): difficulty preset (Very easy / Easy / Normal / Hard / Custom, default Easy), speed, and game-specific options. Racing: steering sensitivity, road width, bends, obstacle spacing, auto-centring help. Shooting: alien speed/count/size, fire interval. Platform: running speed, block size, jump height and hang time, forgiving hitbox, jump assist (auto-times the jump), timing cue. Saved in the browser.
- **Long press (ms):** how long counts as a "hold" in the tap/hold methods (a beep marks the moment).
- **Accept delay (ms):** a press must last this long to count, which filters accidental bumps.
- **Ignore after release (ms):** blocks double presses from tremor.
- **Session length**, **sound**, **spoken scanning**.

Settings and the session log are saved in the browser on that computer. Use *Copy log* to paste results into a spreadsheet.

## Files

- `index.html` is the whole game (HTML, CSS and JavaScript in one file).

## Camera switches (eyes / face)

Open **📷 Camera switches** in the menu, press *Start camera*, then choose what activates Switch 1 and Switch 2 (wink, look left/right/up/down, left eye looks left, open mouth, eyebrows, smile…). Use *Calibrate left/right* first (checks which eye the camera calls "left"), then *Calibrate Switch n* (relax, then do the expression) to set the threshold. "Hold this long" filters natural blinks. Camera switches go through the same accept-delay / ignore-after-release filters as the keyboard.

- Runs fully in the browser with MediaPipe Face Landmarker; no video is sent anywhere.
- Needs https (GitHub Pages works) or http://localhost, and internet the first time to fetch the model.
- Offline use: put `vision_bundle.mjs`, the `wasm/` folder (from the `@mediapipe/tasks-vision` npm package) and `face_landmarker.task` in a `mediapipe/` folder next to `index.html`; it uses those first.

## Two modes: Setup (tutor/carer) and Player

- **Setup** (opens first, and via the ⚙ button or Esc in player mode): tabs for **Switches** (1 or 2 switches, scan speed, switch test lamps, timing), **Eyes / camera**, **Session** (starting game and controls, per-game difficulty, session length, lock the player to a single PLAY button, ready check), **Try & assess** (all 21 control methods) and **Log**.
- **Player mode** (“Start player mode”): big, scanned screens with at most three choices: ▶ PLAY (the last game, first in the scan) plus the other two games as one-press tiles. Controls for each game are chosen in Setup → Session. 1 switch = automatic scanning, a press chooses; 2 switches = Switch 1 moves, Switch 2 chooses (or automatic). After a game it returns to the PLAY screen by itself. The app remembers the mode and reopens in player mode.

## Quick controls on the game screen

A faint tab on the right edge of the game screen (or press **M**) slides out a compact touch-friendly panel for the tutor: Pause / Resume, Stop, Setup, Sound on/off, difficulty presets, and the key sliders for that game (speed, assists, spacing…). Changes apply immediately and are saved; it closes by itself after 12 seconds.

## Audio, camera auto-start and choosing a game

- **Sound and voice** (Setup → Switches): master volume, background music per game (racing / shooting / platform, with its own volume), choice of speech voice and speed, and a test button. Scanning uses a different pleasant note for each position, so choices can be learned by ear; the choices, the game name and the final score are also spoken.
- **Camera auto-start:** if a camera gesture is set, the camera starts by itself when the page opens and when player mode starts (tick/untick “Start the camera automatically” on the Eyes / camera tab). The browser asks for camera permission the first time; a small 📷 status is shown top-right in player mode. Browsers keep sound off until the page has had one click or key press; a small hint appears if that is the case.
- **Choosing a game in player mode:** PLAY (same game again) is first, followed by Racing / Shooting / Platform tiles. A tile opens “Which … game?” with that game’s control methods (3 per page, More ▶, Back). Turn this off in Setup → Session to start the default controls directly.

## Discreet switch monitor (for the assistant)

When a camera gesture is set, two thin level bars sit on the left edge of the player screen and the games (faint, no sound, no flashing). Tap them to open a small touch panel for each switch: a live level meter with a red **threshold line** (drag it, or use ◀ More sensitive / Less sensitive ▶), a white tick showing the recent peak, and ◀ Quicker / Slower ▶ for how long the expression must be held. A yellow light shows when a switch is active (camera or keyboard/switch). Changes apply instantly, are saved, and stay in sync with the Eyes / camera tab. It closes itself after 10 seconds, and can be turned off with “Show the discreet switch monitor” on the Eyes / camera tab.

## Swap switches and head steering

- **Swap switches:** during play press **M** and tap **⇄ Swap switches** (Space becomes Switch 2 and Enter Switch 1, camera gestures included). It is also a checkbox on the Switches tab and is saved.
- **Head steering (Racing):** pick **Head steering (camera)** as the racing method. The car steers smoothly from your head: *tilt* (ear to shoulder), *turn* or *lean*. The switches are ignored in that game. Tune on the Eyes / camera tab (Steer by, Reach, Centre dead zone, Set centre), or live in the M drawer (reach, set centre now, change movement type). The camera starts by itself for this game.

## Head steering for Shooting, calibration, progression, picture cues

- **Shooting → Head steering (camera):** the ship follows your head left/right and fires by itself.
- **Head calibration for the assistant:** whenever a head-steering game is selected, the left-edge monitor shows a head gauge. Tap it to open **Calibrate centre** (hold still 1.5 s), **Calibrate reach** (move left and right for 5 s; the reach is set automatically), **More / Less sensitive** and **Move by**. The same buttons are on the Eyes / camera tab.
- **Gets harder as you play:** Session tab (and the M drawer) → Off / Gentle (a bit faster every 40 s) / Steady (every 25 s). It also adds more obstacles / aliens, waits while the player is struggling (no level-up within 8 s of a miss), stops after 6 levels, and restarts from level 1 each game. The level shows at the top of the game screen.
- **Picture cues:** the player's "Which game?" cells now show a picture of how it is controlled (switch, hold, two switches, scanning lights, head) and what happens (car, ship, runner), colour-coded by game, with little reading needed.

## Simplified list, calibrate button

Removed: Alternating hold (racing), Hold to move + auto-fire (shooting), Tap jump / hold duck (platform). In every head-steering game a big **⌖ Calibrate head** button sits bottom-left on the player menu and game screens: one tap, the player holds still for 1.5 s, and the centre is set.

## Best scores, cleaner start, bigger monitors

- In games started from the player menu the instruction box is gone: just a big countdown (use Setup > Try & assess to see the explanation box).
- The edge monitor bars are larger, brighter and on a dark backing.
- **Best scores** are kept per method (seeded from the existing log, and kept even if the log is cleared). Shown in the game header (🏆), on the results screen ("New best score!"), on the player's choice cells and on the Log tab.

In games started from the player menu the bottom switch bar is removed and the picture uses the full screen (Setup / Try & assess keeps the bar for the assistant).

The "Calibrate head" button (and head gauge) only appear while a head-steering game is running.

## Putting it on GitHub Pages

1. On github.com: **+ → New repository**, name it e.g. `switch-games-lab`, Public, Create.
2. **Add file → Upload files**, drag in `index.html` and `README.md` from the zip, **Commit changes**.
3. **Settings → Pages → Branch: main, folder / (root) → Save**. After about a minute it is live at `https://<your-username>.github.io/switch-games-lab/` (https, so the camera works on any computer).

## Graphics pass

Shaded, more 3D look in all three games: lit/shaded trees and hills, solid cones with stripes and shadows, spinning coins with an edge, bevelled crates, glossy hood and lit steering wheel (racing); shaded aliens with highlights, metallic ship with engine glow, banded planet with shadow side (shooting); two-tone mountains, haze, shaded runner (platform).

## Explore & Shoot (first-person game)
A Wolfenstein-style 3D game: you walk around a small maze of rooms and tag friendly robots with star blasts, collecting stars. Walking is automatic; walls never trap you (sliding collision, wall-avoid steering, stuck detector that turns toward open space).
Modes: Walk & shoot (auto) – 1 switch; Hold to turn, auto-fire – 1 switch; Turn left/right, auto-fire – 2 switches; Turn + fire – 2 switches; Head steering – camera.
Settings per game: walking/turning speed, robots at once, robot speed, hits to tag, auto-fire interval, aim help.
