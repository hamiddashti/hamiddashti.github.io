# 0003 — Remove the legacy site from the repo
**Date:** 2026-10-13 · **Status:** active

## Context
After the March 2026 rebuild, the pre-2026 site was still in the repo in two places:
- `_backup/`, which was not published.
- `pages/` and `styles/`, which were still published, so `/pages/projects.html` and the others returned 200 and could still appear in search results.

`images/tmp.jpg` and `files/Resume.pdf` were used only by those old pages. The user asked to "remove old unused files".

## Decision
Delete `_backup/`, `pages/`, `styles/`, `images/tmp.jpg` and `files/Resume.pdf`, and stop tracking `.DS_Store` (commit 34593ec, live from 24bb249).

## Alternatives considered
- **Keep the files but exclude them in `_config.yml`.** That stops publishing them but keeps duplicate copies in the repo that nobody uses.
- **Keep everything.** The stale pages would stay public.

## Consequences
- The old URLs (`/pages/*.html`, `/styles/*`, `/files/Resume.pdf`) now return 404, so any outside links to them break.
- Everything is recoverable from git history at 96155d0 (e.g. `git show 96155d0:pages/projects.html`).
