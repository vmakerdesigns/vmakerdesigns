# VMakerDesigns Astro Website

This is a ready-to-deploy Astro website recreated from the Wix screenshots.

## Cloudflare Pages settings
- Framework preset: Astro
- Build command: npm run build
- Build output directory: dist
- Node version: 20 or later

## Run locally
```bash
npm install
npm run dev
```

## Edit content
- Product/project cards: `src/data/projects.ts`
- Main text/pages: `src/pages/*.astro`
- Global design: `src/styles/global.css`
- Replace placeholder images inside `public/images/`

## Contact form
The contact form currently opens the visitor's email app using mailto. Later you can swap this for Formspree, Cloudflare Workers, or another form service.
