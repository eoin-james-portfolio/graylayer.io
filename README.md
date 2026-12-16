# graylayer

Source for [graylayer.io](https://graylayer.io) — a personal portfolio and blog built with Astro and Tailwind CSS.

## Tech stack

- [Astro](https://astro.build) — static site generator
- [Tailwind CSS](https://tailwindcss.com) — utility-first styling
- [@tailwindcss/typography](https://tailwindcss.com/docs/typography-plugin) — prose styling for blog content

## Project structure

```
website/
├── src/
│   ├── components/     # Nav, Footer, etc.
│   ├── content/blog/   # Markdown blog posts
│   ├── layouts/        # Base page layout
│   ├── pages/          # Routes (index, about, projects, research, blog)
│   └── styles/         # Global CSS
├── public/             # Static assets
├── astro.config.mjs
└── package.json
```

## Development

```bash
cd website
npm install
npm run dev       # start dev server at localhost:4321
npm run build     # production build → dist/
npm run preview   # preview the production build
```
