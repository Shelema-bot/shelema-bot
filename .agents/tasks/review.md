# Portfolio upgrade — Part A README + Part B portfolio website

Both the GitHub profile README and the portfolio website have been updated against the full spec. The README now has a navbar, search chips, a 2-column project grid, auto-update markers, and a footer. The portfolio gains a SearchModal, projects data file, search keyboard shortcuts, updated Footer, and full SEO tags. The GitHub Action handles daily repo updates using only `GITHUB_TOKEN`.

**Watch for:** `assets/profile.jpg` is present but `microlink.io` screenshots are unreliable third-party embeds (confirmed). Three projects still have `repoUrl` falling back to `https://github.com/Shelema-bot` root rather than a real repo path (confirmed). The og:image points to an SVG, which some social crawlers reject in favour of JPEG (confirmed).

**Verdict**: APPROVED

---

## High-level view

The README's navbar badge row uses `<a id="...">` anchors placed immediately above each heading, so emoji in heading text cannot break the target slugs. The six NAVBAR badge hrefs — `#about`, `#skills`, `#projects`, `#stats`, `#contact` — each resolve to a named anchor, not to a GitHub-generated heading slug, which is correct.

The two auto-update markers (`<!-- REPOS:START --> ... <!-- REPOS:END -->` and `<!-- LAST_UPDATED:START --> ... <!-- LAST_UPDATED:END -->`) are present and correctly formed. The GitHub Action's regex targets them exactly, writes a markdown table of the 6 most recently updated public repos, and commits with `[skip ci]` to avoid a feedback loop. No secrets beyond `GITHUB_TOKEN` are used.

The projects section is a 2-column HTML `<table>` with one project per `<td>`. Each cell contains a `microlink.io` auto-screenshot, tech badges, and Live/Repo buttons. The screenshot mechanism is a third-party CDN call that can fail silently — if a project repo is private or has no preview, the image will 404.

The portfolio's SearchModal is wired into `App.jsx` via `isSearchOpen` state, opened from the Navbar's search button and by `Ctrl+K` / `/` global shortcuts. The search runs a token+substring match over `searchableItems` from `src/data/projects.js`, which covers all four main projects plus two additional projects (TaskFlow, Chapa Microservice) and five page sections. URL sync via `window.history.replaceState` lets the README's `/?q=react` badge links open the modal pre-filled.

The Footer now includes Bedo Academy, the correct Vercel URL, and a "Built with" line. `index.html` has canonical, full Open Graph, and Twitter card tags. `public/robots.txt` and `public/sitemap.xml` are created.

---

<details>
<summary>Issues (4)</summary>

1. **microlink.io screenshot reliability** — `api.microlink.io` is a third-party CDN; screenshots for private repos or repos without deployments will return 404 or broken images in the README project grid. Replace with committed local screenshots (`assets/bedo_academy_preview.jpg`, `assets/birr_recognition_preview.jpg`) once available, or accept the dependency.

2. **Placeholder repo URLs in projects.js** — Bedo Academy, Birr Recognition, TaskFlow, and Chapa Microservice all have `repoUrl: "https://github.com/Shelema-bot"` (the account root). Search results show a GitHub icon that navigates to the account page, not a repo. Update each entry to the real repo path once those repos are created/public.

3. **og:image is SVG, not JPEG** — `og:image` and `twitter:image` point to `og-image.svg`. LinkedIn and some Twitter/X crawlers require a raster image (JPEG or PNG) for the social preview card to render. Replace with a 1200×630 JPEG at `public/og-image.jpg` and update both meta tags.

4. **GitHub Action requires write permission** — the workflow commits back to the repo. By default, Actions have read-only permissions on new repos. Without enabling "Read and write permissions" in repo Settings → Actions → General, the commit step will fail with a 403. This is a manual step not automatable from the workspace.

</details>

---

<details>
<summary>Details</summary>

## Auto-update markers and GitHub Action

Both marker pairs are present in the README and are well-formed (no stray content between start/end tags that could break the regex). The Action's `.replace()` regex is non-greedy (`[\s\S]*?`) and will correctly collapse multiple previous runs. The Action uses `actions/github-script@v7` with the implicit `github` context — no PAT is created or needed. The cron schedule is `0 0 * * *` (midnight UTC daily) with `workflow_dispatch` for manual runs.

