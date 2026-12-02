# kirknock.github.io

Documentation site for kirknock's OpenXR tools, built with [Docusaurus](https://docusaurus.io/) and published at https://kirknock.github.io/.

## Layout

- `docs/`: documentation pages (Markdown/MDX); the sidebar is generated from the folder structure.
- `blog/`: blog posts (`YYYY-MM-DD-slug.md` or a folder with `index.md`); authors in `blog/authors.yml`, tags in `blog/tags.yml`.
- `src/pages/`: standalone pages (the home page is `index.tsx`).
- `static/`: files copied as is (images, favicon).
- `docusaurus.config.ts`: site title, navbar, footer.

## Local development

Node 24 or later.

```bash
npm install
npm start                       # dev server with live reload on http://localhost:3000
npm run build && npm run serve  # production build in build/, served on http://localhost:3000
npm run typecheck
```

## Deployment

`.github/workflows/deploy.yml` builds the site and deploys it to GitHub Pages on every push to `main` (or by hand from the Actions tab). Pull requests are only built (`test-deploy.yml`).

One-time setup on GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
