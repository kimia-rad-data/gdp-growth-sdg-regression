# DATA 603 Project — GDP Growth Regression with SDG Indicators

Group coursework project for **DATA 603**, Master of Data Science and Analytics, University of Calgary, Fall 2026.

This project builds and checks multiple linear regression models in R predicting annual real GDP per capita growth from UN Sustainable Development Goal indicators (Goals 7, 8, 9, and 12), covering data cleaning, model building with stepwise and best-subsets selection, and regression diagnostics (linearity, independence, homoscedasticity, normality).

## Contents

- `Data_Cleaning.Rmd` — Data cleaning steps.
- `Data_Cleaning-HP-Proposed-Plan.Rmd` — Alternative cleaning plan proposed by a teammate.
- `Model-Building.Rmd` — Earlier model-building draft: full additive multiple linear regression, stepwise and best-subsets model selection.
- `Model-Building-v2.Rmd` — **Final modelling notebook used for the project report**: extends the additive model with polynomial and interaction terms, producing the final interaction model (adjusted R² 0.5629).
- `Condition-Checking-and-Diagnostics.Rmd` — Checking regression assumptions and diagnostics.

## Tools

R, R Markdown, dplyr, ggplot2, multiple linear regression, model selection, regression diagnostics.

*Group project — shared here as part of Kimia Rad's coursework portfolio.*

## Key Findings

- The final interaction model reached an **adjusted R² of 0.5629** for annual real GDP per capita growth.

## Data Source

United Nations Sustainable Development Goal indicator data from the [UN SDG Database](https://unstats.un.org/sdgs/dataportal) (Goal 7, 8, 9, and 12 files). The large source files are not included in this repository.

## How to Run

1. Download the SDG indicator files for Goals 7, 8, 9, and 12 from the UN SDG Database linked under Data Source and save them as `Goal7.csv`, `Goal8.csv`, `Goal9.csv`, and `Goal12.csv` beside the Rmd files (large source files are not included in this repository).
2. In R, install the main packages used: `dplyr`, `ggplot2`, `tidyr`, `tibble`, `leaps`, `car`, `knitr`, and `rmarkdown` (the notebooks also load a shared course package list).
3. Run `Data_Cleaning.Rmd` first, then `Model-Building-v2.Rmd` (the final modelling notebook), then `Condition-Checking-and-Diagnostics.Rmd`.

## Documentation

- [Project proposal](docs/Data603_ProjectProposal.docx)
- [Project report](docs/Data603_ProjectReport.docx)
- [Final presentation](docs/Data-603-Final-Presentation.pptx)

## My Contribution

This was a collaborative group project. My direct contribution included the final presentation; I also contributed to the shared coding, modelling work, and reporting across the project.

> Note: `Model-Building-v2.Rmd` loads a shared course package list (49 packages); only the main packages above are required for the analysis itself. Install any missing package if execution stops on a `library()` call.
