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

