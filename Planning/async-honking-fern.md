# PQRSD Medellín — Tech Stack Finalization & Development Guide
## OmegaHack 2026 — Grupo NOVA / EAFIT

---

## Current Stack (Validated — Keep All)

| Layer | Technology | Version |
|---|---|---|
| Backend | Django | 4.2 |
| Language | Python | 3.11 |
| Database | PostgreSQL | 15 |
| AI model | Google Gemini 1.5 Flash | free tier |
| AI client | google-generativeai | 0.7.2 |
| Containerization | Docker + Docker Compose | — |
| Frontend CSS | Bootstrap 5.3.3 | CDN |
| Frontend icons | Bootstrap Icons 1.11.3 | CDN |
| Static files | WhiteNoise | 6.7 |
| Production server | Gunicorn | 22.0 (not wired yet) |
| PDF generation | ReportLab | 4.2.2 (not wired yet) |
| Forms | django-crispy-forms + crispy-bootstrap5 | — |
| Environment | python-decouple | 3.8 |

**Add (no install needed — CDN):**
- Chart.js 4.4.0 — analytics charts in dashboard

**Add (for deployment):**
- Railway.app or Render.com — free tier cloud hosting

**Do NOT add:** Celery, Redis, Django REST Framework, n8n, any paid service.

---

## Gaps Found

1. **Gunicorn not wired** in `docker-compose.yml` — still using `runserver`
2. **No tests** — `manage.py test` runs zero tests
3. **No charts** in dashboard — stat data exists but not visualized
4. **PDF view missing** — ReportLab installed but unused
5. **No BITACORA.md** — mandatory 5 hitos for 20% Innovation pillar
6. **No cloud deployment** — demo risk if local setup fails
7. **No formal response model** — `RespuestaPQRSD` missing (only `observaciones_funcionario`)
8. **No response drafting AI** — only 2 Gemini capabilities shown (could have 3)

---

## Step-by-Step Development Guide

### Step 1 — Fix Production Server (Pillar 1: Arquitectura)

**File:** `docker-compose.yml`

Change the `web` service `command:` from `python manage.py runserver 0.0.0.0:8000` to:
```
gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 2
```

**File:** `Dockerfile`

Before the final `CMD`, add:
```dockerfile
RUN SECRET_KEY=build-placeholder python manage.py collectstatic --noinput
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "2"]
```

---

### Step 2 — Create BITACORA.md (Pillar 4: Innovación + Docs — 20 points)

**File:** `BITACORA.md` at project root

Document 5 milestones. Structure each hito with: date, what was built, key decisions made, challenges.

- **Hito 1:** Diseño del modelo de datos y arquitectura de apps Django (sin Celery, SLA en memoria)
- **Hito 2:** Componente A — Base de conocimiento: 26 dependencias, banco de precedentes, seeder idempotente
- **Hito 3:** Componente B — Integración Gemini (clasificación automática) con patrón Human-in-the-Loop. Cumplimiento Ley 1755/2015. Fallback a `_clasificacion_simulada()`
- **Hito 4:** Componente C — Síntesis en 3 capas (resumen ejecutivo / datos estructurados / análisis jurídico) con JSONField
- **Hito 5:** Dashboard de funcionarios con alertas SLA, filtros multi-criterio, y ciclo de vida completo de PQRSD

---

### Step 3 — Add Chart.js Analytics (Pillar 3: UX)

**File:** `apps/funcionarios/views.py`

Add to the `stats` dict in `dashboard()`:
```python
from django.db.models import Count

tipo_counts = PQRSD.objects.values('tipo').annotate(total=Count('tipo'))
canal_counts = PQRSD.objects.values('canal_entrada').annotate(total=Count('canal_entrada'))
stats['tipo_labels'] = list(t['tipo'] for t in tipo_counts)
stats['tipo_data'] = list(t['total'] for t in tipo_counts)
stats['canal_labels'] = list(c['canal_entrada'] for c in canal_counts)
stats['canal_data'] = list(c['total'] for c in canal_counts)
```

