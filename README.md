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

## Deploy

Push to `main` triggers GitHub Actions build + deploy to GitHub Pages.
