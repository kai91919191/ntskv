# NTSKV

The NTSKV website: one page, four titles. Clicking a title opens its text and lightens the background.

Live at https://kai91919191.github.io/ntskv/

## What happens when you keep clicking

1. **Clicks on the logo** wear it away, right side first, with dust drifting off it. Nothing else on the page wears it: clicking the titles or the background leaves it alone. Seventeen clicks and it is gone.
2. **The 17th click on the logo** also starts the descent. The words turn into hex (the bytes of their own letters), rest there for two seconds, then turn into bits. A click during the rest skips the wait.
3. **The next click**, anywhere on the page, lets the bits fade away, one by one.
4. **The click after that** brings a small `return` button. If nobody clicks, it shows by itself after eight seconds so no one is left on an empty page.
5. **return** puts everything back: the words re-form, the logo grows back, and the count starts over.

The hex and bits are worked out from each title when the page loads, so they always match the words, in any language.

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.png` is the wordmark: worn, letterpress-style lettering with a transparent background.
- `favicon.svg` is the browser tab icon.

## Editing

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the `<p>`. To add an item, copy a whole section and give its panel a new `id` (and match it in `aria-controls`).

The colours come from a dried-flower photo: camel `--bg` at rest, sand `--bg-open` when an item is open, seed brown `--ink` for text, and a very dark grey `--return` for the return button. They are at the top of the `<style>` block.

The room between the titles is the `gap` on `.list`. The timings sit at the top of the `<script>`: `WEAR_CLICKS` (17), `HEX_HOLD`, `FADE_SPREAD`, `FADE_EACH` and `RETURN_WAIT`.
