# Architecture

## Files
| Path | Role |
|---|---|
| `index.html` | The only page. Also holds the inline WOW init script (L175-L177). |
| `css/style.css` | Theme CSS. |
| `css/animate.css` | animate.css 3.5.2 (used through WOW.js). |
| `css/bootstrap.min.css`, `js/bootstrap.min.js` | Bootstrap 3.3.7 (JS loaded but no plugin used). |
| `css/font-awesome.min.css`, `fonts/` | Font Awesome 4.7.0 (only `fa-chevron-down` used). |
| `js/jquery.min.js` | jQuery 3.2.1 (needed only by Bootstrap JS). |
| `js/wow.js` | WOW.js 1.1.3. |
| `images/` | All images used by the page (no unused files). |

## Load order (`index.html`)
1. `<head>` CSS: bootstrap → font-awesome → animate → style (theme last), L8-L14.
2. End of `<body>`: jquery → bootstrap → wow → inline `new WOW().init();`, L170-L177.

## Sections
No section has an `id`; there is no navbar.

| Order | Markup | Lines | Purpose | Background |
|---|---|---|---|---|
| 1 | `section.banner` | L18-L44 | Logo `images/logo.png`, "We Design Things", "Hire Us" button, chevron icon | `images/header-bg.png`, cover |
| 2 | `section.work` | L48-L76 | "Our Works": 3 images `images/w1-3.png`, "SHOW MORE" button | white |
| 3 | `section.work` | L80-L116 | "Our Team": 4 cards `.profile` with `images/p1-4.png` | white |
| 4 | `section.work.contact` | L120-L149 | "Say Hellow" contact form (not wired) | `images/contact.png`, cover |
| 5 | `section.footer` | L153-L164 | Copyright + designer link | `#3B434C` |

## Scripts behavior
- Only `new WOW().init();` (inline). Elements with class `wow` animate when scrolled into view.
- No other JS; buttons and the form do nothing (see T-001, T-002).

## Data flow
None. No API calls. The form has no `action`, so submitting reloads the page with fields in the query string.

## Environments
- Local: open `index.html`, or the user runs a static server.
- Production: unknown; any static host. No env variables.
