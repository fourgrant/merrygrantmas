# Merry Grantmas

A festive single-page site that collects the Grant family's holiday songs and playlists in one place. It's designed as a two-ink risograph record sleeve: the front cover and record up top, the full songbook on the back cover.

## Features
- **Record sleeve front cover:** Riso-style sleeve printed in two inks (fluorescent pink and green). The record sliding out links to the full archive on Bandcamp.
- **Liner notes and listen stickers:** The family note, plus links to Bandcamp, Apple Music, Spotify, and TIDAL.
- **Songbook back cover:** All songs as a tracklist (Side A / Side B), newest first, each linking to its track.

## Project structure
```
index.html         # Static page with styles, layout, and minimal JS for the player
assets/
├─ audio/          # Audio assets (ting-a-ling.mp3, not used on the page right now)
└─ img/            # Images (og-riso.png social preview; grantmas.jpg is last year's photo, unused)
```

## Running locally
This is a static site—no build step required. Open `index.html` directly in a browser or serve the directory locally (for reliable audio loading) with any static server, for example:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000) and enjoy the tunes.
