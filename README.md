# JA-webpage

Personal site of Jassim Alfonso — minimal / punk, ink and paper, hand-coded. No framework, no build step: open `index.html`.

## What's where

| Path | What it is |
|---|---|
| `index.html` | Home: hero, work list, about, contact |
| `ikonplan.html`, `bankcal.html`, `scoreboard.html`, `passgen.html`, `counter.html`, `hometown.html` | One case study per project, each with a live demo |
| `css/style.css` | All styles. Colours are the three tokens at the top: `--k` ink, `--w` paper, `--g` pencil |
| `js/site.js` | Motion: page wipe, scramble headings, count-up numbers, scroll-speed ticker, cursor, hover previews |
| `js/demos.js` | The interactive demos, one function per project (`data-demo="…"` on the page picks it) |
| `assets/` | Logo, project screenshots (`ikonplan/` uses the tool's built-in sample plan only — no client data) |

## Versions

| Branch | What it is |
|---|---|
| `original` | The site exactly as it was before the 2026 revamp. Don't commit to it — treat it as a snapshot |
| `v2-revamp` | Snapshot of the minimal / punk revamp with case studies and demos |
| `v3-challenges` | Snapshot with challenges, The aForm Show, light mode, go-to menu and share images |
| `main` | What's live |

Optional, from your own PC — pin both snapshots as tags too:
`git fetch && git tag v1-original origin/original && git tag v2.0.0 origin/v2-revamp && git push origin --tags`

**Look at the original:** `git switch original` (then `git switch main` to come back).

**Start your own version from the original:** `git switch -c my-build original`, then build and commit there. To put it live, merge it into `main` or point Netlify at that branch.

**Put the original back live:** `git switch main`, then `git revert --no-edit original..main`, then `git push`. This adds a new commit that undoes the revamp, and keeps the revamp in history in case you want it back.


## Changing the project order or what is featured

Edit `projects.js` (one small file at the top level) — on GitHub, tap the pencil, change the two lists, commit. Netlify redeploys in about a minute.

- `order`: every project, top to bottom. Sets the numbers, the Work list, previous / next and the index.
- `featured`: the projects shown as big cards on the home page.

## Background sound

A quiet original lo-fi loop plays in the background (`assets/sound/tokyo-night.m4a`, ~62 s, seamless). It is on by
default and starts on the visitor's first tap or key press (browsers block sound before that). `/sound` in the nav
turns it off, and that choice is remembered. It carries on from the same spot on the next page.
It fades out whenever a demo makes sound (any unmuted audio/video, or a demo's Web Audio) and fades back in
a moment after the demo goes quiet. Logic: `js/sound.js` — it must load before `js/demos.js`.

## Fonts, motion and data (audit fixes, Dec 2026)

- **Fonts are self-hosted** in `assets/fonts/` (Inter 400/900, JetBrains Mono 400/700, latin, WOFF2, with their licences). No request to Google before the page shows; the two faces used up top are preloaded.
- **The ticker only moves while you scroll** and glides to a stop. Nothing on the page moves on its own forever.
- **Reduce motion** (system setting) stops loops, slides and wipes, but colour and opacity changes still fade quickly so buttons and the ink/paper switch still give feedback.
- **Background sound** is on by default for everyone and starts on the first tap or key press (browsers block sound before that). `/sound` turns it off, and that choice is remembered.
- **Offline cache** keeps the pages, styles, scripts and fonts only; audio and video always come from the network.

## Speed (Dec 2026)

- **Smaller image copies**: featured cards, Work-list thumbnails, the Showroom sketch page and slider, and the Hometown capture each have a smaller copy (`*-800.webp`, `*-640.webp`, `*-480.webp`). The browser picks the size it needs (`srcset`); phones get the small one. If you replace an image, make its small copy too.
- **Scripts are deferred**: they download while the page draws and run in the same order before the page is ready.
- **The first featured card** loads first (`fetchpriority="high"`).
- **Caching** (`_headers`, read by Netlify): fonts are kept for a year, images/video/audio for a week; pages, CSS and JS always check for a newer version.