**File:** `templates/funcionarios/dashboard.html`

Add Chart.js via CDN in `{% block extra_js %}`:
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
```

Add two `<canvas>` elements in a Bootstrap row with `col-md-6` cards, and wire them with `new Chart(...)` calls using the `stats` data from context (serialize with `|safe` filter).

A third chart showing SLA breakdown (on time / alerta / vencida) using the existing `stats.alertas` and `stats.vencidas` values completes the analytics section.

---

### Step 4 — Add PDF Export (Pillar 2: Impacto/Negocio)

**File:** `apps/funcionarios/views.py`

Add a `generar_pdf(request, pk)` view using ReportLab:
```python
from django.http import FileResponse
import io
from reportlab.pdfgen import canvas as rl_canvas
from reportlab.lib.pagesizes import A4

@login_required
def generar_pdf(request, pk):
    pqrsd = get_object_or_404(PQRSD, pk=pk)
    buffer = io.BytesIO()
    p = rl_canvas.Canvas(buffer, pagesize=A4)
    # Draw: radicado, tipo, canal, fecha, clasificacion, sintesis, SLA, disclaimer
    p.save()
    buffer.seek(0)
    return FileResponse(buffer, as_attachment=True, filename=f"{pqrsd.radicado}.pdf")
```

**File:** `apps/funcionarios/urls.py`

Add: `path('pqrsd/<int:pk>/pdf/', views.generar_pdf, name='generar_pdf')`

**File:** `templates/funcionarios/detalle_pqrsd.html`

Add button:
```html
<a href="{% url 'funcionarios:generar_pdf' pqrsd.pk %}" class="btn btn-outline-dark">Descargar PDF</a>
```

---

### Step 5 — Write Targeted Tests (Pillar 1: Arquitectura)

**File:** `apps/pqrsd/tests.py`

Write 4 tests:
1. `test_radicado_generado_automaticamente` — assert `radicado.startswith('MDE-')`
2. `test_fecha_limite_peticion_info_10_dias_habiles` — assert `fecha > date.today()`
3. `test_en_alerta_cuando_3_dias_o_menos` — PQRSD with `fecha_limite = today + 2 days`
4. `test_vencida_cuando_fecha_limite_pasada` — PQRSD with `fecha_limite = today - 1 day`

**File:** `apps/clasificacion/tests.py`

Write 1 test:
1. `test_fallback_retorna_estructura_valida` — call `_clasificacion_simulada()` and assert returned dict has `tipo_sugerido` and `confianza` keys

Run: `docker compose exec web python manage.py test`

---

### Step 6 — Add Pagination to Dashboard (Pillar 3: UX)

**File:** `apps/funcionarios/views.py`

Add after filter logic:
```python
from django.core.paginator import Paginator
paginator = Paginator(pqrsds, 15)
page_obj = paginator.get_page(request.GET.get('page'))
```
Pass `page_obj` to context. In the template, replace `{% for p in pqrsds %}` with `{% for p in page_obj %}` and add Bootstrap pagination controls below the table.

---

### Step 7 — Add RespuestaPQRSD Model (Pillar 2: Impacto/Negocio)

**File:** `apps/pqrsd/models.py`

Add:
```python
class RespuestaPQRSD(models.Model):
    pqrsd = models.OneToOneField(PQRSD, on_delete=models.CASCADE, related_name='respuesta')
    texto_respuesta = models.TextField()
    firmado_por = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    fecha_respuesta = models.DateTimeField(auto_now_add=True)
    basada_en_precedente = models.ForeignKey(
        'conocimiento.PrecedenteRespuesta', null=True, blank=True, on_delete=models.SET_NULL
    )
    generada_con_ia = models.BooleanField(default=False)
