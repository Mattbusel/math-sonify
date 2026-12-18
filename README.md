# math-sonify

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Rust 1.85+](https://img.shields.io/badge/rust-1.85%2B-orange.svg)](https://www.rust-lang.org)

A synth played by chaos math, live.

53 dynamical systems. 1,800+ tests.

- Plays Lorenz, Kuramoto and Three-Body as sound
- Runs as a desktop app or VST3/CLAP plugin
- Renders WAV with no screen
- Exports MIDI for any DAW

## Play the Lorenz loop in OBS

Download the [1080p MP4 with sound](https://github.com/Mattbusel/math-sonify/releases/download/lorenz-session-v1.5.0/lorenz-session.mp4) or [WAV stem](https://github.com/Mattbusel/math-sonify/releases/download/lorenz-session-v1.5.0/lorenz.wav). The four-second clip contains one 120-frame orbit, with a short fade at each audio boundary. [Verify the files](https://github.com/Mattbusel/math-sonify/releases/tag/lorenz-session-v1.5.0).

1. Add a **Media Source** in OBS, select the MP4 as a local file and enable **Loop**.
2. For a live mix, mute the Media Source and play the WAV from your DAW. Leave the source unmuted to use the embedded audio alone.
3. To change the timing, fork [math-sonify](https://github.com/Mattbusel/math-sonify), open **Actions → Lorenz audiovisual session → Run workflow** and choose 4, 6 or 8 seconds. Download the resulting `lorenz-session` artifact.

[Proof Engine](https://github.com/marketplace/actions/lorenz-vj-loop-renderer) renders the camera orbit. [Math Sonify](https://github.com/Mattbusel/math-sonify) generates the audio from its own Lorenz simulation. The workflow matches their durations and checks frame count, resolution and audio level before export.

[Request a custom loop for a venue](mailto:mattbusel@gmail.com?subject=Lorenz%20venue%20loop)

## Install

```bash
cargo install math-sonify
```

## Use

```bash
cargo run --release -- --headless --duration 60 --output clip.wav
```

[Latest release](https://github.com/Mattbusel/math-sonify/releases/latest)

More: [docs/DETAILS.md](docs/DETAILS.md)

License: MIT
