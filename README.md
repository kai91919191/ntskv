# NTSKV

The NTSKV website: one page, six titles in Japanese: 事業内容 (services), 行動指針 (principles), 沿革 (history), エゴ (ego), 会社概要 (about), お問い合わせ (contact). Clicking a title opens its text right under it, where it is, and lightens the background; the titles below move down to make room. Nothing scrolls by itself. Clicking the title again, or the logo, closes it.

Live at https://kai91919191.github.io/ntskv/

## What happens when you keep clicking the logo

Only clicks on the logo (or on the place it was) take the page apart. Clicking the titles or the background never does.

1. **Clicks 1 to 17** wear the logo away, right side first, with dust drifting off it.
2. **The 17th click** also turns the titles into hex: the bytes of their own letters.
3. **The next click on the same spot** turns them into bits.
4. **The next** lets the bits go. They leave their lines and gather into a picture made only of 0s and 1s. It is one of four: pine trees by a river, mountains over a lake, a city by a harbour, or the sun over the sea. They are dealt like cards, all four in a shuffled order before any comes again and never the same twice running; what is left of the deal is kept in the browser (`localStorage`, key `ntskv-pictures`), so a reload does not start it over. The picture stands for a moment and then fades away, bit by bit.
5. **A click anywhere on the empty page** lets it fade slowly to white.
6. **A click where the logo was** lets the white fade slowly back to the page's own colour. Then the words re-form, the logo grows back, and the count starts over.

If nobody clicks, each of the two empty pages moves on by itself after ten seconds, so no visitor is left with nothing.

Each level needs a press of its own. Quick clicks that simply carry on from the burst before do not count, so however fast someone hammers the logo, the hex stays until they pause and press again.

The titles keep their usual job the whole time. While they rest as hex or bits, clicking one turns it back into its real word and opens its text; clicking it again closes it and it goes back to code.

The hex and bits are worked out from each title when the page loads, so they always match the words, in any language.

The picture is worked out for the screen it is shown on, and it is drawn afresh every time, so no two are alike. The bits of the titles are too few to draw it, so the rest grow in around them: the land from the ground up, the water from one side. In the city the windows keep their own bits: a lit window is a 1, a dark one a 0. It is drawn in the text colour. Visitors who have asked their device for less motion see the finished picture appear, stand and go, with nothing flying.

## Files

- `index.html` holds the page, its styles and its script.
- `ntskv.png` is the wordmark: worn, letterpress-style lettering with a transparent background. The page redraws it in the text colour, whatever that is.
- `logos/` holds the logos shown in 事業内容, the company's own: `kiminonaze.png` for a light page and `kiminonaze-on-dark.png` for a dark one (the page picks by itself), and `moguu.png`. The NTSKV mark there is `ntskv.png` again, drawn in the text colour.
- `fonts/` holds Bebas Neue (two small files, served from the site itself) and its licence, `OFL.txt`.
- `favicon.svg` is the browser tab icon.

## Editing

Each item in `index.html` is a `<section class="entry">`. Change the title inside the `<button>` and the text inside the panel under it. To add an item, copy a whole section, give its panel a new `id` (and match it in `aria-controls`), and change `--rows` at the top of the `<style>` block to the new number of titles.

An open item is set like a company page: small, even text in plain tables, a hairline between the rows. It opens in place, like any accordion; on a phone the lower items (HISTORY, お問い合わせ) run past the bottom of the screen and are read by scrolling.

- `<ul class="rows">` holds 事業内容 and 行動指針. Each `<li>` has an `<h3>` (the name, bold) and a `<p>` (a few lines about it). `<span class="state">` inside the heading is the small boxed note saying where a thing stands (創刊準備中, 休止中). In 事業内容 (`class="rows marked"`) each `<li>` starts with `<div class="mark">`, the logo of that service: above the name on a phone, to its left on a wide screen.
- `<ol class="years">` holds 沿革: each `<li>` is a `<time>` (2024年11月) and a `<p>`. No headings.
- `<dl class="facts">` holds the company facts in 会社概要: `<dt>` the label, `<dd>` the fact. It is the same table as 沿革.
- `<form class="form">` is the contact form.

