# NTSKV

The NTSKV website: one page, seven titles, one tea stain. Clicking a title opens its text and lightens the background.

Live at https://kai91919191.github.io/ntskv/

## What happens when you keep clicking the logo

Only clicks on the logo (or on the place it was) take the page apart. Clicking the titles or the background never does.

1. **Clicks 1 to 17** wear the logo away, right side first, with dust drifting off it.
2. **The 17th click** also turns the titles into hex: the bytes of their own letters.
3. **The next click on the same spot** turns them into bits.
4. **The next** lets the bits fade away, one by one.
5. **A click anywhere on the empty page** brings a small `return` button. If nobody clicks, it shows by itself after eight seconds so no one is left on an empty page.
6. **return** puts everything back: the words re-form, the logo grows back, and the count starts over.

Each level needs a press of its own. Quick clicks that simply carry on from the burst before do not count, so however fast someone hammers the logo, the hex stays until they pause and press again.

The titles keep their usual job the whole time. While they rest as hex or bits, clicking one turns it back into its real word and opens its text; clicking it again closes it and it goes back to code.

The hex and bits are worked out from each title when the page loads, so they always match the words, in any language.

The tea stain is the one thing that never changes: it is there under the words, under the hex and the bits, and on the empty page.

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.png` is the wordmark: worn, letterpress-style lettering with a transparent background.
- `stain.webp` is the tea stain: a ring with a transparent background.
- `fonts/` holds Bebas Neue (two small files, served from the site itself) and its licence, `OFL.txt`.
- `favicon.svg` is the browser tab icon.

## Editing

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section, give its panel a new `id` (and match it in `aria-controls`), and change `--rows` at the top of the `<style>` block to the new number of titles.

The typeface is Bebas Neue. It has one weight and capitals only, so everything reads in capitals whatever is typed; Japanese falls back to the system's own gothic. Titles are `--title` (1.5 times the text size).

The colours come from a dried-flower photo: camel `--bg` at rest, sand `--bg-open` when an item is open, seed brown `--ink` for text, and a very dark grey `--return` for the return button. They are at the top of the `<style>` block.

The room between the titles is `--gap`. It is worked out from the height of the screen so that all the titles stay in view: up to 0.9rem on a tall screen, less on a short one.

The tea stain is the `.stain` rule. The ring hangs from the second title: its upper left arc runs through the end of PRINCIPLES and of HISTORY, and the rest of it sits in the clear beside the short words. `--stain-x` and `--stain-y` move it, `--stain-w` sizes it and `opacity` sets its strength (0.5: its band is broad, so it stays light enough to read through). It is laid on with `mix-blend-mode: multiply`, so it darkens whatever colour the page is and the words stay readable on top of it. To swap the picture, replace `stain.webp` with another ring on a transparent (or pure white) background; a ring that sits differently inside its picture will need new `--stain-x` and `--stain-y`.

The timings sit at the top of the `<script>`: `WEAR_CLICKS` (17), `QUIET` (the pause that makes a click a new press), `FADE_SPREAD`, `FADE_EACH` and `RETURN_WAIT`.

Quick taps on a phone do not zoom the page (`touch-action: manipulation`); pinch zoom still works.
