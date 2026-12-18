# Profile README assets

The images used by the GitHub profile README (`../README.md`), shown at <https://github.com/shamiulshifat>. The theme is **Systems & Stories**, borrowed from <https://shamiulshifat.com>: an engineer's mind and a traveller's eye.

## Files

| File | What it is | Size |
|:--|:--|:--|
| `hero.svg` | The top banner: name, tagline and role. An animated flight path runs from Dhaka (DAC) to Singapore (SIN), above a data pipeline (ingest → train → generate → evaluate → guard → serve). | 1200 × 440 |
| `boarding-pass.svg` | A boarding-pass card for "flight BD-2022" from Research to Production, with VN, PH and CN passport stamps. | 1000 × 300 |

Both are plain SVG files written by hand, with no build step. Animations use CSS keyframes and SMIL (`animateMotion`), which GitHub plays inside `<img>` tags. Every element is visible without animation: fade-ins use `animation-fill-mode: backwards` and never start at `opacity: 0`. Keep that rule, or a viewer that blocks animation will see blank text.

## Palette and type

- Night background `#0B1020` → `#1A1230`; paper `#F4F1EA`; ink `#1B2033`
- Teal (systems) `#5EEAD4`; amber (stories) `#F5B544`
- Fonts are system stacks only, because SVGs inside `<img>` cannot load web fonts: Georgia for display text, `ui-monospace`/Menlo for labels, and the system sans for body text.

## Editing and previewing

1. Edit the SVG text directly. Facts to keep current: role, the "11 places & counting" travel count, and the stamps.
2. Check that the file is valid: `xmllint --noout assets/*.svg`
3. Render it the way GitHub will, with animations played:

   ```sh
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
     --hide-scrollbars --virtual-time-budget=4000 --window-size=1200,440 \
     --screenshot=hero.png "file://$PWD/assets/hero.svg"
   ```

4. Push to a branch and open `https://github.com/shamiulshifat/shamiulshifat/blob/<branch>/README.md` to see it in context. Merge to `master` only through a pull request.

## External services used by the README

These are free, keyless image services. If one goes down, its image breaks and the rest of the page still works.

| Service | Used for |
|:--|:--|
| `readme-typing-svg.demolab.com` | The typing line under the banner |
| `img.shields.io` | Social badges |
| `skillicons.dev` | The tech stack icons |
| `komarev.com/ghpvc` | Profile view counter |

GitHub renders the Mermaid diagram ("The flight path") natively.

## Content sources

- Biography, taglines and essays come from shamiulshifat.com (`/about`, `/ai-platform`, `/writing`). The essay list is kept by hand, because the site's `rss.xml` currently builds its links on `example.com`.
- The "Departures board" in `../README.md` is the career timeline from shamiulshifat.com/about, newest first. When the role changes, add a row at the top, move 🟢 **Boarding** to it, and mark the previous row ✅ Landed. Keep it in step with the About page.

## Removal

Delete this folder and remove the two `<img src="./assets/…">` tags from `../README.md`.
