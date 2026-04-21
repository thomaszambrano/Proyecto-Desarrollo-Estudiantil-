# Hospital WhatsApp Demo — Focused Plan (no Semco)
## Goal: functional demo for IT team approval meeting

---

## What exists
- `docker-compose.yml` with 5 services on `evo_network`
- Missing: `.env`, `transcriber/` directory, any workflows

## What we deliver
1. `transcriber/` Node.js service (mock mode by default — no OpenAI needed for demo)
2. `.env` file with demo credentials
3. 1 n8n workflow JSON (importable) that handles the full WhatsApp flow
4. SQL init script for event logging table

---

## Scope: 1 workflow, 7 intents

`WA_Hospital_Demo` — single workflow, self-contained

| Intent | Response |
|---|---|
| `appointment_request` | Simulated confirmation with fake date/doctor/room |
| `reschedule` | Simulated reschedule confirmation |
| `cancellation` | Cancellation confirmation |
| `general_info` | Static hospital info text |
| `hours_location` | Static hours + address |
| `urgency` | Safety message (SAMU 192) + admin WhatsApp alert |
| `unknown` | Human handoff reply |

Audio messages: transcribed via `transcriber_api` (mock — returns canned phrase), then processed identically to text.

---

## Files to create

```
agent-guarne/
├── docker-compose.yml       ← EXISTS — minor fix: add init.sql volume to postgres
├── .env                     ← CREATE
├── sql/
│   └── init.sql             ← CREATE (whatsapp_events DDL)
└── transcriber/
    ├── Dockerfile           ← CREATE
    ├── package.json         ← CREATE
    ├── index.js             ← CREATE (mock mode, no OpenAI required)
    └── .dockerignore        ← CREATE
```

n8n workflow → imported via UI (JSON provided).

---

## Workflow node sequence

```
[Webhook: POST /whatsapp-inbound]
  → [IF: validate apikey header]
  → [Set: normalize payload]     # flat canonical object
  → [IF: filter fromMe=true]     # prevent reply loops
  → [IF: audioMessage?]
      yes → [HTTP GET: download audio from Evolution API]
           → [HTTP POST: transcriber_api:3000/transcribe]
           → [Set: textBody = transcript]
  → [Code: classify intent]      # keyword matching, returns intent string
  → [Switch: 7 outputs by intent]
      appointment_request → [Code: fake booking] → [HTTP: sendText reply]
      reschedule          → [Code: fake reschedule] → [HTTP: sendText reply]
      cancellation        → [Code: fake cancel] → [HTTP: sendText reply]
      general_info        → [HTTP: sendText static reply]
      hours_location      → [HTTP: sendText static reply]
      urgency             → [HTTP: sendText safety reply] → [HTTP: alert admin JID]
      unknown             → [HTTP: sendText handoff reply]
  → [Postgres: INSERT into whatsapp_events]
```

All Evolution API calls use: `http://evolution_api:8080`
All transcriber calls use: `http://transcriber_api:3000`

---

## .env content

```dotenv
# Evolution API
EVOLUTION_API_KEY=demo-api-key-change-me
EVOLUTION_WEBHOOK_SECRET=demo-webhook-secret-change-me
EVOLUTION_INSTANCE_NAME=hospital-demo

# n8n (already partially set in compose, kept here for reference)
WEBHOOK_URL=http://localhost:5678

# Transcriber
TRANSCRIBER_MOCK_MODE=true

# Business
ADMIN_WHATSAPP_JID=5531999990000@s.whatsapp.net
```

---

## transcriber/index.js (mock service)

- `GET /health` → `{ status: ok }`
- `POST /transcribe` (multipart: audio file + language)
  - If `TRANSCRIBER_MOCK_MODE=true` → picks a random canned phrase and returns it immediately (no external calls)
  - Response: `{ transcript: "...", mock: true }`

Mock phrases (rotate randomly):
- "quero agendar uma consulta"
- "preciso remarcar minha consulta"
- "quero cancelar"
- "qual o horário de funcionamento"
- "emergência preciso de ajuda"

---

## sql/init.sql

```sql
CREATE TABLE IF NOT EXISTS whatsapp_events (
  id           BIGSERIAL    PRIMARY KEY,
  remote_jid   VARCHAR(50)  NOT NULL,
  message_id   VARCHAR(100) NOT NULL UNIQUE,
  push_name    VARCHAR(200),
  intent       VARCHAR(50),
  message_type VARCHAR(30),
  text_body    TEXT,
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

---

## docker-compose.yml change (1 line)

Add to postgres volumes:
```yaml
- ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
```

---

## Postgres credential in n8n

After containers are up, create once in n8n UI:
- Host: `postgres`, Port: `5432`
- Database: `evolution`, User: `evolution`, Password: `secret`

---

## Evolution API setup (after containers up)

```bash
# 1. Create instance
curl -X POST http://localhost:8080/instance/create \
  -H "apikey: demo-api-key-change-me" \
  -H "Content-Type: application/json" \
  -d '{"instanceName":"hospital-demo","qrcode":true}'

# 2. Get QR code → scan with demo phone
curl http://localhost:8080/instance/connect/hospital-demo \
  -H "apikey: demo-api-key-change-me"

# 3. Configure webhook to point to n8n
curl -X POST http://localhost:8080/webhook/set/hospital-demo \
  -H "apikey: demo-api-key-change-me" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "enabled": true,
      "url": "http://n8n:5678/webhook/whatsapp-inbound",
      "events": ["MESSAGES_UPSERT"],
      "headers": { "apikey": "demo-webhook-secret-change-me" }
    }
  }'
```

---

## Demo script for the meeting

**Act 1 — Text message:**
Send "quero agendar uma consulta" → bot replies with fake confirmation (name, date, room number)

**Act 2 — Voice note:**
Record and send audio → transcriber processes it → bot replies based on detected intent

**Act 3 — Urgency:**
Send "emergência" → patient gets SAMU 192 safety message + admin phone receives WhatsApp alert

**Show Postgres:**
```sql
SELECT intent, push_name, text_body, created_at
FROM whatsapp_events ORDER BY created_at DESC LIMIT 10;
```

---

## Startup sequence

```bash
docker compose up -d postgres redis
# wait ~10s for postgres healthcheck
docker compose up -d evolution_api transcriber_api
docker compose up -d n8n

# verify
docker compose ps
curl http://localhost:3000/health
```

Then in n8n UI:
1. Create Postgres credential
2. Import workflow JSON
3. Activate workflow
4. Run Evolution API instance setup (curl commands above)
5. Smoke test with curl or real phone

---

## Verification

```bash
# transcriber mock works
curl -X POST http://localhost:3000/transcribe \
  -F "audio=@any_file.txt" -F "language=pt-BR"

# webhook reachable
curl -X POST http://localhost:5678/webhook/whatsapp-inbound \
  -H "Content-Type: application/json" \
  -H "apikey: demo-webhook-secret-change-me" \
  -d '{"event":"messages.upsert","instance":"hospital-demo","data":{"key":{"remoteJid":"5531988880000@s.whatsapp.net","fromMe":false,"id":"TEST001"},"pushName":"Maria","message":{"conversation":"quero agendar uma consulta"},"messageType":"conversation","messageTimestamp":1712750400}}'

# check db
docker exec -it $(docker compose ps -q postgres) \
  psql -U evolution -c "SELECT intent, text_body FROM whatsapp_events ORDER BY created_at DESC LIMIT 5;"
```
