# Website Change Log

This file tracks notable maintenance changes to the personal website source.
Use it for content edits, publishing hygiene, build notes, and follow-up items
that should not be forgotten.

## How To Update This File

Add new entries at the top of the dated log. Keep each entry short, and include:

- what changed
- why it changed
- any verification or follow-up needed

## 2026-12-18

### Publications

- Added a downloadable BibTex citation to each journal paper, teaching case, and working paper. To add a citation, set its `bibtex` key in `_data/publications.yml` and save the corresponding entry in `files/bibtex/<key>.bib`.

### About Me

- Moved education before research interests and grouped the impact award, industry donation, and JAMIA study under Recent News. Checked the compact layout at ten screen widths.

## 2026-12-17

### About Me

- Combined the biography under one heading and tightened homepage spacing. Restored the Alberta collaboration and earlier honors, and added the industry donation for EV charging and battery swapping research. Checked ten screen widths and kept the existing section links.
- Shortened the introduction and grouped research interests, education, and contact details under separate headings. Highlighted the Hospital Authority collaboration and linked the 2026 award to Grants and Awards.

### Publications, grants and awards

- Linked the 2023 College Research Excellence and 2017 Outstanding Reviewer awards to smaller web copies for faster downloads. Both original PDFs remain at their existing paths.
- Linked the 2025 and 2023 teaching awards to smaller 220 dpi web copies. The original 400 dpi PDFs remain at their existing paths.
- Added verified project titles and direct links to the six Hong Kong RGC records. The 2019–2021 Strategic Research Grant still needs a confirmed project title.
- Show only the year for each award and use 0.8rem vertical padding for publications, grants and awards.
- Added PI labels to the four previously unlabeled grants spanning 2016–2021.
- Removed extra paragraph spacing that GitHub Pages added after single dates in Grants and Fellowships and Awards and Honors.

## 2026-12-16

### Publication corrections

- Added the June 2026 JAMIA issue and page range, 33(6), 1112–1120, and corrected Marco Bijvank’s surname in the physician scheduling paper.

### Academic layout

- Used system fonts, navy headings, blue links, and more space between paragraphs. The mobile profile keeps the photo, biography and Follow button together.
- Added a shared publication layout with journal and award labels. Edit the entries in `_data/publications.yml` in display order. The three sections are defined in `_pages/publications.md`.
- Aligned dates, grant roles and honors. Switched the two math pages to SVG equations to avoid web font downloads.
- Checked the four main pages at five viewport widths in Chrome and verified that all 37 generated HTML pages retained their link destinations.

### Page loading

- Kept the original portrait and research figures. The sidebar uses a 360-pixel WebP copy of `images/profile_new.jpg`. Refresh `images/profile-360.webp` when changing the photo.
- Added lossless WebP copies of 15 figures in two research posts and deferred loading the later figures. All 15 copies matched the originals pixel for pixel.
- Replaced common icon fonts with inline SVGs, removed delayed page fades, and used a small menu script on ordinary pages. Set `image_popup: true` on pages that need the theme's image viewer, as in `_pages/awards.md`.
- Removed missing app icon references, used the existing multi-size favicon, and reduced the portrait size on screens narrower than 360 pixels.
- Built with Jekyll 3.10.0 in a temporary environment. The original homepage HTML matched the live site byte for byte. All 41 generated HTML documents retained their text and link targets. Checked navigation, Follow and the awards viewer in Chrome.
- In three cold loads per viewport at 1.6 Mbps, 100 ms latency and 4× CPU slowdown, median Largest Contentful Paint fell from 3.01 s to 0.45 s at 1440 px and from 2.44 s to 0.44 s at 390 px. These are local measurements.

## 2026-06-28

### Performance

- Changed MathJax loading so it only runs on pages with `mathjax: true`, avoiding the MathJax script on the homepage and other non-math pages.
- Added `mathjax: true` to the existing pages that use inline math or LaTeX notation.

### Favicon And App Icons

- Generated the missing Apple touch icons, Android app icons, Microsoft tile icons, and `favicon.ico` from the existing CityU mini logo asset.
- Removed the Safari pinned-tab icon reference because `safari-pinned-tab.svg` is not present.
- Regenerated `favicon.ico` with a transparent background while keeping app icons on opaque white backgrounds.

### Analytics

- Replaced the obsolete Universal Analytics ID `UA-92802615-2` with the GA4 Measurement ID `G-6VPR6BMQ1B`.
- Added a `google-gtag` analytics provider include that loads Google's GA4 `gtag.js` script.
- Disabled Google Analytics by setting `analytics.provider` to `false`; GA4 code and `G-6VPR6BMQ1B` remain in the source for future reactivation.

### Profile And Metadata

- Updated the site description in `_config.yml` to reflect the current academic role, MBA program director role, and research focus.
- Added structured profile links for Google Scholar, ORCID, and the CityUHK staff profile.
- Updated the sidebar bio to include the MBA Program Director role.
- Updated `_data/authors.yml` so posts authored by Zhankun Sun use the current profile image and academic bio.

### Publications And Reading Pages

- Fixed the malformed Google Scholar link on `_pages/publications.md`.
- Resolved duplicate `/reading/` permalinks by moving the emergency department service-time note to `/reading/ed-service-time/`.
- Renamed the EV literature reading page title to better describe its content.

### Broken Link Cleanup

- Fixed case-sensitive image paths in `Research/staffing with pph.md`.
- Fixed case-sensitive image paths in `_posts/2021-03-12-Statistical Significance is dead.md`.
- Removed dead local image references from `reading/routing.md` because the referenced image files were not present.
- Removed dead local PDF links from `_posts/2020-01-01-interesting-papers.md` where the referenced PDF files were not present.

### Publishing Hygiene

- Added `midterm2026/` to the Jekyll exclude list and `.gitignore` so exam materials are not included in future generated site builds.
- Removed `midterm2026` exam files from the current tracked tree. If those files were already pushed to a public repository, Git history may still need to be cleaned separately.
- Added `.DS_Store` to `.gitignore`.

### Navigation

- Reverted the main navigation to the original public menu: `Publications`, `Teaching`, and `Grants`.

### Verification Notes

- Static checks found no duplicate permalinks after the cleanup.
- Static checks found no case-sensitive local-link problems after the cleanup.
- Full Jekyll build was not run because the local Ruby environment is missing Bundler `2.1.4`, which is required by `Gemfile.lock`.

## Follow-Up Ideas

- Install Bundler `2.1.4` or refresh the Ruby/Jekyll setup, then run a full local build.
- Consider setting `future: false` in `_config.yml` if future-dated posts should not be published.
- Confirm GA4 is receiving traffic after the next site deployment.
- Remove tracked `.DS_Store` files from Git history or at least from the current tree.
