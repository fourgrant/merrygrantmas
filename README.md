# Merry Grantmas

A festive single-page site that collects the Grant family's holiday songs and playlists in one place. It looks like a hand-made show flyer run off at a copy shop: marker lettering, typed text, pasted paper strips and toner speckle on cream paper, with red and green accents. The cover art is up top, then a short note, the song lineup, and four boxes linking to each listening platform.

## Features
- **Cover art:** `assets/img/cover.png` at the top of the page.
- **Note and listen links:** The family note, plus links to Bandcamp, Apple Music, Spotify, and TIDAL (top banner and four boxes under the song list).
- **Song list:** All songs set like a show-flyer lineup, each linking to its track, plus a "Pick one for me" button for a random song.

## Project structure
```
index.html         # Static page with inline styles and the analytics script
assets/
├─ audio/          # Audio assets (ting-a-ling.mp3, not used on the page right now)
├─ fonts/          # Self-hosted fonts (Permanent Marker, Special Elite; Apache 2.0)
└─ img/            # Images (cover.png; og-cover.png social preview; grantmas.jpg unused)
delete/            # Retired files kept for review instead of being deleted
```

## Running locally
This is a static site—no build step required. Open `index.html` directly in a browser or serve the directory locally (for reliable audio loading) with any static server, for example:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000) and enjoy the tunes.
