# Walnut Interactive Website

Official website for Walnut Interactive and Faunaville.

## Current release messaging

- Faunaville demo: October 2026
- Faunaville Steam release: December 2026
- Studio tagline: Games made by gamers.

## Main files

| File | Purpose |
| --- | --- |
| `src/pages/index.astro` | Homepage content and sections |
| `src/components/Header.astro` | Header and navigation |
| `src/components/Footer.astro` | Footer |
| `src/styles/global.css` | Site colors, layout, typography, and responsive design |
| `src/consts.ts` | Site title and search description |
| `public/images/` | Walnut Interactive branding and Faunaville screenshots |

## Local preview

Install Node.js 22 or newer, then run:

```sh
npm install
npm run dev
```

Open the local address shown in the terminal.

## Production build

```sh
npm run build
```

Cloudflare automatically builds and publishes the site when changes are pushed to the connected GitHub repository.
