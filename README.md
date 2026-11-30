# FurrVI MID

The **MID** (performance) build of [FurrVI](https://github.com/furrVIco): smooth, tuned gameplay for a wide range of hardware. It needs any D3D12 GPU with mesh shaders.

The host is the frozen, hash-pinned Cool Fox "Impressed" VIctory build. It adds the game's FSR, CCD and lane-core placement, ReBAR windows and the 16 MB card-step fix for heavy scenes.

## Install

Use the **FurrVI launcher**:

1. Pick **MID**.
2. Click **Download**.
3. Click **Play**.

The launcher takes the latest release from this repository. It adds the FurrVI mod menu and the emotes to your game, then starts this build's `Launch-FurrVI.ps1` with your game folder.

You need your own copy of the game: no game files are included here. Your saves and settings live in `%LOCALAPPDATA%\FurrVI\mid`, so updating or deleting the build keeps them.

## Releases

Each release has two zips:

| Zip | What it is |
|---|---|
| `furrVI-mid-<version>.zip` | the build the launcher downloads |
| `furrVI-mid-<version>-source.zip` | the complete source of the host as built |

## Licence

The host and `viper.exe` are GPL-3.0-or-later; see `LICENSE` and each build's `LICENSES` and `SOURCE.txt`.
