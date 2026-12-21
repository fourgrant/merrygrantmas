# CLAUDE.md

## Project Overview
Merry Grantmas is a festive single-page static website that showcases the Grant family's holiday songs and playlists. The site shows the family's cover art, a short note, links to streaming platforms, and the full list of holiday originals.

## Tech Stack
- **Pure HTML/CSS/JavaScript** - No frameworks or build tools
- **Static site** - Hosted with GitHub Pages (custom domain via CNAME)
- **Vanilla JavaScript** - Minimal JS for audio player controls
- **Google Analytics** - Event tracking for outbound link clicks

## Project Structure
```
/
├── index.html          # Single-page application with embedded styles and scripts
├── CNAME              # Custom domain configuration
├── assets/
│   ├── audio/         # Audio files (e.g., ting-a-ling.mp3)
│   └── img/           # Images (cover.png, og-cover.png; grantmas.jpg unused)
├── delete/            # Retired files kept for review instead of being deleted
├── README.md          # Public-facing documentation
└── CLAUDE.md          # This file - AI assistant context
```

## Key Features
1. **Plain design (2026)**: White page, black text, one system serif (Georgia), no web fonts. Pico CSS 2.1.1 (classless, red accent, light theme forced) is loaded from jsDelivr with an integrity hash; keep page CSS to a few overrides. The cover art (`assets/img/cover.png`, 1400x1400) sits at the top; its white background blends into the page. Keep it simple: no decorative CSS shapes, mock-ups or gimmicks
2. **No single featured song**: Listen links go to the full Bandcamp album and the playlists
3. **Song list**: All tracks set like a show-flyer lineup (titles run together in large type, separated by small red stars), plus a "Pick one for me" button that opens a random song. Red title, red Listen banner at the top
4. **Listen links**: Bandcamp, Apple Music, Spotify, and TIDAL, as plain text links
5. **Analytics**: Google Analytics tracking for outbound playlist/song clicks

## Development Guidelines

### Local Development
Since this is a static site, you can:
1. **Direct file access**: Open `index.html` in a browser
2. **Local server** (recommended for audio):
   ```bash
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

### Code Style
- The entire site is self-contained in `index.html`
- CSS is embedded in `<style>` tags
- JavaScript is embedded in `<script>` tags
- Keep the single-file architecture for simplicity

### Analytics
- Outbound links are tracked using Google Analytics events
- Track clicks with `ga()` function calls
- Event format: `ga('send', 'event', 'outbound', 'click', url)`

### Making Changes
Common tasks:
1. **Add a song**: Add a new `<li>` to the song list. Update the "24" in the page title and the Listen line
2. **Feature a song again**: The old audio player markup is in git history (before the 2026 redesign)
3. **Update playlists**: Modify the playlist buttons' `href` attributes
4. **Change styling**: Edit CSS in the `<style>` section
5. **Social image**: `assets/img/og-cover.png` (1200x630, the cover art on white)

### Deployment
- Hosted on GitHub Pages
- Custom domain configured via CNAME file
- Changes pushed to main branch auto-deploy
- No build process required

## Git Workflow
- Main branch for production
- Feature branches prefixed with `claude/` for AI-assisted development
- Commit messages should be descriptive and clear
- Always test audio playback before pushing

## Important Notes
- Never delete files: move anything being retired into `delete/` at the repo root
- Keep the site lightweight (no frameworks needed)
- Maintain accessibility labels for audio controls
- Test across browsers (especially audio playback)
- Preserve festive theme and family-friendly content
- Respect copyright for all music links

## Testing Checklist
Before committing changes:
- [ ] All outbound links work
- [ ] Festive decorations render properly
- [ ] Site is responsive on mobile
- [ ] Analytics events fire correctly
- [ ] No console errors

## Future Considerations
- Consider adding more songs as they're released
- May want to archive older years into separate pages if list grows
- Could add more interactive features (e.g., lyrics display)
- Mobile optimization for playlist buttons
