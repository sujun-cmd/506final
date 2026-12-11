# Work Satisfaction across Age Groups and Historical Periods

This STATS 506 project studies how job satisfaction among U.S. workers changed over the last 30 years and whether the changes are different across age groups. The main analysis covers 1990–2018. Data from 2021, 2022, and 2024 are used as a supplementary extension.

## Code

The complete analysis is in `R/08_gss_analysis.Rmd`.

## Data

The project uses the General Social Survey 1972–2024 cumulative dataset, Release 3a.

Download the [GSS Stata data](https://gss.norc.org/get-the-data/stata.html) and save the file as:

```text
data/raw/gss7224_r3a.dta
```

## Run the analysis

Required R packages: `here`, `knitr`, `rmarkdown`, `haven`, `dplyr`, `survey`, and `ggplot2`.

From the project root, run:

```r
rmarkdown::render("R/08_gss_analysis.Rmd")
```