```

Add a "Redactar respuesta" view in `apps/funcionarios/` that pre-fills the textarea with `precedente.respuesta_base`, saves as `RespuestaPQRSD` on submit, and sets `pqrsd.estado = 'respondida'`.

Run `makemigrations` and `migrate` after.

---

### Step 8 — Add AI-Assisted Response Drafting (Pillar 1: Arquitectura + IA)

**File:** `apps/clasificacion/gemini_respuesta.py` (new file — follow the same pattern as `gemini_service.py`)

Add a fourth Gemini call: given `SintesisPQRSD` and matched `PrecedenteRespuesta.respuesta_base`, generate a draft formal response in Colombian government legal tone. The funcionario always edits and signs before saving — same HITL pattern as classification. This brings the AI touchpoints to 4 (classification, synthesis, legal layer, response drafting).

---

### Step 9 — Deploy to Cloud (Pillar 5: Pitch)

**Recommended: Railway.app** (free tier, native Docker Compose support, PostgreSQL add-on)

Steps:
1. Push code to a GitHub repo
2. Create account at railway.app, connect the repo
3. Add a PostgreSQL service in the Railway dashboard
4. Set environment variables: `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS=<railway-domain>`, `GEMINI_API_KEY`, `DB_NAME/USER/PASSWORD/HOST/PORT` from Railway's PostgreSQL plugin
5. Deploy — Railway builds from Dockerfile
6. Run `python manage.py migrate` and `python manage.py seed_data` via Railway shell

Alternative: **Render.com** free tier (create `render.yaml` config file).

---

### Step 10 — Pre-Demo Checklist (Pillar 5: Pitch)

- Run `docker compose exec web python manage.py seed_data` — confirm 10 PQRSDs and 3 users
- Set `GEMINI_API_KEY` and pre-generate at least 2 real Gemini classifications + syntheses
- Test the 2-minute demo path:
  1. Home → Radicar → submit → show radicado
  2. Login as `enlace1` → Dashboard → Clasificar → validate → show estado change
  3. Generar síntesis → show 3 layers → Download PDF
- Prepare a 1-slide architecture diagram: Ciudadano → Portal Web → Django → Gemini API → Funcionario (Human Validation) → Conocimiento → Respuesta

---

## Rubric Coverage Summary

| Pillar (20% each) | Key Features | Steps |
|---|---|---|
| Arquitectura + IA | Gemini HITL (3→4 capabilities), graceful degradation, tests, Gunicorn | 1, 5, 8 |
| Impacto/Negocio | Ley 1755/2015 compliance, 26 departments, SLA, PDF, RespuestaPQRSD | 4, 7 |
| UX | Chart.js analytics, pagination, citizen portal, SLA color coding | 3, 6 |
| Innovación + Docs | BITACORA.md 5 hitos, CLAUDE.md, 3-layer synthesis | 2 |
| Pitch | Cloud deployment, pre-loaded demo data, architecture diagram | 9, 10 |

---

## Critical Files

| File | Steps Affected |
|---|---|
| `docker-compose.yml` | Step 1 |
| `Dockerfile` | Step 1 |
| `BITACORA.md` (new) | Step 2 |
| `apps/funcionarios/views.py` | Steps 3, 4, 6, 7 |
| `templates/funcionarios/dashboard.html` | Steps 3, 6 |
| `templates/funcionarios/detalle_pqrsd.html` | Step 4 |
| `apps/funcionarios/urls.py` | Steps 4, 7 |
| `apps/pqrsd/models.py` | Step 7 |
| `apps/pqrsd/tests.py` (new) | Step 5 |
| `apps/clasificacion/tests.py` (new) | Step 5 |
| `apps/clasificacion/gemini_respuesta.py` (new) | Step 8 |

---

## Verification

After completing all steps, verify end-to-end:

```bash
# Build and start
docker compose up --build -d

# Migrate and seed
docker compose exec web python manage.py migrate
docker compose exec web python manage.py seed_data

# Run tests
docker compose exec web python manage.py test

# Check app at http://localhost:8090
# Login: enlace1 / pqrsd2026
```

Confirm: charts render in dashboard, PDF downloads work, tests pass (green), Gemini classification + synthesis generate successfully with API key set.
