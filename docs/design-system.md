# Design system (extracted)

A copy of what exists in `css/style.css` and `index.html`. Bootstrap 3.3.7 defaults apply elsewhere. No PSD preview is in the repo.

## Colors
| Token (informal) | Value | Used in |
|---|---|---|
| Accent orange | `#F7600E` | `.rong` heading words, `.btn-dwn`, `.submit`, `.btn-smore:hover`, chevron hover, profile image hover border |
| White | `#fff` | banner and contact text, button text, chevron |
| Body text | `#333` | `.workpr p`, `.sh p` (contact overrides to `#fff`) |
| Muted button text | `#444` | `.btn-smore` |
| Footer bg | `#3B434C` | `.footer` |
| Footer text | `#A5A8AC` | `.footer`, `.footer a` |
| Link hover | `#0000ff` | global `a:hover` (likely unintended) |

No CSS variables; colors are hard-coded.

## Typography
- Font family: Bootstrap 3 default (`"Helvetica Neue", Helvetica, Arial, sans-serif`). No custom fonts.
- Section titles: `h1` with the second word in `span.rong` (accent, uppercase), e.g. `OUR <span class="rong">WORKS</span>`.
- Banner: `h1` 40px, `p` 25px / 30px line-height (≤990px: 25px and 13px / 20px).
- Section intro `p`: line-height 26px (≤990px: 12px / 20px); contact intro 12px.
- Team cards: 12px base (`.profile .col-md-3`), names in `h2`.
- Buttons: 16px (`.btn-dwn`, `.btn-smore`), 18px (`.submit`).
- Footer: `h5`.

## Spacing
- `.work` sections: `margin: 80px 0` (0 at ≤990px); `.workpr` title block `margin: 45px 0` (25px ≤990px).
- Banner: `padding: 15px 0 105px` (40px ≤990px); `.wdsign` `padding: 60px 0`.
- Contact: `padding: 20px 0`; footer `padding: 60px 0` (16px ≤990px).
- Logo: `padding: 85px 0 0 125px` on desktop, centered ≤990px.

## Radius and shadows
- `5px`: form inputs `.text`, `.textarea`, `.submit`.
- `50%`: chevron circle `.fa-chevron-down`.
- No shadows.

## Breakpoints
- Bootstrap 3: 768 / 992 / 1200. Grid uses `col-md-*` (footer adds `col-sm-12 col-xs-12`).
- Custom: one block, `@media screen and (max-width: 990px)` (`css/style.css` L154-L220).

## Components
| Component | Markup | Notes |
|---|---|---|
| Section title | `.col-md-12.text-center.workpr > h1 + p` | Second word in `span.rong`. |
| Accent button | `button.btn.btn-primary.btn-dwn.submit` | Orange via `.btn-dwn` / `.submit` (they conflict, see T-005). |
| Outline button | `button.btn.btn-default.btn-smore` | Turns orange on hover. |
| Work image | `.col-md-4 > img.img-responsive` | 360x360 PNGs. |
| Team card | `.row.profile > .col-md-3.text-center > img + h2 + p` | Image stretches vertically and gets an orange bottom border on hover. |
| Form field | `input.text`, `textarea.textarea` | Full width, borderless, 5px radius. |
| Submit | `input.submit[type=submit]` | Orange, inverts on hover. |
| Down arrow | `.fa-gol > i.fa.fa-chevron-down` | White circle, hidden ≤990px. |

## Motion
- WOW.js + animate.css on scroll: `bounceInRight`, `pulse`, `bounce`, `lightSpeedIn`, `rollIn`, `bounceInUp`, `bounceInDown`, `shake`.
- Hover transitions 0.5s; `.profile img:hover` `transform: scale(1, 1.09)`.

## Icons
Font Awesome 4.7 (`fa fa-chevron-down` only).

## Dark mode
None.
