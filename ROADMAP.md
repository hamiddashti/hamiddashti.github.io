# ROADMAP

**Goal:** a simple, professional academic site for other academics. Within one screen a visitor should grasp what Hamid works on, and reach the main papers, the CV and the projects in one click. Keep the current design and improve it step by step; the user picks emphasis themselves. Tick items here and log the work in the notebook.

## M0 — Workflow setup ✔ (2026-10-13)
File-based memory, plus `_config.yml` keeping the notes off the site: [[0001-file-based-memory-workflow]]. Branch policy: [[0002-branch-policy-develop-main]].

## M1 — Site back online ✔ (2026-10-13)
- [x] Repo made public again and Pages re-enabled. Builds run from `main`.

## M1b — Text from the Sep 2026 CV ✔ (2026-10-13, live in 24bb249)
- [x] `index.html`: title, tags, About, Research.
- [x] `data/publications.json`: Annual Review published, two titles corrected, bioRxiv preprint, `volume` field. Two records corrected from publisher data.
- [x] `publications.html`: shows volume and pages; filters are All / Published / Preprints. Footer email is UChicago on all pages.

## M2 — Clean up
- [x] Legacy site, `tmp.jpg` and `Resume.pdf` removed; `.DS_Store` untracked: [[0003-remove-legacy-site]].
- [ ] `README.md` is two lines. Say what the repo is and how to preview it.
- [ ] Unused images: `images/banner-earth-animated.svg`, `images/banner-boreal.svg`, `images/profile_resized.jpeg` (3.1 MB). Delete or keep? (the user's call)

## M3 — Clean up and format the current design (the user's priority)
- [x] Headshot photo (`images/headshot-480.jpg`, 42 KB).
- [x] Skills replaced by Selected Publications (`"selected": true` records), with card markup shared in `js/pubs.js`.
- [x] No "Published" label; only non-published entries get a badge.
- [x] Banner: forested ridges, a modern ESM/IAM diagram and a satellite with its swath. It's the user's Inkscape master, `images/banner-earth.svg`; history is in `experiments/2026-10-13-banner/`. Maroon accent, and the photo overlaps the banner.
- [x] About rewritten in the user's words, with the user's own bold choices. Research citations link to their papers. No em dashes on the site.
- [ ] The hero summary line under the name repeats the first About sentence. Shorten or replace it.
- [ ] Publications: the owner's name in author lists. Propose it to the user (it's emphasis). Filtered lists shouldn't renumber (`publications.html`, `pubCardHtml(p, i + 1)`).
- [ ] Page description, link-preview (Open Graph) tags and a favicon.
- [ ] Inline `style=` attributes → classes in `css/style.css`. Remove the unused `.skills-grid` rule.
- [ ] Projects: real content from the user, then put Projects back in the nav.
- [ ] Shared head, nav and footer: copied into each page, or Jekyll `_includes`. Needs a decision record.

## M4 — Content accuracy (website only; take the CV as given)
- [x] Publication records match the CV, apart from the corrections from publisher data listed in DATA.md.
- [ ] The author-list style is mixed: some lists use "&" before the last author, some use "et al.".
- [ ] `data/projects.json`:
  - "Interactive Map: Example" is a placeholder card.
  - The dryland card's paper link is empty, though the paper is 10.3390/rs11182141.
  - The "GitHub" buttons point to the profile, not to repos.
- [ ] Project image `images/satellite-remote-sensing.jpg` looks like stock clip-art, and its source and license are unknown.

## M5 — Speed and discoverability
- [ ] The publication lists appear only after JavaScript runs, so crawlers that don't run JS see none. Option: render them into the HTML (Jekyll or a small script).
- [ ] `target="_blank"` links: the Research citations have `rel="noopener"`; the social buttons and the publication cards don't yet.
- [ ] There is no `404.html`.
