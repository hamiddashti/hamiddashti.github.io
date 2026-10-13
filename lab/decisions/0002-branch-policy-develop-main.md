# 0002 — Branch policy: work on develop, publish from main
**Date:** 2026-10-13 · **Status:** active

## Context
GitHub Pages publishes this site from `main`, so every push to `main` goes live within about a minute. Until today all work happened directly on `main`.

## Decision
- Work happens on `develop`. To publish, fast-forward `main` to `develop` and push both: `git checkout main && git merge --ff-only develop && git push origin main develop && git checkout develop`.
- Push to `main` only when the user explicitly asks in that conversation. The user chose this policy on 2026-10-13 ("i agree with develop"), and from then on asked to "commit and push" whenever they wanted a change live.

## Alternatives considered
- **`main` only.** Simpler, but every commit is live immediately, with no backup point and no room for half-done work.
- **A pull-request flow.** Too heavy for a one-person site.

## Consequences
- `develop` can hold unpublished work. Committing there is safe and makes a backup.
- Pushing again while a Pages build is running cancels that build and restarts it, which took about 3.5 minutes once instead of 1. Wait for a build to finish before pushing again.
