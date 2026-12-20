# T-006 Optimize images
**Goal:** Faster load.
**Context:** `images/` is ~2.4 MB: `contact.png` 959 KB (2000x801), `header-bg.png` 543 KB (1979x862), `w1-3.png` 198-234 KB each (360x360).
**Steps:** Convert photo backgrounds to JPEG/WebP at ~1600px wide; compress PNGs; add `width`/`height` to `<img>`; consider `loading="lazy"` below the fold.
**Acceptance criteria:** Total image weight under ~800 KB with no visible quality loss.
**Related files:** `images/`, `css/style.css` L16, L104
