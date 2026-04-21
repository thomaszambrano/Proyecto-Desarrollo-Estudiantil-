# Plan: Hospital Appointment Scheduling n8n Workflow

## Objective
Generate a complete, importable n8n workflow JSON file for a hospital appointment scheduling demo. Fresh project directory. No existing files.

## Deliverable
One primary file: `workflow_hospital_scheduler.json` in the working directory.

## Architecture Overview

**32 nodes total** across 5 layers:
1. Entry & Normalization (Webhook → Set → IF Audio → optional Transcribe)
2. AI Processing (AI Agent + OpenAI Chat Model → Code Parse)
3. Intent Router (Switch with 7 outputs)
4. Intent Branches (7 parallel lanes with IF validation, Postgres, Code formatting)
5. Response Merge (Set → Code → Respond to Webhook)

**No Evolution API. Webhook as abstract WhatsApp entry point.**

---

## Node Inventory (32 nodes)

| # | Name | Type | Position |
|---|------|------|----------|
| 1 | Webhook - Receive Message | `n8n-nodes-base.webhook` | [100, 300] |
| 2 | Set - Normalize Input | `n8n-nodes-base.set` | [300, 300] |
| 3 | IF - Is Audio Message | `n8n-nodes-base.if` | [500, 300] |
| 4 | HTTP Request - Transcribe Audio | `n8n-nodes-base.httpRequest` | [700, 180] |
| 4b | Set - Use Transcribed Text | `n8n-nodes-base.set` | [900, 180] |
| 5 | AI Agent - Classify Intent | `@n8n/n8n-nodes-langchain.agent` | [1100, 300] |
| 5a | OpenAI Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | [1100, 480] |
| 6 | Code - Parse AI JSON | `n8n-nodes-base.code` | [1300, 300] |
| 7 | Switch - Route Intent | `n8n-nodes-base.switch` | [1500, 300] |
| 8 | IF - Booking Fields Complete | `n8n-nodes-base.if` | [1700, 100] |
| 9 | Postgres - Get Available Slots | `n8n-nodes-base.postgres` | [1900, 60] |
| 10 | IF - Slots Available | `n8n-nodes-base.if` | [2100, 60] |
| 11 | Postgres - Insert Appointment | `n8n-nodes-base.postgres` | [2300, 20] |
| 12 | Code - No Slots Available | `n8n-nodes-base.code` | [2300, 180] |
| 13 | Code - Ask Missing Booking Fields | `n8n-nodes-base.code` | [1900, 200] |
| 14 | Code - Format Booking Confirmation | `n8n-nodes-base.code` | [2500, 20] |
| 15 | Postgres - Check Availability | `n8n-nodes-base.postgres` | [1700, 320] |
| 16 | IF - Has Availability Results | `n8n-nodes-base.if` | [1900, 320] |
| 17 | Code - Format Availability List | `n8n-nodes-base.code` | [2100, 320] |
| 18 | IF - Reschedule Fields Complete | `n8n-nodes-base.if` | [1700, 480] |
| 19 | Postgres - Find Appointment By Phone | `n8n-nodes-base.postgres` | [1900, 480] |
| 20 | IF - Appointment Exists | `n8n-nodes-base.if` | [2100, 480] |
| 21 | Postgres - Update Appointment | `n8n-nodes-base.postgres` | [2300, 440] |
| 21b | Code - Format Reschedule Confirmation | `n8n-nodes-base.code` | [2500, 440] |
| 22 | IF - Cancel Fields Present | `n8n-nodes-base.if` | [1700, 640] |
| 23 | Postgres - Find For Cancellation | `n8n-nodes-base.postgres` | [1900, 640] |
| 24 | Postgres - Cancel Appointment | `n8n-nodes-base.postgres` | [2100, 640] |
| 25 | Code - Format Cancellation | `n8n-nodes-base.code` | [2300, 640] |
| 26 | Postgres - Get Specialties | `n8n-nodes-base.postgres` | [1700, 800] |
| 27 | Code - Format Specialties | `n8n-nodes-base.code` | [1900, 800] |
| 28 | Code - Human Handoff Response | `n8n-nodes-base.code` | [1700, 960] |
| 29 | Code - Unknown Intent Response | `n8n-nodes-base.code` | [1700, 1100] |
| 30 | Set - Prepare Final Response | `n8n-nodes-base.set` | [2700, 300] |
| 31 | Code - Build HTTP Response | `n8n-nodes-base.code` | [2900, 300] |
| 32 | Respond to Webhook | `n8n-nodes-base.respondToWebhook` | [3100, 300] |

