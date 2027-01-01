# Himalayan GLOF Hazard Screening — Public Layers & Corridor Briefings

Open-access screening layers, plain-English hazard briefings, and interactive checkpoint data for Glacial Lake Outburst Flood (GLOF) corridors in Nepal.

> **Methodology & Technical Reference:** Full modeling assumptions and limitations are documented in [Public White Paper v3.2](./Public_Whitepaper_v3.2%20Integrated%20Multi-Hazard%20GLOF%20Cascade%20&%20Spatial%20Resilience%20Framework%20for%20High-Relief%20Mountain%20Corridors.pdf) (prior release: [v3.1](./PUBLIC_WHITEPAPER_v3.1.pdf)).

## Corridors
- **Thulagi–Marsyangdi (Dona Tal):** v3.2 report PDF in `corridors/thulagi-marsyangdi/`, briefing, and GeoJSON/CSV layers.
- **Imja Tsho–Dudh Koshi:** v3.2 report PDF in `corridors/imja-tsho-dudh-koshi/`, plus `data/` and `web_geojson/`.
- **Tsho Rolpa–Tama Koshi:** v3.2 report PDF in `corridors/tsho-rolpa-tama-koshi/`, briefing, and v3.2 screening layers (30.967 km² primary / 10,783 residents; 21.071 km² secondary / 7,949 residents).

See [BENCHMARK_MATRIX.md](./BENCHMARK_MATRIX.md) for modeled GLOFs vs. observed cascading events (including Rasuwa–Bhote Koshi, 26 August 2026).

## Methodological Asymmetries & 47-Lake Scaling Rules

While all v3.2 assessments use a 30 m DEM, HAND 0–60 m primary bands, and a confluence-barrier + secondary-breach concept, corridor implementations are not yet identical:

- **Secondary breach envelope:** Dona Tal uses 0–45 m HAND (750 m lateral buffer) downstream of Dharapani; Tsho Rolpa uses 0–60 m HAND clipped downstream of Chetchet (max 86.23°E).
- **Lateral clipping & terrain constraints:** Dona Tal applies hybrid buffers (200 m gorge / 600 m mainstem / 750 m secondary), a downhill DEM cap (≤ 3,988.0 m), and Nache bench removal; Tsho Rolpa uses a 600 m primary buffer with 2-iteration smoothing and geographic clipping.
- **Barrier & backwater geometry:** Dona Tal models a 40.0 m crest barrier; Tsho Rolpa cites ~40.7 m with a +45 m visual backwater pool (0.060 km²).
- **Transient exposure & loss formats:** Dona Tal includes a 12-month visitor table and quantitative USD loss ranges; Tsho Rolpa reports an annual/daily range with qualitative loss tiers and placeholder costs.
- **Asset schemas & completeness:** OSM overlap notes, primary-vs-secondary tagging, and upper-bench coverage vary by corridor.

**47-Lake Rollout Rule:** Standardize secondary-breach vertical rules, buffer profiles, asset attributes, and explicit `HAND` vs. `literature m³/s` labels before batch-processing remaining lakes, and log any unavoidable deviation directly in the corridor notes.
