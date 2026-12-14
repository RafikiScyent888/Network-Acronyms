# Network+ Acronym Arcade — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this file: push to GitHub after each verified change,
AAA contrast on painted pixels, the royal palette, the program footer, Easier reading everywhere.

## What this is

A static study site for the acronyms of CompTIA Network+ (N10-009): a dashboard (`index.html`) and five pages (`pages/flashcards.html`,
`match.html`, `memory.html`, `test.html`, `blitz.html`), the acronyms in `js/acronyms-data.js`, the shared engine in
`js/common.js` and `css/styles.css`. No light/dark button: the page follows the device (light or dark). GitHub Pages serves `main`. Four acronym sites and Windows-Linux-Commands run this
engine; a fix to one usually belongs in all of them.

## The accreditation pass (14 December 2026)

The owner asked what was next for accreditation and said yes to the program footer on every site. Every page was measured as it
opens (desk and phone), after every press, with every control reached by Tab and hovered, on a device set to dark,
and for footers, covers, overlap, width and outside fetches. Before: 0 of 331 runs under the floor as pages opened on a light device, but 61 of 327 on a device set to dark: the disclaimer and this footer kept the light theme's white wash under light lettering, 1.2:1; and 3 kinds more after presses (the toast over two buttons, the keyboard note).
- **The program footer** on all six pages. The site's own disclaimer and copyright line stay, as an `<aside class="site-footer">`
  before it (a page has one footer, with the program's words); `footer.site-footer` rules became `.site-footer`.
- **A phone set to dark.** Only a page marked dark had the disclaimer's dark override, and nothing marks this page, so on a
  device set to dark the disclaimer kept the light theme's white wash under its light lettering: 1.2:1 on every page. The same
  override now applies under `prefers-color-scheme: dark` (the rule Windows-Linux-Commands got, live there).
- **The toast never sits on words or a control** (`placeToast` in `js/common.js`). It was pinned to the bottom of the window,
  so on Flashcards "Deck shuffled" lay over "Show my lists" and "Lists cleared" over "Clear my lists" (their words read as
  1.12:1 for the two seconds a student looks there). It tries the bottom, then the top, then under the top bar, and takes the
  first spot covering nothing; it looks again once the page settles (a handler that moves focus scrolls the page) and whenever
  the page scrolls while it shows.
- **The keyboard note** (`.center-note`) sits on the ghost buttons' plate: the sky is fixed to the window and deepest at its
  foot, where the Flashcards note was 6.71:1.
- Under the fixed sky the page is the sky's deepest shade, not white (a whole-page capture, or a phone pulled past the end).
- The README's tile colours as they are (the tiles were made AAA earlier; the table wasn't updated).
- The engine's own checks (`verify/contrast.mjs`, `flashcards.mjs`, `pause.mjs`, `test-history.mjs`, `test-page.mjs`)
  name the browser from `CHROME`, falling back to `/opt/pw-browsers/chromium` (they named the November rebuild's old path).

## Checks: `verify/` (need Playwright and Chromium; not needed to run the site)

`bash verify/all.sh` runs the program's tools on every page (see CySA-Sims' and Network-Sims' CLAUDE.md for how each works and
was calibrated) and then the engine's own checks above. `aaa-click.mjs` here waits for a toast to go before its next press (a toast
timing out halfway through the next press's measurement read as 1.04:1); calibrated: the old Flashcards pages still fail.