---

## Connection Map

```
1 → 2 → 3
3 [true] → 4 → 4b → 5
3 [false] → 5
5 (AI) ← 5a (sub-node via ai_languageModel)
5 → 6 → 7

Switch 7 outputs:
  [0] book_appointment       → 8
  [1] check_availability     → 15
  [2] reschedule_appointment → 18
  [3] cancel_appointment     → 22
  [4] ask_specialties        → 26
  [5] human_handoff          → 28
  [6] fallback               → 29

book_appointment branch:
  8 [true] → 9 → 10 [true] → 11 → 14 → 30
  8 [false] → 13 → 30
  10 [false] → 12 → 30

check_availability branch:
  15 → 16 [true] → 17 → 30
  16 [false] → 12 → 30

reschedule branch:
  18 [true] → 19 → 20 [true] → 21 → 21b → 30
  18 [false] → 13 → 30
  20 [false] → 29 → 30

cancel branch:
  22 [true] → 23 → 24 → 25 → 30
  22 [false] → 13 → 30

ask_specialties:
  26 → 27 → 30

handoff:
  28 → 30

unknown:
  29 → 30

Final:
  30 → 31 → 32
```

---

## SQL Queries

### A. Check Availability (nodes 9, 15)
```sql
SELECT id, specialty, doctor_name, slot_date, slot_time
FROM available_slots
WHERE is_available = true AND specialty ILIKE $1 AND slot_date = $2::date
ORDER BY slot_time ASC LIMIT 10;
```

### B. Insert Appointment with atomic slot reservation (node 11)
```sql
WITH slot AS (
  SELECT id, doctor_name, slot_date, slot_time FROM available_slots
  WHERE specialty ILIKE $4 AND is_available = true AND slot_date = $5::date
  ORDER BY slot_time ASC LIMIT 1
),
updated_slot AS (
  UPDATE available_slots SET is_available = false
  WHERE id = (SELECT id FROM slot)
  RETURNING id, doctor_name, slot_date, slot_time
)
INSERT INTO appointments (patient_name, phone, email, specialty, doctor_name, appointment_date, appointment_time, status, created_at)
SELECT $1, $2, $3, $4, updated_slot.doctor_name, updated_slot.slot_date, updated_slot.slot_time, 'confirmed', NOW()
FROM updated_slot
RETURNING id, patient_name, specialty, doctor_name, appointment_date, appointment_time, status;
```

### C. Find Appointment by Phone (nodes 19, 23)
```sql
SELECT id, patient_name, phone, specialty, doctor_name, appointment_date, appointment_time, status
FROM appointments WHERE phone = $1 AND status NOT IN ('cancelled')
ORDER BY appointment_date DESC LIMIT 1;
```

