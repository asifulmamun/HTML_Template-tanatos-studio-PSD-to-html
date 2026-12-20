---
name: run-local
description: Use when the user wants to view the site locally or you need a URL to check a change.
---
# Run locally

- No env setup, no dependencies.
- Simplest: open `index.html` in a browser.
- Static server (the user runs it, not the agent): `python3 -m http.server 8000` from the repo root, then http://localhost:8000.
- Ask the user for the URL/port they use before referring to one.
