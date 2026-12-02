# How to add a note

1. In your GitHub repository, click **Add file → Create new file**.
2. In the name box, type `_posts/` followed by the date and a short title, like `_posts/2026-12-03-my-first-idea.md`. Typing the slash puts it in the `_posts` folder (GitHub creates the folder the first time).
3. Paste this at the top, then write underneath it in plain text (Markdown):

```
---
layout: note
title: My first idea
summary: One line that appears on the homepage under the title.
---

Write your thoughts here. A blank line starts a new paragraph.

## A subheading

- bullet points work
- so do **bold** and *italics*, and [links](https://example.com)

> A quote or a big idea, set large.
```

4. Click **Commit changes**. The note appears on your site within a minute or two: the four newest show on the homepage, and every note is on the /notes/ page.

To hide a note, delete its file. To save an unfinished note without publishing it, put it in a `_drafts` folder instead.
