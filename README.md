# Local setup (macOS / VS Code)

```bash
# In the folder containing pyproject.toml:
python3.12 -m venv .venv  # Or python3.11 if 3.12 is unavailable
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
python -m ipykernel install --user --name hockey-econ --display-name "Python (Hockey Econ)"
jupyter lab
```

In VS Code, select the `Python (Hockey Econ)` notebook kernel. The notebooks now use the current working directory as `PROJECT` locally and mount Google Drive in Colab. **Launch Jupyter from the repository root**, or set `NHL_PROJECT_DIR` before launching it.

If your data lives elsewhere:
```bash
export NHL_PROJECT_DIR="$HOME/Documents/NHL_Econometrics"
jupyter lab
```

**Inputs to provide:** `raw/MoneyPuck_2008_to_2024.csv`, `raw/NHL_Official_2008_to_2025.csv` (if not created by notebook 01), `raw/Kaggle_Data_With_Attendance.csv` for the extensions, and the three ACHA standings CSVs (set `ACHA_DATA_DIR` in notebook 04). Data are deliberately excluded from Git.

**Important:** Notebook 02's first setup cell reads the processed file from notebook 01. Notebook 03 relies on both NHL sources and attendance. The ACHA notebook is independent. Run from top to bottom and verify data schemas and counts. Notebook 01 may make external API requests and notebook 02 may use geocoding; do not expect entirely offline execution.

## GitHub initialization
```bash
git init
git add .
git commit -m "Organize hockey econometrics notebooks"
git branch -M main
# Create an empty GitHub repository, then replace URL below:
git remote add origin https://github.com/YOUR-USERNAME/hockey-home-ice-econometrics.git
git push -u origin main
```

**Before publishing:** check that no private data, API keys, absolute personal paths, or oversized notebook outputs are tracked. The notebooks were statically checked, not fully executed end-to-end locally.

---

# Let's Get Some W's Bro — Notebook Guide

## Run order

1. `01_NHL_Data_Preparation.ipynb` — MoneyPuck / official NHL reconciliation; exports validated team-game CSV.
2. `02_NHL_Main_Econometrics.ipynb` — main analysis, rest/B2B, travel/time zone, integrated LPM, figures and audits.
3. `03_NHL_Literature_Extensions.ipynb` — independent NHL exploratory tests; needs reconciled CSV and attendance source.
4. `04_ACHA_Weber_State.ipynb` — independent ACHA standings and Weber State analysis.
5. `99_Original_Exploratory_Archive.ipynb` — untouched legacy exploration for provenance, **not part of the run order**.

## What was cleaned
- Separated the primary NHL data-reconciliation work from the main econometric analysis.
- Retained the model-building progression and substantive validation steps, rather than deleting the reasoning behind final models.
- Added Markdown guidance immediately before every code cell.
- Added explanatory comments at top-level code operations while preserving the original algorithms.
- Removed the obsolete preliminary optional crowd-status regression in favor of the later audited crowd classification and sensitivity checks.
- Cleared stale cell outputs and execution counts so each notebook can be rerun cleanly.
- Kept the 345-cell original exploration separately instead of presenting obsolete branches as final methods.

## Important execution notes
- Built for Google Colab, with Drive mounted at `/content/drive/MyDrive/NHL_Econometrics`.
- Notebook 01 expects `raw/MoneyPuck_2008_to_2024.csv`; it can load or acquire the official NHL data.
- Notebook 02 loads `raw/NHL_Official_2008_to_2025.csv` and `processed/NHL_Team_Games_Reconciled.csv`.
- Notebook 03 currently expects `raw/Kaggle_Data_With_Attendance.csv`; adjust this path if your attendance file is named `Kaggle_Data_With_Attendance.csv`.
- Notebook 04 expects three ACHA standings CSVs; set `ACHA_DATA_DIR` in its first code cell.
- Some original code uses Colab `%pip` and `!pip`; run these notebooks in Colab rather than as plain Python scripts.
- The historical narrative results are retained as context. **Check them against rerun results** before presenting them as verified current outputs.
- The code has been reorganized and statically checked, but it has **not** been executed against your Google Drive datasets here. API calls, geocoding, sample counts, and regression outputs require your rerun.

## Modeling cautions
- `+8.07 pp` adjusted home coefficient and `~11%` B2B counterfactual are different estimands.
- B2B decomposition is specific to its 19,922-game counterfactual sample.
- Crowd-status results are noncausal; five policy/attendance conflicts are preserved for audit.
- Game-ending-type comparisons are descriptive/conditional, not effects of assigning games to overtime.
- `penaltiesFor` needs semantic verification before directional referee-bias claims.
