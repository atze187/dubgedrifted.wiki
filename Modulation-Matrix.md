# Modulation Matrix

32 routings in four tabs of eight slots, plus the tab **ALLE** ("all"), which lists every used slot.

## A slot

| Column | Meaning |
|---|---|
| Number | Switches the slot on and off |
| Source | What modulates: an LFO, Drift, Random, the envelope or a MIDI source |
| Amount | -100 % to +100 %. Negative amounts invert the movement. |
| Destination | What is modulated, grouped by block |
| Amount mod | Optional second source that scales the amount, for example the mod wheel deciding how far an LFO moves the cutoff |
| **UNI** | Polarity of the source: unipolar or bipolar |

Double-click a row to clear it.

## Groups

- Double-click a tab to rename it (for example *DRIFT*, *SPACE*, *PERFORM*). Names are stored in the preset.
- The **ON** button on a tab mutes all eight slots of the group without deleting them.
- The number on a tab shows how many slots are in use.
- Groups only organise the slots. They have no influence on the sound.

## Destinations

- Oscillators: pitch, fine tune, level, pan, stereo width, wave shape
- Filter: cutoff, resonance, drive, mix
- Texture: saturation, resonator frequency and feedback, bit depth, crush rate, crush mix, mix
- Delay: time, feedback, mix, tone, wow
- Reverb: size, decay, damping, mix
- Shimmer: amount, mix, feedback, pitch, diffusion, tone
- Output: pan, width, volume
- Modulators: LFO rate, depth and phase; drift rate and range

Because LFO and drift settings are destinations, one modulator can modulate another.

## Automation

The amounts of the eight slots in the first tab are host parameters and can be automated (*Mod Slot 1 Amount* to
*Mod Slot 8 Amount*). The other slots cannot.
