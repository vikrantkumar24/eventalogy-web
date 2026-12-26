# eventalogy-web

Next.js marketing site, public venue/vendor catalog, visual budget & escrow tools, and SEO pages for **Eventalogy** (`eventalogy.com`).

## Notes
- Split cleanly from `ui/website-redesign` (`feat/user-ui-polish`).
- Compiled Flutter Studio binaries (`public/studio/`) are excluded — `eventalogy-app` should deploy separately to `studio.eventalogy.com`.
- Live concert/campaign microsites (e.g. `masoom-sharma`) live in separate event repositories.

## Local Development
```bash
npm install
npm run dev
```

## Deploy
- Platform: **Vercel** (Next.js, Root Directory `./`)
- Optional env: `NEXT_PUBLIC_API_URL=https://eventology-backend-kffn.onrender.com`
