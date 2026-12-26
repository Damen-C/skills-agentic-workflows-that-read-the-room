---
name: update-github-info
description: Refresh GitHub Info with useful updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page current with concise, practical, source-backed guidance for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    draft: false
    allowed-files:
      - site/content/github-info.md
    max-patch-files: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select recent, verifiable updates from those sources that are useful to developers
and relevant to the page's existing themes. Treat Awesome Copilot workflows as
an additional source alongside the GitHub Blog and Changelog. Keep summaries
concise and practical, preserve the page's editorial angle and structure, and
link every new factual update to its source. Do not repeat existing information,
invent details, or change unrelated content.

Edit only `site/content/github-info.md`. If the sources are unavailable or do
not provide enough evidence, do not guess; report the run as incomplete. If
there is no meaningful update to make, call `noop` with a brief reason.

When the page has a meaningful change, use the configured `create-pull-request`
safe output to open a pull request for Mona to review. Summarize the changes and
their source links in the PR body, ask Mona to review it before publication,
and do not merge it.
