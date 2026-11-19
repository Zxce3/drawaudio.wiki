# Architecture

DrawAudio is a fully static SvelteKit app. `@sveltejs/adapter-static` prerenders every route; there is no backend.

## Layers

```
UI components (Svelte 5)         src/lib/components/app/*
        │ reads / mutates
State (runes)                    src/lib/song.svelte.ts   ($state song + ui)
        │ owns one
Audio engine                     src/lib/audio.ts         (Web Audio graph + scheduler)
        │ uses
Workers and worklets             worker.ts, worklets.ts, grain-worklet.ts
```

Pure logic with no DOM lives in separate modules so it can be unit tested with Bun: `types.ts`, `storage.ts`, `scales.ts`, `midi.ts`, `wav.ts`, `songs.ts`, `seo.ts`.

## Source map

| File | Role |
| --- | --- |
| `src/lib/types.ts` | Types, defaults, `PARAM_RANGES` / `PARAM_CHOICES` validation tables, sound presets |
| `src/lib/song.svelte.ts` | The reactive `song` and `ui` objects, undo/redo history, editing actions, recording and render loop, toast |
| `src/lib/audio.ts` | `AudioEngine`: graph construction, look-ahead scheduler, voices, effects, analyser, recorder |
| `src/lib/worker.ts` | Metronome worker that only posts ticks |
| `src/lib/worklets.ts` | Bit crusher and PCM recorder processors (loaded from Blob URLs) |
| `src/lib/grain-worklet.ts` | Grain processor for the reverse and pitch delay modes |
| `src/lib/wavetables.ts` | Builds the four wavetables from harmonic amplitudes |
| `src/lib/filter.ts` | Filter response used by the filter graph UI |
| `src/lib/scales.ts` | 18 scales, row to pitch mapping, MIDI row lookup |
| `src/lib/storage.ts` | Sanitizing, matrix bit packing, localStorage songs, share links |
| `src/lib/midi.ts` | Standard MIDI File writer and parser, MIDI to song |
| `src/lib/wav.ts` | 16-bit PCM WAV encoder |
| `src/lib/songs.ts` | 21 example songs defined with a compact note DSL |
| `src/lib/shortcuts.ts` | The single shortcut table and key router |
| `src/lib/help.ts`, `tour.ts` | Help popover text and the 14-step guided tour |
| `src/lib/pwa.svelte.ts` | Service worker registration, update and install state |
| `src/lib/seo.ts`, `examples.ts` | Metadata, JSON-LD, example page data |
| `src/service-worker.ts` | Offline cache |
| `src/routes/` | `/`, `/examples/`, `/examples/[id]/`, `/sitemap.xml` |

## State management

`song` is a single `$state` object (Svelte 5 runes) that matches the `Song` type. Components mutate it directly. The audio engine receives the same object and reads it every time it schedules a step, so edits during playback are heard on the next step with no messaging layer.

`ui` is a second `$state` object for transient values (playing, current step, tool, open dialogs, recording time, toast, visualizer style).

### Undo and redo

`commit()` stores `JSON.stringify(song)` in a history array (limit 100) and skips duplicates. `undo` and `redo` restore a snapshot with `Object.assign(song, JSON.parse(...))`. Dragging and slider moves commit once on release. `replaceSong` (load, import, share link) resets the history.

## Rendering the grid

`Grid.svelte` draws to a `<canvas>` and handles pointer and keyboard input itself. It is exposed to assistive tech as `role="application"` with an accessible description. The playhead position comes from `engine.onStep`, which fires when the audio clock reaches a scheduled step (see [[Audio Engine]]).

## Routes

| Route | Purpose |
| --- | --- |
| `/` | The app. Reads `#s=<hash>` (share link) or `?song=<id>` (example) on load |
| `/examples/` | Gallery of all example songs (crawlable HTML) |
| `/examples/[id]/` | One page per song with description, metadata and an Open button |
| `/sitemap.xml` | Generated at build time from the example list |

`+layout.ts` sets `prerender = true` and `trailingSlash = 'always'`. See [[SEO]].

## Design decisions

- **No backend.** Privacy by construction; hosting is free and static. See [[Security and Privacy]].
- **Sanitize everything that is loaded.** Share links, localStorage and MIDI files are untrusted input. See [[Sharing and Storage]].
- **Worklets from Blob URLs.** The crusher and recorder are tiny strings compiled at runtime, so there is no extra bundler step.
- **One shortcut table.** The handler and the help screens read the same array.
- **Manual service worker registration.** Lets the page show a "Reload" banner instead of swapping code in the middle of a song. See [[PWA and Offline]].
