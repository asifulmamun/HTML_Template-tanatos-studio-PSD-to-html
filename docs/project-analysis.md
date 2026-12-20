# Project analysis

_Generated 2026-12-20 by an AI setup session. Grounded in the files listed; verify before relying on it._

## Stack summary
- Static single-page practice template ("Tanatos Studio"), converted from a PSD in 2017 (per `README.md`: LEDP 2017, "practice file not professional"). The PSD itself is not in the repo.
- No build step, package manager, backend, tests, or CI.
- Entry point: `index.html` (178 lines).
- Vendored libraries:
  - Bootstrap **3.3.7** — `css/bootstrap.min.css`, `js/bootstrap.min.js`
  - jQuery **3.2.1** — `js/jquery.min.js`
  - Font Awesome **4.7.0** — `css/font-awesome.min.css` + `fonts/`
  - animate.css **3.5.2** — `css/animate.css`
  - WOW.js **1.1.3** — `js/wow.js`
- Custom code: `css/style.css` (theme, 219 lines) and an inline `<script>new WOW().init();</script>` in `index.html` L175-L177. No custom JS file.

## Architecture overview
Five stacked sections with no ids and no navigation: banner, "Our Works", "Our Team", contact form ("Say Hellow"), footer. Bootstrap 3 grid for layout; WOW.js triggers animate.css classes on scroll. See `docs/architecture.md`.

## Strengths
- Very small and simple; opens directly in a browser.
- Theme CSS grouped by section with comments; one accent color (`#F7600E`) used consistently.
- Responsive overrides exist for ≤990px.
- All referenced images exist in `images/`; no unused images.

## Problems
| Problem | File | Task |
|---|---|---|
| Contact form has no `action`/`method` (defaults to GET on the same page); asks for a "Password" with invalid `type="Yor Password"` so it renders as plain text; textarea has no `name`; submit has `name=""` | `index.html` L130-L145 | T-001 |
| "Hire Us" and "SHOW MORE" are `<button>`s with no action; the chevron-down icon looks clickable (`cursor: pointer`) but does nothing; sections have no ids to link to | `index.html` L35-L41, L71; `css/style.css` L51-L56 | T-002 |
| No `alt` on any `<img>` (10 images); form inputs have no `<label>`; heavy motion with no reduced-motion option; footer text `#A5A8AC` on `#3B434C` is 4.2:1 (below 4.5:1 for 12-14px text) | `index.html`, `css/style.css` L145-L149 | T-003 |
| Class `.submit` is shared by the "Hire Us" button and the form submit, so `.submit` (later in the file) overrides `.btn-dwn` padding, font-size and margin | `index.html` L35, L142; `css/style.css` L57-L63, L130-L138 | T-005 |
| CSS issues: invalid `text-decoration: visible`; global `a:hover { color: #0000ff }`; `.footer a` gets the section's `padding: 60px 0` and background; global `h1` override inside the media query; typo comments | `css/style.css` L9-L13, L145-L149, L177-L179 | T-005 |
| Inline `<script>` for WOW init (blocks a strict CSP), mixed indentation | `index.html` L175-L177 | T-005 |
| Heavy images: `contact.png` ~959 KB (2000x801), `header-bg.png` ~543 KB (1979x862), `w1-3.png` ~200-235 KB each; ~2.4 MB total | `images/` | T-006 |
| Placeholder content: lorem ipsum, title "First Psd", four team cards all "Catherina Gail", typos "HELLoW", "profilr" | `index.html` L6, L93-L108, L124, L117 | T-008 |

## Tech debt
- Bootstrap 3 and Font Awesome 4 are both end-of-life.
- Bootstrap JS is loaded but no Bootstrap JS plugin is used (no navbar, modal, carousel).
- Font Awesome loaded for a single icon (`fa-chevron-down`).
- Sections reuse `.work` for unrelated blocks (team, contact) and undo it with `.contact { margin: 0 }`.

## Missing tests
- No HTML/CSS validation, link check, JS error check, or accessibility check. See T-007.

## Security risks
| Risk | Severity | File | Task |
|---|---|---|---|
| Contact form collects a "password" shown in plain text and, with no `method`, would submit email and password as a GET query string (`?email=...&pass=...`) into URL, history and server logs | Medium | `index.html` L130-L145 | T-001 |
| jQuery 3.2.1: CVE-2019-11358 (prototype pollution in `$.extend`), CVE-2020-11022 / CVE-2020-11023 (XSS in `htmlPrefilter`) | Medium (low exposure: no user input reaches jQuery) | `js/jquery.min.js` | T-004 |
| Bootstrap 3.3.7: CVE-2018-14040 / 14041 / 14042, CVE-2019-8331 (XSS via data attributes / tooltip); CVE-2024-6484 (carousel) and CVE-2024-6485 (button `data-loading-text`) affect all 3.x and are not fixed in 3.4.1; Bootstrap 3 is EOL | Medium (low exposure: no plugins used, no user-controlled attributes) | `js/bootstrap.min.js` | T-004 |
| Footer link uses `http://` (`http://facebook.com/asifulmamun`) | Low | `index.html` L160 | T-005 |
| No Content-Security-Policy (depends on hosting); inline script prevents a strict one | Low | hosting, `index.html` L175 | T-004 |
| Secrets in repo | None found | — | — |
| Backend auth/validation, CORS, SQL injection, mass assignment, debug mode | Not applicable (no backend) | — | — |
