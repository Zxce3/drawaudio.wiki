# Sound Parameters

Per-track settings are the `SoundParams` interface in `src/lib/types.ts`. Ranges come from `PARAM_RANGES` and are enforced when untrusted data is loaded ([[Sharing and Storage]]).

## Oscillator

| Parameter | Range / values | Default |
| --- | --- | --- |
| `waveform` | sine, sawtooth, triangle, square, pulse, wavetable | sine |
| `pulseWidth` | 0.05 – 0.95 (pulse only) | 0.5 |
| `wavetable` | organ, vocal, glass, sweep | organ |
| `wavetablePos` | 0 – 1 (morph between 4 frames) | 0 |
| `subLevel` | 0 – 1 (sine one octave down) | 0 |
| `noiseLevel` | 0 – 1 | 0 |
| `unison` | 1 – 8 voices | 1 |
| `detune` | 0 – 100 cents spread | 10 |
| `fmAmount` | 0 – 1 | 0 |
| `fmRatio` | 0.5 – 8 | 2 |

Wavetables are built from 48 harmonics over 4 frames: *organ* uses drawbar-like harmonic sets, *vocal* uses vowel formants (a, e, i, o), *glass* uses sparse bell-like partials, *sweep* moves a spectral peak.

## Envelope and filters

| Parameter | Range | Default |
| --- | --- | --- |
| `attack` | 0 – 2 s | 0.01 |
| `decay` | 0 – 2 s | 0.1 |
| `sustain` | 0 – 1 | 0.6 |
| `release` | 0 – 4 s | 0.25 |
| `lpEnabled`, `cutoff` | 100 – 20000 Hz | on, 6000 |
| `resonance` | 0 – 20 (Q) | 0.7 |
| `hpEnabled`, `hpCutoff` | 20 – 4000 Hz | off, 120 |
| `hpResonance` | 0 – 20 | 0.7 |
| `filterEnvEnabled`, `filterEnvAmount` | 0 – 1 (up to 4 octaves) | off, 0.5 |
| `pitchEnvEnabled` | | off |
| `pitchEnvSemitones` | −24 – 24 | 12 |
| `pitchEnvTime` | 0.005 – 1 s | 0.08 |

## Groove

| Parameter | Range | Meaning |
| --- | --- | --- |
| `gate` | 0.1 – 1 | Fraction of the note length that is held before release |
| `noteLength` | 1 – 5 | 1, 2, 4, 8 or 16 steps |
| `ratchet` | 1 – 4 | Repeats per step |
| `glide` | 0 – 1 | Slide time up to 0.25 s |

## Arpeggio and chords

| Parameter | Values |
| --- | --- |
| `arpMode` | off, up, down, updown, random, pedal, converge, diverge |
| `arpNotes` | 1 – 8 notes per column |
| `arpOctaves` | 1 – 4 |
| `arpFit` | arp notes fill the step instead of using the note length |
| `arpRetrigger` | restart the pattern on every column |
| `chordEnabled` | on/off |
| `chordType` | triad `[0,2,4]`, 7th `[0,2,4,6]`, 9th `[0,2,4,6,8]`, add9 `[0,2,4,8]`, sus2 `[0,1,4]`, sus4 `[0,3,4]`, power `[0,4]`, octave `[0,7]` (scale degrees) |
| `chordInversion` | 0 – 3 |

Chords are built from **scale degrees**, so they always stay in the chosen scale.

## Track settings

`volume` 0 – 1, `pan` −1 – 1, `reverbSend` 0 – 1, `mute`, `solo`, plus a `name` (max 40 characters).

## Presets

| Preset | Character |
| --- | --- |
| Clean | defaults |
| Pluck | triangle, short decay, low sustain, gate 0.5 |
| Pad | sawtooth, slow attack, long release, 4 unison voices, cutoff 1800 |
| Bass | sawtooth, cutoff 700, resonance 4, sub 0.6 |
| Chiptune | pulse width 0.25, fast envelope |
| Bell | sine with FM 0.6, long decay |
| Lead | square, 2 unison voices, resonance 2 |
| Noise | noise level 0.7, short envelope |

Presets are plain partial `SoundParams` objects in `SOUND_PRESETS`; the example songs reuse them ([[Example Songs]]).
