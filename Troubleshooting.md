# Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| No sound | Browsers start audio only after a click. Press Play or click the grid. Check the tab is not muted, the system volume, and that no track is muted or another is soloed (M/S) |
| "Audio failed to start" message | The AudioContext or worklets are unavailable. Use a current Chrome, Edge, Firefox or Safari and reload |
| Reverse or Pitch delay sounds like a normal delay | The grain worklet could not load; the engine falls back to a standard delay |
| Crackles or dropouts | Heavy settings (many tracks with 8 unison voices plus FM) on a slow device. Lower unison or ratchet, reduce tracks, close other tabs |
| Playback drifts in a background tab | It should not: ticks come from a Web Worker. If it does, update the browser |
| Recording button does nothing | AudioWorklet recording is not supported by the browser |
| Imported MIDI sounds different | Notes snap to the sixteenth grid and the current scale; velocity, bends and controllers are ignored. Try the Chromatic scale for exact pitches |
| Share link opens an empty song | The link was cut off by a chat app. Links must be complete; the hash can be 1 to 2 KB |
| My songs vanished | Browser data was cleared or the window was private. Export MIDI or keep share links as backups |
| Old version after a deploy | Press Reload on the update banner, or unregister the service worker in DevTools and hard reload |
| Keyboard shortcuts do nothing | Focus may be in a text field, select or dialog. Click the grid or press Esc |
| Offline badge never appears | Service workers need HTTPS (or localhost) and are off in dev mode |

## Collecting information for a bug report

Include the browser and version, operating system, what you clicked, and any red messages in the browser console (F12). Attach the share link if the problem depends on a song. Open an issue at <https://github.com/Zxce3/drawaudio/issues>.
