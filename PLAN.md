# Delivery Plan

## Milestone 1 – Calculation Engine Complete (Week 1)
**Goals**
- Verify FAR/KDB/GFA formulas against `neo_development_simulator_prv.md` examples and align React + FastAPI outputs.
- Surface yield/compliance badges across Dashboard and Simulate views.
- Introduce automated tests: `pytest` coverage for `api/main.py` calculators and `vitest` suites for `web/src/lib` helpers.
- Enforce schema validation with Zod on the frontend request payloads and Pydantic models on the backend responses.

**Assumptions**
- Existing grid-search optimizer and cost table logic remain stable while validation is added.
- Sample scenarios in `api/samples/` represent the edge cases needed for formula verification.
- Team can dedicate at least 3 engineering days to testing and validation tooling setup.

**Risks**
- Discrepancies between spec calculations and current implementation may surface data model gaps requiring refactors.
- Introducing strict validation could break current UI flows if TypeScript models are not updated in tandem.
- Limited historical tests increase the chance of regressions during refactoring.

**Success Criteria**
- All calculator endpoints return values matching verified benchmarks with <1% variance.
- Dashboard/Simulate pages show deterministic compliance/yield badges backed by tests.
- CI or local scripts run `pytest` and `vitest` successfully; schema validation rejects malformed payloads with actionable errors.

## Milestone 2 – UX Polish & Resilience (Week 2)
**Goals**
- Add empty, loading, and error states across inputs, simulate, compare, costs, and exports pages.
- Implement toast-based feedback for API errors and confirmations; remove blocking alerts.
- Complete accessibility pass: semantic headings, focus management, keyboard navigation, and color contrast review.
- Ensure responsive layout for tablet/desktop breakpoints and acceptable behavior on 1280px and 768px widths.

**Assumptions**
- Component library (Tailwind + custom cards) can accommodate responsive tweaks without a full redesign.
- Core API latency stays under ~2 seconds locally, allowing simple client-side loaders.
- Team has access to basic accessibility audit tooling (Lighthouse/axe) to verify improvements.

**Risks**
- Adding UI states without backend hooks may expose gaps (e.g., missing loading indicators for long optimizations).
- Accessibility fixes could require structural HTML changes impacting styling.
- Responsive changes might conflict with existing grid layouts in KPI cards and charts.

**Success Criteria**
- Every primary screen displays tailored empty/loading/error content verified via manual QA checklist.
- Toast notifications replace browser alerts and follow WCAG accessible announcement patterns.
- Accessibility audit meets agreed thresholds (e.g., Lighthouse Accessibility ≥ 90); layouts pass responsive checks on 768px/1024px/1440px viewports.

## Milestone 3 (Optional) – Collaboration & Operations (Week 3)
**Goals**
- Persist scenarios, simulations, and cost runs to Supabase for authenticated share links.
- Establish CI pipelines (GitHub Actions) running lint, tests, and build checks for `web/` and `api/`.
- Add lightweight analytics (page views, simulation run counts) respecting privacy constraints.

**Assumptions**
- Supabase project and credentials are provisioned with role-based security rules before development begins.
- Team agrees on analytics scope (e.g., self-hosted PostHog or Supabase event tables) without requiring external approvals.
- CI secrets (API keys, Supabase URL) can be stored in repository secrets.

**Risks**
- Supabase integration may require refactoring ScenarioContext to support real-time updates and offline fallbacks.
- CI builds could fail due to missing environment configuration or heavy dependencies.
- Analytics instrumentation might introduce performance overhead or privacy compliance concerns.

**Success Criteria**
- Users can save/share scenarios via Supabase-backed links; backend enforces schema validation on saved data.
- GitHub Actions workflow completes lint/test/build jobs on every PR with clear pass/fail signals.
- Analytics dashboard or event log confirms tracking of key actions (simulate, optimize, export) with opt-out controls.
