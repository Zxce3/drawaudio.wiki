# MIDI and WAV

## MIDI export (`exportMidi` in `src/lib/midi.ts`)

Standard MIDI File, **format 1**, 480 PPQ. One grid column is a sixteenth note (120 ticks).

- Track 0 is the conductor: song name, tempo (`60,000,000 / bpm` µs per quarter) and time signature (`beatsPerBar / 4`).
- Each song track becomes one MIDI track on its own channel (channel 10, the drum channel, is skipped).
- Each row's pitch comes from `getRowPitch(scale, gridSize, row).midi` ([[Scales and Pitch]]).
- A note is its first cell plus the cells tied to it (long notes, see [[Data Model]]). Note-on at the first column, note-off after its last step, velocity 96. Neighbouring cells without ties are separate notes, exactly as they play.
- Events are sorted by tick, with note-offs before note-ons at the same tick.

Shortcut: **Ctrl+E**, or Song tab → MIDI → Export.

## MIDI import (`parseMidi`, `midiToSong`)

- Parses format 0 and 1 files with running status, meta events and variable-length quantities; reads tempo and time signature.
- Notes are quantised to the nearest sixteenth (`tick / (ppq / 4)`).
- The song length grows to fit the last note (16 steps up to 1,024); the pitch rows stay as in the current song, and later notes are dropped.
- Each note maps to the closest row of the current scale (`findRowForMidi`), so out-of-scale notes snap.
- Durations become long notes (a first cell plus ties); at most 8 tracks are kept; an empty file throws "No notes found".

Imports are limited by the grid: no velocity, pitch bend, controller data, or sub-sixteenth timing.

## WAV recording

| Part | File |
| --- | --- |
| PCM recorder worklet | `src/lib/worklets.ts` (`pcm-recorder`) |
| Engine start/stop | `AudioEngine.startRecording`, `stopRecording` |
| Encoder | `src/lib/wav.ts` (`encodeWav`) |
| UI | `toggleRecording`, `renderLoop` in `song.svelte.ts` |

The recorder taps the output after the compressor, collects left and right frames in the worklet and posts them to the main thread. `encodeWav` writes a canonical 44-byte header followed by interleaved **16-bit PCM** at the context's sample rate.

**Render loop** plays the song once from the start and records for `loop length + 2.5 s`, where loop length is `(60 / tempo / 4) × gridSize`. The extra 2.5 seconds capture the reverb and delay tails. Files are named after the song.
