# T-001 Fix the contact form
**Goal:** A contact form that collects only what it needs and submits somewhere safe.
**Context:** `<form>` has no `action`/`method` (GET to the same page). The second field asks for a "Password" with invalid `type="Yor Password"`, so it shows in plain text and would land in the URL query string. Textarea has no `name`; submit has `name=""`.
**Steps:** Decide with the user what the form is for (likely contact: name/email/message). Remove the password field or change it to a name field; set `type="email"` on the email input; add `name="message"` to the textarea; add `method="post"` and an `action` (mail service chosen by the user); add labels (T-003).
**Acceptance criteria:** No password field or no credentials in the URL; all fields have `name`; form posts to the chosen endpoint.
**Related files:** `index.html` L130-L145, `css/style.css` L117-L143
