# Codebase Overview

## Architecture Map
- **Frontend (`web/`)** – Vite/React app bootstrapped in `web/src/main.tsx` and routed via `App.tsx` (`web/src/App.tsx:4-24`). Scenario state and cached results live in `ScenarioProvider` (`web/src/state/ScenarioContext.tsx`) which seeds demo data, syncs with `localStorage`, and exposes helpers for saving/loading scenarios. Feature pages under `web/src/pages/` implement the PRD flow: project setup (`Project.tsx`), inputs builder (`Inputs.tsx`), simulation/optimization visualizations (`Simulate.tsx`, `Dashboard.tsx`), cost review (`Costs.tsx`), scenario management, and export stubs. Shared UI lives in `web/src/components/` and REST helpers in `web/src/lib/api.ts`.
- **Backend (`api/`)** – FastAPI application defined in `api/main.py`. Routes include `/health`, `/simulate`, `/optimize`, `/cost/estimate`, and export stubs. Core calculators (`compute_gfa`, `_compute_program`) and grid-search optimizer sit alongside response models inside the same module. Sample payloads are stored in `api/samples/` for manual testing. Requirements listed in `api/requirements.txt`.
- **Docs & Specification** – `neo_development_simulator_prv.md` carries the product requirements. `README.md` describes high-level setup.

## Repository Snapshot
```text
  README.md
  neo_development_simulator_prv.md
  package-lock.json
  web/
    index.html
    package.json
    src/
      App.tsx
      state/
      components/
      lib/
      data/
      pages/
  api/
    README.md
    main.py
    requirements.txt
    samples/
```

## Data Flow
- Project + regulation data is captured in the React UI (`Project.tsx`, `Inputs.tsx`) and stored in `ScenarioContext`, which persists project metadata and scenario snapshots to `localStorage` (`neo:saved_scenarios`, `neo:project`).
- Simulation actions call `SimAPI` (`web/src/lib/api.ts:58-70`), which posts to FastAPI endpoints (default proxy `/api` via `web/vite.config.ts`).
- Backend `simulate` aggregates lot/tract inputs, checks FAR/KDB/height buffers, and returns enriched compliance metrics (`api/main.py:52-137`). Optimization enumerates podium/floor/plate ranges, caching a “sweet spot” marker (`api/main.py:143-199`). Cost estimation maps components to rates and returns summary rows (`api/main.py:204-240`).
- UI dashboards render results (`Dashboard.tsx`, `Simulate.tsx`) and expose download actions. Export routes `/export/xlsx`, `/export/pdf`, `/export/sheets` currently respond with placeholders; `/export/xlsx-real` streams the real workbook when supplied with a scenario + PNG graph (`api/main.py:242-357`).

## Build & Run Commands
- **Backend** – `pip install -r api/requirements.txt`; run with `uvicorn api.main:app --reload`. No packaged CLI or task runner yet.
- **Frontend** – From `web/`: `npm install`, `npm run dev` (proxy to `localhost:8000`), `npm run build`, `npm run preview`, `npm run vercel-build`. Missing scripts for linting, formatting, and automated tests.

## Dependencies by Area
- **API** – FastAPI, Pydantic v2, Uvicorn for ASGI serving, NumPy for numeric helpers, XlsxWriter for spreadsheet export (`api/requirements.txt`).
- **Web** – React 18, React Router 6, Tailwind CSS, Plotly.js for charts, Leaflet/react-leaflet for map context, currency/number formatting helpers, Vite + @vitejs/plugin-react for tooling (`web/package.json`). PostCSS/Autoprefixer support Tailwind.

## Known Gaps & Tech Debt
- Export routes (`/export/xlsx`, `/export/pdf`, `/export/sheets`) are placeholders; UI alerts stub responses (`web/src/pages/Exports.tsx`). Only `/export/xlsx-real` produces real output and is not wired into the UI.
- Frontend API typings lag behind backend responses (missing `far_buffer_m2`, `sellable_pct`, etc.) causing widespread `any` casts in pages (`web/src/pages/Simulate.tsx:16-23`).
- Navigation lists `/settings` with no route implementation (`web/src/components/AppLayout.tsx:12-20`).
- No automated tests or coverage setup for either tier; README omits guidance.
- Root `package-lock.json`, checked-in `web/dist/`, and workspace `.venv/` look like build artifacts; add a repo-level `.gitignore` and prune duplicates.
- Mixed usage of API base URLs: core client falls back to `/api`, but Export page assumes `VITE_API_URL`, causing calls to fail without that env configured.

## Quick Start for New Developers
1. **Clone & environment** – Ensure Python 3.9+ and Node 18+. (Optional) Create a virtualenv; see `api/README.md` for sample commands.
2. **Start backend** – `pip install -r api/requirements.txt` then `uvicorn api.main:app --reload`; confirm `GET /health` returns `{"status":"ok"}`.
3. **Start frontend** – `cd web && npm install && npm run dev`; Vite proxies `/api` to the FastAPI dev server.
4. **Verify flows** – Load the app, adjust project inputs, run “Run Simulate”, and review Dashboard/Simulate pages. Hit `/docs` for API schema and try sample payloads from `api/samples/`.
5. **Plan improvements** – Align TypeScript types with backend models, wire `/export/xlsx-real`, add lint/test tooling, and capture remaining PRD features before expanding scenarios.
