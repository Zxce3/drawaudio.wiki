# Audio Engine

`AudioEngine` in `src/lib/audio.ts` (about 1000 lines) owns the `AudioContext`, the effects graph, the scheduler and every voice. `song.svelte.ts` creates one lazily (`getEngine`) and disposes it when needed.

## Initialization

`initialize()` must run from a user gesture. It:

1. creates the `AudioContext` and the master chain (see [[Signal Chain]]);
2. loads the grain delay worklet and the crusher and recorder worklets (`addWorklet` wraps source text in a Blob URL);
3. creates a metronome `Worker`;
4. fetches and decodes the impulse responses in `static/` (`impulse-plate-reverb.wav`, `impulse-guitar-cab.wav`, `impulse-drum-room.wav`);
5. generates a noise buffer and a vinyl crackle buffer.

Failures set `ui.audioError` so the UI can explain what happened.

## The look-ahead scheduler

JavaScript timers are not precise enough for music, so scheduling is separated from timing:

- `worker.ts` is a Web Worker that posts a `tick` every 25 ms. Workers are not throttled in background tabs, so playback keeps going when the tab is hidden.
- On each tick `schedule()` queues every step that starts within the next 120 ms: `while (nextTime < ctx.currentTime + 0.12)` it calls `playColumn`, advances the step and adds one step duration.
- A step is a sixteenth note: `60 / tempo / 4` seconds.
- `start()` begins 60 ms in the future so the first column is not late.
- The song's steps are its columns (`song.steps`, up to 1,024): `advance()` wraps at that length, so the loop is the whole song. The UI is told about a step only when the audio clock reaches it: a `requestAnimationFrame` pump drains a queue of `{ step, time }` and calls the `onStep` listeners. The playhead therefore matches what you hear, not what was scheduled.

### Playback patterns

`advance()` chooses the next column: `forward`, `backward`, `bounce` (ping-pong with a direction flag), `columns` (jump to the next column that has a note on any track) and `random`.

### Swing and humanize

- Swing delays every odd column by `min(0.75, (swing - 0.5) * 2) * stepDuration`.
- Humanize adds timing jitter (up to 0.4 of a step scaled by the slider, slightly biased late) and reduces the level randomly by up to 60 % of the slider value.

## From a column to notes

`playColumn(col, time, stepDuration)` for each audible track (muted tracks and, when any solo is set, non-solo tracks are skipped):

1. collect the rows that start a note in this column (cells tied to the previous column only make that note longer; `heldSteps` gives each note's length);
2. `expandChords` stacks scale degrees (chord tables such as triad `[0,2,4]`, 7th, 9th, add9, sus2, sus4, power, octave; inversions raise the lowest notes an octave; frequencies are de-duplicated);
3. if the arpeggiator is on, `arpSequence` builds a pool across the chosen octaves and orders it (up, down, updown, random, pedal, converge, diverge), then the step is split into `arpNotes` slots;
4. otherwise each frequency plays, repeated `ratchet` times inside the step;
5. note hold time is `stepDuration * steps * gate`, where `steps` is the held length of a long note if there is one, otherwise the track's Note length (or the slot length when arp fit is on). With chords or the arpeggiator the longest held note in the column sets the length; ratchet is ignored for long notes.

## Voices

`playNote` builds a fresh small graph for every note and tears it down when the oscillators end (`onended` disconnects everything):

```
oscillators (unison, optional FM) + sub + noise
   → low-pass (optional envelope sweep) → high-pass (optional)
   → ADSR gain → track input
```

Details:

- **Level** is `0.35 / sqrt(unison) * humanizeLevel`, which keeps loudness roughly constant as voices stack.
- **Unison** spreads detune evenly across `[-detune, +detune]` cents.
- **FM** uses a modulator at `freq × fmRatio`; depth is `fmAmount × freq × 1.5` and decays quickly after the attack and decay time.
- **Pitch envelope** starts the oscillator `pitchEnvSemitones × 100` cents away and ramps back over `pitchEnvTime`.
- **Filter envelope** starts at `cutoff × 2^(amount × 4)` (up to four octaves) and ramps exponentially down to `cutoff`.
- **Glide** ramps from the previous frequency of that track over `glide × 0.25` seconds.
- **Waveforms**: native oscillator types, a pulse built as a `PeriodicWave` (cached by width) and wavetables built from harmonic amplitudes (cached by name and morph position, `wavetables.ts`).
- Cut-off is clamped below the Nyquist frequency.

`preview(track, row)` plays a one-off note immediately for click feedback.

## Metering and visualization

The engine owns analyser nodes. `getBands`, `getWaveform` and `getLevel` feed the visualizer and the level meter without allocating per frame (typed arrays are reused).

## Recording

`startRecording()` taps the output into the PCM recorder worklet, which posts left and right frames to the main thread. `stopRecording()` concatenates the chunks and `encodeWav` (`wav.ts`) returns a 16-bit PCM WAV `Blob`. "Render loop" plays one pass and records for one loop plus 2.5 seconds so reverb and delay tails are included. See [[MIDI and WAV]].

## Cleanup

`dispose()` stops playback, closes the context and releases the worker.
