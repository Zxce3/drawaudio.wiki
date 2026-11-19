# Sharing and Storage

Implemented in `src/lib/storage.ts`. Nothing leaves the browser.

## Storage locations

| Key (`localStorage`) | Content |
| --- | --- |
| `drawaudio:autosave` | Current song, written debounced after edits, restored on load |
| `drawaudio:songs` | Array of named saves: `{ id, name, updatedAt, data }` (data in compact form), newest first |
| `drawaudio:viz2` | Visualizer style and opacity |
| `drawaudio:toured` | The guided tour was shown |
| `drawaudio:offline-notified` | The offline-ready toast was shown |

All reads and writes are wrapped in try/catch: private windows or blocked storage degrade gracefully (autosave is best effort).

## Share links

```
https://drawaudio.zxce3.net/#s=<payload>
```

Encoding (`encodeShare`):

1. `toCompact(song)` (packed matrices);
2. `JSON.stringify` → UTF-8 bytes;
3. compress with `CompressionStream('deflate-raw')`;
4. base64url (no padding).

Decoding (`decodeShare`) reverses it with `DecompressionStream` and runs the result through `sanitizeSong`. The song is in the URL **fragment**, which browsers never send to a server. A typical 7-track, 64×64 song is around 1.7 KB of text.

`+page.svelte` checks `location.hash` for `#s=` on load. `?song=<id>` loads one of the built-in example songs instead ([[Example Songs]]).

## Sanitizing untrusted input

`sanitizeSong(raw)` is used for share links, saved songs and imports. It:

- accepts only known grid sizes, scales and playback patterns;
- caps tracks at 8, names at 40 / 60 characters;
- clamps every number to `PARAM_RANGES`, rejects non-finite numbers, rounds integer fields;
- accepts enum values only from `PARAM_CHOICES`;
- keeps booleans only if they are booleans;
- unpacks matrices to the correct size (missing bits are off);
- gives legacy songs without effect toggles sensible defaults (`effectsWithLegacy`);
- always returns a valid song, falling back to defaults field by field.

Unknown fields are dropped, so a crafted link cannot inject anything the app does not model.
