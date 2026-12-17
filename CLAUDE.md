# graylayer.io

Astro 7 static site for Graylayer Labs, served by a Cloudflare Worker (static assets from `dist/`). Public repo. Hosting details: `.claude/skills/site-hosting/SKILL.md`.

## Run
- Set up: `npm ci`
- Dev server: `npm run dev` (example content visible)
- Types and content schema: `npx astro check`
- Build: `npm run build` into `dist/`; `SHOW_EXAMPLES=true npm run build` also builds example content

## Layout
- `src/pages/`: `index.astro`, `projects/index.astro`, `projects/[project]/index.astro`, `projects/[project]/[post].astro`, `writing.astro`, `about.astro`, `rss.xml.ts`; sitemap via `@astrojs/sitemap` in `astro.config.mjs`
- `src/content.config.ts`: content schemas
- `src/content/projects/<slug>/index.md`: projects
- `src/content/posts/<project-slug>/<post-slug>.md`: posts (frontmatter `project`, `part`, `pubDate`, `draft`, `tags`)
- `src/content/about.md`: About page
- `.claude/skills/site-*`: add a project, post, demo, edit About, hosting

## Rules
- Read projects and posts only through `getProjects()` / `getPosts()` in `src/lib/site.ts`. They hide drafts and `example: true` content in production; pages, feed and sitemap rely on that.
- No account IDs, zone IDs or tokens in the repo. About-page content is prose, skills and profile links only: no other personal details.
- Conventional Commits, subject at most 72 characters; PR title at most 66; PR body `Closes #N`.
- Publishing a post is the owner's call; check the Cloudflare preview URL first.

## Done means
- `npx astro check` and `npm run build` pass before every commit.
- For content changes, the preview build was opened and the new page checked (title, tags, nav, images).
