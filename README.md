# CS6220 Final Project: Traffic Prediction

Developed by: Nghi Hua and Abhishek Sewar

This project uses Massachusetts Department of Transportation (MassDOT) crash records from 2021 to 2025 to predict crash severity (Minor, Moderate, Severe) and to find the conditions and locations linked to severe crashes. All code is in Jupyter notebooks under `src/`.

## Requirements

- Python 3.12 (or newer)
- The packages in `requirements.txt`

## Setup

Run these commands from a terminal.

1. Clone the repository and enter it:

   ```
   git clone https://github.com/SoftOrcan/CS6220-traffic-prediction.git
   ```
   ```
   cd CS6220-traffic-prediction
   ```

2. Create and activate a virtual environment.

   Windows:

   ```
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```
   python -m pip install -r requirements.txt
   ```

This is a simplified setup similar to: https://github.com/microsoft/ai-agents-for-beginners/blob/main/00-course-setup/README.md

## Running the project

Open each notebook in `src/` and choose **Run > Run All Cells**. 

| Order | Notebook | What it does | Output |
| --- | --- | --- | --- |
| 1 (optional) | `data_cleaning.ipynb` | Downloads, cleans, and splits the data by year | `training_set.parquet` (2021-2023), `validation_set.parquet` (2024), `testing_set.parquet` (2025) |
| 2 | `logistic_regression.ipynb` | Baseline severity classifier | Shown in the notebook |
| 3 | `xg_boost.ipynb` | Main severity classifier | `xgb_feature_importance.csv` |
| 4 | `fp_growth.ipynb` | Association rules for severe crashes | Shown in the notebook |
| 5 | `DBSCAN.ipynb` | Severe-crash hotspots and risk zones | `dbscan_hotspots.csv` |

Output files are saved in `src/data/`.

**Note:** Step 1 is optional because the cleaned parquet files are already in the repository. Running it downloads large CSV files into `src/data/raw/` (skipping any already there) and overwrites the parquet files. MassDOT still updates the 2023 to 2025 data, so a new download may give slightly different results from our report.

Notebooks 2 to 5 only need the parquet files, so they can be run in any order.

## Project layout

```
README.md            This file
requirements.txt     Python dependencies
report.tex           Report source
report.pdf           Report PDF
src/                 Notebooks
src/data/            Cleaned data and saved results
src/data/raw/        Raw MassDOT CSV files (downloaded, not in the repository)
```
