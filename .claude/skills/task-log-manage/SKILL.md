---
name: task-log-manage
description: Use when creating, updating, or closing a task, or when logging a work session.
---
# Tasks and logs

## Tasks
- Index: `docs/tasks/index.md` (table: ID, title, status, priority, link).
- One file per task: `docs/tasks/T-XXX-slug.md` with Goal, Context, Steps, Acceptance criteria, Related files.
- Status values: `todo`, `doing`, `done`. IDs increase; never reuse.

## Logs
- Index: `docs/log/index.md` (table: date, title, link).
- One file per session: `docs/log/YYYY-MM-DD-slug.md` with What was done, Files changed, Result, Open issues.

## Archive
- When an index has over 20 `done` entries, move the oldest files to `docs/tasks/archive/` or `docs/log/archive/` and list them in that folder's `index.md`; link the archive from the main index.
