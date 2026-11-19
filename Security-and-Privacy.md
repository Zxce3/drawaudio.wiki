# Security and Privacy

## Privacy

- No accounts, analytics or tracking code in the app itself.
- No backend: songs, audio and settings never leave the browser. Share links store the song in the URL fragment (`#s=...`), which is not sent to servers.
- Storage is `localStorage` only ([[Sharing and Storage]]). Clearing site data removes everything.
- The hosting layer (GitHub Pages and Cloudflare) sees ordinary web request logs, like any website.

## Untrusted input

Share links, saved songs and MIDI files are all untrusted:

- `sanitizeSong` whitelists and clamps every field, so extreme values (for example a cutoff of 1e9 or a delay feedback above 0.9, which would explode) cannot reach the audio graph;
- MIDI parsing is bounds-checked and limited by the grid and track caps;
- text from songs is rendered by Svelte (escaped) and never as HTML;
- JSON-LD output escapes `<`.

## Loudness safety

A `DynamicsCompressorNode` sits at the end of the chain, delay feedback is capped at 0.9, per-voice level scales with `1/sqrt(unison)` and pitch range is limited to audible, comfortable frequencies ([[Scales and Pitch]]).

## Permissions

The app requests none: no microphone (recording captures the app's own output through the Web Audio graph), no camera, no location.

## Dependencies

Runtime code has no third-party network calls. Dev dependencies are managed with Bun (`bun.lockb`); GitHub Dependabot alerts for the repository should be reviewed periodically.

## Reporting a problem

Open an issue at <https://github.com/Zxce3/drawaudio/issues>. For a sensitive security report, contact the maintainer privately through the GitHub profile.
