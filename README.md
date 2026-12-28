# keenranger.github.io

Personal site for [Hankyeol Kyung](https://github.com/keenranger), an MLOps engineer working on
platform engineering and AI systems at Asleep in Seoul.

The homepage is a printable profile with experience, education, selected projects,
publications, patents and writing. The site also hosts HealthDrop product, support
and privacy pages. Only curated public material belongs in this repository.

Built with [Astro](https://astro.build/) and deployed with GitHub Pages.

## Development

```bash
pnpm install
pnpm dev        # http://127.0.0.1:4321
pnpm build      # static output in dist/
pnpm preview    # preview built site
```

## Updating the profile

- `src/pages/index.astro` sets the biography, work and education history, projects and section links.
- `src/data/profile.ts` lists public accounts and selected publications. The LinkedIn URL also feeds the About page and print contact line.
- `src/pages/about.astro` and `src/pages/direction.astro` give the background and current focus.
- Keep the social preview in `public/og-image.svg` and its alternative text in `src/layouts/Base.astro` in sync.
  Link previews use `public/og-image.png`, because X and LinkedIn skip SVG. After editing the SVG, regenerate it:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars --window-size=1200,630 --screenshot=public/og-image.png "file://$PWD/public/og-image.svg"`,
  then compress it losslessly (about a third smaller):
  `uv run --no-project --with pyoxipng python -c "import oxipng; oxipng.optimize('public/og-image.png', level=6)"`
- `src/styles/profile.css` includes the printable layout. Use **Print profile** to save a PDF.
- `public/profile/` contains the GitHub avatar, organization marks from their official websites,
  HealthDrop, Gather and Dots Lens icons, and social icons from [Simple Icons](https://simpleicons.org/).
- The [GitHub profile README](https://github.com/keenranger/keenranger) is maintained separately.

## Search and discovery

- `astro.config.mjs` sets the public origin, directory-style URLs and the official Astro sitemap integration.
  `pnpm build` generates `dist/sitemap-index.xml` and `dist/sitemap-0.xml`; `public/robots.txt` advertises the index.
- `src/layouts/Base.astro` supplies canonical URLs, search descriptions and Open Graph/Twitter metadata.
  Use a specific title and description on each landing page and `type="article"` for essays and case studies.
  The 404 page is marked `noindex` and excluded from the generated sitemap.
- Link new writing from the homepage, Writing and the relevant project. Keep company/device outcomes first.
  The Listener.AI case study is based on [public PR #261](https://github.com/asleep-ai/listener-ai/pull/261);
  its 41 and 22 counts are AI-reviewer flags on 11 meetings, not production error rates.
- Links connects to [Hankyeol's JMY member entry](https://jmy-org.github.io/#hankyeol-kyung).
  JMY already links back to this site. No visitor tracker is included.

To assess discovery after an authorized release, compare equivalent 28-day windows in an existing
Search Console property, if available: impressions, clicks and CTR for the profile and case-study URLs,
separating name searches from queries about Korean meeting summary evaluation. Record the release date,
indexing status and query/page filters; compare counts before percentages when traffic is small.
Do not infer a ranking or traffic gain from a sitemap, an isolated search result or successful deployment.
GitHub repository traffic measures visits to the repository, not this Pages site.
JMY's existing `utm_source=jmy-org` link identifies a route but does not count arrivals without a
measurement source. If no existing site/referral dataset is available, report that gap rather than
adding a tracker or changing accounts. Search visibility remains measurable through an existing
Search Console property; referral volume remains unknown without separate authorization for measurement.

## Deploy

Push to `main` triggers GitHub Actions build + deploy to GitHub Pages.
