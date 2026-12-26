# Christmas Song Roulette

A single-file, dependency-free web page for tracking a Christmas playlist and picking a song at random with a spinning wheel.

## What `index.html` contains

- **Checklist** — 25 Christmas songs with artist names. Tick songs off as you play them; progress is shown as `done / 25` with a progress bar and saved in `localStorage`. A **Reset** button clears all checks.
- **Roulette wheel** — a canvas wheel drawn with one segment per song. **Spin the wheel** animates a random winner, highlights and scrolls to its row, and announces the result. The wheel is redrawn on resize and respects `devicePixelRatio`.
- **Sound effects** — optional WebAudio ticks while spinning and a low whirr during the spin. The sound toggle is saved in `localStorage` as well.
- **Looks** — light/dark theme via `prefers-color-scheme`; works offline.

Everything (HTML, CSS, JavaScript) is inline in `index.html`, so there is no build step. Open the file directly in a browser or serve the directory with any static file server.
