# Test Plan – Neo Development Simulator

## Environment
- Python 3.9+ with FastAPI dependencies from `api/requirements.txt` (use local `.venv`).
- Node 18+ with npm dependencies installed under `web/`.
- Backend served via `uvicorn api.main:app --reload` (or FastAPI TestClient for scripted checks).
- Frontend served via `npm run dev` with proxy to `http://127.0.0.1:8000`.

## Manual Test Matrix

| ID | Area | Preconditions | Steps | Expected Result |
| --- | --- | --- | --- | --- |
| API-1 | Simulation Engine | Backend dependencies installed | 1. POST `/simulate` with `api/samples/jakarta_demo.json`. | HTTP 200. Response contains `total_gfa`, `far_util`, `kdb_util`, `height_ok`, `compliance.buffers`. Verified on 2025-09-21: `total_gfa` 483000.0, FAR util ≈0.507, KDB util ≈0.789, buffers FAR 469200.0 m², KDB 13100.0 m². |
| API-2 | Optimization Sweep | Same as API-1 | 1. POST `/optimize` with scenario payload.<br>2. Inspect JSON body. | HTTP 200. Response keys `best_floors`, `best_plate_m2`, `best_total_gfa`, `feasible[]`, `series`, `sweet_spot`, `constraints`. On 2025-09-21 best floors=55, plate=2500, total GFA≈483000. |
| API-3 | Cost Estimation | Same as API-1 | 1. POST `/cost/estimate` with scenario + `api/samples/cost_library_idr.json`. | HTTP 200. Totals include `direct`, `contingency`, `soft`, `grand_total`, `usd`. Verified totals: direct 3,496,500,000,000 IDR; grand total 4,125,870,000,000 IDR; USD ≈264,055,680 (fx=0.000064). |
| API-4 | Export Placeholders | Same as API-1 | 1. POST `/export/xlsx` with scenario payload. | HTTP 200 returning CSV placeholder (`text/csv`). Includes `X-Meta` header referencing scenario metadata. |
| API-5 | XLSX Export (Real) | Same as API-1 | 1. POST `/export/xlsx-real` with scenario + `graph_png` (base64). | Expected workbook with Cover, Tables 1–5, optional Optimization chart. (Manual verification pending; requires PNG payload). |
| WEB-1 | Project Setup Workflow | Backend running; frontend dev server running | 1. Navigate to `/project`.<br>2. Update project name, site area, regulatory caps.<br>3. Click “Save Project”. | Form persists values, derived max footprint & GFA update, status chips show plausibility. LocalStorage keys `neo:project` populated. |
| WEB-2 | Inputs Builder | Project saved (WEB-1) | 1. Open `/inputs`.<br>2. Add new lot/tract, modify typology, ensure FAR/KDB bands update.<br>3. Click “Save & Run Simulate”. | Validation badges (FAR/KDB) update. Scenario saved to context. Navigation to `/simulate` triggered. |
| WEB-3 | Simulation View | After WEB-2 or by loading demo scenario | 1. Observe KPIs (Total GFA, FAR, KDB).<br>2. Trigger “Run Simulate”. | KPI cards display values from API-1, buffers visible, compliance chips green when under caps. Sweet spot and heatmap render once optimization completes. |
| WEB-4 | Dashboard Summary | Simulation results available | 1. Visit root `/` dashboard.<br>2. Confirm FAR/KDB/Height KPIs, cost summary, target vs achieved table, sweet spot chart. | Values align with API-1/API-3. Charts render and highlight best point. |
| WEB-5 | Cost Summary | Scenario uses latest simulation | 1. Navigate to `/costs`.<br>2. Adjust FX, rate sliders, sensitivity.<br>3. Click “Export CSV”. | Table updates with new totals; pie chart reflects distribution; CSV downloads with Table 5 data. |
| WEB-6 | Scenario Save & Compare | At least two scenarios saved via “Save Scenario” control | 1. Save current scenario with “Include Results”.<br>2. Modify inputs, save second scenario.<br>3. Open `/compare`. | Table lists scenarios with GFA, FAR/KDB utilization, buffers. “Make Best Current” activates for highest GFA. |
| WEB-7 | Export UX | Simulation executed | 1. Navigate to `/exports`.<br>2. Trigger placeholder buttons. | Toast/alert indicates placeholder response (currently browser alert). Future acceptance requires actual file downloads from `/export/xlsx-real`, `/export/pdf`, `/export/sheets`. |
| WEB-8 | Responsive & Accessibility (Pending) | Frontend running | 1. Resize viewport to 768px, 1024px, 1440px.<br>2. Run Lighthouse/axe scan. | Layout remains usable; accessibility score ≥ 90. (Milestone 2 item – outstanding). |
| WEB-9 | Validation Errors | Frontend running | 1. In `/inputs`, set efficiency outside 0–1 or KDB > 1.<br>2. Attempt to save scenario. | Inputs flag errors, status chips turn red; scenario not saved until resolved. |

## Test Notes
- Frontend production build (`npm run build`) currently emits a CSS ordering warning because `leaflet.css` import sits after other rules in `web/src/index.css`. Fix before release to satisfy lint/build hygiene.
- Export endpoints remain placeholders; acceptance in `SPECIFICATION.md` marks them as partial.
- Automated regression tests do not exist yet; Milestone 1 requires adding pytest/vitest coverage.

## Sample Payloads
- Scenario: `api/samples/jakarta_demo.json` (13.8 ha Jakarta superblock) – used across API-1 to API-3.
- Cost Library: `api/samples/cost_library_idr.json` – used in API-3.

## Outstanding Validation
- AI insights, regulatory stress tests, automated subdivision, and advanced optimization remain out of scope; track in backlog.
- Supabase save/share, CI pipelines, analytics instrumentation (Milestone 3) not implemented; manual tests to be defined when features land.
