# PlasmaCraft releases

PlasmaCraft turns drawings into G-code for CNC plasma tables (first for the
Langmuir CrossFire Pro with FireControl). This repository holds its
downloads: each version is a release under
[Releases](https://github.com/pfemiani/plasmacraft-releases/releases).

## Install

- **Mac** (Apple silicon): download `PlasmaCraft-…-macos-aarch64.zip`, unzip
  it, and drag PlasmaCraft to Applications. It isn't signed with an Apple
  Developer ID yet, so the first time macOS refuses to open it: open
  **System Settings › Privacy & Security** and choose **Open Anyway**.
- **Windows** (64-bit): run `PlasmaCraft-…-windows-x86_64-setup.exe`. It
  installs for you alone, in `%LOCALAPPDATA%\Programs\PlasmaCraft`, without
  asking for an administrator. The installer isn't signed yet, so
  SmartScreen may warn first: **More info › Run anyway**.
- **Linux** (x86-64): download `PlasmaCraft-…-linux-x86_64.AppImage`, make it
  executable (`chmod +x`), and run it from wherever you keep it.

## Updates

Once installed, PlasmaCraft keeps itself up to date: it checks here when it
starts and once a day, and offers each new version in its title bar
(**File › Updates** chooses Stable or Beta, and whether updates install
automatically).

Each release's `stable.json` (or `beta.json`, on the `beta` release) lists
its downloads with their sizes and SHA-256, and is signed with minisign.
PlasmaCraft installs only what's signed with the key built into it.
