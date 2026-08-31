# MXB262 Final Project — Crime, Income and State Income Tax in the United States

A data visualisation project in R Markdown examining the relationship between economic
prosperity and reported crime across US states, and whether state income tax rates have
been moving downward.

Unit: QUT MXB262 (Data Visualisation). Author: Izaz Ahamed Inthikhab Nafih.

## Output

Knit `MXB262-final-project.Rmd` to produce
`MXB262-final-project.pdf`, which is committed here.

## The three visualisations

1. **National offence rate, 2020–2023** — a bar chart of offences per 100 residents
   covered by reporting agencies.
2. **Crime vs. income choropleths (2023)** — side-by-side maps of crimes per 100
   individuals and median household income, by state.
3. **Top state income tax rates, 2023 vs 2025** — a translucent box plot over a
   jittered scatter of all 50 states and D.C.

## Findings

- The **offence rate is flat**, not rising: 6.10, 6.00, 6.02, 5.91 per 100 covered
  residents across 2020–2023. Raw offence counts nearly double over the same window,
  but that reflects NIBRS reporting coverage growing from 4,953 agencies covering
  97.5M residents to 7,862 covering 186.3M — not more crime. This is why plot 1 shows
  a rate rather than a count.
- **Lower-income states do tend to have more crime**, at r = −0.43 across the 50
  states and D.C. That is a real but moderate relationship, measured between states
  rather than between people, and it establishes no direction of causation.
- **State income tax rates are drifting down**: between 2023 and 2025, 18 states cut
  their top marginal rate and none raised it, moving the median from 5.00% to 4.82%.
  Iowa made the largest cut, 6.00% → 3.80%. No state abolished its income tax — the
  same nine jurisdictions levy no income tax in both years.

Whether tax relief feeds through into lower crime is a hypothesis these plots raise,
not one they test.

## Data sources

| Data | Source |
| --- | --- |
| Offense Type by Agency, 2020–2023 | [FBI Crime Data Explorer](https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads) |
| Median household income by state, 2023 | [FRED, St. Louis Fed](https://fred.stlouisfed.org/release/tables?rid=249&eid=259515) |
| State individual income tax rates, 2023 | [Tax Foundation](https://taxfoundation.org/data/all/state/state-income-tax-rates-2023/) |
| State individual income tax rates, 2025 | [Tax Foundation](https://taxfoundation.org/data/all/state/state-income-tax-rates/) |

All source files are committed to the repository so the report reproduces without
re-downloading.

## Reproducing

Requires R (built on 4.4.1) and the following packages:

```r
install.packages(c("readxl", "readr", "dplyr", "tidyr", "stringr", "scales",
                   "ggplot2", "tigris", "sf", "patchwork", "zoo",
                   "knitr", "rmarkdown"))
```

Then open the `.Rmd` in RStudio and click **Knit**, or run:

```r
rmarkdown::render("MXB262-final-project.Rmd")
```

`tigris` downloads US state boundaries on first run, so the initial knit needs an
internet connection. Subsequent runs use the local cache.

## Data-cleaning notes

Three quirks in the source files need handling, and getting them wrong changes the
conclusions:

- The four FBI workbooks have **different header layouts** (2020–2021 put the header
  on row 5; 2022–2023 on row 4 with a blank row beneath), but data begins on row 6 in
  all four. They are read with `col_names = FALSE` and `skip = 5` so the columns line
  up. Column 5 is `Total Offenses`; column 6 is `Crimes Against Persons`, which is a
  subset, not the total.
- Only agencies with a **published population** are counted, so every offence in the
  numerator has its residents in the denominator.
- The Tax Foundation sheets hang **year-specific footnote letters off state names**
  (`Ariz. (f, g, w)` in 2023 but `Ariz. (e, f, u)` in 2025) and print footnote-only
  rows such as `(a, b, c)` between brackets. Both must be stripped before the two
  years can be joined, or most states silently fail to match. Rates are stored as
  fractions (0.05 = 5%), and `"none"` is a real 0% rate rather than missing data.

## Note

This is submitted university coursework, published for reference. Please don't
submit it as your own.
