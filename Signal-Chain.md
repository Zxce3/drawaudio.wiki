# Signal Chain

The graph is built once in `AudioEngine.setup()`. Per-track channels are added or removed by `syncTracks()`.

```
voice (per note) → track input (volume) → panner → bus
                                        └→ reverb send → convolver → reverb mix ─┐
bus → distortion → EQ low → EQ mid → EQ high ─┬→ ring mod ─────────┐               │
                                              ├→ bit crusher ──────┤               │
                                              ├→ chorus ───────────┤               │
                                              └→ dry ──────────────┴→ master       │
master → tape / vinyl (wet + dry) → duck (sidechain) ─┬→ compressor → analyser → out
                                                      └→ stereo spread → compressor
bus → delay (feedback network or grain worklet) → delay mix → compressor
reverb mix → compressor
```

(The comment block at the top of `audio.ts` has the original simplified diagram.)

## Stages

| Stage | Node(s) | Notes |
| --- | --- | --- |
| Track channel | `GainNode` (volume), `StereoPannerNode`, send `GainNode` | One per track. Volume, pan and reverb send are track settings |
| Reverb | `ConvolverNode` plus mix gain | Impulse buffer is the chosen response; decay shortens the buffer. Rebuilt only when type or decay changes (`reverbKey`) |
| Distortion | `WaveShaperNode` | Curve generated from the amount (0 to 50); oversampling on |
| EQ | three `BiquadFilterNode` | Low shelf, peaking mid, high shelf, ±12 dB |
| Ring modulator | oscillator driving a gain's `gain` AudioParam | 20 to 2000 Hz, wet/dry |
| Bit crusher | `AudioWorkletNode` (`bit-crusher`) | Bit depth 1 to 16, sample-rate reduction as a fraction |
| Chorus | short `DelayNode` modulated by an LFO | wet/dry |
| Tape | modulated delay (wow and flutter LFOs) → saturation `WaveShaper` → tone filter | Hiss noise source mixed in |
| Vinyl | looped crackle buffer plus warmth filter | Shares the tape stage |
| Sidechain duck | `GainNode` automated from the scheduler | See below |
| Stereo spread | short delay on one side, panned | Widens the image |
| Delay | two `DelayNode` with a 2x2 feedback matrix, panners | Modes below |
| Master | `GainNode` → `DynamicsCompressorNode` → `AnalyserNode` | The compressor acts as a safety limiter |

## Delay modes

`pingpong`, `mono`, `stereo` and `slapback` reconfigure the gains of the feedback matrix (`inL`, `inR`, `llFb`, `rrFb`, `lrFb`, `rlFb`), the pans and the time. `reverse` and `pitch` route through the grain AudioWorklet (`grain-worklet.ts`), which reads a delayed buffer with grains, backwards or pitch shifted by `delayPitch` semitones. If the worklet is unavailable the engine falls back to a normal delay (`grainMode` check in `applyEffects`).

With **Sync** on, the delay time is a musical division (`1/4`, `1/8`, `1/16`, dotted `1/8d`) of the current tempo.

## Sidechain ducking

`pumpSidechain(time)` runs inside the scheduler. On every `1/4` (4 steps), `1/8` (2), `1/16` (1) or `1/8d` (3) step it drops the `duck` gain to `1 - amount` and ramps linearly back to 1 over the release time. Because it is scheduled on the audio clock it stays in time and needs no actual kick track to trigger it.

## Parameter changes

`applyEffects()` pushes the `song.effects` values into the graph using `setTargetAtTime(value, now, 0.05)` so sliders never click. It is called when effects change and `syncTracks()` is called when tracks change.
