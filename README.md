# Multiregional Sales Forecasting & Time Series Analysis

**Adam S. Cubbage | Graduate academic portfolio | Colorado State University Global**

An exploratory SAS-based business intelligence assignment examining monthly motor sales across six geographic markets. The historical analysis compares time-series patterns and produces a three-month forecast to inform inventory and marketing decisions.

## Project overview

| Attribute | Details |
|---|---|
| Course | MIS540 — Intro to Business Intelligence |
| Assignment | Module 6, Critical Thinking, Option 1 |
| Source | November 14, 2024 report (35 pages) |
| Tools | SAS OnDemand for Academics / SAS Studio, PROC TIMESERIES, PROC ESM |
| Observation window | January 2023–December 2024, as labeled in source |
| Data | 24 monthly rows, six sales variables (144 sales values), one date variable |
| Forecast horizon | Three months after the labeled data window (Jan–Mar 2025) |
| Evidence | 48 original numbered captures, six masked for public distribution |

## Documentation

- [Full student-authored essay](REPORT.md)
- [All 48 figures and captions](FIGURES.md)
- [Retrospective technical review](TECHNICAL-NOTES.md)

## Workflow

1. Import and format month and market sales variables.
2. Transform wide sales data into location-specific monthly series.
3. Explore series plots, autocorrelations, and seasonal diagnostics.
4. Fit simple exponential smoothing (representative KC code) and generate three-month forecasts.
5. Examine prediction errors, error distributions, and serial-correlation diagnostics.
6. Translate observed patterns into conditional business planning considerations.

## Selected results

| Location | Historical series pattern | Forecast evidence |
|---|---|---|
| Kansas City | Fluctuations around 3,000 | [Figure 28](images/figure-28-model-and-forecasts-for-kc.jpg) |
| Chicago | Sustained upward historical trend | [Figure 32](images/figure-32-forecasts-for-chicago.jpg) |
| Houston | Rise to a peak, then decline | [Figure 36](images/figure-36-forecasts-for-houston.jpg) |
| Oklahoma City | Sustained historical decline | [Figure 40](images/figure-40-forecast-model-for-okc.jpg) |
| Omaha | Narrow range near 5,020 | [Figure 44](images/figure-44-forecast-model-for-omaha.jpg) |
| Little Rock | Rise to a peak, then decline | [Figure 48](images/figure-48-forecast-model-for-little-rock.jpg) |

![Kansas City historical and forecast values](images/figure-28-model-and-forecasts-for-kc.jpg)

![Oklahoma City historical and forecast values](images/figure-40-forecast-model-for-okc.jpg)

The visual outputs are historical coursework evidence, not current sales projections. The source uses model-based confidence bands; they are not evidence of held-out accuracy. The technical review corrects the source report's interpretation of white-noise plots and discusses the implications of simple exponential smoothing on trending series.

## Reproduction and source scope

The original SAS source files and native dataset were not provided. Original code is documented in Figures 1, 5 and 22 of the figure appendix. No reconstructed code, scripts, or datasets are included, and the historical analysis has not been independently rerun. The underlying course-provided dataset has no verified public redistribution license, so raw sales values are not released as a CSV or in the three table/code displays. Derived plots are retained as academic evidence, subject to institutional and provider permissions.

The original PDF stays private. Historical SAS user and session metadata, including login-ticket strings, have been masked in the public image copies. No credentials or original PDF are included in this archive. Verify provider and course-material publishing permissions before public release.
