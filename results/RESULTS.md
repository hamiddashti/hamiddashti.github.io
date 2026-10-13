# RESULTS — changes that went live

Each row is a change that reached the live site, meaning a commit on `main` that visitors can see.
- **Producer:** the files or script that made the change.
- **Artifact path:** the live URL path.

Add the row during `/wrap-up` after the push. `provenance-check` verifies the rows.

| Date | Result | Git SHA | Producer | Artifact path | Notebook |
|---|---|---|---|---|---|
| 2026-10-13 | First publish of the rebuilt homepage: text from Sep 2026 CV, headshot, banner (satellite + ESM/IAM diagram), maroon palette, Selected Publications, no "Published" labels; legacy site removed | 24bb249 (includes 34593ec) | index.html, publications.html, cv.html, projects.html, css/style.css, js/pubs.js, data/publications.json, images/banner-earth.svg, images/headshot-480.jpg, files/CV.pdf | /, /publications.html, /cv.html | lab/notebook/2026-10.md, entry 2026-10-13 |
| 2026-10-13 | Animated banner live for a while (the user's banner-earth-animated.svg); banner experiment restored and committed | 8d4eb0e | images/banner-earth-animated.svg, css/style.css, experiments/2026-10-13-banner/ | / | lab/notebook/2026-10.md, entry 2026-10-13 |
| 2026-10-13 | The user's final static banner: modern ESM/IAM diagram, sun, satellite and swath; 54% crop | e8eec02 | images/banner-earth.svg, css/style.css | / | lab/notebook/2026-10.md, entry 2026-10-13 |
| 2026-10-13 | About rewritten in the user's words (from their research statements); "nearly 400" towers in Research | 7bba9be | index.html | / | lab/notebook/2026-10.md, entry 2026-10-13 |
| 2026-10-13 | About polish (bold phrases, "multidisciplinary" removed, Arizona sentence); Research citations link to their DOIs; no em dashes on the site | 2c58152 | index.html, data/projects.json, css/style.css | /, /projects.html | lab/notebook/2026-10.md, entry 2026-10-13 |
| 2026-10-13 | The user's own bold choices in About (final: "terrestrial ecosystems respond to environmental change", "vegetation is the glue") | 57b1bba (after 236d59e and 7a611ec) | index.html | / | lab/notebook/2026-10.md, entry 2026-10-13 |