### D. Reschedule Appointment (node 21)
```sql
WITH new_slot AS (
  SELECT id, doctor_name, slot_date, slot_time FROM available_slots
  WHERE specialty ILIKE (SELECT specialty FROM appointments WHERE id = $1)
    AND is_available = true AND slot_date = $2::date
  ORDER BY slot_time ASC LIMIT 1
),
released_slot AS (
  UPDATE available_slots SET is_available = true
  WHERE slot_date = (SELECT appointment_date FROM appointments WHERE id = $1)
    AND slot_time = (SELECT appointment_time FROM appointments WHERE id = $1)
  RETURNING id
),
booked_slot AS (
  UPDATE available_slots SET is_available = false
  WHERE id = (SELECT id FROM new_slot)
  RETURNING id, doctor_name, slot_date, slot_time
)
UPDATE appointments SET
  appointment_date = (SELECT slot_date FROM booked_slot),
  appointment_time = (SELECT slot_time FROM booked_slot),
  doctor_name = (SELECT doctor_name FROM booked_slot),
  status = 'rescheduled'
WHERE id = $1
RETURNING id, patient_name, specialty, doctor_name, appointment_date, appointment_time, status;
```

### E. Cancel Appointment (node 24)
```sql
WITH cancelled AS (
  UPDATE appointments SET status = 'cancelled'
  WHERE id = $1 AND status NOT IN ('cancelled')
  RETURNING id, patient_name, specialty, doctor_name, appointment_date, appointment_time
),
released AS (
  UPDATE available_slots SET is_available = true
  WHERE slot_date = (SELECT appointment_date FROM cancelled)
    AND slot_time = (SELECT appointment_time FROM cancelled)
    AND specialty ILIKE (SELECT specialty FROM cancelled)
  RETURNING id
)
SELECT c.id, c.patient_name, c.specialty, c.doctor_name, c.appointment_date, c.appointment_time, 'cancelled' AS status FROM cancelled c;
```

### F. Get Specialties (node 26)
```sql
SELECT DISTINCT specialty FROM available_slots WHERE is_available = true ORDER BY specialty ASC;
```

---

## AI System Prompt (condensed)

- Bilingual (Spanish-focused) intent classifier + entity extractor
- Returns ONLY valid JSON, no markdown
- Today's date injected via `{{ $now.format('YYYY-MM-DD') }}`
- Normalizes Spanish medical terms to standard specialty names
- 7 intents: book_appointment, check_availability, reschedule_appointment, cancel_appointment, ask_specialties, human_handoff, unknown
- Output schema: intent, patient_name, phone, email, specialty, preferred_date, preferred_time_range, doctor_name

---

## Credentials Required

| Credential | Type | Used By |
|---|---|---|
| PostgreSQL Hospital | `postgres` | All 6 Postgres nodes |
| OpenAI API | `openAiApi` | OpenAI Chat Model sub-node |

---

## Implementation Steps

1. Write the complete `workflow_hospital_scheduler.json` with all 32 nodes
2. Include proper `connections` object mapping all node outputs
3. Ensure AI Agent has correct sub-node connector for the OpenAI Chat Model
4. Use placeholder credential IDs (e.g., `"PostgreSQL Hospital"`, `"OpenAI API"`) that user maps after import
5. Include UUID-style node IDs for n8n compatibility

---

## Verification

After user imports the JSON into n8n:
1. Go to Credentials → create "PostgreSQL Hospital" and "OpenAI API"
2. Run the DDL SQL to create the two tables
3. Seed 10+ rows in `available_slots`
4. Test each intent via curl POST to the Webhook URL:
   - `{"from":"+573001234567","body":"Quiero agendar con cardiologia mañana","type":"text"}`
   - `{"from":"+573001234567","body":"¿Qué especialidades tienen?","type":"text"}`
   - `{"from":"+573001234567","body":"Cancela mi cita, soy Juan Pérez","type":"text"}`
5. Verify Postgres tables have correct rows after booking/cancellation

---

## WhatsApp Provider Adaptation

To connect to a real WhatsApp provider later, replace or augment Node 1 (Webhook) with the provider's trigger node. The payload contract expected by Node 2 is:
- `from` → sender phone
- `body` → message text
- `type` → "text" or "audio"
- `audioUrl` → (if audio) URL to audio file

No other nodes need modification.
