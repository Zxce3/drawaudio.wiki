# Effects

Effects are song-wide and live in `song.effects` (the `Effects` interface in `src/lib/types.ts`). Every effect has an `...Enabled` flag. Graph details are in [[Signal Chain]]; how to use them is in [[Tutorials]].

![FX tab](images/tab-fx.png)

| Effect | Parameters (range) | Notes |
| --- | --- | --- |
| Reverb | `reverbMix` 0–1, `reverbDecay` 0.1–1, `impulse` reverb / guitar / drum | Convolution with a bundled impulse response. Per-track `reverbSend` sets how much of each track enters it |
| Delay | `delayMode`, `delaySync`, `delayDivision`, `delayTime` 0.01–1 s, `delayFeedback` 0–0.9, `delayMix` 0–1, `delayPitch` −12–12 | Modes: pingpong, mono, stereo, slapback, reverse, pitch. Slapback caps the time at 0.12 s and zeroes feedback |
| Distortion | `distortion` 0–50 | Waveshaper curve, 4x oversampling |
| Stereo spread | `spread` 0–1 | Short panned delay of the mix |
| Chorus | `chorus` 0–1 | LFO-modulated short delay |
| Ring mod | `ringFreq` 20–2000 Hz, `ringMix` 0–1 | Carrier oscillator multiplies the signal |
| Bit crusher | `crusherBits` 1–16, `crusherRate` 0.02–1, `crusherMix` 0–1 | AudioWorklet |
| Tape | `tapeWow` 0–1, `tapeSaturation` 0–1, `tapeHiss` 0–1 | Pitch wobble, soft saturation, tone filter and hiss |
| Vinyl | `vinylCrackle` 0–1, `vinylWarmth` 0–1 | Looped crackle buffer and warm filtering |
| Sidechain | `sidechainAmount` 0–1, `sidechainRelease` 0.03–0.6 s, `sidechainDivision` | Ducks the mix on the beat |
| EQ | `eqLow`, `eqMid`, `eqHigh` −12–12 dB | Low shelf 200 Hz, peaking 1200 Hz (Q 0.8), high shelf 4500 Hz |

Defaults: reverb and delay (ping-pong) are on at 0.3 mix; everything else is off.

## Impulse responses

`static/impulse-plate-reverb.wav`, `impulse-guitar-cab.wav` and `impulse-drum-room.wav` are loaded and decoded when the engine starts and are part of the offline cache. `scripts/generate-impulse.ts` can generate synthetic impulses (`bun run generate-impulse`).

## Delay time maths

Synced time is `60 / tempo × beats`, with `1/4` = 1 beat, `1/8` = ½, `1/16` = ¼ and dotted `1/8` = ¾. The right channel of the *stereo* mode is 1.33× longer for width.
