# Effects

All four oscillators run through the same chain of four blocks. A limiter always sits at the end.

## Order and bypass

Drag a block by its handle to move it in the chain; all 24 orders are possible. The **ON** button bypasses a block.
Click a block to see its controls. The order is stored in the preset. On a change of order the chain ducks briefly.

## Filter

A 12 dB state-variable filter.

| Control | Meaning |
|---|---|
| Type | Morphs continuously through lowpass, bandpass, highpass and notch |
| Cutoff | 20 Hz to 20 kHz |
| Resonance | Emphasis at the cutoff |
| Drive | Saturation in the filter |
| Mix | Dry to filtered |

## Texture

| Control | Meaning |
|---|---|
| Saturation | Soft to hard distortion |
| Resonator Freq / Feedback | A tuned comb filter. It does not follow MIDI notes by itself. |
| Bit Depth | 16 bits down to 1 bit |
| Crush Rate | Sample rate reduction, hold time of 1 to 64 samples. The aliasing is intended. |
| Crush Mix | Level of the bitcrusher |
| Mix | Dry to textured |

## Delay

A tape delay.

| Control | Meaning |
|---|---|
| Time | Free time up to about 10 s. Changes glide, like on tape. |
| Sync / Division | Note values from 1/32 to 64 bars, straight, dotted or triplet. Values longer than about 9.9 s are clamped. |
| Feedback | 0 to 110 %. Above 100 % the delay can self-oscillate. |
| Tone | Lowpass on the repeats |
| Wow | Wow and flutter |
| Mix | Dry to delayed |

## Space

Reverb and shimmer, running in parallel.

| Control | Meaning |
|---|---|
| Reverb Size, Decay, Damping, Mix | A large reverb, decay up to 60 s |
| **Freeze** | Holds the reverb tail indefinitely. The frozen tail loses its damping colour. |
| Shimmer Amount | How much pitch-shifted signal is fed back into the shimmer reverb |
| Shimmer Mix | Wet level of the shimmer |
| Shimmer Feedback | Length of the shimmer tail |
| Shimmer Pitch | Shift in semitones, -24 to +24 (default an octave up) |
| Shimmer Diffusion, Tone | Smear and brightness of the shimmer |

## Output

Below the chain: **Pan**, **Width** (mid/side, 0 to 200 %) and **Volume** (-60 to +12 dB), followed by the limiter at
-0.3 dBFS.
