# WhatsApp bot (`@cekdulu/bot`)

The WhatsApp gateway for CekDulu. Conversation state lives in Redis (15-minute TTL), and the bot can run on several adapters: `simulation`, `cloud_api`, `multi_device` and `baileys`.

## Conversation flows

1. **Menu 1 / `CEK` / share live location**: find a place by name or GPS location. The bot replies with whether it's open, the queue, blank card stock, the latest update, RT signing hours and required documents.
2. **Menu 2 / `LAPOR`** (report): pick a place → pick a condition (`1..6`) → pick a queue estimate (`< 5`, `5-15`, `15-30`, `> 30`) and add an optional note → sent to `POST /api/v1/reports` with `source_channel: 'wa_bot'`.
3. **RT officials (`JADWAL RT` / `ATUR SLOT`)**: the number must be an active entry in `rt_officials`. Officials can set today's signing hours (e.g. `19.00-20.30`), mark the day off (`is_available = FALSE`) or answer residents' questions.

Commands and replies are in Indonesian, since that's what our users speak.

## Running it

```bash
# start the API first
npm run dev:api

# then, in another terminal, start the bot (port 4001)
npm run dev:bot

# or chat with it right in the terminal (as a resident or an RT official)
npm run sim -w @cekdulu/bot
```

HTTP endpoint for quick demos:

```bash
curl -X POST http://localhost:4001/webhook/simulate \
  -H "Content-Type: application/json" \
  -d '{"fromPhone":"081200000003","text":"Cek Kebon Jeruk"}'
```

## Connecting to real WhatsApp (for demos)

Use `baileys` mode: the bot signs in to a demo WhatsApp number by scanning a QR code, just like WhatsApp Web.

1. Get a **dedicated demo number**. Don't use a personal number, since WhatsApp may ban numbers used by bots.
2. Set `WA_GATEWAY_MODE=baileys` in `.env`.
3. Start the API (`npm run dev:api`), then the bot (`npm run dev:bot`).
4. A QR code appears in the terminal. On the demo phone, open WhatsApp > **Linked devices** > **Link a device** and scan it.
5. Once you see `Tersambung ke WhatsApp`, message the demo number from another phone and type `menu`.

The login session is stored in `apps/bot/sessions/` (already in `.gitignore`, **never commit it**). To switch numbers, delete that folder and start the bot again.

**Note:** Baileys is an unofficial library. It's fine for a competition demo, but production should use `cloud_api` (the official WhatsApp Cloud API).
