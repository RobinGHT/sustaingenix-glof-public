# Thulagi–Marsyangdi Corridor: GLOF Hazard Briefing

![Thulagi–Marsyangdi 7-Point Hazard Overview](map_overview.jpg)

## The 3-Hour Cascade
In a worst-case breach of **Thulagi Tsho (Dona Tal)** at 3,988 m, approximately **41.7 million m³** of water discharges down the steep Dona Khola gorge (initial breach surge ~7,875 m³/s). The flood reaches the **Dharapani confluence in 50–70 minutes**, where debris can form a **45–90 m landslide dam** across the Marsyangdi River. The resulting secondary surge sweeps down the arterial Annapurna Circuit valley through **Tal Basin (62–88 min)**, **Khudi (89–125 min)**, and the **Lower Marsyangdi / Besisahar reach (109–153 min)**, arriving at **Palungtar Airport in 2.3 to 3.2 hours (136–191 min)**.

Because the valley's road links, transit hubs, and main air-supply gateway all sit on the same flood-prone corridor, the event does not just create an emergency—it systematically **dismantles the rescue apparatus** before external response teams can mobilize.

---

## Corridor Checkpoints & Local Exposure

Population counts reflect **WorldPop 2020 (100 m)** residents located inside the mapped flood envelope within a 1.5–2.0 km local reach around each checkpoint. **Whole-valley corridor total:** **2,924–6,038** baseline residents (**8,772–18,115** estimated during peak trekking season at a 3× occupancy multiplier).

| Checkpoint | Flood Arrival Time | Key Hazard / Role | Local People in Flood Path (Low–High) |
| :--- | :--- | :--- | :--- |
| **Thulagi Tsho (Dona Tal)** | 0 min (Source) | ~41.7 million m³ glacial lake; ~7,875 m³/s initial surge | Source |
| **Dona Khola Gorge** | 25–35 min | Steep canyon; picks up rocks & mud (debris bulking) | 0 to 1 |
| **Dharapani Confluence** | 50–70 min | Landslide dam blocks Marsyangdi (45–90 m high) | 90 to 130 |
| **Tal Basin** | 62–88 min | Narrow valley; water rises quickly near river-level lodges | 39 to 56 |
| **Khudi (Main Bus Stop)** | 89–125 min | Primary road transit & evacuation hub | 253 to 499 |
| **Lower Marsyangdi (Besisahar reach)** | 109–153 min | Flood wave spreads out & attenuates | 255 to 485 |
| **Palungtar Airport** | 136–191 min | End of mapped zone; primary lowland emergency airlift hub | 121 to 361 *(Whole valley: 2,924–6,038)* |

---

## Key Operational & Infrastructure Vulnerabilities

### 1. Pincer Isolation (Palungtar & Humde Airports)
* **Downstream (Palungtar Airport):** The sole flat-ground staging point for fixed-wing and heavy-lift relief supplies sits inside the mapped flood path within **136–191 minutes**. Losing Palungtar forces helicopters to stage from farther away (Pokhara/Kathmandu), multiplying turnaround times, fuel burn, and triage delays.
* **Upstream (Humde Airport):** Humde sits safely above the Dharapani confluence, **but** moving relief supplies or evacuees between Humde and the mid-valley still requires traveling down the Marsyangdi flood pathway—which becomes impassable once bridges, the roadbed, and the Dharapani choke point are swept away.
* **Result:** Communities and trekkers between Dharapani and Khudi are cut off from **both ends**.

### 2. Loss of Transport & Evacuation Hubs
* **Tal Basin** (lodge-heavy narrow valley) and **Khudi** (the main bus stop and valley access point) sit directly in the path of the secondary dam-break wave with limited road-based escape once the surge arrives.

### 3. Communications, Power & Backhaul Vulnerability
* **OpenCelliD Data Gap:** Intersecting crowdsourced **OpenCelliD (Nepal MCC 429; 2,735 records nationwide)** against the Thulagi–Marsyangdi flood bands returned **0 cell centroids within 2 km** of the High flood corridor. Crowdsourced registries are too sparse in narrow Himalayan gorges to map physical mast locations reliably.
* **Primary Failure Mode:** Even when hilltop repeaters stay dry, **valley-floor fiber backhaul cables, road-corridor poles, and local power substations** run along the Marsyangdi flood path. A surge stripping out valley-floor infrastructure will cut mobile networks and power simultaneously, "islanding" upstream villages from the rest of Nepal.

### 4. Seasonal Tourism & "Hidden" Occupancy Surge
* Baseline census rasters (**2,924–6,038** residents) undercount peak-season exposure. During prime Annapurna Circuit trekking windows, visiting trekkers, guides, porters, and lodge staff can triple valley-floor numbers (**~8,772–18,115** estimated).

### 5. Duty-of-Care & Tour Operator Planning
* With only **50–70 minutes** to Dharapani and **62–88 minutes** to Tal, centralized national alerts arrive too late. Tour operators should:
  * Shift away from relying on government warnings toward **pre-mapped safe overnight zones** and **pre-briefed uphill muster points**.
  * Carry **independent satellite communications** (e.g., Garmin inReach / Iridium) rather than relying on cellular coverage.
  * Account for multi-week or multi-month **arterial road paralysis** affecting evacuations, food/fuel resupply, and regional livelihoods.

---

## Data & Further Reading
* **Flood Bands (WGS 84 GeoJSON):** [`Low`](data/Thulagi_Marsyangdi_HAND_Low.geojson) · [`Medium`](data/Thulagi_Marsyangdi_HAND_Medium.geojson) · [`High`](data/Thulagi_Marsyangdi_HAND_High.geojson)
* **7-Point Checkpoints:** [`Thulagi_Marsyangdi_Checkpoints.geojson`](data/Thulagi_Marsyangdi_Checkpoints.geojson)
* **Exposure Summary CSV:** [`Thulagi_Marsyangdi_HAND_Master_MultiBandwidth_WorldPop.csv`](reports/Thulagi_Marsyangdi_HAND_Master_MultiBandwidth_WorldPop.csv)
* **Technical Methodology:** [Public White Paper v3.1](../../PUBLIC_WHITEPAPER_Integrated_Multi-Hazard-GLOF_Cascade_and_Spatial_Resilience_Framework_Across_High-Altitude_Alpine_Corridors.docx)

