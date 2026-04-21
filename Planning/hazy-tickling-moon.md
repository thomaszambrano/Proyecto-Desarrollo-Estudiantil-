# Top 5 UX Improvements — PQRSD Medellín Frontend

## Context

`/Users/thomasosorio/Documents/Hackaton/frontend/src` is the React 19 + TS + Tailwind v4 SPA for a government PQRSD portal (Medellín). It serves two audiences with very different needs:

- **Citizens** (non-technical, may be stressed, may be filing a formal complaint): HomePage, SubmitPage (4-step wizard), StatusPage, ConfirmationPage.
- **Staff** (enlaces PQRSD + asesores jurídicos, high-volume daily use): LoginPage, DashboardPage, InboxPage, PqrsdListPage, PqrsdDetailPage.

A pass through all 9 pages surfaced issues that actively break rendering, leak credentials, confuse error/success feedback, and block keyboard/assistive-tech users. The five below are ranked by **user impact × fix effort** — #1 is a silent visual bug hitting every page; #5 is a trust/security regression on the login screen.

---

## 1. Fix broken Tailwind arbitrary-color syntax (silent rendering failure, project-wide)

**Severity:** CRITICAL — visuals degrade silently in v4. **Impact:** both audiences.

Tailwind v4 requires the opacity modifier *outside* the brackets: `bg-[#HEX]/OPACITY`, not `bg-[#HEX/OPACITY]`. The codebase mixes both, and the wrong form emits no class at all. Hero glow, card backdrops, border tints, and hover states disappear.

**Examples to fix (grep `\[#[0-9A-Fa-f]+/`):**
- `src/pages/citizen/HomePage.tsx` — `bg-[#06E3C6/8]`, `border-[#06E3C6/25]`, `from-[#00a859/25]`
- `src/pages/citizen/SubmitPage.tsx` — step indicator glow rings
- `src/pages/staff/DashboardPage.tsx` — stat card accent backgrounds
- `src/pages/staff/PqrsdDetailPage.tsx` — AI classification result card
- `src/components/layout/*` — nav/shell tint layers

**Correct form:**
```tsx
// ❌ renders nothing
<div className="bg-[#06E3C6/8] border-[#06E3C6/25]" />
// ✅ correct v4 syntax
<div className="bg-[#06E3C6]/8 border-[#06E3C6]/25" />
```

**Recommended fix:** one-shot codemod:
```bash
rg -l '\[#[0-9A-Fa-f]{3,8}/\d+\]' frontend/src \
  | xargs sd '\[(#[0-9A-Fa-f]{3,8})/(\d+)\]' '[$1]/$2'
```
Then visually QA HomePage hero + DashboardPage cards.

---

## 2. Accessibility layer across citizen + staff flows (WCAG 2.2 AA)

**Severity:** HIGH — currently fails keyboard-only and screen-reader audits. Required for `.gov.co` portals.

Concrete gaps found:

### 2a. Async result regions have no live announcement
`src/pages/citizen/StatusPage.tsx` (radicado search result) and `src/pages/staff/InboxPage.tsx` (filtered list) swap content without telling assistive tech.
```tsx
// StatusPage.tsx — wrap the result block
<section
  aria-live="polite"
  aria-busy={isFetching}
  aria-label="Resultado de consulta de radicado"
>
  {data ? <StatusTimeline {...data} /> : <EmptyState />}
</section>
```

### 2b. Icon-only buttons use `title`, not `aria-label`
`src/pages/citizen/ConfirmationPage.tsx` copy-radicado button:
```tsx
// ❌ title only
<button title="Copiar"><Copy /></button>
// ✅
<button aria-label="Copiar número de radicado" onClick={copy}>
  <Copy aria-hidden="true" />
</button>
```
Same pattern in `PqrsdDetailPage.tsx` (back arrow, status chevrons) and `InboxPage.tsx` (channel filter dots).

### 2c. Custom radios/toggles missing visible focus
`src/pages/citizen/SubmitPage.tsx` step 1 PQRSD-type cards are `<div onClick>` with no `role="radio"`, `tabIndex`, or focus ring. Convert:
```tsx
<label className="... focus-within:ring-2 focus-within:ring-[#00a859] cursor-pointer">
  <input type="radio" name="tipo" value={t.value} className="sr-only peer" />
  <div className="peer-checked:border-[#00a859] peer-focus-visible:ring-2 ...">
    {t.label}
  </div>
</label>
```

