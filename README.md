# DATA23700 Final Project

## Project Summary
The geographic separation of residential, commercial, and employment areas in many American cities has contributed to widespread automobile dependence, raising concerns about transportation accessibility and the quality of urban environments. Our project investigates how strongly mixed-use development is associated with reduced car dependence across major U.S. metropolitan areas and how this relationship compares with other characteristics including population density, street connectivity, and public transportation accessibility. We define mixed-use development as the integration of residential, commercial, and employment activities within the same geographic area. Using data from the EPA's Smart Location Database and the U.S. Census Bureau's American Community Survey, we use household vehicle ownership as a proxy for car dependence, primarily examining the proportion of households owning two or more vehicles. Through visualizations and comparative analysis, we explore these relationships while accounting for socioeconomic factors such as household income. Our goal is to identify which characteristics of urban development are most strongly associated with reduced automobile dependence and provide insight into how American cities can create more accessible, walkable, and connected environments where driving is an option rather than a necessity.

**Research question.** How strongly is mixed-use development associated with reduced car dependence across major U.S. metropolitan city areas, and how does this relationship compare with other characteristics of the built environment, such as population density, street connectivity, and public transportation accessibility?

Unit of analysis: 114,860 Census block groups in the 54 U.S. metros of 1M+ people.

## Figures
| File | Shows |
| --- | --- |
| `fig1_feature_comparison` | % of households with 2+ cars across percentiles of each feature (no controls) |
| `fig2_within_density` | Same, with each feature re-ranked inside density thirds |
| `fig3_within_density_income` | Same, inside 9 density × income groups; bands show the middle 50% of block groups |
| `fig4_gap_summary` | One gap per feature at each control level |
| `fig5_robustness` | Fig 4's strictest gap with within-metro ranking and a drive-alone commuting outcome |
| `fig6_commuting_balance` | Fig 4's strictest car-ownership gaps across groups defined by jobs per resident worker |
| `fig7_residual_by_mixed_use` | Residual from a model of density, income, transit and connectivity, by mixed-use percentile |


## Repo layout
```
README.md           project summary, setup, reproduction steps, contributions
requirements.txt    Python package requirements
.gitignore          files excluded from version control
data/raw/           raw EPA download goes here (not committed; .gitkeep holds the folder)
data/processed/
  sld_blockgroups.csv.gz   cleaned EPA block-group table from src/build_sld.py
  acs_blockgroups.csv.gz   ACS income and commute mode from src/build_acs.py
src/
  build_sld.py      cleans the EPA Smart Location Database
  build_acs.py      pulls ACS tables from the Census API
notebooks/
  01_built_environment_vs_car_ownership.ipynb   analysis notebook
  01_built_environment_vs_car_ownership.html    rendered version with outputs
figures/            Figs 1-7 as PNGs, saved by the notebook (.gitkeep holds the folder)

```

## Setup
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Reproduce
Run everything from the repo root, in this order.

1. Download the **EPA Smart Location Database v3.0** CSV into `data/raw/`:
   ```bash
   curl -L -o data/raw/EPA_SmartLocationDatabase_V3_Jan_2021_Final.csv \
     https://edg.epa.gov/EPADataCommons/public/OA/EPA_SmartLocationDatabase_V3_Jan_2021_Final.csv
   ```
2. Build the cleaned block-group table → `data/processed/sld_blockgroups.csv.gz`:
   ```bash
   python src/build_sld.py data/raw/EPA_SmartLocationDatabase_V3_Jan_2021_Final.csv
   ```
3. Pull ACS 2014-18 income and commute mode from the Census API → `data/processed/acs_blockgroups.csv.gz`.
   This output is committed, so you can skip this step. To rebuild it you need a free Census API key
   (https://api.census.gov/data/key_signup.html, then click the activation link in the email):
   ```bash
   export CENSUS_API_KEY=your_key_here
   python src/build_acs.py
   ```
   On a Mac, if you see `CERTIFICATE_VERIFY_FAILED`, run `"/Applications/Python 3.x/Install Certificates.command"` once.
4. Open `notebooks/01_built_environment_vs_car_ownership.ipynb` and run all cells (Restart and Run All). Figures 1–7 are saved to `figures/`.

## Data sources
- U.S. EPA (2021). Smart Location Database v3.0 (block groups; ACS 2014-18, LEHD 2017, HERE 2018, GTFS 2020).
- U.S. Census Bureau. ACS 2014-2018 5-year estimates, tables B19013 and B08301 (joined on `geoid`).

## Contribution statement
- **Alex Guo:** Data prep: wrote `src/build_sld.py`, including the LEHD job columns and the commuting-balance columns. Notebook Steps 1 (Build) – 5 (Accounting for Household Income) and Figs 1–3: feature comparison, density and income controls, and the gap summary. README: setup and reproduce instructions
- **Saahil Chaddha:**  Data prep: wrote `src/build_acs.py`. Notebook Steps 6 (Robustness Checking)–9 (Analyzing Mixed-Use EPA Definition) and Figs 4–6: the dense-but-poorly-connected anomaly check, robustness checks, and the commuting-balance check. Notebook conclusions and limitations
- **Aly Elkaffas:** residual model, Fig 7 (residual by mixed use), and the supporting checks; README and requirements updates.
- **Matthew Quarles:** Presentation, cleaning and preparing repository, finalizing the reproducibility, assisting with notebook work, worked on the conclusions, limitations, future work, AI disclaimer. 
