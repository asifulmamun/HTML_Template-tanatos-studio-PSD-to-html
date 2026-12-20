# T-003 Accessibility fixes
**Goal:** Basic WCAG 2.1 AA compliance.
**Context:** No `alt` on any of the 10 `<img>`; form inputs rely on placeholders with no `<label>`; footer `#A5A8AC` on `#3B434C` is 4.2:1; white on `#F7600E` buttons is 3.17:1 (passes only for large text); many scroll animations with no reduced-motion option.
**Steps:** Add meaningful `alt` (empty for decorative); add labels (visually hidden if needed); propose a darker accent/lighter footer text to the user (design change, needs approval); add `@media (prefers-reduced-motion: reduce)` to disable WOW animations.
**Acceptance criteria:** Lighthouse/axe report no missing alt or label; contrast passes or user accepted the current colors.
**Related files:** `index.html`, `css/style.css`
