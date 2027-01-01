# High-Mountain Flood Benchmark Matrix: Modeled GLOFs vs. Cascading Events

> **Why this matters:** For decades, mountain hazard planning in the Himalaya focused almost exclusively on moraine-dammed Glacial Lake Outburst Floods (GLOFs)—essentially a known volume of water spilling down a valley. Recent events like the **26 August 2026 Rasuwa–Bhote Koshi** rock-and-ice cascade demonstrate that high-elevation slope failures can mobilize far greater energy, velocity, sediment load, and reach, outpacing conventional clear-water GLOF models and gauge-based early warning systems.

## Event & Model Comparison Matrix

| Event / Corridor | Hazard Class & Trigger | Basis / Source | Breach / Source Volume | Peak Discharge / Velocity | Reach & Arrival Time | Exposure / Observed Impact |
| --- | --- | --- | --- | --- | --- | --- |
| **Thulagi–Marsyangdi / Dona Tal (v3.2)** | Moraine-dammed GLOF + Dharapani dam barrier | v3.2 HAND (30 m DEM, 0–60 m) + lit. peak Q | 35.10M m³ lake (prior run ~41.7M m³) | Lit. ~1,400–5,400 m³/s (5–20 m breach; report: 1,399–5,334 m³/s) | 15–35 min to Dharapani; 2.5–4 hr to Besisahar | 52.58 km²; 26,872 WorldPop 2020 (~820–2,295/day transient) |
| **Imja Tsho–Dudh Koshi (v3.2)** | Moraine-dammed GLOF + confluence barrier | v3.2 HAND (30 m DEM, 0–60 m) + lit. peak Q | 52.86M m³ lake (2016 −3.4 m lowering) | Lit. ~5,463 m³/s ref. up to ~35,000 m³/s (extreme scenario) | ~15–30 min Chhukung/Dingboche; 1.5–2.5 hr Phakding/Monjo | 37.91 km² primary (3,877 res.); 37.64 km² sec. breach (3,745 res.) |
| **Tsho Rolpa–Tama Koshi (v3.2)** | Moraine-dammed GLOF + Chetchet barrier | v3.2 HAND (30 m DEM) + Maskey et al. (2024) | ~69.5M m³ lake (1.641 km²) | Lit. 8,198–26,662 m³/s (20–40 m NWS-BREACH; 20 m fut. 8,226–10,662) | 55–90 min to Chetchet; 108.09 km corridor | 30.967 km² primary (10,783 res.); 21.071 km² sec. breach (7,949 res.) |
| **Thame GLOF (Aug 2024)** | Cascading failure of 2 glacial lakes | Observed event (PDNA 2026) | Not reported | Not reported | Localized valley (not reported) | Homes & tourism damaged; ~135 displaced |
| **Lhende Khola–Bhotekoshi GLOF (8 Jul 2025)** | Supraglacial lake drainage (Purepu Glacier) | Observed event (PDNA 2026) | Not reported | Not reported | Localized border (not reported) | Rasuwagadhi border devastated; 9 dead, 19 missing |
| **Melamchi Debris Flood (Jun–Jul 2021)** | Cascading debris flood | Observed event (PDNA 2026) | Not reported | ~3,000 m³/s peak | Valley corridor (not reported) | 21 dead; ~260 households destroyed; headworks buried |
| **Rasuwa–Bhote Koshi (26 Aug 2026)** | Rock-and-ice avalanche → temporary lake impoundment & rapid breach | Observed event + seismic (M 5.2; PDNA 2026) | 57.40M m³ total at Devghat (19.96M m³ above base flow) | ~5,850 m³/s at Devghat; >37.8 m/s upper catchment | >150 km (7–8 min Rasuwagadhi; ~3 hr Malekhu; ~7 hr Devghat) | 1,464 dead, 5,285 missing; NRs. 472.67B damage & loss |

## Three Key Takeaways for Planners & Donors

- **Not Just a "Bigger GLOF" — A Different Class of Hazard:** A classic GLOF is bounded by the water sitting inside a lake. The 26 August 2026 Rasuwa–Bhote Koshi avalanche injected massive external rock-and-ice mass and kinetic energy (equivalent to a magnitude 5.2 earthquake), depositing 35–45 m of debris in the upper valley and transforming into a hyperconcentrated debris surge.
- **Peak Discharge Comparison (vs. Melamchi 2021):** Even after traveling more than 100 km downstream to Devghat, the 2026 surge still carried nearly 2× the peak discharge of the 2021 Melamchi debris flood (~5,850 m³/s vs. ~3,000 m³/s).
- **The Warning-Time Multiplier:** Conventional monsoon and GLOF warning systems rely on river gauges registering rising water. On 26 August 2026, the surge hit Rasuwagadhi in 7–8 minutes (exceeding 37.8 m/s in the upper catchment), destroying upstream gauges before any threshold triggered and leaving 79% of warned households in Rasuwa with less than 15 minutes to act.

## Notes & Disclaimers

- **Modeled vs. Observed:** Modeled rows represent prospective screening outputs; historical rows reflect observed post-event figures compiled from the Government of Nepal National Planning Commission *Rasuwa–Bhotekoshi Flash Flood 2026 Post Disaster Needs Assessment (PDNA)* (supplemented by seismic/hydrologic reconstructions where noted).
- **Cross-Report Reconciliation:** v3.2 HAND and secondary-breach figures in the table match the canonical PDFs in `sustaingenix-glof-public`. Peak discharge (`m³/s`) entries for the three corridors are external literature benchmarks cited for comparability and are not outputs of the v3.2 HAND screening.
- **Last Updated:** January 2027
- **Methodological Asymmetries (v3.2 Rollout):** Secondary-breach vertical envelopes (0–45 m for Dona Tal vs. 0–60 m for Tsho Rolpa), lateral clipping rules, transient visitor tables (monthly for Dona Tal vs. annual/daily range for Tsho Rolpa), and economic loss formats (USD ranges vs. qualitative tiers) are not yet uniform[cite: 11, 15, 25, 34, 37, 47, 55]. All cross-corridor comparisons must be read alongside each report's **Model Basis & Key Limitations** section[cite: 15, 39].
