# Personal website – Sajjad Rahmani Dabbagh

Academic/professional website, a companion to the CV.
Live URL: https://sajjadrahmanidabbagh.github.io

## Decisions (do not change without asking)

- **Hosting:** GitHub Pages, deployed by GitHub Actions (`.github/workflows/deploy.yml`, official `withastro/action`). Deploys on push to `master`. The repo needs one setting: Settings → Pages → Source: "GitHub Actions".
- **Framework:** Astro 7 (static output). Node 22 (≥ 22.23.4). Keep dependencies minimal; no heavy UI frameworks unless approved.
- **Structure:** multi-page site (no single scrolling page).
- **Visual style:** modern, plus some minimal elements: generous whitespace, large images, light/dark mode (dark by default, with a toggle in the header; the choice is saved).
- **Animations:** subtle only.
  - fade/slide-in on scroll: add `data-reveal` to any element
  - page transitions via Astro View Transitions (`<ClientRouter />`)
  - expandable boxes that open and close smoothly (projects, papers, talks)
  - hover effects
  - everything respects `prefers-reduced-motion`
  - no heavy animation libraries without asking
- **Videos:** large videos are embedded from YouTube with the lazy `src/components/YouTube.astro` (set `youtubeId` in a project's frontmatter). Small videos (< ~30 MB, ideally < 10 MB) may go in `public/videos/`. Never commit a file > 50 MB.
- **Images:** go in `src/assets/images/` and are optimized by `astro:assets`. Always give alt text.
- **Quality:** must look good on mobile, be fast, and be accessible.
- **Contact info:** email is shown. Phone number is NOT published.
- **CV PDF:** not published until the owner confirms. To publish it, add `public/cv.pdf` and set `showPdf = true` in `src/pages/about.astro`.
- **Links:** links on About & CV and Contact open in a new tab. Projects, papers and talks expand in place (no separate pages).

## Content architecture: which file to edit

All personal content lives in `src/data/` and `src/content/`. Layouts and components (`src/layouts/`, `src/components/`, `src/pages/`) contain no personal content. Schemas are in `src/content.config.ts`.

| Update | File |
|---|---|
| Name, title, tagline, intro, summary, email, links (GitHub/LinkedIn/Scholar), photos, interests | `src/data/profile.yml` |
| Education (one file each, own page at `/education/<filename>/`; write the explanation in the body) | `src/content/education/<name>.md` |
| A project (box on Projects & Papers; body = expanded details) | `src/content/projects/<name>.md` |
| A paper (box on Projects & Papers, 2 per row; body = 3-4 bullet points; `short:` = jump-button label; `film:` = HTML film in `public/videos/`; `poster:` = still from the film in `src/assets/images/`, made with headless Chromium from `<film>.html?t=<seconds>`) | `src/content/papers/<name>.md` |
| A talk / poster (box on Experience & Talks; body = expanded details) | `src/content/talks/<name>.md` |
| Work / teaching experience | `src/data/experience.yml` |
| Honors & awards | `src/data/awards.yml` |
| Certificates | `src/data/certificates.yml` |
| Skills | `src/data/skills.yml` |
| Languages | `src/data/languages.yml` |
| Images | `src/assets/images/`. In a .md body: `![alt text](../../assets/images/<file>.jpg)` |
| Small videos | `public/videos/`, then set `video: /videos/<file>.mp4` in the .md frontmatter |
| YouTube video | set `youtubeId: <id>` in the .md frontmatter |
| Extra links (code, data, …) | `links:` list in the .md frontmatter. Papers also have `url:` (DOI). |

Items are sorted by the `order:` field in their frontmatter.

### Pages (V2)

- **Header:** the site name and a "Main Page" link both go to `/`; then About & CV, Projects & Papers, Experience & Talks, Contact.
- **Home** `/`: big photo, short intro, and four boxes in one row (About & CV, Projects & Papers, Experience & Talks, Contact; two per row on medium screens, one on phones). It should fit one screen on desktop.
  A faint neural-network animation (`src/components/NeuralNetAnimation.astro`) fills the band between the header and the intro: CNN kernel on an image → feature map → pooling → dense layers, attention, skip connections → softmax bars (a different class wins each wave). It stays fixed and fades almost out when the page scrolls; hidden when the band is under 60 px (phones).
- **About & CV** `/about/` (top to bottom):
  - name, then `aboutLead` from profile.yml (no profile links here; they are in the footer and on Contact)
  - Summary (left) and the graduation photo `aboutImage` (right)
  - Education (left; not clickable for now, the `/education/<name>/` pages are still built) next to Skills and Certificates (right)
  - two summary boxes, each a single link opening in a new tab: Projects & Papers (one list: projects with "Under Publication", then papers with their journal; set `aboutHide: true` in a project/paper file to leave it out here), and Experience, Awards & Talks (awards newest first)
  - Languages (left) and Interests (right), not clickable
- **Projects & Papers** `/projects/`: an animation in the band above the "Back to main page" button (`src/components/LabAnimation.astro`: a 3D printer at the same height as a wall board where Python code is typed while a training plot is drawn; it scrolls up and out of view with the page). The title has a small "(selected)" after it. Boxes lift and get a blue border on hover, like the About page boxes. Only the papers (from `src/content/papers/`), two boxes per row (one on narrow screens; not clickable/expandable), with jump buttons under the title. Each box: title (blue), journal (or "Under Publication"), DOI link, authors (owner's full name in bold, others as initials, e.g. "M.A."), then an HTML film that loads only when the user presses play, with a banner image before play and a fullscreen button (`src/components/Film.astro`), then the bullet points. Project files in `src/content/projects/` are not shown on this page.
- **Experience & Talks** `/experience/`: title, then a photo slideshow (`experienceSlides` in profile.yml; `src/components/Slideshow.astro`: next photo every 10 s, arrows and dots), then Work Experience, Honors & Awards, and Talks & Posters (a plain list, not clickable for now). All three lists are sorted newest first by year in the page. Behind everything, a faint 3D neural network with a slowly circling camera (`src/components/NeuralNet3D.astro`, canvas) stays fixed while the page scrolls.
- `src/components/BandImage.astro` (faint fixed photo above a page title) is kept but currently not used.
- **Text:** paragraphs and list items are justified; headings stay left-aligned (`src/styles/global.css`).
- **Contact** `/contact/`: small boxes for email and each profile link, opening in a new tab.
- A "Back to main page" button sits on About & CV, Projects & Papers, and Contact.
- `src/components/ScrollCrossfade.astro` is kept for later use but is currently not used.

### Versions

- **V1** (first version) is frozen in the git tag `v1` (and branch `v1`). It never changes.
- To restore V1 on the live site, run this on `master` and commit/push after approval:
  `git rm -r -q . && git checkout v1 -- . && git commit -m "Restore V1"`

## Commands

- Install: `npm install`
- Preview (dev server): `npm run dev -- --host 127.0.0.1`, then open http://127.0.0.1:4321. On a remote SSH server, forward the port first: `ssh -L 4321:127.0.0.1:4321 <server>`.
- Build: `npm run build` (output in `dist/`)
- Preview the build: `npm run preview -- --host 127.0.0.1`

## Rules

- Make minimal changes. Only edit the files needed for the requested update. Don't refactor or restyle things that weren't asked about.
- Never delete, move, or rename files without asking.
- Never invent personal content. Use `TODO:` and ask.
- Never commit large files (> 50 MB) or anything in `_source/`. `_source/` holds private source material (CV, instructions) and is git-ignored.
- Never `git push` without explicit approval. Commit locally with clear messages.
- Ask before installing anything globally or doing anything outside this repo.
