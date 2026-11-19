# PWA and Offline

DrawAudio is an installable Progressive Web App that works fully offline after the first visit.

## Files

| File | Role |
| --- | --- |
| `static/manifest.webmanifest` | Name, `start_url: ./`, `display: standalone`, theme `#09090b`, icons (192, 512, maskable 512, SVG) |
| `static/icons/` | App icons |
| `src/service-worker.ts` | Cache logic |
| `src/lib/pwa.svelte.ts` | Registration, update, install and online state (`pwa` rune object) |
| `src/lib/components/app/PwaStatus.svelte` | Offline badge, update banner, Install button |
| `src/app.html` | Inline splash screen (hidden on `/examples` via the `no-splash` class) |

## Service worker

`svelte.config.js` sets `serviceWorker: { register: false }`; the app registers `service-worker.js` itself (not in dev, because dev serves unbundled modules that would be cached stale).

- **install**: opens cache `drawaudio-<version>` and adds `build` (hashed JS/CSS), `files` (static assets including the impulse responses and icons) and `prerendered` pages. It does **not** call `skipWaiting`.
- **activate**: deletes older caches, claims clients and posts `OFFLINE_READY` so the UI can show the badge.
- **fetch**: GET requests to the same origin are **cache first** (navigations ignore the query string so `?song=` works offline), falling back to the network and caching good basic responses. If offline and uncached, navigations get the app shell.
- **message** `SKIP_WAITING`: activates a waiting worker.

## Updates

A new deploy produces a new `version`, so a new cache. The old worker keeps serving until the user presses **Reload** in the update banner (`applyUpdate` sends `SKIP_WAITING`; `controllerchange` triggers one reload). This means an update never swaps code in the middle of a song, and the song is autosaved. The page also checks for updates hourly while open.

## Install

`beforeinstallprompt` is captured so the app can show its own **Install** button (`install()`); `appinstalled` and `display-mode: standalone` are tracked. Browsers without that event (Safari) use Share → Add to Home Screen.

## Testing offline

1. Build and serve: `bun run build && bun run preview`.
2. Open the app, wait for "Ready to work offline".
3. DevTools → Network → Offline, then reload. The app, example songs and impulse responses still load.
