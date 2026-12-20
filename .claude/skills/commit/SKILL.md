---
name: commit
description: Use when the user asks for a commit or a session ends with changes; produce the message only, never run git commit.
---
# Commit message

Never run `git commit` or `git push`. Print:

```
<type>: <short title>     (feat|fix|docs|chore|refactor|test)

- Target: <what this change aims for>
- Done: <list of what was done>
- Stuck: <incomplete/blocked and why, or "none">
- Tests: <what was run and the result>
```
