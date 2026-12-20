# T-002 Wire up buttons and the down arrow
**Goal:** Every clickable-looking element does something.
**Context:** "Hire Us" (L35) and "SHOW MORE" (L71) are `<button>`s with no action. The chevron (L39-L41) has `cursor: pointer` on hover but no link. Sections have no ids.
**Steps:** Add ids to sections (e.g. `id="works"`, `id="team"`, `id="contact"`); make "Hire Us" an `<a class="btn ..." href="#contact">`; point the chevron to `#works`; decide what "SHOW MORE" shows (user input).
**Acceptance criteria:** Each button/link reaches its target; no dead controls.
**Related files:** `index.html` L18-L76, L120; `css/style.css` L36-L56
