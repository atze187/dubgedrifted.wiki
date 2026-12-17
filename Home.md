# Dubgedrifted

**Dubgedrifted** is a free VST3 instrument for Windows (and, experimentally, macOS and Linux) for generative drones,
soundscapes and slowly changing textures. Four oscillators feed one shared effect chain, and a modulation matrix with
LFOs that drift on their own keeps the sound moving. It runs without any input, can be played by MIDI, or both at once.

Load a preset, wait, and it never quite sounds the same from one minute to the next.

![The Dubgedrifted editor with four oscillators, the effect chain, an LFO and the modulation matrix](images/edit-view.png)

## Features

- Four oscillators (sine, triangle, saw, square, noise), each in **AUTO** (always running), **MIDI** (played by notes)
  or **BOTH** (always running, a held note replaces the pitch)
- Four effect blocks in any order: **Filter**, **Texture** (saturation, resonator, bitcrusher), **Delay** (tape delay with
  host sync) and **Space** (reverb with **Freeze**, plus shimmer), and a limiter at the end
- Four LFOs with **relative randomness** (rate, depth and shape drift around the values you set), four drift sources,
  two random sources and an AHDSR envelope
- Modulation matrix with 32 slots in four nameable groups; a modulator can modulate another modulator, and the amount
  of a routing can be modulated too
- **Performance view** with spectrum, spectrogram, vector scope and a few controls for playing live
- 24 factory presets in six categories, your own presets in banks, export and import as zip
- Resizable window (900 × 560 up to 1800 × 1400)

## Pages

- [[Installation]]
- [[Quick Start]]
- [[User Interface]]
- [[Oscillators]]
- [[Effects]]
- [[Modulation]]
- [[Modulation Matrix]]
- [[Performance View]]
- [[Presets and Banks]]
- [[Host Integration]]
- [[Troubleshooting]]
- [[Building from Source]]

## Requirements

- Windows x64, macOS 11 or newer (Apple Silicon or Intel), or Linux x86_64
  (macOS and Linux are built and tested in CI only, see [[Installation]])
- A VST3 host (DAW)

## License

Dubgedrifted is free software under the **GNU Affero General Public License v3.0**.
It is built with [JUCE](https://juce.com) (AGPLv3) and the Steinberg VST3 SDK (MIT).
VST is a registered trademark of Steinberg Media Technologies GmbH.
