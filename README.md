# NTSKV

The NTSKV website: one page with a list of titles. Clicking a title opens its text and lightens the background.

Every click or tap on the page wears the logo away a little, right side first, with dust drifting off it. After about 17 clicks it is gone; a reload brings it back. `STEP` in the last script sets how fast it goes.

Below "Hello", the titles show their own backbone: the bytes of each word, first in hex, then in binary. Opening one decodes it back into the word.

Live at https://kai91919191.github.io/ntskv/

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.png` is the wordmark: worn, letterpress-style lettering with a transparent background.
- `favicon.svg` is the browser tab icon.

## Editing the text

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section and give its panel a new `id` (and match it in `aria-controls`).

Write every title as plain words. `data-code="hex"` or `data-code="bin"` on a title's button makes the page show it encoded; remove the attribute to show the word. The hex and binary are worked out from the title when the page loads, so they always match it.

The colours come from a dried-flower photo: camel `--bg` at rest, sand `--bg-open` when an item is open, seed brown `--ink` for text. They are at the top of the `<style>` block.
