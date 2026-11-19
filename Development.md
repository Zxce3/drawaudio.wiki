# Development

## Requirements

- [Bun](https://bun.sh) (package manager, test runner, script runner)
- A recent Chromium or Firefox for testing audio

## Setup

```bash
git clone https://github.com/Zxce3/drawaudio.git
cd drawaudio
bun install
bun run dev        # http://localhost:5173
```

## Scripts

| Command | Purpose |
| --- | --- |
| `bun run dev` | Vite dev server (service worker is not registered in dev) |
| `bun run build` | Static build into `build/` |
| `bun run preview` | Serve the build (needed to test the PWA) |
| `bun run check` | `svelte-kit sync` and `svelte-check` (type check) |
| `bun test` | Unit tests |
| `bun run audit:seo` | SEO checks on `build/` |
| `bun run generate-impulse` | Generate synthetic impulse responses (`scripts/generate-impulse.ts`) |

## Project layout

```
src/
  app.html, app.css, app.d.ts
  service-worker.ts
  lib/            engine, state, storage, midi, scales, songs, seo ...
    components/
      app/        DrawAudio UI (Grid, Transport, SidePanel, tabs ...)
      ui/         shadcn-svelte primitives
  routes/         +layout, +page, examples/, sitemap.xml/
static/           icons, manifest, impulse responses, robots.txt, og-image
tests/            bun tests
scripts/          audit-seo.ts, generate-impulse.ts
docs/             screenshots, search-console.md
```

See [[Architecture]] for what each file does.

## Conventions

- Svelte 5 runes (`$state`, `$derived`, `$effect`); shared state in `.svelte.ts` modules.
- Keep pure logic out of components so it can be tested under Bun.
- Validate anything that comes from outside through `sanitizeSong`.
- One source for repeated lists: shortcuts (`shortcuts.ts`), help text (`help.ts`), tour (`tour.ts`), SEO constants (`seo.ts`).
- Audio changes: schedule on the audio clock (`ctx.currentTime`), use `setTargetAtTime` for live parameter changes so sliders do not click, and disconnect nodes when notes end.

## Recipes

### Add a sound parameter

1. Add the field and a default to `SoundParams` and `DEFAULT_SOUND` in `types.ts`.
2. Add a range to `PARAM_RANGES` (numbers) or options to `PARAM_CHOICES` (strings).
3. Use it in `AudioEngine.playNote` (or `playColumn` for sequencing).
4. Add a control in the right tab (`SoundTab.svelte` or `SequencerTab.svelte`) using `ParamSlider`, and a help entry in `help.ts`.
5. Add a test if it affects saving ([[Testing and CI]]).

### Add an effect

1. Add fields and defaults to `Effects` and `DEFAULT_EFFECTS`, plus ranges.
2. Create the nodes in `AudioEngine.setup()` and wire them into the chain ([[Signal Chain]]).
3. Apply values in `applyEffects()` with `setTargetAtTime`.
4. Add a `Section` in `EffectsTab.svelte` with an on/off switch.

### Add a scale

Add an entry to `SCALES` in `scales.ts` (names from C). It appears in the dropdown automatically and is valid in saved songs.

### Add a shortcut

Add an object to `SHORTCUTS` in `shortcuts.ts`. The help screens update on their own.

### Add an example song

See [[Example Songs]].

## Debugging audio

- Dev tools → Application → Service Workers: unregister while debugging caching issues.
- If a rebuild gives 404 for hashed files while `vite preview` runs, restart the preview.
- `chrome://webaudio-internals` shows the live audio graph.
