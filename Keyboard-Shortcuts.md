# Keyboard Shortcuts

One list in `src/lib/shortcuts.ts` drives both the key handler and the help screens, so this table and the in-app help (`?` or F1) cannot drift apart.

## Playback

| Keys | Action |
| --- | --- |
| Space | Play / stop |
| Home | Stop and return to the start |
| R | Start / stop recording to WAV |
| `-` / `=` | Tempo −1 / +1 (Shift for ±10) |
| T | Tap tempo |
| `[` / `]` | Previous / next scale |

## Editing

| Keys | Action |
| --- | --- |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z or Ctrl+Y | Redo |
| D / L / E | Draw tool / long-note tool / erase tool |
| Shift+Up / Shift+Down | Transpose the active track |
| G | Generate a random melody |
| C | Clear the active track |

## Tracks

| Keys | Action |
| --- | --- |
| 1 to 8 | Select a track |
| N | Add a track |
| M / S | Mute / solo the active track |

## Song and view

| Keys | Action |
| --- | --- |
| Ctrl+S | Save in this browser |
| Ctrl+E | Export MIDI |
| V | Cycle the visualizer |
| K | Next skin (colour theme) |
| H | Guided tour |
| ? or F1 | About and shortcuts |

## In the grid

Arrow keys move the cursor, **Enter** or **X** toggles a note, **Shift+Right / Shift+Left** lengthen or shorten the note under the cursor, **Delete** erases. In the mouse, **Shift+drag** makes a long note.

## How the handler decides

`handleShortcut` skips a shortcut when:

- the target is a text field, select, combobox or dialog (only Ctrl shortcuts and help still work);
- the target is a tab or slider and the key is a navigation key (letters keep working after you click a slider);
- Space is pressed on a focused button (it presses the button);
- plain arrow keys are used inside the focused grid (they belong to the grid; Shift+arrows transpose).
