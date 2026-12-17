# Host Integration

## Track type

Dubgedrifted is an instrument with a stereo output and no audio input. Put it on a MIDI (instrument) track.

## Transport and tempo

The engine runs freely: AUTO oscillators, drift and free LFOs keep going whether the transport runs or not. The host
tempo is used for synced LFOs, synced random sources and the synced delay. LFOs with **HOST LOCK** also follow the song
position.

## Automation

The parameters of oscillators, effects, output, LFOs, drift, random sources and the envelope are host parameters, plus
the amounts of the first eight matrix slots. Routings, effect order and group names are part of the preset and the
project state, but not automatable.

## Saving projects

The complete sound, including the seed, is saved with the project. Reopening a project or duplicating a track keeps the
seed, also for presets with *random seed on load*.

## Bouncing and rendering

- **Renders are not necessarily identical to what you just heard.** The seed is fixed, but the engine does not restart
  at the transport start. Two passes match only if both start right after the plugin was loaded or re-prepared by the
  host. If a particular moment matters, record it.
- **Tail:** Dubgedrifted reports an infinite tail, because Freeze holds the reverb indefinitely and the delay can
  self-oscillate. If your host offers "render until the tail ends", set a fixed render length instead.

## CPU

The meter at the top right shows the load of the plugin. Shimmer and reverb are the most expensive parts.
