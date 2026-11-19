# MCP Server

DrawAudio ships a [Model Context Protocol](https://modelcontextprotocol.io) server in `mcp/` so AI agents can compose and edit songs. It is a local stdio process: no backend, no network, nothing uploaded. Audio is still played by the web app, so the server returns a **share link** that opens the song in the browser ([[Sharing and Storage]]).

## Install

```bash
git clone https://github.com/Zxce3/drawaudio.git
cd drawaudio && bun install
claude mcp add drawaudio -- bun /absolute/path/to/drawaudio/mcp/server.ts
```

Other clients (Claude Desktop, Cursor, ...): add `{ "command": "bun", "args": ["/absolute/path/to/drawaudio/mcp/server.ts"] }` under `mcpServers`. `bun run mcp` starts it by hand.

## Tools

| Tool | Input | Result |
| --- | --- | --- |
| `list_examples` | none | id, name, size and description of the 21 examples |
| `get_example` | `id` | the song (link, summary, JSON) |
| `list_scales` | none | 18 scales with their notes |
| `list_presets` | none | 8 sound presets and their parameters |
| `get_param_schema` | none | every sound and effect parameter: type, default, range or choices |
| `create_song` | `name`, `tempo`, `scale`, `bars` (1 to 64), `rows` (8 to 64), `swing`, `effects`, `tracks[]` | new song |
| `edit_song` | `song` or `share_link`, `patch` | changed song |
| `describe_song` | `song` or `share_link` | summary and note-name steps per track |
| `make_share_link` | `song` or `share_link` | URL |
| `export_midi` | `song` or `share_link`, optional `output_path` (`.mid`) | file saved, or base64 |
| `import_midi` | `path` (`.mid`) or `base64`, optional `scale` | song |

Every song result contains `link` (opens it in the app), `summary` (a readable description) and `song` (compact JSON to pass to the next tool).

## Writing songs: the step syntax

`tracks[].steps` is one string per bar of 16 steps (one string means one bar; short bars are padded with rests). Tokens are separated by spaces:

| Token | Meaning |
| --- | --- |
| `.` | rest |
| `Eb4`, `C#3` | note name, snapped to the nearest pitch of the song's scale |
| `7` | pitch index counted up from the lowest row |
| `C4,E4,G4` | several notes at once |
| `C4~` | hold `C4` from the previous step: `C4 C4~ C4~ C4~` is one note lasting 4 steps |
| `-` | hold every note of the previous step: `C4 - - -` |

Without `~` or `-`, neighbouring steps are separate short notes. `describe_song` writes held notes back with `~`.

`bars` is the song length (1, 2, 4, 8, 16, 32 or 64) and each track needs one string of 16 steps per bar; `rows` is the pitch range (default 32, use 64 with the Chromatic scale). The older `size` (16, 32, 64) still means a square grid of that many rows and steps. Use up to 8 tracks and a preset from `list_presets`, optionally with `sound_overrides` from `get_param_schema.trackSound`.

### Example call

```json
{
  "name": "Rainy Window",
  "tempo": 78,
  "scale": "Dorian",
  "bars": 2,
  "rows": 32,
  "effects": { "reverbMix": 0.4, "delayMode": "pingpong", "delayEnabled": true },
  "tracks": [
    { "name": "Keys", "sound": "Bell", "steps": ["D4 . F4 . A4 . . .", "C4 . E4 . G4 . . ."] },
    { "name": "Bass", "sound": "Bass", "steps": ["D2 . . . A2 . . .", "C2 . . . G2 . . ."], "volume": 0.7 }
  ]
}
```

Notes outside the scale are snapped (in Dorian, `E4` stays but `Eb4` becomes the nearest scale note), which is why songs always stay in key.

### Suggested agent workflow

1. `get_param_schema` and `list_presets` once, to know what is valid.
2. `create_song` with a first idea.
3. Give the user the `link` to listen.
4. Adjust with `edit_song` (sound, effects, mixer) or call `create_song` again with new steps (use `describe_song` to see the current steps).
5. `export_midi` when the user wants the notes in a DAW.

## Design notes

- Source: `mcp/server.ts` (MCP wiring, zod input schemas) and `mcp/tools.ts` (pure functions, unit tested in `tests/mcp.test.ts`).
- Songs are validated with `sanitizeSong`, the same function the web app uses for share links, so bad agent output is clamped and repaired instead of failing ([[Data Model]]).
- Share links use the app's format (deflate-raw and base64url). The server uses `node:zlib` because `CompressionStream` is missing in some Bun versions; a test checks that browsers' `DecompressionStream` reads the result.
- `export_midi` and `import_midi` touch the filesystem only for paths ending in `.mid` or `.midi`.
- Not included: rendering to WAV (needs a browser audio engine). Use the share link, then record in the app ([[MIDI and WAV]]).
- Possible future work: WebMCP (`navigator.modelContext`) so an agent can drive the live page.
