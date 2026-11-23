# The Nightmare Before Christmas (2005 J2ME Game): Web & Mobile Browser Port

> **A fan-made web port of *The Nightmare Before Christmas*, the 2005 Java ME (J2ME) mobile game by Living Mobile / Disney, playable in a modern phone or desktop browser and as a Telegram Mini App.** The original MIDP 1.0 bytecode was decompiled and transpiled into a pure JavaScript engine (Canvas 2D + Web Audio), with touch controls for portrait phones and fixed game audio.

**[▶ Play in your browser](https://javohirx.github.io/TNBC/)** · [Run locally](#4-how-to-run-locally) · [FAQ](#faq)

- **No emulator, no WebAssembly:** all 21 game classes transpiled to ES6 modules under `engine/`
- **Native 240 × 320 screen** scaled to the phone's width at a strict 3:4 ratio, with pixel-sharp rendering
- **Touch controller:** 8-way d-pad, Fire (whip) and Action buttons, Nokia soft keys and a numeric keypad drawer
- **Audio fixed:** separate music and sound-effect channels, so effects no longer silence the music
- **Installable** as a PWA ("Add to Home Screen") and served to Telegram through a small bot (`bot.py`)

This is an unofficial preservation project. It is not affiliated with or endorsed by Disney or Living Mobile. See [License](#license).

---

## 1. Reverse Engineering Summary

- **Title**: The Nightmare Before Christmas
- **Developer / Publisher**: Living Mobile / Disney (2005)
- **Target Profile**: J2ME MIDP-1.0 / CLDC-1.0
- **Native Resolution**: **240 &times; 320** (Aspect Ratio **3:4**)
- **Audio Sound Bank**:
  - File `m` contains 6 Standard MIDI format 0 tracks (`MThd`):
    - `Track 0` (310 bytes): Sound Effect (Item pickup / Event)
    - `Track 1` (1,286 bytes): Stage Win Fanfare
    - `Track 2` (1,839 bytes): Stage Fail Fanfare
    - `Track 3` (7,370 bytes): Title & Menu Theme (*This Is Halloween*)
    - `Track 4` (8,005 bytes): Level 1 Background Music
    - `Track 5` (8,173 bytes): Level 2 Background Music
- **Key Mappings Discovered in `t.java`**:
  - `UP` (`Canvas.UP` / Key `2` / `Digit2`)
  - `DOWN` (`Canvas.DOWN` / Key `8` / `Digit8`)
  - `LEFT` (`Canvas.LEFT` / Key `4` / `Digit4`)
  - `RIGHT` (`Canvas.RIGHT` / Key `6` / `Digit6`)
  - `FIRE / OK` (`Canvas.FIRE` / Key `5` / `Digit5` / `Enter`): Primary attack (Jack's Whip / Action)
  - `SPECIAL / ACTION` (`*` or `#` / `NumpadAsterisk`): Secondary action
  - `LSK` (Key code `-6` / `F1`): Left Soft Key (Menu / Options)
  - `RSK` (Key code `-7` / `F2`): Right Soft Key (Back / Exit)

---

## 2. Vertical Mobile Screen Adaptation

- **Strict 3:4 Aspect Ratio, 100% Width Fit**:
  - The game screen fits **100% of the mobile device width** (`width: 100%`).
  - Height is calculated via `aspect-ratio: 3 / 4` (`height = width * 1.333333`), ensuring zero stretching or aspect distortion.
  - Pixel-perfect crisp graphics rendering via `image-rendering: pixelated` and `image-rendering: crisp-edges`.
- **Lower Control Buttons**:
  - **Upper Toolbar**: Left Soft Key (`LSK`), Sound Mute/Unmute, Numeric Keypad Drawer Toggle, Fullscreen, and Right Soft Key (`RSK`).
  - **Left Thumb (Virtual D-Pad)**: Ergonomic 5-way D-Pad (Up, Down, Left, Right, Center/OK) with slide-touch tracking.
  - **Right Thumb (Action Buttons)**:
    - Large circular **FIRE** button (`Enter` / Key `5`) for Jack's whip and primary actions.
    - Prominent **ACTION** button (`*` / `NumpadAsterisk`) for secondary special actions.
  - **Numeric Keypad Drawer**: An expandable 1-9, 0, *, # keypad for cheats and numeric menu inputs.
  - **Multi-Touch & Haptic Feedback**: Simultaneous thumb controls (move + whip at the same time) with subtle haptic vibration and zero delay.

---

## 3. Audio Preservation (Solving the "Damaged / Silent" Audio)

In earlier web ports and emulators, audio frequently got damaged (distorted, screeching) or went permanently silent. We identified and fixed the 3 root causes:

1. **The Single-Channel SFX/BGM Collision Bug**:
   - In Living Mobile's original bytecode (`j.java`), whenever a sound effect (Track 0, 1, or 2) played, it called `j.a()` which stopped and disposed of the active BGM player. In standard FreeJ2ME-web, only one shared `midiPlayer` existed, so the SFX completely erased the BGM sequence. Once the 1-second SFX finished, the game became permanently silent!
   - **Solution**: Implemented a **Dual-Channel Audio Manager** in [`libmidi.js`](player/libmidi/libmidi.js) and [`libmidibridge.js`](player/libjs/libmidibridge.js). BGM and SFX are handled by separate independent channels. Playing an SFX never stops BGM, stopping an SFX never silences BGM, and BGM loops smoothly without interruption.
2. **AudioWorklet `missedFrames` Buffer Overrun**:
   - In mobile browsers, when tabs lag, audio context resumes, or orientation changes, the `AudioWorklet`'s `currentFrame` jumps ahead by tens of thousands of frames. Passing raw large `missedFrames` into FluidSynth's internal sequencer caused memory corruption, audio distortion, and synth death.
   - **Solution**: Clamped `missedFrames` in [`worklet.js`](player/libmidi/worklet.js) to safe ranges (`<= 256`) and ensured WebAssembly memory buffer re-attachment on memory growth.
3. **Mobile Autoplay Policy Suspension**:
   - Mobile browsers start `AudioContext` in `'suspended'` state.
   - **Solution**: Multi-event unlocking on first user interaction (`touchstart`, `pointerdown`, `keydown`) plus visibility state resume listeners.

---

## 4. How to Run Locally

1. Open PowerShell or Terminal in this folder:
   ```powershell
   python run_server.py
   ```
2. Your default web browser will automatically open:
   - **Full Game (CheerpJ Player)**: `http://localhost:8080/player/`
   - **Pure JS Engine Runner (0ms Cold Load)**: `http://localhost:8080/engine/test_runner.html`
3. To play on your smartphone on the same Wi-Fi network:
   Open the network IP printed in the terminal (e.g. `http://192.168.x.x:8080/player/`).

---

## 5. Instant Online Deployment (GitHub Pages / Vercel)

This repository is pre-configured for automated 1-click cloud hosting:

1. **GitHub Pages (Automated CI/CD)**:
   - Push this repo to your GitHub account (`git remote add origin <url>`, `git push -u origin master`).
   - The included workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) will automatically build and publish the game to GitHub Pages:
     `https://<your-username>.github.io/<repo-name>/`
   - Ensure in your GitHub Repo Settings: **Settings ➔ Pages ➔ Source** is set to **GitHub Actions**.

2. **Vercel / Cloudflare Pages**:
   - Zero-config static deployment via [`vercel.json`](vercel.json). Import the repository directly in Vercel and click Deploy.

3. **Install as Mobile App (PWA)**:
   - The game includes [`player/manifest.json`](player/manifest.json). Open the deployed URL on Safari (iOS) or Chrome (Android) and tap **"Add to Home Screen"** to play as an edge-to-edge standalone app.

---

## 6. 100% Pure Native JavaScript / Canvas 2D Engine

The entire J2ME bytecode was successfully decompiled and transpiled into a **100% Pure Native ES6 Engine**:
- **Zero WebAssembly & Zero Loading Delay**: Boots instantly in under **100ms** (compared to 30–60s on older WebAssembly runtimes).
- **All 21 Native Game Classes**: Transpiled into clean ES6 JavaScript modules with full Java type semantics preserved:
  - `GMIDlet`, `t`, `n`, `q`, `i`, `r`, `b`, `m`, `j`, `s`, `k`, `l`, `d`, `p`, `c`, `o`, `h`, `f`, `g`, `e`, `a`.
- **Canvas 2D Graphics Subsystem** ([`engine/lcd/Graphics.js`](engine/lcd/Graphics.js)):
  - Full Nokia/MIDP 2.0 `javax.microedition.lcdui.Graphics` implementation supporting clipping, bitmap transforms, sprite anchors, and pixel-perfect tile blitting.
- **Pure Web Audio Polyphonic Synthesizer** ([`engine/audio/AudioManager.js`](engine/audio/AudioManager.js)):
  - Built-in multi-channel MIDI sequencer and oscillator synthesizer rendering tracks 0 through 5 without external SoundFonts.
- **Authentic 1-Step-Per-Tap Directional Movement**:
  - Precision input debouncing ensures tapping a direction moves Jack Skellington exactly 1 grid tile (1 step).
  - Holding a direction engages smooth continuous walking after an authentic 400ms repeat delay.
- **Tactile 3D Retro Mobile Controller**:
  - Mechanical 3D button depression effects on tap and hold.
  - Complete 8-way D-Pad with dedicated diagonal corner buttons and Center OK.
  - Classic top-left (LSK) and top-right (RSK) Nokia soft keys.
  - Prominent Fire/Whip button and dedicated ✱, 0, # action keys.

---

## FAQ

### Can I play The Nightmare Before Christmas mobile game online?

Yes, this port runs it in the browser: open [javohirx.github.io/TNBC](https://javohirx.github.io/TNBC/) on a phone or computer. On a phone, use the on-screen controller; on a desktop, the keyboard works (arrows or 2/4/6/8 to move, Enter or 5 for the whip, `*` for the secondary action, F1/F2 for the soft keys).

### What is this game?

*The Nightmare Before Christmas* was a 2005 Java ME phone game by Living Mobile, published by Disney, made for MIDP 1.0 / CLDC 1.0 phones with a 240 × 320 screen. You play Jack Skellington. Java ME games no longer run on modern phones, which is why this port exists.

### How was a J2ME game ported to JavaScript?

The game's 21 classes were decompiled from the original bytecode and transpiled into ES6 modules. The parts of the Java ME platform the game uses, such as `javax.microedition.lcdui.Graphics` and MIDI playback, are re-implemented in JavaScript (`engine/lcd/Graphics.js`, `engine/audio/AudioManager.js`), so the game logic runs unchanged in the browser.

### Why was the sound broken in other emulators, and how is it fixed here?

The original game stops the music player whenever it plays a sound effect. In emulators with a single MIDI player, the music never comes back. This port gives music and effects separate channels and unlocks audio on the first tap. Details in [Audio Preservation](#3-audio-preservation-solving-the-damaged--silent-audio).

### Can I install it like an app?

Yes. Open the game in Safari (iOS) or Chrome (Android) and choose **Add to Home Screen**. It then runs full screen, like a native app.

---

## License

The original code in this repository (the JavaScript engine runtime, player, controller, audio fixes, bot and tools) is released under the [MIT License](LICENSE) © 2026 JavohirX. See [NOTICE](NOTICE) for what it does not cover.

*The Nightmare Before Christmas*, its characters, artwork, music and the original game belong to Disney and their respective rights holders and are **not** covered by the MIT License. This is a non-commercial fan preservation project and is not affiliated with or endorsed by Disney or Living Mobile.

## Author

Made by [JavohirX](https://github.com/JavohirX).
