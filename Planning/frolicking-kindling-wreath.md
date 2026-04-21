# Plan: Sistema de Evaluación Inteligente de Propuestas Estudiantiles — EAFIT

**Contexto:** Proyecto desde cero en `/Users/thomasosorio/Documents/Eafit DE`
**Uso:** Producto con usuarios reales (administrativos de EAFIT)
**Input:** PDFs institucionales + PDFs de propuestas estudiantiles
**Infraestructura:** Docker Compose local → cloud después

---

## 1. Entendimiento del Problema

### Problema
Los administrativos evalúan manualmente propuestas estudiantiles contra reglamentos PDF. El proceso es lento, inconsistente entre evaluadores y sin trazabilidad documentada.

**El sistema es un asistente de primer filtro, no un decisor autónomo.** El humano siempre firma la decisión final.

### Actores
| Actor | Necesidad |
|---|---|
| Administrativo evaluador | Ver dictamen estructurado con citas, aprobar/rechazar/ajustar |
| Coordinador académico | Auditar historial, ver métricas de aprobación |
| Admin del sistema | Subir nuevos documentos base, gestionar criterios |
| Estudiante | Fuera del MVP (no tiene acceso directo) |

### Entradas → Procesos → Salidas
```
ENTRADAS
  ├─ Documentos base: PDFs de reglamentos, criterios, políticas (indexados una vez)
  └─ Propuesta: PDF subido por el administrativo

PROCESOS
  1. Ingesta documentos base → chunking → embeddings → pgvector
  2. Extracción de criterios estructurados → PostgreSQL (revisión humana antes de activar)
  3. Parseo propuesta → chunking → búsqueda semántica por criterio
  4. Evaluación por criterio: RAG + LLM con structured output + citas obligatorias
  5. Scoring determinístico + dictamen final
  6. Generación de reporte

SALIDAS
  ├─ JSON de evaluación con score por dimensión, citas textuales, recomendaciones
  ├─ Reporte HTML/PDF para expediente del administrativo
  └─ Registro auditado en base de datos
```

---

## 2. Arquitectura: RAG + Extracción Estructurada + Pipeline Secuencial

**Decisión clave: NO usar agentes LangGraph en el MVP.** El flujo es lineal y predecible. Los agentes añaden complejidad e indeterminismo sin beneficio funcional cuando no hay bifurcaciones dinámicas.

**Decisión clave: NO usar LangChain como orquestador.** Se usa solo `langchain-text-splitters` para chunking (módulo bien testeado). El resto es Python puro con clases explícitas.

```
PIPELINE DE INGESTA (one-time / actualizaciones)
─────────────────────────────────────────────────────────────────
  PDFs base → pdfplumber → Chunker → text-embedding-3-small → pgvector
                                │
                                └→ LLM extrae criterios estructurados
                                              │
                                              ▼
                                        extracted_criteria (Postgres)
                                        ← revisión humana antes de activar

PIPELINE DE EVALUACIÓN (por propuesta)
─────────────────────────────────────────────────────────────────
  PDF propuesta → pdfplumber → chunks + embeddings
       │
       ▼
  Para cada criterio en extracted_criteria:
    1. Query semántica → top-5 chunks de propuesta
    2. Fetch chunks del doc base que definen el criterio
    3. LLM call (Claude 3.5 Sonnet, T=0, JSON mode):
       Input: criterio + fragmentos propuesta + fragmentos doc base
       Output: {status, score, evidence_from_proposal, evidence_from_base_doc, reasoning, recommendation}
    │
    ▼
  Aggregator (lógica determinística):
    - Si criterio requerido = no_cumple → RECHAZADO
    - Score ≥ 0.80 → APROBADO
    - Score ≥ 0.60 → CONDICIONADO
    - Score < 0.60 → RECHAZADO
    │
    ▼
  evaluation_results (Postgres) + Langfuse trace
    │
    ▼
  Report Generator → HTML/PDF para administrativo
```

---

## 3. Stack Tecnológico (MVP)

| Categoría | Herramienta | Razón |
|---|---|---|
| Backend | **FastAPI 0.115+** | Async nativo, Pydantic v2, ideal para LLM pipelines |
| LLM evaluación | **Claude 3.5 Sonnet** | Mejor en extracción estructurada y seguimiento de instrucciones negativas (no alucinaciones) |
| LLM embeddings | **text-embedding-3-small (OpenAI)** | 1536 dims, costo bajo, bien soportado |
| Vector DB | **pgvector sobre PostgreSQL 16** | Un solo servicio, backups unificados, suficiente para <100k chunks |
| PDF parsing | **pdfplumber 0.11+** | Preserva tablas como markdown sin API externa |
| Text splitting | **langchain-text-splitters** | Solo este módulo, bien testeado |
| ORM + migraciones | **SQLAlchemy 2.0 + Alembic** | Estándar, tipado, versionado |
| Almacenamiento PDFs | **MinIO** (Docker) | S3-compatible, completamente local |
| Observabilidad LLM | **Langfuse** (self-hosted Docker) | Open source, trazabilidad completa, sin enviar data a terceros |
| Frontend | **Next.js 14 App Router + Tailwind + shadcn/ui** | Panel de administrativos |
| Contenerización | **Docker Compose** | Entorno local reproducible |

