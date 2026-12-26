# Agents working in this repository

This is Rushi Balapure's portfolio, live at https://rushibalapure.site. It is a static Astro 7 site in TypeScript with Markdown/MDX content, deployed to GitHub Pages.

## Read first

- [README.md](README.md) covers setup, GitHub activity, and deployment.
- [COMPONENT_SOURCES.md](COMPONENT_SOURCES.md) records design references and the motion and no-JS behaviour.
- [src/content.config.ts](src/content.config.ts) defines the frontmatter schema for every collection.

## Layout

- `src/content/<collection>/`: all written content. Text changes usually belong here, not in `.astro` files.
- `src/content/pages/home.md`: name, role, bio, contact links, and portrait used across the site.
- `src/pages/`: routes, plus the `rss.xml`, `robots.txt`, and `resume.pdf` endpoints.
- `src/layouts/`: `BaseLayout.astro` (head, SEO, navigation, companions) and `DetailLayout.astro` (entry pages).
- `src/data/themes.ts`: the only source for palettes and WebGL colours.
- `src/scripts/`: canvas and WebGL visuals. Shared helpers are in `src/scripts/gl/`.
- `src/assets/blogs/<slug>/`: blog images.
- `assests/`: resume PDF and portrait. The spelling is intentional for now; see Quirks.

## Commands

```bash
nvm use
npm ci
npm run dev
npm run check    # astro check only
npm run build    # astro check, then astro build into dist/
npm run preview  # serve the built site
```

`npm run fetch:github` rewrites `src/data/github-contributions.json`. It needs `GITHUB_USERNAME` and `GITHUB_TOKEN` in the environment, and skips without them.

## Content rules

- Start from an existing entry in the same collection. The filename becomes the URL slug, so renaming a published file breaks its link.
- Schemas are `.strict()`: an unknown frontmatter key fails the build. To add a field, change `src/content.config.ts` first.
- `draft: true` keeps an entry unpublished. Any new query or route must filter drafts, as the existing ones do.
- The `src/content/open-source/` folder is the `openSource` collection in code.
- Do not invent facts, dates, metrics, or links about Rushi's work. Ask when something is missing.

## Code rules

- Use Astro, CSS, and small TypeScript. Do not add React, a UI library, or an animation package unless asked.
- Content and links must work without JavaScript.
- Respect `prefers-reduced-motion` in every animation, in both CSS and scripts.
- Navigation uses `ClientRouter`, so scripts do not rerun on each page. Initialise on `astro:page-load` and clean up listeners, observers, and animation loops on `astro:before-swap`, unless the element persists across pages.
- Use the theme's CSS custom properties instead of hardcoded colours. The palettes are contrast-checked, so recheck contrast if you change one.
- Internal links use a trailing slash, for example `/projects/`.

## Secrets and deployment

- Do not commit `.env` files or tokens. `.env.example` lists the variables.
- GitHub data is fetched at build time. Never call the GitHub API with a token from the browser.
- A push to `main` deploys to production. Do not push, or change `public/CNAME` or `SITE_URL`, unless asked.

## Checks before you finish

1. Run `npm run build`. Pull requests run the same command.
2. For UI changes, check the page in a browser at mobile and desktop widths, in more than one theme, with reduced motion on, and after navigating between pages.

There is no test suite or linter, so do not report tests as passing.

## Quirks

- `assests/` is misspelled, but `src/pages/resume.pdf.ts` and `home.md` depend on that path. Do not rename it as a side effect of other work.
- `/spacexaiintro/` is deliberately `noindex` and excluded from the sitemap in `astro.config.mjs`. Keep it that way.
