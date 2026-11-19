# Example Songs

21 built-in songs live in `src/lib/songs.ts` (10 of 16 steps, 5 of 32, 6 of 64). They are defined with a compact text DSL and expanded into normal `Song` objects at startup, so they use exactly the same engine features as user songs.

![Examples gallery](images/examples-gallery.png)

All example songs are original compositions made for this project.

## Using them

- In the app: Song tab → Example songs.
- Gallery: <https://drawaudio.zxce3.net/examples/>
- One page per song: `/examples/<id>/`
- Open directly in the editor: `/?song=<id>` (for example `?song=warm-heart-riddim`)

## The DSL

```ts
{
  name: 'Warm Heart Riddim',
  description: '…',
  size: 64,                       // 16 | 32 | 64: size / 16 bars
  tempo: 76,
  scale: 'Major',
  swing: 0.56,
  effects: { delayMode: 'pingpong', … },
  tracks: [
    { name: 'Kick', steps: ['....c...', '…'], sound: ['Bass', { … }], volume: 0.8 }
  ]
}
```

Step strings are one string per bar of 16 steps (short bars are padded with rests). Tokens:

| Token | Meaning |
| --- | --- |
| `.` | rest |
| a number | pitch index counted up from the lowest row |
| a note name such as `Eb4` | snapped to the nearest pitch of the song's scale (`noteToMidi` + `findRowForMidi`) |
| `a,b` | several notes at once |
| `C4~` | hold `C4` from the previous step (a long note: `C4 C4~ C4~` lasts 3 steps) |
| `-` | hold every note of the previous step |

`parseSteps` expands a track into one token per grid column; `sound` is a preset name or `[preset, overrides]` which merges `SOUND_PRESETS[name]` with partial `SoundParams`.

## Adding an example

1. Add a spec to `SPECS` in `src/lib/songs.ts` with a unique, slug-style id (derived from the name).
2. `bun run build` then `bun run audit:seo`. Example pages and the sitemap are generated from the list automatically, and the audit checks titles and descriptions.
3. `bun test` and `bun run check`.
4. If the count changes, update the counts in text (`EXAMPLES_TITLE`, README, tour text, this wiki).

Page metadata comes from `src/lib/examples.ts` (`exampleInfo`, `exampleSeo`): title, description (tempo, scale, mood), keywords and JSON-LD.
