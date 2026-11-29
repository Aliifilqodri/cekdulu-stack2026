# web (Next.js 14 + Leaflet)

The CekDulu web app, built mobile-first so residents can use it straight from their phone browser.

## What's inside

- **Map** (React Leaflet + OpenStreetMap): service locations with status pins, category filters and live updates over Socket.IO
- **Location details**: opening hours, current conditions, required documents and resident Q&A
- **Reports**: WhatsApp number login (OTP) and a quick condition report form
- **History & profile**: your reports, Trusted Reporter progress and watched locations
- **RT official panel**: shown to users with the `pengurus_rt` role

## Running it

Start the API first (`npm run dev:api`), then from the repo root:

```bash
npm run dev:web
```

Open [http://localhost:3000](http://localhost:3000). The app talks to the API at `NEXT_PUBLIC_API_URL` (defaults to `http://localhost:4000`).
