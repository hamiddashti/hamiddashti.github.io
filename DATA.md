# DATA — content sources and provenance

The site has no datasets. Its data is the content visitors see. This file records where each piece comes from, so that any page can be rebuilt and any claim traced back to a source. Update the row whenever that content changes.

| Content | File in repo | Source of truth | How it's updated | Last changed |
|---|---|---|---|---|
| Publication list | `data/publications.json` | The CV's PUBLICATIONS section (same 26 entries, same order). Exceptions, where the site deliberately differs from the CV (checked against publisher records on 2026-10-13): [4] co-author is Luo, M. (bioRxiv); [13] keeps the full DOI; [18] links the final Biogeosciences paper; [24] is 2012 and its full title ends "Using a Lookup-Table Approach" (Crossref, DOI 10.1109/JSTARS.2012.2186118) | Edited from the CV. `volume` holds the CV's volume and pages; `selected: true` marks the homepage's Selected Publications | 34593ec / 24bb249, 2026-10-13 |
| CV | `files/CV.pdf` | Only the exported PDF is in the repo; the source document is kept elsewhere | Export a PDF, then replace `files/CV.pdf` | Sep 2026 version, 34593ec (2026-10-13). The previous version was 706335e |
| About and Research text | `index.html` | About: the user's own words (2026-10-13), based on their research statements (Berkeley, Chicago E&E and UF versions, Oct 2026). Research: the CV plus the statements ("nearly 400" eddy covariance towers; the statements give $1.2M in funding, the About says "more than $1 million"). Research citations link to DOIs from `publications.json` | Edited by hand; the user picks the bold | 57b1bba, 2026-10-13 |
| Projects | `data/projects.json` | Written in the file | Edited by hand. The page is not in the nav | 067e744, 2026-03-26 |
| Profile photo | `images/headshot-480.jpg` | 480 px square crop of `images/headshot.jpeg`, which the user added on 2026-10-13 (1264×842 px). To regenerate: `sips -c 620 620 --cropOffset 50 370 images/headshot.jpeg --out /tmp/c.jpg && sips -Z 480 -s formatOptions 85 /tmp/c.jpg --out images/headshot-480.jpg` | Replace the crop | 34593ec, 2026-10-13. The old photo `images/profile_resized.jpeg` is unused |
| Homepage banner | `images/banner-earth.svg` | The user's own Inkscape master (static: modern ESM/IAM diagram, sun, satellite with swath). History, and the generator for the earlier versions (`scripts/make_banner.py`), in `experiments/2026-10-13-banner/` | Edit in Inkscape, then copy it to `images/`. Never regenerate it with the script | e8eec02, 2026-10-13 |
| Arctic–Boreal project image | `images/NASA_ABoVE.jpg` | <Image source URL and license> NASA imagery is usually public domain, but confirm the credit line | Replace the file | 2aa9097, 2024-01-19 |
| Dryland project image | `images/satellite-remote-sensing.jpg` | <Image source URL and license> Looks like stock clip-art of a satellite, not a figure from the work | Replace the file | 7f8868a, 2023-11-09 |

## External services and IDs
- **Hosting:** GitHub Pages, from the repo `hamiddashti/hamiddashti.github.io`, deployed from the `main` branch (each push to `main` runs "pages build and deployment").
- **Repo visibility:** public. Making it private (2026-10-13) switched Pages off, because GitHub Free doesn't serve Pages from private repos. After making it public again, the user re-enabled Pages.
- **Analytics:** Google Analytics 4, measurement ID `G-BQZPF62XD4`, in the `<head>` of all four live pages. The dashboard is at analytics.google.com, under the owner's account.
- **Fonts:** Google Fonts, Inter at weights 400, 500, 600 and 700.
- **Linked profiles:** Google Scholar `user=4PNlO6kAAAAJ`, LinkedIn `hamid-dashti-6274a4a4`, GitHub `hamiddashti`.
- **Custom domain:** none (there is no `CNAME` file).
