# atlas-002-chimera-vocal-synth

**Vowel sweep** · Sweep vowels across a physical vocal tract.

![Atlas 002 Vowel sweep CLAP editor with Mouth, Rasp, Air and Depth controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jamesondh/chimera-vocal-synth](https://github.com/jamesondh/chimera-vocal-synth) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physical vocal synthesizer (sing, speak, beatbox) with `crates/chimera-plugin/` VST3/CLAP/AU

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-002-chimera-vocal-synth/releases) page:

- **Linux (`x86_64`)**: `atlas-002-chimera-vocal-synth-linux-x86_64.clap.tar.gz` — extract `atlas-002-chimera-vocal-synth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-002-chimera-vocal-synth-macos-arm64.clap.tar.gz` — extract `atlas-002-chimera-vocal-synth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=2 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_002_chimera_vocal_synth.so` to `atlas-002-chimera-vocal-synth.clap`.
On macOS, package `target/release/libatlas_002_chimera_vocal_synth.dylib` into `atlas-002-chimera-vocal-synth.clap/Contents/MacOS/atlas-002-chimera-vocal-synth`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
