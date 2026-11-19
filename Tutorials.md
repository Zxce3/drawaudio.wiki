# Tutorials

Short, hands-on walkthroughs, one per feature. Each takes one to three minutes. Start at [[Getting Started]] if you have never opened the app. Shortcut keys are in [[Keyboard Shortcuts]].

Contents: [1 First melody](#1-your-first-melody) · [2 Tempo and scale](#2-tempo-grid-size-and-scale) · [3 Tracks](#3-layering-tracks) · [4 Sound design](#4-design-a-sound) · [5 Envelopes](#5-envelopes-and-filters) · [6 Wavetables, FM, unison](#6-wavetable-fm-and-unison) · [7 Arpeggiator](#7-arpeggiator) · [8 Chords](#8-chords) · [9 Groove](#9-groove-swing-ratchet-glide-humanize) · [10 Playback patterns](#10-playback-patterns) · [11 Reverb and delay](#11-reverb-and-delay) · [12 Creative FX](#12-creative-effects) · [13 Sidechain](#13-sidechain-pumping) · [14 Pattern generator](#14-pattern-generator-and-transpose) · [15 Save and share](#15-save-and-share) · [16 MIDI](#16-midi-export-and-import) · [17 Record audio](#17-record-a-wav) · [18 Examples](#18-example-songs) · [19 Visualizer](#19-visualizer) · [20 Offline](#20-install-and-use-offline) · [21 Build a song](#21-build-a-full-song) · [22 Long notes](#22-long-notes) · [23 Skins](#23-skins) · [24 Loop length](#24-loop-length) · [25 Longer songs](#25-make-a-longer-song)

---

## 1. Your first melody

1. Open the app. The grid is empty and a track named *Synth 1* is selected.
2. Click a few cells in different rows and columns. Each click plays a preview of that pitch.
3. Drag across a row to paint a longer run of cells. Right-click to erase.
4. Press **Space**. The playhead sweeps left to right and loops.
5. Press **Ctrl+Z** to undo a mistake.

Because the default scale is *Pentatonic*, almost any combination sounds fine.

![The grid](images/app-overview.png)

## 2. Tempo, grid size and scale

1. Drag the tempo slider, or tap **Tap** (key `T`) along with a beat. `-` and `=` nudge by 1, with Shift by 10.
2. Open the grid-size dropdown and choose **32×32** to get two bars (one bar is 16 steps), **64×64** for four bars.
3. Open the scale dropdown, or press `]`, to hear the same notes in *Minor*, *Blues*, *Dorian*, *Japanese* and more. Notes keep their positions; only the pitches change.
4. Change the time signature to see different bar groupings. It affects the bar lines and the MIDI export, not the step length.

See [[Scales and Pitch]] for how rows map to notes.

## 3. Layering tracks

1. Press **N** (or use the track strip) to add a track. You can have 8.
2. Select a track by clicking its card or pressing `1` to `8`. Only the selected track's notes are editable; other tracks are shown dimmer.
3. Draw a bass line low in the grid on track 2, and use the **Bass** preset (Sound tab).
4. Use **M** to mute and **S** to solo the active track, and the Volume, Pan and Reverb sliders on the card to mix.
5. Rename a track by editing its name field.

## 4. Design a sound

1. Select a track and open the **Sound** tab.
2. Pick a **Preset**: *Pluck*, *Pad*, *Bass*, *Chiptune*, *Bell*, *Lead* or *Noise*. Press play to hear it.
3. Switch to the **Seq** tab and try the waveform buttons: SIN, SAW, TRI, SQU, PUL (pulse) and WT (wavetable).
4. For **PUL**, a pulse-width slider appears. Narrow pulses sound thin and nasal.

![Sound tab](images/tab-sound.png)

## 5. Envelopes and filters

1. **Amp envelope**: drag the points on the graph or use the Attack, Decay, Sustain and Release sliders. A slow attack makes pads; a short decay with zero sustain makes plucks.
2. **Lowpass filter**: lower the cutoff to darken the sound, raise resonance for a vowel-like peak. The **Filter response** graph shows the curve.
3. **Highpass filter**: enable it and raise the cutoff to thin out a pad so it does not clash with the bass.
4. **Filter envelope**: enable it and raise the amount. Each note now starts bright and sweeps down to the cutoff, up to four octaves.
5. **Pitch envelope**: enable it with +12 semitones and a short time for a kick-like "thump" on low notes, or a laser-like zap with a higher value.

## 6. Wavetable, FM and unison

1. In the Seq tab choose **WT**. In the Sound tab open **Wavetable**, pick *Organ*, *Vocal*, *Glass* or *Sweep* and drag the **Position** slider; the waveform morphs across four frames and the preview updates.
2. Under **Voices** raise **Unison** to 4 to 8 and **Detune** to 15 to 30 cents for a wide supersaw pad.
3. Raise **Sub** for a sine one octave down, and **Noise** for breath or hats.
4. Under **FM**, raise the amount and try ratios 1, 2 and 3.5. Whole ratios give bell and electric-piano tones; fractional ones sound metallic.

## 7. Arpeggiator

1. Select a track and draw a few notes in one column, or draw a chord shape.
2. Seq tab → **Arpeggio** → choose a mode: up, down, updown, random, pedal, converge or diverge.
3. Set **Notes per column** (for example 4 or 8) and **Octaves** (1 to 4).
4. **Fit to step** makes the arp notes share the step; turn it off to use the note length. **Retrigger** restarts the pattern at every column, off lets it continue across columns.

Tip: pair an arp with the *Pluck* preset and a short delay.

## 8. Chords

1. Seq tab → **Chords** → enable and choose a type: triad, 7th, 9th, add9, sus2, sus4, power or octave.
2. Draw single notes. Each one now sounds as a chord built from scale degrees, so it always fits the scale.
3. Use **Inversion** (0 to 3) to move the lowest notes up an octave.
4. Combine chords with the arpeggiator for flowing patterns.

## 9. Groove: swing, ratchet, glide, humanize

- **Swing** (Seq → Groove): delays every second step. 0.5 is straight, higher is shuffled.
- **Gate**: how much of the note is held. Low gate means staccato.
- **Ratchet** (up to 4): repeats a note within its step, useful for hi-hat rolls.
- **Glide**: slides in from the previous pitch, great for basslines and leads.
- **Note length**: 1/16 up to a full bar for long pads from one cell.
- **Humanize** (timing and velocity): small random variations so loops feel played.

## 10. Playback patterns

Seq → **Playback**: *Forward*, *Backward*, *Bounce* (ping-pong), *Columns* (skips empty columns) or *Random*. Try *Bounce* on a 64-step melody, or *Random* for generative music.

## 11. Reverb and delay

1. FX tab → **Reverb**: switch it on, choose the room (*reverb* plate, *guitar* cabinet, *drum* room), set **Mix** and **Decay**. Each track also has its own **Reverb** send in the track strip.
2. FX tab → **Delay**: choose a mode. *Ping-pong* bounces left and right, *Stereo* and *Mono* repeat, *Slapback* is a single short echo, *Reverse* plays the echo backwards and *Pitch* shifts each repeat (set the semitones).
3. Turn on **Sync** and pick 1/4, 1/8, 1/16 or dotted 1/8 so the echo stays in time when you change the tempo. Keep **Feedback** under about 0.6 for clean tails.

![FX tab](images/tab-fx.png)

## 12. Creative effects

| Effect | Try this |
| --- | --- |
| Distortion | Amount 10 to 25 for grit on bass |
| Bitcrusher | 6 bits and a low rate for retro game sounds |
| Chorus | Light amount on pads for width |
| Stereo spread | Widens the whole mix |
| Ring mod | 200 to 800 Hz for robotic, metallic tones |
| Tape | Wow, saturation and hiss for lo-fi warmth |
| Vinyl | Crackle and warmth for a record-player feel |
| Equalizer | Low, mid, high ±12 dB: cut lows if the mix is muddy |

Combine **Tape**, **Vinyl** and a darker low-pass for a lo-fi hip-hop sound.

## 13. Sidechain pumping

1. FX tab → **Sidechain** → enable.
2. Choose the division (1/4 for four-on-the-floor), set the **Amount** (how deep the dip is) and **Release**.
3. The whole mix now ducks on every beat like a compressor keyed by a kick, with no kick needed.

## 14. Pattern generator and transpose

1. Tools tab → **Pattern generator**, set **Density** and press Generate (or press **G**). A random melody is drawn on the active track in the current scale. Undo with Ctrl+Z.
2. **Transpose** moves every note on the track up or down a row (Shift+Up / Shift+Down).
3. Press **C** to clear the track.

## 15. Save and share

1. Song tab → type a **Song name**, press **Save** (Ctrl+S). It appears under **My songs** where you can open or delete it.
2. **Share link** copies a web address containing the whole song (compressed in the `#s=` part of the URL). Anyone who opens it hears your song; nothing is uploaded.
3. Your work is also autosaved, so reloading the page restores it.

See [[Sharing and Storage]] for the format.

![Song tab](images/tab-song.png)

## 16. MIDI export and import

1. Song tab → **MIDI** → **Export** (Ctrl+E) downloads a `.mid` file with one MIDI track per song track, ready for a DAW.
2. **Import** reads a `.mid` file: notes snap to the grid (sixteenth notes), pitches snap to the nearest row of the current scale, and up to 8 tracks are kept.

See [[MIDI and WAV]].

## 17. Record a WAV

1. Press **R** (or the record button). A timer counts up.
2. Play, tweak sliders, or draw live: everything you hear is captured.
3. Press **R** again. A 16-bit WAV downloads.
4. For a perfect loop, use **Render loop** in the Song tab: it plays one pass plus the effect tails and saves it.

## 18. Example songs

1. Song tab → **Example songs**, or open <https://drawaudio.zxce3.net/examples/>.
2. Press play. Open the Sound and Seq tabs to see how it was built, then change anything. Your edits do not alter the original.
3. Direct links: `https://drawaudio.zxce3.net/?song=warm-heart-riddim`.

![Examples gallery](images/examples-gallery.png)

![An example page](images/example-page.png)

## 19. Visualizer

Tools tab → **Visualizer**: choose *off*, *bars*, *circle*, *wave* or *glow*, and set the opacity. Press **V** to cycle styles. It runs behind the grid from the master analyser.

## 20. Install and use offline

1. Visit once while online. The service worker caches the whole app.
2. When the "Ready to work offline" badge appears, you can disconnect and keep using it.
3. Use the browser's install button (or the Install button in the app) to get a standalone window.
4. When a new version is released a banner offers **Reload**; your song is autosaved first.

See [[PWA and Offline]].

## 21. Build a full song

A complete recipe, about five minutes:

1. Set **64×64**, tempo **90**, scale **Minor**.
2. Track 1, preset **Bass**: draw a root-and-fifth pattern low in the grid, glide 0.2.
3. Add track 2, preset **Pad**, enable **Chords** (triad), draw one note per bar, note length 1 bar, reverb send 0.5.
4. Add track 3, preset **Pluck**, turn on the arpeggiator (updown, 4 notes), draw a few notes in the upper half.
5. Add track 4, **Noise** preset, ratchet 4, a very short gate, for hats on every other step.
6. FX: delay *Ping-pong* synced to 1/8, reverb mix 0.25, sidechain 1/4 at 0.5.
7. Seq: swing 0.58 and a little humanize.
8. Save (Ctrl+S), copy a share link, and record or export it.

## 22. Long notes

By default every lit cell is its own short note (its length comes from the track's *Note length* and *Gate*). A **long note** is one note that is played once and held across several steps, like a piano-roll note you stretch.

![Long notes on the grid](images/long-notes.png)

1. Pick the **Long** tool in Tools → Tool, or press **L**. (While the Draw tool is active you can also hold **Shift** while dragging.)
2. Press on a cell and drag **sideways** along the row. A preview shows the length. Release to create one note spanning those steps.
3. Dragging again over an existing note sets a new length. A plain click with the Long tool toggles a single cell like Draw.
4. **Resize any note in place:** every note has a small handle on its right edge. Hover it (the cursor becomes a left-right arrow) and drag sideways to stretch or shrink the note, with the Draw or Long tool active. Shrinking removes the steps the note no longer covers, and a click on the handle without dragging works like a normal click on that cell.
5. With the grid focused, **Shift+Right** lengthens and **Shift+Left** shortens the note under the cursor by one step.
6. Erase one cell to cut a note: the cell after the erased one starts a new note.

In the picture, the row with the long 4-step note and the 3-step note were drawn with the Long tool, and the bottom row of four separate cells with the normal Draw tool.

Notes:
- Chords and the arpeggiator use the longest held note in the column for their length.
- Ratchet applies only to single-step notes.
- MIDI export writes a long note as one MIDI note of that length, and importing a MIDI file turns note durations into long notes.
- Old songs and share links are unchanged: cells without a tie are still separate notes.

## 23. Skins

A skin changes the colours of the whole app: the grid, notes, playhead, buttons, graphs and visualizer. There are five: **Midnight** (default), **Amber**, **Phosphor**, **Rose** and the light **Daylight**.

![Phosphor skin](images/skin-phosphor.png)

![Daylight skin](images/skin-daylight.png)

1. Press **K** or click the palette button in the top bar to go to the next skin.
2. Or open Tools → **Skin** and pick one directly.
3. Your choice is saved in this browser and applied before the page paints, so there is no flash of the old colours.

Skins are only sets of CSS colour variables (`html[data-skin='...']` in `src/app.css`), so every component follows automatically. To add one, add a block with the tokens, an entry in `src/lib/skins.ts`, and it appears in the picker and in the K cycle.

## 24. Loop length

The time readout in the top bar shows the elapsed playing time and, after the slash, the length of one pass through the grid. It follows the tempo and grid size, for example a 64-step grid at 76 bpm shows `/ 0:12.6`.

## 25. Make a longer song

The grid used to stop at four bars. Now the **Song length** menu in the top bar goes from half a bar to 64 bars, and **Pitch rows** sets how many notes the grid spans, separately.

1. Open the **Song length** menu and choose, for example, **8 bars**. The readout beside the time shows the new loop length (about 13 seconds at 140 bpm).
2. Under the grid a page strip appears: **Page 1 / 4 · Bars 1–2 of 8**. Use ‹ and ›, or the slider, to move between pages. Bar numbers are shown along the top of the grid.
3. Draw as usual on any page. Dragging a note's right-edge handle works at the end of a page too, and a long note can run across the page edge.
4. Press Play: the grid follows the playhead page by page, and the song loops after the last bar.
5. Choosing a shorter length cuts the end off. Press **Ctrl+Z** to bring it back.
6. Share links, saves, MIDI export and the MCP server all carry the full length. Songs from before this feature open exactly as they were.

Tip: with the Chromatic scale choose **64 rows** to cover several octaves.
