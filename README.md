# Himalayan GLOF Hazard Screening — Public Layers & Corridor Briefings

Open-access screening layers, plain-English hazard briefings, and interactive checkpoint data for Glacial Lake Outburst Flood (GLOF) corridors in Nepal.

> **Methodology & Technical Reference:** Full modeling assumptions and limitations are documented in [Public White Paper v3.2](./Public_Whitepaper_v3.2%20Integrated%20Multi-Hazard%20GLOF%20Cascade%20&%20Spatial%20Resilience%20Framework%20for%20High-Relief%20Mountain%20Corridors.pdf) (prior release: [v3.1](./PUBLIC_WHITEPAPER_v3.1.pdf)).

## Methodological Asymmetries & 47-Lake Scaling Rules

While all v3.2 assessments use a 30 m DEM, HAND 0–60 m primary screening bands, and a confluence-barrier + secondary-breach concept, corridor implementations are **not yet identical**[cite: 13, 15, 36, 39]:

- **Secondary Breach Vertical Envelope:** Dona Tal uses a 0–45 m HAND envelope (750 m lateral buffer) downstream of Dharapani[cite: 15, 22, 23], whereas Tsho Rolpa uses a 0–60 m HAND envelope clipped downstream of Chetchet (max 86.23°E)[cite: 37, 39, 46].
- **Lateral Clipping & Terrain Constraints:** Dona Tal applies hybrid corridor buffers (200 m gorge / 600 m mainstem / 750 m secondary), a downhill DEM constraint (≤ 3,988.0 m), and explicit Nache bench removal[cite: 15]; Tsho Rolpa uses a 600 m primary buffer with 2-iteration smoothing and geographic clipping[cite: 39, 46].
- **Barrier & Backwater Parameterization:** Dona Tal models a 40.0 m crest barrier[cite: 13, 18, 19]; Tsho Rolpa cites a ~40.7 m crest barrier with a +45 m visual backwater pool (0.060 km²)[cite: 37, 43].
- **Transient Exposure Granularity:** Dona Tal includes a 12-month table (ACAP/Dharapani scaling, +15% corridor factor, 1:1 staff, 2.5-day transit)[cite: 25], whereas Tsho Rolpa reports an annual/daily range (GCAP) without a monthly table[cite: 37, 47].
- **Economic Loss Comparability:** Dona Tal provides quantitative USD exposure ranges (~$100M–$350M+ unmitigated)[cite: 33, 34, 35], whereas Tsho Rolpa uses qualitative tiers and placeholder cost notes[cite: 54, 55, 56].
- **Asset Inventory Schemas & Completeness:** OSM overlap notes, primary-vs-secondary tagging, and upper-bench coverage (e.g., 0 mapped OSM assets in Dona Tal's `HAND_Low` despite 14,900 residents) vary by corridor[cite: 29, 30, 31, 50, 51, 52].

**Scaling Rule for the 47-Lake Rollout:** Lock a single v3.3/v4 schema (fixed secondary-breach vertical rule, uniform lateral buffer rules, standardized OSM/Ward asset attributes, and explicit `HAND` vs. `external literature m³/s` tags) before batch-processing remaining lakes; record any unavoidable lake-specific deviation in a `METHODOLOGY_NOTES.md` or corridor header.

## Corridors
- **Thulagi–Marsyangdi (Dona Tal):** v3.2 report PDF in `corridors/thulagi-marsyangdi/`, briefing, and GeoJSON/CSV layers.
- **Imja Tsho–Dudh Koshi:** v3.2 report PDF in `corridors/imja-tsho-dudh-koshi/`, plus `data/` and `web_geojson/`.
- **Tsho Rolpa–Tama Koshi:** v3.2 report PDF in `corridors/tsho-rolpa-tama-koshi/`, briefing, and v3.2 screening layers (30.967 km² primary / 10,783 residents; 21.071 km² secondary / 7,949 residents).

See [BENCHMARK_MATRIX.md](./BENCHMARK_MATRIX.md) for modeled GLOFs vs. observed cascading events (including Rasuwa–Bhote Koshi, 26 August 2026).
