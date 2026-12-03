# Financing the Transition: State Green Bonds and Renewable Energy Growth

Replication package for a state-level panel study of whether green bond financing increases in-state solar and wind capacity (48 states, 2010–2024).

> **Status:** Final. The paper is forthcoming in the *Case Western Reserve University Journal of Economics*. A link to the published version will be added here once it is available.

## Authors and contributions

Noah Leibowitz and Siya Motwani, Case Western Reserve University.

The research proposal, data cleaning pipeline and empirical setup were developed jointly. The write-up, model extensions and interpretation in the associated writing sample reflect independent analysis.

## Repository layout

```
.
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
| `data/raw/Solar 2010 - 2012.xlsx`, `data/raw/Wind Pre.csv` | Solar and wind capacity before 2013 | EIA |
| `data/raw/GB_RPS Hard Code.xlsx` | State green bond issuance and renewable portfolio standard (RPS) timing | Hand-coded by the authors |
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

Parameters in the YAML header control robustness choices:

- `nsp_first_year`: first year of the NSP-Minnesota green bond (default 2019)
- `include_medium`: set to `FALSE` to drop medium-confidence treatment codings
- `watts_scale`: unit conversion from MW to W per person

**2. Estimate the models (Stata).** From the repository root:

```stata
cd "path/to/JoE-Spring-2026"
do code/JoE_Final_Analysis.do
```

The script installs `estout`, `drdid`, `csdid`, `honestdid` and `coefplot` from SSC if they are missing. It writes tables and figures to `output/TWFE/` and `output/CSDiD & Sensitivity/`, and its log to `output/reports/`.

## Citation

> Leibowitz, Noah, and Siya Motwani. "Financing the Transition: State Green Bonds and Renewable Energy Growth." *Case Western Reserve University Journal of Economics*, forthcoming.
