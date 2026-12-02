# Forecasting Lahore's Smog Season: Walk-Forward Evaluation of PM2.5 Forecasting Models

Machine Learning term project, Kinnaird College for Women, Fall 2026 (Topic 8).

- **Group number:** <GROUP NUMBER>
- **Members:** Amna Rehman, Afsheen Irshad, Mishaal Hassan
- **Instructor:** Dr. Sidra Zafar
- **Paper (Overleaf):** <OVERLEAF LINK>

## What this project does

The study forecasts hourly PM2.5 in Lahore (2021 to 2025) and answers three research questions:

1. **RQ1:** how many hours ahead can PM2.5 be forecast before the error doubles?
2. **RQ2:** which helps more, past PM2.5 values or weather?
3. **RQ3:** can the model predict hazardous days (daily mean at or above the AQI-301 breakpoint) well enough to issue warnings?

Models compared: two baselines (persistence, same-hour-yesterday), ridge regression, random forest, LightGBM, a GRU, and two ensembles.
All evaluation is walk-forward (time-ordered): the series is never shuffled, training rows whose target would reach into the test period are dropped,
and hyperparameters are tuned on validation data taken from the end of each training window only.

## Repository contents

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── Lahore_Smog_Forecasting.ipynb        # the full pipeline: run it top to bottom
├── Lahore_PM25_Sensor_25135_raw.csv     # raw hourly PM2.5, primary sensor (OpenAQ)
├── Lahore_PM25_Sensor_7466365_raw.csv   # raw hourly PM2.5, second sensor (OpenAQ)
├── weather_full.csv                     # hourly weather (Open-Meteo)
└── paper_outputs/                       # every table (CSV) and figure (PNG/PDF) used in the paper
```

Keep the raw CSV files in the same folder as the notebook: the notebook looks for them in its working folder and reuses them instead of downloading again.
(Rename the notebook in the tree above if your file has a different name.)

## How to reproduce the results

### Option A: Google Colab (the environment used for the final run)

1. Upload the notebook to Colab (or open it from GitHub).
2. Upload the two raw sensor CSV files to the Colab file panel, next to the notebook, if you want to skip the sensor download.
3. Run **Runtime → Run all**. The first cell installs the packages.
4. When asked, enter your OpenAQ API key (see below). The key is typed into a hidden prompt and is never saved to a file.

### Option B: your own computer

```bash
git clone <THIS REPOSITORY URL>
cd <repository folder>
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run all cells in order.

### OpenAQ API key

1. Create a free account at <https://explore.openaq.org> and copy your API key.
2. Paste it when the notebook asks. **Never commit the key to GitHub.** If you ever do, delete it on OpenAQ and create a new one.

### Skipping the slow parts

- If the raw sensor CSV files are present, the sensor download cell reuses them instead of downloading again. The weather cell downloads `weather_full.csv` from Open-Meteo every time (no API key needed). The notebook still asks for an OpenAQ key at the start, because the station search and inventory cells call the OpenAQ API.
- The GRU is the slowest model. Set `RUN_GRU = False` in the models cell for a quick first run (the GRU rows will then be missing from the tables).
- Expected run time of the full notebook: <FILL IN FROM YOUR RUN>.
- Random seed: 42 (a single seed was used; see the limitations in the paper).

## Where to find the main results

All outputs are written to `paper_outputs/`. The most important files:

| What | File |
|---|---|
| Main results table, MAE as mean ± std over folds, all horizons | `results_table_main.csv`, `mae_mean_std_all_folds.csv` |
| Results per fold | `mae_per_fold.csv`, `model_results_all_folds.csv` |
| Model comparison with the "lead larger than std" rule | `model_comparison_lead_rule.csv` |
| RQ1: error doubling | `rq1_doubling_horizon.csv`, `rq1_mae_ratio_to_1h.csv` |
| RQ2: past PM2.5 versus weather | `rq2_all_folds.csv`, `rq2_smog_season_folds.csv` |
| Leave-one-group-out ablation | `ablation_leave_one_group_out.csv` |
| Preprocessing and calibration ablation | `ablation_preprocessing_and_calibration.csv` |
| RQ3: hazardous-day warning | `RQ3_hazard_day_results.csv`, `hazard_fold_mean_std.csv`, `hazard_ranking_quality.csv` |
| Hyperparameter search ranges and chosen values | `tuning_search_ranges.csv`, `tuning_chosen_values.csv`, `tuned_vs_default.csv` |
| Station keep/drop log | `Station_Keep_Drop_Log.csv` |
| Coverage and gaps | `yearly_coverage.csv`, `gap_summary.csv`, `longest_gaps.csv` |
| Error analysis | `error_analysis_worst_forecasts.csv`, `error_by_observed_level.csv` |
| Python and library versions used | `environment.csv` |
| Figures used in the paper | `fig_*.png` and `fig_*.pdf` |

## Data sources and licences

- **OpenAQ** (<https://openaq.org>), API v3: hourly PM2.5. Sensors used: 25135 (US Diplomatic Post, primary) and 7466365 (second sensor, used only to fill gaps after a linear calibration). Data were downloaded in November 2026. OpenAQ licences depend on the data provider; see the OpenAQ site for the terms of each source.
- **Open-Meteo** (<https://open-meteo.com>), historical weather API: hourly weather for Lahore (31.5204 N, 74.3587 E). Released under CC BY 4.0; attribution is required.
- **EPA PM2.5 AQI breakpoints:** two thresholds are used for "hazardous", 250.5 and 225.5 µg/m³ (the second follows the 2024 EPA revision).

## Known limitations

One main monitoring site, about 27% of hours missing, a lower-reading second sensor as the only source after 18 February 2025, calibration fitted on the whole overlap period, observed weather used instead of forecast weather, and few hazardous days. See Sections 3 and 7 of the paper.

## Authors and contributions

| Member | Contribution (CRediT roles) |
|---|---|
| Amna Rehman | <FILL IN> |
| Afsheen Irshad | <FILL IN> |
| Mishaal Hassan | <FILL IN> |

## AI use

<COPY THE AI-USE DECLARATION FROM THE PAPER: which tool, for what, and what was changed afterwards.>
