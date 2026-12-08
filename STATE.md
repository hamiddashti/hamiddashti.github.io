# STATE — rolling status
**Last updated:** 2026-12-08 · **Commit:** 46f4533 (site live at 57b1bba; this session's changes are uncommitted until the wrap-up commit) · **Branch:** develop
**Vault note:** `/Users/hamiddashti/ObsidianVault/Projects/Personal/Personal website/index.md`

## Current focus
The rebuilt homepage is live: banner, new About in the user's words, Selected Publications, Research citations linked. Next is the remaining formatting (ROADMAP M3) and real Projects content.

## Next session — start here
1. Run `/catch-up`. Check the site: `curl -s -o /dev/null -w "%{http_code}\n" https://hamiddashti.github.io/` should print 200.
2. Check the Personal website row shows on the vault Dashboard (not yet verified in Obsidian). Then ask the user about the open decisions below. Unused images and the hero summary line are quick.
3. ROADMAP M3 formatting. **Propose, don't apply, any emphasis**: the user chooses bold themselves.
   - the owner's name in publication author lists
   - favicon and link-preview (Open Graph) tags
   - inline `style=` attributes → classes in `css/style.css`
   - remove the unused `.skills-grid` rule
4. Projects: get real content from the user (M3/M4), then put Projects back in the nav.
5. For visual changes, use one experiment folder with its own `index.html` (for example `/new-experiment <slug>`). Never delete experiments; mark them promoted.

## What changed this session
- Site unchanged (still live at 57b1bba). This session set up the project pipeline with the Obsidian vault.
- Vault note created: `Projects/Personal/Personal website/index.md` (path on line 3). Its Dashboard row reads `next_action` and `last_touched`.
- New user-level commands: `~/.claude/commands/wrap-up.md` (updates STATE.md, then the vault note) and `link-project.md`. The repo's own wrap-up now has a "Vault sync" step.
- Vault Log entries use one shape: Main goal, Done, Next step. Outcomes only; detail stays here and in the notebook.
- Earlier sessions' work is in `lab/notebook/2026-10.md`.

## Open decisions (the user's)
- Unused images: `images/banner-earth-animated.svg`, `images/banner-boreal.svg`, `images/profile_resized.jpeg` (3.1 MB). Delete, or keep?
- The hero summary line ("I study how ecosystems respond to…") repeats the first About sentence. Shorten or replace it?
- What goes under Projects.

## Backlog
ROADMAP.md: M3 cleanup and formatting → M4 content accuracy (projects.json, author-list style) → M5 speed and discoverability. M2 still has the README.

## Open threads / caveats
- GitHub Pages: a build takes about 1 minute. A push made while a build is running cancels that build and restarts (about 3.5 minutes once), and the CDN may cache for up to 10 minutes. Wait for the build before pushing again.
- `images/banner-earth.svg` is the user's Inkscape master. Never regenerate it with `scripts/make_banner.py`; splice into it instead.
- The user edits files while I work. Check mtimes and diffs before overwriting anything they may have touched.
- Headless Chrome won't go below about 500 px, so check phone widths in a 390 px iframe. Port 8765 is taken locally. The CV text extraction command is in CLAUDE.md → Environment.

## Where things are
- Live site: https://hamiddashti.github.io. Builds: `curl -s https://api.github.com/repos/hamiddashti/hamiddashti.github.io/actions/runs?per_page=3`.
- Banner experiment and its history: experiments/2026-10-13-banner/NOTES.md
- Notebook: lab/notebook/2026-10.md (entry 2026-10-13)
- Decisions: lab/decisions/README.md · [[0001-file-based-memory-workflow]] · [[0002-branch-policy-develop-main]] · [[0003-remove-legacy-site]]
- Vault: note path on line 3; `~/.claude/commands/wrap-up.md`, `link-project.md`. Vault rules: `/Users/hamiddashti/ObsidianVault/CLAUDE.md`.
- Notebook: lab/notebook/2026-12.md (entry 2026-12-08)
- Live-change log: results/RESULTS.md · Content sources: DATA.md · Fix list: ROADMAP.md

## From vault

