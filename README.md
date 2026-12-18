# Himalayan GLOF Hazard Screening — Public Layers & Corridor Briefings

Open-access screening layers, plain-English hazard briefings, and interactive checkpoint data for Glacial Lake Outburst Flood (GLOF) corridors in Nepal. Produced for adventure tour operators, local planners, insurers, journalists, and emergency-response stakeholders.

> **Methodology & Technical Reference:** Full modeling assumptions, equations, and limitations are documented in the [Public White Paper v3.1](PUBLIC_WHITEPAPER_Integrated_Multi-Hazard-GLOF_Cascade_and_Spatial_Resilience_Framework_Across_High-Altitude_Alpine_Corridors.docx) *(replace `#` with live URL)*.

## Disclaimer
These layers are **Tier-1 regional screening products** derived from Height Above Nearest Drainage (HAND) flood-envelope modeling and 100 m WorldPop 2020 population rasters. They are designed to highlight relative flood corridors, arrival-time windows, and logistics vulnerabilities—**not** to serve as engineering-grade hydraulic designs or real-time warning systems.

## Available Corridors

| Corridor | Source Lake | Key Findings | Briefing & Data |
| :--- | :--- | :--- | :--- |
| **Thulagi–Marsyangdi** (Annapurna Circuit) | Thulagi Tsho (Dona Tal) | ~41.7M m³ breach; 3-hour cascade reaching Palungtar Airport (136–191 min); pincer isolation (Humde & Palungtar) | [BRIEFING.md](corridors/thulagi-marsyangdi/BRIEFING.md) · [Data](corridors/thulagi-marsyangdi/data/) |

## Repository Structure

```text
sustaingenix-glof-public/
├── README.md                          # Project overview, disclaimer, & White Paper link
├── LICENSE                            # CC-BY 4.0 / ODbL for public screening layers
└── corridors/
    └── thulagi-marsyangdi/
        ├── BRIEFING.md                # Plain-English corridor risk analysis
        ├── map_overview.jpg           # Annotated 7-point overview map
        ├── data/
        │   ├── Thulagi_Marsyangdi_HAND_Low.geojson
        │   ├── Thulagi_Marsyangdi_HAND_Medium.geojson
        │   ├── Thulagi_Marsyangdi_HAND_High.geojson
        │   └── Thulagi_Marsyangdi_Checkpoints.geojson
        └── reports/
            └── Thulagi_Marsyangdi_HAND_Master_MultiBandwidth_WorldPop.csv
