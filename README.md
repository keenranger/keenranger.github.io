# keenranger.github.io

Personal site for [Hankyeol Kyung](https://github.com/keenranger), an AI engineer in Seoul.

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
- `src/data/profile.ts` lists public accounts and selected publications.
- `src/styles/profile.css` includes the printable layout. Use **Print profile** to save a PDF.
- `public/profile/` contains the GitHub avatar, organization marks from their official websites,
  HealthDrop and Dots Lens icons, and social icons from [Simple Icons](https://simpleicons.org/).
- The [GitHub profile README](https://github.com/keenranger/keenranger) is maintained separately.

## Deploy

Push to `main` triggers GitHub Actions build + deploy to GitHub Pages.
