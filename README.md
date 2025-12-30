# Urban Flood Risk Data: Global City Analysis 2025

![Urban Flood Risk Data_ Global City Analysis Dashboard](https://github.com/user-attachments/assets/233e7518-e47b-4ab6-b10a-a6b1f3dfa711)


# Intended Uses

Identify ponding hotspots and low-lying segments for targeted drainage maintenance.
Prioritize capital works by combining elevation, drainage density, and storm drain proximity with rainfall intensity and return periods.
Calibrate/validate hydrologic and hydraulic models for pluvial flooding (e.g., using drainage density and soil group as priors).
Build ML models for risk classification or event prediction using labels (e.g., “ponding_hotspot”, “extreme_rain_history”, dated event flags).
Support dashboards and SOPs for incident response by city, ward, and catchment.

# Spatial & Temporal Notes

Spatial granularity: segment-level points with latitude/longitude linked to city, administrative ward, and catchment IDs.
Temporal context: historical/observed rainfall intensities and return periods; event tags include ISO-like dates (e.g., event_2025-03-21) within risk labels.

# Data Quality & Missingness

Some fields may be empty or contain sentinel values (e.g., -3.0 elevation for below sea level or missing/imprecise DEM patches).
Proximity and density metrics may be absent where infrastructure mapping is incomplete.
Rainfall source can be “None” when no source is assigned; storm drain proximity may be missing for unmapped segments.
Risk labels can be multi-valued with pipe delimiters.


# 🔑 KPIs

1. Infrastructure & Geography
● Average elevation (m) per city segment
● Drainage density (km/km²) → higher density = better drainage potential.
● Average storm drain proximity (m) → lower distance = better access.

2. Land Use & Soil
● Risk segmentation by land use type (Residential, Commercial, Roads, Informal, etc.)
● Soil group distribution and its impact on drainage (A–D).

3. Rainfall & Hydrology
● Max / Avg historical rainfall intensity (mm/hr) by city.
● Return period years (extreme rainfall recurrence) → identifies high-risk frequency.
● Top segments with >80 mm/hr rainfall + low drainage density.

4. Flood & Drain Risk
● % of segments flagged as “monitor”, “low_lying”, “extreme_rain_history”,
“ponding_hotspot”.
● High-risk segments = low elevation + poor drainage + extreme rainfall.

5. Storm Drain Infrastructure
● Most common storm drain type (Curb Inlet, Manhole, Open Channel, Grated Inlet).
● Effectiveness by type: compare storm drain type vs. proximity vs. risk label.


# 📊 Analysis Questions

City-level / Segment-level
● Which city segment has the highest drainage density?
● Which has the lowest drainage density?
● Which city segments are at lowest elevation and thus more prone to flooding?

Risk Factors
● Which locations have both low elevation (<10m) and high rainfall (>70 mm/hr)?
● Which areas are marked as low_lying + sparse_drainage in risk labels?
● Which storm drain type is most common in ponding_hotspots?

Comparisons
● Do residential areas face higher or lower rainfall/flood risk compared to
commercial/roads?
● Which soil group (A–D) is most linked to poor drainage & higher risk?
● Does closer proximity to storm drains always reduce risk, or do rainfall and soil
factors dominate?

Critical Risk Monitoring
● Identify top 5 high-risk segments (combination of extreme rainfall + poor drainage
density + low elevation).
● How often do extreme_rain_history events occur (by return period years)?
