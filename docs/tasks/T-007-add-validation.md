# T-007 Add validation checks
**Goal:** Catch markup, CSS and accessibility errors before changes ship.
**Context:** No tests, linters or CI. Only an ad-hoc tag-balance check has been run.
**Steps:** User installs and runs e.g. `npx html-validate index.html`, `npx stylelint "css/style.css"` (needs config), and an axe/Lighthouse pass. Optionally add a CI workflow.
**Acceptance criteria:** Documented commands in `.claude/skills/testing`; current errors recorded as tasks.
**Related files:** `index.html`, `css/style.css`