### 2d. Form autocomplete + inputmode
`SubmitPage.tsx` step 2: add `autoComplete="name|tel|email"`, `inputMode="tel|email"`, and `enterKeyHint="next"` on each field. Huge win on mobile.

### 2e. Skip-to-content + landmark regions
Add `<a href="#main" className="sr-only focus:not-sr-only ...">Saltar al contenido</a>` in the layout shell, and ensure `<main id="main">` in `src/components/layout/*`.

---

## 3. Staff-workflow efficiency on PQRSD detail + list (the daily driver)

**Severity:** HIGH — enlaces process dozens per day; current friction compounds.

### 3a. Separate error vs. success feedback on `PqrsdDetailPage.tsx`
```tsx
// ❌ current — error styled as success
} catch {
  setSuccessMsg('Error al clasificar. Intenta de nuevo.')
}
```
Replace with a typed toast:
```tsx
const [toast, setToast] = useState<{kind:'ok'|'err', msg:string} | null>(null)
// ...
} catch (e) {
  setToast({ kind:'err', msg:`No pudimos clasificar: ${e.message}` })
}
// in JSX
{toast && (
  <div role={toast.kind==='err'?'alert':'status'}
       className={toast.kind==='err'?'bg-red-50 text-red-900':'bg-[#00a859]/10 text-[#1a3a2a]'}>
    {toast.msg}
  </div>
)}
```

### 3b. Optimistic mutations + clear loading states
`classify` / `validate` / `synthesize` should use React Query's `onMutate` to show the new state instantly and roll back on error. Prevents the "did it save?" double-click problem.

### 3c. Keyboard shortcuts + bulk actions on `PqrsdListPage.tsx`
Add `j/k` row nav, `Enter` to open, `c` to classify, `v` to validate, `/` to focus search. Add a checkbox column + bulk bar ("Clasificar 12 seleccionadas"). Replace emoji filter chips (`⚠ 📋 🔴`) with Lucide icons (`AlertTriangle`, `ClipboardList`, `CircleAlert`) — see UX rule `no-emoji-icons`.

### 3d. CSV export + column sort
Staff will be asked for reports. Add `Exportar CSV` button that serializes current filtered set; make table headers sortable (`useMemo` + comparator). No backend change needed.

### 3e. Last-refresh timestamp + manual refresh on dashboards
`DashboardPage.tsx` shows "En vivo" but hides the clock:
```tsx
<span className="text-xs text-zinc-500">
  Actualizado {formatRelative(dataUpdatedAt)} ·
  <button onClick={() => refetch()} className="underline ml-1">refrescar</button>
</span>
```

---

## 4. Citizen form hardening on `SubmitPage.tsx` (the highest-stakes screen)

**Severity:** HIGH — abandonment here = citizen never files; legal deadline runs against the Alcaldía anyway.

### 4a. Draft persistence
Form data is lost on reload. Persist to `localStorage` per step:
```tsx
const { watch, reset } = useForm(...)
useEffect(() => {
  const s = localStorage.getItem('pqrsd-draft')
  if (s) reset(JSON.parse(s))
}, [])
useEffect(() => {
  const sub = watch(v => localStorage.setItem('pqrsd-draft', JSON.stringify(v)))
  return () => sub.unsubscribe()
}, [watch])
// on successful submit: localStorage.removeItem('pqrsd-draft')
```
Add a "Recuperamos tu borrador" banner when state is loaded.

### 4b. File attachments
Step 3 description should accept evidence (photos, PDFs). Use `<input type="file" multiple accept=".pdf,image/*" />` with client-side size cap (10 MB) and a clear list of what's allowed. Wire to a dedicated endpoint; fall back to "sin adjuntos" gracefully if not yet wired.

### 4c. Anonymous mode consequences
The checkbox "Enviar como anónimo" silently skips identity fields. Citizens don't know this means *no radicado-to-me notifications*. Add an inline callout:
```tsx
{anonymous && (
  <div role="note" className="bg-amber-50 border-l-4 border-amber-500 p-3 text-sm">
    Al enviar anónimo <strong>no podremos contactarte</strong>. Guarda el
    número de radicado para consultar el estado.
  </div>
)}
```

### 4d. Plain-language PQRSD explainer
Step 1 uses legal jargon (Petición, Queja, Reclamo, Sugerencia, Denuncia, Correspondencia). Under each card add a one-line plain-Spanish example:
```tsx
{ value:'QUEJA', label:'Queja', example:'Un funcionario me trató mal' }
{ value:'RECLAMO', label:'Reclamo', example:'Pagué un trámite y no me lo hicieron' }
```
Plus a "No sé cuál elegir" link that opens a Radix Dialog with a 6-question triage.

