# VoltVault

Every resistor, board and cable in your lab — findable in seconds.

Functional MVP for electronics labs & repair shops. Original code (single-file HTML/CSS/JS, localStorage) inspired by the problem space of [Part-DB](https://github.com/Part-DB/Part-DB-server) (AGPL-3.0). No Part-DB code/branding/assets included — see attribution in the page footer/legal section. If forking Part-DB later, comply with its licence.

## Features
- Component catalogue
- Drawer locations
- Low-stock warnings
- BOM-ready export
- Demo sign-in, add/edit/delete/search records, CSV export
- Landing page, pricing ($0/$39/$89/$199), FAQ, privacy, terms, SEO/OG meta, sitemap, robots

## Run locally
Open `index.html` in a browser, or: `python3 -m http.server 8000`

## Deploy (free)
GitHub Pages / Cloudflare Pages / Netlify / Vercel: publish this folder as a static site. No env vars, no backend, no secrets.

## Architecture
Static single-page app; state in browser localStorage (`voltvault_v1`). Next step for production: real auth + Postgres + multi-tenancy + payments.

## Licence
MVP code: MIT (yours to rebrand). Attribution to Part-DB (AGPL-3.0) retained as above.
