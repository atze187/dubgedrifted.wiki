# Modulation

Modulators do nothing until you route them to a destination in the [[Modulation Matrix]].

## LFO 1–4

| Control | Meaning |
|---|---|
| Shape | Sine, Triangle, Saw Up, Saw Down, Square, Random, Sample & Hold |
| Rate Hz | 0.001 to 50 Hz |
| **SYNC** + note value | Rate from the host tempo, 1/32 to 64 bars, straight, dotted or triplet. While Sync is on, a matrix routing to this LFO's Rate is ignored. |
| Depth | Output level of the LFO |
| Phase | Start phase |
| **HOST LOCK** | The phase follows the song position. Off: the LFO runs freely. |
| **RETRIGGER** | A new note restarts the LFO |

### Relative randomness

Three controls per LFO that let it wander around its own settings. They move slowly and without jumps.

| Control | At 100 % |
|---|---|
| **Rate Drift** | The rate moves between half and double the set rate, at any speed |
| **Depth Drift** | The depth moves between 50 % and 100 % of the set depth |
| **Shape Drift** | The waveform morphs towards a neighbouring shape (not for Random and Sample & Hold) |

## Drift 1–4

Slow random walks between -1 and +1, each with **Rate**, **Range** and **Smoothing**. Good for detuning oscillators
against each other or moving a cutoff without any recognisable cycle.

## Random 1–2

A new random value at a rate in Hz or synced to the tempo, optionally on every MIDI note. **Sample & Hold** jumps to
the new value, **Slew** glides to it in the set slew time.

## Envelope

One AHDSR envelope (attack, hold, decay, sustain, release). It always shapes the level of the oscillators in MIDI mode
and is also available as a matrix source. It is legato: it starts with the first note and does not restart while notes
are held.

## MIDI sources

Note, velocity, release velocity, aftertouch, mod wheel and pitch bend can be used as sources. Velocity, release
velocity and aftertouch are global and follow the most recent note.

The matrix also lists **CC 1** to **CC 8**, eight slots for freely assigned controllers. In version 0.1.1 the editor
has **no control to assign a controller to these slots yet**.

## Seed

All randomness (drift, random sources, relative randomness, tape noise) comes from a seed stored in the preset. See
[[Host Integration]] for what that means for renders.
