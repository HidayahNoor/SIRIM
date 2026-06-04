# SIRIM — Live Mockup

Static HTML/CSS/JS site built from the Figma homepage design, with five
separate About sub-pages connected by a left sidebar. Ready for GitHub Pages.

## Pages
| File | Purpose |
|------|---------|
| `index.html` | **Homepage** — Figma design made interactive (hover dropdowns, scroll reveals, animated stats). |
| `about.html` | **About SIRIM** — introduction + stats + cards linking to deeper pages. |
| `vision-mission.html` | **Vision & Mission** — vision, three mission pillars, Role / Functions / Duties. |
| `team.html` | **Our Team** — Board of Directors (featured Chairman) + Management Committee. |
| `history.html` | **Our History** — timeline of milestones from 1964 to today. |
| `values.html` | **Values** — six core values explained. |

## Navigation
- The main nav's **About** menu is now a dropdown listing all 5 sub-pages.
- Every inner About page has a **sticky left sidebar** for fast switching between
  the 5 sub-pages, with the current page highlighted with a gold accent.
- On mobile, the sidebar collapses into a horizontal scrollable pill bar at the top.

## Assets in use
- `assets/img/hero-engineers.jpg` — your provided hero image (the two engineers).
- `assets/img/sirim-logo.png` — your provided SIRIM logo.
- Icons: [Tabler Icons](https://tabler.io/icons) as inline SVG. No emoji.

## Replacing the placeholder photos
Industry cards on the homepage and team headshots on the Team page show
clean gradient placeholders. To add real photos, drop image files in
`assets/img/` and edit the relevant `<img src="...">` (or the inline
`style="background:..."` on industry tiles).

## Deploying to GitHub Pages (or updating an existing repo)
**Fresh repo:**
1. github.com → New repository → name it (e.g. `sirim`) → Public → **don't** add a README.
2. On the empty repo page: **Add file → Upload files**, drag in everything from this folder.
3. **Settings → Pages → Source: Deploy from a branch → main → /(root) → Save**.
4. Live in about a minute at `https://<your-username>.github.io/<repo>/`.

**Updating an existing repo (overwrite the old files):**
1. Repo page → **Add file → Upload files**.
2. Drag in the new files (`index.html`, `about.html`, `vision-mission.html`,
   `team.html`, `history.html`, `values.html`, the `assets` folder, this README).
3. Files with matching names get overwritten automatically — commit and wait ~1 min.

## Editing later
- Quick text/colour change: click any file on GitHub → pencil icon → edit → commit.
- Larger edits: press **`.`** on your repo page to open github.dev (full VS Code in browser).
- Hard-refresh your live URL (Cmd/Ctrl + Shift + R) if a change doesn't appear right away.

No frameworks, no dependencies — every page is plain HTML linking to one shared CSS + JS file.
