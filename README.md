# Replication Archive

**AI labeling reduces the perceived accuracy of online content but has limited broader effects**

Chuyao Wang, Patrick Sturgis, Daniel de Kadt

*Telematics and Informatics* (2026)

DOI: https://doi.org/10.1016/j.tele.2026.102416

Pre-registration: https://osf.io/5grkz

---

## Overview

This archive contains the data and code to reproduce all analyses, tables, and figures reported in the paper and its appendices. The study uses a 2 × 2 × 2 between-subject factorial survey experiment (N = 3,861) on a nationally representative probability sample of UK adults (Verian UK Public Voice panel, June 2024).

## Repository Structure

```
├── README.md
├── analysis.Rmd                    # All analyses (knit from this directory)
├── data/
│   ├── data_trimmed.csv            # Analysis-ready dataset (n = 3,861; 86 variables)
│   └── variable_metadata.csv       # Variable labels, value codes, measurement levels
├── figures/                        # Created by analysis.Rmd
│   ├── figure_1_ai_awareness.pdf
│   ├── figure_2_main_effects.pdf
│   ├── figure_3_interaction_effects.pdf
│   └── figure_G_priming_effects.pdf
├── tables/                         # Created by analysis.Rmd
│   ├── table_D_wls_weighted.csv
│   ├── table_D1.html ... D3.html   # Appendix D (WLS)
│   ├── table_E_ols_unweighted.csv
│   ├── table_E1.html ... E3.html   # Appendix E (unweighted OLS)
│   ├── table_F_olr_weighted.csv    # Appendix F (OLR)
│   └── table_2_sample_profile.html # Appendix Table 2
└── materials/
    ├── survey_experimental_materials.tex
    ├── One_sided_image.jpg
    ├── Two_sided_image.jpg
    ├── AI.jpg
    └── Share.jpg
```

**Note on table format:** Formatted tables are output as HTML for readability. The corresponding CSV files contain the raw numerical results. The paper itself was typeset separately in LaTeX.

## Code-to-Paper Mapping

| Paper Location | Output File | Code Section |
|---|---|---|
| Figure 1 (AI awareness) | `figures/figure_1_ai_awareness.pdf` | §2 |
| Figure 2 (main effects) | `figures/figure_2_main_effects.pdf` | §4.1 |
| Figure 3 (interaction) | `figures/figure_3_interaction_effects.pdf` | §4.3 |
| Appendix Table 2 (sample) | `tables/table_2_sample_profile.html` | §8 |
| Appendix D (WLS) | `tables/table_D*.html` | §3 |
| Appendix E (OLS) | `tables/table_E*.html` | §5 |
| Appendix F (OLR) | `tables/table_F_olr_weighted.csv` | §6 |
| Appendix B (balance) | Console output | §7 |
| Appendix G (priming) | `figures/figure_G_priming_effects.pdf` | §4.2 |

## Key Variables

### Treatments (binary: 1 = treatment, 0 = control)

| Variable | Description |
|---|---|
| `salience_experiment` | Informational priming |
| `disclosure_experiment` | AI labeling |
| `persuasion_experiment` | One-sided framing |

### Outcomes

| Variable | Scale | Description |
|---|---|---|
| `perceived_accuracy` | 1–5 | Perceived accuracy of the article |
| `interest_UBI_recoded` | 1–4 | Interest in UBI (recoded) |
| `support_UBI` | 1–5 | Likelihood of supporting UBI |
| `concern_misinformation` | 1–5 | Concern about online misinformation |

### Weights

| Variable | Description |
|---|---|
| `PV45E_Weight` | Combined design × non-response × post-stratification weight |

## Software Requirements

R (≥ 4.3) with packages: `tidyverse`, `survey`, `sandwich`, `lmtest`, `car`, `ggplot2`, `patchwork`, `RColorBrewer`, `broom`, `MASS`, `ordinal`, `kableExtra`, `cobalt`, `WeightIt`, `conflicted`.

## Instructions

1. Clone or extract this archive.
2. Open `analysis.Rmd` in RStudio.
3. Click **Knit** (or run all chunks). Data loads via `data/data_trimmed.csv`; outputs are written to `figures/` and `tables/`.
4. Required packages are installed automatically if missing.

## Data

The dataset has been trimmed to 86 variables: treatments, outcomes, survey weights, and demographic/attitudinal covariates used in the covariate balance checks. Identifying variables have been removed. The original survey data were collected by Verian UK Limited (Public Voice panel); Verian anonymised all respondent data prior to release. Ethical approval was obtained on 26 March 2024 from the London School of Economics and Political Science.

## Citation

Wang, C., Sturgis, P., & de Kadt, D. (2026). AI labeling reduces the perceived accuracy of online content but has limited broader effects. *Telematics and Informatics*. https://doi.org/10.1016/j.tele.2026.102416
