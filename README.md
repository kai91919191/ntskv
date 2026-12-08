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
- `ntskv.png` is the wordmark: worn, letterpress-style lettering in white, with a transparent background.
- `stain.webp` is the tea stain: a ring with a transparent background.
- `fonts/` holds Bebas Neue (two small files, served from the site itself) and its licence, `OFL.txt`.
- `favicon.svg` is the browser tab icon.

## Editing

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section, give its panel a new `id` (and match it in `aria-controls`), and change `--rows` at the top of the `<style>` block to the new number of titles.

The typeface is Bebas Neue. It has one weight and capitals only, so everything reads in capitals whatever is typed; Japanese falls back to the system's own gothic. Titles are `--title` (1.5 times the text size).

The colours are two dark reds and white: dried blood `--bg` (`#630D0D`) at rest, burnt crimson `--bg-open` (`#961B1B`) while an item is open, and white `--ink` for the text, the wordmark and the return button. They are at the top of the `<style>` block. The wordmark `ntskv.png` is white lettering on a transparent background; its worn texture is in the transparency.

The titles sit close, like the lines of one text. `--gap` is the room between them: 0.45rem at most, less on a short screen so that all the titles stay in view, and 0.2rem on touch screens, where every title is already a fingertip tall.

Going down the list each title is a little fainter than the one above: full strength at the first, about three quarters at the last, and anything lower fades out towards the bottom edge. That is the mask on `.scroll`; the `0.75` in it sets how light the last title gets.

The tea stain is the `.stain` rule. The ring sits low on the page, beside the last two titles: its left side runs through the end of ABOUT and of CONTACT, and the rest lies in the open space below and to the right. `--stain-x` says how far into the words its left side reaches, `--stain-y` is the height of its centre (midway between the last two titles), `--stain-w` its size (it shrinks on a short screen so the ring is never cut off) and `opacity` its strength. It is laid on with `mix-blend-mode: multiply`, so it shows as a darker ring in whatever red the page is, and the white words stay readable on top of it. To swap the picture, replace `stain.webp` with another ring on a transparent (or pure white) background; a ring that sits differently inside its picture will need the three numbers in `left`, `top` and `--stain-w` adjusted.

The timings sit at the top of the `<script>`: `WEAR_CLICKS` (17), `QUIET` (the pause that makes a click a new press), `FADE_SPREAD`, `FADE_EACH` and `RETURN_WAIT`.

Quick taps on a phone do not zoom the page (`touch-action: manipulation`); pinch zoom still works.
