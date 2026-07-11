# HADEED-TA-Command-center

Full-scale operation monitoring dashboard for the HADEED **PT&M** (Project,
Turnaround & Major Maintenance) division — Jubail, KSA.

## `index.html` — Executive Performance Dashboard

A single, self-contained page (no build step, no framework, no runtime
dependencies) implementing **PTM-DASH-SPEC-001 Rev.1**. Open `index.html`
directly in any modern browser, or host it as a static page.

Two views render from **one in-memory dataset** and **one scoring engine**:

- **Director briefing** (default) — decision docket, top risks (each with a
  single ask), computed scorecard exceptions, and an exposure snapshot. No raw
  tables, no data entry.
- **Sr. Manager console** — all seven scorecards (93 KPIs) with live Jul-26
  data entry and scoring, the 2026 TA programme, EHSS status, key-person
  exposure, and procurement/materials supply detail.

### Highlights

- **Spec-exact scoring engine** reproducing the Excel workbook logic, including
  ruling **D-020a** (Zero-direction actual of `0` scores `5`), **D-020b**
  (monitor rows excluded from composites/banners), and **D-020c** (K-18
  baseline). A dev-time self-test logs all §12 vectors + weight-sum invariants
  to the console.
- **Heat Gauge** — division composite over a red→amber→green "temper spectrum"
  with a navy→gold fill and 60/80 threshold ticks.
- **Persistence** — entries save to your account via `window.storage` (falls
  back to `localStorage`, then session-only) with a live save status.
- **Responsive** 360px → 1600px; **accessible** (keyboard path, visible focus,
  RAG never encoded by color alone); graceful font degradation; honours
  `prefers-reduced-motion`.

> Working aid — the controlled record remains the Scorecard Workbook Rev.3 and
> the Data Quality Log. Brand palette approximate pending the corporate guide.
