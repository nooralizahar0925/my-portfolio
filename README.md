# Noor Alizah Afifah R — Portfolio

A responsive portfolio built with React, TypeScript, and Vite. Includes 34 projects, searchable project and technology filters, grid/index views, accessible project dialogs, interactive toolkit tiles, pointer-responsive screenshot cards, scroll reveals, career history, Solusi Proteksi Mandiri, and direct WhatsApp, email, LinkedIn, and GitHub links. Motion respects reduced-motion preferences. No contact form or backend.

## Run locally

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite, normally http://127.0.0.1:5173/.

## Production

```sh
npm run build
npm run preview
```

## Vercel deployment

Import `nooralizahar0925/my-portfolio` into Vercel. The included `vercel.json` selects Vite, runs `npm run build`, and serves `dist`. No environment variables are required. The root directory is the repository root. GitHub Actions checks the production build; deployment is managed by Vercel.

See [VERCEL-DEPLOYMENT.md](VERCEL-DEPLOYMENT.md) for the import steps and exact project settings.

## Edit the portfolio

- `src/data.ts`: projects, project-specific skills, career roles, and contact links. Omit a project's `url` to hide its website link completely.
- `src/App.tsx`: sections and content.
- `src/styles.css`: responsive styling, typography, and motion.
- `public/favicon.svg`: local vector favicon.
- `public/projects/`: optimized screenshots used by project cards and detail dialogs.

## SEO and search indexing

The production build prerenders the portfolio into static HTML, then React hydrates it for interaction. `index.html` contains the title, description, canonical URL, social metadata, and identity structured data. `public/` includes the sitemap, robots file, share image, and icons. No runtime server is needed on Vercel.

See [SEO.md](SEO.md) for the implemented settings and Google Search Console verification and sitemap submission steps.

## Visitor analytics

Vercel Web Analytics is integrated using `@vercel/analytics/react`. The shared app includes one `<Analytics />` component, compatible with the prerendered build. The Vercel dashboard framework selector should be **React** for this project. Visitor and page-view data is available in the project's Analytics tab after deployment and site visits. No API key or environment variable is required.

Public website links point to the current live sites, which may have changed since the listed engagement. Public projects use locally stored screenshots of the current live websites in `public/projects/`, captured in November and December 2026 and compressed as WebP. Internal projects without public access use labeled illustrative artwork.

## Content references

Professional background and historical project contributions: [LinkedIn](https://www.linkedin.com/in/noor-alizah-afifah-r-826630148/).

Additional projects and main-developer role for Hello Matcha, NTU Engineering, NTU Nanofab, and Kandooma were supplied directly by Noor. Company ownership and contact information were also supplied directly. WordPress is observable in the public source for Hello Matcha, NTU Nanofab, and Kandooma; Kandooma also loads GSAP. Project technologies are based on a live website audit, public professional background, and the existing SAPA Gampong and Momentree repositories. See `PROJECT-AUDIT.md` for evidence and verification limits. Historical stacks are preserved when a client has since changed platforms.

Public project references:

- https://www.hellomatcha.sg/
- https://www.ntu.edu.sg/engineering/
- https://www.ntunanofab.com/
- https://kandooma-maldives.com/
- https://www.cetaphilfriends.com.sg/
- https://gili-lankanfushi.com/
- https://momentree.co.id/
- https://www.myfirstskool.com/

Google Fonts provides optional typography; system fonts are the fallback if it is unavailable.

SkinPen is presented as one project with the International site as its primary link and Ireland, UK, and Germany in the project details. Technologies were checked against the four public sites in November 2026; Calendly was observed on the Ireland and Germany sites.

Vantris Energy is listed under maintenance for Bonsey Jaden / CUE Group. Its screenshot and visible technology stack were checked against [the current public website](https://vantrisenergy.com/) in November 2026.

Welbilt Asia projects: [Koldtech](https://www.koldtech-welbilt.com/) and [Fabristeel](https://www.fabristeel.kitchen/), Main Developer at Mediatropy, listed for 2026. Screenshots captured in December 2026. Technology evidence includes custom WordPress theme paths, Tailwind CSS in theme stylesheets, native JavaScript filtering/carousels/scroll effects, Contact Form 7, reCAPTCHA, intl-tel-input on contact pages, Google analytics scripts, and CDN-hosted assets. Fabristeel also uses Canvas 2D for its animated background.

MarOps SubHub: Main Developer at Mediatropy, listed for 2026. Production features and the example-data overview screenshot were reviewed in the supplied feature guide in December 2026. Public frontend assets confirm React, Vite, Tailwind CSS, Recharts, Quill, and REST API calls; Amazon S3 and workflow capabilities are described in the guide.

The Hobby section lists personal interests and free-time creations separately from client work. Its first game is [Encore Chess](https://48encore-chess.web.id/), a JKT48-inspired chess fan game with a 3D arena, solo and multiplayer modes, and a learning mode. The screenshot was captured from the live game in December 2026. Add future creations to `hobbyProjects` in `src/data.ts`.

Cetaphil Singapore: Maintainer at Mediatropy, full website reskin and styling, listed for 2026. Public site assets checked in December 2026 show Salesforce Commerce Cloud (Demandware), jQuery, Bootstrap, Slick Carousel, Google Tag Manager, and OneTrust. Listed integrations describe the existing site; the project contribution is reskinning and frontend styling.
