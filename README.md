# atlas-077-picox7

Yamaha DX7 simulation (Pico hardware + VST3 target)

## Background

Built from [SloeComputers/picoX7](https://github.com/SloeComputers/picoX7) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-077-picox7/releases) page:

- **Linux (`x86_64`)**: `atlas-077-picox7-linux-x86_64.clap.tar.gz` — extract `atlas-077-picox7.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-077-picox7-macos-arm64.clap.tar.gz` — extract `atlas-077-picox7.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=77 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_077_picox7.so` to `atlas-077-picox7.clap`.
On macOS, package `target/release/libatlas_077_picox7.dylib` into `atlas-077-picox7.clap/Contents/MacOS/atlas-077-picox7`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
