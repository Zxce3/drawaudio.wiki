# DrawAudio Wiki

**DrawAudio** is a free, open-source music sequencer and synthesizer that runs entirely in your browser. You draw notes on a grid and hear them as music. There is no account, no server and no upload: everything is computed with the Web Audio API on your device, and songs are stored only in your browser.

- Live app: <https://drawaudio.zxce3.net/>
- Source: <https://github.com/Zxce3/drawaudio>
- License: MIT

## Where to start

| I want to... | Read |
| --- | --- |
| Make music with the app | [[Getting Started]], [[User Guide]], [[Keyboard Shortcuts]] |
| Understand how it is built | [[Architecture]] |
| Understand the sound | [[Audio Engine]], [[Signal Chain]], [[Sound Parameters]], [[Effects]] |
| Know what a song file contains | [[Data Model]], [[Sharing and Storage]] |
| Work with other tools | [[MIDI and WAV]], [[MCP Server]] (for AI agents) |
| Add or edit example songs | [[Scales and Pitch]], [[Example Songs]] |
| Run or change the code | [[Development]], [[Testing and CI]], [[Deployment]] |
| Know about offline use and SEO | [[PWA and Offline]], [[SEO]] |
| Check privacy and safety | [[Security and Privacy]] |
| Fix a problem | [[Troubleshooting]], [[FAQ]] |

## Tech at a glance

| Area | Choice |
| --- | --- |
| Framework | SvelteKit 2 with Svelte 5 (runes), static adapter |
| Styling | Tailwind CSS 4, shadcn-svelte style components on bits-ui |
| Audio | Web Audio API, AudioWorklets for the bit crusher, the recorder and grain delay |
| Language | TypeScript |
| Runtime and tests | Bun (`bun test`) |
| Hosting | GitHub Pages behind Cloudflare, custom domain `drawaudio.zxce3.net` |
| Offline | Hand-written service worker and web manifest (installable PWA) |

## Numbers

- Pitch rows 8, 16, 32 or 64; song length from half a bar up to 64 bars (1,024 steps), shown one page at a time
- Up to 8 tracks, each with its own voice
- 18 scales, 8 sound presets, 6 waveforms (including 4 wavetables)
- 6 delay modes, 3 reverb impulse responses, 7 arpeggio modes
- 21 example songs
- 100 undo steps
