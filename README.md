```
 ╔══════════════════════════════════════════════════════════════╗
 ║  bitagoralabs                                               ║
 ║  systems that generate value and give back to community     ║
 ╚══════════════════════════════════════════════════════════════╝
```

# Greek Modes Piano Laboratory

**Learn the 7 Greek modes by seeing and playing them — one HTML file, no server, no install.**

---

## The problem

Most modal theory resources are walls of text, static diagrams, or locked behind paid courses. If you're a self-taught musician who thinks visually, you're stuck translating between notation systems that weren't designed for how you learn. And if you're on an iPad or a spotty connection, most web apps won't even load.

## How it works

Greek Modes Piano Laboratory is a single HTML file that runs entirely in your browser. No server. No dependencies to install. No account to create.

It renders interactive piano keyboards that map the 7 Greek modes — Ionian, Dorian, Phrygian, Lydian, Mixolydian, Aeolian, and Locrian — with visual overlays showing interval formulas, scale degrees, and tonal relationships. Each mode comes with guided theory, emotional context, characteristic note identification, practice exercises, diatonic chord maps, and real song references.

The app is organized into four views per mode:

- **Overview** — theory, emotional color, characteristic note, parent scale, songs to study
- **Exercises** — structured practice routines for active internalization
- **Chords** — diatonic chord built from each mode, key progressions, practice tips
- **Compare** — all 7 modes side by side, differences from Ionian highlighted in red

Built with React 18 (production build via CDN) and Babel for in-browser JSX transpilation. The entire application is self-contained at ~490 lines.

### Technical details

| | |
|---|---|
| **Stack** | HTML, CSS, React 18, Babel standalone |
| **Components** | `Piano` (visual keyboard), `IntervalBar` (scale formula), `App` (navigation + tabs) |
| **Data** | 7 mode objects with intervals, degrees, characteristic notes, chords, exercises, songs |
| **Styling** | Inline React styles, dark theme (`#0d0d0f`), per-mode accent colors |
| **Mobile** | Viewport-locked, touch-optimized, Apple web app meta tags |

> **Note on offline use:** React, ReactDOM, and Babel load from CDN on first visit. After that, browsers cache them. For guaranteed offline use, save the page with your browser's "Save Complete Page" option. A future version may bundle dependencies directly.

## Status

**MVP — live and publicly shareable.**

This is the first published tool under the Bitagoralabs studio.

### Roadmap

- [ ] Audio playback for each mode (Web Audio API)
- [ ] Ear training exercises — identify modes by listening
- [ ] Side-by-side mode comparison (two keyboards)
- [ ] Accessibility pass — aria labels, keyboard navigation, screen reader support
- [ ] Bundle CDN dependencies for true offline support
- [ ] Printable reference sheets (PDF export)
- [ ] Spanish language support

## Run it locally

```bash
# Clone the repository
git clone https://github.com/bitagoralabs/greek-modes.git
cd greek-modes

# Open it
open index.html
# or just double-click index.html in your file manager
```

That's it. No `npm install`. No build step. No environment variables. One file, one browser.

## Contributing

This is a Bitagoralabs project, and we build cooperatively.

If you're a musician, a developer, a teacher, or just someone who cares about making music education more accessible — you're welcome here. We especially value contributions from:

- **Musicians** — feedback on pedagogical accuracy and lesson flow
- **Designers** — improvements to visual clarity and interaction patterns
- **Translators** — help us reach Spanish-speaking and Portuguese-speaking musicians first
- **Developers** — features, bug fixes, accessibility improvements

### How to contribute

1. Fork the repository
2. Create a branch with a clear name (`add-audio-playback`, `fix-phrygian-intervals`)
3. Make your changes
4. Open a pull request with a short description of what you did and why

No contribution is too small. A typo fix, a color adjustment, a better explanation of Lydian — it all matters.

## License

MIT — use it, teach with it, build on it.

---

<p align="center">
  <strong>bitagoralabs</strong><br>
  AI-powered systems that organizations can rely on<br>
  to generate value and give back to their communities.<br><br>
  <a href="https://github.com/bitagoralabs">github.com/bitagoralabs</a>
</p>
