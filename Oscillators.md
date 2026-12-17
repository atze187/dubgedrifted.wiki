# Oscillators

Dubgedrifted has four oscillators in front of one shared effect chain (paraphonic).

## Modes

| Mode | Behaviour |
|---|---|
| **AUTO** | Runs all the time and ignores MIDI notes. |
| **MIDI** | Plays only while notes come in. Its level is shaped by the envelope. |
| **BOTH** | Runs all the time. A held note replaces its pitch; on release it returns to its own pitch. The level stays constant, the envelope does not apply. |

A new note goes to the first free oscillator in MIDI or BOTH mode. If all of them are busy, the oldest note is taken
over. With two oscillators in AUTO and two in MIDI you have two playable voices.

## Controls

| Control | Meaning |
|---|---|
| Waveform | Sine, Triangle, Saw, Square or Noise |
| **MUTE** | Silences the oscillator |
| **PITCH** | Semitones relative to the root note |
| **FINE** | Detune in cents. Small differences between oscillators give slow beating. |
| **SHAPE** | Morphs away from the chosen waveform along Sine → Triangle → Saw → Square. With Noise it sets the colour, dark to bright. |
| **LEVEL** | Volume of the oscillator |
| **PAN** | Position in the stereo field |
| **PHASE** | Phase offset between left and right, for stereo width |

The readout next to the mode buttons shows the pitch and note name, and for MIDI and BOTH the note that is playing.

## Pitch bend

The pitch wheel bends MIDI oscillators by ±2 semitones, and BOTH oscillators while a note is held. AUTO oscillators
ignore it.
