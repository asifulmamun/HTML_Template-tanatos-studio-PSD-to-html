---
name: frontend
description: Use when editing index.html markup or css/style.css, to follow existing conventions.
---
# Frontend conventions

## Markup (`index.html`)
- Bootstrap 3 grid: `.container > .row > .col-md-*`; nested rows go inside a `.col-md-12`.
- Each section is `<section class="...">` wrapped in `<!-- name section -->` / `<!-- end ... -->` comments. Sections have no ids yet (T-002 adds them).
- Section titles: `<h1>WORD <span class="rong">WORD</span></h1>` inside `.workpr` (or `.sh` for contact).
- Images: `images/`, with `img-responsive`. Always add `alt` on new images (existing ones lack it; T-003).

## CSS (`css/style.css`)
- Global helpers at the top (`.rong`, links), then one block per section in page order with a `/* section */` comment.
- Mobile/tablet overrides go in the single `@media screen and (max-width: 990px)` block at the end.
- Don't reuse `.submit` on non-form buttons (it overrides `.btn-dwn`; T-005).

## JS
- Only the inline `new WOW().init();` exists (L175-L177). New custom JS goes in a new `js/custom.js` loaded after `wow.js` (planned in T-005).

## Don't
- Don't edit vendored files.
- Don't use Bootstrap 4/5 classes (`d-flex`, `col-*` without size); this is Bootstrap 3.
