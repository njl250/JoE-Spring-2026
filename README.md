# Financing the Transition: State Green Bonds and Renewable Energy Growth

Data and code for the co-authored paper *Financing the Transition: State Green Bonds and Renewable Energy Growth* by Noah Leibowitz and Siya Motwani. The paper studies whether green bond financing increases in-state solar and wind capacity, using a state-level panel (48 states, 2010–2024). This repository contains the data and code behind the paper's results.

> **Published** in the *Case Western Reserve University Journal of Economics*, Volume VI (Fall 2026), pp. 1–16. **[Read the paper (PDF)](paper/Leibowitz_Motwani_2026_Financing_the_Transition.pdf)**

**Cite the paper as:**

> Leibowitz, N., & Motwani, S. (2026). Financing the transition: State green bonds and renewable energy growth. *CWRU Journal of Economics*, *6*, 1–16.

Chicago and BibTeX versions are under [Citation](#citation).

## Authors

Noah Leibowitz and Siya Motwani, Case Western Reserve University.

## Repository layout

```
.
├── paper/                             # the published paper (PDF)
├── code/
│   ├── Green_Bonds_EDA_improved.Rmd   # R: cleans raw data, builds the panel, makes EDA figures
│   └── JoE_Final_Analysis.do          # Stata: TWFE, Callaway–Sant'Anna DiD, HonestDiD
├── data/
│   ├── raw/                           # source data as downloaded or hand-coded
│   └── processed/                     # panels built by the R script
├── output/
│   ├── figures/                       # EDA figures (R)
│   ├── TWFE/                          # two-way fixed effects tables (Stata)
│   ├── CSDiD & Sensitivity/           # event studies, HonestDiD plots, results tables (Stata)
│   └── reports/                       # knitted EDA report and Stata log
├── archive/                           # superseded files kept for reference
└── Green Bonds Data.Rproj
```

## Data

| File | Contents | Source |
|---|---|---|
| `data/raw/Solar.xlsx`, `data/raw/Wind.xlsx` | State solar and wind nameplate capacity, one sheet per year, 2013–2024 | Compiled from [EIA Form 860](https://www.eia.gov/electricity/data/eia860/) (annual files in `data/raw/EIA Form 860 By Year/`) |
| `data/raw/Wind Pre.csv` | Wind capacity added by state, 2010–2012, scaled to EIA levels using 2013 overlap | [US Wind Turbine Database](https://eerscmap.usgs.gov/uswtdb) (USGS, ACP, LBNL) |
| `data/raw/Solar 2010 - 2012.xlsx` | Solar capacity added by state, 2010–2012, scaled to EIA levels using 2013 overlap | Lawrence Berkeley National Laboratory capacity and generation by state |
| `data/raw/GB_RPS Hard Code.xlsx` | State green bond issuance and renewable portfolio standard (RPS) timing | Hand-coded by the authors; RPS dates from [NCSL](https://www.ncsl.org/energy/state-renewable-portfolio-standards-and-goals) |
| `data/raw/green_bond_use_of_proceeds.csv` | Use of proceeds for each green bond (wind, solar, other), with project location, confidence rating and source link | Hand-coded from issuer disclosures |
| `data/raw/Green Bond Issuance.xlsx` | Green bond issuance records used to build the hand-coded files | Authors' compilation |
| `data/raw/SAGDP1_ALL_AREAS_1997_2025.csv` | Real GDP by state | [BEA, SAGDP1](https://apps.bea.gov/regional/downloadzip.htm) |
| `data/raw/nst-est2020int-pop.xlsx`, `data/raw/nst-est2020.csv` | State population, 2010–2020 (intercensal) | [U.S. Census Bureau](https://www.census.gov/programs-surveys/popest.html) |
| `data/raw/NST-EST2024-POPCHG2020-2024.csv` | State population, 2020–2024 (Vintage 2024) | U.S. Census Bureau |
| `data/processed/panel_improved.csv` | **Analysis panel** (720 state-years) used by the Stata script | Built by the R script |
| `data/processed/panel.csv` | Earlier panel with the original treatment coding | Built by the R script |
| `data/processed/state_population_2010_2024_*.csv` | Harmonized state population series, long and wide | Built by the R script |

### Key variables in `panel_improved.csv`

| Variable | Definition |
|---|---|
| `ln_solar_pc`, `ln_wind_pc` | Outcomes: ln(watts of capacity per person + 1) |
| `gb_solar`, `gb_wind` | Treatment: green bond proceeds funded in-state solar / wind |
| `gb`, `gb_other` | Any green bond; proceeds to other uses |
| `is_corporate`, `is_public` | Issuer type |
| `is_rps` | Renewable portfolio standard in force |
| `ln_gdp_pc` | ln real GDP per capita |
| `placebo_sample` | Indicator for the placebo sample |
| `state_id`, `year` | Panel identifiers |

## Replication

Run both steps from the repository root.

**1. Build the panel (R).** Open `Green Bonds Data.Rproj` in RStudio, then knit `code/Green_Bonds_EDA_improved.Rmd`. The script reads from `data/raw/`, writes the panels to `data/processed/` and saves the figures to `output/figures/`. The knitted PDF appears next to the `.Rmd`.

R packages: `tidyverse` (including `dplyr`, `tidyr`, `ggplot2`), `readxl` and `maps`.

**2. Estimate the models (Stata).** From the repository root:

```stata
cd "path/to/JoE-Spring-2026"
do code/JoE_Final_Analysis.do
```

The script installs `estout`, `drdid`, `csdid`, `honestdid` and `coefplot` from SSC if they are missing. It writes tables and figures to `output/TWFE/` and `output/CSDiD & Sensitivity/`, and its log to `output/reports/`.

## Citation

GitHub's **Cite this repository** button (right sidebar) gives APA and BibTeX versions of the citation below.

**APA (7th ed.)**

> Leibowitz, N., & Motwani, S. (2026). Financing the transition: State green bonds and renewable energy growth. *CWRU Journal of Economics*, *6*, 1–16. https://cwrujoe.org

**Chicago (author-date)**

> Leibowitz, Noah, and Siya Motwani. 2026. "Financing the Transition: State Green Bonds and Renewable Energy Growth." *CWRU Journal of Economics* 6 (Fall): 1–16.

**BibTeX**

```bibtex
@article{leibowitz2026financing,
  author  = {Leibowitz, Noah and Motwani, Siya},
  title   = {Financing the Transition: State Green Bonds and Renewable Energy Growth},
  journal = {CWRU Journal of Economics},
  volume  = {6},
  pages   = {1--16},
  year    = {2026},
  note    = {Fall 2026},
  url     = {https://cwrujoe.org}
}
```

To cite the data and code specifically, cite the paper and add: "Replication files available at https://github.com/njl250/JoE-Spring-2026."
