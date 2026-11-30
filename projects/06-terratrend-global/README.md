# TerraTrend Global

A transparent geospatial MVP for exploring authenticated NASA MODIS land-surface
temperature and vegetation samples — with synthetic global fixtures kept clearly
separate from verified period caches.

![Dashboard overview with verified-city map](docs/media/dashboard-overview.webp)

![Verified NYC vs London LST period comparison](docs/media/verified-lst-comparison.webp)

![Fixed-season NYC and London NDVI panels](docs/media/fixed-season-ndvi.webp)

## Why it exists

Environmental dashboards often blur prototype values with validated observations.
TerraTrend keeps them apart:

- Labeled synthetic fixtures power the global UI prototype only.
- Authenticated MOD11A2 / MOD13A2 caches retain product, QC, and CMR provenance.
- City comparisons and NDVI histories are gated so incompatible periods cannot be
  presented as decision-ready or annual results.

## Demo walkthrough

[~50 second dashboard walkthrough](docs/media/dashboard-walkthrough.mp4)
([download MP4](docs/media/dashboard-walkthrough.mp4))

The recording covers the verified-city map, a compatible NYC–London daytime LST
comparison for 2024-06-25 → 2024-07-02, and the fixed-season NDVI panels.

## Scientific honesty

> **Not annual. Not city-wide decision products. Not climate attribution.**

- Global charts use deterministic synthetic fixtures and must not be treated as NASA data.
- Verified LST samples are eight-day MOD11A2 composites for specific periods and sampling boxes.
- Verified NDVI period samples and DOY-177 series are fixed-season composites, not annual NDVI.
- Cross-city comparison is allowed only when product, unit, QC/spatial method, and exact period match.
- Trend slopes are descriptive OLS over qualifying fixed-season years; they do not establish
  causation or general vegetation-health change.

## Stack

- Python 3.12
- Streamlit + Plotly
- NumPy / SciPy
- PyHDF (MODIS HDF4 decode)
- NASA CMR / Earthdata (authenticated retrieval; no secrets committed)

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

## What shipped

- Typed indicator registry and labeled synthetic regional fixture for UI prototyping
- Validated MOD11A2 LST processing for six cities (NYC, London, Lagos, Tokyo, Mumbai, São Paulo)
- Validated MOD13A2 NDVI period caches (NYC, São Paulo) plus fixed-season DOY-177 series (NYC, London west-tile window)
- Safe verified-city comparison and CSV export with provenance fields
- Resumable, dry-run-first ingestion planner that refuses annual claims without complete coverage

## Docs

- [Architecture](docs/architecture.md)
- [Methodology](docs/methodology.md)
- [Data sources](docs/data-sources.md)
- [Limitations](docs/limitations.md)
- [Requirements audit](docs/requirements-audit.md)
- [Final run](docs/final-run.md)
- [Demo script](docs/demo-walkthrough.md)
