mvidalgarcia.github.io
===========

My personal [website](https://mvidalgarcia.github.io), built by GitHub Pages with Jekyll.

To publish a thought, add `_posts/YYYY-MM-DD-some-title.md`:

```markdown
---
title: Some title
stage: Draft
---

Text in Markdown. <small class="side">A note in the margin.</small>
```

`stage` is optional free text, such as Just an idea, Draft or Finished. The "now"
sentence on the home page is set in `_config.yml`.

It appears at `/thoughts/some-title/` and in the `/thoughts/` index. Neither is
linked from the home page, and both are `noindex` (see `_config.yml` and
`thoughts.html`).
