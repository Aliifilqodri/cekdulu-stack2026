# API contract: web ↔ bot

Local base URL: `http://localhost:4000/api/v1`
Interactive Swagger UI: `http://localhost:4000/api/docs` (OpenAPI JSON: `http://localhost:4000/api/docs.json`)

## Authentication & channels (`source_channel`)

Every mutation and query endpoint accepts a `source_channel` parameter (`web` | `wa_bot`):
- **Next.js web app (`web`)**: send `Authorization: Bearer <jwt_token>`, the token returned by `POST /api/v1/auth/otp/verify`.
- **WhatsApp bot gateway (`wa_bot`)**: send `x-bot-api-key: <BOT_API_KEY>` + `x-user-phone: <wa_number>`. The sender's number is mapped automatically to one account in the `users` table (one number = one account, `source_channel = 'wa_bot'`).

Responses always follow the same shape:
```json
{
  "success": true,
  "data": { }
}
```
Errors:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Short error message"
  }
}
```

## Endpoints

| Method | Path | Used by | Summary & contract |
|---|---|---|---|
| `GET` | `/api/v1/health` | web, bot, infra | PostgreSQL & Redis health check |
| `POST` | `/api/v1/auth/otp/request` | web, bot | Send a 6-digit OTP (`SHA-256` hashed, 5-minute TTL, 60-second cooldown) |
| `POST` | `/api/v1/auth/otp/verify` | web | Verify the OTP (max 5 attempts), create `users` + `user_reputations` if needed, return a JWT |
| `GET` | `/api/v1/auth/me` | web | Current user's profile, *Trusted Reporter* reputation & RT assignment |
| `PATCH` | `/api/v1/auth/me` | web | Update `fullName` & the `waNotifEnabled` preference |
| `GET` | `/api/v1/locations` | web, bot | Filter by `lat`, `lng`, `radius` (`radiusKm`), `category`, `status`, `q` (name, address or service type), with the latest status from Redis `location:status:{id}` / PostgreSQL. `kantor_rt` locations use the community hall or a centroid as coordinates (`coordType: "balai_warga_centroid"`). |
| `GET` | `/api/v1/locations/:id` | web, bot | Location details: `summary`, `requirements`, today's `schedules`, `activeReports`, `questions` & `answers`, plus busy hours over the last 28 days (`busyHours` via `GROUP BY EXTRACT(HOUR FROM created_at)`) |
| `POST` | `/api/v1/locations` | admin, rt | Add a new service location |
| `PATCH` | `/api/v1/locations/:id` | admin, rt | Update a location's metadata/coordinates |
| `GET` | `/api/v1/locations/:id/requirements` | web, bot | List the documents required for a service (`location_requirements`) |
| `POST` | `/api/v1/locations/:id/requirements` | admin, rt | Add required documents (`JSONB` checklist) |
| `PUT` | `/api/v1/locations/:id/requirements/:reqId` | admin, rt | Update required documents |
| `DELETE` | `/api/v1/locations/:id/requirements/:reqId` | admin, rt | Delete required documents |
| `POST` | `/api/v1/locations/:id/questions` | web, bot | Ask a new question about a location (`questionText`, `source_channel`) |
| `POST` | `/api/v1/locations/:id/watch` | web, bot | **Toggle** watching a location (`watched_locations`) -> `{ isWatching: boolean }`; triggers an automatic WhatsApp notification when its status changes |
| `POST` | `/api/v1/locations/:id/officials` | admin | Register an official for an RT location (`rt_officials`) |
| `GET` | `/api/v1/reports` | web, bot | List active reports (`is_hidden = FALSE` and not older than 2 hours) |
| `POST` | `/api/v1/reports` | web, bot | Submit a condition report (`conditionType`, `queueRange`, `notes`, `source_channel`). Weights: resident = 1, Trusted Reporter = 2, official/admin = 3. A total weight `>= 3` confirms the status, cached in Redis with a 7200 s TTL and broadcast over Socket.IO. |
| `PATCH` | `/api/v1/reports/:id/moderate` | admin, rt | Hide/show a report (`is_hidden`) & recalculate the status |
| `GET` | `/api/v1/schedules` | web, bot | RT officials' signing hours (`rt_schedules`) |
| `POST` | `/api/v1/schedules` | rt (web/bot) | RT official adds a letter-signing slot (`source_channel`) |
| `PATCH` | `/api/v1/schedules/:id` | rt (web/bot) | Change an RT schedule's availability |
| `GET` | `/api/v1/questions` | web | Residents' Q&A (`questions` + `answers`) |
| `POST` | `/api/v1/questions` | web, bot | Alternative way to ask a question (`locationId`, `questionText`, `source_channel`) |
| `POST` | `/api/v1/questions/:id/answers` | web, rt | Answer a question (`isOfficialRt = true` is set automatically if the answerer is registered in that location's `rt_officials`, and the asker gets a WhatsApp notification) |
| `GET` | `/api/v1/watchlist` | web | Locations the user is watching (`watched_locations`) |
| `POST` | `/api/v1/watchlist/:locationId` | web, bot | Start watching a location |
| `DELETE` | `/api/v1/watchlist/:locationId` | web, bot | Stop watching a location |
| `GET` | `/api/v1/notifications` | web | Notifications & unread count (`notifications`) |
| `PATCH` | `/api/v1/notifications/:id/read` | web | Mark one notification as read |
| `POST` | `/api/v1/notifications/read-all` | web | Mark all notifications as read |
| `GET` | `/api/v1/bot/status-check` | bot | Search locations (`keyword`, `category`, `source_channel`) -> short data + `waFormattedReply` |
| `POST` | `/api/v1/bot/webhook` | bot | Single WhatsApp bot gateway webhook (`x-bot-api-key`) for `check_status`, `ask_question`, `toggle_watch` |

## Example requests & responses

### 1. Location search (`GET /api/v1/locations?lat=-6.192&lng=106.769&radius=3&q=e-KTP`)
```json
{
  "success": true,
  "sourceChannel": "web",
  "data": [
    {
      "id": "location-uuid",
      "name": "Kelurahan Kebon Jeruk",
      "category": "kelurahan",
      "coordType": "exact",
      "distanceKm": 0.07,
      "summary": {
        "currentStatus": "antre",
        "blankoStatus": "ada",
        "queueEstimate": "5-15",
        "officerStatus": "di_loket",
        "networkStatus": "normal",
        "lastUpdatedAt": "2026-11-26T05:00:00.000Z"
      }
    }
  ]
}
```

### 2. Toggle watching a location (`POST /api/v1/locations/:id/watch`)
```json
{
  "source_channel": "wa_bot"
}
```
Response (`201` when watching starts, `200` when it stops):
```json
{
  "success": true,
  "data": {
    "userId": "user-uuid",
    "locationId": "location-uuid",
    "isWatching": true,
    "sourceChannel": "wa_bot"
  }
}
```

## WebSocket events (`socket.io`)

- Global room **`map:global`** (joined automatically):
  - `location:status_updated`: a map marker's status changed (confirmed, or expired after 2 hours)
  - `location:schedule_updated`: an RT official's service schedule changed
- Per-location room **`location:{location_id}`** (via `subscribe:location` / `unsubscribe:location`):
  - `location:status_updated`, `location:detail_updated`, `report:created`, `question:created`, `answer:created`, `schedule:updated`
- User room **`user:{user_id}`** (via `subscribe:user` with a JWT):
  - `notification:new`
