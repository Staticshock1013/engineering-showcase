# Architecture

TerraTrend separates prototype display data from authenticated Earth-observation samples.

```mermaid
flowchart LR
  F[Synthetic CSV fixtures] --> D[Global prototype charts]
  C[CMR metadata] --> A[Bounded authenticated retrieval]
  A --> H[MOD11A2 / MOD13A2 HDF4 validation]
  H --> P[Credential-free processed cache + provenance]
  P --> V[Verified dashboard panels]
  S[Fixed-season NDVI series] --> V
  G[Comparison + export gates] --> V
  B[Batch plan, manifest, rate limit] --> A
```

## Layers

| Layer | Responsibility |
|-------|----------------|
| Synthetic fixtures | Deterministic CSV for global map / regional bars; always labeled synthetic |
| Ingestion | CMR plan → optional bounded Earthdata apply; rate-limited and resumable |
| Product decode | MOD11A2 LST and MOD13A2 NDVI HDF4 validation (scale, fill, QC bits, spatial gate) |
| Caches | Credential-free JSON under `processed/`, `availability/`, and `series/` with provenance |
| Presentation | Streamlit panels; comparison/export refuse mismatched product/period/method |

`app.py` always labels the global map and regional bars as synthetic. It loads only
registry-matched JSON files in `terratrend/processed/` for the separate verified-sample panel,
where the user selects an LST or NDVI variable. Six-city coverage combines verified caches with
explicit unavailable markers from `terratrend/availability/` and renders a separate availability
map that distinguishes verified, alternate-period, and unavailable LST states plus NDVI period
flags. Malformed caches fail closed: they are not shown and the synthetic prototype remains
available.

`terratrend.ingestion` is a plan-first command-line workflow. Its default dry run writes a
manifest only; apply mode is opt-in, download-bounded, rate-limited, resumable, and stores
runtime HDF/cache files under an ignored cache directory. Runtime batch caches are not
automatically promoted into the dashboard package.

Portfolio status: **Showcase ready / Verified MVP** — period-level samples only. Annual means and
multiyear annual trends remain blocked until contiguous annual coverage exists.
