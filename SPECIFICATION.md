# Neo Development Simulator – Specification

## Purpose & Vision (What & Why)
- Deliver a regulation-aware urban development simulator that shortens master planning cycles from weeks to hours by converting zoning inputs into transparent yield/compliance insights (`neo_development_simulator_prv.md:10-23`).
- Enable designers and developers to iterate confidently across multiple scenarios by exposing constraint buffers before investing in detailed models (`neo_development_simulator_prv.md:53-76`).
- Provide stakeholders with board-ready summaries—tables, charts, and exports—that document how each scenario performs against FAR (KLB), site coverage (KDB), and height caps (`neo_development_simulator_prv.md:83-145`).

## Scope Definition
### In Scope (Current Iteration)
- Guided capture of project metadata, regulatory caps, tracts, and lot programs using the React workflow in `web/src/pages/Project.tsx` and `web/src/pages/Inputs.tsx`.
- Deterministic simulation, optimization sweep, and cost estimation surfaced via the FastAPI endpoints in `api/main.py` and dashboards in `web/src/pages/Dashboard.tsx`, `web/src/pages/Simulate.tsx`, and `web/src/pages/Costs.tsx`.
- Scenario snapshot management, comparison, and local persistence handled client-side in `web/src/state/ScenarioContext.tsx` and `web/src/pages/Compare.tsx`.

### Out of Scope (Deferred)
- Automated land subdivision, generative massing, or AI design guidance promised in later phases of the PRD (`neo_development_simulator_prv.md:53-76, 266-275`).
- Multi-objective or heuristic optimization tiers (Bayesian, NSGA-II) and advanced explainability tooling referenced in the spec (`neo_development_simulator_prv.md:233-269`).
- Authenticated multi-user workspaces, server-side scenario storage, and collaboration workflows.
- Production-grade exports to Google Sheets/PDF and integration with financial models (NPV/IRR) described as future enhancements (`neo_development_simulator_prv.md:288-329`).

## Feature Status & Acceptance Criteria
| Feature | Status | Acceptance Criteria |
| --- | --- | --- |
| Project Setup & Regulatory Capture | ✅ Implemented | Users can enter project profile, site area, and regulatory caps, see derived caps (max footprint/GFA), and persist to local storage (`web/src/pages/Project.tsx`). Validation highlights out-of-range KDB/KLB and height conflicts before save. |
| Scenario Input Builder | ✅ Implemented | Users can add/edit/remove lots and tracts, adjust typology parameters, and view live FAR/KDB utilization indicators (`web/src/pages/Inputs.tsx`). Saving triggers simulation request and navigates to results. |
| Simulation API & KPIs | ✅ Implemented | `/simulate` returns total GFA, FAR/KDB utilization, height compliance, buffers, and per-lot totals (`api/main.py:52-137`). UI displays metrics, buffers, and compliance chips on Simulate/Dashboard pages (`web/src/pages/Simulate.tsx`, `web/src/pages/Dashboard.tsx`). |
| Optimization Sweep | ✅ Implemented | `/optimize` performs grid search over podium levels, floors, and plate sizes with optional locks (`api/main.py:143-199`). Sweet spot data feeds Plotly charts and downloadable PNG/XLSX export triggers (`web/src/pages/Simulate.tsx`). |
| Cost Estimation (Table 5) | ✅ Implemented | `/cost/estimate` converts GFA and tract areas into direct/contingency/soft totals (`api/main.py:204-240`). UI supports rate adjustments, sensitivity, FX conversion, pie chart, and CSV export (`web/src/pages/Costs.tsx`). |
| Scenario Save & Compare | ✅ Implemented | Scenario snapshots store simulations/costs in local storage, compare up to three cases, and allow promoting the best scenario to active (`web/src/state/ScenarioContext.tsx`, `web/src/pages/Compare.tsx`). |
| Compliance Dashboard | ✅ Implemented | Dashboard aggregates FAR/KDB/height KPIs, cost summary, and target-vs-achieved table backed by live simulation calls (`web/src/pages/Dashboard.tsx`). |
| Export Services | ⚠️ Partial | Placeholder routes `/export/xlsx`, `/export/pdf`, `/export/sheets` return stub responses (`api/main.py:242-276`) and UI only alerts placeholders (`web/src/pages/Exports.tsx`). Acceptance: exports generate formatted Tables 1–5, AI notes, graph embeds, and attach scenario metadata in downloadable files. |
| AI Insights & Regulatory Stress Tests | ⛔ Missing | Acceptance: system surfaces rule-based or GPT-generated recommendations plus edge-case “maximize yield” and “park-first” scenarios (`neo_development_simulator_prv.md:68-76, 266-269`). |
| Automated Land Subdivision & Massing Suggestions | ⛔ Missing | Acceptance: users can auto-split land, assign typologies, and receive massing hints directly from input constraints (`neo_development_simulator_prv.md:53-65`). |
| Advanced Optimization & Multi-objective KPIs | ⛔ Missing | Acceptance: solver tiers beyond grid search, Pareto set visualization, and configurable objectives (yield vs open space vs skyline) (`neo_development_simulator_prv.md:233-260`). |

## UX Expectations
- **Inputs Flow** – Users step through Project → Inputs → Simulate in sequence. Forms display contextual tips, inherit project defaults, and flag invalid ranges before submission. Non-buildable tracts should summarize total area, percent of site, and allow reordering.
- **Error States** – Simulation and optimization should report network or validation issues inline with retry affordances (current alerts/logs need refinement; see `web/src/pages/Simulate.tsx:20-45`). Inputs must communicate exceedances of FAR/KDB caps or efficiency bounds before saving (`web/src/pages/Inputs.tsx:126-170`).
- **Results Surfaces** – Simulate and Dashboard views highlight compliance KPIs, buffers, sweet spot charts, and narrative explainers referencing scenario IDs and timestamps. Compare view should clearly indicate the leading scenario and compliance gaps across alternatives.
- **Exports** – Export actions are expected to deliver board-ready XLSX/PDF/Google Sheets files that mirror Tables 1–5, include metadata (project, scenario ID, timestamp), embed optimization graphics, and summarize AI insights. Current placeholders must be upgraded to hit this expectation.

## Glossary
- **FAR / KLB** – Floor Area Ratio; total allowable gross floor area divided by site area (`neo_development_simulator_prv.md:33-36, 96-105`).
- **KDB** – Site coverage ratio; allowable ground-level footprint divided by site area (`neo_development_simulator_prv.md:34-36, 92-105`).
- **GFA** – Gross Floor Area; combined podium and tower areas contributing to yield (`neo_development_simulator_prv.md:92-105`).
- **Sellable Area** – Portion of site eligible for development after removing tracts (roads/parks/infra), used to evaluate marketable yield (`api/main.py:99-135`).
- **Yield** – Total deliverable GFA (and future financial outputs) used to benchmark scenario performance (`neo_development_simulator_prv.md:213-231`).
- **NOI / IRR / NPV** – Financial metrics reserved for later integration; represent net operating income, internal rate of return, and net present value respectively (`neo_development_simulator_prv.md:230-233, 326-329`).

## Current Gaps Recap
- Production export tooling, AI insights, regulatory stress tests, automated subdivision, and advanced optimization remain outstanding relative to the PRD.
- TypeScript models lag behind enriched API payloads, leading to `any` casts and weaker client-side validation (`web/src/pages/Simulate.tsx:17-23`). Aligning models is recommended before expanding scope.