エゴ is empty on purpose.

## The contact form

The form in お問い合わせ has three boxes to write in (name, e-mail, message) and a Send button. It has nowhere of its own to send to: the site is plain files, with no server behind it. Until an address is given, people can write in it but Send stays off and a line under it says so. To connect it, write the address into `CONTACT_TO` in the script (section 6). Send then opens the visitor's own mail program with the message ready, addressed to that address. For a form that sends from the page itself, a form service is needed instead.

The typeface of the logo, and of the hex and bits the titles turn into, is Bebas Neue: one weight, capitals only. `--title` (1.5 times the base size) is its size.

Everything a visitor reads is Japanese (`<html lang="ja">`). Bebas Neue has no kana or kanji, so those are set in the reader's own gothic (Hiragino on Apple devices, Yu Gothic on Windows, Noto Sans on Android). The titles use its bold at `--title-word` (four fifths of `--title`, so the words stand about as tall as the capitals did). The text under them is at reading size: 13 px on a phone, up to 15 px on a wide screen. Latin words inside the Japanese text stay in Bebas Neue, enlarged a little so their capitals stand as tall as the kanji (the `.panel:lang(ja)` rule).

When the logo is worn away, each title turns into the bytes of its own Japanese word (UTF-8, three bytes to a character), first as hex and then as bits.

The colours are a bone page and one dark ink ("Bone and dead head"): bone `--bg` (`#E4DDCF`) at rest, a step lighter `--bg-open` (`#F0EBE0`) while an item is open, and dead head `--ink` (`#332024`) for the text and the wordmark. They are at the top of the `<style>` block, with the other strengths of the ink beside them: `--ink-dim` (resting titles), `--ink-hover-dim`, `--ink-faint` (hairlines), `--ink-soft` (explanations and labels) and `--ink-wash` (the fill of a field). `theme-color` in the `<head>` and `favicon.svg` carry the same two colours.

The titles sit close, like the lines of one text. `--gap` is the room between them: 0.45rem at most, less on a short screen so that all the titles stay in view, and 0.2rem on touch screens, where every title is already a fingertip tall.

Going down the list each title is a little fainter than the one above: full strength at the first, about three quarters at the last, and anything lower fades out towards the bottom edge. That is the mask on `.scroll`; `--fade-low` (0.75) sets how light the last title gets. While an item is open the fade steps aside (`body.has-open .scroll`): the text keeps full strength down to the last few lines of the screen, and what is scrolled up is gone before it reaches the logo.

The timings sit at the top of the `<script>`: `WEAR_CLICKS` (17), `QUIET` (the pause that makes a click a new press), `PICTURE_GROW` (how long the bits take to gather into the picture), `PICTURE_HOLD` (how long it stands), `FADE_SPREAD`, `FADE_EACH`, `PAGE_FADE` (how long the empty page takes to turn white, and to turn back) and `IDLE_WAIT` (how long an empty page waits for a click before it moves on by itself).

Quick taps on a phone do not zoom the page (`touch-action: manipulation`); pinch zoom still works.

## Temporary: the colour tester

While the colour is being decided, お問い合わせ holds a small tester under its form. Three colours are left in it: **Bone and dead head** (the one the page wears), **Petrol and bone** and **Dead head and bone**. **Previous** and **Next** step the whole page through them; **Darker**, **Base** and **Lighter** give three shades of the one on show. The name and number of the colour are written above the buttons. A last row, **Forest**, **Mountain**, **City** and **Sea**, shows each of the four pictures of the ending at once, without wearing the logo away first; afterwards the page is as it was.

It changes the page only in the browser where it is pressed, and nothing is stored: a reload puts the live colour back. Every visitor can see it while it is there.

To take it out once a colour is chosen, remove the three parts marked `TEMPORARY` in `index.html` (a block of styles, the markup inside お問い合わせ, and the last block of the script) and write the chosen values into `:root` at the top of the `<style>` block.
