# T-005 Clean markup and CSS
**Goal:** Valid, predictable CSS and markup.
**Context:** `.submit` shared by "Hire Us" and the form submit overrides `.btn-dwn`; `text-decoration: visible` is invalid; global `a:hover { color: #0000ff }`; `.footer a` inherits section padding and background; global `h1` override in the media query; `.work` reused for team/contact; inline script with mixed indentation; `http://` footer link.
**Steps:** Remove `submit` class from the "Hire Us" button (check the visual result with the user); fix or drop the invalid declarations; split `.footer` and `.footer a` rules; scope the `h1` override; give team/contact their own classes; move WOW init to `js/custom.js`; use `https://` for the footer link.
**Acceptance criteria:** CSS validator shows no errors; page looks the same unless the user approved a change.
**Related files:** `index.html` L35, L80, L120, L160, L175-L177; `css/style.css` L9-L13, L57-L63, L130-L149, L177-L179
