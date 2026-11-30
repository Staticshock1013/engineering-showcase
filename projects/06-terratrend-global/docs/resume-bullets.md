# Resume bullets — TerraTrend Global

Quantified lines suitable for a CS student **NASA Space Apps / geospatial analytics** entry.
Every number below is verified in-repo (caches, series periods, or `./test.sh`). Do **not** add
annual-trend, city-wide decision, or climate-attribution claims.

## Suggested bullets (pick 3–5)

- Built **TerraTrend Global**, a Streamlit + Plotly geospatial MVP that separates labeled synthetic
  fixtures from authenticated NASA MODIS caches with CMR/product/QC provenance on every verified
  sample.
- Ingested and QC-validated **MOD11A2** daytime land-surface-temperature composites for **6 cities**
  (NYC, London, Lagos, Tokyo, Mumbai, São Paulo), recording unavailable markers when the preferred
  shared window failed QC instead of fabricating values.
- Implemented **MOD13A2** NDVI decode with VI-quality and pixel-reliability gates; shipped period
  caches (NYC, São Paulo) and **fixed-season DOY-177** series for NYC and a London west-tile window
  (**2010–2024**; descriptive OLS only — not annual NDVI trends).
- Added gated cross-city LST comparison and provenance-rich CSV export that refuse mismatched
  product, period, QC rule, or spatial method.
- Shipped a **52-test** deterministic pytest suite under path-filtered GitHub Actions, plus
  one-command local run (`./run-local.sh` / `./test.sh`).

## Facts you can cite (and what not to claim)

| Fact | Source in repo | Do not claim |
|------|----------------|--------------|
| 6 LST cities | `terratrend/processed/mod11a2_*.json` | Annual LST means; city-wide climate status |
| MOD11A2 / MOD13A2 v061 | Provenance fields + methodology | Air temperature; biomass / carbon |
| 52 pytest cases | `./test.sh` | Production SLA or live Earthdata uptime |
| Fixed-season NDVI 2010–2024 | `terratrend/series/*-doy177/` (15 periods each) | Annual vegetation trends; causal attribution |
| Streamlit dashboard | `app.py` + walkthrough media | Decision-ready operational product |
| CI | `.github/workflows/terratrend.yml` | Continuous satellite monitoring pipeline |

## One-line project blurb (portfolio / LinkedIn)

> Geospatial analytics MVP: authenticated NASA MODIS LST/NDVI ingestion with QC gates, provenance
> caches, and a Streamlit UI that refuses overclaiming synthetic or incompatible samples.
