# RailPulse — Indian Railways Delay & Performance Analytics (2024 vs 2025) End to End Project

**RailPulse** is an end-to-end Python and Power BI analytics project evaluating **60,053 stop-level train records** across **15 Indian Railways services** (`12` named trains) between **2024 and 2025**. Instead of stopping at headline averages, the project audits data completeness, isolates station and distance-band bottlenecks, tracks stop-to-stop delay propagation, and ranks services by operational priority.

---

## Problem Statement
Train delay averages often hide where delays actually build up, whether long-haul routes drive the numbers, and how reliable the underlying logs are. RailPulse answers four questions:
1. Did punctuality actually improve from 2024 to 2025 across arrival, departure, and severe-delay buckets?
2. Which stations and route distance bands consistently accumulate the worst delays?
3. Where do delays grow vs recover along a route, and how do they vary by month?
4. Which services need urgent intervention (P1 vs P2), and what data-quality caveats must be disclosed?

---

## Tech Stack
- **Python (Jupyter Notebooks):** Pandas, NumPy — data ingestion, cleaning, validity flagging, anomaly auditing, and exploratory data analysis.
- **Power BI Desktop (DAX & Data Modeling):** 4-page interactive report with custom sidebar navigation, year/train slicers, dynamic conditional formatting, and RAG priority tiers.

---

## Dashboard Preview

### 1. Executive Overview
Tracks headline KPIs (`15` services, `73.61 min` avg arrival delay, `71.50 min` avg departure delay, `30.07 min` YoY improvement), 2024 vs 2025 arrival/departure comparisons, and a 15-service breakdown.

[04_Dashboard/screenshots/01_executive_overview.png]

### 2. Station & Route Intelligence
Identifies highest-delay stations (minimum `100` valid arrivals), compares 2024 vs 2025 station shifts, breaks down delays across 5 distance bands (`0–250 km` to `1500+ km`), and provides a Station Performance Scorecard.

[04_Dashboard/screenshots/02_station_route_intelligence.png]

### 3. Delay Propagation & Recovery
Visualizes Jan–Dec monthly delay seasonality, observational delay changes between reported stops, and top stations associated with delay increases vs delay reductions.

[04_Dashboard/screenshots/03_delay_propagation_recovery.png]

### 4. Operational Priority & Data Quality
Displays dataset validity KPIs (`60,053` records, `76.79%` arrival validity, `74.87%` departure validity, `68.03%` transition validity), 2024 vs 2025 delay severity share, a RAG-coded Priority Matrix, coverage-vs-delay analysis, and explicit audit disclosures.

[04_Dashboard/screenshots/04_operational_priority_data_quality.png]

---

## Key Findings
- **Strong YoY Improvement:** Average arrival delay dropped from **88.85 min** (2024) to **58.78 min** (2025) — a **30.07 min** improvement. Average departure delay fell from **86.45 min** to **57.13 min**.
- **Severe Delays Cut Sharply:** Delays over **60 minutes** dropped from **37.50%** of valid arrivals in 2024 to **24.89%** in 2025, while minor delays (`1–15 min`) rose from **26.19%** to **31.91%**.
- **Distance Drives Delay:** Across all distance bands, delays scale steadily with distance. Routes over **1500+ km** averaged **144 min** in 2024 vs **86 min** in 2025, compared to **32 min** vs **28 min** for `0–250 km`.
- **Service-Level Outliers:** `11078 - JHELUM EXPRESS` recorded the highest average arrival delay (**133.81 min**, `68.4%` late 30+ min), while Shatabdi services (`12010`, `12026`, `12002`) remained the most punctual.
- **Delay Propagation vs Recovery:** Across `41K` valid transitions, **58.18%** showed delay increases, **35.89%** showed delay reductions, and **5.93%** had no change. `KUR` (`+16.5 min`) and `DR` (`+15.7 min`) saw the largest average increases per stop, while `KNW` (`-20.1 min`) and `BZA` (`-18.3 min`) showed the largest recoveries.
- **Priority Tiers (Critical P1):** `11078 - JHELUM EXPRESS`, `11058 - ASR CSMT EXP`, `11019 - KONARK EXPRESS`, `11057 - ASR CSMT EXPRESS`, and `12137 - PUNJAB MAIL` are flagged as **Critical (P1)**.

---

## Data Source & Audit Limitations
Instead of hiding messy real-world artifacts, every known limitation is audited in Python and disclosed on Page 4 of the dashboard:
- **Source:** Third-party public train-running logs (Hugging Face), not official Indian Railways records.
- **No Zero Imputation:** Missing arrival/departure delays were kept blank and controlled via validity flags — never filled with `0 min`.
- **Coordinate Variance:** `174` of `212` stations had varying coordinates across records, so geographic maps were intentionally omitted to avoid misleading plots.
- **Sequence & Chronology Gaps:** `95.52%` of stop-to-stop transitions skip intermediate sequence numbers (`1,409` chronology anomalies and `1,603` missing sequences), so propagation metrics are framed as observational rather than causal.
- **Low-Coverage Services:** Deccan Queen (`12123`/`12124`) has `<35%` arrival coverage and is explicitly flagged in the Coverage vs Delay visual.

---

## Repository Structure
```text
├── 01_Notebooks/
│   ├── 01_RailPulse_Capstone_Reviewed.ipynb      # Initial data audit & exploration
│   ├── 02_RailPulse_Preprocessing.ipynb          # Cleaning, validity flags & feature engineering
│   └── 03_RailPulse_EDA_Preprocessed_Ready.ipynb # Post-cleaning EDA & summary exports
├── 02_Data/
│   ├── railpulse_train_stops_2024_2025_preprocessed.csv.zip
│   ├── railpulse_missing_value_audit.csv
│   └── railpulse_station_coordinate_audit.csv
├── 03_Outputs/
│   └── *.csv                                     # Monthly, station, train & YoY summary tables
├── 04_Dashboard/
│   ├── Railpulse.pbix                            # Interactive 4-page Power BI report
│   ├── Railpulse_Dashboard.pdf                   # Static 4-page PDF export
│   └── screenshots/                              # Dashboard page previews
└── README.md
