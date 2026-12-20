# AGENTS.md

Static single-page practice template "Tanatos Studio", converted from a PSD in 2017 (PSD not in the repo). Open `index.html` in a browser; there is no build, backend, package manager, or test suite.

## Stack
- HTML5 single page: `index.html`
- Bootstrap 3.3.7, jQuery 3.2.1, Font Awesome 4.7.0, animate.css 3.5.2, WOW.js 1.1.3 (all vendored)
- Custom: `css/style.css` (theme); WOW init is inline in `index.html` L175-L177

## Hard rules
1. Never run `git commit` or `git push`. Print a commit message instead (see `.claude/skills/commit`).
2. Never start servers or background processes. The user runs them; ask for the URL/port.
3. Never install packages. Give the exact command; the user runs it.
4. Allowed: read-only checks (HTML/CSS validation, link checks) the user has installed.
5. Do not change UI, styling, or markup unless the user asks. Record bugs as tasks in `docs/tasks/`.
6. Do not edit vendored files (`*.min.*`, `animate.css`, `wow.js`, `fonts/`). Upgrades are separate tasks.
7. Keep CSS order bootstrap → font-awesome → animate → style, and JS order jquery → bootstrap → wow → WOW init.
8. Ground every claim in real files; cite paths.

## Key commands
- Run locally: open `index.html`, or the user runs a static server (e.g. `python3 -m http.server 8000`).
- Tests / lint: none set up. See `docs/tasks/T-007-add-validation.md`.

## Docs
- [docs/index.md](docs/index.md) - map of all docs
- [docs/project-analysis.md](docs/project-analysis.md) - problems and security risks
- [docs/architecture.md](docs/architecture.md) - files, load order, sections, scripts
- [docs/design-system.md](docs/design-system.md) - colors, type, components, motion

## Skills (`.claude/skills/`)
- `project-safety` - hard rules and pre-change checklist
- `frontend` - markup and CSS conventions
- `design-system` - build UI from existing tokens and components
- `animations` - WOW.js / animate.css usage
- `contact-form` - the "Say Hellow" form and its known issues
- `run-local` - how the user runs the site
- `testing` - checks available and planned
- `task-log-manage` - tasks and logs rules
- `commit` - write a commit message, never commit

## Tracking
- Tasks: [docs/tasks/index.md](docs/tasks/index.md)
- Logs: [docs/log/index.md](docs/log/index.md)
