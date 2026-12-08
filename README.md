# NTSKV

The NTSKV website: one page with a list of titles. Clicking a title opens its text and lightens the background.

Live at https://kai91919191.github.io/ntskv/

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.svg` is the wordmark.
- `favicon.svg` is the browser tab icon.

## Editing the text

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section and give its panel a new `id` (and match it in `aria-controls`).

The colours come from a dried-flower photo: camel `--bg` at rest, sand `--bg-open` when an item is open, seed brown `--ink` for text. They are at the top of the `<style>` block.
