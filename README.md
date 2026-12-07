# Jazz Reharm Songbook

An interactive jazz reharmonization songbook web app with a piano voicing visualizer and Web Audio playback.

## Features
- **Song & Section Browser:** Navigate jazz standards by section and bar, comparing original chords with reharmonizations.
- **Interactive Piano (`C2`–`G5`):** Highlights left-hand bass notes (`LH`) and right-hand voicings with interval labels (`b7`, `9`, `11`, etc.), and plays individual keys on click.
- **Web Audio Playback:** Play individual chords or loop entire sections with an adjustable BPM slider (`55`–`150`).
- **Keyboard Shortcuts:** `←` / `→` to step through chords, `Space` to play/stop section loop.

## Included Songs
- **Autumn Leaves** (G Minor, 4/4)
- **Have Yourself a Merry Little Christmas** (G Major, 4/4)
- **Silent Night** (C Major, 3/4)

## Running Locally
Because `index.html` loads `songs.json` via `fetch`, serve the folder with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser, or host directly on GitHub Pages from the `main` branch.
