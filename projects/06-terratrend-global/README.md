# TerraTrend Global

[![TerraTrend checks](https://github.com/Staticshock1013/engineering-showcase/actions/workflows/terratrend.yml/badge.svg)](https://github.com/Staticshock1013/engineering-showcase/actions/workflows/terratrend.yml)

A scientifically honest geospatial analytics MVP: authenticated NASA MODIS land-surface
temperature and vegetation samples, QC-gated processing, and a Streamlit dashboard that never
blurs synthetic prototypes with verified Earth-observation caches.

**Status:** Showcase ready · Verified MVP (period-level samples only — not annual means or
decision-ready products)

Monorepo path: [`projects/06-terratrend-global/`](./).

![Dashboard overview with verified-city map](docs/media/dashboard-overview.webp)

![Verified NYC vs London LST period comparison](docs/media/verified-lst-comparison.webp)

![Fixed-season NYC and London NDVI panels](docs/media/fixed-season-ndvi.webp)

## Problem

Environmental dashboards often mix labeled demo numbers with satellite products, then imply
city-wide or annual conclusions from a single composite. Recruiters and reviewers cannot tell
what was measured, how it was QC'd, or what claims are invalid.

TerraTrend exists to show the opposite pattern: **auditable ingestion, provenance-first caches,
and gated presentation** suitable for a CS student NASA Space Apps / geospatial analytics
portfolio entry.

## Impact (what shipped)

- **6 cities** with authenticated MOD11A2 daytime LST period caches (NYC, London, Lagos, Tokyo,
  Mumbai, São Paulo) plus honest unavailable markers when the preferred shared window fails QC
- **MOD13A2 NDVI** period caches (NYC, São Paulo) and **fixed-season DOY-177** series for NYC and
  a London west-tile window (2010–2024; descriptive OLS only — not annual trends)
- **Safe city comparison + CSV export** that refuse mismatched product, period, QC, or spatial
  method instead of fabricating a “compatible” chart
- **52 deterministic pytest cases** in path-filtered GitHub Actions CI; one-command local run
- Synthetic global fixtures stay **visibly labeled** and completely separate from verified panels

Resume-ready wording: [docs/resume-bullets.md](docs/resume-bullets.md).

## Demo walkthrough

[~50 second dashboard walkthrough](docs/media/dashboard-walkthrough.mp4)
([download MP4](docs/media/dashboard-walkthrough.mp4))

Covers the verified-city map, a compatible NYC–London daytime LST comparison for
2024-06-25 → 2024-07-02, and the fixed-season NDVI panels.

## What this showcases

| Skill | How it shows up |
|-------|-----------------|
| Geospatial data engineering | CMR discovery → bounded Earthdata retrieval → MODIS HDF4 decode |
| Scientific QC | Mandatory QA / LST-error bits; NDVI VI-quality + reliability gates |
| Provenance | Credential-free JSON caches with CMR IDs, query URLs, pixel counts |
| Product honesty | Synthetic vs verified separation; no annual/decision claims |
| Testing & CI | 52 pytest cases; path-filtered GitHub Actions workflow |
| UX for analysts | Streamlit + Plotly map, gated comparison, provenance expander |

## Architecture

```mermaid
flowchart LR
  F[Synthetic CSV fixtures] --> D[Global prototype charts]
  C[CMR metadata] --> A[Bounded authenticated retrieval]
  A --> H[MOD11A2 / MOD13A2 HDF4 validation]
  H --> P[Credential-free cache + provenance]
  P --> V[Verified dashboard panels]
  B[Batch plan / manifest / rate limit] --> A
  G[Comparison + export gates] --> V
```

`app.py` always labels the global map and regional bars as synthetic. Verified panels load only
registry-matched JSON under `terratrend/processed/` and fixed-season series under
`terratrend/series/`. Malformed caches fail closed. Ingestion defaults to dry-run planning;
apply mode is opt-in, rate-limited, and resumable.

Details: [docs/architecture.md](docs/architecture.md).

## Scientific honesty

> **Not annual. Not city-wide decision products. Not climate attribution.**

- Global charts use deterministic synthetic fixtures — not NASA data.
- Verified LST samples are **eight-day MOD11A2** composites for specific periods and sampling
  boxes (daytime land-surface temperature, not air temperature).
- Verified NDVI samples and DOY-177 series are **fixed-season composites**, not annual NDVI.
- Cross-city comparison requires matching product, unit, QC/spatial method, and exact period.
- Trend slopes are descriptive OLS over qualifying fixed-season years only; they do not establish
  causation or vegetation-health change.
- Lagos / Tokyo / Mumbai failed the preferred shared LST window — recorded as unavailable, not
  invented. São Paulo’s shared-window LST has a very low QC-passing fraction and is disclosed.

Full limits: [docs/limitations.md](docs/limitations.md) · methodology: [docs/methodology.md](docs/methodology.md).

## Stack

- Python 3.12
- Streamlit + Plotly
- NumPy / SciPy
- PyHDF (MODIS HDF4 decode)
- NASA CMR / Earthdata (authenticated retrieval; **no secrets committed**)
- pytest + GitHub Actions

## Run locally

```bash
cd projects/06-terratrend-global
./run-local.sh
```

Open the local Streamlit URL (normally `http://localhost:8501`).

## Test

```bash
cd projects/06-terratrend-global
./test.sh
```

Expected: **52 passed**. CI runs the same suite on pushes/PRs that touch this project.

## Technical challenges solved

1. **HDF4 product validation** — Reject granules that fail in-file scale/range/fill metadata or QC
   bit rules rather than averaging bad pixels into a city “mean.”
2. **Tile vs city geometry** — Expansion cities and London’s seasonal series use tile-contained
   sampling windows when a full admin bbox spans MODIS tiles; the UI discloses the window.
3. **Comparability gates** — Comparison and export refuse mismatched product/period/method so the
   dashboard cannot present incompatible periods as a single story.
4. **Synthetic / verified firewall** — Prototype fixtures never share the verified data path;
   provenance is required for every authenticated cache shown.
5. **Claim discipline** — Annual means and multiyear annual trends are blocked until contiguous
   annual coverage exists; fixed-season series stay labeled as such.

## What shipped (inventory)

- Typed indicator registry and labeled synthetic regional fixture for UI prototyping
- Validated MOD11A2 LST processing for six cities
- Validated MOD13A2 NDVI period caches (NYC, São Paulo) plus fixed-season DOY-177 series
  (NYC, London west-tile window)
- Safe verified-city comparison and CSV export with provenance fields
- Resumable, dry-run-first ingestion planner that refuses annual claims without complete coverage

## Docs

| Doc | Purpose |
|-----|---------|
| [resume-bullets.md](docs/resume-bullets.md) | Quantified resume lines (honest facts only) |
| [architecture.md](docs/architecture.md) | System shape and fail-closed rules |
| [methodology.md](docs/methodology.md) | MOD11A2 / MOD13A2 processing steps |
| [data-sources.md](docs/data-sources.md) | Granules, periods, provenance fields |
| [limitations.md](docs/limitations.md) | Explicit non-claims |
| [requirements-audit.md](docs/requirements-audit.md) | Ready vs not-claimed scope |
| [final-run.md](docs/final-run.md) | Local + CI verification checklist |
| [demo-walkthrough.md](docs/demo-walkthrough.md) | Recording script |
