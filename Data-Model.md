# Data Model

All types live in `src/lib/types.ts`.

## Song

```ts
interface Song {
  name: string;            // max 60 chars when loaded
  tempo: number;           // 30 – 240 bpm
  gridSize: number;        // pitch rows: 8 | 16 | 32 | 64
  steps: number;           // song length in steps (columns): 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024
  beatsPerBar: number;     // 2 – 7
  scale: string;           // key of SCALES
  pattern: 'forward' | 'backward' | 'bounce' | 'columns' | 'random';
  swing: number;           // 0.25 – 0.75, 0.5 = straight
  humanizeTiming: number;  // 0 – 1
  humanizeVelocity: number;// 0 – 1
  effects: Effects;        // see [[Effects]]
  tracks: Track[];         // 1 – 8
  activeTrack: number;
}
```

## Track

```ts
interface Track {
  id: string;
  name: string;            // max 40 chars
  matrix: boolean[][];     // [row][col], row 0 = highest pitch
  ties: boolean[][];       // ties[row][col]: this cell continues the note before it (a held note)
  params: SoundParams;     // see [[Sound Parameters]]
  volume: number;          // 0 – 1
  pan: number;             // -1 – 1
  reverbSend: number;      // 0 – 1
  mute: boolean;
  solo: boolean;
}
```

The matrix is `gridSize` rows by `steps` columns of booleans. A note is a `true` cell; a long note is a run of adjacent `true` cells in a row (the engine plays each column, and note length / gate shape the sound).

## Defaults

`createSong()` returns: name "Untitled", 80 bpm, 16×16, 4/4, Pentatonic scale, forward, one track "Synth 1". `createTrack` uses volume 0.8, pan 0, reverb send 0.3.

## Validation tables

- `PARAM_RANGES`: `[min, max]` for every numeric sound and effect parameter.
- `PARAM_CHOICES`: the allowed strings for every enum-like field.
- `GRID_SIZES`, `TIME_SIGNATURES`.

`sanitizeSong` uses them to repair any data that comes from outside the app ([[Sharing and Storage]]). When you add a parameter, add it to the defaults and, if numeric, to `PARAM_RANGES`, otherwise loaded songs cannot carry it (it falls back to the default).

## Compact (stored) form

`toCompact(song)` replaces every matrix with a packed base64url string: one bit per cell, row-major, `bit = row × size + col`, least significant bit first. A 64-row, 64-step matrix is 512 bytes (about 683 base64 characters) instead of 4096 booleans; the bit index is `row × steps + col`, which is the old square layout when `steps` equals `gridSize`.

**Older songs:** a song without `steps` is read as `steps = gridSize`, so every song and share link saved before song length existed opens exactly as before. A value that is not one of the allowed lengths also falls back to `gridSize`.

## Held notes (ties)

A note is a lit cell plus the cells tied to it. `ties[r][c]` is true when cell `(r, c)` is the continuation of `(r, c-1)`; a note's length in steps is `heldSteps(ties, row, col)`. Rules:

- a tie is only valid when both its cell and the previous cell are lit (`cleanTies` removes any other tie when data is loaded);
- erasing or redrawing a cell clears its tie and the tie of the cell after it;
- the compact form stores `ties` (packed like `matrix`) only for tracks that have any, so songs without held notes keep the exact old format and links;
- the audio engine starts a voice only on the first cell of a note and holds it for `heldSteps` steps (explicit length wins over the track's Note length and ratchet), and MIDI export and import use the same rule.
