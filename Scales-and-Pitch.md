# Scales and Pitch

`src/lib/scales.ts` defines the 18 scales and how a grid row becomes a note. Rows are **scale degrees**, not semitones, so every cell is in key.

## Scales

| Group | Scales |
| --- | --- |
| Basic | Major, Minor, Pentatonic, Blues, Chromatic |
| Jazz | Dorian, Mixolydian, Bebop |
| World | HarmonicMinor, ReggaeMinor, Phrygian, Japanese |
| Modal | Lydian, Locrian |
| Contemporary | MinorPentatonic, WholeTone, Diminished, Altered |

All scales are written from C using note names (`C`, `Cs`, `D`, ...). `scaleLabel` turns `HarmonicMinor` into "Harmonic Minor".

## Row to pitch

`getRowPitch(scale, gridSize, row)`:

1. Row 0 is the **top** and the highest pitch: `p = gridSize − 1 − row`.
2. The pitch range is kept to 4 to 6 octaves: `span = clamp(ceil(gridSize / scaleLength), 4, 6)`. The base octave is 2 when `span > 4` and 3 otherwise.
3. If the grid has more rows than `scaleLength × span` degrees, rows are spread over the available degrees.
4. `note = notes[degree % len]`, `octave = base + floor(degree / len)`.
5. Frequency is `261.63 Hz × ratio(note) × 2^(octave − 4)` (equal temperament, middle C reference).
6. `isRoot` marks scale roots (highlighted on the grid) and `midi` is the rounded MIDI note number.

So a 64×64 grid never produces inaudible or painful frequencies, and an 8×8 grid still spans several octaves.

## Helpers

- `formatNote(pitch)` returns names like `C#4` for the row labels.
- `findRowForMidi(scale, gridSize, midi)` returns the row whose pitch is closest to a MIDI note (used by MIDI import and the example DSL).
- `getScaleFrequencies(scale, octave)` is used by simple tools and tests.

## Transposing

Transpose moves notes one row at a time, so the interval depends on the scale (a step in Pentatonic is larger than in Chromatic).
