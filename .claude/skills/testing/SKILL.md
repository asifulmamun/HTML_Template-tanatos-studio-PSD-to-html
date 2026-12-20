---
name: testing
description: Use when checking a change, to know what checks exist and which to suggest.
---
# Testing

- No tests, linters, or CI exist in this repo.
- Available without installs: a tag-balance check of `index.html` with Python's `html.parser` (void tags meta, link, img, br, input, hr).
- Planned (T-007): suggested commands for the user to run (not installed):
  - `npx html-validate index.html`
  - `npx stylelint "css/style.css"` (needs a config)
- Manual check after a change: open the browser console (no errors), scroll to check WOW animations, hover buttons and team images, resize below 990px.
- Report honestly what was and wasn't checked.
