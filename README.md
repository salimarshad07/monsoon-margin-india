# The 28% Question — India's Monsoon Margin
### A Data Journalism Project by The Data Desk

[![Tableau Public](https://img.shields.io/badge/Tableau-Dashboard-blue)](https://public.tableau.com/views/IndiasMonsoonMarginThe28QuestionTheDataDesk/Dashboard2RiskIndex)
[![The Data Desk](https://img.shields.io/badge/Published-The%20Data%20Desk-red)](https://data-desk.vercel.app)

---

## Project Overview

A full-pipeline data investigation into India's water security exposure under the 2026 southwest monsoon season. Combines reservoir storage, live rainfall data, groundwater stress, agricultural dependency, and ENSO climate forcing into a composite **Monsoon Margin Index (MMI)** for 24 states.

**Key Finding:** While national reservoir storage sits marginally above the decadal average (50.457 BCM, 27.5% of capacity), 8 of 9 monitored states are recording significant rainfall deficits — with Maharashtra at -82% and Jharkhand at -69% departure from normal. An active El Niño with a neutral IOD creates the same climate setup behind India's four worst post-1971 droughts.

---

## Pipeline

```
Data Collection → MySQL Database → Python EDA → Tableau Dashboards → Published Story → Research Paper
```

---

## Repository Structure

```
monsoon-margin-india/
├── data/
│   ├── raw/                          # Primary source data
│   │   ├── aismr_drought_years_1901_2015.csv
│   │   ├── drought_years_deep_dive.csv
│   │   ├── groundwater_state.csv
│   │   ├── enso_iod_index_verified.csv
│   │   ├── state_rainfall_cumulative_2026.csv
│   │   └── state_master.csv
│   └── processed/                    # Cleaned and computed data
│       ├── state_reservoir_data_corrected.xlsx
│       ├── state_master_verified.csv
│       └── state_risk_score.csv
├── sql/
│   ├── 01_create_schema.sql          # Database schema (8 tables)
│   └── 02_insert_data.sql            # Data inserts (142 rows)
├── notebooks/
│   ├── chart1_risk_score.png
│   ├── chart2_storage_vs_normal.png
│   ├── chart3_historical_drought.png
│   ├── chart4_rainfall_vs_storage.png
│   ├── chart5_groundwater_stress.png
│   └── chart6_drought_comparison.png
├── tableau/
│   ├── dashboard1_state_storage_map.csv
│   ├── dashboard2_risk_ranking.csv
│   └── drought_timeline_1901_2026.csv
├── article/
│   └── the-28-percent-question.md    # Published BBC-style story
├── research-paper/
│   └── monsoon-margin-india-2026.md  # Research paper (ResearchGate)
└── eda.py                            # Full Python EDA script
```

---

## Database Schema

**Database:** `monsoon_reservoir_india`

| Table | Rows | Description |
|---|---|---|
| `state_master` | 24 | State → CWC region mapping, rainfed agriculture % |
| `reservoirs_weekly` | 24 | CWC RSMS storage data, 18 June 2026 |
| `aismr_historical` | 23 | AISMR drought years 1901–2015 |
| `drought_years_historical` | 4 | Deep-dive: 1972, 1987, 2002, 2009 |
| `groundwater_state` | 26 | CGWB 2024 extraction stage by state |
| `enso_iod_index` | 8 | ONI + IOD for key drought years + 2026 |
| `state_rainfall_annual` | 9 | IMD cumulative rainfall departure, June 2026 |
| `state_risk_score` | 24 | Computed Monsoon Margin Index scores |

---

## Monsoon Margin Index Methodology

**MMI = 0.40 × S₁ + 0.25 × S₂ + 0.20 × S₃ + 0.15 × S₄**

| Component | Weight | Source |
|---|---|---|
| S₁ — Storage deficit vs decadal normal | 40% | CWC RSMS |
| S₂ — Historical drought recurrence | 25% | IMD/IITM AISMR + Govt records |
| S₃ — Rainfed agricultural dependency | 20% | DES Land Use Statistics 2024-25 |
| S₄ — ENSO/IOD forcing | 15% | NOAA CPC ONI v5 + IMD IOD |

---

## Data Sources

| Source | Data | Access |
|---|---|---|
| CWC RSMS | Reservoir storage, 18 June 2026 | rsms.cwc.gov.in |
| IMD Rainfall Information System | Cumulative rainfall departure, June 2026 | mausam.imd.gov.in |
| CGWB | Groundwater extraction stage by state | cgwb.gov.in |
| DES / Ministry of Agriculture | Land Use Statistics 2024-25 | desagri.gov.in |
| NOAA CPC | ONI historical series + 2026 | cpc.ncep.noaa.gov |
| IITM/IMD | AISMR series 1901–2015 | tropmet.res.in |

---

## Interactive Dashboards

🔗 [Dashboard 1 — Storage Crisis](https://public.tableau.com/views/IndiasMonsoonMarginThe28QuestionTheDataDesk/Dashboard1StorageCrisis)

🔗 [Dashboard 2 — Risk Index](https://public.tableau.com/views/IndiasMonsoonMarginThe28QuestionTheDataDesk/Dashboard2RiskIndex)

---

## Published Story

🔗 [The 28% Question — The Data Desk](https://data-desk.vercel.app)

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/salimarshad07/monsoon-margin-india.git
cd monsoon-margin-india

# Install dependencies
pip install pandas matplotlib openpyxl seaborn

# Run EDA
python eda.py

# Load database (MySQL Workbench)
# Run sql/01_create_schema.sql first
# Then run sql/02_insert_data.sql
```

---

## Author

**Salim Arshad**
Cloud Billing Associate | Data Analyst (in transition) | Independent Data Journalist

🌐 [Portfolio](https://salimarshad07.github.io) | [The Data Desk](https://data-desk.vercel.app) | [LinkedIn](https://linkedin.com/in/salimarshad07)

---

*Part of The Data Desk project portfolio. Facts. Context. Nothing else.*