---

## 4. Modelo de Datos (tablas clave)

```
base_documents          PDFs institucionales subidos
  id, name, file_path (MinIO), file_hash, document_type, is_active, version

document_chunks         Fragmentos indexados con embeddings
  id, document_id, content, content_type (text|table|list), page_number,
  section_title, embedding VECTOR(1536), token_count, metadata JSONB

extracted_criteria      Criterios estructurados extraídos de docs base
  id, document_id, dimension, code, description, evaluation_hint,
  is_required, weight, is_active

proposals               PDFs de propuestas estudiantiles
  id, student_name, student_id, title, program, file_path, raw_text,
  status (pending|processing|evaluated|error), uploaded_by

evaluation_results      Resultado completo de la evaluación
  id, proposal_id, overall_status, overall_score, scores_by_dim JSONB,
  criteria_results JSONB, summary, admin_notes, admin_decision,
  reviewed_by, llm_model, llm_cost_usd, evaluation_ms

review_logs             Auditoría evento por evento
  id, evaluation_id, criterion_id, event_type, payload JSONB, created_at

users                   Administrativos del sistema
  id, email, name, role (evaluator|coordinator|admin)
```

---

## 5. Estrategia Anti-Alucinación

1. **Grounding forzado en prompt:** "Tu evidencia debe provenir EXCLUSIVAMENTE de los fragmentos proporcionados"
2. **Structured outputs con JSON schema:** El LLM no puede divagar fuera del schema definido
3. **Citas numéricas obligatorias:** Evidence referencia `[1]`, `[2]` etc. verificables contra chunk_ids reales
4. **Temperatura = 0.0** para todas las evaluaciones
5. **Verificación post-proceso:** Si `status=cumple` pero `evidence=[]` → flag automático para revisión humana
6. **Fallback a `no_aplica`:** Si JSON inválido o incoherente → criterio marcado como "requiere revisión"
7. **Criterios requeridos son determinísticos:** Su incumplimiento nunca pasa por el LLM, es lógica de código

---

## 6. Schema de Salida del Sistema

```json
{
  "evaluation_id": "uuid",
  "verdict": {
    "status": "condicionado",   // aprobado | condicionado | rechazado | incompleto
    "overall_score": 0.72
  },
  "scores_by_dimension": {
    "pertinencia":   {"score": 0.85, "weight": 0.30, "criteria_met": 3, "criteria_count": 4},
    "viabilidad":    {"score": 0.60, "weight": 0.25, "criteria_met": 2, "criteria_count": 3},
    "metodologia":   {"score": 0.75, "weight": 0.25, "criteria_met": 3, "criteria_count": 4},
    "impacto":       {"score": 0.65, "weight": 0.20, "criteria_met": 1, "criteria_count": 2}
  },
  "criteria_results": [
    {
      "criterion_code": "C2.3",
      "status": "parcialmente",          // cumple | parcialmente | no_cumple | no_aplica
      "score": 0.5,
      "reasoning": "...",
      "evidence_from_proposal":  [{"text": "...", "chunk_id": "uuid", "page": 8}],
      "evidence_from_base_doc":  [{"text": "...", "chunk_id": "uuid", "document_name": "...", "page": 12}],
      "recommendation": "Incluir hitos intermedios con fechas y responsables"
    }
  ],
  "blocking_criteria_failed": [],
  "recommendations": ["..."],
  "summary": "Texto narrativo generado por LLM...",
  "metadata": {
    "llm_model": "claude-3-5-sonnet-20241022",
    "evaluation_ms": 4320,
    "estimated_cost_usd": 0.087
  }
}
```

---

## 7. Estructura del Proyecto

```
/Users/thomasosorio/Documents/Eafit DE/
├── docker-compose.yml              # PostgreSQL+pgvector, MinIO, Langfuse, backend, frontend
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app + routers
│   │   ├── config.py               # Settings desde .env
│   │   ├── models/
│   │   │   ├── db.py               # SQLAlchemy models
│   │   │   └── schemas.py          # Pydantic schemas (EvaluationResult, etc.)
│   │   ├── ingestion/
│   │   │   ├── pdf_parser.py       # pdfplumber: texto + tablas
│   │   │   ├── chunker.py          # langchain-text-splitters wrapper
│   │   │   └── embedder.py         # OpenAI embeddings + pgvector upsert
│   │   ├── evaluation/
│   │   │   ├── pipeline.py         # Orquestador principal del flujo
│   │   │   ├── retriever.py        # Búsqueda semántica en pgvector
│   │   │   ├── evaluator.py        # LLM call por criterio (Claude)
│   │   │   ├── aggregator.py       # Scoring determinístico + dictamen
│   │   │   └── report.py           # Generación HTML/PDF del reporte
│   │   ├── criteria/
│   │   │   └── extractor.py        # LLM extrae criterios de doc base
│   │   ├── api/
│   │   │   ├── proposals.py        # POST /proposals, GET /proposals/{id}
│   │   │   ├── evaluations.py      # GET /evaluations/{id}, PATCH /evaluations/{id}/decision
│   │   │   └── documents.py        # POST /documents (admin)
│   │   └── db/
│   │       └── session.py          # SQLAlchemy session factory
│   ├── alembic/
│   │   └── versions/001_initial_schema.py
│   ├── tests/
│   │   ├── test_pipeline.py
│   │   └── test_evaluator.py
│   └── requirements.txt
└── frontend/
    └── (Next.js 14 App Router - Fase 2)
```

