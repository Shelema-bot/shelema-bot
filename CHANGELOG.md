# CHANGELOG

## Part A: GitHub README
- Added navbar badge row (About, Skills, Projects, Stats, Contact, Portfolio)
- Added `<a id="..."></a>` anchors for reliable in-page navigation
- Added Back-to-top links after each major section
- Added Search My Work section with topic filter chips
- Converted project sections to 2-column HTML table grid with microlink screenshots
- Added `<!-- REPOS:START -->` / `<!-- REPOS:END -->` markers for auto-updating repos
- Added `<!-- LAST_UPDATED:START -->` / `<!-- LAST_UPDATED:END -->` markers
- Updated footer with structured social buttons and back-to-top link
- Added alt text to all images

## Part A: GitHub Action
File: `.github/workflows/update-repos.yml`
- Runs daily (cron `0 0 * * *`) and on manual dispatch
- Fetches 6 most recently updated public repos from Shelema-bot account
- Rewrites `<!-- REPOS:START --> ... <!-- REPOS:END -->` block with a markdown table
- Updates `<!-- LAST_UPDATED:START --> ... <!-- LAST_UPDATED:END -->` with current timestamp
- Commits with message "chore: update latest repositories [skip ci]"
- Uses only `GITHUB_TOKEN` (built-in, no secrets needed)

### How to enable the Action
1. Push these files to the `Shelema-bot/Shelema-bot` repo (the profile README repo)
2. Go to repo Settings → Actions → General → set "Workflow permissions" to **Read and write permissions**
3. The action runs automatically on every push to `main` and daily at midnight UTC. The `<!-- REPOS:START -->` block is seeded with a placeholder message so the section is never blank; the action replaces it with real data on first run.

---

## Part B: Portfolio Website

### New files created
| File | Purpose |
|---|---|
| `src/data/projects.js` | Single source of truth for all project data (title, description, tags, tech, category, links, screenshot). Used by SearchModal. |
| `src/Components/SearchModal/SearchModal.jsx` | Command-palette search modal — fuzzy search over projects + sections + skills. |
| `src/Components/SearchModal/SearchModal.css` | Styles for the search modal — glassmorphism, keyboard nav highlight, filter chips. |

### Modified files
| File | What changed |
|---|---|
| `src/App.jsx` | Added `isSearchOpen` state; wired `<SearchModal>` component; added `<a href="#main-content" class="skip-to-content">` for accessibility; wrapped `<main id="main-content">` for skip link target. |
| `src/Components/Navbar/Navbar.jsx` | Added `onSearchOpen` prop; added search icon button in top controls bar; added `useEffect` for `Ctrl+K` and `/` global keyboard shortcuts to open search. |
| `src/Components/Navbar/Navbar.css` | Added `.navbar-search-btn` styles for the search button (responsive label + keyboard shortcut badge). |
| `src/Components/Footer/Footer.jsx` | Updated portfolio URL from `shelema-bot.github.io` to `shelema-ageri-portfolio-versio-1.vercel.app`; added Bedo Academy link; added "Built with React 19 · Vite · Framer Motion · Vercel" line. |
| `src/Components/Footer/Footer.css` | Added `.footer-built-with` styles; fixed mobile footer-bottom flex layout. |
| `src/index.css` | Added `.skip-to-content` utility (screen-reader / keyboard shortcut skip nav). |
| `index.html` | Full SEO upgrade: canonical, og:url, og:image, og:locale, og:site_name, twitter:card, twitter:image; updated title and description. `twitter:site` tag intentionally omitted — no verified @ShelemaAgeri Twitter/X account exists. |
| `public/robots.txt` | Created — allows all bots, references sitemap. |
| `public/sitemap.xml` | Created — single URL entry for the Vercel live domain. |

### SearchModal features
- Opens with **Ctrl+K** or **/** keyboard shortcut (skips "/" when focus is inside an input)
- Closes on **Esc** or backdrop click
- **Token + substring search** over all projects, page sections, and skill entries — every word in the query must appear in the item's title, description, or tags. This covers common partial-word and multi-token queries. It does not handle character transpositions (e.g. `recat` will not match `react`). Fuse.js was not installed; the custom matcher is sufficient for this 10-item dataset and avoids an extra dependency.
- **300 ms debounce** on input
- **URL sync**: updates `?q=searchterm` in the URL without page reload; reads `?q=` on open (so README badge links like `/?q=react` work)
- **Category/type filter chips**: All · Projects · Web · AI · EdTech · Pages
- **Keyboard navigation**: ↑ ↓ arrows move selection, Enter follows the highlighted result link
- **Match highlighting**: matched text shown in primary-color highlight mark
- Result count, type badges, tag pills, Live and Repo quick-action buttons per result
- "No results" empty state with the searched query shown
- Inherits all 5 app themes via CSS variables — no extra theme code needed

### Section IDs confirmed present
All page sections already had the correct `id` attributes:
`home`, `about`, `skills`, `projects`, `services`, `experience`, `contact`

---

## Manual Steps Required

- [x] **og:image / Twitter image**: a branded SVG social preview card (`public/og-image.svg`, 1200×630) has been committed. The og:image and twitter:image tags now point to this file. If you later want a pixel-perfect raster version, replace it with a 1200×630 JPEG at `public/og-image.jpg` and update the two `og:image` / `twitter:image` tags in `index.html` accordingly.
- [ ] **Bedo Academy screenshot**: capture a screenshot of `https://bedo-academy-7unk.vercel.app/` and save it as `src/assets/bedo_academy_preview.jpg` if you want it used in the search results or projects data.
- [ ] **Ethiopian Birr Recognition screenshot**: add as `src/assets/birr_recognition_preview.jpg` if you have one. The README project card for this project now links to `https://github.com/Shelema-bot/ethiopian-birr-recognition` — update this URL once the repo is public with its real name.
- [ ] **Contact email audit**: the footer currently uses `shelemaagari@gmail.com` (the real one found in the existing Footer component). No change needed unless you want a different address.
- [ ] **Enable Actions write permissions** in the `Shelema-bot/Shelema-bot` repo settings (Settings → Actions → General → Workflow permissions → Read and write).
- [ ] **Deploy**: push the portfolio changes to GitHub; Vercel will auto-deploy.
