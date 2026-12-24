# NASA Near-Earth Object (NEO) Analysis

A collection of Jupyter notebooks, CSV telemetry archives, and visualizations tracking Earth close approaches of Near-Earth Objects (NEOs) using the [NASA Near-Earth Object Web Service (NeoWs) API](https://api.nasa.gov/).

## Repository Structure

All files currently live in the repository root (there are no standalone `.py` scripts, `requirements.txt`, or subdirectories):

```text
nasa-neo-analysis/
├── README.md
│
├── # Notebooks (10 total — weekly analyses, monthly syntheses, and general pipeline)
├── NASA_Near_Earth_Object_(NEO)_Telemetry_&_Close_Approach_Analysis.ipynb
├── October_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis (1).ipynb
├── NASA_NEO_Analysis_Nov_01_07_2026.ipynb
├── NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(November_8–15,_2026).ipynb
├── NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_3_(November_16–22,_2026).ipynb
├── NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_4_(November_23–29,_2026).ipynb
├── November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb
├── NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_1_(December_1–6,_2026).ipynb
├── NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(December_7–13,_2026).ipynb
├── NASA_Near_Earth_Object_(NEO)_Telemetry_Analysis_—_December_2026,_Week_3.ipynb
│
├── # CSV Datasets (7 total)
├── neo_telemetry_2026_11_08_to_15.csv          # 43 rows × 9 cols
├── neo_telemetry_2026_11_16_to_22.csv          # 33 rows × 13 cols
├── neo_telemetry_2026_11_23_to_29.csv          # 40 rows × 16 cols
├── neo_telemetry_2026_11_monthly.csv           # 161 rows × 17 cols (Nov Weeks 1–4 consolidated)
├── neo_telemetry_2026_12_01_to_06.csv          # 33 rows × 16 cols
├── neo_telemetry_2026_12_07_to_13.csv          # 33 rows × 16 cols
├── neo_data_2026-12-14_to_2026-12-20.csv       # 40 rows × 15 cols
│
└── # Visual Summaries (5 total)
    ├── neo_scatter_2026_11_23_to_29.png
    ├── neo_monthly_2026_11_summary.png
    ├── neo_scatter_2026_12_01_to_06.png
    ├── neo_scatter_2026_12_07_to_13.png
    └── neo_telemetry_2026-12-14_to_2026-12-20.png
```

## Analysis Notebooks

All analyses are implemented in Jupyter notebooks originally authored in Google Colab:

| Notebook | Window | What It Does | Key Outputs (in Repo) | Colab Dependencies |
| --- | --- | --- | --- | --- |
| [`October_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis (1).ipynb`](<October_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis (1).ipynb>) | Oct 1–28, 2026 | Loads a consolidated October CSV from Drive, checks schema/nulls (`169` records, `22` PHAs / `13.0%`, closest `4.72 LD`, max velocity `145,638.54 km/h`), plots velocity vs. miss distance, prints summary metrics, and zips `/content`. | None committed (`October_2026_Full_Monthly_NEO_Telemetry.csv` and PNG live on Drive) | `drive.mount`, `files.download` |
| [`NASA_Near_Earth_Object_(NEO)_Telemetry_&_Close_Approach_Analysis.ipynb`](NASA_Near_Earth_Object_(NEO)_Telemetry_&_Close_Approach_Analysis.ipynb) | Rolling 7 days (`today` + 7d; recorded run: Nov 1–8, 2026) | Queries NeoWs `/feed` for the next 7 days (`50` elements in saved run), exports timestamped CSV to `data/` and scatter plot to `visualizations/`, and finishes with a Colab download cell for `october_neo_files.zip`. | None committed | `files.download` (final cell) |
| [`NASA_NEO_Analysis_Nov_01_07_2026.ipynb`](NASA_NEO_Analysis_Nov_01_07_2026.ipynb) | Nov 1–7, 2026 | Queries NeoWs `/feed` (`45` NEOs, `9` PHAs), runs EDA on diameters/velocities/miss distances, renders velocity vs. miss distance scatter plot, and saves outputs to Drive. | Included in `neo_telemetry_2026_11_monthly.csv` (standalone CSV/PNG not committed) | `drive.mount` |
| [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(November_8–15,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(November_8–15,_2026).ipynb) | Nov 8–15, 2026 | Queries NeoWs `/feed` (`43` NEOs, `5` PHAs), parses diameters in km, inspects summary stats and renders an inline scatter plot, and exports CSV locally. **Runs locally without edits.** | [`neo_telemetry_2026_11_08_to_15.csv`](neo_telemetry_2026_11_08_to_15.csv) | None |
| [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_3_(November_16–22,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_3_(November_16–22,_2026).ipynb) | Nov 16–22, 2026 | Queries NeoWs `/feed` (`33` NEOs, `3` PHAs), engineers mean diameter (m) and lunar distances, runs hazard triage, plots miss distance vs. mean diameter, and archives CSV + PNG. | [`neo_telemetry_2026_11_16_to_22.csv`](neo_telemetry_2026_11_16_to_22.csv) (PNG not committed) | `drive.mount`, `userdata` |
| [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_4_(November_23–29,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_4_(November_23–29,_2026).ipynb) | Nov 23–29, 2026 | Queries NeoWs `/feed` (`40` NEOs, `2` PHAs), standardizes the 16-column telemetry schema (adding `km/h`, `AU`, and `hazard_status`), performs kinematic outlier detection, and saves CSV + scatter plot. | [`neo_telemetry_2026_11_23_to_29.csv`](neo_telemetry_2026_11_23_to_29.csv), [`neo_scatter_2026_11_23_to_29.png`](neo_scatter_2026_11_23_to_29.png) | `drive.mount` |
| [`November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb`](November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb) | Nov 1–29, 2026 | Loads all four November weekly CSVs from Drive, normalizes schemas and units to the 16-column Week 4 format (+ `week_label`), deduplicates `(neo_id, approach_date)`, audits all `19` PHAs across `161` approaches, and exports CSV + two-panel summary figure. | [`neo_telemetry_2026_11_monthly.csv`](neo_telemetry_2026_11_monthly.csv), [`neo_monthly_2026_11_summary.png`](neo_monthly_2026_11_summary.png) | `drive.mount` (and external `neo_weekly_nov_1_7_2026.csv`) |
| [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_1_(December_1–6,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_1_(December_1–6,_2026).ipynb) | Dec 1–6, 2026 | Queries NeoWs `/feed` (`33` NEOs, `5` PHAs), prints schema and summary metrics, screens PHAs, and saves CSV + scatter plot to Colab and Drive. | [`neo_telemetry_2026_12_01_to_06.csv`](neo_telemetry_2026_12_01_to_06.csv), [`neo_scatter_2026_12_01_to_06.png`](neo_scatter_2026_12_01_to_06.png) | `drive.mount`, `userdata` |
| [`NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(December_7–13,_2026).ipynb`](NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(December_7–13,_2026).ipynb) | Dec 7–13, 2026 | Queries NeoWs `/feed` (`33` NEOs, `3` PHAs), prints schema and summary metrics, screens PHAs, and saves CSV + scatter plot to Colab and Drive. | [`neo_telemetry_2026_12_07_to_13.csv`](neo_telemetry_2026_12_07_to_13.csv), [`neo_scatter_2026_12_07_to_13.png`](neo_scatter_2026_12_07_to_13.png) | `drive.mount`, `userdata` |
| [`NASA_Near_Earth_Object_(NEO)_Telemetry_Analysis_—_December_2026,_Week_3.ipynb`](NASA_Near_Earth_Object_(NEO)_Telemetry_Analysis_—_December_2026,_Week_3.ipynb) | Dec 14–20, 2026 | Queries NeoWs `/feed` (`40` NEOs, `6` PHAs), flattens telemetry into a 15-column schema (adds `velocity_mph` and `jpl_url`), prints risk diagnostics, generates a two-panel chart, and triggers browser downloads. | [`neo_data_2026-12-14_to_2026-12-20.csv`](neo_data_2026-12-14_to_2026-12-20.csv), [`neo_telemetry_2026-12-14_to_2026-12-20.png`](neo_telemetry_2026-12-14_to_2026-12-20.png) | `userdata`, `files.download` |

## CSV Output Summary

All committed CSV files contain Earth close approaches only. Column schemas evolved over time across three main formats (diameters in `km` for Nov Week 2, `m` thereafter):

| File | Date Range | Rows | Cols | PHAs | Closest Approach | Fastest Flyby | Largest Mean Diameter |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| [`neo_telemetry_2026_11_08_to_15.csv`](neo_telemetry_2026_11_08_to_15.csv) | 2026-11-08 to 2026-11-15 | 43 | 9 | 5 | `(2015 VH65)` — 3,726,300 km (9.69 LD) | `(2017 BK123)` — 38.18 km/s | `274138 (2008 FU6)` — 1.20 km |
| [`neo_telemetry_2026_11_16_to_22.csv`](neo_telemetry_2026_11_16_to_22.csv) | 2026-11-16 to 2026-11-22 | 33 | 13 | 3 | `(2018 NE1)` — 16.60 LD (6,385,660 km) | `(2005 GR33)` — 23.17 km/s | `(2020 DR2)` — 747.38 m |
| [`neo_telemetry_2026_11_23_to_29.csv`](neo_telemetry_2026_11_23_to_29.csv) | 2026-11-23 to 2026-11-29 | 40 | 16 | 2 | `217628 Lugh (1990 HA)` — 27.53 LD (10,586,568 km) | `(2018 TX4)` — 28.64 km/s | `217628 Lugh (1990 HA)` — 1,984.00 m |
| [`neo_telemetry_2026_11_monthly.csv`](neo_telemetry_2026_11_monthly.csv) | 2026-11-01 to 2026-11-29 | 161 | 17 | 19 | `(2015 VH65)` — 9.69 LD (3,726,300 km) | `(2017 BK123)` — 38.18 km/s | `217628 Lugh (1990 HA)` — 1,984.00 m |
| [`neo_telemetry_2026_12_01_to_06.csv`](neo_telemetry_2026_12_01_to_06.csv) | 2026-12-01 to 2026-12-06 | 33 | 16 | 5 | `(2019 XF2)` — 3.09 LD (1,189,881 km) | `(2018 VB1)` — 25.92 km/s | `(2002 JQ9)` — 610.30 m |
| [`neo_telemetry_2026_12_07_to_13.csv`](neo_telemetry_2026_12_07_to_13.csv) | 2026-12-07 to 2026-12-13 | 33 | 16 | 3 | `(2010 VQ)` — 4.56 LD (1,752,568 km) | `(2017 YA7)` — 29.87 km/s | `(2008 JY30)` — 720.35 m |
| [`neo_data_2026-12-14_to_2026-12-20.csv`](neo_data_2026-12-14_to_2026-12-20.csv) | 2026-12-14 to 2026-12-20 | 40 | 15 | 6 | `(2018 FQ4)` — 16.67 LD (6,411,951 km) | `(2011 YL63)` — 36.31 km/s | `(2007 WB5)` — 647.95 m |

- **Schema note:** `neo_telemetry_2026_11_monthly.csv` combines Weeks 1–4 (`45 + 43 + 33 + 40 = 161` rows) and has 88 missing `absolute_magnitude_h` values from Weeks 1–2, whose source CSVs did not include `H`.
- **Unit note:** `neo_telemetry_2026_11_08_to_15.csv` uses `diam_min_km` / `diam_max_km` / `diam_mean_km` and `is_hazardous`; `neo_data_2026-12-14_to_2026-12-20.csv` uses `is_pha`, `velocity_kps`, `velocity_mph`, and adds `jpl_url`; Nov Week 4 and Dec Weeks 1–2 share an identical 16-column schema.

## Tools & Environment

- **Language:** Python 3 (Jupyter / Google Colab)
- **Third-Party Libraries (actual notebook imports):** `pandas`, `numpy`, `matplotlib`, `seaborn`, `requests`
- **Standard Library:** `datetime`, `glob`, `os`, `shutil`
- **Data Source:** NASA Near-Earth Object Web Service (NeoWs) REST API (`https://api.nasa.gov/neo/rest/v1/feed`)

## Re-Running Locally

### 1. Set Up a Python Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn requests jupyterlab nbconvert
```

### 2. Optional: Configure a NASA API Key

Most notebooks fall back to NASA's rate-limited `DEMO_KEY`. To avoid rate limits, export a personal key from [api.nasa.gov](https://api.nasa.gov/):

```bash
export NASA_API_KEY="your_nasa_api_key"
```

### 3. Launch Interactively

```bash
jupyter notebook
# or:
jupyter lab
```

### 4. Re-Run Headlessly (`nbconvert`)

Only the **November 2026 Week 2** notebook has zero Google Colab dependencies and runs end-to-end locally as-is:

```bash
jupyter nbconvert --to notebook --execute --inplace \
  "NASA_Near_Earth_Object_Telemetry_Analysis_—_Week_2_(November_8–15,_2026).ipynb"
```

### 5. Notes for Running the Other 9 Notebooks Locally

All other notebooks were authored in Google Colab and need minor cell edits before running locally:

- **Colab Drive mounts & paths:** Remove `from google.colab import drive` / `drive.mount('/content/drive')` and replace `/content/drive/MyDrive/...` output paths (e.g. `Projects/NEO`, `Projects/NEO_Project`, `nasa-neo-project`) with `.` (or your local output directory).
- **Colab Secrets:** Replace `from google.colab import userdata` / `userdata.get('NASA_API_KEY')` with `os.getenv("NASA_API_KEY", "DEMO_KEY")` (Dec Week 1–2 also check a `.env` file in `PROJECT_DIR`).
- **Colab browser downloads:** Remove or comment out `from google.colab import files` / `files.download(...)` in the rolling-window, October monthly, and December Week 3 notebooks.
- **Uncommitted input files:**
  - `October_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis (1).ipynb` expects `October_2026_Full_Monthly_NEO_Telemetry.csv` (not in this repo).
  - `November_2026_NASA_Near_Earth_Object_(NEO)_Monthly_Review_&_Synthesis.ipynb` expects `neo_weekly_nov_1_7_2026.csv` (not committed separately in this repo; generate it from `NASA_NEO_Analysis_Nov_01_07_2026.ipynb` first).
- **Dynamic date window:** `NASA_Near_Earth_Object_(NEO)_Telemetry_&_Close_Approach_Analysis.ipynb` queries `datetime.date.today()` through `+7 days`, so re-running it produces telemetry for the current week rather than Nov 1–8, 2026.
