# International synchronization of inflation trends

State-space analysis of inflation trends and their co-movement across a cross-country sample during the post-COVID period.

![Pre-pandemic correlations](figures/Correlación-pre-pandemia.png)

## Research question

Did inflation exhibit unusually synchronized trend dynamics across economies after the pandemic?

## Method

The analysis estimates a multivariate trend–cycle specification using `KFAS`, with a staged fallback procedure for difficult country series. Trend estimates are then used to calculate and compare correlations before and after the pandemic.

## Main finding

The results show stronger co-movement in inflation trends during the post-pandemic episode, consistent with a common international shock layered on top of country-specific dynamics.

## Reproduce

From `src`, install the packages listed in `analysis.Rmd` and render with `rmarkdown::render("analysis.Rmd")`. The input workbook is `data/raw/inflation_trends.xlsx`.

## Data and attribution

The workbook compiles inflation series from official national and central-bank sources. Any republication should retain source attribution and verify the availability and terms of individual series.

## Author

María Harfush. Derived from the empirical evidence in *Efectos de la política económica sobre la dinámica inflacionaria* (undergraduate thesis, UNAM).
