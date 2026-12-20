---
name: contact-form
description: Use when changing the "Say Hellow" contact form, its fields, styling or submission.
---
# Contact form

- Markup: `index.html` L120-L149 (`section.work.contact`), form at L130-L145. Styles: `css/style.css` L102-L143 (`.contact`, `.sh`, `.text`, `.textarea`, `.submit`).
- Current state (T-001): no `action`/`method`; a "Password" field with invalid `type="Yor Password"` (shows plain text); textarea without `name`; submit `name=""`.
- Fields use `input.text` / `textarea.textarea` inside `.col-md-6` / `.col-md-12`; submit is `input.submit` left-aligned (centered ≤990px).

## Do
- Give every field a `name` and a `<label>`; use `type="email"` for email.
- Use `method="post"` and an endpoint the user chooses.

## Don't
- Don't collect passwords or other credentials here.
- Don't invent a submission endpoint or add a backend; ask the user.
