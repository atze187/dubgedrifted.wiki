# Troubleshooting

## The plugin does not show up

- The whole `Dubgedrifted.vst3` **folder** has to be in the VST3 folder (see [[Installation]]); then rescan.
- It is listed under instruments, not under audio effects.
- On macOS, remove the quarantine flag: `xattr -cr ~/Library/Audio/Plug-Ins/VST3/Dubgedrifted.vst3`

## I hear nothing

- Are all audible oscillators in **MIDI** mode? Then they need notes. Switch one to **AUTO**.
- Check **MUTE** and **LEVEL** of the oscillators and **Volume** in the output section.
- Check the filter: a low cutoff or a highpass or bandpass setting can remove everything.

## The sound does not stop

That can be intended. AUTO and BOTH oscillators always run. **Freeze** holds the reverb, and a delay feedback above
100 % keeps the echoes going. Switch Freeze off, lower the feedback or mute the oscillators.

## An LFO does not do anything

- It needs a routing in the [[Modulation Matrix]], with the slot and its group switched on and an amount other than 0.
- With **SYNC** on, a routing to that LFO's *Rate* has no effect.

## A CC source stays at zero

In version 0.1.1 the CC slots cannot be assigned from the editor yet. Use the mod wheel, aftertouch or host automation.

## My bounce sounds different

See *Bouncing and rendering* in [[Host Integration]].

## The render never finishes, or is much longer than expected

The plugin reports an infinite tail. Set a fixed render length in your host.

## Anything else

Please open an [issue](https://github.com/atze187/dubgedrifted/issues) with your operating system, DAW, plugin version
and the steps to reproduce.
