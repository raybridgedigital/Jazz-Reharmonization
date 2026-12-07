# Jazz Reharm Songbook

An interactive jazz reharmonization songbook web app with a piano voicing visualizer and Web Audio playback.

**Live App:** https://raybridgedigital.github.io/Jazz-Reharmonization/

## Features
- **Song & Section Browser:** Filter by **All / Christmas / Jazz** and navigate standards by section and bar, comparing original chords with reharmonizations.
- **Interactive Piano (`C2`–`G5`):** Highlights left-hand bass notes (`LH`) and right-hand voicings with interval labels (`b7`, `9`, `11`, etc.), and plays individual keys on click.
- **Web Audio Playback:** Play individual chords or loop entire sections with an adjustable BPM slider (`55`–`150`).
- **Keyboard Shortcuts:** `←` / `→` to step through chords, `Space` to play/stop section loop.

## Included Songs (15)

### Christmas (6)
- **Have Yourself a Merry Little Christmas** (G Major, 4/4)
- **Silent Night** (C Major, 3/4)
- **The Christmas Song** (Eb Major, 4/4)
- **O Holy Night** (C Major, 3/4)
- **White Christmas** (C Major, 4/4)
- **Jingle Bells** (F Major, 4/4)

### Jazz Standards & Classics (9)
- **Autumn Leaves** (G Minor, 4/4)
- **Fly Me to the Moon** (C Major, 4/4)
- **Misty** (Eb Major, 4/4)
- **Someday My Prince Will Come** (Bb Major, 3/4)
- **Over the Rainbow** (Eb Major, 4/4)
- **Summertime** (A Minor, 4/4)
- **The Girl from Ipanema** (F Major, 4/4)
- **Georgia on My Mind** (F Major, 4/4)
- **Moon River** (C Major, 3/4)

## Running Locally
Because `index.html` loads `songs.json` via `fetch`, serve the folder with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
