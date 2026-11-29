# api (Express + MikroORM + Redis + Socket.IO)

The main CekDulu backend. It serves both the web app (`apps/web`) and the WhatsApp bot (`apps/bot`).

## Running it

1. Copy `.env.example` in the repo root to `.env`, then set `DATABASE_URL` and `REDIS_URL`.
2. Create the database schema and, optionally, load the demo data:
   ```bash
   npm run db:sql
   npm run db:seed
   ```
3. Start the development server:
   ```bash
   npm run dev:api
   ```
   - Health check: `http://localhost:4000/api/v1/health`
   - Swagger UI: `http://localhost:4000/api/docs`
   - OpenAPI JSON: `http://localhost:4000/api/docs.json`

The full endpoint list is in [`docs/api.md`](../../docs/api.md).