### 4e. Success confirmation on `ConfirmationPage.tsx`
Add: QR code of the radicado, "Descargar comprobante PDF", "Enviarme por correo", and prominent next-steps ("Recibirás respuesta en máximo 15 días hábiles — Ley 1755/2015").

---

## 5. Trust signals + remove credential leak on `LoginPage.tsx` + `HomePage.tsx`

**Severity:** HIGH (security) + MEDIUM (trust).

### 5a. Stop displaying demo credentials in production
`src/pages/staff/LoginPage.tsx` hardcodes:
```tsx
// ❌ visible on every login
<p>admin / admin1234</p>
<p>enlace1 / pqrsd2026</p>
<p>juridico1 / pqrsd2026</p>
```
Gate behind dev flag:
```tsx
{import.meta.env.DEV && <DemoCredentialsCard />}
```
Move the demo-credentials block into its own component and render only in development. Production login must be clean.

### 5b. Institutional trust on `HomePage.tsx`
Government portals need proof of legitimacy. Add above the hero:
- Official Alcaldía de Medellín logo (SVG, not emoji)
- "Portal oficial — dominio .gov.co" badge
- Contact strip: PBX, horario de atención, dirección Sede Central
- Footer: legal notice block with Ley 1755/2015, Ley 1581/2012, Decreto 883/2015 links and a "Política de tratamiento de datos" link.

### 5c. HTTPS-only + security headers indicator
Small lock icon + "Conexión segura · Tus datos viajan cifrados" tagline next to the submit CTA. Citizens in Colombia increasingly scan for this after phishing campaigns against municipal sites.

### 5d. Privacy consent before submission
Current `SubmitPage.tsx` step 4 review screen lacks an explicit Ley 1581/2012 consent checkbox. Add:
```tsx
<label className="flex gap-2 text-sm">
  <input type="checkbox" required {...register('consentimiento')} />
  <span>Autorizo el tratamiento de mis datos personales conforme a la
  <a href="/politica-datos" className="underline"> Política</a> de la Alcaldía
  de Medellín (Ley 1581/2012).</span>
</label>
```

---

## Verification

For each fix:

1. **#1 (Tailwind syntax):** after codemod, run `npm run dev`, walk HomePage → Submit → Status → Dashboard → Detail and confirm tinted backgrounds + glow rings render. No class should contain `[#...ABCDEF/NN]` pattern: `rg '\[#[0-9A-Fa-f]+/\d+\]' frontend/src` returns zero.
2. **#2 (a11y):** run `axe` (`npm i -D @axe-core/react`), browse all routes with keyboard only (Tab/Shift-Tab/Enter/Space/Esc), and test with VoiceOver (macOS: ⌘F5). Zero serious/critical axe findings.
3. **#3 (staff efficiency):** manual script — classify → validate → synthesize one PQRSD end-to-end; confirm error path shows red alert, success shows green status; tab through list and activate shortcuts; export CSV and diff against filtered table.
4. **#4 (citizen form):** submit half a form, reload, verify draft restored; attach a 3 MB PDF, submit, verify radicado; toggle anonymous and confirm callout appears; run through each PQRSD type's plain-Spanish example.
5. **#5 (trust/security):** build production bundle (`npm run build && npm run preview`) and confirm demo-credentials card is absent; Lighthouse "Best Practices" ≥ 95; verify consent checkbox blocks submission when unchecked.

## Critical files modified

- `frontend/src/pages/citizen/HomePage.tsx`
- `frontend/src/pages/citizen/SubmitPage.tsx`
- `frontend/src/pages/citizen/StatusPage.tsx`
- `frontend/src/pages/citizen/ConfirmationPage.tsx`
- `frontend/src/pages/staff/LoginPage.tsx`
- `frontend/src/pages/staff/DashboardPage.tsx`
- `frontend/src/pages/staff/InboxPage.tsx`
- `frontend/src/pages/staff/PqrsdListPage.tsx`
- `frontend/src/pages/staff/PqrsdDetailPage.tsx`
- `frontend/src/components/layout/*` (skip-link, landmarks)
- New: `frontend/src/components/dev/DemoCredentialsCard.tsx`
- New: `frontend/src/components/ui/Toast.tsx` (typed error/success)
