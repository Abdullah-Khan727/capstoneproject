# Reproducing the Individual Notebook

## Required tools
R and Quarto, plus these R packages:
DBI, duckdb, dplyr, tidyr, knitr, scales, ggplot2, Matrix, glmnet, ranger, yardstick.

Install packages in the R console, outside the notebook:
```r
install.packages(c("DBI", "duckdb", "dplyr", "tidyr", "knitr", "scales", "ggplot2", "Matrix", "glmnet", "ranger", "yardstick"))
```

## Inputs not included
Place the original synthetic CSVs in a project-root `tables/` folder:
- constituents_w_memberships.csv
- unite_payments.csv
- soft_credits.csv
- campaign_members.csv
- passport_viewing.csv
- team_approach_legacy_payments.csv

Restore the original `work/run_models.R` script. The notebook calls this script to train models and create result objects. Creating an empty script or tables folder will not resolve the dependencies.

No data or script substitutes have been fabricated.

## Render after restoring inputs
From the repository root:
```sh
quarto render notebooks/modeling_assignment.qmd
```

The source checks the current and parent folders for the data. Keep `notebooks/` directly beneath the project root. The HTML configuration includes `embed-resources: true` so a successful render embeds chart images and formatting into one HTML file.

The current readable report is a formatting repair of existing output. It retains all 18 tables but cannot recreate the four absent chart images. Rendering has not been verified because the CSVs and modeling script are missing.

## Final group presentation
The final presentation uses a different outcome: current donors below $1,200 who reach $1,200 the following year. Its Elastic Net results are separate from the notebook's any-giving logistic regression results.
