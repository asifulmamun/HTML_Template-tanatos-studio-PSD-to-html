---
name: design-system
description: Use when building or changing any visible UI, so it uses only the existing colors, sizes, and components.
---
# Design system

Source of truth: `docs/design-system.md`.

## Steps
1. Colors: accent `#F7600E`, text `#333`/`#444`, white on image backgrounds, footer `#3B434C` with `#A5A8AC` text.
2. Titles: `h1` with the second word in `span.rong`.
3. Buttons: accent `.btn-dwn` (orange) or outline `.btn-smore` (orange on hover); form submit `.submit`.
4. Radius `5px` on form controls; 0.5s hover transitions.
5. Add motion only with the animations skill.

## Don't
- Don't introduce new colors, fonts, or radii without the user's approval.
- Don't copy the global `a:hover` blue (`#0000ff`) into new components.