One behavioural note: the action also triggers on `push` to `main`. Each push will re-fetch and re-commit the repo list. If the commit itself triggers the push event again, `[skip ci]` in the commit message suppresses that loop on most CI systems, but GitHub Actions specifically checks for commits made by the `github-actions[bot]` user and skips workflow triggers from them by default — the `[skip ci]` message is belt-and-suspenders.

## Project screenshot reliability (confirmed gap)

All four README project screenshots use `api.microlink.io` with `?screenshot=true`. For the two AI projects (Birr Recognition, Smart Bot), the target URL is the GitHub repo page itself — not a live deployment. GitHub repo pages load JavaScript and can hit microlink's screenshot timeout, producing a broken or placeholder image. The Bedo Academy screenshot targets a real Vercel deployment and is likely to render, but it is still a third-party dependency with no fallback. Local `assets/` files committed to the repo would be fully reliable.

## SearchModal wiring

`App.jsx` maintains `isSearchOpen` state and renders `<SearchModal isOpen={isSearchOpen} onClose={...} />`. The Navbar receives `onSearchOpen` as a prop and fires it both from the button click and from the `useEffect` keyboard listener (`Ctrl+K`, `/`). The SearchModal itself also registers `keydown` for `Escape` and arrow navigation. There is no double-listener conflict: the Navbar registers the _open_ shortcut, the Modal registers the _navigation + close_ shortcuts, and the Modal's `keydown` handler guards on `isOpen` before acting.

## SEO completeness

`index.html` now has: canonical link, og:type/url/title/description/image/image dimensions/locale/site_name, twitter:card/title/description/image. The only missing Twitter tag is `twitter:site` — the CHANGELOG notes this was intentionally omitted because there is no verified @ShelemaAgeri Twitter/X account. That is the correct call; a wrong handle is worse than no handle.

The `og:image` pointing to an SVG is a confirmed gap. The file exists at `public/og-image.svg` and will be served by Vercel, but raster-only crawlers (LinkedIn, some Twitter surfaces) will not use it for the preview card.

## Placeholder repo URLs in projects.js (confirmed gap)

`projects.js` lists `repoUrl: "https://github.com/Shelema-bot"` for Bedo Academy, Birr Recognition, TaskFlow, and Chapa Microservice. The SearchModal renders a GitHub icon button for each of these that navigates to the account root. This is misleading for a reviewer who clicks through expecting a repo. The entry for Tech Electronics (`/tech-electronics-ecommerce`) and Shelema Smart Bot (`/shelema-smart-bot`) have real repo URLs.


</details>

---

## File map

<details>
<summary>Files changed</summary>

| File | What changed |
|---|---|
| `README.md` | Navbar badge row, `<a id>` anchors, back-to-top links, search chips section, 2-column project table with microlink screenshots, `<!-- REPOS:START/END -->` and `<!-- LAST_UPDATED:START/END -->` markers, structured footer |
| `.github/workflows/update-repos.yml` | New — daily cron action fetching 6 latest public repos and updating README markers using `GITHUB_TOKEN` |
| `CHANGELOG.md` | New — documents all Part A and Part B changes and manual steps |
| `portfolio/src/Components/SearchModal/SearchModal.jsx` | New — command-palette modal with token+substring search, keyboard nav, URL sync, filter chips |
| `portfolio/src/Components/SearchModal/SearchModal.css` | New — glassmorphism dialog styles using app CSS variables |
| `portfolio/src/data/projects.js` | New — all projects and searchable page sections as a typed data array |
| `portfolio/src/App.jsx` | Added `isSearchOpen` state, `<SearchModal>` render, skip-to-content link, `<main id="main-content">` |
| `portfolio/src/Components/Navbar/Navbar.jsx` | Added `onSearchOpen` prop, search button, `Ctrl+K` / `/` keyboard shortcuts |
| `portfolio/src/Components/Footer/Footer.jsx` | Corrected portfolio URL, added Bedo Academy link, added "Built with" line |
| `portfolio/index.html` | Full SEO: canonical, og:url/image/locale/site_name, twitter:card/image |
| `portfolio/public/robots.txt` | New — allows all bots, references sitemap |
| `portfolio/public/sitemap.xml` | New — single URL entry for Vercel live domain |
| `portfolio/public/og-image.svg` | New — 1200×630 branded social preview card (SVG) |

Full diff: `git diff main` from workspace root.

</details>
