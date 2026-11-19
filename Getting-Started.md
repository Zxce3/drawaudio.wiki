# Getting Started

## Use the app

1. Open <https://drawaudio.zxce3.net/>.
2. Click or drag on the grid to place notes. Right-click (or the erase tool) removes them.
3. Press **Space** to play. The yellow column is the playhead.
4. Change the sound in the side panel (Sound tab), add effects (FX tab), add tracks, and press **R** to record a WAV.

Columns are time, rows are pitch. The highest notes are at the top. The row labels show the note names of the current scale.

Browsers only allow audio after a user gesture, so the audio engine is created the first time you press Play or draw a note. The first start can take a moment while the impulse responses load.

Press **H** for a guided tour of every part of the interface, and **?** for the shortcut list.

## Try an example

Open <https://drawaudio.zxce3.net/examples/> and pick a song, or use a direct link such as `https://drawaudio.zxce3.net/?song=warm-heart-riddim`. See [[Example Songs]].

## Install it

On Chrome, Edge and most Android browsers the app can be installed (Install button in the app, or the browser menu). After the first visit it works offline. See [[PWA and Offline]].

## Run it locally

```bash
git clone https://github.com/Zxce3/drawaudio.git
cd drawaudio
bun install
bun run dev
```

Details, scripts and the project layout are in [[Development]].
