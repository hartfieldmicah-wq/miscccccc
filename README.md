# My Music Teacher – music.1 (December 15, 2026)

## What to upload to GitHub
Upload **everything in this folder**, keeping the layout:
- `index.html` (the app; all icons and images are built into it)
- the `songs` folder (`index.js` plus `pack0.js` … `pack20.js`)

You can delete the old `library1.js` and `library2.js` from GitHub: the `songs` folder replaces them.
Your saved progress and imported songs stay; they live on your device, not in these files.

## What's new
- **Library:** 1,585 piano and guitar songs (1,204 piano, 381 guitar). Songs for other instruments (violin, cello, choir parts) were removed, except hymns, folk songs, ballads and marches, which are now playable as piano pieces.
- **29 new pieces** from the Mutopia Project: Maple Leaf Rag, Magnetic Rag, Sugar Cane, Solace (Joplin), Minute Waltz (Chopin), Moonlight Sonata 3rd movement, O Holy Night, two Brahms waltzes for guitar, The Dying Swan (Gottschalk), Promenade (Mussorgsky), Rachmaninoff Prelude Op. 23 No. 5, Rumores de la Caleta (Albéniz), a Bach Polonaise, and 15 pieces from Schumann's Album for the Young (The Happy Farmer, Soldiers' March and more).
- **"Pop-style picks" shelf:** 143 catchy, well-known pieces (The Entertainer, Für Elise, Clair de Lune, Gymnopédie, Spanish Romance, Greensleeves, Blue Danube…), most famous first.
- **Licences checked:** every song's licence was read from its Mutopia source file. The 8 songs that said "see mutopiaproject.org" were looked up (5 public domain, 1 CC-BY-3.0, 1 CC-BY-SA-3.0). Credits are on the Me screen and under each song.
- **Faster start:** song notes load only when you open a song.
- **4 levels per song:** Beginner (melody only), Easy (melody + simple bass), Medium (fuller), Hard (full score), made automatically from the full score.
- **Listening:** exact pitch and octave by default (forgiving octave is a setting), live "what I hear" display with cents sharp or flat, repeated notes count each time, chords and two-hand groups need all their notes (or "any one note" setting), the app's own sound is ignored.
- **Mic check** screen (measures room noise and sets sensitivity) and a **tuner** (needle, cents, 6 guitar tunings, reference pitches).
- **Practice tools:** speed 10%–150% in 5% steps with − and +, loop a section (+5% after each clean pass), metronome, count-in, suggested finger numbers, tap or drag the progress bar to jump.
- **Progress:** stars and best score per song and level, daily streak, practice minutes, favorites, recently played, backup file save and load. Imported MIDI songs now go into IndexedDB (more room).
- **Every device:** all icons are drawn inside the page (no emoji or image files that can go missing), buttons are at least 44px, show a pressed look on touch, and screen keys sound while held and always let go when you lift your finger, even if it slides off, the call is interrupted or the app goes to the background. Better piano and plucked-guitar sounds.

## Tested
Automated Chrome tests at phone and computer sizes: no console errors; all 20 built-in songs, all 13 lessons and 93 library songs finished at every level in Practice mode (508 runs); pitch detection exact for every note E2–E6 at 44.1 and 48 kHz; generated-tone microphone test counts repeated notes, rejects wrong octaves and needs both notes of a two-hand chord.
**Not tested:** a real microphone with a real piano or guitar, Safari on a real iPhone, and how the library songs sound by ear.
