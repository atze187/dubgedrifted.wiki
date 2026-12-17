# Installation

## From a release (recommended)

1. Download `Dubgedrifted-vX.Y.Z-win64.zip` from the [releases page](https://github.com/atze187/dubgedrifted/releases).
2. Unzip it. It contains the folder `Dubgedrifted.vst3`, the README and the license.
3. Copy the **whole** `Dubgedrifted.vst3` folder to
   `C:\Program Files\Common Files\VST3\`
   (Windows asks for administrator rights).
4. Start your DAW and rescan plugins. Dubgedrifted appears as an **instrument**: put it on a MIDI (instrument)
   track, not on an audio track.

The binaries are not code-signed. If Windows SmartScreen warns, choose *More info → Run anyway*, or unblock the
zip in its file properties before unzipping.

## macOS (experimental)

The macOS build is a universal VST3 (Apple Silicon and Intel, macOS 11 or newer). It is built, unit-tested and
validated automatically on GitHub Actions, but **it has not been tested on real hardware or in a real host**.
The bundle is ad-hoc signed, **not notarized**. There is no AU version.

1. Download `Dubgedrifted-vX.Y.Z-macos.zip` from the [releases page](https://github.com/atze187/dubgedrifted/releases).
2. Unzip it and copy the **whole** `Dubgedrifted.vst3` folder to `~/Library/Audio/Plug-Ins/VST3/`.
3. Remove the quarantine flag, otherwise macOS refuses to load the plugin:
   `xattr -cr ~/Library/Audio/Plug-Ins/VST3/Dubgedrifted.vst3`
4. Start your DAW and rescan plugins.

## Linux (experimental)

The Linux build is an x86_64 VST3. It is built, unit-tested and validated on GitHub Actions (Steinberg validator and
pluginval), but **it has not been tested in a real DAW**.

1. Download `Dubgedrifted-vX.Y.Z-linux.zip` from the [releases page](https://github.com/atze187/dubgedrifted/releases).
2. Unzip it and copy the **whole** `Dubgedrifted.vst3` folder to `~/.vst3/`.
3. Start your DAW and rescan plugins.

## From source

See [[Building from Source]].

## Updating

Replace the `Dubgedrifted.vst3` folder with the new one. Your presets live outside the plugin, in
`Documents/Dubgedrifted/Presets` (see [[Presets and Banks]]), and are not touched.

## Uninstalling

Delete the `Dubgedrifted.vst3` folder from your VST3 folder. Your banks stay in `Documents/Dubgedrifted/Presets`.
