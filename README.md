# Delhivery_Logistics_EDA


## 📌 Executive Summary & Business Recommendations

After engineering trip-level features and running statistical comparisons on the Delhivery network data, several key operational insights emerged:

**1. Treat the Routing Gap as a Primary KPI**
* **Finding:** A paired t-test confirmed a statistically significant, systemic delay in the network. Actual delivery times are consistently roughly 2x longer than OSRM theoretical estimates. 
* **Action:** Operations must treat this gap (`time_gap_mins`) as a first-class metric. Track it at the individual hub level to pinpoint where loading, unloading, and consolidation delays are the most severe.

**2. Focus Optimization on High-Volume Intra-City Corridors**
* **Finding:** The highest-volume routes are entirely short-haul, intra-city moves (e.g., Mumbai -> Mumbai, Bengaluru -> Bengaluru).
* **Action:** Prioritize process efficiency (like faster cross-docking) in these specific mega-hubs. Even a 5-minute per-trip saving here will compound into massive network-wide cost reductions.

**3. Standardize Source Data Entry**
* **Finding:** The corridor analysis revealed fragmented naming conventions (e.g., "Bengaluru" and "Bangalore" operating as separate entities). 
* **Action:** Implement strict data-validation rules at the point of scan to prevent artificial fragmentation in high-level reporting.

**4. Re-evaluate specific "Outlier" Hub Catchment Areas**
* **Finding:** Intra-city corridors like Chandigarh -> Chandigarh and Hyderabad -> Hyderabad display unusually high average distances and times compared to other metros.
* **Action:** The supply chain design team should evaluate if these specific hubs are covering too wide of a geographical net, and whether adding intermediate satellite hubs would reduce route times.

**5. Outlier Strategy**
* **Finding:** 8-11% of the numerical data consists of extreme upper-bound values. 
* **Action:** Because these represent legitimate long-haul logistical movements, they were capped (winsorized) rather than dropped. This preserves the data for predictive modeling while preventing severe skewing of average-based KPIs.
