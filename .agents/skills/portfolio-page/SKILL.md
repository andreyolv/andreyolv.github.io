---
name: portfolio-page
description: How to add, rename or remove a project page in this portfolio site. Use whenever creating or changing a page under docs/portfolio/, or when a project does not show up on the published site.
---

# Portfolio page

## Before writing

Read two or three finished pages of the same discipline (for AI:
`docs/portfolio/ai/llmkube.md`, `mcpserver.md`) and follow their shape. Never
invent a new layout.

## Page format

One file per project: `docs/portfolio/<discipline>/<slug>.md`, in English.

```markdown
---
status: active            # active | poc | deprecated | planned
environment: production   # production | non-production | local
kind: project
---

# <Outcome> with <Tool>

## Problem
- Short Title: One or two sentences.

## Solution
- Short Title: What was adopted and why, with trade-offs.

## Skills
- Platform Engineering

## Tools
- Kubernetes

## Related
- [Page title](other-page.md)
```

- Bullets are separated by a blank line.
- `Why This Matters` and `Related` are optional.
- Claim only what the source repository really does; check it first.
- The source repository may be private: do not link it, and leave out company
  names, account identifiers and internal addresses.

## Lists to update

The site does not discover pages by itself. Update all of them:

| File | Change |
|------|--------|
| `docs/portfolio/<discipline>/README.md` | Link to the page, when it has a project list (some are an RFC) |
| `docs/portfolio/README.md` | Link under the discipline heading |
| `docs/portfolio/categories.md` | Count of Markdown files in the discipline folder, its `README.md` included |
| `docs/portfolio/catalog.md` | A table row and the filter counts |

`catalog.md` is committed already generated, so
`scripts/generate_portfolio_catalog.py` does nothing on it. Insert the row and
bump the counts by hand. Do not regenerate the whole table without asking: some
of its titles differ from the page titles and would change.

When removing or renaming a page, apply the same list and search `docs/` for
links to it.

## Publish and verify

Commit and push to `main` (see `AGENTS.md`), watch the deploy workflow, then
open the live page **and each list above**. Browsers keep pages for 10 minutes:
hard reload before concluding that the deploy failed.
