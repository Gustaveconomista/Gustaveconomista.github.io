# Project status

Academic website (Jekyll on GitHub Pages): https://gustaveconomista.github.io/

## How to update the site

- Home (bio, links, education): `index.md`
- CV: `cv.md`
- Research: `research.md` (images in `assets/img/research/`)
- Teaching: `teaching.md`
- Layout, menu and styles: `_layouts/default.html`, `_data/navigation.yml`, `assets/css/style.css`
- `README.md` and `STATUS.md` are not published on the site.
- To publish: commit and push to `main` (GitHub Desktop), then wait for the Pages build.

## Recent sessions

- 2026-12-15: switched both Working Paper links (`research.md` and `README.md`) from Google Drive to Dropbox shared links, so overwriting the PDF in Dropbox (same file name/location) updates the site automatically. Updated the Voting for Managers abstract to the Dec 15, 2026 version (12.8 million students; new turnover/replacement sentences). Minimum-wage abstract unchanged (July 2024 version). Committed and pushed to `main` (f2ff0d9). Commit failed at first (no git author set; OneDrive blocked writes to `.git/logs`), so saved `user.name`/`user.email` (GitHub noreply) and `windows.appendAtomically=false` in this repo's `.git/config`.
- 2026-12-02: Gustavo edited `README.md` in the browser ("visiting Columbia" -> "visiting Columbia University"), which does not appear on the site. Pulled that commit and made the same change in the Home bio (`index.md`). Committed and pushed to `main` (57a5a20). Then updated `README.md` Bio/Contact to match `index.md` (research sentence; LinkedIn / GitHub on one line); committed and pushed to `main`.
- 2026-11-30: replaced the research-interests sentence in the Home bio (`index.md`) with "My research uses applied microeconometric methods and causal inference to study questions in political economy and public policy." Removed the sample-construction tables from both Working Papers in `research.md` (at Gustavo's request). Committed and pushed to `main` (d958fd0).
- 2026-11-24: added abstract, two result figures, treatment/control table and sample-construction table to both Working Papers. Created this file and excluded it from the site. Committed and pushed to `main`; page not previewed locally.
- 2026-11-10: copied README changes to `research.md` (new "Voting for Managers" link; removed two Working Project links).
- Earlier: restructured the site into Home, CV, Research and Teaching pages with a top menu; updated content and fixed bold links on Home.

## Next steps

- Check that the result figures on the Research page still match the current PDFs.
- Edit site text in `index.md` / `research.md`, not `README.md`. README Bio/Contact now match `index.md`; its Teaching/Research sections are not kept in sync with the site pages.
- Check the published Research page (images, tables, phone layout).
- Decide whether to add abstracts and figures for the Working Projects.
