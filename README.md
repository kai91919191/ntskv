# NTSKV

The NTSKV website: one page, four titles. Clicking a title opens its text and lightens the background.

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

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.png` is the wordmark: worn, letterpress-style lettering with a transparent background.
- `favicon.svg` is the browser tab icon.

## Editing

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section and give its panel a new `id` (and match it in `aria-controls`).

The colours come from a dried-flower photo: camel `--bg` at rest, sand `--bg-open` when an item is open, seed brown `--ink` for text, and a very dark grey `--return` for the return button. They are at the top of the `<style>` block.

The room between the titles is the `gap` on `.list`. The timings sit at the top of the `<script>`: `WEAR_CLICKS` (17), `QUIET` (the pause that makes a click a new press), `FADE_SPREAD`, `FADE_EACH` and `RETURN_WAIT`.

Quick taps on a phone do not zoom the page (`touch-action: manipulation`); pinch zoom still works.
