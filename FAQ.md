# FAQ

**Is DrawAudio free?** Yes, free and open source under the MIT license.

**Do I need an account?** No.

**Where are my songs stored?** Only in your browser (`localStorage`). Nothing is uploaded. Use a share link, MIDI export or WAV to keep a copy elsewhere. See [[Sharing and Storage]].

**Does it work offline?** Yes, after one visit. See [[PWA and Offline]].

**Can I use what I make commercially?** The app places no restrictions on the music you create. The example songs are original compositions made for the project.

**Can I use it on a phone?** Yes. The layout is responsive and touch friendly, but a keyboard and larger screen are more comfortable for big grids.

**What is the maximum song length?** A 64×64 grid at 76 bpm is 64 sixteenth notes, about 13 seconds per loop, and the loop repeats. Build longer pieces by exporting MIDI or recording while you change sounds live.

**Why a square grid?** Rows are pitches and columns are steps; the same size keeps the interface simple. 64 rows spread over 4 to 6 octaves ([[Scales and Pitch]]).

**Can notes have different lengths?** Per track, with *Note length* and *Gate* (Seq tab), or by painting adjacent cells.

**Is there velocity per note?** No, there is a global humanize velocity. MIDI export uses a fixed velocity of 96.

**Can I import audio samples?** No. All sound is synthesized.

**How do I load a Bob Marley (or any copyrighted) song?** The example songs are original. You can transcribe music you have the rights to, or import your own MIDI file.

**Which browsers work?** Current Chrome, Edge, Firefox and Safari. Recording and some delay modes need AudioWorklet support.

**How do I report a bug or suggest a feature?** Open an issue at <https://github.com/Zxce3/drawaudio/issues>.

**How do I contribute?** See [[Development]] and [[Testing and CI]].
