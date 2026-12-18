# Mergui Boss front store

Public website for Mergui Boss Money Exchange. React + Vite + Tailwind, built to static files and deployed with Coolify.

The customer app is a separate React Native app for Android and iPhone; this site links to it from the **Mergui Boss app** section.

The previous Bootstrap template is kept in `legacy/` for reference.

## Develop

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check, then build to dist/
npm run preview    # serve dist/ at http://localhost:4173
```

## Deploy (Coolify)

Coolify builds and serves the site from this repo. It is a static site:

- Build command: `npm run build`
- Output folder: `dist`
- `VITE_RATES_URL` (optional) must be set in Coolify as a **build-time** variable, because Vite bakes it into the build. Without it the site shows sample rates.

`public/.htaccess` is only used if the site is served by Apache (for example cPanel). It redirects HTTP to HTTPS, sends every page path to `index.html`, keeps `index.html` uncached and caches the hashed files in `assets/` for a year. Other web servers ignore it.

`public/sw.js` only exists to remove the service worker left by the earlier PWA version of the site from visitors' phones. It can be deleted a few months after launch.

## Live rates

Without configuration the site shows **sample rates**, clearly labelled "Sample" on the page.
To show real rates, expose a public, read-only endpoint from the Laravel backend and set:

```bash
# .env.local (not committed)
VITE_RATES_URL=https://api.example.com/api/v1/rates
```

Expected response: an array (or `{ data: [...] }`) of rows shaped like the `rates` table:

```json
[{ "currency": "THB", "country": "Thailand", "buy": "128.0", "sell": "129.5",
   "buy_status": 1, "sell_status": 0, "updated_at": "2026-10-05T09:30:00Z" }]
```

- `buy` / `sell` = MMK per 1 unit of the currency.
- `buy_status` / `sell_status`: `1` = up, `2` = down, anything else = unchanged. Confirm against the admin panel (see `src/data/rates.ts`).
- The backend must allow the website's origin in CORS.
- Rates refresh every 60 seconds.

## Where to change things

| What | File |
|---|---|
| Phone numbers, email, address, hours | `src/config/site.ts` |
| Brand colours and fonts | `src/index.css` (`@theme`) |
| Sections | `src/components/*.tsx`, order in `src/App.tsx` |
| App Store / Google Play links | `src/config/site.ts` (`appStoreUrl`, `playStoreUrl`) |
