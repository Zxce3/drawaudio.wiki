# User Guide

![DrawAudio overview](images/app-overview.png)

The window has a **top bar** (transport, tempo, grid size, scale), the **grid**, a **side panel** with five tabs (Seq, Sound, FX, Tools, Song) and a **track strip** at the bottom. Every control with a small `?` has a help popover. For step-by-step walkthroughs of each feature see [[Tutorials]].

## Top bar

| Control | What it does |
| --- | --- |
| Position / Time / Level | Bar.beat.step readout, elapsed time and the length of one loop (for example `0:02.3 / 0:12.6`), output meter |
| Play, Record, Erase | Play/stop, record to WAV, erase tool toggle |
| Undo / Redo | 100 steps |
| Pitch rows | 8, 16, 32 or 64 rows: how many notes the grid spans up and down |
| Song length | Half a bar up to 64 bars. The grid shows it one page at a time; shortening cuts the end off (Ctrl+Z brings it back) |
| Time signature | 2/4 to 7/4: bar lines and MIDI export |
| Tap + slider | Tempo 30 to 240 bpm |
| Scale | One of 18 scales (`[` and `]` step through them) |
| Palette button | Next skin (K), see [[Tutorials#23-skins]] |
| Guide | 14-step guided tour (H) |
| (i) | About dialog with all shortcuts |

## Grid

Columns are time, rows are pitch (highest at the top, note names on the left, scale roots highlighted). Click or drag to draw, right-click to erase. For a note that lasts several steps use the **Long** tool (key `L`) or hold **Shift** while dragging sideways. See [[Tutorials#22-long-notes]]. With the grid focused you can use arrow keys, **Enter**/**X** and **Delete**. Clicking a cell previews its pitch.

### Pages

A song longer than one page (32 steps, two bars) shows a strip under the grid: **‹ Page 2 / 4 · Bars 3–4 of 8 ›** with a slider to jump. Bar numbers are drawn along the top of the grid. While the song plays, the grid turns to the page the playhead is on, and the arrow keys move the cursor across page boundaries. Long notes can cross pages.

![Pages](images/song-pages.png)

## Tracks

Up to 8 tracks along the bottom. Each has a name, a small preview of its notes, volume (shown in dB), pan, reverb send, mute (M), solo (S) and delete. Select with keys 1 to 8, add with **N**.

## The five tabs

### Seq

![Seq tab](images/tab-seq.png)

Waveform, playback direction (forward, backward, bounce, columns, random), note length (1/16 to 1 bar), groove (swing, gate, ratchet, glide), humanize (timing, velocity), arpeggiator and chords. All of these belong to the **active track** except swing, humanize and the playback direction, which apply to the whole song.

### Sound

![Sound tab](images/tab-sound.png)

Preset picker, amp envelope with a draggable graph, pitch envelope, wavetable position, a live filter response graph, low-pass, high-pass, filter envelope, unison voices, detune, sub, noise and FM. See [[Sound Parameters]].

### FX

![FX tab](images/tab-fx.png)

Whole-song effects: reverb, delay, distortion, bit crusher, stereo spread, chorus, ring mod, sidechain, tape, vinyl and a 3-band EQ. Each effect has its own on/off switch. See [[Effects]].

### Tools

![Tools tab](images/tab-tools.png)

Draw/erase tool, visualizer style and opacity, the random pattern generator (with density), transpose up/down, and the shortcut list.

### Song

![Song tab](images/tab-song.png)

Song name, Save, Share link, WAV recording and loop render, MIDI import and export, the 21 example songs and **My songs** (saved in this browser). See [[Sharing and Storage]] and [[MIDI and WAV]].

## Autosave

The current song is autosaved (debounced) to `localStorage` under `drawaudio:autosave`, so closing the tab does not lose work. Named saves under **My songs** are separate.

## Mobile

![Mobile layout](images/mobile.png)

The layout stacks the grid, the panel and the tracks. All touch targets are at least 24 px.

## Help and tour

![Guided tour](images/guided-tour.png)

![About and shortcuts](images/about-shortcuts.png)
