# Fresh Chick Website

A responsive React website for Fresh Chick, built with Vite. Product and storefront imagery is in `public/images`.

## Requirements

- Node.js 18 or newer
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview the production build:

```bash
npm run build
npm run preview
```

The production files are written to `dist/`. Deploy the contents of `dist/` to any static host such as Netlify, Vercel, Cloudflare Pages, or a standard web server. No server-side runtime is needed.

## Content and contact

The site links phone and WhatsApp orders to `0302-0733331`, and includes the Bagrian and Township Lahore branch details supplied in the Stitch source. Update these values in `src/main.jsx` if the client supplies new contact or location details.

## Notes

- Google Fonts are loaded from Google Fonts; local system fallbacks are configured.
- The contact and wholesale forms open a prefilled WhatsApp message. They do not store submissions on a server.
- Respect `prefers-reduced-motion`; reveal and ticker motion is reduced for visitors who request it.
