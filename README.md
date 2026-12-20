A collection of computational astrophysics reviews, telemetry datasets, and close approach analyses tracking Near-Earth Objects.

## Contents
- **October 2026 Monthly Review & Synthesis**: High-level overview and telemetry evaluation for October (`October_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb`).
- **NEO Telemetry & Close Approach Analysis**: Detailed transit and close approach data tracking (`NASA_Near_Earth_Object_(NEO)_Telemetry_&_Close_Approach_Analysis.ipynb`).
- **November 2026 Week 1 Telemetry Analysis (Nov 1–7, 2026)**: Weekly NASA NeoWs API feed ingestion and close-approach evaluation (`NASA_NEO_Analysis_Nov_01_07_2026.ipynb`).
- **November 2026 Week 2 Telemetry Analysis (Nov 8–15, 2026)**: Weekly NASA NeoWs API telemetry pipeline covering 43 NEOs and 5 PHAs, paired with the archived CSV dataset (`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(November_8–15,_2026).ipynb` and `neo_telemetry_2026_11_08_to_15.csv`).
- **November 2026 Week 3 Telemetry Analysis (Nov 16–22, 2026)**: Weekly NASA NeoWs API telemetry pipeline covering 33 NEOs and 3 PHAs (led by `(2018 NE1)` at 16.60 LD and `(2020 DR2)` at ~747.4 m diameter), paired with the archived CSV dataset (`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_3_(November_16–22,_2026).ipynb` and `neo_telemetry_2026_11_16_to_22.csv`).
- **November 2026 Week 4 Telemetry Analysis (Nov 23–29, 2026)**: Weekly NASA NeoWs API telemetry pipeline covering 40 NEOs and 2 PHAs (led by `217628 Lugh (1990 HA)` at 27.53 LD and ~1,984.0 m diameter, and `(2018 TX4)` at 28.64 km/s), paired with the archived CSV dataset and scatter plot (`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_4_(November_23–29,_2026).ipynb`, `neo_telemetry_2026_11_23_to_29.csv`, and `neo_scatter_2026_11_23_to_29.png`).

## Tools & Environment
- **Language**: Python (Jupyter / Google Colab)
- **Libraries**: Pandas, Matplotlib, Seaborn, Astropy, Requests
- **Data Source**: NASA Near-Earth Object Web Service (NeoWs) API

### November 2026 Monthly Review & Synthesis (`Nov 1–29, 2026`)
- **Notebook:** [`November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb`](November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb)
- **Consolidated Dataset:** [`neo_telemetry_2026_11_monthly.csv`](neo_telemetry_2026_11_monthly.csv) (`161` Earth close approaches; `19` PHAs)
- **Visual Summary:** [`neo_monthly_2026_11_summary.png`](neo_monthly_2026_11_summary.png)

### December 2026 Week 1 Telemetry Analysis (`Dec 1–6, 2026`)
- **Notebook:** [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_1_(December_1–6,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_1_(December_1–6,_2026).ipynb)
- **Dataset:** [`neo_telemetry_2026_12_01_to_06.csv`](neo_telemetry_2026_12_01_to_06.csv) (`33` Earth close approaches; `5` PHAs — led by `(2019 XF2)` at `3.09 LD`, `(2018 VB1)` at `25.92 km/s`, and `(2002 JQ9)` at `~610.30 m` diameter)
- **Visual Summary:** [`neo_scatter_2026_12_01_to_06.png`](neo_scatter_2026_12_01_to_06.png)

### December 2026 Week 2 Telemetry Analysis (`Dec 7–13, 2026`)
- **Notebook:** [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(December_7–13,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(December_7–13,_2026).ipynb)
- **Dataset:** [`neo_telemetry_2026_12_07_to_13.csv`](neo_telemetry_2026_12_07_to_13.csv) (`33` Earth close approaches; `3` PHAs — led by `(2010 VQ)` at `4.56 LD`, `(2017 YA7)` at `29.87 km/s`, and `(2008 JY30)` at `~720.35 m` diameter)
- **Visual Summary:** [`neo_scatter_2026_12_07_to_13.png`](neo_scatter_2026_12_07_to_13.png)

### December 2026 Week 3 Telemetry Analysis (`Dec 14–20, 2026`)
- **Notebook:** [`NASA_Near_Earth_Object_(NEO)_Telemetry_Analysis_—_December_2026,_Week_3.ipynb`](NASA_Near_Earth_Object_(NEO)_Telemetry_Analysis_—_December_2026,_Week_3.ipynb)
- **Dataset:** [`neo_data_2026-12-14_to_2026-12-20.csv`](neo_data_2026-12-14_to_2026-12-20.csv) (`40` Earth close approaches; `6` PHAs — led by `(2018 FQ4)` at `16.67 LD` overall, `(2018 LG16)` at `51.83 LD` / `~422.2 m` PHA, `(2011 YL63)` at `36.31 km/s`, and `(2007 WB5)` at `648.0 m` mean diameter)
- **Visual Summary:** [`neo_telemetry_2026-12-14_to_2026-12-20.png`](neo_telemetry_2026-12-14_to_2026-12-20.png)
