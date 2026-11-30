# CekDulu 📍

> Know before you go, from RT to kelurahan.

Ever gone to the kelurahan only to find the e-KTP blanks have run out? Or walked to your RT head's house at night for a signature, and he wasn't home?

CekDulu is a live map of local public services **right now**, from neighbourhood (RT) offices to the kelurahan. The data comes from fellow residents' reports, through a web app or simply by chatting on WhatsApp.

Built for **STACK 2026** (Case 2: Stronger Communities and Everyday Services) by team **BAKMI BANGKA PEDAS 2**.

---

## What already works

- **Live map**: RT offices, kelurahan and other services with their status (open, queue, closed, not checked yet), category filters, real-time updates over WebSocket
- **Location details**: opening hours, current conditions, required documents, resident Q&A (RT officials can give official answers)
- **Condition reports**: log in with a WhatsApp number (OTP), choose the condition, estimated queue and an optional note
- **Layered verification**: one number = one account, weighted reports (resident 1, trusted reporter 2, official 3), a status is confirmed once the weight reaches 3, and reports expire automatically after 2 hours (Redis TTL)
- **History & profile**: report history, Trusted Reporter progress, favourite locations, WhatsApp notifications
- **RT official panel** (role `pengurus_rt`): set signing hours and answer residents' questions
- **WhatsApp bot**: check status, send reports, RT official menu, tolerant of typos, can run on a real WhatsApp number (`baileys` mode)

## Structure

```
apps/web         Next.js 14 + Leaflet web app (map, details, reports, profile, RT panel)
apps/api         Express REST API + Socket.IO (Swagger docs at /api/docs)
apps/bot         WhatsApp bot (simulation, cloud_api, baileys)
packages/db      MikroORM + PostgreSQL: schema, entities, demo data
packages/shared  shared types and logic
docs/            API contract, team workflow, task list
```

## Running locally

Requires Node 20+, PostgreSQL and Redis (local or cloud, e.g. Neon + Upstash).

```bash
npm install
cp .env.example .env      # fill in DATABASE_URL, REDIS_URL, etc.
npm run db:sql            # create tables
npm run db:seed           # load Kebon Jeruk demo data

npm run dev:api           # http://localhost:4000 (health check: /api/v1/health)
npm run dev:bot           # http://localhost:4001
npm run dev:web           # http://localhost:3000
```

In development mode the OTP code is also shown on screen (`devOtp`) so the flow can be tested without WhatsApp. To connect the bot to a real WhatsApp number, see [`apps/bot/README.md`](apps/bot/README.md).

## Demo

- Web: https://cekdulu.rafiikhwan.my.id (temporary demo server, it may be offline at times)
- The data shown is demo data around Kebon Jeruk, West Jakarta

## Still in progress

- Permanent hosting (the API currently runs on a temporary server)
- The web app still shows the OTP on screen (dev mode); sending it over WhatsApp is already in the code and only needs to be enabled in production
- Photo evidence for reports (only in the Figma design so far)
- A field pilot with one RW in Jakarta

## References & AI assistance

Main libraries: Next.js, React Leaflet + OpenStreetMap, Express, Socket.IO, MikroORM, PostgreSQL, Redis (ioredis), Baileys.

AI assistance (as required by the STACK 2026 handbook). The UI/UX was designed by our team in Figma. The app flow, features, design direction and technical decisions are ours, and every AI output was reviewed and revised by the team.

| Tool | Used for | How we checked it |
|---|---|---|
| Google Gemini | Restructuring the proposal sections to match the STACK 2026 guidelines, refining English, drafting technical flow descriptions | Statistics, survey counts, roles and system details were cross-checked against our survey dataset and this codebase |
| Claude (Anthropic) | Design feedback and suggestions, initial repository structure, the WhatsApp bot's Baileys adapter and bot replies, debugging the database connection, some demo video assets | Screens were designed and finalised by the team in Figma; code was reviewed, tested end to end on the live demo and merged by the team |
| Canva AI | Illustration and animation assets (silhouette character scenes) for the problem segment of the demo video | Used only as illustrative visuals, not to show product features; script, narration, product footage and final editing were done by the team |

## Team

| Name | Role |
|---|---|
| Moh. Aliiffil Qodri Vanoza Araby (Vanoel) | Team lead, full-stack developer, UI/UX designer |
| Rafi Ikhwan Purnama | Backend & WhatsApp bot engineer |
| Jordan Steven | Research, user validation, proposal |
| Inggriani Sudirman | Demo video, administration |
