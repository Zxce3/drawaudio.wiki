# Testing and CI

## Unit tests (`bun test`)

25 tests in three files:

**`tests/core.test.ts`**
- row pitch: the top row is highest and the range stays audible for every grid size;
- matrix packing round-trips;
- `sanitizeSong` clamps and repairs bad input;
- the compact form survives sanitizing;
- MIDI export then import keeps notes;
- further checks for scales, example songs and storage.

**`tests/mcp.test.ts`**
- create/edit/describe round trips, validation errors, share-link format, MIDI export and import;

**`tests/seo.test.ts`**
- titles and descriptions are within sensible lengths, canonical and breadcrumb helpers, JSON-LD escaping, example metadata.

Run a single file with `bun test tests/core.test.ts`.

## Type check

`bun run check` runs `svelte-check` (0 errors expected).

## SEO audit

`bun run build && bun run audit:seo` ([[SEO]]).

## Manual checklist before a release

1. Play a few example songs, switch tabs, draw on a 64×64 grid.
2. Record a WAV and export a MIDI file, import it again.
3. Open a share link in a private window.
4. Build, preview, go offline in DevTools, reload ([[PWA and Offline]]).
5. Lighthouse on the home page.

## Continuous integration

`.github/workflows/deploy.yml` runs on every push to `main` (and manually):

1. checkout, set up Bun, `bun install`;
2. `bun run build` (with the optional verification variables);
3. `bun run audit:seo`: a failing audit stops the deploy;
4. upload `build/` as the Pages artifact;
5. deploy job publishes it ([[Deployment]]).