---

## 8. Roadmap por Fases

### Fase 1: Demo funcional
**Objetivo:** Flujo end-to-end demostrable con PDFs reales de EAFIT.

- [ ] Docker Compose: PostgreSQL+pgvector + MinIO + backend
- [ ] Modelo de datos + migraciones Alembic
- [ ] Pipeline de ingesta: PDF → chunks → embeddings → pgvector
- [ ] Criterios cargados **manualmente** en DB (no extracción automática aún)
- [ ] Pipeline de evaluación: propuesta PDF → score por criterio → JSON
- [ ] Endpoint `POST /proposals` + `GET /evaluations/{id}`
- [ ] Script CLI para subir propuesta y ver resultado en terminal
- [ ] Langfuse Docker para ver traces de LLM

**Criterio de éxito:** Subir PDF real → recibir JSON con veredicto y citas en < 90 segundos.

### Fase 2: MVP usable en producción
- [ ] Extracción automática de criterios + UI de revisión humana
- [ ] Frontend Next.js: subir propuesta, ver evaluación, firmar decisión
- [ ] Autenticación JWT (usuarios administrativos)
- [ ] Procesamiento asíncrono (background tasks o Celery)
- [ ] Generación de reporte PDF exportable
- [ ] Tests de integración del pipeline
- [ ] Configuración de umbrales por programa

### Fase 3: Escalabilidad (post-MVP)
- [ ] Feedback loop: admin corrige evaluación → mejora el sistema
- [ ] Multi-tenancy por programa académico
- [ ] Deploy cloud (Railway o GCP)
- [ ] Integración con sistema académico EAFIT
- [ ] Dashboard métricas para coordinadores
- [ ] Re-evaluación automática al cambiar documentos base

---

## 9. Riesgos Críticos

| Riesgo | Mitigación |
|---|---|
| PDFs escaneados (imágenes, no texto) | Validar en Fase 1 con PDFs reales; agregar OCR (pytesseract) si necesario |
| Criterios mal extraídos por LLM | Fase 1 usa criterios manuales; extracción automática solo en Fase 2 con revisión humana |
| LLM aprueba criterio sin evidencia | Post-proceso: `evidence=[]` + `status=cumple` → flag automático para revisión |
| Datos sensibles de estudiantes en API cloud | Documentar política de datos; evaluar anonimización antes de enviar al LLM |
| Administrativos no confían en el sistema | Siempre mostrar citas textuales verificables; humano siempre firma la decisión final |
| Latencia alta (>2 min) | Paralelizar evaluación de criterios independientes; procesamiento asíncrono |

---

## 10. Archivos Críticos para Implementación

| Archivo | Por qué es crítico |
|---|---|
| `docker-compose.yml` | Primer archivo a crear; define todo el entorno |
| `backend/app/evaluation/pipeline.py` | Orquestador central; todo el flujo pasa por aquí |
| `backend/app/models/schemas.py` | Pydantic schemas; contrato entre capas y validación de LLM output |
| `backend/app/ingestion/pdf_parser.py` | Punto de entrada de todos los documentos; errores aquí se propagan a todo |
| `backend/alembic/versions/001_initial_schema.py` | Base de toda la persistencia |
| `backend/app/evaluation/evaluator.py` | LLM call por criterio; prompt anti-alucinación |

---

## Verificación End-to-End

1. `docker compose up` → todos los servicios levantan sin errores
2. Correr migración Alembic → tablas creadas correctamente
3. Script de ingesta con PDF real de EAFIT → chunks en pgvector verificables
4. Cargar 3-5 criterios manualmente en `extracted_criteria`
5. `POST /proposals` con PDF de propuesta real → job procesado
6. `GET /evaluations/{id}` → JSON con:
   - `overall_status` no vacío
   - `criteria_results` con `evidence_from_proposal` citando texto real del PDF
   - `evidence_from_base_doc` citando texto del reglamento
7. Verificar trace en Langfuse: cada LLM call visible con input/output completo
8. Verificar que un criterio `is_required=true` con `no_cumple` produce `overall_status=rechazado`

---

**Recomendación antes de escribir código:** Sesión de 2 horas con un administrativo real de EAFIT, con 3 propuestas estudiantiles reales y los documentos de reglamento. Esa sesión define los criterios de la Fase 1 y el formato del reporte. Sin eso, se construye sobre suposiciones.
